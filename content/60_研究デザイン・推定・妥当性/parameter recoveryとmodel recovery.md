---
title: "parameter recoveryとmodel recovery"
description: "推定したパラメータや選ばれたモデルが、課題データから本当に識別できるかを検証するための parameter recovery と model recovery を整理する。"
aliases:
  - "parameter recovery"
  - "model recovery"
  - "パラメータ回復"
  - "モデル回復"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
  - topic/計算モデリング
  - topic/方法論
research_question: "推定したパラメータやモデルが本当に識別できるかを、計算論的精神医学の研究ではどのように検証するのか。"
source_policy: "行動データの計算モデリング方法論、モデル反証、強化学習モデルの回復分析、hBayesDM/pyHGFの公式資料、計算論的精神医学の主要レビュー、日本語のNCNP公式資料・J-STAGE資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# parameter recoveryとmodel recovery

## このノートの問い

計算論的精神医学では、強化学習、DDM、HGF、active inference などのモデルを行動データに当てはめ、学習率、逆温度、報酬感受性、drift rate、volatility 推定などのパラメータを解釈する。しかし、推定値が出たことは、そのパラメータやモデルが課題データから識別できたことを意味しない。このノートでは、推定したパラメータや選ばれたモデルが本当に識別可能かを調べる `parameter recovery` と `model recovery` の基本手順を整理する。

## 先に要点

- `parameter recovery` は、既知の真のパラメータでシミュレーションしたデータを同じ推定手順で再フィットし、真値と回復値がどれだけ対応するかを見る検証である[1][3]。
- `model recovery` は、既知の生成モデルからデータを作り、候補モデル群を当てはめたときに、元の生成モデルを正しく選べるかを見る検証である[1][3]。
- どちらも実データ分析後の飾りではなく、課題設計、試行数、パラメータ範囲、候補モデル、推定法を決める段階で行うべき方法論チェックである[1][3]。
- 回復分析の基本は「simulate -> fit -> compare」である。実データに近い課題構造とパラメータ範囲で疑似被験者データを作り、実際に使う推定コードで再推定する[1][4]。
- parameter recovery は散布図、相関、バイアス、RMSE、事後分布、HDI、パラメータ間の混同を確認する。万能な合格基準はなく、目的・モデル・課題に応じて判断する[3]。
- model recovery は confusion matrix と、必要に応じて inversion matrix を見る。対角成分が高くない場合、候補モデルが行動上区別できない、試行数が足りない、比較指標や事前分布が合っていない、実装に問題がある可能性がある[1]。
- 計算論的精神医学で臨床的解釈をするなら、回復分析に加えて、事後予測チェック、モデル反証、モデル非依存指標との対応、再検査信頼性、外的妥当性を確認する必要がある[2][7]。

## 背景

計算論的精神医学は、精神症状や行動を、知覚、学習、信念更新、価値評価、意思決定の計算過程として記述しようとする領域である[7][9]。日本語のNCNP資料でも、モデルフィッティングは「個人や疾患群のデータに近いデータを生成するモデルのパラメータを推定することで、その個人や疾患群の認知・行動特性と偏りを表現する方法」と説明されている[8]。

この説明は重要だが、同時に危険もある。たとえば、患者群で学習率が低い、逆温度が低い、drift rate が低い、volatility 推定が高い、という結果が出たとしても、その課題がそのパラメータを十分に識別できないなら、臨床的な解釈は脆くなる。Wilson and Collins は、行動データの計算モデリングで、シミュレーション、パラメータ推定、パラメータ回復、モデル回復、勝者モデルの検証、報告を一連の手順として整理している[1]。

Palminteri らは、相対的なモデル比較だけでは不十分であり、候補モデルが観察した行動効果を本当に生成できるか、すなわちモデル反証・生成性能の確認が必要だと論じた[2]。したがって、parameter recovery と model recovery は「推定がうまく走ったか」の確認ではなく、「この課題とモデルで、主張したい計算量を区別できるか」を調べる作業である。

## 基本概念

### parameter recovery

parameter recovery は、真の生成パラメータ $\theta_{\text{true}}$ が分かっている疑似データ $y_{\text{sim}}$ を作り、実データと同じ手順で推定した $\hat{\theta}$ が $\theta_{\text{true}}$ をどれだけ再現するかを調べる。

典型的な流れは次のようになる。

1. 実験課題と同じ刺激系列・報酬系列・試行数を用意する。
2. 妥当な範囲から複数の $\theta_{\text{true}}$ をサンプリングする。
3. モデル $M$ から疑似被験者の選択・反応時間を生成する。
4. 実データに使う推定法で疑似データをフィットする。
5. $\theta_{\text{true}}$ と $\hat{\theta}$ の対応を散布図、相関、バイアス、誤差、事後不確実性で確認する。

