---
title: "reward sensitivityとは何か"
description: "報酬への反応性を、快感・動機づけ・期待価値・強化学習の観点から整理し、うつ病の無快感と依存症に接続する。"
aliases:
  - "報酬感受性"
  - "reward sensitivity"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
research_question: "報酬への反応性、快感、動機づけ、期待価値を整理し、うつ病の無快感や依存症とどう接続できるか。"
source_policy: "報酬系研究、計算論的精神医学レビュー、うつ病・依存症レビュー、NIMH公式RDoC、日本語の脳科学辞典・J-STAGEレビューを優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# reward sensitivityとは何か

## このノートの問い

reward sensitivity（報酬感受性、報酬への反応性）とは、報酬や報酬を予告する手がかりに対して、主観的快感、接近動機づけ、学習、意思決定がどの程度変化するかを指す広い概念である。ここでは「快いか」だけでなく、「欲しいか」「努力や待ち時間に見合うと評価するか」「予測誤差から学ぶか」を分けて整理し、うつ病の無快感と依存症を同じ報酬処理の地図上で比較する。

## 先に要点

- reward sensitivityは単一の能力ではなく、報酬反応性、報酬学習、報酬価値づけの総称として扱うと混乱が少ない。NIMH RDoCのPositive Valence Systemsも、報酬反応性、報酬学習、報酬価値づけを分けて定義している[1]。
- 「快感 liking」「動機づけ wanting」「学習 learning」は部分的に分離できる。ドーパミン系はしばしば「快楽物質」と説明されるが、古典的レビューでは、快感そのものよりも誘因顕著性、接近、予測誤差、学習との関係が強調される[2][3]。
- 計算論的には、報酬感受性は報酬予測誤差、学習率、報酬価値、努力コスト、遅延割引、選択の温度・一貫性などのパラメータとして operationalize できる[4][5]。
- うつ病の無快感では、報酬の消費時の快感低下だけでなく、報酬を予期する力、報酬に向かって努力する力、報酬から学ぶ力の低下が問題になる[6][7]。
- 依存症では、薬物・行動への「好き liking」が増えるとは限らない一方で、手がかりによって誘発される「欲しい wanting」が過敏化する、という誘因感作理論が中心的な説明の一つである[8]。
- したがって、うつ病は「全般的に報酬感受性が低い」、依存症は「全般的に報酬感受性が高い」と単純化しない方がよい。どの報酬、どの時相、どの計算パラメータ、どの行動指標を見るかで結論が変わる。

## 背景

日常語では、報酬感受性は「ご褒美にどれくらい反応するか」と理解されやすい。しかし精神医学・神経科学では、報酬は少なくとも三つの時相を持つ。第一に、報酬が来そうだと予期する段階。第二に、報酬を受け取って快い、満足する段階。第三に、経験から次の選択を変える学習段階である。RDoCでは、これらをPositive Valence Systemsの中で、reward responsiveness、reward learning、reward valuationとして整理している[1]。

この整理が重要なのは、うつ病と依存症がどちらも報酬系の障害として語られる一方、障害される成分が同じとは限らないからである。うつ病の無快感は「楽しくない」だけでなく、「楽しみを予期できない」「努力する価値を感じない」「よい結果から学習しにくい」という形を取りうる[6][7]。一方、依存症では、薬物やギャンブルを以前ほど楽しんでいなくても、関連手がかりが強い接近行動や渇望を引き起こすことがある[8]。

## 基本概念

### 報酬感受性

報酬感受性は、報酬刺激または報酬予告刺激によって、主観報告、身体反応、神経活動、選択行動、反応時間、学習パラメータがどれくらい変化するかを指す。尺度研究ではBASやSPSRQのような質問紙、実験研究ではMonetary Incentive Delay課題、Probabilistic Reward Task、Effort-Expenditure for Rewards Task、強化学習課題などで測られる。

ただし「報酬に敏感」という言葉は曖昧である。甘味をより快く感じること、報酬を得るためによく努力すること、報酬手がかりに注意を奪われること、予測誤差から速く学ぶことは、同じ方向に動く場合もあれば分離する場合もある[2]。

