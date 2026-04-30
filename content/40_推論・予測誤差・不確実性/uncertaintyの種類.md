---
title: "uncertaintyの種類"
description: "risk、ambiguity、volatility、estimation uncertainty、expected uncertainty、unexpected uncertaintyを、Bayesian learning、HGF、精神医学研究の文脈で区別する。"
aliases:
  - "不確実性の種類"
  - "uncertainty taxonomy"
tags:
  - vault/計算論的精神医学
  - 種別/リサーチノート
research_question: "risk、ambiguity、volatility、estimation uncertainty、expected uncertainty、unexpected uncertaintyはどう違い、Bayesian learning、HGF、精神医学研究ではどう扱われるか。"
source_policy: "意思決定理論の古典、計算論的神経科学・計算論的精神医学の原著論文とレビューを優先し、日本語ではJ-STAGE、脳科学辞典、NCNPの公的解説を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# uncertaintyの種類

## このノートの問い

risk、ambiguity、volatility、estimation uncertainty、expected uncertainty、unexpected uncertaintyを混同せず、計算論的精神医学で読める形に整理する。特に、Bayesian learning と Hierarchical Gaussian Filter（HGF）では、どの不確実性が「観測ノイズ」「未知パラメータ」「環境変化」「階層的な精度・分散」としてモデル化されるのかを区別する。

## 先に要点

- risk は「確率分布は既知だが、結果は確率的に揺らぐ」不確実性である。Knightの古典的区別では、測定・保険可能なリスクと、確率自体が明確でない不確実性が分けられる[1]。
- ambiguity は「結果の確率分布そのものが不明、または十分に信頼できない」状態で、Ellsberg型の意思決定研究では risk と区別される[2]。
- estimation uncertainty は、Bayesian learningでいえば「未知の確率、価値、状態、パラメータを推定しているために残る不確実性」であり、サンプルが増えれば原理的には減る[3]。
- volatility は「環境の潜在状態や報酬確率が時間とともに変化する度合い」であり、単なる観測ノイズではなく、過去データをどの程度忘れて学習率を上げるべきかを左右する[4]。
- expected uncertainty は、現在の文脈内で予想される既知の不確実性で、Yu & Dayanでは主に手がかり・観測の信頼性の低さとして扱われ、アセチルコリン系との関連が仮説化された[5]。
- unexpected uncertainty は、既存の文脈・ルール・潜在状態が変わった可能性を示す不確実性で、Yu & Dayanではノルエピネフリン系との関連が仮説化された[5]。
- HGFは、観測レベル、信念レベル、volatilityレベルを階層化し、予測誤差を精度で重みづけて更新する枠組みである。したがって「不確実性の種類」を、単なる用語分類ではなく、階層的な生成モデルのどの水準の分散・精度かとして扱える[6][7]。
- 精神医学研究では、不確実性の過大・過小評価や、volatility変化への学習率調整の偏りが、不安、抑うつ、精神病症状、依存などの症状理解に使われる。ただし、疾患名に一対一対応するバイオマーカーとしてはまだ未成熟である[8][9]。

## 背景

「uncertainty」は、日常語では単に「わからなさ」だが、計算モデルでは複数の原因を区別する必要がある。例えば、コインの表が出る確率を正確に0.5と知っていても次の結果は不確実である。これは risk に近い。一方、コインが偏っているかどうか自体が不明なら、確率パラメータの ambiguity または estimation uncertainty がある。さらに、途中でコインがすり替えられるなら、volatility や unexpected uncertainty が関わる。

この区別は、精神医学では重要である。不安の研究では「悪いことが起きる確率」だけでなく、「いつ起きるか」「予測できるか」「環境が変わったのか」「自分の推定がどの程度信頼できるか」が症状や回避行動を左右する[10]。計算論的精神医学は、こうした主観的・行動的現象を、生成モデル、強化学習、ベイズ推論、神経修飾系の仮説と結びつける領域として位置づけられる[8][11][12]。

## 基本概念

### risk

risk は、結果の確率分布が既知、または少なくともモデル内で既知として扱われる場合の不確実性である。典型例は「報酬確率が0.7とわかっている選択肢」や「既知の分散を持つ観測ノイズ」である。Knightの古典的な議論では、risk は測定可能な確率に基づく不確実性であり、確率が明確でない uncertainty と区別される[1]。

