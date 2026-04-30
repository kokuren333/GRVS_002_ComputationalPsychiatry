---
title: "predictive codingの基礎"
description: "階層的予測、prediction error、precision、top-down/bottom-up信号を整理し、古典文献と精神医学応用を確認する。"
aliases:
  - "predictive coding"
  - "予測符号化"
  - "予測処理"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
  - テーマ/予測処理
research_question: "階層的予測、prediction error、precision、top-down/bottom-up信号を整理し、predictive codingの古典文献と精神医学応用を確認する。"
source_policy: "計算論的神経科学・認知科学・精神医学の主要原著とレビューを優先し、日本語資料はJ-STAGE論文と国内公的研究機関資料で補助確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# predictive codingの基礎

## このノートの問い

predictive coding は、脳を「感覚入力をただ受け取る装置」ではなく、「階層的な内部モデルで入力を予測し、予測誤差を使ってモデルを更新する装置」と見る枠組みである。このノートでは、階層的予測、prediction error、precision、top-down / bottom-up 信号を整理し、古典文献と精神医学応用、とくに精神病・幻覚・妄想への接続を確認する。

## 先に要点

- predictive coding では、高次階層が低次階層の入力を予測し、低次階層は予測と実入力の差、つまり prediction error を上位へ返すと考える[1][2]。
- Rao and Ballard の視覚皮質モデルは、上位から下位への feedback が予測を運び、下位から上位への feedforward が残差誤差を運ぶという古典的定式化を与えた[1]。
- Friston の理論では、predictive coding は階層的生成モデルのもとで予測誤差を最小化する過程として整理され、自由エネルギー原理や能動推論と接続される[2][3]。
- precision は「誤差をどれだけ信頼して更新に使うか」を決める重みであり、単なる誤差の大きさより臨床応用で重要になる[3][5]。
- bottom-up 信号は「感覚入力そのもの」ではなく、上位モデルにとって説明しきれない予測誤差として理解されることが多い[1][5]。
- 精神医学応用では、精神病症状を「事前信念、感覚証拠、予測誤差、precision のバランス異常」として説明する研究がある。ただし、幻覚と妄想を同じ方向の単一異常で説明するのは危険である[6][7]。
- 日本語資料では、予測符号化は予測と予測誤差最小化に基づく制御理論として説明され、統合失調症・自閉スペクトラム症などの精神・神経疾患研究にも使われている[9][10]。

## 背景

古典的な知覚観では、感覚器から入った情報が下位から上位へ積み上がり、脳内で対象認識へ至ると考えやすい。predictive coding はこの見方を反転させる。知覚は入力の受動的な写しではなく、脳が「この入力を生んでいる原因は何か」を推論する過程である[4]。

この発想の現代的な古典は Rao and Ballard の視覚皮質モデルである。同論文は、自然画像を処理する階層モデルにおいて、高次領域から低次領域へ予測が送られ、低次領域からは予測しきれなかった残差が送られると説明した[1]。Friston はこの考えを、階層的生成モデル、予測誤差最小化、自由エネルギー原理の文脈で一般化した[2][3]。

計算論的精神医学では、この枠組みが「症状を主観的な訴えとしてだけでなく、推論・学習・不確実性処理の異常として記述する」ための道具になる。たとえば、幻覚は強すぎる perceptual prior や感覚 precision の低下として、妄想は異常な prediction error と belief updating として、精神病は階層的推論における precision 配分の異常として論じられる[6][7]。

## 基本概念

### 階層的生成モデル

predictive coding の基本図式では、脳は階層的な生成モデルを持つ。上位階層は抽象的な原因、文脈、規則を表し、下位階層はより具体的な感覚特徴を表す。上位階層は「下位階層にはこのような活動が生じるはずだ」と予測し、下位階層は実際の入力との差を返す[1][2]。

単純化すると、ある階層での予測誤差は次のように書ける。

$$
\varepsilon = y - \hat{y}
$$

ここで $y$ は実際の入力または下位階層からの信号、$\hat{y}$ は上位モデルによる予測、$\varepsilon$ は prediction error である。

### top-down 信号

top-down 信号は、高次階層から低次階層へ送られる予測である。視覚なら「この文脈なら縦線があるはず」「顔らしい配置があるはず」といった予測が、低次の感覚処理を制約する。Rao and Ballard の定式化では、feedback connections が低次活動の予測を運ぶ[1]。

