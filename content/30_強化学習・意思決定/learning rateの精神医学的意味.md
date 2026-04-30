---
title: "learning rateの精神医学的意味"
description: "learning rateを、不安・うつ・妄想形成におけるbelief updatingと強化学習研究の橋渡し概念として整理する。"
aliases:
  - "learning rate"
  - "学習率"
  - "belief updating"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
  - 主題/強化学習
  - 主題/belief-updating
research_question: "新しい情報からどれだけ学ぶかを表すlearning rateは、不安、うつ、妄想形成にどう関わるのか。"
source_policy: "計算論的精神医学のレビュー、系統的レビュー、メタ解析、主要原著、日本語の学会・公的研究機関系資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# learning rateの精神医学的意味

## このノートの問い

新しい情報からどれだけ学ぶかを表す learning rate は、不安、うつ、妄想形成にどう関わるのか。特に、belief updating 研究と強化学習（reinforcement learning; RL）研究をつなげて、どの主張が比較的強く、どこがまだ仮説段階なのかを整理する。

## 先に要点

learning rate は、予測と実際のずれである prediction error を、次の信念・価値推定へどれだけ反映するかを表す重みである。単純なRLでは、たとえば $V_{t+1}=V_t+\alpha\delta_t$ の $\alpha$ が learning rate になる[1]。

精神医学的には、learning rate は「新しい証拠に開かれているか」そのものではなく、環境の不確実性、報酬/罰の価、課題設計、意思決定ノイズと一緒に推定される潜在パラメータとして読む必要がある[2][3]。

不安では、罰や脅威から学びやすいという軸と、環境が揮発的になったときに learning rate を柔軟に上げ下げできないという軸が重要である。高い特性不安の参加者は、安定環境と揮発環境に応じた更新量の調整が弱いと報告された[4]。

うつでは、単に「learning rateが低い」とまとめるより、報酬からの学習、罰からの学習、報酬感受性、意思決定の一貫性を分ける方がよい。気分・不安障害のメタ解析では、患者群で罰 learning rate が高く、報酬 learning rate がわずかに低いというシミュレーションベースの所見が示された[3]。

妄想形成では、learning rate は「証拠をどれだけ更新に使うか」に加えて、「その予測誤差をノイズではなく世界の変化として扱うか」という volatility 推定と結びつく。精神病性体験では、無関係な情報への過剰更新、環境揮発性の過大推定、または重要な変化への鈍さが、モデルや課題により異なる形で議論されている[2][5][6]。

## 背景

計算論的精神医学は、脳や行動を数理モデルで記述し、生物学的水準と症状・行動水準の説明ギャップを埋めようとする分野である[7][8]。この分野では、抑うつ気分、不安、妄想といった臨床現象を、直接「気持ち」だけで説明するのではなく、知覚・学習・意思決定のどの計算過程が変調しているかとして表す。

learning rate は、その中でも使いやすいが誤解されやすい概念である。高い learning rate は、直近の情報に大きく反応することを意味する。これは、変化の速い環境では適応的だが、ノイズの多い環境では過剰反応になる。低い learning rate は、過去の推定を保ちやすいことを意味する。これは安定環境では有利だが、環境が変わったときには古い信念に固着しやすい。

## 基本概念

### 固定learning rate

最も単純なRLモデルでは、価値推定 $V_t$ は prediction error $\delta_t$ によって更新される。

$$
V_{t+1}=V_t+\alpha\delta_t
$$

ここで $\alpha$ が learning rate である。$\alpha$ が大きいほど直近の結果を強く反映し、$\alpha$ が小さいほど推定はゆっくり変わる[1]。

### 動的learning rate

人間の学習では、learning rate は固定値とは限らない。環境が安定していれば、偶然の外れ値に振り回されないよう更新を小さくする方がよい。環境が変化しやすければ、古い推定を早く捨てるため更新を大きくする方がよい。Hierarchical Gaussian Filter（HGF）などの階層ベイズモデルでは、prediction error の精度重みが動的 learning rate に相当し、環境が揮発的だと推定されるほど prediction error の影響が強くなる[6]。

### belief updatingとの関係

belief updating は、世界についての信念を新しい証拠で更新する過程である。RLの learning rate は価値や行動選択に関わることが多いが、belief updating 研究では、報酬価値だけでなく「世界の状態」「他者の意図」「刺激と結果の関係」などの信念更新も扱う。2023年の系統的レビューは、精神病、不安、うつの研究を横断し、うつでは報酬の価に応じた更新の偏り、精神病と不安では揮発性下の更新困難が目立つと整理している[2]。

## 主要論点

### 不安: 脅威から学ぶ速さと、揮発性への適応

