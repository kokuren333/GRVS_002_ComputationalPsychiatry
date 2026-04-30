---
title: "hierarchical modelとは何か"
description: "低次感覚から高次信念まで階層的に推論するモデルを、統計的な階層ベイズモデル、脳の階層的生成モデル、予測符号化、計算論的精神医学の症状仮説に分けて整理する。"
aliases:
  - "hierarchical model"
  - "階層モデル"
  - "階層的モデル"
  - "階層的生成モデル"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
  - テーマ/予測処理
  - テーマ/ベイズ推論
research_question: "低次感覚から高次信念まで階層的に推論するモデルを整理し、症状がどの階層で生じるかを考える。Bayesian hierarchical model と predictive coding 資料を確認する。"
source_policy: "統計的階層ベイズモデルは Stan 公式資料と Gelman らの教科書情報、脳の階層的生成モデルは Friston と HGF、精神症状への応用は predictive coding / psychosis の主要レビューと実験論文、日本語資料はJ-STAGE・医学書院・国内専門家資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# hierarchical modelとは何か

## このノートの問い

`hierarchical model` は、統計では「個体・群・母集団のようにパラメータを階層化して部分プーリングするモデル」を指し、脳科学・計算論的精神医学では「低次感覚、文脈、自己、世界観のような複数階層が互いに制約しながら推論する生成モデル」を指すことが多い。このノートでは、両者を混同せずに接続し、幻覚・妄想・不安などの症状を「どの階層の prior、likelihood、prediction error、precision の問題として見るのか」という読み方を整理する。

## 先に要点

- 統計的な Bayesian hierarchical model は、観測データ、個体差パラメータ、群レベル分布、ハイパーパラメータを階層化し、完全プーリングと個別推定の中間である部分プーリングを行うモデルである[1][2]。
- 予測符号化や自由エネルギー原理でいう hierarchical model は、感覚入力の原因を推論する階層的生成モデルであり、上位階層は下位階層を予測し、下位階層は予測誤差を上位へ返す[3][4]。
- 低次階層は音・光・身体感覚などの短時間で具体的な特徴を扱い、高次階層は文脈、原因、自己帰属、社会的意味、信念の安定性を扱うと考えると理解しやすい[3][5]。
- 症状を読むときは「幻覚は低次、妄想は高次」と単純に切るより、低次の prediction error、階層間 precision、上位 prior の固定化が時間をかけて相互作用する、と見るほうが安全である[6][7]。
- Hierarchical Gaussian Filter は、刺激確率の変化だけでなく、その変化しやすさ、つまり volatility も上位階層で推定する代表的な階層ベイズ学習モデルである[5]。
- 日本語資料でも、予測符号化は内部モデル、予測誤差、階層性、能動的推論と結びつけて紹介されており、MMN研究では階層的予測符号化の神経基盤が検討されている[8][9]。
- 計算論的精神医学では、階層モデルは診断名を直接置き換えるものではなく、同じ症状を「感覚階層」「文脈階層」「信念階層」「行為・身体階層」のどこで説明するかを明示するための作業台である[10]。

## 背景

hierarchical model という語は、文脈によって意味が少し変わる。統計学では、複数の学校、患者、被験者、試行、地域のようにデータが入れ子構造を持つとき、それぞれを完全に同じとも、完全に別々とも扱わず、共通の母集団分布から来た関連する単位として推定するモデルを指す[1][2]。この意味での階層モデルは、少数データの個体推定が極端になりすぎることを避け、集団情報を借りるための道具である。

一方、predictive coding / active inference の文脈では、脳そのものが階層的生成モデルを使って感覚入力の原因を推論している、という仮説を指す。Friston は、階層的動的モデルでは上位レベルの出力が下位レベルへの入力や制約になり、その階層構造が経験的 prior を作ると整理した[3]。この発想では、知覚は外界を受動的に写す過程ではなく、上位予測と下位入力の誤差を反復的に減らす推論過程になる[4]。

計算論的精神医学で hierarchical model が重要なのは、精神症状が一つの階層だけで起こるとは限らないからである。幻聴には低次聴覚特徴、内言、自己帰属、社会的意味、脅威信念が絡む。妄想には知覚的違和感、異常サリエンス、説明仮説、反証への鈍感さ、対人文脈が絡む。階層モデルは、この複数水準を一つの図式に並べるための語彙になる[6][7]。

## 基本概念

### 統計的な階層ベイズモデル

統計的な階層ベイズモデルでは、個々の観測 $y_{ij}$ が個体または群 $j$ のパラメータ $\theta_j$ から生成され、その $\theta_j$ 自体も上位の母集団分布から生成される、と書ける。

$$
y_{ij} \sim p(y \mid \theta_j)
$$

