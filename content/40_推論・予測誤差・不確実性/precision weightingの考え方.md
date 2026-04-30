---
title: "precision weightingの考え方"
description: "予測誤差をどれだけ信じて学習や知覚に反映するかを、precision weightingとして整理し、精神病症状で何が過大・過小評価されるかを考える。"
aliases:
  - "precision weighting"
  - "精度重みづけ"
  - "予測誤差の精度重みづけ"
tags:
  - vault/計算論的精神医学
  - 種類/リサーチノート
research_question: "prediction errorの信頼度や重みづけとしてのprecisionを整理し、精神症状で何が過大・過小評価されるか考える。"
source_policy: "Friston、Adams、Sterzerらの予測符号化・精神病レビューと、precision weightingを直接扱う実験論文を中心にし、日本語資料は予測符号化、MMN、統合失調症病態の国内レビューで補助確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# precision weightingの考え方

## このノートの問い

予測符号化や自由エネルギー原理でいう `precision weighting` は、prediction error を単に「誤差の大きさ」として扱うのではなく、「その誤差をどれだけ信頼して、知覚・学習・行動更新に反映するか」として扱う考え方である。このノートでは、precision を「分散の逆数＝信頼度」として整理し、精神病症状、とくに幻覚・妄想・感覚減衰異常・MMN低下を考えるとき、どの階層の precision が過大評価または過小評価されうるかをまとめる。

## 先に要点

- precision はおおまかに「不確実性の低さ」であり、ガウス分布なら分散 $\sigma^2$ の逆数 $\pi = 1/\sigma^2$ と表せる。予測誤差 $\varepsilon$ は、しばしば $\pi\varepsilon$ のように precision で重みづけされ、信頼できる誤差ほど大きく学習・推論を動かす[1][2]。
- 予測符号化では、上位からの予測と下位からの感覚入力の差が prediction error になり、その prediction error のゲインやシナプス後感受性が precision の神経実装候補とみなされる[3][4]。
- 精神病の予測符号化モデルでは、単純に「予測が強すぎる」または「感覚が強すぎる」と言い切るより、階層ごとに prior precision、sensory/likelihood precision、prediction-error precision のバランスが崩れると考えるほうが安全である[4][5]。
- Adams, Friston らは、精神病症状を aberrant precision、すなわち信念や予測誤差の信頼度割り当ての異常として説明し、幻覚、妄想、感覚減衰の失敗、運動・眼球運動異常を同じ能動推論の枠組みに置いた[4]。
- Sterzer, Adams, Fletcher らのレビューでは、精神病では prior の precision 低下および sensory data/likelihood の precision 上昇が提案され、それにより prediction error が過大に重みづけられ、誤った更新や不適応な推論が生じるという「標準的説明」が整理されている。ただし、幻覚と妄想が同じ方向の異常で説明できるとは限らない点も強調される[5]。
- Haarsma らの実験研究は、健常者では環境の precision に応じた unsigned prediction error の重みづけが学習に役立ち、ドパミン操作や初回エピソード精神病でその重みづけが乱れることを示した[6]。
- 幻聴を含む幻覚では、感覚入力そのものの precision だけでなく、学習された知覚 prior が過大に重みづけられる場合があり、Powers, Mathys, Corlett は条件づけで誘発される幻覚を perceptual priors の overweighting として説明した[7]。
- 日本語資料では、MMN が予測符号化における予測と新規入力の比較による prediction error を反映し、統合失調症での MMN 減衰が一貫した生理学的異常として扱われる点が確認できる[8]。

## 背景

予測符号化は、脳が外界の原因を推論する階層的な生成モデルをもち、上位階層から下位階層へ予測を送り、下位階層から上位階層へ予測誤差を返すという見方である[3]。ここで重要なのは、誤差の大きさだけではない。同じ 10 の誤差でも、騒音だらけの環境で出た 10 と、安定した環境で出た 10 では意味が違う。後者のほうが「モデルを直すべきだ」という情報量が大きい。

この違いを表すのが precision である。統計的には precision は variance の逆数として扱える。高 precision とは「ばらつきが小さく、信頼できる」こと、低 precision とは「ばらつきが大きく、あまり信じないほうがよい」ことを意味する[1][2]。予測符号化では、prediction error を precision で重みづけるため、学習や知覚に効くのは「生の誤差」ではなく「信頼度つきの誤差」である。