ただし、top-down は「思い込み」や「意識的な期待」だけを意味しない。多くは無意識的で、身体状態、過去経験、文脈、課題目標、注意によって調整される。

### bottom-up 信号

bottom-up 信号は、低次階層から高次階層へ送られる prediction error として理解されることが多い。重要なのは、bottom-up が「生の感覚データそのもの」ではなく、「現在の予測では説明できなかった成分」だという点である[1][5]。

この見方では、脳はすべての入力を上へ送るのではなく、予測可能な成分を差し引き、驚きやズレを上位モデルに知らせる。これにより、冗長な情報を抑え、モデル更新に必要な情報へ処理資源を向けられる。

### prediction error

prediction error は、予測と入力の差である。知覚の文脈では、感覚予測誤差が「世界モデルが説明しきれていない入力」を表す。学習の文脈では、誤差がモデル更新を駆動する。既存ノートでは [[prediction errorの基礎]] と [[感覚予測誤差と知覚]] が直接の接続先になる。

ただし、prediction error は単一の信号ではない。感覚予測誤差、報酬予測誤差、社会的予測誤差、内受容予測誤差は、数式上は似ていても、観測方法、時間スケール、神経基盤が異なる。

### precision

precision は、不確実性の低さ、または信頼度を表す。ガウス分布なら、分散 $\sigma^2$ の逆数として表せる。

$$
\pi = \frac{1}{\sigma^2}
$$

予測誤差 $\varepsilon$ が precision $\pi$ で重みづけられると、概念的には $\pi\varepsilon$ のような precision-weighted prediction error になる。誤差が同じ大きさでも、信頼できる入力から来た誤差なら強く更新し、ノイズの多い入力から来た誤差なら弱く扱う[3][5]。この点は [[precision weightingの考え方]] と [[uncertaintyの種類]] に接続する。

## 主要論点

### 1. predictive coding は「上からの予測」と「下からの誤差」の循環である

最も基本的な理解は、高次階層が予測を送り、低次階層が予測誤差を返す循環である。Rao and Ballard は、視覚皮質において feedback が予測を、feedforward が residual error を担うモデルを提示し、古典的受容野の外側からの文脈効果を説明しようとした[1]。

Bastos らは、この図式を皮質の canonical microcircuit と対応づけ、深層からの feedback、表層からの feedforward、予測誤差ユニットのゲイン調整といった神経実装候補を整理した[5]。つまり predictive coding は単なる比喩ではなく、皮質階層、層構造、周波数帯域、神経修飾と結びつけて検討されている。

### 2. precision は注意・信頼度・学習率をつなぐ

予測誤差がモデルを更新するなら、「どの誤差を信じるか」が問題になる。安定した環境で予測が外れたならモデルを直す価値が高い。一方、ノイズだらけの環境で予測が外れても、それは環境のランダム性かもしれない。precision はこの違いを表す[3][5]。

認知的には、precision は注意に近い働きを持つ。どの入力を信頼し、どの誤差を増幅するかを決めるからである。臨床的には、precision の誤配分は、偶然の刺激に過剰な意味を与える、逆に重要な変化を無視する、強い prior に入力が訂正されない、といった異なる症状仮説につながる[6][7]。

### 3. 精神病応用では「prior が強い/弱い」だけでは足りない

精神病の predictive coding モデルでは、初期には「異常な prediction error が妄想形成を駆動する」という説明が強調された。Adams らは、精神病症状を階層的推論、感覚減衰、precision 異常、能動推論の枠組みで整理した[6]。Sterzer らは、精神病では prior precision の低下や sensory data / likelihood precision の上昇により、prediction error が過大に重みづけられ、不適応な推論が起こるという標準的説明をまとめている[7]。

ただし、幻覚では「強すぎる prior」が有力な説明になる場面もある。既存ノート [[幻覚と予測処理]] で扱ったように、刺激がないのに知覚が生じる場合、感覚証拠より perceptual prior が強く働いている可能性がある。一方、[[妄想とbelief updating]] では、偶然の誤差やサリエンスが信念更新を過剰に駆動する可能性が問題になる。したがって、症状ごとに、どの階層の prior、likelihood、prediction error、precision が変化しているのかを分ける必要がある。

