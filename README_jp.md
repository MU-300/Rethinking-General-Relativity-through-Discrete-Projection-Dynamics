**[English Version (英語) README.md](./README.md)**
* **Author / 著者:** Moriaki Mizuno (`MU-300`)
* **Framework / 体系:** Principal Ideal Cosmology (単項イデアル宇宙論)
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
* **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。
## Scope & Axiomatic Boundaries / 適用範囲および公理的境界
> **Axiomatic Foundation / 公理的基盤:**  
> This repository operates strictly within the metric-free framework of **Principal Ideal Cosmology**, anchored by the dual Zero Seat ($P_1 + P_2 + 0 = 1 + 0$, $P_1 P_2 = 0$) and discrete cyclic frame rates $C_n$. See [Scope & Axiomatic Boundaries (0. Axiom of the Zero Seat)](https://github.com/MU-300/MU-300/blob/main/README.md) for full definitions.  
> 本リポジトリは、計量を排した「**Principal Ideal Cosmology**」の体系（ゼロ座の二重性 $P_1 + P_2 + 0 = 1 + 0, \; P_1 P_2 = 0$ および離散フレームレート $C_n$）に基づいています。定義の詳細は親ドキュメントの [Scope 0項（ゼロ座の公理）]([https://mu-300.github.io/Principal-Ideal-Cosmology/](https://github.com/MU-300/MU-300/blob/main/README.md)) を参照してください。
### 1. Axiom of Dimensionlessness & Metric-Free Formulation (無次元性および計量排除の公理)
All algebraic operations in this framework—specifically cyclic frame-rate rotation ( $`C_n`$) and orthogonal projection ( $` P_1 + P_2 = 1, \; P_1 P_2 = 0`$)—are strictly defined over **dimensionless, metric-free algebraic structures**. This architecture does not incorporate external physical units (e.g., SI units such as meters, seconds, kilograms, or joules), continuous spacetime metrics, or empirical dimensional constants.
本体系におけるすべての代数的演算――すなわち基本フレームレート $`C_n `$ における離散回転および直交射影（$` P_1 + P_2 = 1, \; P_1 P_2 = 0`$ ）――は、 **物理単位や連続時空の計量を一切排除した純粋な無次元構造** の上で厳密に定義される。メートル、秒、キログラム、ジュールなどの外部計量単位や経験的な次元付き物理定数は本公理系に含まれない。

### 2. Post-Hoc Nature of Physical Scales (物理的スケールの事後性)
Dimensional quantities (length, time, mass, energy) are neither axioms nor derived outputs of this model. Rather, physical scales are *post-hoc* interpretive labels assigned only when an external observer introduces a reference yardstick. Consequently, quantitative fitting to dimensional experimental values is explicitly **out of scope**.
長さ・時間・質量・エネルギーなどの次元を持つ物理量は、本モデルの公理でも導出対象でもない。物理的スケールとは、観測者が外部の参照基準（ものさし）を導入した際に事後的に貼り付けられる解釈ラベルにすぎない。したがって、次元付き実験値への定量的フィッティングは本体系の **適用範囲外（Out of Scope）** とする。

### 3. Criteria for Structural & Topological Evaluation (構造的・トポロジカルな検証基準)
The validity of this framework is evaluated solely by its discrete algebraic consistency and structural invariants across scales:
本体系の正当性は、連続計量値の近似精度ではなく、スケールを超えて保存される以下の離散代数的整合性と構造的不変量のみによって評価される：
* **Symmetry Condensation & Degeneracy:** Allowed branching counts, principal ideal ( $`P_1`$) condensation ratios, and root-system partitions.
  （**対称性の凝縮と縮退：** 許容される分岐数、単項イデアル $`P_1`$ への回収比率、およびルート系の分割構造）
* **Orthogonal Apoptosis & Phase Cancellation:** Elimination of redundant degrees of freedom into $`P_2 `$ and discrete interference/cancellation patterns under $` C_n`$ sampling.
  （**直交アポトーシスと位相相殺：** 余剰自由度の $`P_2 `$ への排出条件、および $` C_n`$ サンプリング下における離散干渉・相殺パターン）
* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling.
  （**階層間同型性：** 次元の再スケーリングを介さない、異なる物理・情報階層間での自己相似的な構造対応）

---

## 導入：なぜ「等価原理の見直し」と「離散」から始めるのか

中学・高校の物理教育は、決定論的な美しさを教えてくれる反面、出発点に2つの大きなすり替えを含んでいます。

1. **質量を無視したのに、あとから「引力」を原因に据える矛盾**
   落体の実験では、重い物も軽い物も同じように落ちます（等価原理）。最初は質量を無視して $y = vt$ や $y = \frac{1}{2}gt^2$ を扱うにもかかわらず、のちに運動方程式 $m\ddot{y} = -mg$ へ**わざわざ両辺に質量 $m$ を導入してから消去**し、「質量が引っ張り合う」という物語へ戻ってしまいます。
2. **観測は $t_1, t_2, \dots$ と離散なのに、「積分（連続）」を正とする錯覚**
   ガリレオの斜面実験から現代の計測に至るまで、私たちが実際に得ているのは常に **離散的なフレーム列（ $t_1, t_2, \dots$）** だけです。にもかかわらず、計算上の便宜であるはずの「滑らかな連続極限（積分 $\int$）」を、自然そのものの姿だと教えます。

今回の離散フレーム $C_n$ の視点に立つと、長年の教育で染み付いた **「 $t = 0$ からの蓄積」** という思考の癖をすっきり手放せます。

* **$t = 0$ からの蓄積（積分の癖）：**
  最初のスタート地点を覚えていて、過去の履歴をすべて足し合わせた結果として「今」が決まる。
* **離散フレームの引き継ぎ（ $\theta_{k+1} = \theta_k + \delta_k$）：**
  $t = 0$ という絶対的な原点も、過去の履歴を溜め込むタンクもいりません。**あるのは常に「今このコマ（ $\theta_k$）」と「次の1コマへの差分（ $\delta_k$）」だけです。**

本枠組みは、この出発点に立ち返って、質量 $m$ の導入や連続的な積分 $\int$ を前提とせず、**すべての物体と光が同じ観測窓 $P_1$ と遷移作用素 $\mathcal{M}_n = P_1 U_n P_1$ に従って次のコマへ引き継がれる** というシンプルな構造から現象を見直します。

## 1. 本体系の骨格（3つのコア知識と基本定義）

従来の微分幾何学（クリストッフェル記号やリーマン曲率テンソル）や連続的な時間 $t \in \mathbb{R}$・計量 $g_{00}$ を先験的に置く代わりに、本体系では以下の **3つの離散代数の基礎** を押さえることで、理論の全体像とシミュレーションの仕組みを追うことができます。

### 1.1 四元数（クォータニオン）・ユニタリー回転（ $SU(2)$ / $\mathcal{M}_n$）
* **役割**：空間の回転や状態の更新を、座標の歪みではなく「位相の回転」として記述する基本言語です。
* **遷移作用素 $\mathcal{M}_n = P_1 U_n P_1$**：全体の状態に対して1ステップ分のユニタリ回転 $U_n$ を作用させ、それを観測窓 $P_1$ で前後から挟んで切り取る（射影する）操作です。右から左へ「観測窓 $P_1$ から出発し → $U_n$ で1コマ回し → 再び観測窓 $P_1$ へ戻して読み取る」という1サイクルを表します。
* **基準状態（真空）**：引き込みの差がなく、直交射影 $P_1 + P_2 = 1$ と射影グラム行列 $G_{ij} = I$ が完全に対称を保っている状態（ $F_{ij} = 0$）です。

### 1.2 対称性・群論の基礎（巡回群 $C_n$、コクセター群、単項イデアル）
* **役割**：空間や相互作用が持つ「離散的な構造と秩序（骨格）」を定義します。
* **巡回群 $C_n$（離散フレームレート）**：四元数 $\mathbb{H}$ および八元数 $\mathbb{O}$ のノルム保存構造から導かれる、位数 $n$ の巡回群（ $g^n = 1$）です。連続的な時間 $t$ の代わりに、この $C_n$ による **「1サイクルを $n$ コマで刻む離散的な更新ステップ（フレームレート）」** を基本単位とします。
* **コクセター群（ $H_4, D_4$ など）**：高次元空間における鏡映対称性とルート系（正600胞体や12本のクリフォード平行円など）の幾何学的骨格を決定します。とくに非可換な鏡映の合成である **コクセター元** の反復が、 $C_n$ の離散的な更新列を駆動します。
* **単項イデアル（Principal Ideal）**：単一の生成元（結合強度 $\kappa$）から系全体の振る舞いや階層構造（真空〜ブラックホール）を統一的に生成する代数的枠組みです。

### 1.3 離散ステップの引き継ぎルール（位相シンク $\kappa$ と保存則）
* **役割**：微分方程式（測地線方程式）の代わりに、光や粒子の軌道・フレームレート差を1ステップずつ計算する運動法則です。
* **ポイント**：各離散ステップにおいて、直前の向きに位相吸収源（Phase Sink: $\kappa$）への引き込み角 $\delta_k$ を足し継ぐ更新則（ $\theta_{k+1} = \theta_k + \delta_k$）と、直交射影に基づく配分・保存則（ $P_1 + P_2 = 1$）を適用することで、重力レンズによる光線屈折、光子球への捕獲、GPS時計のフレームレート差を直接算出します。

> **なぜ「時間」ではなく「フレームレート」と呼ぶのか**  
> 連続的な時間 $t$ を先に仮定すると、「その $t$ の長さを測るための計量 $g_{00}$」が必ず必要になります。パラパラ漫画のコマ送りのように「1ステップの回転 $U_n$ と射影 $P_1$ の切り替え」を基本単位にすれば、**計量を使わずに「進み方の相対的な違い（＝GPS補正や光の偏向）」をそのまま記述できます。**

## 2. GRとの基本対応表

| 階層 | 一般相対性理論（GR） | 本枠組み（非計量・離散射影） |
| :--- | :--- | :--- |
| **基本対象** | 時空の計量 $g_{\mu\nu}$ と重力場 | 直交射影 $P_1 + P_2 = 1$ と射影グラム行列 $G_{ij}$ |
| **時間** | 連続的に流れる固有時 $d\tau = \sqrt{-g_{00}}\,dt$ | 巡回群 $C_n$ の**離散フレームレート**（1コマごとの更新） |
| **光速一定（ $c$）** | 誰から見ても光の速さは同じ | 各フレームで状態を引き継ぐ際の**1ステップあたりの最大更新量** |
| **質量** | 時空を曲げる源・重力質量と慣性質量（ $m$ / $T_{\mu\nu}$） | **導入不要**（全員が同じ観測窓 $P_1$ と遷移作用素 $\mathcal{M}_n$ に従う） |
| **積分・蓄積** | 連続極限での積分 $\int_0^t$ と過去の蓄積 | **不要**（毎フレームの離散的な引き継ぎ $\theta_{k+1} = \theta_k + \delta_k$ のみ） |
| **原因（太陽・恒星）** | 時空を曲げる質量・エネルギー源 $T_{\mu\nu}$ | $\mathcal{M}_n = P_1 U_n P_1$ による局所的な位相引き込み（吸収）の差 |
| **ヌル測地線** | 歪んだ連続時空上の $ds^2 = 0$ の軌道 | 巡回群 $C_n$ の離散フレーム更新における向きの引き継ぎ（折れ線軌跡） |
| **重力と電磁力** | 別々の方程式（ $G_{\mu\nu}$ と $F_{\mu\nu}$） | 単一作用素 $\mathcal{M}n$ のエルミート分解（対称成分 $G_{ij}$ / 反対称成分 $F_{ij}$） |
| **観測結果** | 偏向角 $\frac{4GM}{c^2b}$ / 近日点移動 / GPS補正 | 開軌道 $\frac{2\kappa}{b}$ / 閉軌道 $\frac{3\pi\kappa}{a(1-e^2)}$ / GPS $\kappa\left(\frac{1}{r_e} - \frac{3}{2r_s}\right)$ |

## 3. 3つのコア概念の転換

### 3.1 重力の概念から離れる（計量は「原因」ではなく「影」）
GRでは計量 $g_{\mu\nu}$ を先に置き、質量によって歪むと考えます。本枠組みでは、背景の計量や「引力」を最初から前提としません。私たちが「重力」や「距離」と呼んでいるものは、観測窓 $P_1$ 上に射影された基底の重なり具合を表す**射影グラム行列 $G_{ij}$ の固有値の偏りや非対角成分のズレ**です。従来の計量 $g_{\mu\nu}$ は、この代数的な偏りを連続的な座標系（物差し）へ読み直した有効計量にあたります。

### 3.2 ヌル測地線（「蓄積」ではなく「毎フレームの向き直し」）
光の曲がりは、何か物理的な量や重さが経路に沿って溜まっていく現象ではありません。離散フレーム $C_n$ をパラパラ漫画の1コマのように捉えると、次の更新則で書けます。

$$\theta_{k+1} = \theta_k + \delta_k$$

各ステップで $\mathcal{M}_n = P_1 U_n P_1$ が作用する際、太陽に近い側と遠い側での位相引き込みの差が、観測窓 $P_1$ での切り取り角をわずかに傾けます。次のフレームは、すでに傾いた向きを新しい出発点として引き継ぎます。太陽から遠ざかると $\delta_k \to 0$ となり、最後に付いた角度 $\Delta\theta = \sum \delta_k = \frac{2\kappa}{b}$ のまま直進を続けます。

### 3.3 重力と電磁力の導出（単一作用素のエルミート分解）
高次元の時空を追加したり、アインシュタイン方程式とマクスウェル方程式を別々に解いたりせず、$\mathcal{M}_n = P_1 U_n P_1$ を **エルミート分解** するだけで両方の構造が同時に分離します。

* **対称（エルミート）成分** $\frac{1}{2}(\mathcal{M}n + \mathcal{M}n^\dagger) \longrightarrow$ **重力に対応する構造（ $G_{ij}$）**（見かけのスケールや距離感の偏り）
* **反対称（反エルミート）成分** $\frac{1}{2}(\mathcal{M}n - \mathcal{M}n^\dagger) \longrightarrow$ **電磁気に対応する構造（ $F_{ij}$）**（位相の回転・ひねり・循環）

## 4. GRの方程式の仕分け：計量と無関係な骨格 vs. 置き換える対象

本枠組みはGRの数学的構造をすべて捨てるわけではなく、**計量 $g_{\mu\nu}$ に依存しない位相的・代数的骨格**と、**計量に依存する連続表現**を明確に切り分けます。

### 計量 $g_{\mu\nu}$ と無関係なもの（構造の骨格としてそのまま活きる）
* **ビアンキ恒等式（縮約による $\nabla^\mu G_{\mu\nu} = 0$）**：物質や計量の詳細に依らない「閉じ方・保存則」の恒等式であり、直交射影 $P_1 + P_2 = 1$ の閉じ方に対応します。
* **マクスウェル方程式の $dF = 0$**：計量 $g_{\mu\nu}$ を一切使わず、外微分と反対称性だけで成り立つ位相的な閉じ方であり、反対称成分 $F_{ij}$ の循環に対応します。
* **因果的な前後関係（光円錐の向き）**：距離や時間の長さをすべて消しても残る順序のルールであり、離散フレーム $C_n$ の引き継ぎに対応します。

### 計量 $g_{\mu\nu}$ に依存するもの（本枠組みで置き換える対象）
* **線素 $ds^2 = g_{\mu\nu} dx^\mu dx^\nu$** $\longrightarrow$ 射影グラム行列 **$G_{ij}$** に置換。
* **アインシュタイン方程式 $G_{\mu\nu} = \frac{8\pi G}{c^4} T_{\mu\nu}$** $\longrightarrow$ **不要**。 $\mathcal{M}_n = P_1 U_n P_1$ のエルミート分解へ置換。
* **アインシュタイン空間の式 $R_{\mu\nu} = \lambda g_{\mu\nu}$** $\longrightarrow$ 位相引き込みが一様で、**$G_{ij}$ の固有値分布が等方的**な状態に対応。
* **測地線方程式** $\longrightarrow$ 巡回群  **$C_n$ における離散的な向きの引き継ぎ** に置換。

## 5. 光の曲がり：離散フレーム引き継ぎの方程式とシミュレーション

第4章で整理した「測地線方程式 $\longrightarrow$ 巡回群 $C_n$ における離散的な向きの引き継ぎ」を、太陽付近を通過する光（ヌル軌道）に適用して、方程式とシミュレーションで具体的に確認します。

### 5.1 離散フレーム引き継ぎの方程式

光は歪んだ連続空間を滑るのではなく、 $C_n$ の各ステップ（1コマ）ごとに直前の進行方向 $\theta_k$ を出発点として引き継ぎ、その場でのわずかな位相引き込み角 $\delta_k$ を加算します。

$$\theta_{k+1} = \theta_k + \delta_k$$

太陽（位相吸収源）から距離 $r_k = \sqrt{x_k^2 + b^2}$、最接近距離 $b$ の位置における1ステップあたりの引き込み角 $\delta_k$ は、 $P_1 + P_2 = 1$ の対称応答（観測窓側と余空間側の両方のズレ）により次のように与えられます。

$$\delta_k \approx -\frac{\kappa b}{r_k^3} \, \Delta x_k$$

（片側応答のみの場合は係数 $\frac{1}{2}$、対称応答ではその2倍となり、合計偏向角はそれぞれ $-\frac{\kappa}{b}$ と $-\frac{2\kappa}{b}$ になります。）

> ※ $\delta_k$ の詳細な導出は [Appendix A（位相引き込み角の導出）](./Appendix.md) を参照してください。

### 5.2 インタラクティブ・シミュレーション（ブラウザ実行）

* ▶ **Weak-field simulation ($\kappa/b \ll 1$, 1x vs. 2x ratio):** [cn_en.html](https://mu-300.github.io/Rethinking-General-Relativity-through-Discrete-Projection-Dynamics/cn_weak.html)
  直進近似の弱場モデル。離散フレーム数 $C_n$ を下げて `+1 Step` を押すことで、折れ線が滑らかな曲線へ近づく様子と $1:2$ の比率を確認できます。
* ▶ **Strong-field & Phase Sink Profile (Vacuum → Black Hole, $\kappa \lessgtr 0$):** [cn_phase_sink_en.html](https://mu-300.github.io/Rethinking-General-Relativity-through-Discrete-Projection-Dynamics/cn_strong_field_en.html)
  直進近似を外した一般方向モデル。Vacuum（ $\kappa = 0$）→ Sun（ $C_{720}$）→ Massive Star（ $C_{2160}$）→ Black Hole（ 光子球 $r = 3\kappa$・ $P_1 \to P_2$ 取り込み）と、符号反転 Source（ $\kappa < 0$）までを1画面で比較できます。

### 5.3 弱場条件での比較図・アニメーション

![離散フレーム C_n による光の曲がり（300 DPI）](light_bending_weak_field_300dpi.png)

* **1× 片側応答（緑破線： $\Delta\theta = -3.68^\circ$）**：片側の位相変化のみを考慮した経路（ニュートン力学的な $\kappa/b$ に相当）。
* **2× 対称応答（水色実線： $\Delta\theta = -8.01^\circ$）**： $P_1 + P_2 = 1$ の対称応答を考慮した経路。GRの光線偏向角 $2\kappa/b$ に相当し、弱場ではきれいな **$1:2$ の比率**になります。
* **赤い矢印（ $\delta_k$）**：太陽に近いコマほど引き込み角 $\delta_k$ が大きく、通り過ぎて遠ざかるにつれて $\delta_k \to 0$ となり、最後に付いた角度のまま直進します。

![離散フレーム引き継ぎアニメーション](light_bending_weak_field.gif)

## 6. GPS時計補正（約 +38.7 µs/日）の非計量計算

GPS衛星の時計補正は、重力による進み（**約 +45.9 µs/日**）と軌道速度による遅れ（**約 −7.2 µs/日**）の合算です。計量 $g_{00}$ を使わずに、無次元結合比 $\kappa$（ $\equiv GM/c^2$ に相当）だけで、地上（ $r_e$）と衛星軌道（ $r_s$）の相対的なフレームレート差として表せます。

$$\Delta f_{\text{total}} = \underbrace{\kappa \left( \frac{1}{r_e} - \frac{1}{r_s} \right)}_{\text{引き込み差によるフレームレートの進み：約 }+45.9\text{ }\mu\text{s/日}} - \underbrace{\frac{1}{2}\frac{\kappa}{r_s}}_{\text{移動による位相配分の目減り：約 }-7.2\text{ }\mu\text{s/日}} = \kappa \left( \frac{1}{r_e} - \frac{3}{2r_s} \right) \approx +38.7\text{ }\mu\text{s/日}$$

1. **引き込みの差（重力項）**：地球という位相吸収源に近い地上では、1ステップごとの引き込みが大きく、上空の衛星に比べて観測窓 $P_1$ 上の有効フレームレートが相対的に低下します。
2. **軌道運動（速度項）**：横方向への移動がユニタリ更新 $U_n$ の一部を消費するため、観測窓 $P_1$ の内部クロックに回る成分が円軌道では $\approx \frac{1}{2}\beta^2 = \frac{\kappa}{2r_s}$ だけ目減りします。
3. **工学的な意味**：衛星の原子時計の周波数を $10.23\text{ MHz}$ からわずかに下げて打ち上げる操作は、上空で余分に回ってしまう離散フレームの歩数を地上基準に同期させるための分周比調整に相当します。

## 7. GR読者から想定されるFAQ

### Q1. 背景時空がないのに、重力波（ $+$, $\times$ 偏極）はどう説明しますか？
時空そのものが波打っているのではなく、連星などの位相源が周期的に運動することで生じる、**観測窓 $P_1$ 上の射影グラム行列 $G_{ij}$ の非等方な偏り（2つの直交する横偏極モード $+$ と $\times$）** が、離散フレーム $C_n$ の引き継ぎを通じて伝播していく現象として捉えます。

### Q2. 重力がないなら、なぜ等価原理（質量に依らず同じ落下軌道を描くこと）が成り立つのですか？
落ちる物体の質量にかかわらず、**すべての軌道が同じ観測窓 $P_1$ の切り取りルール（同じ $\mathcal{M}n$ と $G_{ij}$ の偏り）に従って次のフレームへ引き継がれる**ため、結果として落下軌道が一致します。潮汐力は、広がりを持つ物体にかかる引き込み勾配の2次以上の差に対応します。

### Q3. 事象の地平線と $r = 0$ の特異点は何に置き換わりますか？
離散射影の枠組みでは、連続空間における $r = 0$ の無限大の特異点は現れません。事象の地平線は、$P_2$（余空間）側への位相吸収が完全に支配的になり、**観測窓 $P_1$ へ戻ってくる成分がゼロに閉じる臨界境界（ $P_1 \to P_2$ の一方向化）** に対応します。

### Q4. $\kappa$ は単に $GM/c^2$ を言い換えただけ（後付けのフィッティング）ではありませんか？
単なる言い換えではない根拠として、次の2点が挙げられます。
1. **共通の係数**：開軌道（光の偏向）の係数 $2$ と、閉軌道（水星の近日点移動）の係数 $3\pi$ が、個別の調整なしに $P_1 + P_2 = 1$ の対称応答（ $-\Delta$ と $+\Delta$）と同一のグラム行列 $G_{ij}$ から同時に出てきます。
2. **統一された起源**：独立した2つの方程式を立てるのではなく、単一の遷移作用素 $\mathcal{M}n = P_1 U_n P_1$ のエルミート分解から、重力（ $G_{ij}$）と電磁気（ $F_{ij}$）がセットで現れます。

### Q5. 太陽のような恒星や質量差、HR図の主系列はどう表現されますか？
* **位相の吸収・供給源としての太陽：** 連続的な特異点（ $r = 0$）を持つ質量源 $T_{\mu\nu}$ としてではなく、観測窓 $P_1$ において非対称な位相の引き込み（吸収と供給）の差を生む中心として表します。
* **$G_{ij}$ に現れる質量差：** 軽い恒星は位相引き込みの差が弱く、 $G_{ij}$ は単位行列 $I$ に近い状態を保ちます。重い恒星ほど引き込みが強まり、 $G_{ij}$ の異方性と $\kappa$ が大きくなります。
* **主系列がリニア（直線的）に見える理由：** 恒星の内部構造は本来、巡回群 $C_n$ の離散的な位相ロック階層（ $24 \to 120 \to 720 \to 1440 \to 2160$）に収まります。HR図（ヘルツシュプルング・ラッセル図）上で主系列が滑らかに見えるのは、離散的な節のあいだを、射影後に生じる余白（遊び）が埋めて見せた包絡線です。

### Q6. 宇宙項 $\Lambda$（ダークエネルギー・加速膨張）はどう扱いますか？

一般相対性理論（GR）では、宇宙項付きアインシュタイン方程式
$$G_{\mu\nu} + \Lambda g_{\mu\nu} = \frac{8\pi G}{c^4} T_{\mu\nu}$$
において、物質がない真空（ $T_{\mu\nu} = 0$）でも $R_{\mu\nu} = \Lambda g_{\mu\nu}$ となる「背景のオフセット（一様な曲率）」として扱われます。

* **式そのものは置き換え対象：** 左辺に計量 $g_{\mu\nu}$ が直接含まれているため、本枠組みではこの方程式をそのまま残さず、「4. GRの方程式の仕分け」で整理したアインシュタイン空間の式（ $R_{\mu\nu} = \lambda g_{\mu\nu}$）の延長として読み替えます。
* **本体系での解釈：** 「何もない空間が勝手に反発している」という物理的なエネルギー源（ダークエネルギー）を別建てで置くのではなく、次の2つのいずれか（または等方的な基準状態）として吸収します。
  1. 遷移作用素 $\mathcal{M}n = P_1 U_n P_1$ による位相引き込みがどこでも一様（等方的）で、グラム行列 $G_{ij}$ の固有値分布に偏りがない**基準状態のオフセット**。
  2. 巡回群 $C_n$ のフレーム更新ごとに観測窓 $P_1$ 側へ一様に効く、ごくわずかな**定数的な減衰／スケール（基準レートのズレ）**。