Danwitz らの restless bandit モデル研究は、parameter recovery を「真のデータ生成パラメータを回復できる能力」と定義し、真値と推定値の散布図、相関、HDI、試行数の影響、パラメータ間の依存を調べている[3]。pyHGF の公式チュートリアルも、HGF のパラメータ回復を、真のデータ生成パラメータと推定値の散布図・相関で確認する実装例として示している[4]。

### model recovery

model recovery は、候補モデル $M_1,\dots,M_K$ のそれぞれから疑似データを作り、そのデータに全候補モデルを当てはめたとき、元の生成モデルがどれだけ選ばれるかを調べる。

結果はよく confusion matrix として表す。行を生成モデル、列をフィット後に選ばれたモデルとすると、理想的には対角成分が高くなる。

$$
C_{ij}=P(\hat{M}=M_j \mid M_{\text{sim}}=M_i)
$$

ただし、実データでは「選ばれたモデルが本当に生成モデルだった確率」が知りたいことも多い。この逆向きの問いは

$$
P(M_{\text{sim}}=M_i \mid \hat{M}=M_j)
$$

であり、Wilson and Collins はこれを inversion matrix として confusion matrix と区別して報告することを提案している[1]。

### recovery と identifiability

回復できることは、実用的な識別可能性の確認である。理論的にはパラメータが違うモデルでも、課題が短い、選択肢が少ない、報酬構造が単純すぎる、行動がノイジーすぎる場合、観測データ上は区別できないことがある[1][3]。

たとえば、強化学習モデルで学習率 $\alpha$ と逆温度 $\beta$ を同時に推定するとき、短い課題では「価値を十分学習していない」のか「価値は学習したが選択がノイジーなのか」が混同されることがある。DDM では drift rate、閾値、non-decision time の識別が課題設計に依存する。HGF では低次の信念更新と上位の volatility 推定が、刺激系列の変化構造に依存する。

## 主要論点

### 1. 回復分析は実データに近い設定で行う

parameter recovery や model recovery は、抽象的な理想条件ではなく、実際の研究に近い条件で行う必要がある。課題の試行数、刺激系列、報酬確率、欠測、除外基準、被験者数、推定法、事前分布、モデル比較指標を、実分析とできるだけそろえる[1][3]。

Wilson and Collins は、model recovery の confusion matrix がシミュレーションに使うパラメータ範囲に強く依存することを示している。ノイズの大きいパラメータ範囲では複数モデルが区別しにくく、ノイズが少ない範囲では同じ候補モデル群でも回復しやすくなる[1]。したがって「広い一様分布から適当にパラメータを引いたから大丈夫」とは言えない。実データや先行研究から期待される範囲に合わせることが重要である。

### 2. parameter recovery では相関だけでなくバイアスと不確実性を見る

真値と推定値の相関が高くても、推定値が全体に過小・過大評価されることがある。逆に、平均的なバイアスは小さくても、特定の範囲だけ回復が悪いことがある。Danwitz らは、散布図、真値と推定値の相関、95% HDI、試行数ごとの回復性能、パラメータ間の依存を組み合わせて見ている[3]。

実務上は、次の点を最低限確認したい。

- 真値と推定値の散布図が対角線付近に並ぶか。
- パラメータ範囲の端で推定が潰れていないか。
- 相関が高いだけでなく、系統的バイアスが小さいか。
- RMSE や平均絶対誤差が解釈上許容できるか。
- 事後分布や信頼区間が広すぎないか。
- あるパラメータの真値が別パラメータの推定値に反映されていないか。

この最後の点は臨床解釈で特に重要である。たとえば「患者群で報酬感受性が低い」と主張したいのに、実は回復分析では報酬感受性と選択ノイズが強く混同されるなら、群差の解釈は弱くなる。

### 3. model recovery では「勝ったモデル」だけを見ない

model recovery の目的は、モデル比較指標で一番になったモデルを正当化することだけではない。候補モデル群が、課題データ上どの程度区別可能なのかを見ることである[1][2]。

confusion matrix の対角成分が低い場合、考えられる原因はいくつかある。

- 候補モデルが行動上ほぼ同じ予測をしている。
- 試行数や課題操作が、モデルの違いを引き出すには不足している。
- パラメータ範囲が実データに合っていない。
- AIC、BIC、WAIC、LOO、ベイズ因子などの比較指標がモデルやデータの前提に合っていない。
- 推定コードやシミュレーションコードに実装ミスがある。
- 事前分布や階層構造が強すぎて、モデル差を覆っている。

Palminteri らが強調するように、相対的に最良のモデルが、研究者の関心にある行動効果を生成できるとは限らない[2]。したがって model recovery とあわせて、勝者モデルから実データに似た行動パターンが再生成できるかを事後予測チェックやモデルシミュレーションで見る必要がある。

