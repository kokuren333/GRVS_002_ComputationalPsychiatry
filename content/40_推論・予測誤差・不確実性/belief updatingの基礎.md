---
title: "belief updatingの基礎"
description: "新しい証拠で信念を更新する過程を、Bayes更新、学習率、prediction error、Bayesian cognition、精神病研究と接続して整理する。"
aliases:
  - "belief updating"
  - "信念更新"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
research_question: "新しい証拠で信念を更新する過程は、Bayes更新、学習率、prediction error、Bayesian cognition、精神病研究の中でどう接続されるか。"
source_policy: "認知科学・計算論的精神医学として、Bayesian cognitionのチュートリアル/レビュー、変動環境での学習率研究、predictive coding/free-energyの主要論文、精神病圏belief updatingのレビュー、公的な日本語精神保健資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# belief updatingの基礎

## このノートの問い

新しい証拠で信念を更新する過程を、Bayes更新、学習率、prediction errorと接続して整理する。特に、Bayesian cognitionでは「信念」を確率分布として扱うこと、精神病研究では「証拠をどれだけ重く見るか」「予測誤差をどの精度で扱うか」の異常が妄想・幻覚・不安定な推論のモデルとして議論されることを確認する。

## 先に要点

- belief updatingとは、現在の信念を新しい観察・フィードバック・証拠に応じて変える過程である。Bayes更新では、事前信念、尤度、事後信念の関係として表現される[1]。
- 認知科学のBayesian cognitionでは、脳や行動が本当に厳密なBayes計算をしているというより、「不確実性を含む情報をどう統合すればよいか」を定式化する規範モデルとしてBayesを使う[1][2]。
- 実験課題では、belief updatingはしばしば「予測誤差に学習率を掛けて信念を動かす」delta-ruleで近似される。学習率は、新しい証拠をどれだけ信じるかを表す重みである[3]。
- prediction errorは「予測と実際の観察の差」であり、予測符号化や自由エネルギー原理では、知覚・学習・行動を駆動する中心量として扱われる[4]。
- ただし、大きなprediction errorは常に「大きく更新すべき」という意味ではない。環境が本当に変わったのか、単なるノイズなのかを区別する必要があり、その区別が学習率を調整する[3]。
- 精神病研究では、妄想や幻覚を「異常なprediction error」「事前信念と感覚証拠の精度バランスの異常」「環境変化とノイズの区別の困難」として説明するモデルが提案されている[5][6][7]。
- 近年の系統的レビューでは、精神病圏では不安定・変動環境でのbelief updating、特にvolatilityや無関係な情報への更新の問題が繰り返し検討されているが、課題・モデル・症状指標の異質性が大きく、単純な一方向の結論には注意が必要である[7][8]。

## 背景

「信念」は日常語では強い確信や思想を指すことが多いが、計算論的精神医学ではより広く「世界の状態についての推定」として扱う。たとえば「次に報酬が出る確率」「相手が敵意を持っている確率」「聞こえた音が外界由来か内的経験か」といった推定も信念である。

Bayesian cognitionの発想では、観察は曖昧でノイズを含むため、認知システムは事前信念と新しい証拠を重みづけして統合する必要がある[1][2]。このとき重要なのは、「何を信じるか」だけでなく、「どの程度確かだと思っているか」である。強い事前信念を持つ場合、同じ証拠でも更新量は小さくなる。一方、新しい証拠が信頼できると見なされる場合、更新量は大きくなる。

精神病研究でbelief updatingが重要になるのは、妄想や幻覚が単に「誤った内容」ではなく、「証拠の扱い方」「確信の形成」「反証への反応」「予測誤差の重みづけ」と関係する可能性があるからである[5][6]。厚生労働省の一般向け資料でも、統合失調症の陽性症状として幻覚や妄想が説明され、妄想は周囲が訂正しても受け入れにくい考えとして記述されている[10]。計算論的には、この「訂正しにくさ」は、反証となる証拠がどのように重みづけられるかという問題として再記述できる。

## 基本概念

### Bayes更新

Bayes更新は、事前信念と観察データから事後信念を得る規則である。

$$
P(H \mid D) = \frac{P(D \mid H)P(H)}{P(D)}
$$

