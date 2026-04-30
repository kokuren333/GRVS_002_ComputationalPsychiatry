---
title: "Bayesian brain仮説"
description: "脳を外界の隠れた原因を推論する確率モデルとして見る考え方を、予測符号化・自由エネルギー原理・精神症状との接続から整理する。"
aliases:
  - "Bayesian brain"
  - "ベイズ脳仮説"
  - "ベイジアンブレイン仮説"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
research_question: "脳を外界の原因を推論する確率モデルとして見る考え方を整理し、精神症状との接続を説明する。Friston、Knill & Pouget、関連レビューを確認する。"
source_policy: "計算論的神経科学・計算論的精神医学の一次論文とレビューを主軸にし、Knill & Pouget、Rao & Ballard、Friston、Pougetら、Adamsら、Sterzerらを確認した。日本語資料はJ-STAGE掲載の計算論的精神医学・予測符号化・精神症レビューを補助線として用いた。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Bayesian brain仮説

## このノートの問い

Bayesian brain仮説とは、脳を「外界そのものを受け取る装置」ではなく、「感覚入力を手がかりに、その入力を生んだ外界や身体内の原因を確率的に推論する装置」と見る考え方である。このノートでは、Knill & Pouget の不確実性表現、Rao & Ballard の予測符号化、Friston の階層的生成モデル・自由エネルギー原理をつなぎ、精神症状、特に幻覚・妄想・精神症との接続を整理する。

## 先に要点

- Bayesian brain仮説の中心は、脳が感覚入力 $y$ から隠れた原因 $x$ を推論し、事前分布 $p(x)$、尤度 $p(y \mid x)$、事後分布 $p(x \mid y)$ を使うような計算として知覚・行為を説明する点にある[1]。
- Knill & Pouget は、知覚や運動制御で不確実性を扱うには、脳が単一値ではなく確率分布として情報を表現する必要がある、という「Bayesian coding hypothesis」を整理した[1]。
- 予測符号化では、上位階層が下位階層の活動を予測し、下位階層からは予測と入力の差である prediction error が返る。Rao & Ballard は視覚皮質モデルで、この枠組みがフィードバック予測とフィードフォワード誤差信号として実装できることを示した[2]。
- Friston の階層的生成モデルと自由エネルギー原理は、Bayesian brainを、知覚・行為・学習が予測誤差または変分自由エネルギーを減らす過程だと見る広い枠組みに置き直す[3][4]。
- 精神症状との接続では、幻覚や妄想を「異常な推論」として単純に片づけるのではなく、prior、likelihood、prediction error、precision weighting のどの階層・時点・モダリティが変化しているかを分けて読む必要がある[7][8]。
- 計算論的精神医学では、この仮説は診断名の置き換えではなく、症状・行動・神経データを同じ計算量で結ぶための作業仮説として有用である[9][10]。

## 背景

古典的な知覚観では、感覚器が外界の情報を取り込み、脳がそれを処理して表象を作る、という流れが強調されやすい。Bayesian brain仮説はこの向きを反転させる。脳は受動的に入力を読むだけでなく、外界や身体内状態についての仮説を先に持ち、その仮説が感覚入力をどれだけよく説明するかを評価しながら更新する。

この考え方の神経科学的な入口の一つが、Knill & Pouget のレビューである。彼らは、感覚判断や運動制御で人間の振る舞いがしばしばベイズ最適に近いこと、そしてそのためには脳が不確実性を確率分布として表現し利用する必要があることを論じた[1]。その後、Rao & Ballard の予測符号化モデル、Friston の階層的生成モデル、自由エネルギー原理が、同じ発想を皮質階層・神経実装・行為まで広げた[2][3][4]。

精神医学で重要なのは、この枠組みが「症状は非合理な誤作動である」という粗い説明に留まらない点である。幻覚、妄想、不安、強迫、抑うつなどは、世界についての推論、予測誤差の重みづけ、信念更新、行為による感覚入力の制御がどこで偏るかという問いに変換できる。これは[[計算論的精神医学の全体像]]や[[精神症状を計算過程として見るとは何か]]の基礎になる。

## 基本概念

### ベイズ推論としての知覚

観測された感覚入力を $y$、外界の隠れた原因を $x$ とすると、ベイズ推論は次の形で表せる。

$$
p(x \mid y) = \frac{p(y \mid x)p(x)}{p(y)}
$$

ここで $p(x)$ は事前分布、$p(y \mid x)$ は「原因 $x$ があるとき入力 $y$ がどれくらい生じやすいか」を表す尤度、$p(x \mid y)$ は入力を見た後の事後分布である。知覚をこの形で見ると、脳は「入力に対応する正解」を読むのではなく、「この入力を最もよく説明する原因は何か」を不確実性つきで推論していることになる[1]。

### 生成モデル

生成モデルとは、隠れた原因がどのように感覚入力を生むかについてのモデルである。Friston の階層的モデルでは、上位階層の状態が下位階層の状態や入力を生成・予測し、各階層で予測と実入力のズレが計算される[3]。この見方では、脳内モデルは単なる記憶ではなく、「もし世界がこうなら、どのような感覚入力が来るはずか」を作るモデルである。