計算モデルでは、risk はしばしば「不可約なアウトカムノイズ」として残る。Payzan-LeNestour & Bossaertsは、restless bandit課題において、既知の報酬確率のもとでも結果が確率的に揺れる不確実性を risk と呼び、推定不確実性や unexpected uncertainty と分けた[3]。

### ambiguity

ambiguity は、確率分布そのものが不明、または確率推定に十分な根拠がない状態を指す。Ellsbergの古典的論文は、同じ期待値のように見えても、人は既知確率のくじと未知確率のくじを同じようには扱わないことを示し、risk と ambiguity の区別を意思決定理論に定着させた[2]。

Bayesian learningの文脈では、ambiguityは未知パラメータに対する事前分布・事後分布として表現できる。ただし、経済学・行動意思決定でいう ambiguity は、単なる「推定分散が大きい」状態だけでなく、モデル集合自体への不信や曖昧性回避も含む場合がある。

### estimation uncertainty

estimation uncertainty は、未知の確率・価値・状態・パラメータを推定しているために生じる不確実性である。たとえば腕Aの報酬確率をまだ十分に観測していないとき、平均報酬の推定値だけでなく、その推定の分散も保持する必要がある。

Bayesian learningでは、事後分布の幅が estimation uncertainty を表す。データが増え、環境が安定していれば、一般にこの不確実性は減る。しかし環境が volatile であれば、古い観測は現在の状態をあまり保証しないため、estimation uncertainty は単純には減らない[3][4]。

### volatility

volatility は、環境の潜在状態、報酬確率、規則、連合関係が時間的にどれだけ変わるかを表す。Behrensらは、人が報酬環境のvolatilityを推定し、それに応じて過去アウトカムへの重みづけや学習率を変えることを示した[4]。

HGFでは、下位の状態がガウスランダムウォークで変化し、そのステップサイズまたは分散が上位状態によって制御される。つまり volatility は「今の観測がどれだけ変わりやすい世界から来たのか」という上位階層の信念として扱われる[6][7]。

### expected uncertainty

expected uncertainty は、現在の文脈が変わっていないとしても予想される不確実性である。Yu & Dayanの枠組みでは、手がかりが本質的に信頼できない、観測がノイズを含む、同じ文脈内で結果が確率的に揺れる、といった場合がこれに当たる[5]。

神経計算論的には、expected uncertainty は「今の予測をどの程度信用すべきか」を調整する信号として扱われる。Yu & Dayanは、expected uncertaintyをアセチルコリン系、unexpected uncertaintyをノルエピネフリン系に対応づける仮説を出したが、これは直接の一対一対応というより、注意・学習率調整の機能仮説として読むべきである[5]。

### unexpected uncertainty

unexpected uncertainty は、単なるノイズでは説明しにくい観測が来たとき、「文脈、ルール、潜在状態が変わったのではないか」と推定する不確実性である。たとえば、長く有利だった選択肢が突然不利になった場合、単発の外れなのか、環境の切り替わりなのかを区別する必要がある。

Bayesian learningでは、unexpected uncertainty は change point、hazard rate、volatilityの上昇、または上位状態の変化としてモデル化できる。学習率は、予測誤差の大きさだけでなく、それが expected uncertainty の範囲内か、unexpected uncertainty を示すものかによって変わる[3][5][9]。

## 主要論点

### 1. risk と ambiguity は「確率が既知か」で分ける

risk と ambiguity の最小区別は、アウトカムがランダムかどうかではなく、ランダム性の確率構造が既知かどうかである。risk は確率分布を知っていても残るばらつき、ambiguity は確率分布そのものへの不確実性である[1][2]。

ただし、実験研究では ambiguity と estimation uncertainty が近い意味で使われることがある。Bayesian modelで未知確率に事前分布を置くなら、ambiguityは推定対象の不確実性として扱える。一方、Ellsberg型の ambiguity は「確率を一つの主観分布に還元してよいのか」という規範理論上の問題も含む。

### 2. estimation uncertainty と expected uncertainty は同じではない

