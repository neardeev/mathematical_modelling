# Semester 4 Team Project: Introduction to Mathematical Modelling and Application Software Packages

This repository presents our team's solutions, derivations, and numerical visualizations for mathematical modelling problems covering: dimensional analysis,
least-squares fitting, and the heat equation. Tools: Python (NumPy, SciPy, Matplotlib).

## Contents
- [Problem 1: Jump Height of Desert Animals](#problem-1-jump-height-of-desert-animals)
- [Problem 2: Least-Squares Fit of Perch Weight](#problem-2-least-squares-fit-of-perch-weight)
- [Problem 3: Heat Equation on an Infinite Rod](#problem-3-heat-equation-on-an-infinite-rod)
- [My contribution](#my-contribution)



## Problem 1: Jump Height of Desert Animals
*Method: dimensional analysis (Buckingham π theorem)*

Desert animals have to cover long distances between water sources. How does the jump height of an animal depend on its size? (Hint: The critical load that a relatively short column can withstand is proportional to its cross-sectional area. Assume that the answer depends solely on bone strength, and that muscle strength is matched precisely to the strength of the bones.) 

### Solution

#### Model 1

| Symbol | Quantity | Dimension |
| :--- | :--- | :--- |
| $h$ | Jump height | $[L]$ |
| $m$ | Animal mass | $[M]$ |
| $F$ | Jump force | $[MLT^{-2}]$ |
| $V$ | Animal volume | $[L^3]$ |
| $g$ | Acceleration due to gravity | $[LT^{-2}]$ |

$$\Pi_i = F^\alpha h^\beta m^\gamma V^\delta g^\varepsilon$$

For dimensionless products:

$$\begin{cases} 
\alpha = -\gamma \\ 
\alpha = -\varepsilon \\ 
\beta = -3\delta 
\end{cases}$$

When: 

$$\begin{cases} 
\alpha = 1 \\ 
\beta = 1 
\end{cases} 
\Rightarrow 
\begin{cases} 
\gamma = \varepsilon = 1 \\ 
\delta = -\frac{1}{3} \end{cases} 
\Rightarrow 
\Pi_1 = \frac{mgh}{FV^{\frac{1}{3}}}$$

When: 

$$\begin{cases} 
\alpha = 1 \\ 
\beta = 0 
\end{cases} 
\Rightarrow 
\begin{cases} 
\gamma = \varepsilon = -1 \\ 
\delta = 0 
\end{cases} 
\Rightarrow 
\Pi_2 = \frac{F}{mg}$$

$$h = \frac{FV^{\frac{1}{3}}}{mg} f\left(\frac{F}{mg}\right)$$

#### Model 2

| Symbol | Quantity | Dimension |
| :--- | :--- | :--- |
| $h$ | Jump height | $[L]$ |
| $m$ | Animal mass | $[M]$ |
| $F$ | Jump force | $[MLT^{-2}]$ |
| $V$ | Animal volume | $[L^3]$ |
| $g$ | Acceleration due to gravity | $[LT^{-2}]$ |
| $A$ | Cross-sectional area | $[L^2]$ |

$$\Pi_i = F^\alpha h^\beta m^\gamma V^\delta g^\varepsilon A^\zeta$$

For dimensionless products:

$$\begin{cases}
\alpha + \gamma = 0 \\
\alpha + \varepsilon + 3\delta + 2\zeta = -\beta \\
2\alpha = -2\varepsilon
\end{cases}$$

For $\zeta = 0$, we take $\Pi_1$ and $\Pi_2$ as from the 1st model.

For $\zeta = 1$, we have:

$$\begin{cases} 
\alpha = 0 \\ 
\beta = 0 
\end{cases} 
\Rightarrow 
\begin{cases} 
\gamma = 0 \\ 
\varepsilon = 0 \\ 
\delta = -\frac{2\zeta}{3} \end{cases} 
\Rightarrow 
\Pi_3 = \frac{A}{V^{\frac{2}{3}}}$$

$$h = \frac{FV^{\frac{1}{3}}}{mg} \tilde{f}\left(\frac{A}{V^{\frac{2}{3}}}, \frac{F}{mg}\right)$$

#### Model 3

| Symbol | Quantity | Dimension |
| :--- | :--- | :--- |
| $h$ | Jump height | $[L]$ |
| $m$ | Animal mass | $[M]$ |
| $F$ | Jump force | $[MLT^{-2}]$ |
| $V$ | Animal volume | $[L^3]$ |
| $g$ | Acceleration due to gravity | $[LT^{-2}]$ |
| $A$ | Cross-sectional area | $[L^2]$ |
| $\Theta$ | Jump angle | dimensionless |
| $\rho$ | Bone density | $[ML^{-3}]$ |
| $R_v$ | Ratio of bone volume to body volume | dimensionless |

$$\Pi_i = F^\alpha h^\beta m^\gamma V^\delta g^\varepsilon A^\zeta \rho^\eta \Theta R_v$$

where $\Theta$ — jump angle,  
$R_v$ — ratio of bone volume to body volume.  
Note that $\Theta$ and $R_v$ are dimensionless coefficients.

For dimensionless products:

$$\begin{cases}
\alpha + \gamma + \eta = 0 \\
\alpha + \beta + 3\delta + \varepsilon + 2\zeta - 3\eta = 0 \\
-2\alpha - 2\varepsilon = 0
\end{cases}$$

For $\eta = 0$ and without considering $\Theta$ and $R_v$, we take $\Pi_i$ for $i \in \{1, 2, 3\}$ from model 2.

For $\eta = 1$, we have:

$$\begin{cases} \alpha = 0 \\ \zeta = 0 \end{cases} \Rightarrow \begin{cases} \varepsilon = 0,\; \gamma = -\eta \\ \delta = \eta \end{cases} \Rightarrow \Pi_4 = \frac{m}{\rho V}$$

Let $\Pi_5 = R_v$, $\Pi_6 = \Theta$.

**Answer:**

$$h = \frac{FV^{\frac{1}{3}}}{mg} \hat{f}\left(\frac{A}{V^{\frac{2}{3}}}, \frac{F}{mg}, \frac{m}{\rho V}, R_v, \Theta\right)$$

[↑ Back to contents](#contents)

## Problem 2: Least-Squares Fit of Perch Weight
*Method: least squares for the model W = c·g³*

In the given dataset, $W$ denotes the weight of a fish (perch), and $g$ denotes its girth. Fit the model $W = cg^3$ to the available data using the least-squares criterion.

| Girth, (in.) | 9.75 | 8.375 | 11.0 | 9.75 | 8.5 | 12.5 | 9.0 | 8.5 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Weight, (oz) | 27 | 17 | 41 | 26 | 17 | 49 | 23 | 16 |

### Solution 

#### Must be minimized

$$S = \sum_{i=1}^{n} (W_i - c g_i^3)^2$$

#### Set the derivative to zero to find the minimum, since the derivative represents a straight line

$$\frac{dS}{dc} = -2 \sum_{i=1}^{n} (W_i - c g_i^3) g_i^3 = 0$$

#### Express the coefficient from the resulting equation.

$$c = \frac{\sum_{i=1}^{n} W_i g_i^3}{\sum_{i=1}^{n} (g_i^3)^2}$$ 

| Girth | Weight | Model Prediction | Residual (weight minus prediction) |
| :---: | :---: | :---: | :---: |
| 9.75 | 27 | 25.561 | 1.439 |
| 8.375 | 17 | 16.2 | 0.8 |
| 11 | 41 | 36.707 | 4.293 |
| 9.75 | 26 | 25.561 | 0.439 |
| 8.5 | 17 | 16.936 | 0.064 |
| 12.5 | 49 | 53.864 | -4.864 |
| 9 | 23 | 20.105 | 2.895 |
| 8.5 | 16 | 16.936 | -0.936 |

<img src="images\graph.png" alt="$W = 0.02758 \cdot g^3$" width="750">

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/neardeev/mathematical_modelling/blob/main/Files/Problem2_fit_visualisation.ipynb)

**Answer:**

$$c=0.02758$$

[↑ Back to contents](#contents)

## Problem 3: Heat Equation on an Infinite Rod
*Method: Fourier transform, closed-form solution, 3D plot and animation*
The temperature distribution $u = u(x,t)$ in a thin, infinite metal rod with a thermally insulated lateral surface is studied. The initial temperature distribution in the rod has the form $u(x,0) = H(x+1)-H(x-1)$, where $H(x)$ is the Heaviside step function. There is no heat source inside the rod. The thermal diffusivity coefficient of the rod is $k = \frac{1}{4}$ 
1. Solve the problem using the Fourier transform and plot a 3D graph of the resulting solution.
2. Create an animation of the spatiotemporal temperature distribution in the rod for $t \in [0, 10]$.

### Formalisation
#### Heat equation for an infinite rod:

$$\frac{\partial u}{\partial t} = k \frac{\partial^2 u}{\partial x^2}, \quad k = \frac{1}{4}$$

#### Heaviside step function $H(x)$:

<img src="images/Heaviside.png" alt="Heaviside step function" width="350">

#### Initial condition:

$$u(x, 0) = H(x + 1) - H(x - 1) = \begin{cases} 1, & |x| \le 1 \\ 0, & |x| > 1 \end{cases}$$

### Analytical Solution via Fourier Transform

$$\hat{f}(\omega) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} f(x) e^{-i\omega x}\,dx$$

$$\mathcal{F}\!\left(\frac{\partial u}{\partial t}\right) = k\,\mathcal{F}\!\left(\frac{\partial^2 u}{\partial x^2}\right)$$

Apply the Fourier transform and solve the resulting ODE in time:

$$\frac{\partial \hat{u}(\omega; t)}{\partial t} = -k\omega^2 \hat{u}(\omega; t)$$

$$\hat{u}(\omega; t) = C \cdot e^{-k\omega^2 t}$$

$$\hat{u}(\omega; t) = \underbrace{\hat{u}(\omega, 0)}_{f(\omega)} \cdot \underbrace{e^{-k\omega^2 t}}_{g(\omega)}$$

Use the convolution theorem to return to physical space:

$$\mathcal{F}^{-1}[f(\omega) \cdot g(\omega)] = f(x) * g(x) = \int_{-\infty}^{\infty} f(\xi)\,g(x - \xi)\,d\xi$$

$$u(x, t) = \mathcal{F}^{-1}\!\left[\hat{u}(\omega, 0) \cdot e^{-k\omega^2 t}\right] = u(x, 0) * \mathcal{F}^{-1}\!\left[e^{-k\omega^2 t}\right]$$

$$\mathcal{F}^{-1}\!\left[e^{-k\omega^2 t}\right] = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{+\infty} e^{-k\omega^2 t} \cdot e^{i\omega x}\,d\omega$$

Evaluate the Gaussian integral to obtain the heat kernel:

$$I = \frac{1}{2\pi} e^{-\frac{x^2}{4kt}} \cdot \frac{1}{\sqrt{kt}} \int_{-\infty}^{\infty} e^{-z^2}\,dz, \qquad \int_{-\infty}^{\infty} e^{-z^2}\,dz = \sqrt{\pi}$$

$$g(x, t) = \frac{1}{\sqrt{4\pi kt}} e^{-\frac{x^2}{4kt}}$$

Write the integral solution and change variables:

$$u(x, t) = \frac{1}{\sqrt{4\pi kt}} \int_{-\infty}^{+\infty} u(\xi, 0) \cdot e^{-\frac{(x - \xi)^2}{4kt}}\,d\xi$$

$$z = \frac{\xi - x}{\sqrt{t}}, \qquad d\xi = \sqrt{t}\,dz$$

The integral transforms to:

$$u(x, t) = \frac{1}{\sqrt{\pi}} \int_{\frac{-1-x}{\sqrt{t}}}^{\frac{1-x}{\sqrt{t}}} e^{-z^2}\,dz$$

Using the error function:

$${erf}(a) = \frac{2}{\sqrt{\pi}} \int_{0}^{a} e^{-z^2}\,dz$$

Expressing the definite integral via ${erf}$, we obtain:

$$u(x, t) = \frac{1}{2} \left[ {erf}\left(\frac{1 - x}{\sqrt{t}}\right) - {erf}\left(\frac{-1 - x}{\sqrt{t}}\right) \right]$$

### Temperature distribution in the rod

<p align="center">
  <img src="images\distribution.png" alt="Heaviside" width="48%" />
  &nbsp;
  <img src="images\animation.gif" alt="Model" width="48%" />
</p>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/neardeev/mathematical_modelling/blob/main/Files/Problem3_visualisations.ipynb)

[↑ Back to contents](#contents)

## My contribution
I worked on Problem 1: I set up the dimensional analysis, derived the
dimensionless groups for Models 1-3 and checked the dimensions of the variables.
Also reviewed and discussed solutions to Problems 2-3.
