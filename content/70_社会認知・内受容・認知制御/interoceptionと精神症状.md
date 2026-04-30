---
title: "interoceptionと精神症状"
description: "身体内部感覚の予測、precision、prediction errorが不安、パニック、摂食障害、うつにどう関わるかをinteroceptive inference文献から整理する。"
aliases:
  - "interoceptionと精神症状"
  - "内受容感覚と精神症状"
  - "interoceptive inferenceと精神症状"
tags:
  - vault/計算論的精神医学
  - 種別/リサーチノート
research_question: "身体内部感覚の予測、precision、prediction errorが不安、パニック、摂食障害、うつにどう関わるか。interoceptive inference文献から整理する。"
source_policy: "interoceptive inferenceの原著・主要レビュー、精神疾患横断研究、疾患別研究を中心にし、日本語ではJ-STAGE査読論文・医学書院記事・厚生労働省公式資料で用語と臨床症状説明を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# interoceptionと精神症状

## このノートの問い

身体内部感覚、つまり心拍、呼吸、胃腸感覚、空腹・満腹、疲労、疼痛、発汗、息苦しさなどの内受容感覚は、不安、パニック、摂食障害、うつの症状にどのように関わるのか。特に、interoceptive inferenceの枠組みでいう「身体状態の予測」「precision weighting」「prediction error」を使うと、どこまで整理できるのかを確認する。

このノートでは、内受容感覚を「身体信号を受動的に読む能力」だけでなく、脳が身体状態を予測し、予測と求心性信号のずれを処理し、必要なら自律神経・行動・注意を変える過程として扱う[1][2][3]。

## 先に要点

- interoceptive inferenceでは、脳は身体内部状態を階層的生成モデルで予測し、身体から上がる信号との差、すなわち内受容性prediction errorを最小化するように知覚・注意・自律神経制御・行動を調整すると考える[1][2][5]。
- precisionは「その予測誤差をどれだけ信頼するか」の重みである。身体信号のprecisionが高く見積もられると、心拍や息苦しさなどが強い証拠として扱われやすく、逆に低く見積もられると、身体からの更新材料がモデルに反映されにくい[2][7]。
- 不安とパニックでは、身体感覚が脅威や破局の予測と結びつき、心拍・呼吸・めまいなどの信号が「危険が迫っている」という高precisionの証拠として扱われやすい。パニック発作の予期不安や回避は、この予測を検証しにくくする行動にもなる[6][10]。
- 摂食障害では、空腹・満腹・胃腸感覚・情動的高覚醒の信号を信頼しにくい、または「食べる/食べないことでしか調整できない」というpriorが強くなる、という形で説明されることがある[4][8]。
- うつでは、身体のエネルギー、疲労、快・不快、活動後の変化をめぐる予測更新が鈍くなり、身体信号が「改善可能性」より「重さ」「無力さ」「低エネルギー」のpriorを支える証拠として読まれやすい可能性がある[6][7]。
- ただし、内受容感覚の異常は疾患ごとに一方向ではない。正確さ、気づき、主観的信頼、メタ認知、身体信号のprecision、prior precisionは分けて測る必要がある[4][9]。

## 背景

古典的には、内受容感覚は身体内部から上がってくる信号を検出する能力として扱われやすかった。しかしSethのinteroceptive inference論は、情動や自己感を、身体状態の予測と予測誤差処理から理解する方向を示した[1]。Seth and Fristonはさらに、内受容感覚をactive inferenceの一部として位置づけ、身体状態の予測が自律神経反射や行動を「引き込む」ことで、身体そのものを予測に合わせる過程を論じた[2]。

Barrett and SimmonsのEmbodied Predictive Interoception Coding modelでは、内受容経験は身体信号の単なる反映ではなく、島皮質、帯状皮質、内側前頭前野などを含むvisceromotor系が身体状態の予測を送り、上行性の内臓信号で制約される過程として説明される[3]。Khalsaらのロードマップは、この領域を精神疾患横断の研究課題として整理し、不安、気分障害、摂食障害、依存、身体症状症などで内受容処理の異常が観察されるとまとめている[4]。

日本語文献でも、内受容感覚はホメオスタシスだけでなく感情、意思決定、身体感覚、運動に関わり、精神疾患の評価・治療ターゲットになりうるが、標準的評価法や疾患特異的異常はまだ十分確立していないと整理されている[9]。

## 基本概念

