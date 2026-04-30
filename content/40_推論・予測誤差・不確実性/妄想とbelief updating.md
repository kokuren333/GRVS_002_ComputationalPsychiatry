---
title: "妄想とbelief updating"
description: "妄想を信念更新、予測誤差、priorの精度異常として説明する計算論的精神医学モデルの整理。"
aliases:
  - "妄想とbelief updating"
  - "delusion and belief updating"
  - "predictive coding psychosis"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
  - 分野/計算論的精神医学
  - 症状/妄想
research_question: "妄想は、信念更新の異常、prediction errorの過重みづけ、priorの固定化としてどのように説明されるのか。"
source_policy: "英語文献はpredictive coding、active inference、prediction error、aberrant salience、belief flexibilityの主要レビュー・原著を優先し、日本語資料は公的・専門的な臨床定義確認に用いる。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 妄想とbelief updating

## このノートの問い

妄想を「単に誤った内容の信念」としてではなく、どの証拠をどれだけ重く扱い、どの prior をどれだけ固定し、どの prediction error を学習に使うかという belief updating の異常として整理する。特に、predictive coding / Bayesian brain / active inference 系の psychosis 文献が、妄想形成と妄想の持続をどう説明しているかを確認する。

## 先に要点

- 妄想は臨床的には、反証があっても修正されにくい強い信念として扱われるが、計算論的には「信念内容」だけでなく「信念更新の重みづけ」の問題として読める[9][10]。
- predictive coding では、知覚と信念は prior と sensory evidence の統合であり、prediction error は prior と入力のずれとして更新を駆動する[1][2]。
- psychosis の代表的モデルは、低次の感覚入力または prediction error に過剰な precision が付与され、通常なら無視される偶然の出来事が意味ありげに感じられる、と説明する[2][4][5]。
- ただし「妄想では prior が弱い」と「妄想は固定化した prior である」は矛盾ではない。初期には低次 prediction error の過重みづけで世界が不安定になり、後にはその不安定さを説明する高次 prior が強く固定される、という階層差で整理できる[2][3][4]。
- Kapur の aberrant salience 仮説は、ドパミン系の異常により本来は中立的な刺激へ過剰な salience が付与され、妄想はその経験を説明する認知的努力として形成される、という橋渡しモデルである[5]。
- belief updating 研究では、jumping to conclusions、反証への更新不足、belief flexibility の低下が妄想の形成・持続に関わる候補とされるが、効果の大きさや特異性は課題・集団・症状次元に依存する[8]。
- circular inference モデルは、階層的推論で上行・下行メッセージが二重計上されると、入力と prior が互いを過剰に補強し、確信の強い誤推論が生じうると説明する[7]。

## 背景

妄想は統合失調症スペクトラム、妄想症、気分症に伴う精神病症状、神経疾患、薬物誘発性精神症など複数の文脈で現れる。日本語の公的説明では、統合失調症の陽性症状として「ほかの人にとってはあり得ないと思えることを確信してしまうこと」と説明される[9]。MSDマニュアル日本語版では、妄想症を「1カ月以上持続する誤った強い信念」とし、反証する合理的証拠があっても確信が変化しない点を重視している[10]。

この臨床定義は、計算論的精神医学にとって重要な入口になる。なぜなら、妄想の特徴は「信念が誤っている」だけではなく、「新しい証拠によって期待どおりに更新されない」「一部の経験が過剰に意味づけられる」「反証が belief strength を十分に下げない」という更新規則の問題として定式化できるからである。

## 基本概念

### Bayesian belief updating

単純化すれば、信念更新は次のように書ける。

$$
P(h \mid d) \propto P(d \mid h)P(h)
$$

ここで $h$ は仮説、$d$ は観測データ、$P(h)$ は prior、$P(d \mid h)$ は likelihood、$P(h \mid d)$ は posterior である。predictive coding の言葉では、脳は上位階層から予測を送り、下位階層から prediction error を返し、その prediction error を小さくするように知覚・信念・行動を更新する[1][2]。

### Precision weighting

重要なのは、prediction error の大きさだけではなく、その error をどれだけ信頼するかである。precision は不確実性の逆数に近い概念で、precision が高い error は強く学習を動かし、precision が低い error はノイズとして無視されやすい[2][3]。妄想モデルでは、異常な信念内容そのものよりも、「どの階層の error / prior に過剰または過少な precision が割り当てられているか」が中心問題になる。

