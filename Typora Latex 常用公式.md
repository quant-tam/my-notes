# Typora Latex 常用公式



## 1. 添加公式：

### 1.1 添加公式块

- “段落” -> “公式块”
- "$$" + enter

### 1.2 行内添加

> 在公示前加**两个** "\$"，公示后加**两个**"\$"



## 2. 常用语法

### 2.1 上标下标

| 语法 | 说明 | 输入公式 |
| ---- | ---- | -------- |
| ^    | 上标 | x^2      |
| _    | 下标 | x_2      |
| {}   | 公式 | {a+b}    |

### 2.2 极限、求和

- `\lim` 极限，公式：`\lim{a+b}`
- `\sum`求和，公式：`\sum{a+b}`

### 2.3 集合运算符

| 语法      | 说明     | 公式输入      | 公式显示      |
| --------- | -------- | ------------- | ------------- |
| \subset   | 真包含于 | A\subset{B}   | A\subset{B}   |
| \subseteq | 包含于   | A\subseteq{B} | A\subseteq{B} |
| \supset   | 真包含   | A\supset{B}   | A\supset{B}   |
| \supseteq | 包含     | A\supseteq{B} | A\supseteq{B} |
| \in       | 属于     | A\in{B}       | A\in{B}       |
| \notin    | 不属于   | A\notin{B}    | A\notin{B}    |
| \cap      | 交集     | A\cap{B}      | A\cap{B}      |
| \cup      | 并集     | A\cup{B}      | A\cup{B}      |
| \mid      |          | A\mid{B}      | A\mid{B}      |

### 2.4 关系运算符

| 语法  | 说明                                                         | 公式输入  | 公式显示  |
| ----- | ------------------------------------------------------------ | --------- | --------- |
| \neq  | 不等于                                                       | a\neq{b}  | a\neq{b}  |
| \div  | 除以                                                         | a\div{b}  | a\div{b}  |
| \leq  | 小于等于                                                     | a\leq{b}  | a\leq{b}  |
| \geq  | 大于等于                                                     | a\geq{b}  | a\geq{b}  |
| \cdot | [点乘](https://zhida.zhihu.com/search?content_id=202120244&content_type=Article&match_order=1&q=点乘&zhida_source=entity) | a\cdot{b} | a\cdot{b} |

### 2.5 公式对齐、换行

| 语法                        | 说明                                     |
| --------------------------- | ---------------------------------------- |
| &                           | 对齐位置，公式中所有的&对齐              |
| \\                          | 换行                                     |
| \begin{align*} \end{align*} | 引入环境，两者需配合使用分别再行首和行尾 |

### 2.6 实例

```latex
$$
\begin{align*}
P(X<x|Y=y)&=\sum_{u=-\infty}^xP(X=u|Y=y)   \\
          &=\sum_{u=-\infty}^x{\frac{P(Y=y|X=u)P(X=u)}{P(Y=y)}}   \\
          &=\lim_{\varepsilon\rightarrow0}\sum_{u=-\infty}^x{\frac{P(y<Y<y+\varepsilon)P(u<X<u+\varepsilon)}{P(y<Y<y+\varepsilon)}}   \\
          &=\lim_{\varepsilon\rightarrow0}\sum_{u=-\infty}^x{\frac{(f_{Y|X}(\varepsilon_1|u)\cdot\varepsilon)(f_{X}(\varepsilon_2)\cdot\varepsilon)}{f_{Y}(\varepsilon_3)\cdot\varepsilon}}   \\
\end{align*}
$$
```


$$
\begin{align*}
P(X<x|Y=y)&=\sum_{u=-\infty}^xP(X=u|Y=y)   \\
          &=\sum_{u=-\infty}^x{\frac{P(Y=y|X=u)P(X=u)}{P(Y=y)}}   \\
          &=\lim_{\varepsilon\rightarrow0}\sum_{u=-\infty}^x{\frac{P(y<Y<y+\varepsilon)P(u<X<u+\varepsilon)}{P(y<Y<y+\varepsilon)}}   \\
          &=\lim_{\varepsilon\rightarrow0}\sum_{u=-\infty}^x{\frac{(f_{Y|X}(\varepsilon_1|u)\cdot\varepsilon)(f_{X}(\varepsilon_2)\cdot\varepsilon)}{f_{Y}(\varepsilon_3)\cdot\varepsilon}}   \\
\end{align*}
$$


### 2.7 字母正上方加内容



| 语法      | 说明     | 公式输入     | 公式显示     |
| --------- | -------- | ------------ | ------------ |
| \hat      | 加^      | \hat{A}      | \hat{A}      |
| \widehat  | 加宽^    | \widehat{A}  | \widehat{A}  |
| \overline | 加横线   | \overline{A} | \overline{A} |
| \dot      | 加一个点 | \dot{A}      | \dot{A}      |
| \ddot     | 加两个点 | \ddot{A}     | \ddot{A}     |
| \vec      | 向量表示 | \vec{A}      |              |



$$\hat{i} \widehat{j} \vec{u}$$

### 2.8 箭头

| 语法                 | 说明   | 公式输入             | 公式显示             |
| -------------------- | ------ | -------------------- | -------------------- |
| \gets                | 作箭头 | \gets                | \gets                |
| \nleftarrow          |        | \nleftarrow          | \nleftarrow          |
| \longleftarrow       |        | \longleftarrow       | \longleftarrow       |
| \rightarrow          |        | \rightarrow          | \rightarrow          |
| \nrightarrow         |        | \nrightarrow         | \nrightarrow         |
| \longrightarrow      |        | \longrightarrow      | \longrightarrow      |
| \leftrightarrow      |        | \leftrightarrow      | \leftrightarrow      |
| \nleftrightarrow     |        | \nleftrightarrow     | \nleftrightarrow     |
| \longleftrightarrow  |        | \longleftrightarrow  | \longleftrightarrow  |
| \uparrow             |        | \uparrow             | \uparrow             |
| \downarrow           |        | \downarrow           | \downarrow           |
| \updownarrow         |        | \updownarrow         | \updownarrow         |
| \nearrow             |        | \nearrow             | \nearrow             |
| \swarrow             |        | \swarrow             | \swarrow             |
| \nwarrow             |        | \nwarrow             | \nwarrow             |
| \searrow             |        | \searrow             | \searrow             |
| \Rsh                 |        | \Rsh                 | \Rsh                 |
| \downdownarrows      |        | \downdownarrows      | \downdownarrows      |
| \leftleftarrows      |        | \leftleftarrows      | \leftleftarrows      |
| \leftrightarrows     |        | \leftrightarrows     | \leftrightarrows     |
| \leftarrowtail       |        | \leftarrowtail       | \leftarrowtail       |
| \looparrowleft       |        | \looparrowleft       | \looparrowleft       |
| \hookleftarrow       |        | \hookleftarrow       | \hookleftarrow       |
| \multimap            |        | \multimap            | \multimap            |
| \leftrightsquigarrow |        | \leftrightsquigarrow | \leftrightsquigarrow |
| \twoheadrightarrow   |        | \twoheadrightarrow   | \twoheadrightarrow   |
| \twoheadleftarrow    |        | \twoheadleftarrow    | \twoheadleftarrow    |