## 基本概念

### precision

precision は「確信度」や「信頼度」と訳すと直感的だが、数学的には分布の鋭さである。ガウス分布なら、分散が小さいほど precision は高い。

$$
\pi = \frac{1}{\sigma^2}
$$

ここで $\pi$ が precision、$\sigma^2$ が分散である。prediction error を $\varepsilon$ とすると、precision-weighted prediction error は概念的には次のように書ける。

$$
\tilde{\varepsilon} = \pi \varepsilon
$$

この式は、「誤差が大きい」だけでなく「その誤差が信頼できる」ときに推論更新が強くなることを表す[1][2]。

### prediction error

prediction error は、予測と入力の差である。報酬学習では、期待した報酬と実際の報酬の差として扱える。知覚では、上位階層が予測した感覚入力と実際の感覚入力の差として扱える[3][6]。

### signed と unsigned prediction error

signed prediction error は、結果が期待より良いか悪いかという符号をもつ。報酬学習では価値更新に関係しやすい。unsigned prediction error は、良い・悪いではなく「どれだけ驚いたか」を表す。Haarsma らは、unsigned prediction error が上前頭皮質や背側前部帯状皮質で precision に応じて符号化され、学習に寄与することを示した[6]。

### precision weighting と神経実装

Bastos, Adams, Friston らの canonical microcircuit モデルでは、予測誤差ユニットのゲイン調整が precision weighting の実装候補になる[3]。Adams らは、このゲイン調整の異常が false inference、すなわち誤った知覚や信念を生みうると考えた[4]。この「ゲイン」は、ドパミン、アセチルコリン、NMDA/AMPA系、皮質内抑制など複数の神経機構と関係しうるため、precision を単一物質に還元しないほうがよい。

## 主要論点

### 1. 精神病では何が過大評価されるのか

標準的な精神病 predictive coding 説明では、下位感覚入力または likelihood の precision が高く見積もられすぎると、感覚由来の prediction error が過大に重みづけられる。すると本来ならノイズとして捨てるべき偶然の一致や些細な違和感が、「世界が変わった」「何か意味がある」という更新を強く引き起こす[4][5]。

この方向の異常は、妄想形成の初期にある「異常なサリエンス」や、関係念慮の素材になりやすい。つまり、外界の小さなズレや偶然を過大に信じることで、モデル更新が過剰に走る。

### 2. 何が過小評価されるのか

上位 prior の precision が低すぎると、既存の文脈や過去経験が入力を安定化する力を失う。Sterzer らは、精神病では prior precision の低下と sensory precision の上昇の相対的不均衡が提案されてきたと整理している[5]。この場合、知覚や信念は環境入力に過敏に更新され、安定した自己・世界モデルが保ちにくくなる。

ただし、幻覚では逆に、特定の知覚 prior が過大に重みづけられる場合がある。Powers らの条件づけ幻覚研究では、声を聞く人、とくに治療を求める群で、聴覚刺激に関する prior が知覚判断を強く引っ張ることが示された[7]。したがって「精神病＝prior が弱い」と固定せず、階層・症状・課題に分けて見る必要がある。

### 3. ドパミンは prediction error の内容ではなく重みを変える可能性がある

Haarsma らは、報酬分布のばらつきが異なる課題を用いて、precision-weighted unsigned prediction error が健常学習に役立ち、D2拮抗薬スルピリドでその重みづけが乱れること、初回エピソード精神病でも precision weighting が障害されることを報告した[6]。これは、ドパミンを「報酬そのもの」だけでなく、「どの prediction error をどれだけ信じるか」の調整因子として読む根拠になる。

一方で、この研究は signed prediction error の precision weighting については先行研究と同じ結果を再現していない。したがって、ドパミン・precision・精神病を一本線で結ぶより、課題、脳部位、signed/unsigned の違いを分ける必要がある[6]。

### 4. MMN低下は「予測誤差が小さい」のか「precisionが低い」のか