ここで、$H$ は仮説、$D$ はデータ、$P(H)$ は事前確率、$P(D \mid H)$ は尤度、$P(H \mid D)$ は事後確率である。belief updatingの文脈では、$P(H)$ が「観察前の信念」、$P(H \mid D)$ が「観察後の信念」に対応する[1]。

重要なのは、Bayes更新では証拠そのものだけでなく、事前信念と証拠の信頼性が更新量を左右することである。たとえば同じ一回の失敗でも、「普段は安定している機械の偶然のエラー」と見るか、「機械が故障した証拠」と見るかで更新量は違う。

### prediction error

prediction errorは、予測と実際の観察との差である。単純化すると次のように書ける。

$$
\delta_t = o_t - \hat{o}_t
$$

ここで、$o_t$ は時点 $t$ の観察、$\hat{o}_t$ は予測である。prediction errorが大きいほど「今の信念では観察をうまく説明できない」ことを意味する。ただし、prediction errorが大きい理由は少なくとも二つある。環境が変わった場合と、環境は変わっていないがノイズの大きい観察が出た場合である[3]。

### 学習率

実験課題では、Bayes更新をそのまま計算する代わりに、次のようなdelta-ruleでbelief updatingを近似することが多い。

$$
b_{t+1} = b_t + \alpha_t \delta_t
$$

$b_t$ は現在の信念、$\delta_t$ はprediction error、$\alpha_t$ は学習率である。学習率が高いほど、新しい証拠に大きく反応する。学習率が低いほど、既存の信念を保ちやすい[3]。

変動環境では、最適な学習率は固定ではない。環境が急に変わった可能性が高いときは学習率を上げ、単なるノイズが多いだけなら学習率を下げる方がよい[3]。この区別は、精神病研究でいう「無関係な刺激を過度に意味づける」「反証に十分反応しない」「不安定に信念が揺れる」といった現象を整理する足場になる。

### 精度・不確実性

Bayesian cognitionとpredictive codingでは、信念や感覚証拠の「精度」も重要である。精度は不確実性の逆数に近い概念で、どの情報源をどれだけ信頼するかを決める重みとして働く[2][4]。事前信念の精度が高すぎると、新しい証拠が入りにくい。感覚証拠やprediction errorの精度が高く見積もられすぎると、ノイズにも過剰に更新する。

日本語の自由エネルギー原理解説でも、推論や学習は予測誤差を最小化するように神経活動・シナプス結合を更新する過程として説明され、precisionの重要性が精神医学や認知発達との関連で論じられている[9]。

## 主要論点

### 1. Bayes更新とdelta-ruleは対立ではなく、粒度の違う表現である

Bayes更新は、信念を確率分布として更新する規範的な表現である。一方、delta-ruleは、実験データに当てはめやすい低次元の近似表現である。Nassarらの変動環境課題では、人間の更新量がprediction errorだけでなく、環境変化の可能性や過去の類似観察の蓄積に応じて変わることが示され、Bayesianな更新をdelta-rule風に近似できることが示された[3]。

したがって、「Bayes更新か、学習率モデルか」と二分するより、Bayes更新の考え方を、行動データに当てはめられる学習率やprediction errorの形に落とすと理解しやすい。

### 2. prediction errorは「驚き」だが、更新すべき証拠とは限らない

prediction errorは「予想外だった」ことを表す。しかし、予想外の観察には、意味のある環境変化と、たまたま出たノイズが混ざる。変動環境で適応的に学ぶには、この二つを区別しなければならない[3]。

精神病研究で重要なのは、この区別の失敗が二方向に現れうる点である。一方では、ノイズや偶然を環境変化として扱いすぎると、無関係な出来事に意味を見いだしやすくなる。もう一方では、強い事前信念が反証を取り込まない場合、信念は硬直化する。どちらも「belief updatingの異常」だが、同じメカニズムとは限らない[5][7]。

### 3. 精神病モデルでは、prediction errorそのものだけでなくprecisionの割り当てが焦点になる

Corlettらは、妄想形成を異常なprediction errorに基づく連合学習として論じ、その後の更新モデルではprediction errorの精度や事前信念の精度も含めて考える必要があると整理している[5]。Adamsらの「computational anatomy of psychosis」も、精神病症状を誤った推論・信念として扱い、Bayes-optimalな知覚・行動の枠組みでprecisionの異常を中心に据える[6]。