**interoception / 内受容感覚**
: 心拍、呼吸、胃腸、体温、疼痛、空腹・満腹、疲労など、身体内部状態に関わる感覚処理の総称。Khalsaらは、神経系が身体内部信号を感知・解釈・統合し、身体調節や情動経験に寄与する過程として整理している[4]。

**interoceptive prediction**
: 脳が「今、身体はこういう状態のはずだ」「この状況なら心拍・呼吸・胃の感覚はこう変わるはずだ」と予測すること。情動経験は、外界評価だけでなく、この身体予測に強く依存する[1][3]。

**interoceptive prediction error**
: 実際の身体信号と予測された身体信号のずれ。簡略化すれば次のように書ける。

$$
\varepsilon_{intero} = y_{body} - \hat{y}_{body}
$$

ここで \(y_{body}\) は求心性の身体信号、\(\hat{y}_{body}\) は脳内モデルからの予測である。実際の推論では、この誤差は「どれだけ信頼できるか」というprecisionで重みづけられる[2][5]。

**precision weighting**
: prediction errorをどれだけ強く学習・知覚・注意・行動に反映するかの重み。概念的には次のように表せる。

$$
\Delta \mu \propto \Pi \varepsilon_{intero}
$$

\(\Pi\) が高ければ身体信号のずれは強い更新材料になり、低ければ同じずれでも無視されやすい。精神症状を考えるときは、身体信号のprecisionだけでなく、「脅威がある」「太る」「自分は動けない」といったprior側のprecisionも重要になる[2][7][8]。

**active interoceptive inference**
: 予測誤差を、知覚の更新だけでなく身体状態を変えることで減らす過程。たとえば、息苦しさを「危険」と予測すると、注意が呼吸へ固定され、過呼吸や回避が生じ、結果として「危険だった」というモデルが保たれやすい[2][6]。

## 主要論点

### 1. 不安では身体信号が脅威予測の材料になりやすい

Paulus and Steinは、不安とうつを、内受容信号、belief、alliesthesiaの関係から整理し、ノイズを含む身体信号と自己関連belief、トップダウン調整が絡むモデルを提示した[6]。不安では、心拍、呼吸、発汗、筋緊張、胃腸感覚などが、単なる生理変化ではなく「危険が近い」「制御できない」という予測の証拠として読まれやすい。

このとき問題は、身体信号が強いことだけではない。むしろ、身体信号のprecisionと脅威priorのprecisionのバランスが崩れ、曖昧な身体変化が危険信号として過剰に重みづけられることが重要である。既存ノートの[[不確実性と不安症]]で扱うような予期的不確実性は、外界だけでなく身体内部にも向かう。

### 2. パニックでは「身体感覚そのもの」が恐怖刺激になる

厚生労働省の説明でも、パニック発作では動悸、息苦しさ、窒息感、胸部不快、めまい、現実感の変化、死への恐怖などが突然現れ、発作後には「また起きたらどうしよう」という予期不安や回避が生じうるとされる[10]。interoceptive inferenceで見ると、これは身体内部信号が「破局が起きる」という予測と強く結びつく状態である。

たとえば軽い心拍上昇があると、通常は運動、緊張、カフェイン、睡眠不足など複数の説明候補がある。しかしパニック傾向が強いと、「心臓発作かもしれない」「呼吸できなくなるかもしれない」というpriorが高precisionで選ばれやすい。すると身体信号への注意が増え、内受容性prediction errorがさらに目立ち、自律神経反応も強まる。回避は短期的には誤差を減らすが、長期的には「避けなければ危険」という予測を検証できなくする。

### 3. 摂食障害では空腹・満腹・情動高覚醒の信号更新が問題になる

Khalsaらは、摂食障害を内受容感覚研究の重要な領域に含め、空腹、満腹、身体像、情動調整などの身体信号処理が関わると整理している[4]。Chesterらの神経性過食症研究は、interoceptive inference modelの予測を検討し、身体からの感覚情報への信頼の低さ、情動を食行動でしか調整できないという信念、コントロール喪失食行動との関係を報告している[8]。

この枠組みでは、摂食障害を「空腹や満腹を感じない/感じすぎる」と単純化しない。より重要なのは、身体信号のsensory precisionが低く見積もられ、強いprior、たとえば「食べると制御不能になる」「体重が増えると価値が下がる」「強い情動は食べることでしか下げられない」が更新されにくくなる可能性である[8]。厚労省資料が説明するように、摂食障害では食事制限、むちゃ食い、自己誘発嘔吐、太ることへの恐怖などが臨床的に問題になる[10]。これらは身体信号と価値判断、自己評価、情動調整の結合として読む必要がある。

