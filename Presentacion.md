---
---


<style>

/* 1. Cambia el fondo a pantalla completa */
html *{
    --r-background-color: #c2edff;
    --r-main-color: #001d49;
    --r-heading-color: rgb(0, 153, 255);
    --r-heading-text-transform:none;
    text-align: left;
}


  .Alex::after{
  content: " ☀︎";

  }

  .Sofia::after{
  content: " ★";
  }

  .Rasshid::after{
  content: " ♫";
  }

  .Alex::after, .Sofia::after, .Rasshid::after{
    float: right;
    color: var(--r-heading-color);
    opacity: 0.5;
  }

</style>


# Series de tiempo


---


## Definición {.Alex}


Un **Proceso estocástico** es una colección de variables aleatorias (observaciones) ordenadas a través del tiempo, el cual es representado por un conjunto $T$.


--


Denotamos de la siguiente manera


$$\\{X_{t}, t\in T\\}$$


a un **proceso estocástico** en $T$.


--

Una **serie de tiempo** es un **Proceso estocástico** en $T$, donde $T$ es contable.

---

# Clasificación de series de tiempo

---


## Fuertemente estacionaria


Una serie de tiempo es **fuertemente estacionaria** si


$$(X_{t_1},\dots,X_{t_k}){\overset{D}{=}}(X_{t_{1}+h},\dots,X_{t_{k}+h})$$


para cada $h,t_1,\dots,t_k\in T$ y cada $k\in \mathbb{N}$


---


## Débilmente estacionaria


Una serie de tiempo es (débilmente) **estacionaria** si


1. $E[X_{t}]=\mu$
2. $\operatorname{cov}(X_{t},X_{t+k})=\gamma({k})$
3. $E[X_{t}^2]<\infty$ para cada $t\in T$


donde $\mu$ es constante y $\gamma$ no depende de $t$.


--

La secuencia 

$$\\{\gamma_{k}, k\in T\\}$$

se denomina función de autocovarianza.

--


Se define


$$\rho(k)=\gamma_{k}/\gamma_{0}$$


y denominamos


$$\\{\rho(k), k\in T\\}$$


como la función de autocorrelación.


---


## Definición


El **ruido blanco** es una serie de tiempo $\\{\epsilon_{t},t\in T\\}$ conformada por variables aleatorias no correlacionadas con media $0$ y varianza $\sigma^{2}$.

Se denota por $\\{\epsilon_{t},t\in T\\}\sim \operatorname{WN}(0,\sigma^2)$ 

--

El ruido blanco es una serie de tiempo **débilmente estacionaria**, pues:

1. su media es constante
2. la función de autocovarianza está dada por $\gamma(0)=\sigma^{2}$ y $\gamma(k)=0$ para todo $k\ne 0$, es decir, no depende del tiempo.
3. los segundos momentos son finitos.

---

# Sobre la estacionareidad

---

## ¿Por qué necesitamos estacionariedad? {.Sofia}

Queremos que, en el patrón general de la serie, su nivel y su variabilidad no cambien sistemáticamente con el tiempo.

--

Esta condición permite interpretar la ACF y la PACF, que se definen a continuación, como relaciones que dependen del rezago y usar sus patrones como guía para proponer modelos.

--

## PACF (función de autocorrelación parcial)


La **PACF** en el rezago $k$ mide la relación entre $X_t$ y $X_{t-k}$ después de controlar linealmente los rezagos intermedios $X_{t-1},\ldots,X_{t-k+1}$.

--

Si $U_t$ y $V_{t-k}$ son los residuos al proyectar ambas variables sobre esos rezagos:

$\operatorname{PACF}(k)=\operatorname{Corr}(U_t,V_{t-k}).$

--

Equivalentemente, en la regresión

$X_t=c+\phi_{k1}X_{t-1}+\cdots+\phi_{kk}X_{t-k}+\varepsilon_t,$

la PACF es el coeficiente final $\phi_{kk}$.

--

--

<img src="./Imágenes/Estacionaria.jpeg" alt="Características de una serie temporal débilmente estacionaria" data-preview-image style="display: block; width: 100%; max-height: 58vh; object-fit: contain; margin: 0 auto;">