この観点では、妄想は「単に間違った信念」ではなく、「どのprediction errorを信頼し、どの事前信念を維持し、どの証拠を反証として扱うか」の重みづけ問題として記述される。

### 4. 精神病圏の実証研究は、課題とモデルの異質性に注意が必要である

Katthagenらのレビューは、精神病圏のdynamic belief updating研究を、強化学習、完全Bayes型モデル、Hierarchical Gaussian Filter、change point detectionなど複数のモデルにまたがって整理している[7]。全体として、統合失調症や妄想傾向では、ノイズと環境変化の区別に関わるパフォーマンス低下、volatilityの過大推定、不要な情報への更新などが報告されるが、課題・サンプル・症状指標の違いが大きい[7]。

また、精神病・抑うつ・不安を横断した系統的レビューでは、精神病と不安では変動環境での更新適応が問題になりやすく、抑うつでは報酬価に応じた更新の異常が目立つと整理されている[8]。ただし、これは診断名だけで単純に分類できるという意味ではなく、belief updatingを症状横断的な計算過程として見る必要があるという示唆である[8]。

### 5. 「妄想はBayes更新の失敗」と言い切るのは粗い

Bayesian cognitionは便利な枠組みだが、精神症状を一つの式に還元できるわけではない。妄想には内容、確信度、苦痛、社会的文脈、生活機能、薬理学的要因、発達歴が関わる。厚生労働省の資料も、統合失調症では幻覚・妄想だけでなく、陰性症状、考えの混乱、対人関係や生活への影響、治療継続の重要性を説明している[10]。

したがって、belief updatingモデルは「症状の全説明」ではなく、「証拠と信念の重みづけを測るための計算論的レンズ」と位置づけるのが安全である。

## 信頼できるソースの読み方

このテーマでは、ソースを三層に分けて読むとよい。

第一に、Bayesian cognitionの基礎資料である。Vincentのチュートリアルは、Bayesianモデルを認知・知覚研究にどう使うかを初学者向けに整理している[1]。KnillとPougetは、不確実性を神経表象・計算の中心に置くBayesian brain仮説を整理している[2]。これらは「belief updatingとは何か」を理解する土台として強い。

第二に、学習率とprediction errorの実験研究である。Nassarらは、変動環境で人間がprediction errorと環境変化の可能性に応じて更新量を調整することを示し、Bayesianな更新をdelta-ruleの形で近似する橋渡し資料として有用である[3]。

第三に、精神病研究のレビューと理論論文である。Corlettら、Adamsら、Katthagenら、精神病・抑うつ・不安を横断した系統的レビューは、belief updating、prediction error、precision、volatilityを精神症状研究へ接続する主要資料である[5][6][7][8]。

日本語資料は、計算論的精神医学そのものの解説は英語文献より少ない。そのため、日本語では自由エネルギー原理・予測符号化の解説、および統合失調症の公的な症状説明を確認し、計算論的な細部は英語レビューで補った[9][10]。

## 日本語ソースで確認した点

日本語ソースでは、J-STAGE上の日本神経回路学会誌「自由エネルギー原理入門」特集を確認した。磯村の解説は、自由エネルギー原理を「感覚入力の予測しにくさを最小化するように内部モデルおよび行動を最適化する」考えとして説明し、予測符号化では推論・学習を予測誤差最小化として扱う点を明示している[9]。同特集にはprecisionを精神医学や認知発達との関連で扱う解説も含まれており、日本語で概念を確認する入口として有用である[9]。

また、厚生労働省の一般向け統合失調症資料では、幻覚・妄想・考えの混乱・陰性症状・治療継続の重要性が説明されている[10]。この資料は計算論的モデルの根拠ではないが、症状語を日本語で確認し、belief updatingの議論を臨床症状の全体像から切り離しすぎないための基礎資料として扱った。

## 限界と未解決問題