### priorの弱さと固定化

predictive coding psychosis 文献では、psychosis を「prior の precision が sensory data に比べて低い状態」と説明することがある[2]。一方、妄想は「反証されても変わらない固定化した信念」とも説明される[10]。この緊張は、階層と時間経過を分けると整理しやすい。

1. 形成期: 低次または中間階層の prediction error が過剰に重く扱われ、世界が予測不能で意味過多に感じられる。
2. 説明仮説の生成: その異様な経験を説明するため、高次の物語的・因果的 prior が作られる。
3. 固定期: その高次 prior が高 precision を獲得し、反証を取り込まず、むしろ反証を妄想体系内で再解釈する。

この読み方では、妄想は「すべての prior が弱い」状態ではなく、「階層ごとに precision の配分が崩れ、形成期と持続期で異なる異常が見える」状態である[2][3][4]。

## 主要論点

### 1. 妄想形成: prediction errorの過重みづけ

Fletcher と Frith は、統合失調症の陽性症状を Bayesian inference の障害として説明し、知覚と信念を同じ階層的誤差更新過程で扱う必要を論じた[1]。この枠組みでは、通常なら「偶然」「ノイズ」「気のせい」として処理される出来事が、過剰な prediction error として扱われると、本人にとっては世界が突然意味を帯びて見える。

Corlett らの neurobiology of delusions モデルは、prediction error を妄想形成の中心パラメータに置く。期待と経験のずれが不適切に生成・伝達されると、知覚、記憶、自己主体感、社会的学習が歪み、妄想的説明が必要になると考える[4]。このモデルは、妄想を「非合理な信念」ではなく、「異常な経験を説明しようとする推論」として扱う点が重要である。

### 2. Aberrant salience: ドパミンと意味づけ

Kapur の aberrant salience 仮説では、psychosis はドパミン系の異常により、外界・内界の刺激へ不適切な salience が付く状態として説明される[5]。このモデルでは、妄想は一次的に生じる「異常な重要感」そのものではなく、その異常な重要感に説明を与える二次的な認知的枠組みである。

この見方は predictive coding と接続しやすい。salience は、計算論的には「この入力は学習に値する」という precision signal として読める。したがって、ドパミン性 salience 異常は、prediction error の precision weighting 異常として再記述できる。ただし、ドパミンだけで全ての妄想内容・固定化・社会的意味づけを説明できるわけではない。

### 3. Predictive coding psychosis: 弱いpriorか、強いpriorか

Sterzer らのレビューは、psychosis の predictive coding 説を、prior beliefs と sensory signals の相対的 precision 異常として整理している[2]。標準的な説明では、prior の precision が低下し、感覚入力または prediction error が過剰に重く扱われることで、知覚や信念が不安定化する。

しかし、幻覚と妄想を同じ方向の異常で説明しすぎると問題が残る。幻覚では強すぎる prior が知覚を押し切るように見える場合があり、妄想では低次 prior の弱さと高次 prior の固定化が併存しうる[2]。そのため現在の読み方としては、「psychosis = prior 弱化」と単純化せず、階層、症状、病期、課題を分けて precision imbalance と見る方が安全である。

### 4. Active inference: false inferenceとしての精神病症状

Adams らは、精神病症状を「false inferences or beliefs」として扱い、脳を能動的な推論機械とする active inference の枠組みで整理した[3]。ここでは、行動も知覚も prediction error を減らす過程であり、症状は信念の precision、感覚減衰、行為主体感などの異常として説明される。

妄想に関しては、高次信念が世界の原因を誤って説明し、その説明に沿って注意・記憶・行動が組織化されると考えられる。これは臨床的な「訂正不能性」を、単なる頑固さではなく、precision が高く設定された generative model の安定性として読む方向を開く。

### 5. Belief updating課題: JTCとbelief inflexibility

認知心理学的研究では、妄想と jumping to conclusions、belief inflexibility、反証証拠への更新不足が関連づけられてきた。So らの縦断研究では、JTC と belief flexibility の低下は区別可能な推論バイアスであり、妄想確信度の変化と関連する候補として扱われた[8]。

