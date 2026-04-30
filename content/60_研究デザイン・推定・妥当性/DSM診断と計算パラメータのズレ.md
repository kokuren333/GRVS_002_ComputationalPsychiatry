---
title: "DSM診断と計算パラメータのズレ"
description: "DSM診断カテゴリと計算論的パラメータが一対一に対応しない理由を、comorbidity、heterogeneity、transdiagnostic研究から整理する。"
aliases:
  - "DSM診断と計算パラメータのズレ"
tags:
  - vault/計算論的精神医学
  - 種別/リサーチノート
research_question: "診断カテゴリ横断的に計算パラメータが分布する可能性、comorbidity、heterogeneityの問題をどう整理するか。"
source_policy: "DSM/RDoCの公式資料、診断妥当性・dimensional nosologyのレビュー、transdiagnostic計算論研究、国内J-STAGEの計算論的精神医学解説を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# DSM診断と計算パラメータのズレ

## このノートの問い

DSMの診断カテゴリは臨床で共通言語として使える一方で、計算論的精神医学が推定する learning rate、報酬感受性、model-based control、precision weighting、belief updating などのパラメータは、特定のDSM診断にきれいに閉じ込められるのか。それとも、うつ病、不安症、強迫症、依存症、統合失調症、自閉スペクトラム症などを横断して分布するのか。ここでは、comorbidity、heterogeneity、transdiagnostic研究を手がかりに、DSM診断と計算パラメータの「ズレ」を整理する。

## 先に要点

DSM-5-TRは臨床診断・記録・研究上の共通分類として重要だが、カテゴリそのものが単一の神経計算機構を指すとは限らない[1][2]。

RDoCは、既存診断を置き換える臨床診断マニュアルではなく、診断横断的な機能次元を遺伝子、回路、生理、行動、自己報告など複数単位で調べる研究フレームである[3]。

同じDSM診断の中にも複数の症状組み合わせや病態経路があり、異なる診断の間にも同じ計算過程が共有されうる。これが heterogeneity と comorbidity の問題である[2][3][9]。

計算論的精神医学の利点は、診断名をそのまま説明単位にするのではなく、観察された行動や症状を「どの学習・推論・意思決定パラメータがどの条件で偏るか」として表現できる点にある[5][10]。

transdiagnostic研究の典型例として、Gillanらは一般人口サンプルで、二段階強化学習課題の goal-directed / model-based control の低下が、単一診断名よりも「強迫行動と侵入思考」次元と強く結びつくことを示した[6]。

したがって、計算パラメータは「DSM診断Aのバイオマーカー」として短絡的に読むよりも、「複数診断にまたがる機能次元」「診断内サブタイプ」「症状次元」「治療反応予測因子」の候補として読む方が安全である[4][5][7]。

## 背景

DSM診断は、臨床家どうしが症状、重症度、経過、鑑別、保険・制度上の扱いを共有するために大きな役割を果たしてきた。DSM-5-TRも、精神疾患の診断・分類のための主要な参照体系として位置づけられている[1]。

しかし、精神疾患のカテゴリは、多くの場合、病因や神経回路の直接測定ではなく、観察可能な症状群、苦痛、機能障害、経過、除外条件から構成される。Hymanは、DSMの運用的基準が診断の信頼性を高めた一方、妥当な疾患実体が確立したかのようにカテゴリを実体化してしまう危険を指摘した[2]。

この問題は計算論的精神医学で特に目立つ。たとえば「learning rateが高い」「prediction errorを過大に重みづける」「model-based controlが弱い」という所見は、ある診断群で平均差として観察されても、その診断群全員に当てはまるわけではない。また、同じ所見が別の診断群や非臨床的な症状次元にも現れることがある[5][6]。

## 基本概念

**heterogeneity**

同じ診断名の中に、異なる症状組み合わせ、経過、併存、発達歴、環境要因、治療反応、神経計算機構が混在すること。RDoCは、症状数で定義されたカテゴリでは、同じ診断の人どうしが少数の症状しか共有しない場合があり、研究上の異質性を生むと説明している[3]。

**comorbidity**

