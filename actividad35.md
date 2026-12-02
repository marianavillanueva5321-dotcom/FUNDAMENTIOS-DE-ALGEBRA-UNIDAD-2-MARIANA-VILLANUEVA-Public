# Actividad #35 — Ejercicios: Métodos de solución

## 53)

```math
\begin{cases} -5x - 3y + 2z = -12 \\ 5x + y - z = 8 \\ 2x = 2 \end{cases}
```

```math
\Delta = \begin{vmatrix} -5 & -3 & 2 \\ 5 & 1 & -1 \\ 2 & 0 & 0 \end{vmatrix} = 2(3-2) = 2
```

```math
\Delta x = \begin{vmatrix} -12 & -3 & 2 \\ 8 & 1 & -1 \\ 2 & 0 & 0 \end{vmatrix} = 2(3-2) = 2
```

```math
\Delta y = \begin{vmatrix} -5 & -12 & 2 \\ 5 & 8 & -1 \\ 2 & 2 & 0 \end{vmatrix} = 2(-4) - 2(-5) = -8 + 10 = 2
```

```math
\Delta z = \begin{vmatrix} -5 & -3 & -12 \\ 5 & 1 & 8 \\ 2 & 0 & 2 \end{vmatrix} = -24 + 20 = -4
```

```math
x = \frac{2}{2} = 1 \qquad y = \frac{2}{2} = 1 \qquad z = \frac{-4}{2} = -2
```

**(x, y, z) = (1, 1, -2)**

## 54)

```math
\begin{cases} 5b - 5c = 10 \\ a - 2c = -15 \\ -4a + 2b - 6c = 8 \end{cases}
```

```math
\Delta = \begin{vmatrix} 0 & 5 & -5 \\ 1 & 0 & -2 \\ -4 & 2 & -6 \end{vmatrix} = -5(-14) - 5(2) = 70 - 10 = 60
```

```math
\Delta a = \begin{vmatrix} 10 & 5 & -5 \\ -15 & 0 & -2 \\ 8 & 2 & -6 \end{vmatrix} = 10(4) - 5(106) - 5(-30) = 40 - 530 + 150 = -340
```

```math
\Delta b = \begin{vmatrix} 0 & 10 & -5 \\ 1 & -15 & -2 \\ -4 & 8 & -6 \end{vmatrix} = -10(-14) - 5(-52) = 140 + 260 = 400
```

```math
\Delta c = \begin{vmatrix} 0 & 5 & 10 \\ 1 & 0 & -15 \\ -4 & 2 & 8 \end{vmatrix} = -5(-52) + 10(2) = 260 + 20 = 280
```

```math
a = \frac{-340}{60} = -\frac{17}{3} \qquad b = \frac{400}{60} = \frac{20}{3} \qquad c = \frac{280}{60} = \frac{14}{3}
```

**(a, b, c) = (-17/3, 20/3, 14/3)**

## 56)

```math
\begin{cases} 4x - 6y + z = -3 \\ 2x = -6 \\ 3x - 4y - 2z = 5 \end{cases}
```

```math
\Delta = \begin{vmatrix} 4 & -6 & 1 \\ 2 & 0 & 0 \\ 3 & -4 & -2 \end{vmatrix} = -2(-6)(-4)\cdot 0 - 2(16) = -32
```

```math
\Delta x = \begin{vmatrix} -3 & -6 & 1 \\ -6 & 0 & 0 \\ 5 & -4 & -2 \end{vmatrix} = 6(16) = 96
```

```math
\Delta y = \begin{vmatrix} 4 & -3 & 1 \\ 2 & -6 & 0 \\ 3 & 5 & -2 \end{vmatrix} = 4(12) + 3(-4) + 28 = 48 - 12 + 28 = 64
```

```math
\Delta z = \begin{vmatrix} 4 & -6 & -3 \\ 2 & 0 & -6 \\ 3 & -4 & 5 \end{vmatrix} = 4(-24) + 6(28) - 3(-8) = -96 + 168 + 24 = 96
```

```math
x = \frac{96}{-32} = -3 \qquad y = \frac{64}{-32} = -2 \qquad z = \frac{96}{-32} = -3
```

**(x, y, z) = (-3, -2, -3)**