不安に関する learning rate 研究は、少なくとも二つに分けて読む必要がある。第一は、罰・脅威・否定的結果をどれだけ強く学ぶかである。気分・不安障害のメタ解析では、患者群で罰 learning rate が高いという結果が示され、否定的出来事が行動や期待を強く変えやすい可能性が提案された[3]。

第二は、環境の安定性に応じて learning rate を調整できるかである。Browning らの原著研究では、低い特性不安の参加者は安定環境と揮発環境に応じて予測更新を調整したが、高い特性不安の参加者ではその調整が弱かった[4]。これは「不安だから常に学習率が高い」という単純な話ではなく、「今は変化を学ぶべき場面か、ノイズとして捨てるべき場面か」の推定が症状と関わることを示す。

### うつ: 報酬からの学習、罰からの学習、報酬感受性を分ける

うつ病のRL研究では、報酬予測誤差信号、期待価値、報酬感受性、モデルベース/モデルフリー学習など複数のレベルが扱われてきた[9]。したがって「うつでは learning rate が低い」と一行でまとめると粗すぎる。

むしろ、報酬からの learning rate が低いのか、罰からの learning rate が高いのか、そもそも報酬を主観的に価値あるものとして扱いにくいのかを分ける必要がある。Pike と Robinson のメタ解析では、従来型メタ解析では研究間の課題・モデル差が大きく一貫した単一 learning rate 差は明確でなかったが、シミュレーションベースの共通空間では患者群の罰 learning rate 上昇と報酬 learning rate の小さな低下が推定された[3]。これは、うつの否定的バイアスを「嫌な出来事から過剰に学び、よい出来事からは相対的に学びにくい」と表現できる可能性を示すが、臨床診断にそのまま使える段階ではない。

### 妄想形成: 予測誤差、精度、volatility

妄想に関する計算論的説明では、prediction error とその精度重みづけが中心概念になる。異常な prediction error が生じると、本来は無関係な出来事にも意味があるように感じられ、その説明として信念が形成・固定されるというモデルが提案されてきた[5]。その後のレビューでは、単に prediction error が大きいか小さいかではなく、予測誤差と既存信念の相対的な精度、すなわち「どちらを信頼するか」が重要だと整理されている[5]。

精神病性体験における動的 belief updating のレビューは、重要な変化をノイズとして過小評価する場合と、ランダムな出来事を世界の変化として過大評価する場合の両方が理論的・実証的に関連づけられていると述べる[6]。統合失調症や妄想傾向では、ノイズと環境変化の区別に失敗し、belief updating の増大や volatility の過大推定が示される研究がある一方、陽性症状との相関はまだ十分に一貫していない[6]。

### 共通する読み方

不安、うつ、妄想形成を横断すると、learning rate は「学びすぎ」対「学ばなさすぎ」の一軸ではなく、少なくとも次の組み合わせとして読む方がよい。

- valence: 報酬から学ぶのか、罰・脅威から学ぶのか。
- volatility: 環境が変わる場面で更新を上げられるか、安定場面で下げられるか。
- precision: prediction error と既存信念のどちらを信頼するか。
- decision noise: 学習ではなく選択の一貫性や探索性が変わっているだけではないか。
- task/model dependence: 課題とモデルが違えば、同じ learning rate という名前でも意味が変わる。

## 信頼できるソースの読み方

このテーマでは、単一の有名論文より、系統的レビューとメタ解析を強く扱うのが安全である。belief updating については、精神病・不安・うつを横断した Gibbs-Dean らの系統的レビューを中心に置いた[2]。気分・不安障害のRLパラメータについては、JAMA Psychiatry の Pike と Robinson の系統的レビュー/メタ解析を中心に置いた[3]。

原著論文は、主張の具体例として扱う。Browning らの不安研究は、揮発環境で learning rate を調整するという論点の代表例として有用である[4]。妄想形成については、prediction error モデルの更新版レビューと、psychosis の動的 belief updating レビューを組み合わせた[5][6]。

注意点は、learning rate が直接観測値ではなく、モデルと課題から推定される潜在変数だという点である。異なる課題、異なる事前分布、異なる推定法、異なるパラメータ化をまたぐと、同じ「learning rate」でも比較が難しくなる[2][3][6]。

## 日本語ソースで確認した点

日本語では、learning rate と不安・うつ・妄想を直接横断するレビューは限られる。確認できた範囲では、山下祐一による日本語概説が、計算論的精神医学を「脳における情報処理プロセスを数理モデルで表現することで神経・精神疾患の病態理解・治療法の開発を目指す」領域として説明している[7]。脳科学辞典の項目も、データ駆動型アプローチと理論駆動型アプローチを分け、強化学習モデルやベイズ推論モデルが行動データの背後にある抽象的演算過程の理解に使われると整理している[8]。

また、日本語の強化学習×計算論的精神医学の例としては、依存症研究を対象にした解説があり、強化学習モデルが精神疾患の行動特徴を数理的に記述する枠組みとして紹介されている[10]。ただし、本ノートの主題である不安・うつ・妄想の learning rate については、英語圏のレビュー・原著で補う必要がある。