ただし、JTC は「妄想の十分条件」ではない。ビーズ課題などの人工課題で少ない証拠から判断する傾向が見えても、それが生活世界の妄想内容、自己関連性、情動、社会的脅威評価をどこまで説明するかは別問題である。belief updating モデルを書くときは、「証拠収集量の少なさ」「反証の重みづけ不足」「自己関連的 threat prior の固定化」を混同しない方がよい。

### 6. Circular inference: 証拠とpriorの二重計上

Jardri らの circular inference 研究は、統合失調症では sensory evidence と prior information が単純な Bayesian inference では説明できない形で混ざり、上行・下行ループの過剰な反響が推論を歪める可能性を示した[7]。上行ループが強いと「見えたものを過剰に信じる」、下行ループが強いと「期待したものを見る」方向に傾く。

このモデルは、prediction error 過重みづけと prior 固定化の中間に位置づけられる。すなわち、証拠と prior が互いを独立な根拠であるかのように二重計上すると、実際よりも確信度の高い posterior が生じる。妄想の確信度を「証拠が強いから」ではなく「同じ情報が推論回路内で過剰に再利用されるから」と説明できる点が有用である。

## 信頼できるソースの読み方

このテーマでは、臨床的定義と機序モデルを分けて読む必要がある。

- 臨床定義: 日本語では厚生労働省の一般向け公的資料とMSDマニュアル日本語版を使い、妄想が陽性症状・精神病症状としてどう説明されるかを確認した[9][10]。
- 中核理論: predictive coding / Bayesian inference については Fletcher & Frith、Sterzer ら、Adams らを強く扱う[1][2][3]。
- prediction error と神経生物学: Corlett らのレビューと Kapur の aberrant salience 仮説を、妄想形成の橋渡しモデルとして扱う[4][5]。
- 実験・課題研究: Schmack ら、Jardri ら、So らは、妄想傾向、統合失調症、belief flexibility / circular inference などの実証的足場として扱う[6][7][8]。

注意点として、predictive coding は広い理論枠組みであり、個々の論文が同じ方向の異常を主張しているわけではない。特に「prior が弱い」「prior が強い」「prediction error が強い」「prediction error が無視される」は、階層・症状・病期を指定しないと互いに矛盾して見える。

## 日本語ソースで確認した点

日本語の信頼できる資料では、妄想の計算論的モデルそのものを詳述する資料は限られる。そのため、日本語資料は主に臨床的な用語確認に用いた。

厚生労働省の「こころもメンテしよう」では、統合失調症の陽性症状として幻覚と妄想を説明し、妄想を「ほかの人にとってはあり得ないと思えることを確信してしまうこと」としている[9]。MSDマニュアル日本語版は、妄想症において「1カ月以上持続する誤った強い信念」と反証への抵抗性を強調している[10]。

これらは predictive coding の専門資料ではないが、「確信」「持続」「反証による修正困難」という臨床的特徴を確認するうえで有用である。計算論的説明については、現時点では英語の査読論文・レビューを主な根拠にする必要がある。

## 限界と未解決問題

- 妄想は内容が社会的・自己関連的・情動的であり、単純な知覚課題や確率推論課題だけでは十分に再現できない。
- predictive coding モデルは統一的で魅力的だが、症状ごとの方向性が一枚岩ではない。幻覚、妄想、陰性症状、解体症状を同じ precision 異常で説明するには、階層と回路の指定が必要である[2][3]。
- prediction error 過重みづけは妄想形成を説明しやすいが、妄想の持続には belief inflexibility、情動、社会的脅威評価、記憶再固定化、治療環境などが関わる可能性がある[4][8]。
- ドパミン性 aberrant salience は重要だが、グルタミン酸、E/Iバランス、皮質階層、社会認知、トラウマ経験などをどのように統合するかは未解決である[5][7]。
- 臨床的には、計算論モデルは診断や治療選択の直接的基準ではない。妄想や精神症症状がある場合は、鑑別診断と安全確保、薬物療法・心理社会的支援を含む標準的診療が優先される[10]。

## 次に学ぶべき概念

- predictive coding
- active inference
- precision weighting
- aberrant salience
- prediction error
- jumping to conclusions
- belief flexibility / belief inflexibility
- circular inference
- hallucination と strong prior モデル
- computational psychiatry における generative model

