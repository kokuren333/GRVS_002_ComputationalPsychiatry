---
title: "Hierarchical Gaussian Filterの基礎"
description: "HGFが不確実性、volatility、信念更新をどのように階層ベイズモデルとして推定するかを、Mathysらの原論文・チュートリアル的資料・精神医学応用から整理する。"
aliases:
  - "HGFの基礎"
  - "Hierarchical Gaussian Filter"
  - "階層ガウスフィルタ"
tags:
  - vault/計算論的精神医学
  - 種別/リサーチノート
research_question: "HGFは不確実性、volatility、信念更新をどう推定し、計算論的精神医学では何の説明に使われるのか。"
source_policy: "Mathysらの原論文と2014年のHGF解説論文、TAPAS公式論文・公式リポジトリ、精神医学・神経科学応用論文、日本語の計算論的精神医学解説と研究課題情報を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Hierarchical Gaussian Filterの基礎

## このノートの問い

Hierarchical Gaussian Filter（HGF）は、変化する環境の中で人が「いま何が起きているか」「どれくらい不確かか」「環境そのものがどれくらい変わりやすいか」をどう推定しているかを、階層ベイズモデルとして記述する枠組みである。このノートでは、HGFが不確実性、volatility、信念更新をどう扱うのかを、Mathysらの理論論文、2014年の解説・一般化論文、TAPAS/HGF Toolbox、精神医学応用研究から整理する。

## 先に要点

- HGFは、観測そのものではなく、観測を生み出す隠れ状態とその変化しやすさを階層的に推定するモデルである。典型的には下位レベルが刺激・結果の状態、上位レベルがその状態の変化率やvolatilityを表す[1][2]。
- 各レベルの隠れ状態はガウスランダムウォークとして表され、あるレベルのステップサイズ、すなわち分散やvolatilityが、1つ上のレベルの状態によって制御される[2]。
- HGFの信念更新は、強化学習のデルタルールに似た形をとるが、固定学習率ではなく、試行ごと・階層ごとに変わるprecision-weighted prediction errorによって更新量が決まる[1][2]。
- したがってHGFで推定される「学習率」は、単なる性格特性ではなく、観測ノイズ、推定対象の不確実性、環境のvolatilityを含むモデル内の信念状態から導かれる量である[2][3]。
- 計算論的精神医学では、HGFは幻覚、自閉スペクトラム症、感覚学習、社会的学習などに応用されてきた。ただし、HGFパラメータは診断名に一対一対応するバイオマーカーではなく、課題設計、反応モデル、比較モデル、推定の安定性に強く依存する[3][5][6]。

## 背景

計算論的精神医学では、症状を単なる記述ではなく、知覚、学習、意思決定、信念更新の計算過程として捉え直す。日本語圏でも、計算モデルを用いて精神障害を情報処理過程から理解するアプローチが紹介されている[9]。HGFはその中でも、[[uncertaintyの種類]]、[[volatility推定と精神症状]]、[[belief updatingの基礎]]、[[precision weightingの考え方]]を接続するモデルとして重要である。

HGFの問題意識は、古典的な強化学習モデルのように「予測誤差に固定学習率を掛ける」だけでは、変化する環境での適応的学習を十分に説明しにくい点にある。環境が安定しているなら、新しい観測はノイズとして扱われやすい。一方、環境が変わったと推定されるなら、同じ予測誤差でも大きく信念を更新する必要がある。HGFはこの違いを、隠れ状態の不確実性とvolatilityの階層推定として形式化する[1][2]。

## 基本概念

### 階層的な隠れ状態

HGFでは、外界に直接観測される入力 $u^{(k)}$ の背後に、時点 $k$ ごとの隠れ状態 $x_i^{(k)}$ があると考える。もっとも単純な3レベルの直感的対応は次のように読める。

| レベル | 直感的な意味 | 例 |
|---|---|---|
| $x_1$ | 観測される結果や刺激に近い状態 | 音が出たか、報酬が得られたか |
| $x_2$ | $x_1$ の発生確率や傾向 | 音が出やすい、報酬が出やすい |
| $x_3$ | $x_2$ の変化しやすさ | 確率構造が安定しているか、急に変わるか |

Mathysらの2014年論文では、HGFは「結合されたガウスランダムウォークの階層」として説明される。各レベルのランダムウォークのステップサイズ、つまり分散やvolatilityを、1つ上のレベルが決める[2]。

### volatility