### prediction error

prediction error は、予測と実際の入力の差である。予測符号化では、上位から下位へ予測が送られ、下位から上位へ予測誤差が送られる[2]。prediction error は[[prediction errorの基礎]]、感覚入力側の誤差は[[感覚予測誤差と知覚]]と直接つながる。

### precision

precision は不確実性の逆数として扱われる。ガウス分布なら分散 $\sigma^2$ の逆数 $\pi = 1/\sigma^2$ として表せる。予測誤差が同じ大きさでも、それが信頼できる誤差なのか、ノイズの多い誤差なのかで学習や知覚への影響は変わる。したがって、重要なのは単なる prediction error ではなく、precision-weighted prediction error である[4][7]。これは[[precision weightingの考え方]]と[[uncertaintyの種類]]の中心概念である。

### 自由エネルギー原理

Friston の自由エネルギー原理は、脳や生物が感覚入力の驚き、より正確にはその上界である変分自由エネルギーを減らすように知覚・学習・行為を組織化するという枠組みである[4]。2010年のレビューでは、自由エネルギー原理は知覚・行為・学習を統一的に扱う脳理論として整理されており、Bayesian brainはその中の推論面を強調した見方として読める[6]。ここでは、知覚はモデル更新、行為は入力を予測に合うよう変える過程として理解される[4][6]。

## 主要論点

### 1. Bayesian brain仮説は「脳が数式を解いている」という主張ではない

この仮説は、ニューロンが明示的にベイズの公式を記号操作しているという意味ではない。むしろ、行動・神経活動・知覚判断を説明する水準で、脳の処理がベイズ推論に近い形式を持つとモデル化できる、という主張である[1][5]。Pougetらのレビューは、脳が確率分布を表現し確率的推論を行うことを示す行動・生理学的証拠が増えた一方、神経回路でそれがどう実装されるかには未解決点が多いと整理している[5]。

### 2. 予測符号化はBayesian brain仮説の実装候補である

Bayesian brain仮説は広い考え方であり、予測符号化はその代表的な実装候補である。Rao & Ballard の視覚モデルでは、上位階層からのフィードバックが下位活動を予測し、フィードフォワード信号は予測残差として働く[2]。Friston の階層的モデルでは、この構造がより一般化され、知覚だけでなく学習や行為のモデルにも拡張される[3][4]。

### 3. 精神症状は「誤った内容」より「誤った重みづけ」として読める

精神症状との接続で重要なのは、異常な信念内容だけではなく、その信念がどれほど強く保持されるか、どの入力がどれほど重く扱われるかである。Adamsらは、精神症を false inference / false belief として扱い、特に belief の precision、sensory attenuation、active inference の異常を論じた[7]。この観点では、妄想は単に「間違った考え」ではなく、予測誤差や事前信念の重みづけが変化した結果としての[[belief updatingの基礎]]の障害として読める。

### 4. 幻覚と妄想は同じ異常から単純には出ない

Sterzerらのレビューは、精神症の predictive coding account を整理しつつ、幻覚と妄想が同じ方向の異常だけで説明できるとは限らないと強調している[8]。幻覚では、知覚的 prior が過大に重みづけられる場合がある一方、妄想では sensory data や prediction error の異常な salience、または prior precision の低下が関与しうる[8]。したがって、[[幻覚と予測処理]]と[[妄想とbelief updating]]は同じBayesian brain枠組みの中に置けるが、同一の単純モデルで説明し切るべきではない。

### 5. 計算論的精神医学では橋渡し仮説として使う

日本語の計算論的精神医学レビューでは、精神疾患を脳の情報処理過程の異常として数理モデル化し、神経・行動・症状の間を結ぶことが領域の目的として説明されている[9]。また、精神症を計算論の枠組みで読む国内レビューでも、予測、予測誤差、予測精度の相互作用から症状を考える方向が示されている[10]。Bayesian brain仮説は、診断を置き換える理論ではなく、臨床現象を検証可能な計算量に分解するための作業言語である。

## 信頼できるソースの読み方

このテーマでは、強いソースは次の順で読むとよい。

1. Knill & Pouget のような概念レビューで、不確実性表現とBayesian coding hypothesisの射程を確認する[1]。
2. Rao & Ballard、Friston のようなモデル論文で、予測符号化・階層的生成モデル・自由エネルギー原理の関係を見る[2][3][4]。
3. Pougetらのレビューで、確率表現が行動・神経生理のどこまで支持され、どこが未解決かを確認する[5]。
4. Adamsら、Sterzerらの精神症レビューで、精神症状への応用がどの程度理論・実証・臨床推論にまたがっているかを分ける[7][8]。
5. 日本語資料は、国内での用語、臨床精神医学との接続、研究領域としての位置づけを確認する補助線として読む[9][10]。

注意点は、Bayesian brain仮説、predictive coding、active inference、自由エネルギー原理を同義語として扱わないことである。これらは重なるが、説明範囲と主張の強さが異なる。特に精神症状への応用では、概念的に魅力的な説明と、実験的に支持された説明を分けて読む必要がある。