### 4. うつでは身体の「重さ」と改善可能性の予測が固定されやすい

うつでは、疲労、睡眠、食欲、疼痛、活動性低下、快感低下など、身体と情動が分けにくい症状が多い。厚労省資料も、気分の落ち込みだけでなく、意欲低下、睡眠、身体のだるさなどを含む状態として説明している[10]。Paulus and Steinは、うつと不安を「ノイズを含む身体信号」「自己関連belief」「トップダウン調整」の相互作用として捉えており、うつも内受容状態の変化として読める[6]。

interoceptive inferenceで言えば、うつでは「身体は回復しない」「動いても楽にならない」「快は得られない」というpriorが高precisionになり、活動後の微小な改善や快感のprediction errorが十分に更新材料として扱われにくい可能性がある。これは[[うつ病とbelief updating]]で扱うbelief updatingの問題と接続できる。ただし、うつの内受容異常は不安のような過覚醒だけではなく、身体信号への鈍麻、低confidence、報酬・エネルギー予測の更新困難など複数の経路を考える必要がある[4][6][7]。

### 5. 横断的には「身体信号のprecisionを状況に応じて変えられない」可能性がある

Smithらは、心拍タッピング課題と息止め条件を用いたベイズ計算モデルで、不安、うつ、摂食障害、物質使用障害などを含む臨床群では、健常群のように身体信号が増幅される条件で上行性心拍信号のprecision推定を上げられなかったと報告した[7]。これは「精神疾患では常に身体信号を過大評価する」というより、「状況に応じたprecision調整が柔軟でない」という見方を支持する。

この点は、[[precision weightingの考え方]]や[[prediction errorの基礎]]と接続できる。症状を説明するときは、prediction errorの大きさだけでなく、どの階層のどの誤差にprecisionが割り当てられているのかを問う必要がある。

## 信頼できるソースの読み方

この領域では、理論論文、総説、計算モデル研究、臨床症状の公式説明を分けて読む必要がある。

- 理論の骨格は、Seth、Seth and Friston、Barrett and Simmons、Owensらのinteroceptive inference / active inference文献で確認する[1][2][3][5]。
- 精神疾患横断の研究動向は、KhalsaらのロードマップとSmithらの計算モデル研究を優先する[4][7]。
- 疾患別の臨床的意味づけは、Paulus and Steinの不安・うつレビュー、Chesterらの摂食障害研究、厚労省の症状説明を補助線にする[6][8][10]。
- 日本語での用語確認と臨床応用の慎重さは、是木のJ-STAGE論文と大平の医学書院記事を確認した[9][11]。

注意点は、内受容感覚の「正確さ」「主観的気づき」「身体信号への信頼」「メタ認知」「precision推定」は同じではないことである。心拍検出課題、質問紙、fMRI、呼吸負荷、胃腸感覚、摂食行動、情動調整課題は、それぞれ別の側面を測っている。したがって、「不安は内受容感覚が高い」「うつは低い」といった一文要約は避ける。

## 日本語ソースで確認した点

是木は、内受容感覚が感情、意思決定、身体感覚、運動に影響し、さまざまな精神疾患で異常が示されている一方、標準的評価法や疾患特異的異常は未確立であり、治療ターゲットとしての発展が必要だと整理している[9]。これは、このノートで「疾患ごとの単純な高低」ではなく「precisionとpriorの調整異常」として扱う理由になる。

大平の医学書院記事は、内受容感覚を予測的処理、precision、アロスタシス、島皮質と関連づけ、不安症、抑うつ症群、身体症状症群などをこの過程の不全として論じる日本語レビューである[11]。有料記事のため本文詳細には踏み込まず、抄録・書誌情報から日本語圏での概念整理の存在を確認した。

厚生労働省の「こころもメンテしよう」では、不安障害、パニック障害、うつ病、摂食障害の症状説明を確認した[10]。これはinteroceptive inferenceそのものの根拠ではなく、臨床症状を日本語で確認するための公的資料として使った。

## 限界と未解決問題

- 内受容感覚の測定法は統一されていない。心拍検出、呼吸負荷、質問紙、身体信号へのconfidence、神経活動は同じ構成概念を測っているとは限らない[4][9]。
- precisionは便利な説明概念だが、臨床研究で直接測れる単一量ではない。モデル、課題、事前分布、個人差を明示しないと、説明が循環しやすい。
- 不安、パニック、摂食障害、うつでは、同じ「内受容異常」でも関わる身体モダリティが違う。心拍、呼吸、胃腸、空腹・満腹、疲労、疼痛をまとめすぎると病態差が消える。
- 症状の意味は社会的・発達的文脈に依存する。たとえば体重への恐怖や身体像は、身体信号だけでなく価値、対人関係、文化規範、トラウマ経験と結びつく。
- interoceptive inferenceは治療方針を直接決めるものではない。現時点では、身体感覚への曝露、マインドフルネス、情動調整、CBT、行動活性化、摂食障害治療などを再解釈する枠組みとして使うのが妥当である。