### 4. predictive coding と自由エネルギー原理は同じではないが接続する

predictive coding は、階層的予測と予測誤差伝達の計算様式を指すことが多い。自由エネルギー原理は、自己組織化システムが感覚入力の驚き、またはその上界である自由エネルギーを最小化するという、より広い理論枠組みである[3]。

Friston の議論では、predictive coding は自由エネルギー最小化を神経回路で実装する一つの形式として位置づく[2][3]。さらに能動推論では、脳は内部モデルを更新するだけでなく、行動によって感覚入力を予測に合うように変える。つまり、知覚は「予測を入力に合わせる」過程、行為は「入力を予測に合わせる」過程として読める。

### 5. 何でも predictive coding で説明しない

predictive coding は強力な統一枠組みだが、便利すぎるため濫用しやすい。観察された脳活動や症状をただ「予測誤差」と呼ぶだけでは、何を予測し、何が誤差で、どの precision が変化し、どのモデルが代替説明より優れているのかが不明になる。

計算論的精神医学で使うなら、少なくとも、対象となる階層、変数、時間スケール、観測指標、症状との対応を明示する必要がある。これは [[Marrの三階層と精神医学]] のうち、計算論レベル、アルゴリズムレベル、実装レベルを混同しないという注意にもつながる。

## 信頼できるソースの読み方

このテーマで最も強く扱うべきソースは、Rao and Ballard の古典的原著[1]、Friston の皮質応答理論と自由エネルギー原理に関する原著・理論論文[2][3]、Bastos らの皮質回路レビュー[5]である。これらは、top-down 予測、bottom-up 予測誤差、precision、神経回路実装の骨格を与える。

概念全体の見取り図には Clark の認知科学レビューが有用である[4]。ただし、Clark は哲学・認知科学寄りであり、神経実装や臨床モデルの一次根拠としては Rao、Friston、Bastos、Adams、Sterzer を優先する。

精神医学応用では、Adams ら[6]と Sterzer ら[7]を中核レビューとして読む。これらは精神病の予測符号化モデルを整理するが、理論の抽象度が高いため、個別症状や患者群にそのまま当てはめるのではなく、幻覚、妄想、感覚減衰、MMN、薬理、発達などの実証研究と照合する必要がある。

日本語資料は、概念の一次根拠としては英語原著に譲るが、国内の研究文脈を確認するのに有用である。J-STAGE の小松論文は、予測符号化の階層性と MMN 研究の関係を日本語で概説している[8]。NCNP の公式ページは、国内の計算論的精神医学研究で predictive coding が精神・神経疾患理解に使われていることを確認する資料として扱える[9]。岡本の医学書院記事は、予測符号化と能動推論を認知・意思決定の文脈で日本語整理した資料として補助的に使える[10]。

## 日本語ソースで確認した点

日本語では、J-STAGE の小松論文で、脳が感覚入力に対して予測を生成し、実入力との比較に基づく予測誤差に応じて内部モデルを更新するという予測符号化の基本説明を確認した。また、MMN が予測符号化の枠組みで議論され、統合失調症などのバイオマーカー研究と接続される点も確認した[8]。

NCNP 神経研究所 疾病研究第七部 計算論的精神医学研究室の公式ページでは、予測と予測誤差最小化に基づく制御の計算理論として predictive coding が説明され、統合失調症・自閉スペクトラム症をはじめとする精神・神経疾患のシステムレベル病態理解に使われていることを確認した[9]。

岡本の「予測符号化と能動的推論による認知と意思決定」では、認知がトップダウン予測をボトムアップ感覚入力と一致させる過程であり、行動は感覚入力を予測に合うよう変える過程として説明されている[10]。これは自由エネルギー原理・能動推論への橋渡しとして有用だが、本ノートでは基礎概念の補助資料として扱った。

## 限界と未解決問題

predictive coding は理論的射程が広いぶん、実証的に厳密化しないと「何でも説明できる」枠組みになりやすい。特に精神医学応用では、同じ幻覚や妄想でも、強い prior、弱い prior、過剰な sensory precision、低い sensory precision、異常な salience、感覚減衰の失敗など、複数の説明がありうる[6][7]。

