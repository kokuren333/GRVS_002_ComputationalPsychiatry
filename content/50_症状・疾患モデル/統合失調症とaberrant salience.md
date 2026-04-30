---
title: "統合失調症とaberrant salience"
description: "統合失調症の陽性症状を、ドーパミン調節異常、異常なprediction error、無関係刺激への意味付けとして整理する。"
aliases:
  - "aberrant salience"
  - "異常サリエンス"
  - "異常な顕著性"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
research_question: "異常なprediction errorやドーパミン信号が無関係な刺激に意味を与えるaberrant salience仮説は、統合失調症の陽性症状と強化学習・predictive coding文献をどう接続するか。"
source_policy: "Kapurの原論文、ドーパミン仮説レビュー、salience/RL/predictive codingレビュー、初発精神病・統合失調症のfMRI/PET実証研究を優先し、日本語では脳科学辞典の専門項目で臨床概念とドーパミン仮説の位置づけを確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 統合失調症とaberrant salience

## このノートの問い

統合失調症の幻覚・妄想、とくに「たまたま目に入った出来事が自分に関係している」「偶然の刺激に強い意味を感じる」という体験は、どのようにドーパミン信号、prediction error、強化学習、predictive codingの言葉で整理できるのか。ここでは、Kapurのaberrant salience仮説を起点に、psychosis RL/predictive coding文献が何を支持し、何をまだ説明できていないかをまとめる。

## 先に要点

- Kapurの仮説では、精神病状態は「外界や内的表象に対するsalienceの異常な割り当て」として理解される。ドーパミンは快感そのものではなく、刺激が注意・動機づけ・学習の対象になる度合いを調節する信号として位置づけられる[1]。
- 統合失調症のドーパミン仮説version IIIでは、遺伝・発達・ストレス・薬物など多様なリスクが、最終共通経路として線条体の presynaptic dopamine dysregulation に収束し、aberrant salienceを介して精神病症状に至ると整理される[2]。
- 強化学習の言葉では、無関係な刺激に対して本来より大きい、または不適切なprediction errorが発生すると、その刺激が「何かを予測している」と学習されやすくなる。これが関係妄想や意味過剰感の計算論的候補になる[3][4]。
- ただし、統合失調症では「無関係刺激への過学習」と「報酬予測刺激からの学習低下」が同時に見える。近年のレビューは、ドーパミンを単一の過剰信号ではなく、回路ごとに異なるteaching signalとして扱う必要を強調している[7]。
- predictive coding/Bayesianモデルでは、異常なprediction errorやprecision weightingが、知覚・信念更新を過度に駆動し、幻覚や妄想の形成に関わると考えられる[5][6]。
- 日本語の専門資料では、統合失調症の陽性症状、陰性症状、認知機能障害、病識障害などの多面的な症状理解と、抗精神病薬のD2受容体遮断を根拠とするドーパミン仮説の位置づけが確認できる[9][10]。

## 背景

統合失調症は、幻覚・妄想などの陽性症状、意欲低下などの陰性症状、思考や行動の不統合、認知機能障害を含む複合的な疾患である[10]。aberrant salience仮説が主に扱うのは、このうち陽性症状、とくに妄想形成の前段階にある「世界が急に意味を帯びて感じられる」現象である。

Kapurは、ドーパミン過活動を「精神病症状の直接原因」と単純化するのではなく、ドーパミンが刺激や内的表象に動機づけ上の顕著性を与える過程に注目した[1]。この見方では、妄想は突然完成する固定信念ではなく、異常に意味づけられた経験を本人が説明しようとする二次的な解釈として理解される。つまり、aberrant salienceは「妄想内容そのもの」ではなく、妄想が形成されやすくなる素材を増やす過程である。

この仮説は、抗精神病薬の作用理解とも接続する。D2受容体遮断は、異常に強いsalience付与を弱め、既存の妄想を論理的に反証するというより、新しい異常な意味付けの流入を減らすと考えられる[1][9]。

## 基本概念

### salience

salienceは、ある刺激や表象が注意を引き、行動を方向づけ、学習対象になる度合いを指す。ここで重要なのは、salienceが「感覚的に目立つこと」だけではなく、「自分にとって意味がある」「何かの手がかりだ」と感じられる動機づけ上の重みも含む点である[1][3]。