$$
\theta_j \sim p(\theta \mid \phi)
$$

$$
\phi \sim p(\phi)
$$

ここで $\phi$ は群全体の平均や分散などのハイパーパラメータである。Stan User's Guide は、階層回帰を「完全に全データをプールする推定」と「各レベルを別々に推定する推定」の中間として説明し、プーリングの程度はデータと階層 prior によって決まると述べている[1]。この部分プーリングの発想は、被験者ごとの学習率や precision を推定する計算論的精神医学でも重要である。

### 脳の階層的生成モデル

脳科学でいう階層的生成モデルでは、上位階層が「下位階層にどのような入力が来るはずか」を予測し、下位階層が「実際の入力との差」を prediction error として返す。単純化すると、ある階層での誤差は次のように表せる。

$$
\varepsilon_l = \mu_{l-1} - \hat{\mu}_{l-1}(\mu_l)
$$

ここで $\mu_l$ は階層 $l$ の隠れ原因の推定、$\hat{\mu}_{l-1}(\mu_l)$ は上位階層から予測される下位状態である。重要なのは、誤差そのものではなく、precision で重みづけされた誤差である。

$$
\tilde{\varepsilon}_l = \Pi_l \varepsilon_l
$$

precision は不確実性の逆数であり、どの誤差をどれだけ信じるかを決める。したがって階層モデルでは、「入力が強いか」だけでなく、「その入力または誤差にどの階層で高い信頼度が割り当てられたか」が問題になる[4][5]。

### 階層の例

計算論的精神医学で作業仮説として使うなら、階層は次のように置ける。

| 階層 | 扱うもの | 症状仮説で見る点 |
|---|---|---|
| 低次感覚 | 音量、ピッチ、輪郭、身体信号、局所的変化 | 感覚 prediction error、MMN、過敏性、内受容感覚の誤差 |
| 知覚対象 | 声、顔、物体、身体状態、行為結果 | 曖昧入力が何として知覚されるか、幻覚、錯覚 |
| 文脈・状態 | 場面、相手の意図、環境の volatility | 不確実性推定、学習率、脅威予測、状況解釈 |
| 自己・行為 | 自分が生成した感覚か、外部由来か | sensory attenuation、作為体験、内言の外部帰属 |
| 高次信念 | 世界観、自己評価、被害的説明、信念の固定 | 妄想、抑うつ的信念、反証情報の扱い |

この表は神経解剖そのものではなく、症状を読むための作業用の階層である。実際の脳では皮質階層、視床、海馬、基底核、内受容ネットワーク、神経修飾系が絡むため、きれいな五段ピラミッドに還元できない。

## 主要論点

### 1. 「Bayesian hierarchical model」と「脳の階層モデル」は同じではない

Bayesian hierarchical model は、まず統計モデルである。たとえば患者ごとの学習率を推定するとき、各患者の学習率を個別に推定すると不安定になりやすい。そこで、患者ごとのパラメータが集団分布から来ると仮定し、集団平均と個体差を同時に推定する。このとき階層化は、データ構造と推定を安定化するための方法である[1][2]。

脳の hierarchical model は、脳が世界の原因を階層的に推論しているという機構仮説である。ここでの階層化は、感覚特徴から文脈・信念まで、抽象度と時間スケールの異なる原因を同時に推定するための構造である[3][4]。

両者は別物だが、接続できる。研究者は統計的階層ベイズモデルを使って、被験者ごとの perceptual prior、learning rate、volatility 推定、precision weighting を推定する。その推定値を、脳内の階層推論の個人差や症状差と対応づけようとする。ここで、統計モデルの階層と脳内モデルの階層を混同しないことが重要である。

### 2. 低次感覚から高次信念まで、階層は時間スケールも変える

低次感覚階層は、ミリ秒から秒単位の変化を扱う。音が変わった、視覚輪郭がずれた、心拍が強い、といった局所的な差分である。高次階層は、分から時間、日、年単位の安定した仮説を扱う。あの人は敵意を持っている、自分は危険にさらされている、自分には価値がない、といった信念である。

Hierarchical Gaussian Filter は、この時間スケールの違いを理解するのに便利である。HGFでは、下位階層が刺激や状態の値を推定し、上位階層がその値の変化しやすさ、つまり volatility を推定する。Mathys らは、HGFを不確実性の複数形を扱うための階層的ベイズモデルとして位置づけ、任意の階層数への拡張を説明している[5]。この枠組みでは、症状は「入力の推定」だけでなく「環境がどれだけ変わりやすいと見積もるか」の異常としても読める。

### 3. 症状はどの階層で生じるのか

症状を階層で読むとき、まず「現象として見える階層」と「原因として仮定する階層」を分ける必要がある。