また、top-down / bottom-up という言葉も単純ではない。解剖学的な feedback / feedforward、機能的な予測 / 誤差、周波数帯域、意識的期待、注意、課題文脈が混ざりやすい。Bastos らのような回路モデルはこの対応を整理するが、すべての皮質領域や精神症状にそのまま当てはまるわけではない[5]。

precision の神経実装も未解決である。ドーパミン、アセチルコリン、ノルアドレナリン、NMDA/AMPA、GABA、皮質ゲイン制御など複数の候補があり、どの precision をどの神経機構が担うかは階層と課題によって変わる。

最後に、predictive coding は臨床診断そのものではない。症状を説明する機構仮説としては有用だが、診断分類、治療選択、当事者の経験理解、社会的要因の分析を置き換えるものではない。

## 次に学ぶべき概念

- prediction error
- precision weighting
- 自由エネルギー原理
- 能動推論
- 階層ベイズモデル
- mismatch negativity
- sensory attenuation
- aberrant salience
- belief updating
- computational anatomy of psychosis

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜計算論的精神医学.md` の「理論モデル」に「predictive codingの基礎」を追加候補。
- 「推論・学習・意思決定」に、prediction error、precision weighting、belief updating、uncertainty と並べる候補。
- 「症状・疾患モデル」に、幻覚、妄想、精神病、統合失調症、ASD への predictive coding 応用を束ねる小見出しを作る候補。
- 将来の保存先候補: `10_理論モデル/predictive codingの基礎.md`。ただし今回は指定どおり未分類・インボックスに保存。

## 参考文献

[1] Rao, R. P. N., & Ballard, D. H. (1999). Predictive coding in the visual cortex: A functional interpretation of some extra-classical receptive-field effects. *Nature Neuroscience*, 2, 79-87. https://doi.org/10.1038/4580

[2] Friston, K. (2005). A theory of cortical responses. *Philosophical Transactions of the Royal Society B: Biological Sciences*, 360(1456), 815-836. https://doi.org/10.1098/rstb.2005.1622

[3] Friston, K., & Kiebel, S. (2009). Predictive coding under the free-energy principle. *Philosophical Transactions of the Royal Society B: Biological Sciences*, 364(1521), 1211-1221. https://doi.org/10.1098/rstb.2008.0300

[4] Clark, A. (2013). Whatever next? Predictive brains, situated agents, and the future of cognitive science. *Behavioral and Brain Sciences*, 36(3), 181-204. https://doi.org/10.1017/S0140525X12000477

[5] Bastos, A. M., Usrey, W. M., Adams, R. A., Mangun, G. R., Fries, P., & Friston, K. J. (2012). Canonical microcircuits for predictive coding. *Neuron*, 76(4), 695-711. https://doi.org/10.1016/j.neuron.2012.10.038

[6] Adams, R. A., Stephan, K. E., Brown, H. R., Frith, C. D., & Friston, K. J. (2013). The computational anatomy of psychosis. *Frontiers in Psychiatry*, 4, 47. https://doi.org/10.3389/fpsyt.2013.00047

[7] Sterzer, P., Adams, R. A., Fletcher, P., Frith, C., Lawrie, S. M., Muckli, L., Petrovic, P., Uhlhaas, P., Voss, M., & Corlett, P. R. (2018). The predictive coding account of psychosis. *Biological Psychiatry*, 84(9), 634-643. https://doi.org/10.1016/j.biopsych.2018.05.015

[8] 小松三佐子. (2023). マーモセットの脳における階層的予測符号化の時空間構造. *臨床神経生理学*, 51(3), 120-125. https://doi.org/10.11422/jscn.51.120

[9] 国立精神・神経医療研究センター 神経研究所 疾病研究第七部 計算論的精神医学研究室. 計算論的精神医学研究室. https://www.ncnp.go.jp/nin/guide/r7/lab/lab02.html

[10] 岡本仁. (2019). 予測符号化と能動的推論による認知と意思決定. *生体の科学*, 70(1), 43-47. https://doi.org/10.11477/mf.2425200946

## 更新ログ

- 2026-04-30: 初版作成。predictive coding の古典文献、precision と top-down/bottom-up 信号、精神医学応用、日本語資料、関連ノートと MOC 更新候補を整理。