### aberrant salience

aberrant salienceは、本来なら無関係、偶然、またはノイズとして処理される刺激に、過剰な意味・重要性・自己関連性が付与される状態である[1]。臨床的には、街中の視線、テレビの言葉、数字、偶然の一致などが「自分へのメッセージ」に見える関係妄想的体験に近い。

### prediction error

prediction errorは、予測と実際の入力・結果のずれである。強化学習では、報酬予測誤差が価値更新のteaching signalになる。単純化すれば、

$$
\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t)
$$

で表され、$\delta_t$ が大きいほど、現在の予測や価値は大きく更新される。精神病モデルで問題になるのは、単に誤差が大きいことではなく、どの刺激に、どの階層で、どの程度のprecisionを持つ誤差信号が割り当てられるかである[5][6]。

### ドーパミン信号

古典的には、中脳ドーパミンニューロンは報酬予測誤差を符号化すると整理されてきた。しかし、psychosis RL文献では、ドーパミンは報酬価値だけでなく、刺激間連合、注意、動機づけ、回路特異的な学習信号にも関わると考えられている[7]。そのため、「ドーパミン過剰 = すべてのprediction errorが増える」と見るのは粗い。

## 主要論点

### 1. Kapur仮説は「意味の異常な発生」を説明する橋渡し仮説である

Kapurの貢献は、神経化学、主観的体験、薬理作用を1つの仮説に結びつけた点にある。線条体ドーパミンの調節異常が、外的刺激や内的思考に通常とは異なるsalienceを付与し、その結果として患者は「何か重要なことが起きている」と感じる[1]。妄想は、この異常な意味の発生を説明しようとする信念形成として位置づけられる。

この整理は、妄想内容の文化差や個人差も説明しやすい。異常なのは、必ずしも特定の信念内容ではなく、偶然の出来事が説明を要求するほど重要に感じられることである。説明に使われる物語は、本人の経験、文化、恐怖、社会的文脈に依存する。

### 2. ドーパミン仮説version IIIは「統合失調症」より「精神病への最終共通経路」を強調する

Howes and Kapurは、ドーパミン仮説を、単純な「ドーパミン過剰」から、複数リスクが presynaptic striatal dopamine dysfunction に収束する最終共通経路として再定式化した[2]。この仮説では、線条体ドーパミン異常が刺激評価を変え、aberrant salienceを介して精神病症状を生み、結果として統合失調症診断に至ることがある。

重要なのは、この仮説が統合失調症の全症状をドーパミンだけで説明するものではない点である。陰性症状、認知機能障害、発達的変化、グルタミン酸系、前頭側頭葉ネットワークなどは別途扱う必要がある[2][10]。

### 3. RL文献は「無関係刺激への学習」と「報酬学習の低下」を同時に見る

初発精神病患者を対象にしたMurrayらのfMRI研究では、報酬学習課題中に中脳、線条体、辺縁系のreward prediction error関連反応が異常であり、患者は報酬的刺激と中立刺激の動機づけ上の区別が弱いことが示された[4]。これは、中立刺激にも過剰な意味が付くというaberrant salience仮説と整合する。

一方で、統合失調症では報酬予測刺激からの学習や反転学習が低下する研究もある。未服薬患者のFDOPA-PET/fMRI研究では、報酬予測誤差信号が腹側線条体で低下し、連合線条体のドーパミン合成能は陽性症状、腹側線条体の鈍いprediction error信号は陰性症状と関連する可能性が示された[8]。つまり、同じ「ドーパミン」でも、部位と課題によって陽性症状と陰性・認知症状への関わりが異なる。

Millardらのレビューは、この一見矛盾した所見を「統合失調症のlearning paradox」と呼べる形で整理する。患者は無関係情報については過剰に学習しやすい一方、報酬を予測する情報については学習が低下することがある[7]。したがって、aberrant salienceをRLで扱うには、価値学習だけでなく、刺激間連合、latent inhibition、blocking、注意配分、回路特異的ドーパミン信号を分けて考える必要がある。

### 4. predictive codingでは「誤差」と「precision」の異常として読む