HGFでいうvolatilityは、単に「結果がばらつく」ことではなく、隠れ状態が時間とともにどれくらい変化しやすいかを表す。Mathysらはvolatilityを「単位時間あたりの時系列の分散」として定義し、固定された分散ではなく上位状態の関数として表すことで、環境の変化しやすさを推定対象にした[2]。

概念的には、下位状態の変化は次のように表せる。

$$
x_i^{(k)} \sim \mathcal{N}\left(x_i^{(k-1)}, \exp(\kappa_i x_{i+1}^{(k-1)} + \omega_i)\right)
$$

ここで $\omega_i$ は基礎的なlog-volatility、$\kappa_i$ は上位レベル $x_{i+1}$ が下位レベルのvolatilityにどれくらい影響するかを表す結合パラメータである。式の細部はHGFの版や設定で異なるが、「上位レベルが下位レベルの変化しやすさを制御する」という読み方が核になる[1][2]。

### precision-weighted prediction error

HGFの更新式は、強化学習でよく使う

$$
\mu^{(k)} = \mu^{(k-1)} + \alpha^{(k)}\delta^{(k)}
$$

に似た形で読める。ただし、HGFの $\alpha^{(k)}$ は固定値ではなく、階層内の精度、すなわち不確実性の逆数に基づいて変化する。Mathysらは、HGFの平均更新がprecision-weighted prediction errorとして表されることを強調している[2]。観測の精度が低い、または現在の推定が確かな場合、同じ予測誤差でも更新は小さくなる。逆に、下位レベルの誤差が信頼でき、上位レベルが「環境が変わっている」と推定している場合、更新は大きくなる。

### perceptual modelとresponse model

HGFを行動データに当てはめるときは、通常、2つの部品を分ける。

- perceptual model: 被験者が環境の隠れ状態をどう推定しているか。
- response model: 推定された信念が、ボタン押し、選択、反応時間、確信度などの観測可能な反応にどう変換されるか。

TAPASの説明でも、HGFは隠れ状態の時間発展を表すgenerative modelと、その変分反転から得られる決定論的な更新式からなり、観測反応を説明するには反応モデルと組み合わせる必要がある[3]。この分離を忘れると、「HGFパラメータが症状を説明した」のか、「反応モデルが反応バイアスを吸収した」のかが曖昧になる。

## 主要論点

### 1. HGFは「不確実性の種類」を階層内の位置として扱う

HGFの強みは、不確実性を1つの言葉で潰さず、どのレベルの何に関する不確実性かを分ける点にある。観測ノイズが大きいのか、現在の隠れ状態の推定が不確かなのか、環境の確率構造が本当に変化しているのかは、行動上は似て見えることがある。HGFは、それらを階層内の精度やvolatilityの違いとしてモデル化する[1][2]。

これは精神医学応用で特に重要である。たとえば「予測誤差に過敏」と言うだけでは、感覚入力のprecisionが高すぎるのか、事前信念のprecisionが高すぎるのか、volatilityを過大推定しているのか、単に反応基準が偏っているのかを区別できない。HGFはこの区別を課題データに落とし込むための候補になる。

### 2. volatility推定は学習率を動かす

環境が安定していると推定されれば、予測誤差はノイズとして処理されやすく、更新は抑えられる。環境が変わりやすいと推定されれば、新しい観測は現在の信念を修正する重要な証拠として扱われ、更新は大きくなる。HGFではこの調整が、上位レベルのvolatility推定を通じて下位レベルの学習率に反映される[2]。

この点でHGFは、[[learning rateの精神医学的意味]]を固定パラメータとしてではなく、時間変化する信念状態として扱うモデルである。精神症状との関係を見るときも、「学習率が高い/低い」だけではなく、「どの不確実性をどう推定した結果として学習率が変わったのか」を見る必要がある。

### 3. HGFは強化学習を置き換えるというより、ベイズ的に拡張する

Mathysらは、HGFの更新式が強化学習の更新に似た形を持つことを示しつつ、その学習率をベイズ的なprecision ratioとして導く[1][2]。つまりHGFは、Rescorla-Wagner型の「予測誤差で更新する」直感を捨てるのではなく、その予測誤差をどれくらい信じるべきかを、階層的な不確実性推定から決める。

そのため、HGFを読むときは、[[reinforcement learningの基礎]]や[[prediction errorの基礎]]との連続性を意識すると理解しやすい。一方で、HGFの推定はモデル構造、事前分布、反応モデル、最適化法に依存するため、単純な強化学習モデルより自由度が高く、モデル比較と事前の妥当性確認が重要になる[3]。