### liking / wanting / learning

Berridgeらの整理では、報酬は liking、wanting、learning に分けられる[2]。

- liking: 報酬を消費したときの快感・ヘドニックインパクト。
- wanting: 報酬や手がかりに引き寄せられる誘因顕著性・動機づけ。
- learning: 刺激、行為、文脈と結果の連合、および予測誤差に基づく更新。

この三分法は、うつ病と依存症を接続するうえで有用である。うつ病では liking だけでなく wanting や learning の低下が問題になる。依存症では liking が増えなくても wanting が薬物関連手がかりに対して過剰になる、という形で病理を説明できる[8]。

### 期待価値とコスト

報酬感受性は「報酬量への反応」だけではない。行動選択では、報酬の大きさ、確率、遅延、努力、罰や損失の可能性が統合される。単純化すれば、ある行為 $a$ の主観的価値は次のように書ける。

$$
V(a) \approx p(r|a) \cdot u(r) - C_{\mathrm{effort}}(a) - C_{\mathrm{delay}}(a) - C_{\mathrm{risk}}(a)
$$

ここで、報酬感受性は $u(r)$ の傾きだけでなく、報酬確率の推定、努力コスト、遅延割引、リスク評価にも現れる。うつ病で「やれば少しよいことがある」と知っていても動けない場合、報酬の快感低下だけでなく、努力コストの過大評価や報酬予期の低下を考える必要がある[4][7]。

### 報酬予測誤差

強化学習では、予測よりよい結果が起きたときに正の予測誤差、予測より悪い結果が起きたときに負の予測誤差が生じる。典型的には次のように表す。

$$
\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t)
$$

Schultz, Dayan, Montagueの古典的研究は、中脳ドーパミンニューロン活動が報酬予測誤差に似た信号を示すことを報告し、報酬学習とドーパミンを結ぶ基盤になった[3]。ただし、ドーパミンを快感そのものと同一視するのは単純化しすぎであり、誘因顕著性、学習、行動開始、文脈依存的な価値更新などを含めて読む必要がある[2][3]。

## 主要論点

### 1. reward sensitivityは「快感の強さ」だけではない

無快感という言葉からは、報酬を受け取った瞬間の快感が弱い状態が想像されやすい。しかし近年のレビューでは、うつ病の無快感は報酬予期、努力に基づく意思決定、報酬学習、消費時快感を含む多次元構成概念として扱われる[6][7]。このため、質問紙で「楽しくない」と答えること、fMRIで線条体反応が低いこと、強化学習モデルで報酬学習率が低いことは、関連はしても同じ測度ではない。

### 2. 計算論的精神医学では「症状名」から「パラメータ」へ分解する

計算論的精神医学は、精神症状を観察可能な行動と潜在的な計算過程に分解する。Huys, Maia, Frankは、神経科学と臨床応用をつなぐ橋として計算モデルを位置づけ、強化学習モデルや意思決定モデルが診断横断的な機序理解に役立つと論じている[4]。報酬感受性の場合、候補パラメータは例えば次の通りである。

- 報酬予測誤差への反応の大きさ
- 正の結果と負の結果への学習率
- 報酬価値の主観効用
- 努力コスト感受性
- 遅延割引率
- 探索と搾取のバランス
- 選択の一貫性、逆温度

これらを分けることで、「報酬に反応しない」という同じ見かけの背後に、報酬価値の低下、努力コストの上昇、学習率の低下、選択ノイズの増加といった別々の仮説を立てられる。

### 3. うつ病の無快感との接続

PizzagalliらのProbabilistic Reward Task研究は、大うつ病患者で報酬が多い刺激への反応バイアスが低下することを示し、行動指標としての報酬感受性低下を議論する代表例である[6]。神経画像レビューでも、無快感はreward liking、reward wanting、reward learningのサブタイプにまたがる報酬処理欠損として整理されている[7]。

