---
title: "うつ病とbelief updating"
description: "うつ病における否定的信念、楽観バイアス低下、報酬学習異常、自己関連priorの更新困難を、計算論的研究とCBT資料から整理する。"
aliases:
  - "うつ病とbelief updating"
  - "うつ病と信念更新"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
research_question: "うつ病では、否定的信念、楽観バイアス低下、報酬学習異常、自己関連priorの更新困難はどのように関係しているのか。"
source_policy: "計算論的精神医学・臨床心理学のレビュー、原著論文、登録報告、診療ガイドライン、公的CBT資料を優先し、日本語資料は厚労省・国内学会系資料を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# うつ病とbelief updating

## このノートの問い

うつ病における「否定的信念が変わりにくい」という現象を、belief updating、楽観バイアス、報酬学習、自己関連priorの観点から整理する。特に、うつ病では悪い情報を過剰に取り込むのか、良い情報を取り込みにくいのか、あるいは最初から否定的なpriorが強いのかを分けて考える。

## 先に要点

- うつ病のbelief updating研究では、「否定的情報への過剰更新」よりも、「既存の否定的信念を反証する肯定的情報を使いにくい」ことが中心仮説になっている[1]。
- 自己関連判断では、うつ症状は更新過程そのものの負のバイアスというより、フィードバック前からの悲観的・否定的priorと結びつく可能性がある[2]。
- 健常群にしばしば見られる optimistic belief updating、つまり望ましい情報を望ましくない情報より大きく取り込む傾向は、うつ病・高抑うつ群では弱い、または欠けることが複数研究で示されている[3][4]。
- Bayesianに言えば、うつ病では「肯定的予測誤差」が生じても、その情報源の精度 precision を低く見積もり、posteriorを十分に動かさない、という説明ができる[5]。
- 報酬学習の側面では、うつ病・快感消失は、報酬への反応性、学習済み価値が選択に与える影響、証拠蓄積速度などの低下としてモデル化されることがある[7]。
- CBTは、belief updatingを直接「計算論的パラメータ」として扱うわけではないが、自動思考、認知再構成、行動実験、活動記録・ホームワークを通じて、否定的信念に反する経験を検討可能な形にする実践体系と読める[8][9][10]。

## 背景

古典的な認知理論では、うつ病は自己・世界・未来への否定的認知、いわゆる cognitive triad と関係するとされる。近年のbelief updating研究は、この否定的信念を「新しい情報によりどの程度更新されるか」という動的過程として扱う。ここで重要なのは、単に「悲観的である」ことではなく、悲観的な信念が、反証的な経験を受けてもどのように維持されるかである[1]。

計算論的には、信念更新はおおまかに

$$
posterior \propto prior \times likelihood
$$

または強化学習風に

$$
V_{t+1}=V_t+\alpha\delta_t
$$

と表せる。ここで、$prior$ は既存の信念、$likelihood$ は新情報の信頼性、$\alpha$ は学習率、$\delta_t$ は予測誤差である。うつ病の問題は、(1) priorが否定的、(2) 肯定的情報のprecisionが低く扱われる、(3) 報酬予測誤差や報酬価値が選択に反映されにくい、(4) 反すうや自己焦点化によって否定的信念が内的に再生成される、という複数の水準で起こりうる[1][5][7]。

## 基本概念

belief updating
: 新しい証拠、フィードバック、経験を受けて、自己・他者・未来・環境についての信念を変える過程。うつ病研究では、否定的期待が肯定的経験でどの程度変化するかがよく扱われる[1]。

prior
: 新情報を受け取る前の信念。自己関連判断では「自分は評価されない」「自分は失敗する」といった事前期待がpriorとして働く。Gagneらの研究では、抑うつは更新バイアスよりも悲観的priorと関連し、不安は否定的更新バイアスとより関連するという分離が示された[2]。

optimistic belief updating
: 未来の悪い出来事について、自分の推定リスクが実際より高かったと知らされる「望ましい情報」は大きく取り込み、実際より低かったと知らされる「望ましくない情報」は小さく取り込む傾向。Kornらは、うつ病ではこの楽観的更新が見られにくいと報告した[3]。Hobbsらの登録報告型の再現研究も、負のライフイベントについて同様の群差を支持した[4]。

precision / credibility
: Bayesian・predictive processing系の言い方では、新情報がどれほど信頼できるかを表す重み。極端に肯定的なフィードバックは、「本当とは思えない」「今回だけだ」と解釈され、更新への影響が下がる可能性がある[5]。

報酬学習
: 報酬や罰から価値を学び、行動選択を変える過程。うつ病では報酬処理異常が広く指摘され、確率的報酬課題では、学習済み価値が選択バイアスへ及ぼす影響の低下や、快感消失に伴う意思決定過程の遅さが報告されている[7]。

## 主要論点

### 1. うつ病は「悪い情報を過剰に信じる」だけではない

belief updatingのレビューは、うつ病の中核を「否定的情報の過剰統合」だけに還元しない。むしろ重要なのは、既存の否定的信念を変えるはずの肯定的情報が、十分に信念へ反映されない点である[1]。これは臨床的にも重要で、「褒められても受け取れない」「うまくいっても例外扱いする」という現象に近い。