--

<img src="./Imágenes/ACF.jpeg" alt="Gráfica de autocorrelación (ACF)" data-preview-image style="display: block; width: 100%; max-height: 42vh; object-fit: contain; margin: 0.3em auto 0;">

--

<img src="./Imágenes/PACF.jpeg" alt="Gráfica de autocorrelación parcial (PACF)" data-preview-image style="display: block; width: 100%; max-height: 38vh; object-fit: contain; margin: 0.3em auto 0;">

--

## Patrones de ACF y PACF 

La forma en que disminuyen o se cortan las correlaciones orienta la elección del modelo:

--

| Modelo | ACF | PACF |
|---|---|---|
| AR($p$) | Disminuye gradualmente | Se corta después del rezago $p$ |
| MA($q$) | Se corta<br/>después del rezago $q$ | Disminuye gradualmente |
| ARMA$(p,q)$ | Disminuye gradualmente | Disminuye gradualmente |


---


## Proceso autoregresivo AR {.Alex}


Un proceso autorregresivo de orden $p$ es denotado por $\operatorname{AR}(p)$ y es definido como


$$X_{t}=\sum_{r=1}^{p} \phi_r X_{t-r}+\epsilon_{t}$$


donde $\phi_{1},\dots,\phi_{r}$ son constantes fijas y $\\{\epsilon_{t},t\in T\\}\sim\operatorname{WN}(0,\sigma^2)$.


--

### Ejemplo

El proceso $\operatorname{AR}(1)$ queda definido como


$$X_{t}=\phi_{1}X_{t-1}+\epsilon_{t}$$

--

Una solución es el proceso

$$X_{t}=\sum_{j=0}\^{\infty}\phi^{j}\epsilon_{t-j}$$

Observe que si $|\phi_{1}|<1$, el proceso es estacionario:

--

1. Su media es 0: 

$$E\left[\sum_{j=0}\^{\infty}\phi\^{j}\epsilon_{t-j}\right]=\sum_{j=0}\^{\infty}\phi^{j}E[\epsilon_{t-j}]=0$$

--

2. Su función de autocovarianzaestá dada por

$$\begin{align*}
\gamma_{X}(h)
&=\operatorname{cov}(X_{t},X_{t+h})=E[X_{t}X_{t+h}]-E[X_{t}]E[X_{t+h}]\\\\
&=E[X_{t}X_{t+h}]\\\\
&=E\left[\left(\sum_{j=0}\^{\infty}\phi^{j}\epsilon_{t-j}\right)\left(\sum_{k=0}\^{\infty}\phi\^{k+h}\epsilon_{t+h-k}\right)\right]\\\\
&=E\left[\sum_{j=0}\^{\infty}\sum_{k=0}\^{\infty}\phi\^{k+h}\phi\^{j}\epsilon_{t+h-k}\epsilon_{t-j}\right]\\\\
&=\sum_{j=0}\^{\infty}\sum_{k=0}\^{\infty}\phi^{j}\phi\^{k+h}E[\epsilon_{t-j}\epsilon_{t+h-k}]\\\\
\end{align*}
$$

--

$$\begin{align*}
\gamma_{X}(h)
&=\sum_{j=0}\^{\infty}\sum_{k=0}\^{\infty}\phi^{j}\phi\^{k+h}\operatorname{cov}(\epsilon_{t-j},\epsilon_{t+h-k})\\\\
&=\sum_{j=0}\^{\infty}\phi^{j}\phi\^{j+h}\operatorname{cov}(\epsilon_{t-j},\epsilon_{t-j})\\\\
&=\sum_{j=0}\^{\infty}\phi^{j}\phi\^{j+h}\gamma_{\epsilon}(0)\\\\
&=\sum_{j=0}\^{\infty}\phi\^{j}\phi\^{j+h}\sigma\^2\\\\
\end{align*}
$$

--

$$\begin{align*}
\gamma_{X}(h)
&=\sigma\^2\phi\^{h}\sum_{j=0}\^{\infty}\phi\^{2j}\\\\
&=\frac{\sigma\^2\phi\^{h}}{1-\phi\^2}\\\\
\end{align*}
$$