### 4. 精神医学応用では「異常な信念更新」の分解に使われる

HGFは、精神症状を「誤った推論」や「異常な信念更新」として捉える研究で使われてきた。たとえばPowers、Mathys、Corlettは、パブロフ条件づけによって誘発される幻聴様知覚を調べ、幻覚経験や治療希求と、知覚的事前信念の重みづけとの関係を検討した[6]。この研究は、幻覚を単なる感覚入力の欠損ではなく、感覚証拠と事前信念の重みづけの問題として読む代表例である。

自閉スペクトラム症研究では、Lawson、Mathys、Reesが、変化する感覚環境で成人ASD群がvolatilityを過大推定するという仮説を検討した。Nature Neuroscience掲載ページでは、3レベルHGFが代替学習モデルより行動をよく説明したことも示されている[5]。日本語のJ-STAGE解説でも、ASDの認知特性を「不確実性そのもの」より「不確実性の変動性への対応」として読む文脈でHGFが紹介されている[8]。

### 5. 神経実装の議論では、階層的prediction errorが焦点になる

Iglesiasらは、感覚学習課題でHGFから得た階層的prediction errorをfMRI解析に用い、低次の感覚結果に関するprediction errorと、より高次の確率構造に関するprediction errorが異なる神経系と関係する可能性を示した[4]。ただし、この論文には2019年に解析上の訂正が出ており、結論を読むときは訂正情報も確認する必要がある[4]。

この種の研究は、HGFが単に行動を当てはめるだけでなく、trial-wiseな計算量を神経活動や生理指標に接続する道具であることを示す。一方で、fMRIや瞳孔などの指標から「この神経伝達物質がこのHGF量をコードしている」と直接断定するのは危険であり、複数モデル・複数指標による検証が必要である。

## 信頼できるソースの読み方

HGFの数理を確認する最優先ソースは、Mathysらの2011年原論文と2014年のHGF一般化・解説論文である[1][2]。特に、ガウスランダムウォーク、上位レベルによる分散制御、precision-weighted prediction error、perceptual modelとresponse modelの分離は、この2本を基準に読む。

実装と実務上の扱いは、TAPAS論文と公式リポジトリを確認するのがよい[3]。HGF Toolboxは便利だが、既定のモデルをそのまま使えばよいわけではない。課題がbinary input/binary responseなのか、連続入力なのか、反応モデルに何を置くのか、比較対象モデルを何にするのかを明示する必要がある。チュートリアル的な入口としては、Chris MathysによるYaleのHGFワークショップ資料も、必要な前提知識、HGF Toolbox、代表文献を確認する用途に使える[7]。

精神医学応用は、個別論文だけでなく、課題設計とモデル比較を見る。ASD、幻覚、感覚学習の論文はHGF応用の代表例だが、どれも「HGFが診断を確定する」研究ではない[4][5][6]。HGFで得たパラメータや軌跡が、症状、群差、生理指標、神経活動とどの程度頑健に対応するかを読むべきである。

## 日本語ソースで確認した点

日本語でHGFそのものを体系的に解説する一次資料は英語文献に比べて少ない。確認できた信頼できる日本語ソースでは、J-STAGE掲載の「自由エネルギー原理と計算論的精神医学」内で、MathysらのHGFが「データの背後にある階層的な不確実性の変動性を推論する手法」として紹介され、ASDや精神障害とvolatility推定を結びつける研究文脈が整理されている[8]。

また、勁草書房の『計算論的精神医学』は、精神障害を情報処理過程から読み解く日本語の基礎文献として位置づけられる[9]。KAKENの研究課題情報では、日本国内でもHGFを用いた時間順序判断シミュレーション実験など、HGF関連の学会発表が行われていたことを確認できる[10]。ただし、HGFの数式・推定手順・TAPASでの実装詳細は、現時点では英語の原論文・公式資料を主に参照する必要がある。

## 限界と未解決問題

- HGFパラメータは解釈しやすいが、課題設計と反応モデルに依存する。同じ $\omega$ や $\kappa$ でも、課題が違えば意味が変わりうる。
- volatilityの過大推定、priorの過大重みづけ、感覚precisionの低下は、行動データ上で似たパターンを生むことがある。HGFだけで完全に識別できるとは限らない。
- 精神医学応用では、群差が再現するか、個人予測に使えるか、治療反応や経過を予測できるかがまだ重要な検証課題である。
- HGFは「主観的に最適な学習」をモデル化できるが、その主観的最適性が生物学的機序や臨床症状にどう対応するかは、別途検証が必要である。
- HGFを使った神経画像研究では、モデル由来のtrial-wise regressorと神経活動の相関を、神経伝達物質の直接測定と混同しない注意が必要である。