この見方では、うつ病者が常に非合理に悪い情報だけを拾うというより、肯定的な予測誤差が生じた時に、その情報の妥当性・一般化可能性・自己関連性が切り下げられる。Kubeらは、非常に肯定的なフィードバックほど更新を大きくするとは限らず、極端な不一致はかえって信用されにくい可能性を示した[5]。

### 2. 楽観バイアス低下は「防御的な陽性バイアスの喪失」とも読める

健常者は、未来の負の出来事について望ましい情報を望ましくない情報より強く取り込む傾向がある。Kornらの研究では、うつ病群でこのoptimistic belief updatingが欠けることが示された[3]。Hobbsらはより大きいサンプルと登録報告型の設計で、負のライフイベントについてこのパターンを再現した[4]。

ここからは、うつ病を「悲観的歪み」とだけ見るのではなく、健常群にある保護的・自己維持的な楽観的更新が低下した状態と見る解釈も可能になる。ただし、これは「うつ病者の判断は常に正確」という意味ではない。負の出来事への初期推定、自己関連prior、反すう、行動回避などが絡むため、局所的な正確性と臨床的維持因子は分けて扱う必要がある[4]。

### 3. 自己関連priorと更新バイアスは分けて測る必要がある

Gagneらは、社会的フィードバック課題と計算モデルを使い、悲観的判断が「最初から悲観的なprior」から来るのか、「負のフィードバックを強く取り込む更新過程」から来るのかを分離した。その結果、抑うつは悲観的priorと、不安は負に偏った更新とより強く関連するという差が示された[2]。

この区別は、介入設計にも効く。priorが強い問題なら、単に肯定的証拠を追加するだけでは弱く、自己スキーマ、過去経験の意味づけ、反すう、行動レパートリーを含めて扱う必要がある。一方、更新過程のバイアスが主なら、フィードバックの取り込み方、情報源の信頼性評価、望ましい情報と望ましくない情報への学習率差を標的化できる。

### 4. 報酬学習異常は「良い結果が次の行動を動かしにくい」問題として現れる

うつ病の計算論的研究では、報酬への感受性低下、報酬予測誤差の変化、学習率の非対称性、価値に基づく選択バイアスの低下が検討されてきた。確率的報酬課題を用いたChengらの研究では、抑うつ障害群では学習済みの反応価値が高頻度報酬行動への選択バイアスに及ぼす影響が低く、快感消失が高いほど意思決定中の証拠蓄積が遅いことが報告された[7]。

この知見は、belief updatingの臨床像と接続できる。肯定的経験があっても、それが「次もやってみよう」という価値更新や行動選択に十分反映されなければ、環境から得られる報酬機会がさらに減る。すると、否定的priorを修正するための実経験も減り、信念と行動の閉ループが固定化しやすい。

### 5. CBTは「信念更新の条件」を作る実践として読める

NICEの成人うつ病ガイドラインでは、重症度や選好に応じて個人CBT、抗うつ薬との併用、再発予防としてのグループCBTやMBCTなどが治療選択肢に含まれる[8]。日本語資料では、厚生労働省がうつ病の認知療法・認知行動療法の治療者用マニュアル、患者向け資料、コラム表様式を公開している[9]。また、日本認知・行動療法学会のトレーニング・ガイドラインでは、うつ病CBTの基本技法として活動スケジュール、行動活性化、認知再構成、ホームワーク、再発予防などが挙げられる[10]。

計算論的に言い換えると、CBTは「肯定的証拠をただ提示する」技法ではない。自動思考を記録し、信念の根拠と反証を比較し、行動実験で新しいデータを集め、ホームワークで反復し、経験の一般化を助ける。これは、肯定的予測誤差のprecisionを上げ、例外扱い・信用切り下げ・自己関連性の否認を減らし、posteriorを実際に動かすための環境設計と考えられる。

## 信頼できるソースの読み方

このテーマでは、単一の研究だけで「うつ病の信念更新異常」を断定しないほうがよい。強いソースとしては、(1) belief updatingとうつ病を直接扱うレビュー、(2) 事前登録・登録報告型の再現研究、(3) priorと更新を分離する計算モデル研究、(4) 報酬課題を計算モデルで解析した研究、(5) CBTの公式ガイドライン・公的マニュアルを優先する。

注意点は3つある。第一に、臨床診断群、抑うつ症状の連続尺度、誘導された悲しみ気分は同じではない。第二に、未来ライフイベント、社会的評価、課題成績、報酬選択では、同じbelief updatingでも測っている信念の対象が違う。第三に、更新量の差は、学習率だけでなく、priorの強さ、情報のprecision、課題理解、動機づけ、反すう、行動回避の影響を受ける。

## 日本語ソースで確認した点

日本語の公的資料として、厚生労働省の「心の健康」ページに、うつ病の認知療法・認知行動療法治療者用マニュアル、QIDS-J解説、コラム表様式例、患者向け資料が掲載されていることを確認した[9]。これは日本語でCBTの基本的な実施枠組みを確認するうえで有用である。