幻覚は知覚階層の症状として現れる。たとえば声が聞こえる。しかし、その原因仮説は複数ありうる。低次聴覚ノイズの precision が高すぎる、聴覚 prior が強すぎる、内言の自己帰属が弱い、文脈階層が「声があるはずだ」と制約している、などである。Powers らの条件づけ幻覚研究は、知覚 prior の過重が幻覚様知覚に関わる可能性を示した[7]。

妄想は高次信念階層の症状として現れる。だが、初期には低次または中間階層の異常な prediction error やサリエンスが材料になりうる。Adams らは精神病症状を false inference として扱い、信念や予測誤差の precision 割り当て異常を中心に置いた[6]。Sterzer らも、精神病の predictive coding 説明では、prior precision、sensory precision、prediction error precision の階層的バランスを見る必要があると整理している[7]。

不安は、外界の脅威階層だけでなく内受容感覚階層にまたがる。動悸や息苦しさの prediction error が高く重みづけられ、それを上位の脅威信念が説明し、回避行動によって反証機会が減る、という循環がありうる。したがって「不安は高次認知の問題」とだけ見るより、身体信号、注意、文脈、信念の階層連結として見るほうが実用的である。

### 4. precision は階層間の交通整理である

階層モデルで最も重要なのは、どの階層が勝つかを決める precision である。感覚入力の precision が高いと、上位予測は修正されやすい。上位 prior の precision が高いと、感覚入力はその prior に沿って解釈されやすい。環境 volatility の precision が変わると、学習率や信念更新速度が変わる。

このため、同じ「幻覚」でも、感覚 precision 低下によって prior が勝っている場合と、低次誤差の異常な salience から上位説明が作られる場合では、モデルの読みが違う。同じ「妄想」でも、異常な prediction error に対する説明仮説として形成される段階と、反証情報の precision が低く見積もられて固定化する段階では、違う階層を見ていることになる[6][7]。

### 5. 階層モデルは症状を一対一対応させる地図ではない

「低次感覚の異常が幻覚、高次信念の異常が妄想」と覚えると分かりやすいが、実際には不十分である。幻覚には高次 prior が関わり、妄想には低次の違和感や prediction error が関わる。強迫症の不確実性、不安の身体感覚、うつ病の自己信念、依存症の価値更新も、複数階層の連結で読む必要がある。

したがって階層モデルは、症状を箱に入れる分類表ではなく、「どの階層のどの量を仮定しているのか」を明示するためのチェックリストとして使うのがよい。

## 信頼できるソースの読み方

このテーマでは、ソースを四種類に分けて読む。

第一に、統計的階層モデルの資料である。Stan User's Guide や Gelman らの教科書資料は、完全プーリング、非プーリング、部分プーリング、ハイパーパラメータの考え方を確認するために使う[1][2]。これは脳の理論ではなく、研究データを推定するための統計基盤である。

第二に、脳の階層的生成モデルの理論資料である。Friston の階層的動的モデル論文は、階層モデルがどのように経験的 prior を誘導し、脳の推論機械という見方につながるかを確認する資料である[3]。Rao and Ballard は、視覚皮質での top-down prediction と bottom-up prediction error という予測符号化の古典的出発点として読む[4]。

第三に、実験データに接続する階層学習モデルである。HGF は、不確実性、volatility、trial-wise learning を扱う代表的なモデルで、計算論的精神医学で被験者ごとの推定を行うときの入口になる[5]。

第四に、精神症状への適用である。Adams ら、Sterzer ら、Powers らは、精神病症状、precision、prior、prediction error を結ぶ主要資料として扱える[6][7]。ただし、これらは強い理論的枠組みであり、個別症状や治療方針を直接決める資料ではない。

## 日本語ソースで確認した点

日本語資料では、岡本の「予測符号化と能動的推論による認知と意思決定」が、内部モデル、階層性、トップダウン予測、ボトムアップ感覚入力、能動的推論を日本語で結びつけて説明している[8]。これは、predictive coding を日本語で導入する資料として有用である。

小松のJ-STAGE論文は、予測符号化の重要な特徴である階層性の神経基盤がまだ十分には分かっていないこと、MMNが統合失調症などのバイオマーカーとして予測符号化の枠組みで議論されることを確認できる[9]。つまり、日本語圏でも「階層的予測符号化」と臨床神経生理の接点は明示されているが、症状階層を直接モデル化する資料は英語文献ほど多くない。

山下のJ-STAGE資料は、計算論的精神医学を、脳の情報処理プロセスを数理モデルで表し、精神疾患の病態理解や治療法開発を目指す領域として位置づけている[10]。本ノートでは、日本語資料を国内の用語確認と研究文脈の確認に使い、理論の細部は国際的な査読論文で補った。