## 57)

```math
\begin{cases} -x + 2y - 5z = 26 \\ -x - 4y + z = -16 \\ -y + z = -7 \end{cases}
```

```math
\Delta = \begin{vmatrix} -1 & 2 & -5 \\ -1 & -4 & 1 \\ 0 & -1 & 1 \end{vmatrix} = -1(-4+1) - 2(-1-0) + (-5)(1-0) = 3 + 2 - 5 = 0
```



```math
\text{De } -y + z = -7 \Rightarrow z = y - 7
```

```math
\text-x + 2y - 5(y-7) = 26 \Rightarrow x = 9 - 3y
```

```math
\text -(9-3y) - 4y + (y-7) = -16 \Rightarrow -16 = -16 \quad 
```

**Resultado:** Tiene soluciones infinitas

## 58)

```math
\begin{cases} -3x - 5y - z = 11 \\ -4z = -12 \\ 5x - y + z = 17 \end{cases}
```

```math
\Delta = \begin{vmatrix} -3 & -5 & -1 \\ 0 & 0 & -4 \\ 5 & -1 & 1 \end{vmatrix} = -3(4) + 5(20) = -12 + 100 = 112
```

```math
\Delta x = \begin{vmatrix} 11 & -5 & -1 \\ -12 & 0 & -4 \\ 17 & -1 & 1 \end{vmatrix} = 11(-4) + 5(-12+68) - 12 = -44 + 280 - 12 = 224
```

```math
\Delta y = \begin{vmatrix} -3 & 11 & -1 \\ 0 & -12 & -4 \\ 5 & 17 & 1 \end{vmatrix} = -3(56) - 11(20) - 60 = -168 - 220 - 60 = -448
```


```math
\Delta z = \begin{vmatrix} -3 & -5 & 11 \\ 0 & 0 & -12 \\ 5 & -1 & 17 \end{vmatrix} = -3(-12) + 5(60) = 36 + 300 = 336
```

```math
x = \frac{224}{112} = 2 \qquad y = \frac{-448}{112} = -4 \qquad z = \frac{336}{112} = 3
```

**(x, y, z) = (2, -4, 3)**


## 59)

```math
\begin{cases} -6r + s - 3t = -2 \\ 3r - t = -15 \\ 6r - 5s = -8 \end{cases}
```

```math
\Delta = \begin{vmatrix} -6 & 1 & -3 \\ 3 & 0 & -1 \\ 6 & -5 & 0 \end{vmatrix} = -6(-5) - 1(6) - 3(-15) = 30 - 6 + 45 = 69
```

```math
\Delta r = \begin{vmatrix} -2 & 1 & -3 \\ -15 & 0 & -1 \\ -8 & -5 & 0 \end{vmatrix} = -2(-5) - 1(8) - 3(75) = 10 + 8 - 225 = -207
```

```math
\Delta s = \begin{vmatrix} -6 & -2 & -3 \\ 3 & -15 & -1 \\ 6 & -8 & 0 \end{vmatrix} = -6(8) + 2(6) - 3(-66) = -48 + 12 - 198 = -138
```

```math
\Delta t = \begin{vmatrix} -6 & 1 & -2 \\ 3 & 0 & -15 \\ 6 & -5 & -8 \end{vmatrix} = -6(75) - 1(-66) - 2(-15) = -450 + 66 + 30 = -354
```

```math
r = \frac{-207}{69} = -3 \qquad s = \frac{-138}{69} = -2 \qquad t = \frac{-354}{69}
```

## 60)

```math
\begin{cases} 5a + 4b = -16 \\ 2a + 4b + 4c = -24 \\ 6a + c = -2 \end{cases}
```

```math
\Delta = \begin{vmatrix} 5 & 4 & 0 \\ 2 & 4 & 4 \\ 6 & 0 & 1 \end{vmatrix} = 5(4) - 4(2-24) = 20 + 88 = 108
```

```math
\Delta a = \begin{vmatrix} -16 & 4 & 0 \\ -24 & 4 & 4 \\ -2 & 0 & 1 \end{vmatrix} = -16(4) - 4(-24+8) = -64 + 64 = 0
```

