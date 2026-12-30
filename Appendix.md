# Appendix — 数理的導出・補足ノート

← [README（本文）に戻る](./README.md)

本ファイルは、非計量・離散射影フレームワーク（ $C_n$ / $\mathcal{M}_n = P_1 U_n P_1$）における数理的導出および技術的補足をまとめた付録です。

* **License:** CC0 1.0 Universal (Public Domain Dedication)

---

## Appendix A. 位相引き込み角 $\delta_k$ の導出

本付録では、第4章「光の曲がり」で用いた1ステップあたりの位相引き込み角 $\delta_k$ を、計量 $g_{\mu\nu}$ を使わずに、**遷移作用素 $\mathcal{M}_n = P_1 U_n P_1$ の局所的な位相低下**と **直交射影 $P_1 + P_2 = 1$ の対称応答** から導出します。

---

### A.1 局所的な引き込み割合 $\epsilon(r_k)$

太陽（位相吸収源）を原点とし、距離 $r_k$ の位置において $\mathcal{M}n = P_1 U_n P_1$ が1フレーム作用した際、真空の基準状態（ $G_{ij} = I$）と比べて生じる**有効フレームレートの低下割合**を $\epsilon(r_k)$ と置きます。

3次元の等方的な広がりでは、引き込み割合は距離 $r_k$ に反比例します。[第4章：一般相対論から数理モデルへ](https://mu-300.github.io/Principal-Ideal-Cosmology/04_general_relativity.html) およびシミュレーションの標準形（偏向角 $\frac{2\kappa}{b}$）に合わせ、無次元結合比 $\kappa$（GRの翻訳で $\frac{GM}{c^2}$ に相当）を用いて次のように置きます。

$$\epsilon(r_k) = \frac{\kappa}{2 r_k}$$

---

### A.2 横方向の勾配から生じる片側応答（1×： $\delta_k^{(1)}$）

光が $x$ 軸に沿って、太陽から最接近距離 $b$（インパクトパラメータ）だけ離れて通過するとします。1ステップ $\Delta x_k$ だけ進むあいだに、光の進行方向の **「太陽に近い側」と「遠い側」で引き込み割合 $\epsilon(r)$ にわずかな差（横方向の勾配 $\frac{\partial \epsilon}{\partial y}$）** が生じます。

波面（フレーム更新前線）の「近い側」がわずかに遅れることで、進行方向は遅れる側（ $-y$ 方向）へ傾きます。これが **観測窓 $P_1$ 側の片側応答による1ステップ引き込み角 $\delta_k^{(1)}$** です。

$$\delta_k^{(1)} = \left. \frac{\partial \epsilon}{\partial y} \right|_{y=b} \cdot \Delta x_k$$

ここで $r_k = \sqrt{x_k^2 + y^2}$ を用いて偏微分を計算すると、

$$\frac{\partial}{\partial y} \left( \frac{\kappa}{2\sqrt{x_k^2 + y^2}} \right) = -\frac{\kappa y}{2(x_k^2 + y^2)^{3/2}} = -\frac{\kappa y}{2 r_k^3}$$

弱場条件での直進近似（ $y = b$）を代入すると、**片側応答（1×：ニュートン力学相当）の引き込み角**が得られます。

$$\delta_k^{(1)} = -\frac{\kappa b}{2 r_k^3} \, \Delta x_k$$

---

### A.3 $P_1 + P_2 = 1$ の対称応答による2倍化（2×： $\delta_k$）

本枠組みの基本公理は、直交射影の保存 **$P_1 + P_2 = 1$** です。

* **観測窓 $P_1$ 側（ $-\Delta$）：** 位相が引き込まれて有効フレームレートが低下する（GRにおける時間成分 $g_{00}$ の歪みに対応）。
* **余空間 $P_2$ 側（ $+\Delta$）：** 合計を $1$ に保つための対称な応答が同時に生じ、基底の向きが等量だけ傾く（GRにおける空間成分 $g_{rr}$ の歪みに対応）。

したがって、各フレームでの向き直しは両者の寄与が重なり、片側応答の **ちょうど 2 倍** になります。

$$\delta_k = 2\,\delta_k^{(1)} = -\frac{\kappa b}{r_k^3} \, \Delta x_k$$

---

### A.4 離散フレーム引き継ぎによる全偏向角 $\Delta\theta$

得られた $\delta_k$ を、離散フレーム $C_n$ の更新則 $\theta_{k+1} = \theta_k + \delta_k$ に従って、手前（ $-\infty$）から先（ $+\infty$）まで足し継ぎます。

* **片側応答（1×：ニュートン相当）：**
  $$\Delta\theta^{(1)} = \sum_k \delta_k^{(1)} \longrightarrow \int_{-\infty}^{+\infty} -\frac{\kappa b}{2(x^2 + b^2)^{3/2}} \, dx = -\frac{\kappa}{2b} \left[ \frac{x}{\sqrt{x^2 + b^2}} \right]_{-\infty}^{+\infty} = -\frac{\kappa}{b}$$

* **対称応答（2×：GR相当）：**
  $$\Delta\theta = \sum_k \delta_k \longrightarrow \int_{-\infty}^{+\infty} -\frac{\kappa b}{(x^2 + b^2)^{3/2}} \, dx = -\frac{\kappa}{b} \left[ \frac{x}{\sqrt{x^2 + b^2}} \right]_{-\infty}^{+\infty} = -\frac{2\kappa}{b}$$

このように、**「 $\frac{\partial \epsilon}{\partial y}$ の横方向勾配」**と**「 $P_1 + P_2 = 1$ の対称応答（2倍）」** という2つのステップだけで、弱場における $1:2$ の偏向角比率が計量なしに導かれます。

---

← [README（本文）に戻る](./README.md)