--

Que puede expresarse de manera recursiva

$$\begin{align*}
\gamma_{X}(h+1)
&=E[X_{t}X_{t-(h+1)}]\\\\
&=E[(\phi_{1}X_{t-1}+\epsilon_{t})X_{t-(h+1)}]\\\\
&=\phi_{1}E[X_{t-1}X_{t-(h+1)}]+E[\epsilon_{t}X_{t-(h+1)}]\\\\
&=\phi_{1}\gamma_{X}(h)+E\left[\epsilon_{t}\sum_{j=0}\^{\infty}\phi^{j}\epsilon_{(t-(h+1))-j}\right]\\\\
&=\phi_{1}\gamma_{X}(h)+\sum_{j=0}\^{\infty}\phi^{j}E[\epsilon_{t}\epsilon_{(t-(h+1))-j}]\\\\
&=\phi_{1}\gamma_{X}(h)
\end{align*}
$$

--

3. Sus segundos momentos son finitos, pues $\gamma_{X}(0)$ y la media son finitas.


---


## Proceso de media móvil MA


Un proceso de media móvil de orden $q$ es denotado por $\operatorname{MA}(q)$ y se define como


$$X_{t}=\sum_{s=0}^{q}\theta_{s}\epsilon_{t-s}$$


--


$$X_{t}=\sum_{s=0}^{q}\theta_{s}\epsilon_{t-s}$$


donde $\theta_{1},\dots,\theta_{q}$ son constantes fijas, $\theta_{0}=1$ y $\\{\epsilon_{t},t\in T\\}\sim\operatorname{WN}(0,\sigma^2)$.


---


## Proceso ARMA


Un proceso de media movil autoregresiva $\operatorname{ARMA}(p,q)$ define como


$$X_{t}-\sum_{r=1}^{p} \phi_r X_{t-r}+\epsilon_{t}=\sum_{s=0}^{q}\theta_{s}\epsilon_{t-s}$$




donde $\\{\epsilon_{t},t\in T\\}\sim\operatorname{WN}(0,\sigma^2)$.


---


## Procesos de diferencia


Dada una serie de tiempo $\\{Y_t,t\in T\\}$, denotamos y definimos el proceso de diferencia (de orden 1) como


$$\nabla Y= \nabla^{1} Y= \\{X_{t}-X_{t-1},t \in T\\}$$

--

## Definición

El operador de retardo $B$ es aquel que, aplicado a un elemento de una serie de tiempo, devuelve el elemento previo

$BX_{t+1}=X_{t}$

para cada $t\in T$

--

Así, $\nabla=1-B$, y pueden escribirse las operaciones entre elementos de la serie de tiempo en notación polinómica.

--

Dada una serie de tiempo $\\{Y_t,t\in T\\}$, el proceso de diferencia de orden $n>1$, denotado por $\nabla^{n} Y$, se define de manera recursiva


$$\nabla^{n} Y=(1-B)\^{n}= \nabla^{n-1} Y$$

---


## Proceso ARIMA


Un proceso de media móvil integrada autorregresiva


$$\operatorname{ARIMA}(p,d,q)$$


es una serie de tiempo $\\{Y_t,t\in T\\}$ donde $\nabla^{d}Y$ es un proceso $\operatorname{ARMA}(p,q)$


---


## Proceso SARIMA


Un proceso estacional $\operatorname{ARIMA}(p,d,q)(P,D,Q)$ con periodo $s$


$$\operatorname{ARIMA}(p,d,q)$$


es una serie de tiempo $\\{X_t,t\in T\\}$ donde $(1-B)\^d(1-B\^{s})^DX_{t}$ es un proceso $\operatorname{ARMA}$ dado por

--

$$\phi(B)\Phi(B\^{s})Y_{t}=\theta(B)\Theta(B\^{s})\epsilon_{t}$$

donde $\\{\epsilon_t,t\in T\\}\sim\operatorname{WN}(0,\sigma\^{2})$, y

--

