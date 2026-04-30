---
title: "ADHDと強化学習"
description: "ADHDを遅延報酬、報酬感受性、実行機能、探索、時間割引の計算モデルとして整理する。"
aliases:
  - "ADHDと強化学習"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
  - topic/ADHD
  - topic/強化学習
research_question: "遅延報酬、報酬感受性、実行機能、探索、時間割引をADHDの計算モデルでどう整理できるか。"
source_policy: "ADHD計算論研究のレビュー・主要原著、遅延報酬/時間割引のメタ分析、NICE/AAPなどの臨床ガイドライン、日本語の公的・学会系資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# ADHDと強化学習

## このノートの問い

ADHDの不注意・多動性・衝動性を、単に「我慢できない」「報酬に弱い」と見るのではなく、遅延報酬、報酬感受性、実行機能、探索、時間割引を含む強化学習・意思決定モデルとして整理する。特に、ADHD計算論研究で提案される neural gain、decision temperature、delay aversion、dopamine transfer deficit が、臨床資料でいう症状・支援・治療とどこまで対応するかを確認する。

## 先に要点

- ADHDの診断は、計算モデルのパラメータではなく、不注意・多動性・衝動性が複数場面で機能障害を起こすかを中心に行われる。NICEは専門家による包括的評価、発達歴、観察者報告、併存症評価を重視し、評価尺度だけで診断しないとする[1]。
- 強化学習で見ると、ADHDでは「報酬を強く好む」だけでなく、報酬が遅れると価値が急に下がる、待機が嫌悪的になる、行動選択が確率的・不安定になる、手がかりから報酬への学習が弱まる、という複数の仮説を分ける必要がある[2][3][4]。
- dual pathway model は、実行機能/抑制制御の経路と、遅延嫌悪・報酬動機づけの経路を分ける。これはADHDが単一欠損ではなく、複数の発達経路をもつ可能性を示す枠組みである[2]。
- 時間割引研究では、ADHD群は小さく即時の報酬を大きく遅延した報酬より選びやすい傾向があるが、効果は小から中程度で、課題形式・年齢・選択の一貫性に左右される[5]。
- Hauserらの計算論的精神医学モデルでは、ADHDの中核を「低い neural gain」による行動変動性として表現し、softmaxの温度上昇、探索/搾取バランスの不安定化、ドーパミン/ノルアドレナリン系による皮質線条体ループの調整不全へ橋渡しする[6]。
- 臨床支援に直結させるなら、「遠い大報酬を説得する」だけでなく、即時フィードバック、待ち時間の構造化、報酬手がかりの明確化、環境調整、行動療法、薬物療法を組み合わせる発想が重要になる[1][7][8]。

## 背景

ADHDは神経発達症の一つで、不注意、多動性、衝動性を中心に、家庭・学校・職場など複数の文脈で機能障害を生じうる状態である[1][8]。臨床資料では診断、支援、薬物療法、心理社会的介入が扱われる一方、計算論研究では「なぜ待てないように見えるのか」「なぜ行動がぶれるのか」「報酬からの学習がどう変わるのか」を、潜在パラメータとして分解する。

このノートで扱う強化学習は、[[reinforcement learningの基礎]]でいう状態、行動、報酬、価値、方策、予測誤差の枠組みである。ADHDに適用すると、行動選択は例えば softmax 方策で表せる。

$$
P(a|s)=\frac{\exp(Q(s,a)/\tau)}{\sum_{a'}\exp(Q(s,a')/\tau)}
$$

ここで $\tau$ は選択の温度で、値が大きいほど価値差に対して選択がばらつきやすい。ADHD研究では、このばらつきを単なる「ランダム性」ではなく、神経ゲイン低下、探索過多、注意の不安定性、課題理解や動機づけの変化として解釈しうる[6]。

## 基本概念

### 遅延報酬と時間割引

時間割引は、将来の報酬価値が現在価値へ割り引かれる過程である。単純化すると、遅延 $D$ 後の報酬 $R$ は双曲割引で次のように表される。

$$
V=\frac{R}{1+kD}
$$

$k$ が大きいほど、遠い報酬の現在価値は急速に下がる。ADHDでは即時小報酬を遅延大報酬より選びやすい傾向が報告されているが、これは「将来を考えない」という人格説明ではなく、時間割引率、待機の嫌悪価値、選択一貫性、課題文脈の影響に分けて検討する必要がある[5]。

### 報酬感受性

報酬感受性は、報酬を受け取った快感だけではない。[[reward sensitivityとは何か]]で整理されるように、報酬手がかりへの注意、報酬予測、報酬予測誤差、接近動機づけ、学習率、努力コスト、遅延コストが絡む。ADHDで「報酬に敏感」と言う場合、即時報酬への接近が強いのか、遅延報酬の価値表現が弱いのか、報酬手がかりから行動を安定化する学習が弱いのかを分ける必要がある[3][4]。