### 4. 階層ベイズモデルでは個人レベルと群レベルを分けて確認する

hBayesDM は、意思決定課題を階層ベイズで推定する代表的なパッケージであり、強化学習・意思決定課題のモデルを比較的少ないコードで実行できる[5]。階層ベイズ推定は、個人差が大きく試行数が限られる精神医学研究と相性がよい。一方で、部分プーリングは個人パラメータを群平均側へ縮めるため、個人レベルの recovery と群レベルの recovery を混同しないほうがよい。

確認したい点は、少なくとも三層ある。

- 個人パラメータの真値が個人推定値として回復するか。
- 群平均・群分散などのハイパーパラメータが回復するか。
- 群差を入れたとき、その群差が十分な感度で検出できるか。

臨床研究で「患者群は学習率が低い」と言いたい場合、個人差の相関だけでなく、想定する効果量・サンプルサイズ・試行数で群差が回復できるかをシミュレーションするのが望ましい。

### 5. 回復分析は課題設計を改善するために使う

回復分析で悪い結果が出た場合、それは失敗ではなく、課題やモデルを改善する情報である。試行数を増やす、報酬確率差を大きくする、逆転や volatility 操作を入れる、速度-正確性操作を入れる、候補モデルを減らす、パラメータを固定する、事前分布を見直す、モデル非依存指標を追加する、といった改善が考えられる[1][3]。

Danwitz らは、restless bandit 課題で試行数を変えて parameter recovery を比較し、試行数が増えるほど回復が改善することを示した[3]。ただし、精神医学研究では疲労、薬剤、集中困難、臨床群の負担もあるため、試行数を単純に増やせばよいわけではない。回復性能と実験負担のバランスを取る必要がある。

### 6. 臨床的主張には「回復できた」だけでは足りない

parameter recovery が良好でも、そのパラメータが臨床的に意味のある構成概念を測っているとは限らない。model recovery が良好でも、候補に入れなかった別モデルが実データをよりよく説明する可能性は残る[1][2]。

計算論的精神医学で臨床的な解釈をするには、次の確認を組み合わせる必要がある。

- 事後予測チェックで、実データの主要な行動特徴を再現できるか。
- モデル非依存指標とパラメータの関係が理論に合うか。
- 症状尺度、診断、薬剤、年齢、認知機能などとの対応が妥当か。
- 再検査信頼性や縦断変化への感度があるか。
- 他課題・他サンプルでも同じ構成概念として振る舞うか。

Huys、Maia、Frank は、計算論的精神医学を神経科学と臨床応用の橋渡しとして位置づけたが、その橋はモデル推定値をそのまま診断名へ置き換えるものではない[7]。回復分析は、その橋のうち「課題データから計算量を識別できるか」を確認する工程である。

## 信頼できるソースの読み方

このテーマでは、Wilson and Collins の「Ten simple rules」を最初に読むのがよい。シミュレーション、パラメータ推定、parameter recovery、model recovery、勝者モデルの検証、報告までが一連の実践手順としてまとまっている[1]。

Palminteri らは、相対的なモデル比較だけでなく、候補モデルが観察された行動効果を生成できるかを確認する必要を論じている[2]。これは、model recovery の結果を「どのモデルが勝ったか」だけでなく、「モデルが反証可能な行動予測を出しているか」と結びつけて読むための資料である。

Danwitz らは、強化学習モデルの parameter recovery と model recovery を実際に行った応用例として有用である。試行数、HDI、パラメータ間の依存、モデル回復の低い候補モデルなど、実務上の観点が多い[3]。

pyHGF 公式チュートリアルは、HGF のような階層的信念更新モデルで parameter/model recovery をどう説明・実装するかの入口になる[4]。hBayesDM は、精神医学・意思決定課題で階層ベイズ推定を行う代表的な実装資料として読むとよい[5]。

Bayesian model comparison の理論的背景は Lee and Wagenmakers の教科書章で補える[6]。ただし、モデル比較指標の理論を理解しても、課題が候補モデルを行動上区別できるかは別問題なので、回復分析と事後予測チェックを併用する。

## 日本語ソースで確認した点

日本語で parameter recovery / model recovery を直接詳しく扱う計算論的精神医学資料は、今回確認した範囲では英語資料より限られていた。そのため、本ノートでは日本語ソースを主に、計算論的精神医学とモデルフィッティングの国内文脈確認に用いた。

NCNPの公式資料は、計算論的精神医学を、数理・理論的手法を精神医学研究に応用して新しい知見をもたらす領域と説明し、モデルフィッティングを「個人や疾患群のデータに近いデータを生成するモデルのパラメータを推定する方法」と整理している[8]。この定義は、なぜパラメータ推定の妥当性確認が重要かを理解する土台になる。