一人の患者が複数の診断基準を満たすこと。RDoCやHiTOPの議論では、comorbidityは単なる「複数疾患の偶然の併存」ではなく、既存カテゴリの境界が共有リスク因子や共有症状次元をうまく切れていない可能性を示す現象として扱われる[3][9]。

**transdiagnostic**

診断名をまたいで成立する症状、認知機能、神経回路、計算パラメータを調べる考え方。RDoCは、診断内外の臨床問題を、正常から異常までの連続的な神経行動次元として調べることを促す[3]。

**計算パラメータ**

行動課題や症状データをモデル化したときに推定される、学習率 $\alpha$、逆温度 $\beta$、報酬感受性、損失感受性、割引率、モデルベース重み、事前信念の精度、予測誤差の重みづけなどの量。たとえば単純な価値更新は、

$$
V_{t+1}=V_t+\alpha(r_t-V_t)
$$

のように表せる。ここで $r_t-V_t$ は予測誤差、$\alpha$ はその誤差をどの程度次の価値推定に反映するかを表す。ただし、推定値は課題、モデル、事前分布、サンプル、症状尺度に依存するため、診断固有の「本質」として読むのは危険である[5]。

## 主要論点

### 1. DSMカテゴリと計算パラメータは一対一対応しにくい

計算論的精神医学は、疾患を「報酬学習」「不確実性推定」「信念更新」「認知制御」「社会的推論」などの計算過程として捉える。しかし、DSMカテゴリはこのような計算過程から直接作られた分類ではない[1][5]。そのため、「うつ病 = 報酬感受性低下」「統合失調症 = 予測誤差異常」「強迫症 = habit優位」といった対応は、入口としては有用でも、研究上は粗すぎる。

より正確には、ある診断群の中に、報酬感受性の低下が目立つ人、罰感受性が目立つ人、信念更新の硬さが目立つ人、実行機能の制約が目立つ人が混在しうる。逆に、同じ報酬感受性低下は、うつ病、依存症、統合失調症陰性症状、摂食障害などにまたがって観察されうる[5]。

### 2. comorbidityは「ノイズ」ではなく、共有次元の手がかりになる

伝統的な症例対照研究では、併存診断を除外して「純粋な診断群」を作ることが多い。しかし、現実の臨床では併存はよく起こる。RDoCは、併存を研究から消すだけでは、複数診断に共通する次元を見落とす危険があると述べている[3]。

Caspiらの p factor 研究は、精神疾患が互いに独立したカテゴリとしてだけでなく、内在化、外在化、思考障害、さらに一般精神病理因子のような上位次元からも説明できる可能性を示した[8]。これは計算論的には、個別診断ではなく、より広い症状負荷や機能障害に対応するパラメータが存在する可能性を示す。

### 3. heterogeneityは診断内サブタイプ探索の理由になる

HiTOPは、従来分類の限界として、正常と異常の恣意的境界、診断間境界の不明瞭さ、頻繁な併存、診断内異質性、診断不安定性を挙げ、症状の共変動にもとづく階層的・次元的分類を提案する[9]。計算論的研究でも同様に、診断群の平均差だけでなく、診断内でどのパラメータ群がまとまるかを調べる必要がある。

たとえば同じ強迫症診断でも、過剰な習慣化、エラー処理の過敏性、不確実性耐性の低さ、脅威予測、認知制御の負荷など、複数のルートがありうる。Gillan、Fineberg、Robbinsは、強迫症を固定診断ではなく、compulsivityやanxietyのような診断横断的次元から読む必要を論じた[7]。

### 4. transdiagnostic計算論研究は「診断名」より「機能次元」に寄せる

GillanらのeLife研究は、一般人口の大規模オンラインサンプルで、精神症状質問紙と二段階強化学習課題を組み合わせた。結果として、goal-directed / model-based control の低下は、単一のOCD症状尺度よりも、因子分析で得られた「強迫行動と侵入思考」次元に特異的に結びついた[6]。これは、計算パラメータがDSMカテゴリよりも症状次元と対応しやすい場合があることを示す代表例である。

この研究の読みどころは、「強迫症という診断名を捨てる」ことではない。むしろ、既存診断を記述情報として保持しつつ、パラメータ推定、症状次元、行動課題、自己報告を同時に見て、どの水準で最も説明力が高いかを比較する点にある[3][6]。