## 限界と未解決問題

- 階層は便利な比喩だが、実際の脳は単純な上から下へのピラミッドではない。再帰結合、側方結合、視床、海馬、基底核、身体、環境が関わる。
- 統計的階層モデルで推定したパラメータが、そのまま脳内階層の実体を表すとは限らない。モデル比較、パラメータ回復、外的妥当性が必要である。
- 症状と階層は一対一対応しない。幻覚、妄想、不安、強迫、抑うつ的信念はいずれも複数階層の相互作用として現れうる。
- predictive coding は広い理論なので、どの階層の prior、likelihood、prediction error、precision を測ったのかを明示しないと後づけ説明になりやすい。
- 日本語資料では、Bayesian hierarchical model と predictive coding を計算論的精神医学の症状階層として統合的に解説する資料はまだ限られる。

## 次に学ぶべき概念

- Bayesian hierarchical model
- partial pooling
- 階層的生成モデル
- predictive coding / 予測符号化
- 自由エネルギー原理
- active inference / 能動的推論
- Hierarchical Gaussian Filter
- volatility 推定
- precision weighting
- sensory attenuation
- aberrant salience
- model comparison と parameter recovery

## 関連ノート

- [[Hierarchical Gaussian Filterの基礎]]

## MOC更新候補

- `MOC｜計算論的精神医学.md` の「理論モデル」に「hierarchical modelとは何か」を追加候補。
- `MOC｜計算論的精神医学.md` の「推論・学習・意思決定」に「Bayesian hierarchical model」「Hierarchical Gaussian Filter」「volatility 推定」を並べる候補。
- `MOC｜計算論的精神医学.md` の「症状・疾患モデル」から、幻覚・妄想・不安を本ノートの「階層別に症状を読む」観点へ接続する候補。
- 保存先整理時は `10_理論モデル/` または `20_推論・学習・意思決定/` 相当のディレクトリ候補。

## 参考文献

[1] Stan Development Team. Stan User's Guide: Hierarchical logistic regression / hierarchical regression. https://mc-stan.org/docs/2_31/stan-users-guide/hierarchical-logistic-regression.html

[2] Gelman, A., Hill, J., & Vehtari, A. (2020). *Regression and Other Stories*. Cambridge University Press. https://www.cambridge.org/highereducation/books/regression-and-other-stories/DD20DD6C9057118581076E54E40C372C

[3] Friston, K. (2008). Hierarchical Models in the Brain. *PLOS Computational Biology*, 4(11), e1000211. https://doi.org/10.1371/journal.pcbi.1000211

[4] Rao, R. P. N., & Ballard, D. H. (1999). Predictive coding in the visual cortex: a functional interpretation of some extra-classical receptive-field effects. *Nature Neuroscience*, 2, 79-87. https://doi.org/10.1038/4580

[5] Mathys, C. D., Lomakina, E. I., Daunizeau, J., Iglesias, S., Brodersen, K. H., Friston, K. J., & Stephan, K. E. (2014). Uncertainty in perception and the Hierarchical Gaussian Filter. *Frontiers in Human Neuroscience*, 8, 825. https://doi.org/10.3389/fnhum.2014.00825

[6] Adams, R. A., Stephan, K. E., Brown, H. R., Frith, C. D., & Friston, K. J. (2013). The computational anatomy of psychosis. *Frontiers in Psychiatry*, 4, 47. https://doi.org/10.3389/fpsyt.2013.00047

[7] Sterzer, P., Adams, R. A., Fletcher, P., Frith, C., Lawrie, S. M., Muckli, L., Petrovic, P., Uhlhaas, P., Voss, M., & Corlett, P. R. (2018). The predictive coding account of psychosis. *Biological Psychiatry*, 84(9), 634-643. https://doi.org/10.1016/j.biopsych.2018.05.015

[8] 岡本仁. (2019). 予測符号化と能動的推論による認知と意思決定. *生体の科学*, 70(1), 43-47. https://doi.org/10.11477/mf.2425200946

[9] 小松三佐子. (2023). マーモセットの脳における階層的予測符号化の時空間構造. *臨床神経生理学*, 51(3), 120-125. https://doi.org/10.11422/jscn.51.120

[10] 山下祐一. (2022). 計算論的精神医学：精神医学における計算理論と知能モデルの役割と展望. *The Brain & Neural Networks*, 29(2), 37-40. https://doi.org/10.3902/jnns.29.37

## 更新ログ

- 2026-04-30: 初版作成。Bayesian hierarchical model、predictive coding、HGF、精神病の階層的推論モデル、日本語の予測符号化・計算論的精神医学資料を確認。