山下のJ-STAGE資料は、計算論的精神医学を、精神医学における計算理論と知能モデルの役割という観点から概説している[9]。国内の総論として有用だが、parameter recovery や model recovery の手順そのものは、Wilson and Collins、Palminteri、Danwitz、pyHGF/hBayesDM などの英語資料で補う必要がある[1][2][3][4][5]。

## 限界と未解決問題

- parameter recovery に万能な合格ラインはない。相関係数、RMSE、バイアス、HDI のどれを重視するかは、研究目的とパラメータ解釈に依存する[3]。
- model recovery は候補モデル集合に依存する。候補に入っていないモデルが真の生成過程に近い可能性は常に残る[1][2]。
- 実データに近いパラメータ範囲を使うべきだが、実データ分析前にはその範囲が分からないことも多い。先行研究、パイロット、広めの感度分析を組み合わせる必要がある。
- 階層ベイズ推定では、事前分布、部分プーリング、収束診断、MCMC設定が recovery に影響する。実装が同じでも、事前分布を変えると結果が変わりうる。
- 臨床群では、疲労、薬剤、症状変動、課題理解、欠測、反応遅延が推定に影響する。疑似データにも、必要に応じて lapse、外れ値、欠測、個人差を入れる必要がある。
- 回復できるパラメータが、臨床的に意味のある構成概念であるとは限らない。外的妥当性、再検査信頼性、症状との対応、治療反応予測への増分価値が別途必要である。

## 次に学ぶべき概念

- posterior predictive check
- simulation-based calibration
- identifiability
- parameter trade-off
- confusion matrix
- inversion matrix
- model comparison
- Bayes factor / WAIC / LOO-CV
- hierarchical Bayesian modeling
- model falsification
- computational assay
- test-retest reliability

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` の「理論モデル」または「推論・学習・意思決定」に、本ノート `parameter recoveryとmodel recovery` を追加する候補。
- 「臨床応用と限界」に、parameter recovery、model recovery、posterior predictive check、test-retest reliability を「モデル妥当性・信頼性」系の小見出しとして追加する候補。
- `reinforcement learningの基礎`、`drift diffusion modelの基礎`、`Hierarchical Gaussian Filterの基礎` から本ノートへ、モデル推定の検証方法として接続する候補。
- 保存先整理時は `20_推論・学習・意思決定/` よりも `30_方法論/` または `10_理論モデル/方法論/` 相当のディレクトリ候補。

## 参考文献

[1] Wilson, R. C., & Collins, A. G. E. (2019). Ten simple rules for the computational modeling of behavioral data. *eLife*, 8, e49547. https://doi.org/10.7554/eLife.49547

[2] Palminteri, S., Wyart, V., & Koechlin, E. (2017). The Importance of Falsification in Computational Cognitive Modeling. *Trends in Cognitive Sciences*, 21(6), 425-433. https://doi.org/10.1016/j.tics.2017.03.011

[3] Danwitz, L., Mathar, D., Smith, E., Tuzsus, D., & Peters, J. (2022). Parameter and Model Recovery of Reinforcement Learning Models for Restless Bandit Problems. *Computational Brain & Behavior*, 5, 313-331. https://doi.org/10.1007/s42113-022-00139-0

[4] pyHGF documentation. Recovering computational parameters from observed behaviours. https://computationalpsychiatry.github.io/pyhgf/notebooks/4-Parameter_recovery.html

[5] Ahn, W.-Y., Haines, N., & Zhang, L. (2017). Revealing Neurocomputational Mechanisms of Reinforcement Learning and Decision-Making With the hBayesDM Package. *Computational Psychiatry*, 1, 24-57. https://doi.org/10.1162/CPSY_a_00002

[6] Lee, M. D., & Wagenmakers, E.-J. (2014). Bayesian model comparison. In *Bayesian Cognitive Modeling: A Practical Course* (pp. 101-117). Cambridge University Press. https://doi.org/10.1017/CBO9781139087759.009

[7] Huys, Q. J. M., Maia, T. V., & Frank, M. J. (2016). Computational psychiatry as a bridge from neuroscience to clinical applications. *Nature Neuroscience*, 19, 404-413. https://doi.org/10.1038/nn.4238

[8] 国立研究開発法人 国立精神・神経医療研究センター. (2020). 計算論的精神医学のデータベースの構築～精神疾患の理解と治療法の解決に向けて～. https://www.ncnp.go.jp/topics/2020/20201204.html

[9] 山下祐一. (2022). 計算論的精神医学：精神医学における計算理論と知能モデルの役割と展望. *日本神経回路学会誌*, 29(2), 37-40. https://doi.org/10.3902/jnns.29.37

## 更新ログ

- 2026-04-30: 初版作成。英語の方法論論文・公式実装資料、日本語のNCNP公式資料・J-STAGE資料を確認し、既存ノートリンクとMOC更新候補を整理。
