---
title: "Bayesian inferenceの基礎"
description: "prior、likelihood、posterior、evidenceを、Bayesian brain・predictive coding・計算論的精神医学の文脈で整理する。"
aliases:
  - "Bayesian inference"
  - "ベイズ推論"
  - "ベイズ推定"
tags:
  - vault/計算論的精神医学
  - 種別/リサーチノート
research_question: "prior、likelihood、posterior、evidenceを精神医学でどう使うか。Bayesian brain、predictive coding、国内統計資料をどう接続して読むか。"
source_policy: "ベイズ推論の基礎は標準的教科書とBayesian brainレビュー、精神医学応用は計算論的精神医学・予測符号化・精神病モデルのレビュー、国内文脈はNCNP/J-STAGE/厚生労働省資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Bayesian inferenceの基礎

## このノートの問い

Bayesian inference、すなわちベイズ推論の基本語である prior、likelihood、posterior、evidence を、精神医学の読解に使える形で整理する。特に、Bayesian brain、predictive coding、計算論的精神医学では、これらが「脳が世界をどう推定するか」「症状をどの計算過程の偏りとして読むか」「臨床データや国内統計をどうモデル化するか」に関わる。

## 先に要点

- ベイズ推論は、観測前の仮説の重み prior と、観測データが各仮説のもとでどれだけ起こりやすいかを表す likelihood を掛け合わせ、観測後の仮説分布 posterior を得る枠組みである[1]。
- evidence は、あるモデルが観測データ全体をどれだけ説明できるかを表す正規化項であり、モデル比較や自由エネルギー原理では特に重要になる[1][3]。
- Bayesian brain 仮説では、脳は不確実な感覚入力を、事前知識と感覚証拠の統合として処理すると考える。ここで重要なのは「正しい答えを知っている脳」ではなく、「不確実性のもとで重みづけして推定する脳」である[2]。
- predictive coding では、脳は階層的な生成モデルで感覚入力を予測し、予測と入力のずれ、すなわち prediction error を減らす方向に知覚・学習・行動を更新すると考える[3]。
- 計算論的精神医学では、精神疾患を単なる診断名ではなく、推論、学習、価値評価、行動選択などの計算過程の変調として記述しようとする[4][5]。
- 精神病症状のモデルでは、prior の強さ、likelihood の信頼度、prediction error の precision weighting、posterior の更新様式の異常が、幻覚・妄想・確信の硬さなどを説明する候補として議論されている[6][7]。
- 国内では、NCNPなどが計算論的精神医学を、精神障害の生物学的知見と行動・症状レベルを橋渡しする研究方略として位置づけている[8][9]。
- 厚生労働省資料では、2020年の精神疾患を有する総患者数は約615万人、外来患者数は約586万人と整理されており、精神医学モデルは個人内メカニズムだけでなく集団レベルのベースレートや疾患構成を踏まえて読む必要がある[10]。

## 背景

精神医学で「ベイズ的に考える」と言うとき、少なくとも三つのレベルが混ざりやすい。

第一に、統計モデルとしてのベイズ推論である。これは、症状尺度、行動課題、脳画像、疫学データなどから、個人差や疾患群差を推定する方法である。第二に、脳の計算理論としてのベイズ推論である。これは、脳が感覚入力の原因を推定し、世界についての内部モデルを更新しているという見方である[2][3]。第三に、症状理解の比喩または機構モデルとしてのベイズ推論である。これは、たとえば妄想を「証拠を無視する誤り」と単純化せず、どの prior が強いのか、どの sensory evidence が過大評価されるのか、どの prediction error が信頼されるのか、と分解して考える使い方である[6][7]。

この三つを区別しないと、「脳は本当に数式を計算しているのか」「ベイズ推論なら何でも説明できるのではないか」「診断に直結するのか」という混乱が起こる。実用上は、ベイズ推論を、症状を一つの原因で説明する道具ではなく、仮説・証拠・不確実性・更新を明示するための共通語彙として使うのが安全である。

## 基本概念

ベイズの定理は、離散的な仮説 \(H\) とデータ \(D\) について次のように書ける。

$$
P(H \mid D) = \frac{P(D \mid H)P(H)}{P(D)}
$$

それぞれの項は次のように読む。