Fletcher and Frithは、幻覚と妄想を、階層的Bayesian推論におけるerror-dependent updatingの障害として説明した[5]。低次階層のprediction errorが過剰または不適切なprecisionを持つと、高次階層は世界モデルを頻繁に更新せざるをえない。これが、知覚の異常や信念の急な変化につながる。

Adamsらのactive inference系モデルでは、psychosisは単なる誤信念ではなく、知覚、行為、信念、precision制御の障害として扱われる[6]。この枠組みでは、ドーパミンはprediction errorの大きさそのものよりも、誤差信号のprecisionや行為選択への重みづけに関わる候補として読める。

aberrant salience仮説とpredictive codingの接点は、「無関係な刺激が、無視できないほど高精度な誤差信号として扱われる」という表現にある。これは、ノイズがノイズとして減衰されず、世界モデル更新の証拠として採用されてしまう状態である。

### 5. 臨床的には「本人にとって本当に意味があるように感じられる」点が重要である

aberrant salienceは、外から見ると「無関係な刺激への誤った意味付け」に見える。しかし本人の経験としては、意味が後から理屈で作られるだけではなく、刺激がまず強い確信感、自己関連感、切迫感を帯びる。これは「考えすぎ」や「誤解」と同一視すると取り逃がす。

日本語の統合失調症解説では、幻覚・妄想、関係妄想、被害妄想、自我障害、陰性症状、病識障害などが多面的に整理されている[10]。aberrant salienceは、そのうち陽性症状の生成過程に関する仮説であって、統合失調症全体の説明ではない。

## 信頼できるソースの読み方

このテーマでは、次の順に読むと混乱しにくい。

1. Kapurの原論文で、aberrant salienceが「ドーパミン、主観的体験、抗精神病薬作用」をつなぐ仮説として出された文脈を確認する[1]。
2. Howes and Kapurで、ドーパミン仮説が presynaptic striatal dopamine dysfunction と最終共通経路として再定式化された点を押さえる[2]。
3. Winton-Brownら、Heinz and Schlagenhauf系のレビューで、salience dysregulationがドーパミン、fMRI、課題研究、臨床的前駆体験とどう接続されるかを見る[3]。
4. Murrayら、Katthagenらの実証研究で、prediction error課題、fMRI、PET、症状相関がどの程度まで支持されているかを確認する[4][8]。
5. Fletcher and Frith、Adamsらで、aberrant salienceをpredictive coding、Bayesian belief updating、precision weightingの文脈に移す[5][6]。
6. Millardらの新しいレビューで、単純な「ドーパミン過剰」ではなく、回路特異的なteaching signalとして読む必要を確認する[7]。

注意点として、aberrant salienceは魅力的な統合仮説だが、診断単位、症状次元、薬物療法歴、課題設計、報酬課題か知覚課題かによって結果が変わる。単一研究から「統合失調症ではprediction errorが高い」または「低い」と一般化しない方がよい。

## 日本語ソースで確認した点

日本語では、脳科学辞典の「ドーパミン仮説（統合失調症）」で、抗精神病薬の共通作用としてD2受容体遮断が重要であること、古典的な過活動仮説から、前頭葉低活動と皮質下過活動を含む修正版へ展開したことを確認した[9]。

また、脳科学辞典の「統合失調症」では、統合失調症の主要症状が幻覚・妄想だけでなく、自我障害、不統合、陰性症状、病識障害、機能低下を含むことを確認した[10]。これにより、本ノートではaberrant salienceを「統合失調症全体の説明」ではなく、「陽性症状、とくに妄想形成に関わる候補機構」と限定して扱った。

厚生労働省の一般向け統合失調症情報も確認し、関係妄想・被害妄想などの基本的な臨床説明が公的資料でも示されていることを確認した。ただし、本ノートの機序説明は専門論文と脳科学辞典を主な根拠にした。

## 限界と未解決問題