### 5. 計算パラメータは臨床バイオマーカー候補だが、過剰解釈しやすい

Stephanらは、現代精神医学の重要問題として、症候群ベースの分類が機序にもとづかず、治療選択も試行錯誤になりやすい点を挙げた[4]。計算論的精神医学はこの問題に対し、機序仮説を明示し、個人差を数量化し、治療反応予測に使える可能性がある[5]。

ただし、推定されたパラメータは、課題デザイン、モデル比較、識別可能性、サンプルの重症度、薬物治療、年齢、知能、動機づけ、疲労、オンライン測定の品質などに左右される。したがって、「ある診断群で平均learning rateが高い」という結果は、診断カテゴリの本質ではなく、その課題で観測された行動差を説明する一つのモデル上の要約として読む必要がある[5][10]。

## 信頼できるソースの読み方

このテーマでは、DSMやRDoCの公式資料、診断分類の妥当性を論じるレビュー、計算論的精神医学の総説、transdiagnosticな一次研究を分けて読むとよい。

DSM-5-TRは臨床診断の公式分類として読む。そこから「このカテゴリが自然種として確定している」と推論しない[1][2]。

RDoCは臨床診断マニュアルではなく、研究設計の原理として読む。特に「異質な診断名ではなく臨床問題に焦点を当てる」「次元性を仮定する」「複数の分析単位を統合する」という点が重要である[3]。

計算論的精神医学のレビューは、個別パラメータの意味だけでなく、データ駆動型モデルと理論駆動型モデルの違い、臨床応用への距離、モデル妥当性の限界を確認するために読む[5][10]。

transdiagnostic一次研究は、対象者の募集方法、診断の扱い、症状尺度、課題、モデル比較、再現サンプル、効果量、併存の扱いを必ず確認する。特にオンライン大規模研究は統計的検出力が強い一方、臨床診断の精度や課題遂行品質に注意が必要である[6]。

## 日本語ソースで確認した点

日本語では、山下祐一によるJ-STAGE掲載の解説が、計算論的精神医学を「脳における情報処理プロセスを数理モデルで表現することで神経・精神疾患の病態理解・治療法開発を目指す研究領域」として紹介している[10]。これは、本ノートで扱う「診断名そのものではなく、情報処理・学習・推論過程をモデル化する」という整理と一致する。

また、同じく山下の2022年解説では、精神医学における計算理論と知能モデルの役割が概説され、計算論的アプローチが臨床症状と神経機構の間を橋渡しする文脈で位置づけられている[11]。国内資料は、RDoCやHiTOPのような診断分類批判を主題にしたものは英語文献ほど多くないが、計算モデルを臨床精神医学の問いに接続する必要性は確認できる。

## 限界と未解決問題

第一に、同じパラメータ名でも、課題やモデルが違えば意味が変わる。learning rate、precision、model-based weight は、モデル式・観測データ・推定法に依存するため、研究間で単純比較できない。

第二に、診断横断的なパラメータが見つかっても、それが原因、結果、補償、薬物影響、状態依存変化、発達上のリスク因子のどれなのかは別問題である。横断研究だけでは、パラメータが症状を生むのか、症状や環境がパラメータを変えるのかを決めにくい。

第三に、DSM診断を捨てれば問題が解決するわけではない。診断名は臨床コミュニケーション、制度、治療ガイドライン、予後情報として依然重要である。実用上は、DSM診断、症状次元、生活機能、発達歴、計算パラメータを重ねて読む必要がある。

第四に、transdiagnostic研究は「なんでも横断的」と言いすぎる危険がある。あるパラメータが複数診断にまたがるとしても、診断ごとの文脈、症状内容、治療反応、生活上の意味は異なる。

## 次に学ぶべき概念