```math
\Delta b = \begin{vmatrix} 5 & -16 & 0 \\ 2 & -24 & 4 \\ 6 & -2 & 1 \end{vmatrix} = 5(-16) + 16(-22) = -80 - 352 = -432
```

```math
\Delta c = \begin{vmatrix} 5 & 4 & -16 \\ 2 & 4 & -24 \\ 6 & 0 & -2 \end{vmatrix} = -40 - 560 + 384 = -216
```

```math
a = \frac{0}{108} = 0 \qquad b = \frac{-432}{108} = -4 \qquad c = \frac{-216}{108} = -2
```

**(a, b, c) = (0, -4, -2)**

## 61)

```math
\begin{bmatrix} 0 & 0 \\ 5 & -5 \end{bmatrix} X - \begin{bmatrix} 6 \\ 2 \end{bmatrix} = \begin{bmatrix} -6 \\ 8 \end{bmatrix}
```

```math
\begin{bmatrix} 0 & 0 \\ 5 & -5 \end{bmatrix} X = \begin{bmatrix} 0 \\ 10 \end{bmatrix}
```

```math
\det(A) = (0)(-5) - (0)(5) = 0
```

```math
\begin{cases} 0x + 0y = 0 \\ 5x - 5y = 10 \end{cases} \Rightarrow x - y = 2
```

```math
X = \begin{bmatrix} t + 2 \\ t \end{bmatrix}, \quad t \in \mathbb{R}
```

No tiene resultado.

## 62)

```math
\begin{bmatrix} 10 & 5 \\ 2 & 0 \end{bmatrix} Z = \begin{bmatrix} 29 & 16 \\ 14 & -7 \end{bmatrix} - \begin{bmatrix} -1 & 1 \\ -2 & -7 \end{bmatrix} = \begin{bmatrix} 30 & 15 \\ 16 & 0 \end{bmatrix}
```



```math
A^{-1} = \frac{1}{-10} \begin{bmatrix} 0 & -5 \\ -2 & 10 \end{bmatrix} = \begin{bmatrix} 0 & 0.5 \\ 0.2 & -1 \end{bmatrix}
```

```math
Z = \begin{bmatrix} 0 & 0.5 \\ 0.2 & -1 \end{bmatrix} \begin{bmatrix} 30 & 15 \\ 16 & 0 \end{bmatrix} = \begin{bmatrix} 8 & 0 \\ -10 & 3 \end{bmatrix}
```

**Comprobación:** 10(8) + 5(-10) = 30 ✓ ; 2(8) = 16 

## 63)

```math
\begin{bmatrix} 6 \\ 0 \end{bmatrix} = \begin{bmatrix} -3 & -2 \\ 7 & 8 \end{bmatrix} C + \begin{bmatrix} 5 \\ -11 \end{bmatrix}
```

```math
\begin{bmatrix} -3 & -2 \\ 7 & 8 \end{bmatrix} C = \begin{bmatrix} 1 \\ 11 \end{bmatrix}
```

```math
\det(A) = (-3)(8) - (-2)(7) = -10
```

```math
A^{-1} = \frac{1}{-10} \begin{bmatrix} 8 & 2 \\ -7 & -3 \end{bmatrix}
```

```math
C = \frac{1}{-10} \begin{bmatrix} 8 & 2 \\ -7 & -3 \end{bmatrix} \begin{bmatrix} 1 \\ 11 \end{bmatrix} = \frac{1}{-10} \begin{bmatrix} 30 \\ -40 \end{bmatrix} = \begin{bmatrix} -3 \\ 4 \end{bmatrix}
```
**Comprobación:** -3(-3) - 2(4) = 1 ✓ ; 7(-3) + 8(4) = 11

## 64)

```math
\begin{bmatrix} 6 & -37 \\ -4 & -47 \end{bmatrix} = \begin{bmatrix} 11 & -2 \\ 5 & -2 \end{bmatrix} - \begin{bmatrix} -2 & 3 \\ -3 & 3 \end{bmatrix} Y
```

```math
\begin{bmatrix} -2 & 3 \\ -3 & 3 \end{bmatrix} Y = \begin{bmatrix} 11 & -2 \\ 5 & -2 \end{bmatrix} - \begin{bmatrix} 6 & -37 \\ -4 & -47 \end{bmatrix} = \begin{bmatrix} 5 & 35 \\ 9 & 45 \end{bmatrix}
```