日本語の臨床神経生理学資料では、MMN は予測符号化理論に基づき、予測と新規入力の比較で生じる prediction error を反映すると説明され、統合失調症での MMN 減衰は一貫した生理学的異常として扱われている[8]。ただし、MMNの振幅低下をそのまま「prediction error が小さい」と読むのは単純化である。予測が弱い、入力の精度が低い、誤差ユニットのゲインが低い、NMDA依存の可塑性が弱い、階層間伝達が弱い、など複数の解釈がありうる。

小松の日本語レビューは、予測符号化の階層性とMMNを結び、神経基盤の未解明性を強調している[9]。したがって、MMNは precision weighting を考える入口として有用だが、単独で「どの precision が異常か」を決定する指標ではない。

### 5. 症状別の作業仮説

| 症状・現象 | 過大評価されうるもの | 過小評価されうるもの | 注意点 |
|---|---|---|---|
| 妄想形成初期 | 偶然の一致、違和感、感覚・社会的手がかりの prediction error precision | 安定した文脈 prior | 異常サリエンスやドパミン仮説と接続しやすいが、内容確定には社会的推論も必要 |
| 幻聴・幻覚 | 特定の perceptual prior、または内的発話の信頼度 | 外部入力による訂正、自己生成信号の感覚減衰 | Powers らは prior overweighting を示すが、全幻覚に一般化しすぎない[7] |
| 感覚減衰異常 | 自己生成感覚の prediction error | 運動指令・自己由来予測の precision | 自己と外界の境界感、作為体験と関係しうる[4] |
| MMN低下 | 該当なしと限らない | 聴覚変化に対する予測誤差信号またはそのゲイン | MMN振幅だけでは prior と likelihood のどちらの異常かは決めにくい[8][9] |
| 思考障害・意味のゆるみ | 遠い連想や文脈外特徴の salience | 文脈制約や意味的 prior | 日本語の意味表象研究は関連するが、precision weighting そのものの直接証拠ではない[10] |

## 信頼できるソースの読み方

この主題では、最も強いソースは、計算論的枠組みを定式化した原著・レビュー、精神病への適用を論じた主要レビュー、そして precision weighting を実験的に操作・測定した論文である。Friston の自由エネルギー原理、Mathys らの階層ベイズ学習、Bastos らの皮質マイクロ回路、Adams らの精神病モデル、Sterzer らの精神病 predictive coding レビューを理論の骨格として読む[1][2][3][4][5]。

ただし、理論論文は説明力が広いぶん、症状の臨床的個別性を過度に吸収しやすい。実験論文では、課題が報酬学習なのか知覚判断なのか、signed/unsigned prediction error のどちらを見ているのか、precision を実験的に操作したのかモデル上推定したのかを分けて読む必要がある[6][7]。

## 日本語ソースで確認した点

日本語で precision weighting そのものを詳細に解説する信頼資料は多くない。一方、J-STAGE の臨床神経生理学資料では、予測符号化、MMN、統合失調症との関係が確認できる。志賀・三浦・矢部は、MMNが予測と新規入力の比較による prediction error を反映し、統合失調症や発症ハイリスク期のバイオマーカー候補として扱われていることを整理している[8]。小松は、予測符号化の階層性とMMN研究の関係を日本語で概説している[9]。

また、笠井の精神神経学雑誌レビューは、統合失調症を単一原因ではなく、皮質/グルタミン酸系と皮質下/ドパミン系、発達、社会環境、脳と世界のアンマッチの循環として捉える作業仮説を示している[10]。これは precision weighting の直接資料ではないが、精神病モデルを「単一の重みづけ異常」に還元しないための国内臨床文脈として有用である。

## 限界と未解決問題

- precision weighting は便利な統一語だが、神経実装は一つではない。ドパミン、NMDA、AMPA、GABA、アセチルコリン、ノルアドレナリン、皮質階層、課題文脈が絡む。
- 「精神病では sensory precision が高い」「幻覚では prior precision が高い」といった説明は、症状や階層を指定しないと互いに矛盾して見える。
- computational psychiatry のモデルは、同じ行動データを複数モデルが説明できることがある。precision の推定値を臨床的実体として扱う前に、モデル比較、パラメータ回復、外的妥当性が必要である。
- MMN、fMRI prediction error、行動課題上の学習率は、すべて precision weighting に関係しうるが、同じものを測っているとは限らない。
- 日本語資料では、precision weighting という語に焦点を当てた精神医学レビューはまだ限られるため、英語文献を主軸にし、日本語資料は予測符号化・MMN・統合失調症病態の確認に使うのが現時点では妥当である。