$$\begin{align*}
\phi(z)&=1-\phi_{1}z-\dots-\phi_{p}z\^{p}\\\\  
\Phi(z)&=1-\Phi_{1}z-\dots-\Phi_{P}z\^{P}\\\\  
\theta(z)&=1-\theta_{1}z-\dots-\theta_{q}z\^{q}\\\\  
\Theta(z)&=1-\Theta_{1}z-\dots-\Theta_{Q}z\^{Q} 
\end{align*}$$

---

# Estimación

---

Una serie de tiempo débilmente estacionaria es caracterizada por su media y su función de autocovarianza. Por ello, resulta reelevante la estimación precisa de $\mu$ y $\gamma$

---

# Estimación de $\mu$

---

# Estimación de pesos de un proceso AR

---


Considere una serie estacionaria $\\{X_{t},t\in T\\}$ con media $\mu$ y función de autocovarianza conocida.

--

Ahora, suponga que quisiera predecir valores $X_{h}$ para $h>0$, buscando la *mejor* combinación lineal

$$a_{0}+a_{1}X_{n}+\dots+a_{n}X_{1}$$

de $X_{k},\\;k\in\\{1,\dots,n\\}$ que aproxime a $X_{n+h}$

--

Para determinar los coeficientes

$$a_{0},a_{1},\dots,a_{n}$$

se podría determinar los valores que minimizan el Error Cuadrático Medio

$$S(a_{0},\dots,a_{n})=E[(X_{n+h}-a_{0}-a_{1}X_{n}-\dots-a_{n}X_{1})\^2]$$


--

El mínimo tiene la siguiente propiedad:

$$\frac{\partial S(a_{0},\dots,a_{n})}{\partial a_j}=0,\\;j\in{0,\dots,n}$$

--

1. Si $j=0$

$$\begin{align*}
&\frac{\partial S(a_{0},\dots,a_{n})}{\partial a_j}\\\\
&=\frac{\partial }{\partial a_j}\left(-2a_{0}E\left[X_{n+h}-\sum_{i=1}\^{n}a_{i}X_{n+1-i}\right]-a_{0}\^2\right)\\\\
&=-2\left(E\left[X_{n+h}-\sum_{i=1}\^{n}a_{i}X_{n+1-i}\right]-a_{0}\right)=0
\end{align*}$$

--

o bien

$$\begin{align*}
E\left[X_{n+h}-a_{0}+\sum_{i=0}\^{n}a_{i}X_{n+1-i}\right]=0
\end{align*}$$

--

2. Si $j\ne 0$