```math
\det(A) = (-2)(3) - (3)(-3) = 3
```

```math
A^{-1} = \frac{1}{3} \begin{bmatrix} 3 & -3 \\ 3 & -2 \end{bmatrix}
```

```math
Y = \frac{1}{3} \begin{bmatrix} 3 & -3 \\ 3 & -2 \end{bmatrix} \begin{bmatrix} 5 & 35 \\ 9 & 45 \end{bmatrix} = \frac{1}{3} \begin{bmatrix} -12 & -30 \\ -3 & 15 \end{bmatrix} = \begin{bmatrix} -4 & -10 \\ -1 & 5 \end{bmatrix}
```

**Comprobación:** -2(-4) + 3(-1) = 5 ✓ ; -2(-10) + 3(5) = 35 

## 65)

```math
\begin{bmatrix} -23 & -5 \\ 31 & -5 \end{bmatrix} = \begin{bmatrix} -2 & 5 \\ 2 & -6 \end{bmatrix} C - \begin{bmatrix} -3 & -2 \\ 3 & 9 \end{bmatrix}
```

```math
\begin{bmatrix} -2 & 5 \\ 2 & -6 \end{bmatrix} C = \begin{bmatrix} -26 & -7 \\ 34 & 4 \end{bmatrix}
```

```math
\det(A) = (-2)(-6) - (5)(2) = 2
```

```math
A^{-1} = \frac{1}{2} \begin{bmatrix} -6 & -5 \\ -2 & -2 \end{bmatrix}
```

```math
C = \frac{1}{2} \begin{bmatrix} -6 & -5 \\ -2 & -2 \end{bmatrix} \begin{bmatrix} -26 & -7 \\ 34 & 4 \end{bmatrix} = \frac{1}{2} \begin{bmatrix} -14 & 22 \\ -16 & 6 \end{bmatrix} = \begin{bmatrix} -7 & 11 \\ -8 & 3 \end{bmatrix}
```

**Comprobación:** -2(-7) + 5(-8) = -26 ✓ ; 2(-7) - 6(-8) = 34 


## 67)

```math
\begin{bmatrix} -25 \\ -9 \end{bmatrix} = \begin{bmatrix} -2 \\ 10 \end{bmatrix} + \begin{bmatrix} -4 & -11 \\ -2 & -7 \end{bmatrix} Y
```

```math
\begin{bmatrix} -4 & -11 \\ -2 & -7 \end{bmatrix} Y = \begin{bmatrix} -23 \\ -19 \end{bmatrix}
```

```math
\det(A) = (-4)(-7) - (-11)(-2) = 6
```

```math
A^{-1} = \frac{1}{6} \begin{bmatrix} -7 & 11 \\ 2 & -4 \end{bmatrix}
```
```math
Y = \frac{1}{6} \begin{bmatrix} -7 & 11 \\ 2 & -4 \end{bmatrix}
```

## 68)

```math
\begin{bmatrix} 0 \\ -4 \end{bmatrix} - \begin{bmatrix} 3 & 2 \\ 1 & 3 \end{bmatrix} X = \begin{bmatrix} 9 \\ 6 \end{bmatrix}
```

```math
\begin{bmatrix} 3 & 2 \\ 1 & 3 \end{bmatrix} X = \begin{bmatrix} -9 \\ -10 \end{bmatrix}
```

```math
\det(A) = (3)(3) - (2)(1) = 7
```

```math
A^{-1} = \frac{1}{7} \begin{bmatrix} 3 & -2 \\ -1 & 3 \end{bmatrix}
```
```math
X = \frac{1}{7} \begin{bmatrix} 3 & -2 \\ -1 & 3 \end{bmatrix} \begin{bmatrix} -9 \\ -10 \end{bmatrix} = \frac{1}{7} \begin{bmatrix} -7 \\ -21 \end{bmatrix} = \begin{bmatrix} -1 \\ -3 \end{bmatrix}
```

**Comprobación:** 3(-1) + 2(-3) = -9 ✓ ; 1(-1) + 3(-3) = -10 