## 次に学ぶべき概念

- 自由エネルギー原理
- 能動推論
- 階層ベイズモデル
- precision と uncertainty の違い
- sensory attenuation
- aberrant salience
- mismatch negativity
- signed prediction error
- unsigned prediction error
- hierarchical Gaussian filter
- NMDA受容体仮説
- ドパミンD2受容体と弁別学習

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `MOC｜計算論的精神医学.md` の「理論モデル」に「precision weightingの考え方」を追加候補。
- `MOC｜計算論的精神医学.md` の「推論・学習・意思決定」に「予測誤差の精度重みづけ」として追加候補。
- 将来「予測符号化」「自由エネルギー原理」「能動推論」の基礎ノートができたら、本ノートから内部リンク化する候補。

## 参考文献

[1] Friston, K. (2009). The free-energy principle: a rough guide to the brain? *Trends in Cognitive Sciences*, 13(7), 293-301. https://doi.org/10.1016/j.tics.2009.04.005

[2] Mathys, C., Daunizeau, J., Friston, K. J., & Stephan, K. E. (2011). A Bayesian foundation for individual learning under uncertainty. *Frontiers in Human Neuroscience*, 5, 39. https://doi.org/10.3389/fnhum.2011.00039

[3] Bastos, A. M., Usrey, W. M., Adams, R. A., Mangun, G. R., Fries, P., & Friston, K. J. (2012). Canonical microcircuits for predictive coding. *Neuron*, 76(4), 695-711. https://doi.org/10.1016/j.neuron.2012.10.038

[4] Adams, R. A., Stephan, K. E., Brown, H. R., Frith, C. D., & Friston, K. J. (2013). The computational anatomy of psychosis. *Frontiers in Psychiatry*, 4, 47. https://doi.org/10.3389/fpsyt.2013.00047

[5] Sterzer, P., Adams, R. A., Fletcher, P., Frith, C., Lawrie, S. M., Muckli, L., Petrovic, P., Uhlhaas, P., Voss, M., & Corlett, P. R. (2018). The predictive coding account of psychosis. *Biological Psychiatry*, 84(9), 634-643. https://doi.org/10.1016/j.biopsych.2018.05.015

[6] Haarsma, J., Fletcher, P. C., Griffin, J. D., Taverne, H. J., Ziauddeen, H., Spencer, T. J., Miller, C., Katthagen, T., Goodyer, I., Diederen, K. M. J., & Murray, G. K. (2021). Precision weighting of cortical unsigned prediction error signals benefits learning, is mediated by dopamine, and is impaired in psychosis. *Molecular Psychiatry*, 26, 5320-5333. https://doi.org/10.1038/s41380-020-0803-8

[7] Powers, A. R., Mathys, C., & Corlett, P. R. (2017). Pavlovian conditioning-induced hallucinations result from overweighting of perceptual priors. *Science*, 357(6351), 596-600. https://doi.org/10.1126/science.aan3458

[8] 志賀哲也, 三浦至, 矢部博興. (2023). ミスマッチ陰性電位によるシナプス可塑性の定量的観察と臨床治療評価. *臨床神経生理学*, 51(3), 138-142. https://doi.org/10.11422/jscn.51.138

[9] 小松三佐子. (2023). マーモセットの脳における階層的予測符号化の時空間構造. *臨床神経生理学*, 51(3), 120-125. https://doi.org/10.11422/jscn.51.120

[10] 笠井清登. (2025). 統合失調症の理解と支援のこれまでとこれから. *精神神経学雑誌*, 127(12), 849-860. https://doi.org/10.57369/pnj.25-134

## 更新ログ

- 2026-04-30: 初版作成。Friston、Adams、Sterzer、Haarsma らの英語文献と、日本語の予測符号化・MMN・統合失調症レビューを確認。