| 用語 | 数式 | 基本的な意味 | 精神医学での読み替え |
|---|---:|---|---|
| prior | \(P(H)\) | データを見る前の仮説の重み | 過去経験、発達歴、身体状態、文化的文脈、既存信念、疾患のベースレート |
| likelihood | \(P(D \mid H)\) | 仮説が正しいとき、そのデータがどれだけ起こりやすいか | 感覚入力、症状報告、行動課題データ、検査所見が、ある状態・モデルでどれだけ説明されるか |
| posterior | \(P(H \mid D)\) | データを見た後の仮説の重み | 新しい経験や検査後に更新された信念、診断仮説、個人の内部モデル |
| evidence | \(P(D)\) | データ全体の起こりやすさ、正規化項 | あるモデルがデータをどれだけ全体として説明するか。モデル比較や自由エネルギーの文脈で重要 |

連続パラメータ \(\theta\) については、よく次の形で書く。

$$
p(\theta \mid D) = \frac{p(D \mid \theta)p(\theta)}{p(D)}
$$

実務では、分母の evidence を直接計算せず、次の比例関係で扱うことが多い。

$$
p(\theta \mid D) \propto p(D \mid \theta)p(\theta)
$$

ただし、evidence は「省略してよい不要物」ではない。モデルAとモデルBのどちらが同じデータをよく説明するかを見るとき、また自由エネルギー原理で「モデルの証拠を最大化する」と述べるとき、evidence は中心概念になる[1][3]。

## 主要論点

### 1. prior は「偏見」ではなく、推論に必要な初期条件である

精神医学で prior という語を使うと、「思い込み」「先入観」のように聞こえることがある。しかしベイズ推論での prior は、観測データだけでは決まらない不確実な問題を解くための初期分布である[1]。たとえば、曖昧な音声を聞いたとき、過去の言語経験や文脈が知覚に影響する。これは誤りとは限らない。むしろ、ノイズの多い世界で素早く推定するためには、prior は不可欠である[2]。

精神医学的には、prior は症状を「本人の誤った考え」として裁く語ではなく、どの経験・身体状態・学習履歴・社会的文脈が現在の推定を安定化させているかを見るための語である。たとえば、脅威が高い環境で形成された prior は、別の環境では過剰警戒として現れるかもしれない。

### 2. likelihood は「証拠の量」ではなく、仮説のもとでのデータの起こりやすさである

likelihood は、データそのものの強さではなく、「仮説 \(H\) が正しいとしたら、このデータ \(D\) はどれだけ起こりやすいか」を表す。精神医学では、同じ症状報告でも、うつ病、双極性障害、PTSD、身体疾患、薬物影響、睡眠不足、社会的ストレスなど、複数の生成仮説のもとで likelihood が異なる。

脳の推論に読み替えると、likelihood は感覚入力の信頼度に近い。感覚が曖昧でノイズが大きいとき、prior の影響は相対的に大きくなる。逆に、感覚証拠が明瞭で信頼できるとき、posterior はデータ側に寄りやすい。この重みづけは、predictive coding では precision weighting と深く関係する[3][6][7]。

### 3. posterior は「結論」ではなく、次の prior になる

posterior は観測後の分布であり、点推定だけではない。重要なのは、posterior が次の推論の prior になることである。精神症状を考えるときも、ある経験で形成された確信が、次の経験を解釈する prior になる。したがって、信念の硬さや更新されにくさは、「一回の誤推論」よりも、逐次的な posterior-to-prior の連鎖として捉える方が整理しやすい。

この点は既存ノートの [[belief updatingの基礎]] と接続する。belief updating は、posterior がどの程度、どの速度で、どの証拠に応じて変化するかを見る概念である。

### 4. evidence はモデル比較と自由エネルギー原理で効いてくる

evidence \(P(D)\) は、単純なベイズの定理では分母として扱われるため、初学者には見落とされやすい。しかし、モデルそのものを比較する場合には重要になる。あるモデルが少数のパラメータで広いデータを説明できるなら evidence は高くなりやすい。一方、複雑すぎるモデルは、特定データには合っても汎化しにくい。

FristonとKiebelのpredictive coding論文では、脳が階層的な生成モデルを使って感覚入力の原因を推定し、自由エネルギーを最小化することでモデル証拠の下限を高める、という形で議論される[3]。つまり evidence は、単なる統計用語ではなく、「いまの内部モデルが世界をどれだけ説明できるか」という問いにつながる。

### 5. Bayesian brain と predictive coding は同じではないが近い

Bayesian brain は、脳が不確実性のもとで prior と sensory evidence を統合するという広い仮説である[2]。predictive coding は、そのような推論を階層的な予測と prediction error のやりとりとして実装する候補である[3]。