- belief updating研究は、課題設計によって測っているものが変わる。報酬学習、知覚推論、社会的推論、妄想的観念の更新は、同じ「信念更新」という語で呼ばれても同一過程とは限らない[7][8]。
- 学習率が高い/低いという記述だけでは不十分である。どの条件で、どの種類のprediction errorに、どの症状指標と関連して、どの方向に変化するかを分ける必要がある[7]。
- 精神病研究では、陽性症状、陰性症状、認知機能、薬物治療、疾患段階、併存不安・抑うつが混ざりやすい。計算パラメータと症状を一対一対応させる解釈は危険である[7][8]。
- Bayesian cognitionは規範モデルとして強力だが、脳が厳密なBayes計算を実装していることを直接証明するものではない。モデル比較、行動データ、神経データ、臨床指標を合わせて検討する必要がある[1][2]。
- 妄想や幻覚は、belief updatingだけでなく、社会的意味づけ、身体感覚、情動、睡眠、薬理、ストレス、生活環境とも関係する。計算論的説明は臨床的理解の一部である[10]。

## 次に学ぶべき概念

- prediction error
- precision weighting
- predictive coding
- free-energy principle
- active inference
- Hierarchical Gaussian Filter
- change point detection
- volatility / unexpected uncertainty
- aberrant salience
- jumping to conclusions bias

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` に、本ノート `belief updatingの基礎` を「基礎概念」または「Bayesian cognition / predictive processing」系の項目として追加候補にする。
- 将来 `prediction errorの基礎`、`precision weightingの基礎`、`predictive codingの基礎`、`free-energy principleの基礎` が作成されたら、本ノートから相互リンクする。
- 保存先候補は、バッチ整理時に `10_基礎概念/` または `20_予測処理・能動推論/` 相当のディレクトリを作る場合、その配下。

## 参考文献

[1] Vincent, B. T. (2015). A tutorial on Bayesian models of perception. *Journal of Mathematical Psychology*, 66, 103-114. https://doi.org/10.1016/j.jmp.2015.02.001

[2] Knill, D. C., & Pouget, A. (2004). The Bayesian brain: The role of uncertainty in neural coding and computation. *Trends in Neurosciences*, 27(12), 712-719. https://doi.org/10.1016/j.tins.2004.10.007

[3] Nassar, M. R., Wilson, R. C., Heasly, B., & Gold, J. I. (2010). An approximately Bayesian delta-rule model explains the dynamics of belief updating in a changing environment. *Journal of Neuroscience*, 30(37), 12366-12378. https://doi.org/10.1523/JNEUROSCI.0822-10.2010

[4] Friston, K., & Kiebel, S. (2009). Predictive coding under the free-energy principle. *Philosophical Transactions of the Royal Society B*, 364(1521), 1211-1221. https://doi.org/10.1098/rstb.2008.0300

[5] Corlett, P. R., Honey, G. D., & Fletcher, P. C. (2016). Prediction error, ketamine and psychosis: An updated model. *Journal of Psychopharmacology*, 30(11), 1145-1155. https://doi.org/10.1177/0269881116650087

[6] Adams, R. A., Stephan, K. E., Brown, H. R., Frith, C. D., & Friston, K. J. (2013). The computational anatomy of psychosis. *Frontiers in Psychiatry*, 4, 47. https://doi.org/10.3389/fpsyt.2013.00047

[7] Katthagen, T., Fromm, S., Wieland, L., & Schlagenhauf, F. (2022). Models of dynamic belief updating in psychosis: A review across different computational approaches. *Frontiers in Psychiatry*, 13, 814111. https://doi.org/10.3389/fpsyt.2022.814111

[8] Gibbs-Dean, T., Katthagen, T., Tsenkova, I., Ali, R., Liang, X., Spencer, T., & Diederen, K. (2023). Belief updating in psychosis, depression and anxiety disorders: A systematic review across computational modelling approaches. *Neuroscience & Biobehavioral Reviews*, 147, 105087. https://doi.org/10.1016/j.neubiorev.2023.105087

[9] 磯村 拓哉. (2018). 自由エネルギー原理の解説：知覚・行動・他者の思考の推論. *日本神経回路学会誌*, 25(3), 71-85. https://doi.org/10.3902/jnns.25.71

[10] 厚生労働省. 統合失調症｜こころの病気について知る｜こころもメンテしよう. https://www.mhlw.go.jp/kokoro/youth/stress/know/know_03.html

## 更新ログ

- 2026-04-30: 初版作成。Bayes更新、学習率、prediction error、Bayesian cognition、精神病研究を接続して整理した。