estimation uncertainty は「自分の推定値の不確かさ」であり、学習により減る余地がある。expected uncertainty は「今の文脈内で予想されるノイズや手がかりの不信頼性」であり、たとえ十分学習しても残る場合がある[3][5]。

例として、報酬確率が未知なら estimation uncertainty が大きい。報酬確率を十分推定して0.7だとわかっても、各試行の結果は30%の確率で外れる。この残りのばらつきは risk または expected uncertainty に近い。

### 3. volatility と unexpected uncertainty は時間スケールが違う

unexpected uncertainty は「いま変化が起きたかもしれない」という事象レベルの疑いである。volatility は「この環境はどの程度変わりやすいか」という時間的構造への信念である。頻繁なunexpected uncertaintyの経験は、上位のvolatility推定を上げる可能性があるが、両者は同義ではない[4][5][7]。

HGFでいえば、予測誤差は下位水準で発生し、その精度重みづけが信念更新を決める。volatilityは、下位状態がどれだけ変化しうるかを制御する上位状態として表現される[6][7]。

### 4. 精神医学では「何の不確実性を誤推定しているか」を問う

不安・抑うつ研究では、不確実性一般への反応だけでなく、expected uncertainty と unexpected uncertainty の分離が重要になる。Pulcu & Browningは、情動障害では expected uncertainty と unexpected uncertainty の推定の誤りが、ネガティブ事象への過剰な影響や学習率調整の異常に関わる可能性を整理している[9]。

臨床的には、「不確実性に弱い」とまとめるより、少なくとも次を分ける必要がある。

- 既知の悪い確率に過敏なのか。
- 確率が未知であることに耐えにくいのか。
- 環境変化を過大評価してすぐ学習率を上げるのか。
- 逆に、環境変化に鈍く、古い信念を更新できないのか。
- 観測ノイズとルール変更を取り違えているのか。

この分解が、計算論的精神医学におけるモデルベースの症状理解につながる[8][11][12]。

## 信頼できるソースの読み方

このトピックでは、用語が分野ごとに少しずれるため、単一の辞書的定義ではなく、モデル内で何を表す語かを確認する必要がある。

- risk / ambiguity: Knight、Ellsbergなど意思決定理論の古典を基準にする。ただし現代の実験論文では ambiguity が estimation uncertainty と近く使われる場合がある[1][2][3]。
- expected / unexpected uncertainty: Yu & Dayanの神経修飾系モデルを基準にする。アセチルコリン・ノルエピネフリン対応は仮説として読み、過度に局在化しない[5]。
- volatility: Behrensらの揺らぐ報酬環境での学習率調整、HGFの階層的分散・精度の扱いを基準にする[4][6][7]。
- 精神医学応用: 個別疾患の断定より、計算パラメータが症状次元や課題行動を説明するか、再現性・臨床的有用性があるかを確認する[8][9][10]。

## 日本語ソースで確認した点

日本語では、uncertaintyの下位分類そのものを体系的に説明する資料は英語論文ほど多くない。一方、計算論的精神医学の位置づけについては、山下によるJ-STAGE論文、脳科学辞典、NCNPの解説が信頼できる入口になる[11][12][13]。

これらの日本語資料では、計算論的精神医学は、数理モデルやデータ科学によって精神障害の症状・行動・神経機構を架橋する研究領域として説明される[11][12]。また、データ駆動型と理論駆動型の区別が明示され、HGFやBayesian learningのような生成モデルは後者に近い位置づけで読める[12]。本ノートの用語整理は、日本語資料の一般的説明を土台にしつつ、各不確実性の定義は英語原著・レビューで補った。

## 限界と未解決問題

- 用語の粒度が論文ごとに異なる。特に ambiguity、estimation uncertainty、expected uncertainty は、課題設計によって重なって見える。
- HGFの「volatility」は、経済学や金融でいう価格変動率と同じ語だが、計算論的精神医学では潜在状態の変化しやすさ、分散、精度重みづけの階層として読む必要がある。
- 神経修飾系との対応は有用な仮説だが、アセチルコリン = expected uncertainty、ノルエピネフリン = unexpected uncertainty と固定的に暗記すると過剰単純化になる[5]。
- 精神疾患研究では、課題、モデル、推定手法、薬物、症状次元が異なるため、同じ「不確実性の誤推定」でも疾患横断的に同じ機序とは限らない[8][9]。
- 臨床応用には、モデル比較、パラメータ回復、事前登録、外部妥当性、治療反応予測などの検証が必要である。