## 限界と未解決問題

第一に、learning rate は診断カテゴリに一対一対応しない。不安、うつ、精神病性症状は併存しやすく、同じ診断名の中にも報酬学習、脅威学習、揮発性推定の異なるプロファイルがありうる[2][3]。

第二に、モデル同定の問題がある。learning rate の違いに見えるものが、実際には逆温度、報酬感受性、探索、注意、疲労、課題理解の違いを反映している可能性がある。Pike と Robinson がシミュレーションメタ解析を導入したのも、研究ごとの課題・モデル差をそのまま統合する難しさがあったためである[3]。

第三に、妄想形成では「更新が高すぎる」と「信念が固定される」が一見矛盾する。計算論的には、初期には異常な prediction error や volatility 推定により無関係な出来事を過剰に意味づけ、その後は形成された説明信念や高精度の prior が反証を弱く扱う、という時間的段階の違いとして考える必要がある[5][6]。

第四に、臨床応用はまだ発展途上である。learning rate は治療標的候補や症状理解の語彙として有用だが、現時点では個人診断や治療選択を単独で決めるバイオマーカーとして扱うべきではない。

## 次に学ぶべき概念

- prediction error
- reward prediction error
- precision weighting
- volatility
- expected uncertainty と unexpected uncertainty
- Hierarchical Gaussian Filter
- Bayesian belief updating
- model-based / model-free reinforcement learning
- inverse temperature
- negative affective bias

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `MOC｜計算論的精神医学` の「推論・学習・意思決定」に本ノートを追加する候補。
- 「症状・疾患モデル」に、不安、うつ、妄想形成を横断する belief updating ノートとして追加する候補。
- 保存先候補: バッチ整理時に `推論・学習・意思決定/` または `症状・疾患モデル/` 配下へ移動を検討。

## 参考文献

[1] Sutton, R. S., & Barto, A. G. (2018). *Reinforcement Learning: An Introduction* (2nd ed.). MIT Press. https://mitpress.mit.edu/9780262039246/reinforcement-learning/

[2] Gibbs-Dean, T., Katthagen, T., Tsenkova, I., Ali, R., Liang, X., Spencer, T., & Diederen, K. (2023). Belief updating in psychosis, depression and anxiety disorders: A systematic review across computational modelling approaches. *Neuroscience & Biobehavioral Reviews, 147*, 105087. https://doi.org/10.1016/j.neubiorev.2023.105087

[3] Pike, A. C., & Robinson, O. J. (2022). Reinforcement Learning in Patients With Mood and Anxiety Disorders vs Control Individuals: A Systematic Review and Meta-analysis. *JAMA Psychiatry, 79*(4), 313-322. https://doi.org/10.1001/jamapsychiatry.2022.0051

[4] Browning, M., Behrens, T. E., Jocham, G., O'Reilly, J. X., & Bishop, S. J. (2015). Anxious individuals have difficulty learning the causal statistics of aversive environments. *Nature Neuroscience, 18*, 590-596. https://doi.org/10.1038/nn.3961

[5] Corlett, P. R., Honey, G. D., & Fletcher, P. C. (2016). Prediction error, ketamine and psychosis: An updated model. *Journal of Psychopharmacology, 30*(11), 1145-1155. https://doi.org/10.1177/0269881116650087

[6] Katthagen, T., Fromm, S., Wieland, L., & Schlagenhauf, F. (2022). Models of Dynamic Belief Updating in Psychosis-A Review Across Different Computational Approaches. *Frontiers in Psychiatry, 13*, 814111. https://doi.org/10.3389/fpsyt.2022.814111

[7] 山下祐一. (2019). 計算論的精神医学：脳の数理モデルを用いて精神疾患の病態に迫る. *日本生物学的精神医学会誌, 30*(3), 114-116. https://doi.org/10.11249/jsbpjjpp.30.3_114

[8] 山下祐一. (2021). 計算論的精神医学. *脳科学辞典*. https://doi.org/10.14931/bsd.9924

[9] Chen, C., Takahashi, T., Nakagawa, S., Inoue, T., & Kusumi, I. (2015). Reinforcement learning in depression: A review of computational research. *Neuroscience & Biobehavioral Reviews, 55*, 247-267. https://doi.org/10.1016/j.neubiorev.2015.05.005

[10] 加藤郁佳, 下村寛治, 森田賢治. (2022). 強化学習を用いた依存症の計算論的精神医学研究. *日本神経回路学会誌, 29*(2), 52-64. https://doi.org/10.3902/jnns.29.52

## 更新ログ

- 2026-04-30: 初版作成。belief updating、RL、不安、うつ、妄想形成の主要レビューと日本語概説を確認。