したがって、Bayesian brain は「何を解いているか」に近く、predictive coding は「どう実装されうるか」に近い。精神医学ではこの区別が重要である。幻覚や妄想をベイズ的に説明するとき、「prior が強い」と言うのか、「likelihood の precision が高すぎる」と言うのか、「prediction error の重みづけが異常」と言うのかで、実験課題も治療仮説も変わる[6][7]。

### 6. 精神医学では、診断名ではなく計算過程を明示する

計算論的精神医学は、精神疾患を「異常な計算」として単純に置き換える試みではない。Montagueらは、精神疾患を複数階層の異常な計算として特徴づける必要を述べ、行動データ、神経データ、モデルを結びつける方向を示した[4]。Adams、Huys、Roiserも、精神疾患理解に数理モデルを導入する意義と限界を整理している[5]。

実際の読解では、次のように分けるとよい。

- 症状: 幻覚、妄想、不安、抑うつ、強迫、無快感など
- 課題: 知覚判断、報酬学習、社会的推論、内受容感覚、注意課題など
- 計算量: prior、likelihood、posterior、prediction error、precision、learning rate、volatility など
- 神経候補: 皮質階層、ドーパミン、NMDA受容体、前頭線条体系、内受容ネットワークなど
- 臨床文脈: 発症段階、薬物治療、心理療法、生活環境、文化的意味づけなど

### 7. 国内統計資料は prior ではなく、母集団文脈として読む

厚生労働省の令和6年版厚生労働白書は、2020年の精神疾患を有する総患者数を約615万人、外来患者数を約586万人と示している[10]。これは個人の症状メカニズムを直接説明する prior ではない。しかし、精神疾患がどれほど一般的で、どの疾患群が外来医療で多いかを把握する母集団文脈として重要である。

臨床推論では、ベースレートを無視すると、珍しい仮説を過大評価したり、逆に少数派の症状を見落としたりする。研究計画でも、患者数、疾患構成、医療利用の偏りは、サンプル設計と外的妥当性に関わる。したがって、国内統計は「個人の prior」ではなく、「研究者・臨床家が持つべき母集団の背景分布」として読むのがよい。

## 信頼できるソースの読み方

この主題では、ソースを四層に分けて読む。

第一層は、ベイズ統計の標準教科書である。ここでは prior、likelihood、posterior、evidence の定義を確認する[1]。第二層は、Bayesian brain と predictive coding の主要レビュー・理論論文である。これらは脳を推論機械として見る理論的骨格を与える[2][3]。第三層は、計算論的精神医学と精神病症状への応用レビューである。ここでは、モデルがどの症状・課題・神経機構に接続されているかを確認する[4][5][6][7]。第四層は、日本国内の研究機関・学会誌・公的統計である。ここでは、日本語圏での概念の使われ方、研究領域の位置づけ、患者数などの社会的背景を確認する[8][9][10]。

注意点として、Bayesian brain や predictive coding は強力な統一語彙だが、個別の症状を一対一で説明する確定理論ではない。特に「妄想は強すぎる prior」「幻覚は prior overweighting」といった短い説明は入口としては便利だが、実際には課題、症状、発症段階、薬物、注意、社会的文脈によってモデルが変わる[6][7]。

## 日本語ソースで確認した点

NCNPの計算論的精神医学研究室は、脳における知覚・認知を計算として捉え、情報処理プロセスを数理モデル化する研究手法を精神医学に応用する領域として計算論的精神医学を説明している[8]。同資料では、精神障害の生物学的知見と行動・症状レベルの臨床像を橋渡しする病態メカニズムの説明を目標にしており、predictive coding を統合失調症や自閉スペクトラム症などのシステムレベル理解に用いる方向が示されている[8]。

J-STAGE掲載の山下論文は、計算論的精神医学を、精神医学における計算理論と知能モデルの役割という国内研究文脈で整理している[9]。国内語彙としては、「計算論的精神医学」「予測符号化」「数理モデル」「病態メカニズム」という言い方が確認できる。

厚生労働省資料では、精神疾患を有する外来患者数の推移や疾患別内訳が整理され、令和6年版厚生労働白書では2020年の精神疾患を有する総患者数・外来患者数が示されている[10]。この情報はベイズ推論そのものの根拠ではないが、精神医学で prior やベースレートを扱う際に、国内の母集団背景を確認する資料として有用である。

## 限界と未解決問題