## 次に学ぶべき概念

- Bayesian learning
- posterior uncertainty
- precision weighting
- prediction error
- learning rate
- change point model
- hazard rate
- volatility learning
- Hierarchical Gaussian Filter（HGF）
- active inference
- intolerance of uncertainty
- computational phenotyping

## 関連ノート

- [[Bayesian brain仮説]]

## MOC更新候補

- `MOC｜計算論的精神医学.md` に「基礎概念」または「Bayesian learning / HGF」節を作る場合、本ノート `uncertaintyの種類` を追加候補にする。
- 将来 `Bayesian learning`、`Hierarchical Gaussian Filter`、`precision weighting` のノートが作成されたら、本ノートから相互リンクする。

## 参考文献

[1] Knight, F. H. (1921). *Risk, Uncertainty and Profit*. Library of Congress. https://www.loc.gov/item/21012860/

[2] Ellsberg, D. (1961). Risk, Ambiguity, and the Savage Axioms. *The Quarterly Journal of Economics*, 75(4), 643-669. https://doi.org/10.2307/1884324

[3] Payzan-LeNestour, E., & Bossaerts, P. (2011). Risk, unexpected uncertainty, and estimation uncertainty: Bayesian learning in unstable settings. *PLOS Computational Biology*, 7(1), e1001048. https://doi.org/10.1371/journal.pcbi.1001048

[4] Behrens, T. E. J., Woolrich, M. W., Walton, M. E., & Rushworth, M. F. S. (2007). Learning the value of information in an uncertain world. *Nature Neuroscience*, 10, 1214-1221. https://doi.org/10.1038/nn1954

[5] Yu, A. J., & Dayan, P. (2005). Uncertainty, neuromodulation, and attention. *Neuron*, 46(4), 681-692. https://doi.org/10.1016/j.neuron.2005.04.026

[6] Mathys, C., Daunizeau, J., Friston, K. J., & Stephan, K. E. (2011). A Bayesian Foundation for Individual Learning Under Uncertainty. *Frontiers in Human Neuroscience*, 5, 39. https://doi.org/10.3389/fnhum.2011.00039

[7] Mathys, C. D., Lomakina, E. I., Daunizeau, J., Iglesias, S., Brodersen, K. H., Friston, K. J., & Stephan, K. E. (2014). Uncertainty in perception and the Hierarchical Gaussian Filter. *Frontiers in Human Neuroscience*, 8, 825. https://doi.org/10.3389/fnhum.2014.00825

[8] Huys, Q. J. M., Maia, T. V., & Frank, M. J. (2016). Computational psychiatry as a bridge from neuroscience to clinical applications. *Nature Neuroscience*, 19, 404-413. https://doi.org/10.1038/nn.4238

[9] Pulcu, E., & Browning, M. (2019). The Misestimation of Uncertainty in Affective Disorders. *Trends in Cognitive Sciences*, 23(10), 865-875. https://doi.org/10.1016/j.tics.2019.07.007

[10] Grupe, D. W., & Nitschke, J. B. (2013). Uncertainty and Anticipation in Anxiety: An integrated neurobiological and psychological perspective. *Nature Reviews Neuroscience*, 14(7), 488-501. https://doi.org/10.1038/nrn3524

[11] 山下祐一 (2022). 計算論的精神医学：精神医学における計算理論と知能モデルの役割と展望. *日本神経回路学会誌*, 29(2), 37-40. https://doi.org/10.3902/jnns.29.37

[12] 山下祐一 (2021). 計算論的精神医学. *脳科学辞典*. https://doi.org/10.14931/bsd.9924

[13] 国立精神・神経医療研究センター (2020). 計算論的精神医学のデータベースの構築～精神疾患の理解と治療法の解決に向けて～. https://www.ncnp.go.jp/topics/2020/20201204.html

## 更新ログ

- 2026-04-30: 初版作成。risk、ambiguity、volatility、estimation uncertainty、expected uncertainty、unexpected uncertaintyを整理し、Bayesian learning、HGF、精神医学研究との対応を追加。