また、日本認知・行動療法学会のトレーニング・ガイドラインでは、うつ病へのCBTについて、認知行動モデル、アセスメント、ケースフォーミュレーション、活動スケジュール、行動活性化、認知再構成法、ホームワーク、再発予防、段階的治療モデルが教育項目として整理されている[10]。ただし、これらの日本語資料は、belief updatingの計算論的パラメータを直接扱う資料ではない。計算論的整理は主に英語論文で補う必要がある。

## 限界と未解決問題

- belief updating研究の多くはオンライン課題、学生・一般サンプル、抑うつ症状尺度に基づくため、臨床的うつ病の重症例や反復性うつ病へ一般化するには注意が必要である。
- optimistic belief updatingの低下は比較的一貫しているが、正のライフイベント、社会的フィードバック、課題成績、報酬選択で同じ機序が働くとは限らない[4]。
- priorが否定的なのか、肯定的情報のprecisionが低いのか、報酬学習率が低いのか、行動回避でデータが不足しているのかは、個人ごとに異なる可能性がある。
- CBTがbelief updatingパラメータをどの程度変えるか、例えば肯定的情報への学習率、自己関連priorの分散、報酬価値の行動反映を変えるかは、今後の臨床試験と計算モデルの接続が必要である。
- 「否定的信念が更新されない」ことを本人の非合理性として扱うと、臨床的には逆効果になりうる。情報の信用度、過去経験、社会環境、疲労、報酬機会の欠乏を含めた定式化が必要である。

## 次に学ぶべき概念

- predictive processing
- precision weighting
- cognitive immunization
- optimistic belief updating
- depressive realism
- reward prediction error
- probabilistic reward task
- anhedonia
- cognitive reappraisal
- behavioral activation
- self-schema
- hierarchical Bayesian model

## 関連ノート

- [[妄想とbelief updating]]

## MOC更新候補

- MOC「計算論的精神医学」に「うつ病」「belief updating」「報酬学習」「CBTとの接続」の入口として本ノートを追加候補にする。
- 将来、うつ病関連ノートが増えたら「気分障害モデル」または「推論・学習・意思決定」カテゴリ配下に置く候補。
- 「報酬予測誤差とうつ病」「precision weighting」「認知免疫化」が作成された場合、本ノートから相互リンク候補。

## 参考文献

[1] Kube, T. (2023). Biased belief updating in depression. *Clinical Psychology Review*, 103, 102298. https://doi.org/10.1016/j.cpr.2023.102298

[2] Gagne, C., Agai, S., Ramiro, C., Dayan, P., & Bishop, S. (2022). Biased belief priors versus biased belief updating: Differential correlates of depression and anxiety. *PLOS Computational Biology*, 18(8), e1010176. https://doi.org/10.1371/journal.pcbi.1010176

[3] Korn, C. W., Sharot, T., Walter, H., Heekeren, H. R., & Dolan, R. J. (2014). Depression is related to an absence of optimistically biased belief updating about future life events. *Psychological Medicine*, 44(3), 579-592. https://doi.org/10.1017/S0033291713001074

[4] Hobbs, C., Vozarova, P., Sabharwal, A., Shah, P., & Button, K. (2022). Is depression associated with reduced optimistic belief updating? *Royal Society Open Science*, 9(2), 190814. https://doi.org/10.1098/rsos.190814

[5] Kube, T., Kirchner, L., Lemmer, G., Glombiewski, J. A., & Rief, W. (2022). How the discrepancy between prior expectations and new information influences expectation updating in depression: The greater, the better? *Clinical Psychological Science*, 10(3), 496-510. https://doi.org/10.1177/21677026211024644

[6] Würtz, F., Kube, T., Woud, M. L., & Margraf, J. (2024). Reduced belief updating in the context of depressive symptoms: An investigation of the associations with interpretation biases and self-evaluation. *Cognitive Therapy and Research*, 48, 225-241. https://doi.org/10.1007/s10608-023-10454-w

[7] Cheng, Z., Moser, A. D., Jones, J., Schneck, C. D., Miklowitz, D. J., Dillon, D. G., & Kaiser, R. H. (2025). Reinforcement learning and decision making in depression in adolescents and young adults: Insights from a new model of the probabilistic reward task. *Computational Psychiatry*, 9(1), 268-283. https://doi.org/10.5334/cpsy.147

[8] National Institute for Health and Care Excellence. (2022). *Depression in adults: treatment and management* (NICE Guideline NG222). https://www.nice.org.uk/guidance/ng222

[9] 厚生労働省. 「心の健康」認知行動療法: うつ病の認知療法・認知行動療法マニュアル等. https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/hukushi_kaigo/shougaishahukushi/kokoro/index.html

[10] 一般社団法人 日本認知・行動療法学会. 認知行動療法トレーニング・ガイドライン. https://www.jabct.org/qualification/cbt_training_guidelines.html

## 更新ログ

- 2026-04-30: 初版作成。計算論的うつ研究、belief updating研究、報酬学習研究、NICEおよび日本語CBT資料を確認して整理。