### 実行機能

実行機能は、抑制、作業記憶、計画、目標維持、注意の切り替えを含む。dual pathway model では、実行機能障害の経路と遅延嫌悪の経路は相補的だが分離可能な経路として扱われる[2]。つまり、同じ「課題を先延ばしする」行動でも、将来価値の表現が弱い場合、待機が嫌悪的な場合、作業記憶で目標を保てない場合、環境刺激により方策が頻繁に切り替わる場合がある。

### 探索

探索は、既知の高価値行動を選び続ける搾取に対して、不確実な選択肢を試す過程である。ADHDの行動変動性は、適応的探索と不安定な選択の境界に位置する。Hauserらは、低い neural gain が皮質線条体ループの表現を不安定化させ、softmax温度上昇のようなアルゴリズム表現を通じて、反応時間変動、コミッション/オミッションエラー、価値に対する選択の一貫性低下を説明しうるとした[6]。

## 主要論点

### 1. ADHDを「遅延報酬の問題」だけに還元しない

遅延嫌悪モデルは、ADHDの人が待機を避けるような選択をしやすいことを説明する有力な枠組みである。Sonuga-Barkeの複数経路モデルは、前頭背側線条体を中心とする実行機能経路と、前頭腹側線条体・側坐核を含む報酬/遅延経路を区別する[2]。Marcoらの実験では、ADHD群は小さく早い報酬を選びやすく、とくにその選択が全体の待ち時間を短縮する条件で差が大きかった。これは衝動的な即時報酬追求と、待機そのものを避ける遅延嫌悪の両方が関与する可能性を示す[9]。

### 2. Dopamine transfer deficit は「手がかりから報酬へ学ぶ」問題として読める

TrippとWickensの dopamine transfer deficit 仮説は、報酬そのものへの反応よりも、報酬を予測する手がかりへドーパミン反応が移行する過程の異常に注目する[3]。強化学習的には、[[prediction errorの基礎]]や[[報酬予測誤差とドーパミン]]で扱う予測誤差信号が、将来の行動を安定化する手がかり価値へ十分に反映されない可能性として読める。これは、ADHD支援で即時フィードバックや明確な合図が効きやすい理由を説明する一つの計算論的候補である。

### 3. 実行機能と報酬系は競合仮説ではなく、課題で混ざる

実行機能課題で成績が悪い場合でも、原因は抑制制御だけとは限らない。課題が退屈で報酬が遠い、フィードバックが曖昧、待機コストが高い、方策が安定しない、という報酬・動機づけ要因が混ざる。逆に遅延報酬課題でも、選択肢の保持、規則理解、将来シミュレーションが必要になる。したがってADHD計算モデルでは、学習率、割引率、温度、反応バイアス、注意状態、試行間変動を同時に比較する設計が重要になる[4][6]。

### 4. 探索は障害でも強みでもなく、文脈依存の制御問題である

探索が高いことは、新規環境では有利な場合がある。しかし、学校課題、服薬、仕事、会計、対人約束のように、安定した方策を保つことが価値をもつ文脈では、探索過多や選択温度の高さは損失につながる。ADHDの探索を肯定/否定のどちらかで語るより、環境の報酬構造、フィードバック遅延、不確実性、課題切替コストを明示する方がよい。

### 5. 臨床資料との接続

NICEとAAPは、ADHDの診断・治療を、症状、機能障害、複数場面、併存症、本人・家族・学校との共有治療計画として扱う[1][7]。日本語資料でも、ADHDは年齢や発達に不釣り合いな注意・衝動性・多動性により生活上の困難が生じる状態として説明され、心理社会的治療、環境調整、薬物療法が柱になる[8][10]。計算モデルは診断名の代替ではなく、どの支援がどの計算過程に効きそうかを考える補助線である。

## 信頼できるソースの読み方

- 臨床判断の基準は、NICEやAAPのガイドライン、日本の学会・公的資料を優先する。計算論論文だけで診断や治療効果を語らない[1][7][8][10]。
- ADHD計算論研究では、Hauserらのneural gainモデル、Sonuga-Barkeの複数経路/遅延嫌悪モデル、TrippとWickensのdopamine transfer deficit仮説を、互いに排他的ではなく異なる階層の説明として読む[2][3][6]。
- 時間割引や遅延報酬の研究は、メタ分析を重視する。単一実験の「即時報酬を選んだ」という結果から、ADHD全般の性格特性へ飛躍しない[5]。
- 報酬感受性は、快感、接近動機づけ、価値学習、手がかり学習、努力コスト、遅延コストを分ける。用語が同じでも、課題によって測っているものが異なる。

## 日本語ソースで確認した点