重要なのは、うつ病を「快感がゼロになる病気」とだけ見ないことである。報酬を思い浮かべる、報酬のために努力する、よい結果から行動を更新する、といった過程のどこが詰まっているかを分けると、行動活性化、認知行動療法、薬物療法、ニューロモデュレーション、デジタル表現型評価のターゲットが変わる。

### 4. 依存症との接続

依存症では、報酬感受性は「報酬に弱い」「快楽を求めすぎる」と単純化されがちである。しかし誘因感作理論では、薬物使用の反復により中脳辺縁系の誘因動機づけシステムが感作され、薬物や薬物関連手がかりへの wanting が過剰になる一方、liking は同じ程度に増えない、あるいは低下しうると考える[8]。

この見方では、依存症の中心問題は単なる快感追求ではなく、手がかりにより接近・渇望・再使用が誘発される過程である。日本語の脳科学辞典でも、依存性物質は最終的に腹側被蓋野から側坐核などへ投射するドーパミン回路に作用し、報酬効果を発現させることが説明されている[9]。したがって、依存症で測るべきreward sensitivityは、一般報酬への反応性だけでなく、薬物関連手がかりへの選択的反応性、注意捕捉、接近バイアス、習慣化を含む。

### 5. 日本語で「報酬系」を読むときの注意

日本語の入門的説明では、報酬系が「快感を生む回路」として説明されることが多い。これは導入としては有用だが、研究ノートでは、側坐核、線条体、扁桃体、前頭前野、VTAなどの分担を分けて読む必要がある。J-STAGEの「報酬の脳内表現」は、ドーパミン細胞を報酬予測誤差、側坐核・辺縁系を快感、背側線条体を刺激・行為価値の学習、前頭連合野を報酬期待と意思決定に関連づけて整理しており、日本語で概念地図を作る際の基礎資料になる[10]。

## 信頼できるソースの読み方

このテーマでは、次の順に信頼度を置くとよい。

1. 古典的一次研究: ドーパミン予測誤差や報酬課題の代表論文。ただし古典論文は現在の解釈で補正して読む。
2. 主要レビュー: liking/wanting/learning、うつ病の無快感、依存症の誘因感作理論、計算論的精神医学レビュー。
3. 公式分類・研究枠組み: NIMH RDoCのPositive Valence Systems。DSM/ICDの診断基準とは目的が違う点に注意する。
4. 日本語専門資料: 脳科学辞典、J-STAGEレビュー、国立研究機関の解説。日本語の一般記事は導入には使えるが、主要主張の根拠にはしない。

避けたい読み方は、ドーパミンを「快楽物質」として固定すること、報酬感受性を「高い/低い」の一次元に潰すこと、うつ病と依存症を報酬系の上下だけで対比することである。

## 日本語ソースで確認した点

- 脳科学辞典「依存症」では、依存性物質が多様な受容体・トランスポーターに作用しつつ、共通してVTAから側坐核を含む辺縁系へ投射するドーパミン回路に関わることが説明されている[9]。
- J-STAGE掲載の「報酬の脳内表現」では、ドーパミン細胞、側坐核、背側線条体、前頭連合野の役割を、予測誤差、快感、価値学習、意思決定に分けて整理している[10]。
- 日本語ソースは、英語圏の最新レビューほど計算論的精神医学のパラメータ分解に踏み込むものは限られる。そのため本ノートでは、日本語資料を概念確認と用語整理に使い、計算モデルとうつ病・依存症レビューは英語文献で補った。

## 限界と未解決問題

- 報酬感受性の測度間一致は高いとは限らない。質問紙、行動課題、fMRI、計算モデルが同じ潜在構成概念を測っているかは検証が必要である。
- うつ病の無快感は異質性が大きい。報酬予期の低下、消費時快感の低下、努力コストの増大、学習率の変化が、患者ごとに異なる組み合わせで現れる可能性がある[7]。
- 依存症の誘因感作理論は強力だが、習慣形成、負の強化、ストレス、離脱、実行制御低下など他の理論と競合・補完関係にある[8]。
- 計算モデルのパラメータは解釈しやすい一方、課題設計、事前分布、モデル比較、サンプルサイズ、再現性に強く依存する。臨床応用には、個人レベルの予測妥当性が必要である[4][5]。