$$\begin{align*}
&\frac{\partial S(a_{0},\dots,a_{n})}{\partial a_j}\\\\
&=\frac{\partial }{\partial a_j}\Bigg(-2a_{j}E\left[\left(X_{n+h}-a_0-\sum_{i=1,i\ne j}\^{n}a_{i}X_{n+1-i}\right)X_{n+1-j}\right]\\\\
&\phantom{=\frac{\partial }{\partial a_j}\Bigg(\;}-a_{n+1-j}\^2X_{n+1-j}\^2\Bigg)
\end{align*}$$

--

$$\begin{align*}
&=-2\left(E\left[X_{n+h}-a_0-\sum_{i=1,i\ne j}\^{n}a_{i}X_{n+1-i}\right]-a_{n+h-j}X_{n+1-j}\^2\right)\\\\
&=0
\end{align*}$$

--

o bien

$$\begin{align*}
E\left[\left(X_{n+h}-a_{0}+\sum_{i=1}\^{n}a_{i}X_{n+1-i}\right)X_{n+1-j}\right]=0
\end{align*}$$

--

De

$$\begin{align*}
E\left[X_{n+h}-a_{0}+\sum_{i=1}\^{n}a_{i}X_{n+1-i}\right]=0
\end{align*}$$

obtenemos que

$$a_0=\mu\left(1-\sum_{i=1}\^{n}a_{i}\right)$$

--

Y de

$$\begin{align*}
E\left[\left(X_{n+h}-a_{0}+\sum_{i=1}\^{n}a_{i}X_{n+1-i}\right)X_{n+1-j}\right]=0
\end{align*}$$

--

obtenemos que

$$\begin{align*}\begin{bmatrix}\gamma_X(i-j)\end{bmatrix}\_{i,j=1}\^{n}\begin{bmatrix}a\_{1}\\\\\vdots\\\\a\_{n}\end{bmatrix}=\begin{bmatrix}\gamma\_{X}(h)\\\\\vdots\\\\\gamma_{X}(h+n-1)\end{bmatrix}\end{align*}$$

---

### Algoritmo Levinson-Durbin

0. Comienze inicializando los siguientes valores:
   - $k:=0$
   - $\hat{\phi}\_{1,1}\^{2}:=\frac{\hat{\gamma}\_{1}}{\hat{\gamma}\_{0}}$, es decir, el estimador con rezago $1$ de orden $1$
   - $\hat{\sigma}\_{0}\^{2}:=\hat{\gamma}\_{0}$

--

1. Repita hasta que el estimador $\hat{\phi}_{k,k}\^{2}$ sea cercano a $0$:
   - $k:=k+1$
   - $\hat{\phi}\_{k,k}\^{2}:=\displaystyle\frac{\hat{\gamma}\_{k}-\sum_{j=1}\^{k-1}\hat{\phi}\_{j,k-1}\hat{\gamma}\_{k-j}}{\hat{\sigma}_{k-1}^{2}}$, es decir, el estimador con rezago $k$ de orden $k$
   - $\hat{\sigma}\_{k}\^{2}:=\hat{\sigma}\_{k-1}\^{2}(1-\hat{\phi}\_{k,k})$

---

# Casos prácticos

---

# Ejemplos de procesos ARMA

## Simulación: AR, MA y ARMA

La libreta simula tres series con ruido blanco gaussiano. Cada una tiene 300 observaciones; se generan 100 valores iniciales adicionales para reducir el efecto de comenzar el proceso.

--

| Proceso | Parámetros | Qué representa |
|---|---|---|
| AR(1) | $\phi_1=0.7$ | El valor actual depende del valor anterior y del ruido actual. |
| MA(1) | $\theta_1=0.7$ | El valor actual depende del ruido actual y del ruido anterior. |
| ARMA(1,1) | $\phi_1=0.7$, $\theta_1=0.5$ | Combina la dependencia de valores pasados y errores pasados. |

--

La simulación sirve para observar cómo cambian las trayectorias y sus patrones de autocorrelación cuando se combinan las partes AR y MA.

--

## Aplicación: manchas solares

Se usa la serie anual **SUNACTIVITY** de statsmodels, con 309 observaciones entre 1700 y 2008. El valor registra la actividad de manchas solares en cada año.

--

Se ajustan los modelos a la misma serie, sin diferenciarla ($d=0$), y se comparan:

| Modelo | AIC | BIC |
|---|---:|---:|
| ARMA(1,1) | 2713.23 | 2728.16 |
| AR(1) | 2819.17 | 2830.37 |
| MA(1) | 2886.90 | 2898.10 |

--

Entre estos tres candidatos, ARMA(1,1) obtiene el AIC y el BIC más bajos. Por eso es el preferido **dentro de esta comparación**.

--

## Pronóstico con ARMA(1,1)

Después de ajustar el modelo hasta 2008, la libreta calcula pronósticos para 20 años: **2009–2028**, junto con intervalos de confianza del 95%.

- La línea central representa el pronóstico puntual.
- La banda del 95% muestra la incertidumbre del pronóstico bajo el modelo; no garantiza que el valor observado caiga dentro del intervalo.
- Al pronosticar más lejos, normalmente aumenta la incertidumbre.

--

## Comparación con un modelo que considera el ciclo solar

La actividad solar tiene un ciclo aproximado de 11 años. Por ello, la libreta también ajusta un modelo **AR(11)**, que incorpora hasta 11 rezagos de la serie.

--

| Modelo | AIC | BIC |
|---|---:|---:|
| ARMA(1,1) | 2713.23 | 2728.16 |
| AR(11) | 2574.61 | 2623.14 |

AR(11) tiene menor AIC y BIC; los criterios lo favorecen para esta serie, aunque usa más parámetros. La decisión también requiere revisar los residuos.

---

# Gracias

---