## 次に学ぶべき概念

- ベイズ更新
- ガウスランダムウォーク
- 変分ベイズ
- 自由エネルギー最小化
- precisionとvariance
- prediction error
- learning rate
- volatility
- perceptual model / response model
- Bayesian model selection
- TAPAS HGF Toolbox
- generative embedding

## 関連ノート

- [[hierarchical modelとは何か]]

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` の「推論・学習・意思決定」候補に `[[Hierarchical Gaussian Filterの基礎]]` を追加。
- `[[volatility推定と精神症状]]`、`[[uncertaintyの種類]]`、`[[belief updatingの基礎]]`、`[[precision weightingの考え方]]` の中間に置くハブノートとして扱う。
- 将来「計算モデル」または「ベイズ学習モデル」のMOCを作る場合、HGF、強化学習、active inference、change point modelを並べて比較する節を作る。

## 参考文献

[1] Mathys, C., Daunizeau, J., Friston, K. J., & Stephan, K. E. (2011). A Bayesian Foundation for Individual Learning Under Uncertainty. *Frontiers in Human Neuroscience*, 5, 39. https://doi.org/10.3389/fnhum.2011.00039

[2] Mathys, C. D., Lomakina, E. I., Daunizeau, J., Iglesias, S., Brodersen, K. H., Friston, K. J., & Stephan, K. E. (2014). Uncertainty in perception and the Hierarchical Gaussian Filter. *Frontiers in Human Neuroscience*, 8, 825. https://doi.org/10.3389/fnhum.2014.00825

[3] Frässle, S., Aponte, E. A., Bollmann, S., Brodersen, K. H., Do, C. T., Harrison, O. K., et al. (2021). TAPAS: An Open-Source Software Package for Translational Neuromodeling and Computational Psychiatry. *Frontiers in Psychiatry*, 12, 680811. https://doi.org/10.3389/fpsyt.2021.680811 公式リポジトリ: https://github.com/translationalneuromodeling/tapas

[4] Iglesias, S., Mathys, C., Brodersen, K. H., Kasper, L., Piccirelli, M., den Ouden, H. E. M., & Stephan, K. E. (2013). Hierarchical Prediction Errors in Midbrain and Basal Forebrain during Sensory Learning. *Neuron*, 80(2), 519-530. https://doi.org/10.1016/j.neuron.2013.09.009 訂正: https://doi.org/10.1016/j.neuron.2019.03.001

[5] Lawson, R. P., Mathys, C., & Rees, G. (2017). Adults with autism overestimate the volatility of the sensory environment. *Nature Neuroscience*, 20, 1293-1299. https://doi.org/10.1038/nn.4615

[6] Powers, A. R., Mathys, C., & Corlett, P. R. (2017). Pavlovian conditioning-induced hallucinations result from overweighting of perceptual priors. *Science*, 357(6351), 596-600. https://doi.org/10.1126/science.aan3458

[7] Yale School of Medicine. Hierarchical Gaussian Filters (HGFs) for behavioral modelling in computational psychiatry. Chris Mathys workshop page. https://medicine.yale.edu/psychiatry/education/programs-and-initiatives/map/support/mathys

[8] 山下祐一. (2023). 自由エネルギー原理と計算論的精神医学. *人工知能*, 38(6), 833-840. https://www.jstage.jst.go.jp/article/jjsai/38/6/38_833/_article/-char/ja

[9] 国里愛彦・片平健太郎・沖村宰・山下祐一. (2019). 『計算論的精神医学: 情報処理過程から読み解く精神障害』勁草書房. ISBN 978-4-326-25131-5. https://www.keisoshobo.co.jp/book/b383336.html

[10] 科学研究費助成事業データベース. 深層学習を用いた精神疾患の計算論的検査・評価法の開発（KAKENHI-PUBLICLY-17H06039）. https://kaken.nii.ac.jp/ja/grant/KAKENHI-PUBLICLY-17H06039/

## 更新ログ

- 2026-04-30: 初版作成。MathysらのHGF原論文、2014年解説論文、TAPAS資料、精神医学応用、日本語ソースを確認して整理。