- aberrant salienceは陽性症状を説明しやすいが、陰性症状や認知機能障害の説明には不十分である。報酬prediction error低下や前頭前野機能、D1系、グルタミン酸系などを別に考える必要がある[7][8]。
- ドーパミン信号は単一ではない。腹側線条体、連合線条体、中脳、前頭前野、海馬などの回路差を無視すると、「過剰」と「低下」の所見が矛盾して見える[7][8]。
- predictive codingのprecision異常と、RLのreward prediction error異常は似た言葉で語られるが、課題、モデル、神経基盤は同一ではない。どのprediction errorを測っているのかを明示する必要がある[5][6]。
- 妄想内容は神経計算だけでは決まらない。文化、対人関係、トラウマ、社会的孤立、言語化の過程が、異常に意味づけられた経験の解釈を形作る。
- 抗精神病薬の効果を「aberrant salienceの減衰」と読めるとしても、すべての患者が同じ機序で反応するわけではない。治療抵抗性、陰性症状、認知症状には別のモデルが必要になる。

## 次に学ぶべき概念

- reward prediction error
- salience network
- incentive salience
- latent inhibition
- blocking
- precision weighting
- active inference
- belief updating
- jumping to conclusions bias
- striatal dopamine synthesis capacity
- D2 receptor occupancy
- psychosis continuum

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` の「症状・疾患モデル」候補に、本ノートを追加する。
- `prediction errorの基礎`、`model-free RLとmodel-based RL`、`volatility推定と精神症状` から本ノートへの関連リンクを検討する。
- 将来、統合失調症系のMOCを作る場合は、「ドーパミン仮説」「aberrant salience」「predictive coding」「妄想形成」「報酬学習障害」を小見出し候補にする。

## 参考文献

[1] Kapur, S. (2003). Psychosis as a State of Aberrant Salience: A Framework Linking Biology, Phenomenology, and Pharmacology in Schizophrenia. *American Journal of Psychiatry*, 160(1), 13-23. https://doi.org/10.1176/appi.ajp.160.1.13

[2] Howes, O. D., & Kapur, S. (2009). The Dopamine Hypothesis of Schizophrenia: Version III - The Final Common Pathway. *Schizophrenia Bulletin*, 35(3), 549-562. https://doi.org/10.1093/schbul/sbp006

[3] Winton-Brown, T. T., Fusar-Poli, P., Ungless, M. A., & Howes, O. D. (2014). Dopaminergic basis of salience dysregulation in psychosis. *Trends in Neurosciences*, 37(2), 85-94. https://doi.org/10.1016/j.tins.2013.11.003

[4] Murray, G. K., Corlett, P. R., Clark, L., Pessiglione, M., Blackwell, A. D., Honey, G., Jones, P. B., Bullmore, E. T., Robbins, T. W., & Fletcher, P. C. (2008). Substantia nigra/ventral tegmental reward prediction error disruption in psychosis. *Molecular Psychiatry*, 13, 267-276. https://doi.org/10.1038/sj.mp.4002058

[5] Fletcher, P. C., & Frith, C. D. (2009). Perceiving is believing: a Bayesian approach to explaining the positive symptoms of schizophrenia. *Nature Reviews Neuroscience*, 10, 48-58. https://doi.org/10.1038/nrn2536

[6] Adams, R. A., Stephan, K. E., Brown, H. R., Frith, C. D., & Friston, K. J. (2013). The Computational Anatomy of Psychosis. *Frontiers in Psychiatry*, 4, 47. https://doi.org/10.3389/fpsyt.2013.00047

[7] Millard, S. J., Bearden, C. E., Karlsgodt, K. H., & Sharpe, M. J. (2022). The prediction-error hypothesis of schizophrenia: new data point to circuit-specific changes in dopamine activity. *Neuropsychopharmacology*, 47, 628-640. https://doi.org/10.1038/s41386-021-01188-y

[8] Katthagen, T., Kaminski, J., Heinz, A., Buchert, R., & Schlagenhauf, F. (2020). Striatal Dopamine and Reward Prediction Error Signaling in Unmedicated Schizophrenia Patients. *Schizophrenia Bulletin*, 46(6), 1535-1546. https://doi.org/10.1093/schbul/sbaa055

[9] 有波忠雄. (2013). ドーパミン仮説（統合失調症）. *脳科学辞典*. https://doi.org/10.14931/bsd.2441

[10] 福田正人. (2016). 統合失調症. *脳科学辞典*. https://doi.org/10.14931/bsd.6907

## 更新ログ

- 2026-04-30: 初版作成。Kapurのaberrant salience仮説、ドーパミン仮説version III、psychosis RL/predictive coding文献、日本語専門資料を整理し、確認済み既存ノートへのリンクとMOC更新候補を追加。