## 次に学ぶべき概念

- active inference
- allostasis / アロスタシス
- 島皮質と前部帯状皮質
- heartbeat detection task
- interoceptive exposure
- bodily precision
- alliesthesia
- alexithymia / 失感情症
- body trust
- predictive coding in anxiety
- 摂食障害の身体像と内受容感覚
- うつ病の報酬学習とエネルギー予測

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` の「症状・疾患モデル」候補に、本ノート「interoceptionと精神症状」を追加する。
- `prediction error`、`precision weighting`、`不安症`、`うつ病`、`摂食障害`をつなぐ横断トピックとして配置する。
- 将来、active inference / predictive processing系のMOC小見出しを作る場合、本ノートを「身体・情動・自律神経」系の入口に置く。

## 参考文献

[1] Seth, A. K. (2013). Interoceptive inference, emotion, and the embodied self. *Trends in Cognitive Sciences*, 17(11), 565-573. https://doi.org/10.1016/j.tics.2013.09.007

[2] Seth, A. K., & Friston, K. J. (2016). Active interoceptive inference and the emotional brain. *Philosophical Transactions of the Royal Society B: Biological Sciences*, 371(1708), 20160007. https://doi.org/10.1098/rstb.2016.0007

[3] Barrett, L. F., & Simmons, W. K. (2015). Interoceptive predictions in the brain. *Nature Reviews Neuroscience*, 16, 419-429. https://doi.org/10.1038/nrn3950

[4] Khalsa, S. S., Adolphs, R., Cameron, O. G., Critchley, H. D., Davenport, P. W., Feinstein, J. S., Feusner, J. D., Garfinkel, S. N., Lane, R. D., Mehling, W. E., et al. (2018). Interoception and mental health: A roadmap. *Biological Psychiatry: Cognitive Neuroscience and Neuroimaging*, 3(6), 501-513. https://doi.org/10.1016/j.bpsc.2017.12.004

[5] Owens, A. P., Allen, M., Ondobaka, S., & Friston, K. J. (2018). Interoceptive inference: From computational neuroscience to clinic. *Neuroscience & Biobehavioral Reviews*, 90, 174-183. https://doi.org/10.1016/j.neubiorev.2018.04.017

[6] Paulus, M. P., & Stein, M. B. (2010). Interoception in anxiety and depression. *Brain Structure and Function*, 214, 451-463. https://doi.org/10.1007/s00429-010-0258-9

[7] Smith, R., Kuplicki, R., Feinstein, J., Forthman, K. L., Stewart, J. L., Paulus, M. P., Tulsa 1000 Investigators, & Khalsa, S. S. (2020). A Bayesian computational model reveals a failure to adapt interoceptive precision estimates across depression, anxiety, eating, and substance use disorders. *PLOS Computational Biology*, 16(12), e1008484. https://doi.org/10.1371/journal.pcbi.1008484

[8] Chester, M. A., Viranda, T., Kaye, W. H., & Berner, L. A. (2024). Evaluating the predictions of an interoceptive inference model of bulimia nervosa. *Journal of Eating Disorders*, 12, 57. https://doi.org/10.1186/s40337-024-01010-2

[9] 是木 明宏. (2019). 精神症状と内受容感覚. *神経心理学*, 35(4), 187-196. https://doi.org/10.20584/neuropsychology.17072

[10] 厚生労働省. 「こころもメンテしよう」不安障害・うつ病・摂食障害. 不安障害: https://www.mhlw.go.jp/kokoro/youth/stress/know/know_02.html / うつ病: https://www.mhlw.go.jp/kokoro/parent/mental/know/know_01.html / 摂食障害: https://www.mhlw.go.jp/kokoro/youth/stress/know/know_05.html

[11] 大平 英樹. (2025). 内受容感覚と精神疾患. *精神医学*, 67(9), 1288-1294. https://doi.org/10.11477/mf.048812810670091288

## 更新ログ

- 2026-04-30: 初版作成。interoceptive inference、precision weighting、prediction errorを不安、パニック、摂食障害、うつに接続し、日本語ソース確認とMOC更新候補を追加。