- RDoC
- HiTOP
- p factor
- comorbidity
- heterogeneity
- transdiagnostic psychiatry
- computational assay
- model-based control
- habit learning
- symptom dimension
- parameter identifiability
- posterior predictive check

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` の「整理候補」または診断・分類に関する項目に「DSM診断と計算パラメータのズレ」を追加する候補。
- 「臨床応用と限界」系のまとまりを作る場合、本ノートを `計算論的精神医学の全体像`、`階層モデルと臨床症状`、`精神症状を計算過程として見るとは何か` と並べる候補。
- 「診断横断」系の未作成MOC候補: RDoC、HiTOP、p factor、transdiagnostic psychiatry、comorbidity、heterogeneity。

## 参考文献

[1] American Psychiatric Association. (2022). *Diagnostic and Statistical Manual of Mental Disorders, Fifth Edition, Text Revision (DSM-5-TR)*. American Psychiatric Association Publishing. https://www.psychiatry.org/psychiatrists/practice/dsm

[2] Hyman, S. E. (2010). The diagnosis of mental disorders: The problem of reification. *Annual Review of Clinical Psychology*, 6, 155-179. https://doi.org/10.1146/annurev.clinpsy.3.022806.091532

[3] National Institute of Mental Health. (n.d.). *Research Domain Criteria (RDoC)* / RDoC FAQ. https://www.nimh.nih.gov/research/research-funded-by-nimh/rdoc

[4] Stephan, K. E., Bach, D. R., Fletcher, P. C., Flint, J., Frank, M. J., Friston, K. J., Heinz, A., Huys, Q. J. M., Owen, M. J., Binder, E. B., Dayan, P., Johnstone, E. C., Meyer-Lindenberg, A., Montague, P. R., Schnyder, U., Wang, X.-J., & Breakspear, M. (2016). Charting the landscape of priority problems in psychiatry, part 1: Classification and diagnosis. *The Lancet Psychiatry*, 3(1), 77-83. https://doi.org/10.1016/S2215-0366(15)00361-2

[5] Huys, Q. J. M., Maia, T. V., & Frank, M. J. (2016). Computational psychiatry as a bridge from neuroscience to clinical applications. *Nature Neuroscience*, 19, 404-413. https://doi.org/10.1038/nn.4238

[6] Gillan, C. M., Kosinski, M., Whelan, R., Phelps, E. A., & Daw, N. D. (2016). Characterizing a psychiatric symptom dimension related to deficits in goal-directed control. *eLife*, 5, e11305. https://doi.org/10.7554/eLife.11305

[7] Gillan, C. M., Fineberg, N. A., & Robbins, T. W. (2017). A trans-diagnostic perspective on obsessive-compulsive disorder. *Psychological Medicine*, 47(9), 1528-1548. https://doi.org/10.1017/S0033291716002786

[8] Caspi, A., Houts, R. M., Belsky, D. W., Goldman-Mellor, S. J., Harrington, H., Israel, S., Meier, M. H., Ramrakha, S., Shalev, I., Poulton, R., & Moffitt, T. E. (2014). The p factor: One general psychopathology factor in the structure of psychiatric disorders? *Clinical Psychological Science*, 2(2), 119-137. https://doi.org/10.1177/2167702613497473

[9] Kotov, R., Krueger, R. F., Watson, D., Achenbach, T. M., Althoff, R. R., Bagby, R. M., Brown, T. A., Carpenter, W. T., Caspi, A., Clark, L. A., Eaton, N. R., Forbes, M. K., Forbush, K. T., Goldberg, D., Hasin, D., Hyman, S. E., Ivanova, M. Y., Lynam, D. R., Markon, K., Miller, J. D., et al. (2017). The Hierarchical Taxonomy of Psychopathology (HiTOP): A dimensional alternative to traditional nosologies. *Journal of Abnormal Psychology*, 126(4), 454-477. https://doi.org/10.1037/abn0000258

[10] 山下祐一. (2019). 計算論的精神医学：脳の数理モデルを用いて精神疾患の病態に迫る. *日本生物学的精神医学会誌*, 30(3), 114-116. https://doi.org/10.11249/jsbpjjpp.30.3_114

[11] 山下祐一. (2022). 計算論的精神医学：精神医学における計算理論と知能モデルの役割と展望. *日本神経回路学会誌*, 29(2), 37-40. https://doi.org/10.3902/jnns.29.37

## 更新ログ

- 2026-04-30: 初版作成。DSM/RDoC公式資料、診断分類批判、transdiagnostic計算論研究、国内J-STAGE解説を確認し、既存ノートへの内部リンクとMOC更新候補を整理した。