## 関連ノート

- [[うつ病とbelief updating]]

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` の「症状・疾患モデル」に本ノート「妄想とbelief updating」を追加する候補。
- 「推論・学習・意思決定」に [[belief updatingの基礎]]、[[prediction errorの基礎]]、[[precision weightingの考え方]] と本ノートを近接配置する候補。
- 「症状・疾患モデル」に [[幻覚と予測処理]] と本ノートを並べ、精神病症状の予測処理モデルとして整理する候補。
- 保存先候補: バッチ整理時に `症状・疾患モデル/` または `推論・学習・意思決定/` に移動候補。現時点では指定どおり `90_未分類・インボックス/` に保存。

## 参考文献

[1] Fletcher, P. C., & Frith, C. D. (2009). Perceiving is believing: a Bayesian approach to explaining the positive symptoms of schizophrenia. *Nature Reviews Neuroscience*, 10, 48-58. https://doi.org/10.1038/nrn2536

[2] Sterzer, P., Adams, R. A., Fletcher, P., Frith, C., Lawrie, S. M., Muckli, L., Petrovic, P., Uhlhaas, P., Voss, M., & Corlett, P. R. (2018). The predictive coding account of psychosis. *Biological Psychiatry*, 84(9), 634-643. https://doi.org/10.1016/j.biopsych.2018.05.015

[3] Adams, R. A., Stephan, K. E., Brown, H. R., Frith, C. D., & Friston, K. J. (2013). The computational anatomy of psychosis. *Frontiers in Psychiatry*, 4, 47. https://doi.org/10.3389/fpsyt.2013.00047

[4] Corlett, P. R., Taylor, J. R., Wang, X.-J., Fletcher, P. C., & Krystal, J. H. (2010). Toward a neurobiology of delusions. *Progress in Neurobiology*, 92(3), 345-369. https://doi.org/10.1016/j.pneurobio.2010.06.007

[5] Kapur, S. (2003). Psychosis as a state of aberrant salience: a framework linking biology, phenomenology, and pharmacology in schizophrenia. *American Journal of Psychiatry*, 160(1), 13-23. https://doi.org/10.1176/appi.ajp.160.1.13

[6] Schmack, K., Gomez-Carrillo de Castro, A., Rothkirch, M., Sekutowicz, M., Rossler, H., Haynes, J.-D., Heinz, A., Petrovic, P., & Sterzer, P. (2013). Delusions and the role of beliefs in perceptual inference. *Journal of Neuroscience*, 33(34), 13701-13712. https://doi.org/10.1523/JNEUROSCI.1778-13.2013

[7] Jardri, R., Duverne, S., Litvinova, A. S., & Deneve, S. (2017). Experimental evidence for circular inference in schizophrenia. *Nature Communications*, 8, 14218. https://doi.org/10.1038/ncomms14218

[8] So, S. H., Freeman, D., Dunn, G., Kapur, S., Kuipers, E., Bebbington, P., Fowler, D., & Garety, P. A. (2012). Jumping to conclusions, a lack of belief flexibility and delusional conviction in psychosis: a longitudinal investigation of the structure, frequency, and relatedness of reasoning biases. *Journal of Abnormal Psychology*, 121(1), 129-139. https://doi.org/10.1037/a0025297

[9] 厚生労働省. 統合失調症｜こころもメンテしよう. https://www.mhlw.go.jp/kokoro/parent/mental/know/know_03.html

[10] MSDマニュアル プロフェッショナル版. 妄想症. レビュー/改訂 2022年4月、修正済み 2022年9月. https://www.msdmanuals.com/ja-jp/professional/08-%E7%B2%BE%E7%A5%9E%E7%96%BE%E6%82%A3/%E7%B5%B1%E5%90%88%E5%A4%B1%E8%AA%BF%E7%97%87%E3%81%8A%E3%82%88%E3%81%B3%E9%96%A2%E9%80%A3%E7%97%87%E7%BE%A4/%E5%A6%84%E6%83%B3%E7%97%87

## 更新ログ

- 2026-04-30: 初版作成。predictive coding psychosis、prediction error、aberrant salience、belief flexibility、circular inference の主要文献を整理。