日本語では、発達障害情報ポータル、厚生労働省関連ページ、日本小児神経学会のQ&A、MSDマニュアル日本語版を確認した。これらはADHDの基本的定義、診断が臨床的・包括的評価に基づくこと、心理社会的治療・環境調整・薬物療法の位置づけを確認する用途に適している[8][10]。一方、日本語でADHDの強化学習・計算論モデルを詳しく扱う中核資料は、今回確認した範囲では英語文献ほど多くなかった。そのため、計算論的主張は主に英語の査読論文・レビューに依拠した。

## 限界と未解決問題

- ADHDは異質性が大きく、単一の割引率、温度、学習率で全員を説明するのは無理がある。
- 遅延嫌悪、実行機能、時間知覚、反応時間変動、情動調整、併存症は相互に影響するため、単一課題の推定パラメータは文脈依存である。
- 薬物療法が計算パラメータをどう変えるかは、課題、年齢、薬剤、服薬状態、ベースライン症状によって異なる。臨床効果を「ドーパミンが増えたから報酬学習が正常化した」と単純化しない。
- 探索の高さが創造性や適応に寄与する可能性はあるが、臨床的困難の軽視につながらないよう、損失と利得の文脈を分ける必要がある。

## 次に学ぶべき概念

- delay aversion
- temporal discounting
- softmax temperature
- neural gain
- dopamine transfer deficit
- effort discounting
- response time variability
- executive function
- exploration-exploitation tradeoff
- computational phenotyping

## 関連ノート

- [[依存症と強化学習]]

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` の「疾患・症状モデル」または「推論・学習・意思決定」に、本ノート「ADHDと強化学習」を追加候補とする。
- `reinforcement learningの基礎`、`reward sensitivityとは何か`、`Marrの三階層と精神医学` から本ノートへの相互リンク候補。
- 将来 `delay aversion` や `temporal discountingと精神医学` を作成した場合、本ノートをADHD応用例としてリンクする。

## 参考文献

[1] National Institute for Health and Care Excellence. *Attention deficit hyperactivity disorder: diagnosis and management* (NICE Guideline NG87). 2018, updated. https://www.ncbi.nlm.nih.gov/books/NBK493361/

[2] Sonuga-Barke, E. J. S. (2005). Causal models of attention-deficit/hyperactivity disorder: from common simple deficits to multiple developmental pathways. *Biological Psychiatry*, 57(11), 1231-1238. https://doi.org/10.1016/j.biopsych.2004.09.008

[3] Tripp, G., & Wickens, J. R. (2008). Research review: dopamine transfer deficit: a neurobiological theory of altered reinforcement mechanisms in ADHD. *Journal of Child Psychology and Psychiatry*, 49(7), 691-704. https://doi.org/10.1111/j.1469-7610.2007.01851.x

[4] Sonuga-Barke, E. J. S., Sergeant, J. A., Nigg, J., & Willcutt, E. (2008). Executive dysfunction and delay aversion in attention deficit hyperactivity disorder: nosologic and diagnostic implications. *Child and Adolescent Psychiatric Clinics of North America*, 17(2), 367-384. https://doi.org/10.1016/j.chc.2007.11.008

[5] Marx, I., Hacker, T., Yu, X., Cortese, S., & Sonuga-Barke, E. J. S. (2021). ADHD and the choice of small immediate over larger delayed rewards: a comparative meta-analysis of performance on simple choice-delay and temporal discounting paradigms. *Journal of Attention Disorders*, 25(2), 171-187. https://doi.org/10.1177/1087054718772138

[6] Hauser, T. U., Fiore, V. G., Moutoussis, M., & Dolan, R. J. (2016). Computational psychiatry of ADHD: neural gain impairments across Marrian levels of analysis. *Trends in Neurosciences*, 39(2), 63-73. https://doi.org/10.1016/j.tins.2015.12.009

[7] Wolraich, M. L., Hagan, J. F., Allan, C., et al. (2019). Clinical practice guideline for the diagnosis, evaluation, and treatment of attention-deficit/hyperactivity disorder in children and adolescents. *Pediatrics*, 144(4), e20192528. https://doi.org/10.1542/peds.2019-2528

[8] 発達障害情報・支援センター. 「注意欠如多動性障害（ADHD）」. https://hattatsu.go.jp/supporter/education/understand/about-adhd/

[9] Marco, R., Miranda, A., Schlotz, W., et al. (2009). Delay and reward choice in ADHD: an experimental test of the role of delay aversion. *Neuropsychology*, 23(3), 367-380. https://doi.org/10.1037/a0014914

[10] 一般社団法人 日本小児神経学会. 「Q68：注意欠如・多動症（ADHD）とはどんな疾患ですか？」 https://www.childneuro.jp/general/6535/ / 「Q69：注意欠如・多動症（ADHD）にはどの様な治療法がありますか？」 https://www.childneuro.jp/general/6536/

## 更新ログ

- 2026-04-30: 初版作成。ADHD計算論研究、遅延報酬/時間割引、臨床ガイドライン、日本語公的・学会資料を確認。