- ベイズ推論の数式は明確だが、脳がどの近似アルゴリズムでそれを実装しているかは一意に決まらない。
- predictive coding は階層的な知覚・行動の説明として有力だが、すべての精神症状を同じメカニズムで説明できるわけではない[7]。
- prior の強さ、likelihood の precision、posterior の更新、evidence 最大化は互いに関連するため、行動データだけから一つの原因に分解するのは難しい。
- 精神医学の診断名は異質性が大きい。同じ統合失調症、うつ病、不安症でも、計算パラメータが同じとは限らない[5]。
- 国内統計は母集団背景を与えるが、個人内の計算過程を直接示すものではない。統計資料と認知課題・神経データを混同しない必要がある。
- evidence や自由エネルギーは理論的に重要だが、臨床研究でどの観測データに対してどのモデルの evidence を比較するのかを明示しないと、説明が抽象的になりやすい。

## 次に学ぶべき概念

- prediction error
- precision weighting
- belief updating
- predictive coding
- free-energy principle
- active inference
- generative model
- hierarchical Bayesian model
- model evidence
- Bayesian model comparison
- learning rate
- volatility / uncertainty
- aberrant salience
- computational phenotype

## 関連ノート

- [[Bayesian brain仮説]]
- [[mentalizingとBayesian inference]]

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` に、本ノート `Bayesian inferenceの基礎` を「基礎概念」または「理論モデル」系の項目として追加候補にする。
- `belief updatingの基礎`、`prediction errorの基礎`、`precision weightingの考え方` と並べて、Bayesian brain / predictive coding の入口ノートとして配置する候補。
- 将来 `predictive codingの基礎`、`free-energy principleの基礎`、`active inferenceの基礎` が作成されたら、本ノートからそれらへ内部リンクを追加する候補。

## 参考文献

[1] Gelman, A., Carlin, J. B., Stern, H. S., Dunson, D. B., Vehtari, A., & Rubin, D. B. (2013). *Bayesian Data Analysis* (3rd ed.). CRC Press. Official book page: http://www.stat.columbia.edu/~gelman/book/

[2] Knill, D. C., & Pouget, A. (2004). The Bayesian brain: The role of uncertainty in neural coding and computation. *Trends in Neurosciences*, 27(12), 712-719. https://doi.org/10.1016/j.tins.2004.10.007

[3] Friston, K., & Kiebel, S. (2009). Predictive coding under the free-energy principle. *Philosophical Transactions of the Royal Society B: Biological Sciences*, 364(1521), 1211-1221. https://doi.org/10.1098/rstb.2008.0300

[4] Montague, P. R., Dolan, R. J., Friston, K. J., & Dayan, P. (2012). Computational psychiatry. *Trends in Cognitive Sciences*, 16(1), 72-80. https://doi.org/10.1016/j.tics.2011.11.018

[5] Adams, R. A., Huys, Q. J. M., & Roiser, J. P. (2016). Computational Psychiatry: towards a mathematically informed understanding of mental illness. *Journal of Neurology, Neurosurgery & Psychiatry*, 87(1), 53-63. https://doi.org/10.1136/jnnp-2015-310737

[6] Adams, R. A., Stephan, K. E., Brown, H. R., Frith, C. D., & Friston, K. J. (2013). The computational anatomy of psychosis. *Frontiers in Psychiatry*, 4, 47. https://doi.org/10.3389/fpsyt.2013.00047

[7] Sterzer, P., Adams, R. A., Fletcher, P., Frith, C., Lawrie, S. M., Muckli, L., Petrovic, P., Uhlhaas, P., Voss, M., & Corlett, P. R. (2018). The predictive coding account of psychosis. *Biological Psychiatry*, 84(9), 634-643. https://doi.org/10.1016/j.biopsych.2018.05.015

[8] 国立精神・神経医療研究センター 神経研究所 疾病研究第七部. 計算論的精神医学研究室. https://www.ncnp.go.jp/nin/guide/r7/lab/lab02.html

[9] 山下 祐一. (2022). 計算論的精神医学：精神医学における計算理論と知能モデルの役割と展望. *日本神経回路学会誌*, 29(2), 37-40. https://doi.org/10.3902/jnns.29.37

[10] 厚生労働省. 令和6年版厚生労働白書－こころの健康と向き合い、健やかに暮らすことのできる社会に－（本文）; 図表1-2-1 精神疾患を有する外来患者数の推移（疾患別内訳）. https://www.mhlw.go.jp/stf/wp/hakusyo/kousei/23/index.html / https://www.mhlw.go.jp/stf/wp/hakusyo/kousei/23/backdata/01-01-02-01.html

## 更新ログ

- 2026-04-30: 初稿作成。Bayesian inferenceの4要素、Bayesian brain、predictive coding、計算論的精神医学、国内統計資料を接続して整理した。