## 日本語ソースで確認した点

山下のJ-STAGEレビューでは、計算論的精神医学が、脳における情報処理を数理モデルで表現し、精神疾患の病態理解や治療法開発を目指す領域として整理されている[9]。これはBayesian brain仮説を、単なる認知科学上の比喩ではなく、精神疾患研究のモデル化手法として位置づけるうえで重要である。

また、2025年の国内レビューでは、精神症を予測、予測誤差、予測精度の相互作用から読む計算論的枠組みが示されている[10]。日本語資料は英語圏の中核レビューほど網羅的ではないが、国内臨床・研究文脈で「予測符号化」「計算論的精神医学」「精神症」がどう接続されているかを確認する用途には有用である。

## 限界と未解決問題

- Bayesian brain仮説は非常に広いため、何でも説明できる理論に見えやすい。検証するには、どの課題、どの階層、どのパラメータが変化するという具体的予測に落とす必要がある。
- 「priorが強い」「precisionが低い」といった表現は便利だが、対象が知覚的 prior なのか、自己モデルなのか、社会的信念なのか、身体内感覚なのかで意味が変わる。
- 精神症では、幻覚と妄想が共起しやすい一方で、同じ計算異常から同時に出るとは限らない[8]。
- 自由エネルギー原理は統一的だが抽象度が高い。臨床データに接続するには、行動課題、神経指標、症状評価、モデル比較を組み合わせる必要がある。
- Bayesian brain仮説は患者本人の経験を消すものではない。むしろ、主観的経験を「なぜそのように確信され、知覚され、行為に結びつくのか」という機構的問いに翻訳する道具として使うべきである。

## 次に学ぶべき概念

- predictive coding
- active inference
- 自由エネルギー原理
- generative model
- hierarchical Bayesian inference
- precision weighting
- prediction error
- sensory attenuation
- aberrant salience
- belief updating
- model comparison
- computational phenotyping

## 関連ノート

- [[Bayesian inferenceの基礎]]
- [[uncertaintyの種類]]
- [[mentalizingとBayesian inference]]

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` の「理論モデル」候補に「Bayesian brain仮説」を追加。
- 同MOCの「推論・学習・意思決定」候補に「Bayesian inference」「prediction error」「precision weighting」「belief updating」を並べる。
- 同MOCの「症状・疾患モデル」候補から「幻覚と予測処理」「妄想とbelief updating」「Bayesian brain仮説」を相互参照できるようにする。

## 参考文献

[1] Knill, D. C., & Pouget, A. (2004). The Bayesian brain: The role of uncertainty in neural coding and computation. *Trends in Neurosciences, 27*(12), 712-719. https://doi.org/10.1016/j.tins.2004.10.007

[2] Rao, R. P. N., & Ballard, D. H. (1999). Predictive coding in the visual cortex: A functional interpretation of some extra-classical receptive-field effects. *Nature Neuroscience, 2*, 79-87. https://doi.org/10.1038/4580

[3] Friston, K. (2008). Hierarchical models in the brain. *PLOS Computational Biology, 4*(11), e1000211. https://doi.org/10.1371/journal.pcbi.1000211

[4] Friston, K. (2009). The free-energy principle: A rough guide to the brain? *Trends in Cognitive Sciences, 13*(7), 293-301. https://doi.org/10.1016/j.tics.2009.04.005

[5] Pouget, A., Beck, J. M., Ma, W. J., & Latham, P. E. (2013). Probabilistic brains: Knowns and unknowns. *Nature Neuroscience, 16*, 1170-1178. https://doi.org/10.1038/nn.3495

[6] Friston, K. (2010). The free-energy principle: A unified brain theory? *Nature Reviews Neuroscience, 11*, 127-138. https://doi.org/10.1038/nrn2787

[7] Adams, R. A., Stephan, K. E., Brown, H. R., Frith, C. D., & Friston, K. J. (2013). The computational anatomy of psychosis. *Frontiers in Psychiatry, 4*, 47. https://doi.org/10.3389/fpsyt.2013.00047

[8] Sterzer, P., Adams, R. A., Fletcher, P., Frith, C., Lawrie, S. M., Muckli, L., Petrovic, P., Uhlhaas, P., Voss, M., & Corlett, P. R. (2018). The predictive coding account of psychosis. *Biological Psychiatry, 84*(9), 634-643. https://doi.org/10.1016/j.biopsych.2018.05.015

[9] 山下祐一. (2019). 計算論的精神医学：脳の数理モデルを用いて精神疾患の病態に迫る. *日本生物学的精神医学会誌, 30*(3), 114-116. https://doi.org/10.11249/jsbpjjpp.30.3_114

[10] 山下祐一. (2025). 精神症（サイコーシス）の精神病理学を計算論の枠組みで解剖する. *日本生物学的精神医学会誌, 36*(3), 105-108. https://doi.org/10.11249/jsbpjjpp.36.3_105

## 更新ログ

- 2026-04-30: 初版作成。Knill & Pouget、Rao & Ballard、Friston、Pougetら、Adamsら、Sterzerらの英語文献と、山下の日本語J-STAGEレビューを確認して整理。
