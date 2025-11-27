# MIT18.01：Calculus

## 01. 导数和变化率

### 什么是导数

**几何解释**：$$f^\prime(x_0)$$ 是 $$f$$ 在 $$x_0$$ 处的导数，也是 $$y=(x)$$ 在此点切线的**斜率**。

切线(Tangent Line) 是一种极限(limit)，$$ y = (x)$$ 上的两点PQ，固定P，Q趋近于P时，割线PQ的极限。
$$
f^\prime(x_0) = \lim_{\Delta x \to 0}\frac{f(x_0+\Delta x) - f(x_0)}{\Delta x}
$$


**物理解释：**变化率(`RATE OF CHANGE`)

1. q为电荷charge，那么 $$\frac{dq}{dt}$$ 表示电流。
   $$
   q = charge, \frac{dq}{dt} = current
   $$

2. s是距离，那么 $$ds/dt$$ 为速度
   $$
   s = distance, \frac{ds}{dt} = speed
   $$
   



## 02. 极限和连续

### 右极限和左极限



- 右极限：

  $$\lim_{x \to x{_0^+}}f(x), x \to x_0, x > x_0。$$

- 左极限

  $$\lim_{x \to x{_0^-}}f(x), x \to x_0, x < x_0。$$



**定理：如果 $$f$$ 在x~0~处可导，则 $$f$$ 在x~0~处连续。**

**证明**：
$$
\lim_{x \to x_0}f(x) - f(x_0) = 0?\\
\lim_{x \to x_0}\frac{f(x) - f(x_0)}{x-x_0}(x-x_0) = f^\prime(x_0)\cdot0 =0
$$

## 03. 求导四则运算

### 通用法则：

$$
(u+v)^\prime = u^\prime + v^\prime\\
(cu)^\prime = cu^\prime (c 为常数) \\
\frac{d}{dx}\sin x = \cos x \\
\frac{d}{dx}\cos x = - \sin x
$$




$$
解：\frac{d}{dx}\sin x \\
= \frac{\sin{(x+\Delta x)} - \sin x}{\Delta x} \\
= \frac{\sin x \cdot \cos \Delta x + \cos x \cdot \sin \Delta x - \sin x}{\Delta x} \\
\\
= \sin x(\frac{\cos \Delta x - 1}{\Delta x}) + \cos x(\frac{\sin \Delta x}{\Delta x})
= \cos x \quad (公式A, B)
$$


#### 公式 A: 

$$\Delta x \rightarrow 0 时，(\cos \Delta x - 1)/ \Delta x \rightarrow 0$$



#### 公式 B:

$$\Delta x \rightarrow 0 时，\sin \Delta x / \Delta x \rightarrow 1$$





证明公式A：
$$
\frac{d}{dx}\cos x_{x = 0} = \lim_{\Delta x \to 0}\frac{\cos \Delta x - 1}{\Delta x} = 0
$$