## 次に学ぶべき概念

- Positive Valence Systems
- 報酬予測誤差
- temporal difference learning
- liking / wanting / learning
- incentive salience
- incentive sensitization theory
- anhedonia
- effort-based decision making
- delayed reward discounting
- Probabilistic Reward Task
- Monetary Incentive Delay課題
- 強化学習モデルの学習率と逆温度

## 関連ノート

- [[punishment sensitivityとは何か]]

## MOC更新候補

- [[MOC｜計算論的精神医学|00_MOC/MOC｜計算論的精神医学]] の「整理候補」に、本ノートを「推論・学習・意思決定」または「症状・疾患モデル」配下の候補として追加する。
- 将来「報酬系・無快感・依存症」MOCを作る場合、本ノートをハブ候補にする。
- MOC本体は並行作業の衝突回避のため未編集。

## 参考文献

[1] National Institute of Mental Health. "Definitions of the RDoC Domains and Constructs: Positive Valence Systems." 公式URL: https://www.nimh.nih.gov/research/research-funded-by-nimh/rdoc/definitions-of-the-rdoc-domains-and-constructs

[2] Berridge, K. C., Robinson, T. E., & Aldridge, J. W. (2009). "Dissecting components of reward: 'liking', 'wanting', and learning." *Current Opinion in Pharmacology*, 9(1), 65-73. DOI: https://doi.org/10.1016/j.coph.2008.12.014

[3] Schultz, W., Dayan, P., & Montague, P. R. (1997). "A neural substrate of prediction and reward." *Science*, 275(5306), 1593-1599. DOI: https://doi.org/10.1126/science.275.5306.1593

[4] Huys, Q. J. M., Maia, T. V., & Frank, M. J. (2016). "Computational psychiatry as a bridge from neuroscience to clinical applications." *Nature Neuroscience*, 19, 404-413. DOI: https://doi.org/10.1038/nn.4238

[5] Liebenow, B., Jones, R., DiMarco, E., Trattner, J. D., Humphries, J., Sands, L. P., Spry, K. P., Johnson, C. K., Farkas, E. B., Jiang, A., & Kishida, K. T. (2022). "Computational reinforcement learning, reward (and punishment), and dopamine in psychiatric disorders." *Frontiers in Psychiatry*, 13, 886297. DOI: https://doi.org/10.3389/fpsyt.2022.886297

[6] Pizzagalli, D. A., Iosifescu, D., Hallett, L. A., Ratner, K. G., & Fava, M. (2008). "Reduced hedonic capacity in major depressive disorder: Evidence from a probabilistic reward task." *Journal of Psychiatric Research*, 43(1), 76-87. DOI: https://doi.org/10.1016/j.jpsychires.2008.03.001

[7] Borsini, A., Wallis, A. S. J., Zunszain, P., Pariante, C. M., & Kempton, M. J. (2020). "Characterizing anhedonia: A systematic review of neuroimaging across the subtypes of reward processing deficits in depression." *Cognitive, Affective, & Behavioral Neuroscience*, 20, 816-841. DOI: https://doi.org/10.3758/s13415-020-00804-6

[8] Berridge, K. C., & Robinson, T. E. (2016). "Liking, wanting, and the incentive-sensitization theory of addiction." *American Psychologist*, 71(8), 670-679. DOI: https://doi.org/10.1037/amp0000059

[9] 脳科学辞典. 「依存症」. 公式URL: https://bsd.neuroinf.jp/wiki/%E4%BE%9D%E5%AD%98

[10] 筒井健一郎・渡邊正孝. (2008). 「報酬の脳内表現」『生理心理学と精神生理学』26(1), 5-16. DOI: https://doi.org/10.5674/jjppp1983.26.5

## 更新ログ

- 2026-04-30: 初版作成。報酬感受性、無快感、依存症、計算論的精神医学の接続を整理。
