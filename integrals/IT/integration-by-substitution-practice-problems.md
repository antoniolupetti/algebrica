---
title: "Integration by Substitution: Practice Problems"
source: https://algebrica.org/integration-by-substitution-20-worked-examples/
license: CC BY-NC 4.0
tags:
  - change-of-variable
  - definite-integral
  - indefinite-integral
  - integration-by-substitution
---

Questa pagina presenta una collezione di integrali svolti per sostituzione, per mettere in pratica la teoria sviluppata nella voce dedicata al metodo. Il suggerimento è di risolverli progressivamente, cercando di arrivare al risultato finale senza ricorrere alle soluzioni che dovreste consultare solo se proprio non riuscite ad andare avanti in qualche passaggio. Questo approccio è fondamentale per sviluppare l'intuizione matematica che vi consentirà di familiarizzare con il metodo.

[class="table-1 -right"]

|                                                                        |                         |
| ---------------------------------------------------------------------- | ----------------------- |
| $$1. \quad \displaystyle\int 4x(x^2+5)^3 \ dx$$                        | [Soluzione](#s00ed806f) |
| $$2. \quad \displaystyle\int 2x\sqrt{4x-5} \ dx$$                      | [Soluzione](#s99b6e4b7) |
| $$3. \quad \displaystyle\int \frac{x^3}{\sqrt{1-x^4}} \ dx$$           | [Soluzione](#s0729c01c) |
| $$4. \quad \displaystyle\int 2x^3\sin(x^4) \ dx$$                      | [Soluzione](#s74d361ef) |
| $$5. \quad \displaystyle\int \frac{\cos(\sqrt{x})}{\sqrt{x}} \ dx$$    | [Soluzione](#s2bac5841) |
| $$6. \quad \displaystyle\int \frac{dx}{x(\ln x)^m}$$ | [Soluzione](#s92afe433) |
| $$7. \quad \displaystyle\int \frac{e^x+e^{-x}}{e^x-e^{-x}} \ dx$$      | [Soluzione](#s0a6d9f2e) |
| $$8. \quad \displaystyle\int \sec^2 x\tan^5 x \ dx$$                   | [Soluzione](#s93a934ae) |
| $$9. \quad \displaystyle\int \frac{1}{x+x\ln x} \ dx$$                 | [Soluzione](#sefd33b6b) |
| $$10. \quad \displaystyle\int \frac{1}{x}\tan(\ln x) \ dx$$             | [Soluzione](#s4c0168c4) |
| $$11. \quad \displaystyle\int \frac{dx}{x^3+x}$$                       | [Soluzione](#s1ee4a268) |
| $$12. \quad \displaystyle\int \frac{dx}{1+\cot x}$$                    | [Soluzione](#s880eb96a) |
| $$13. \quad \displaystyle\int \frac{\sin x\cos x}{1+\sin^2 x} \ dx$$   | [Soluzione](#sd0a35316) |
| $$14. \quad \displaystyle\int \frac{\sin^{-1}x}{\sqrt{1-x^2}} \ dx$$   | [Soluzione](#s00d70595) |
| $$15. \quad \displaystyle\int_1^2 x^2(x^3+1)^{10} \ dx$$               | [Soluzione](#s93da0f30) |
| $$16. \quad \displaystyle\int_1^{\sqrt{2}} x2^{-x^2} \ dx$$            | [Soluzione](#sb26f7c1c) |
| $$17. \quad \displaystyle\int_0^{\sqrt{3}} \frac{4x}{\sqrt{x^2+1}} \ dx$$ | [Soluzione](#s119428e4) |
| $$18. \quad \displaystyle\int_{\pi/6}^{\pi/4} 2\sin(2x) \ dx$$         | [Soluzione](#sb86f7888) |
| $$19. \quad \displaystyle\int_0^1 \frac{e^{\sqrt{x}}}{\sqrt{x}} \ dx$$ | [Soluzione](#s495f6874) |
| $$20. \quad \displaystyle\int_1^e \frac{\ln(\ln x)}{x} \ dx$$          | [Soluzione](#sb028a688) |
 
[/class]

## Esercizio 1

Partiamo da un esercizio semplice, calcolando il seguente integrale:

$$
\begin{align}
\int 4x(x^2+5)^3 \ dx \tag{1}
\end{align}
$$

Nella $(1)$ abbiamo un fattore elevato al cubo che possiamo ricondurre a una forma del tipo $u^n$ applicando la seguente sostituzione:

$$u=x^2+5 \tag{2}$$

A questo punto dobbiamo calcolare dalla $(2)$ il differenziale di $u$ e poi ricavare $dx,$ ottenendo in questo modo:

$$
\begin{align}
du &= 2x \ dx \\[6pt]
\frac{du}{2x} &= \frac{2x \ dx}{2x} \\[6pt]
dx &= \frac{du}{2x} \tag{3}
\end{align}
$$

Possiamo ora usare la $(3)$ per completare le sostituzioni nella $(1)$ così da riscrivere l'integrale nel seguente modo:

$$
\begin{align}
\int 4x (u)^3 \frac{du}{2x} &= 2\int u^3 \ du \\[6pt]
                             &= \frac{u^4}{2}+c \tag{4}
\end{align}
$$

Infine, sostituendo nella $(4)$ la $(2)$ otteniamo la famiglia di primitive dell'integrale nella variabile iniziale e quindi il risultato è:

$$
\begin{align}
\frac{(x^2+5)^4}{2}+c \tag{5}
\end{align}
$$
## Esercizio 2

Vediamo ora come procedere quando, dopo aver sostituito il differenziale, rimane un fattore da esprimere nella nuova variabile:

$$
\begin{align}
\int 2x\sqrt{4x-5} \ dx \tag{6}
\end{align}
$$

Ricordiamoci sempre di verificare all'inizio dove la funzione integranda è definita che, nel caso della $(6)$ corrisponde a quando $4x-5 \gt 0.$ Quindi calcoliamo l'integrale per $x\geq 5/4$ scegliendo così la variabile della sostituzione: 

$$
\begin{align}
u &= 4x-5 \\[6pt]
du &= 4 \ dx \\[6pt]
dx &= \frac{du}{4} \\[6pt]
2x &= \frac{u+5}{2} \tag{7}
\end{align}
$$

Sostituendo nella $(6)$ le espressioni ottenute nella $(7)$ abbiamo:

$$
\begin{align}
\int 2x\sqrt{4x-5} \ dx
&= \frac{1}{8}\int (u+5)u^{1/2} \ du \\[6pt]
&= \frac{1}{8}\int \left(u^{3/2}+5u^{1/2}\right) \ du \\[6pt]
&= \frac{u^{5/2}}{20}+\frac{5u^{3/2}}{12}+c \tag{8}
\end{align}
$$

Raccogliendo $u^{3/2}$ nella $(8)$ e tornando alla variabile $x,$ otteniamo:

$$
\begin{align}
\int 2x\sqrt{4x-5} \ dx
&= (4x-5)^{3/2}\left(\frac{4x-5}{20}+\frac{5}{12}\right)+c \\[6pt]
&= \frac{(6x+5)(4x-5)^{3/2}}{30}+c \tag{9}
\end{align}
$$

## Esercizio 3

Calcoliamo ora il seguente integrale in cui la radice quadrata compare al denominatore.
$$
\begin{align}
\int \frac{x^3}{\sqrt{1-x^4}} \ dx \tag{10}
\end{align}
$$

Nella $(10),$ èoiché la radice deve essere reale e diversa da zero, il radicando deve soddisfare la condizione $1-x^4\gt 0$ che equivale a $x^4\lt 1.$ Quindi l'integranda è definita per $-1\lt x\lt 1.$ Come nell'esercizio precedente, poniamo $u$ uguale al radicando e facciamo la seguente sostituzione:

$$
\begin{align}
u &= 1-x^4 \\[6pt]
du &= -4x^3 \ dx \\[6pt]
x^3 \ dx &= -\frac{1}{4} \ du \\[6pt]
dx &= -\frac{du}{4x^3} \qquad (x\neq 0) \tag{11}
\end{align}
$$

Per la $(11)$ il denominatore diventa $\sqrt{u}$ e scrivendolo come reciproco possiamo integrare la potenza e tornare alla variabile iniziale, ottenendo:

$$
\begin{align}
\int \frac{x^3}{\sqrt{1-x^4}} \ dx
&= -\frac{1}{4}\int u^{-1/2} \ du \\[6pt]
&= -\frac{1}{2}\sqrt{u}+c \\[6pt]
&= -\frac{1}{2}\sqrt{1-x^4}+c \tag{12}
\end{align}
$$

## Esercizio 4

Valutiamo il seguente integrale:

$$
\begin{align}
\int 2x^3\sin(x^4) \ dx \tag{13}
\end{align}
$$

Nella $(13)$ operiamo la seguente sostituzione:

$$
\begin{align}
u &= x^4 \\[6pt]
du &= 4x^3 \ dx \\[6pt]
2x^3 \ dx &= \frac{du}{2} \\[6pt]
dx &= \frac{du}{4x^3} \qquad (x\neq 0) \tag{14}
\end{align}
$$

Per la $(14)$ rimane da integrare il seno di $u.$ Poiché una sua primitiva è $-\cos u,$ otteniamo:

$$
\begin{align}
\int 2x^3\sin(x^4) \ dx
&= \frac{1}{2}\int \sin u \ du \\[6pt]
&= -\frac{1}{2}\cos u+c \\[6pt]
&= -\frac{1}{2}\cos(x^4)+c \tag{15}
\end{align}
$$

## Esercizio 5

Come nell'esercizio precedente, scegliamo la sostituzione osservando l'argomento della funzione trigonometrica che in questo caso è una radice quadrata:

$$
\begin{align}
\int \frac{\cos(\sqrt{x})}{\sqrt{x}} \ dx \tag{16}
\end{align}
$$

Come negli altri esercizi, assicuriamovi di verificare dove l'integranda è definita, che nel nostro caso è per $x\gt 0.$ Nella $(16)$ poniamo quindi:

$$
\begin{align}
u &= \sqrt{x} \\[6pt]
du &= \frac{dx}{2\sqrt{x}} \\[6pt]
dx &= 2\sqrt{x} \ du \\[6pt]
\frac{dx}{\sqrt{x}} &= 2 \ du \tag{17}
\end{align}
$$

Usando la $(17)$ possiamo integrare il coseno e tornare alla variabile iniziale:

$$
\begin{align}
\int \frac{\cos(\sqrt{x})}{\sqrt{x}} \ dx
&= 2\int \cos u \ du \\[6pt]
&= 2\sin u+c \\[12pt]
&= 2\sin(\sqrt{x})+c \tag{18}
\end{align}
$$

## Esercizio 6

Vediamo ora come integrare il seguente integrale in cui compare una potenza del logaritmo:

$$
\begin{align}
\int \frac{dx}{x(\ln x)^m} \tag{19}
\end{align}
$$

Per $x\gt 1$ la base della potenza è positiva, quindi la $(19)$ è definita per ogni $m.$ Scegliamo il logaritmo come nuova variabile perché il fattore $1/x$ è la sua derivata:

$$
\begin{align}
u &= \ln x \\[6pt]
du &= \frac{dx}{x} \\[6pt]
dx &= x \ du \tag{20}
\end{align}
$$

Sostituendo $dx$ nella $(19)$ si semplifica il fattore $x.$ Se $m\neq 1,$ l'esponente $-m$ è diverso da $-1$ e possiamo applicare la regola di integrazione delle potenze:

$$
\begin{align}
\int \frac{dx}{x(\ln x)^m}
&= \int \frac{x}{xu^m} \ du \\[6pt]
&= \int u^{-m} \ du \\[6pt]
&= \frac{u^{1-m}}{1-m}+c \\[6pt]
&= \frac{(\ln x)^{1-m}}{1-m}+c \tag{21}
\end{align}
$$

Se invece $m=1,$ la $(20)$ conduce all'integrale del reciproco di $u$:

$$
\begin{align}
\int \frac{dx}{x\ln x}
&= \int \frac{du}{u} \\[6pt]
&= \ln\lvert\ln x\rvert+c \tag{22}
\end{align}
$$
## Esercizio 7

Vediamo ora come individuare la sostituzione confrontando il numeratore e il denominatore di un'espressione in cui compaiono delle funzioni esponenziali:

$$
\begin{align}
\int \frac{e^x+e^{-x}}{e^x-e^{-x}} \ dx \tag{23}
\end{align}
$$

Con un po' di pratica si può notare che nella $(23)$ la derivata del denominatore coincide con il numeratore, e quindi possiamo effettuare la seguente sostituzione:

$$
\begin{align}
u &= e^x-e^{-x} \\[6pt]
du &= \left(e^x+e^{-x}\right) \ dx \\[6pt]
dx &= \frac{du}{e^x+e^{-x}} \tag{24}
\end{align}
$$

Sostituendo nella $(23)$ il denominatore con $u$ e $dx$ con l'espressione della $(24),$ il numeratore $e^x+e^{-x}$ si semplifica con lo stesso fattore che compare sotto $du$:

$$
\begin{align}
\int \frac{e^x+e^{-x}}{e^x-e^{-x}} \ dx
&= \int \frac{e^x+e^{-x}}{u}\cdot\frac{du}{e^x+e^{-x}} \\[6pt]
&= \int \frac{1}{u} \ du \\[6pt]
&= \ln\lvert u\rvert+c \\[12pt]
&= \ln\lvert e^x-e^{-x}\rvert+c \tag{25}
\end{align}
$$

Ricordiamoci sempre di verificare quando la funzione iniziale è definita. Nel nostro caso il denominatore della $(23)$ si annulla solo per $x=0,$ quindi la $(25)$ vale su ciascuno degli intervalli $(-\infty,0)$ e $(0,+\infty).$ 

## Esercizio 8

Nell'esercizio precedente abbiamo applicato la sostituzione riconoscendo che il numeratore era la derivata del denominatore. Applichiamo ora lo stesso criterio al seguente integrale composto dal prodotto di funzioni trigonometriche:

$$
\begin{align}
\int \sec^2 x\tan^5 x \ dx \tag{26}
\end{align}
$$

Nella $(26)$ il fattore $\sec^2 x$ è la derivata di $\tan x.$ Scegliamo quindi la tangente come nuova variabile e ricaviamo $dx$ dividendo entrambi i membri dell'uguaglianza tra i differenziali per $\sec^2 x$:

$$
\begin{align}
u &= \tan x \\[6pt]
du &= \sec^2 x \ dx \\[6pt]
dx &= \frac{du}{\sec^2 x} \tag{27}
\end{align}
$$

Sostituendo nella $(26)$ le espressioni della $(27),$ il fattore $\sec^2 x$ si semplifica con quello al denominatore e resta da integrare la quinta potenza di $u$:

$$
\begin{align}
\int \sec^2 x\tan^5 x \ dx
&= \int (\sec^2 x)u^5 \frac{du}{\sec^2 x} \\[6pt]
&= \int u^5 \ du \\[6pt]
&= \frac{u^6}{6}+c \\[6pt]
&= \frac{\tan^6 x}{6}+c \tag{28}
\end{align}
$$

## Esercizio 9

Risolviamo ora il seguente integrale:

$$
\begin{align}
\int \frac{1}{x+x\ln x} \ dx\tag{29}
\end{align}
$$

Raccogliendo $x$ al denominatore, possiamo riscrivere la $(29)$ nella forma:

$$\int \frac{1}{x(1+\ln x)} \ dx \tag{30}$$


In questo modo nella $(30),$ il fattore $1/x$ è la derivata di $1+\ln x$ e quindi scegliamo quest'ultima espressione come nuova variabile e ricaviamo $dx$:

$$
\begin{align}
u &= 1+\ln x \\[6pt]
du &= \frac{dx}{x} \\[6pt]
dx &= x \ du \tag{31}
\end{align}
$$

Sostituendo nella $(30)$ le espressioni della $(31),$ il fattore $x$ si semplifica e rimane l'integrale del reciproco di $u$:

$$
\begin{align}
\int \frac{1}{x(1+\ln x)} \ dx
&= \int \frac{x}{xu} \ du \\[6pt]
&= \int \frac{1}{u} \ du \\[6pt]
&= \ln\lvert u\rvert+c \\[12pt]
&= \ln\lvert 1+\ln x\rvert+c \tag{32}
\end{align}
$$

## Esercizio 10

Risolviamo questo integrale in cui il logaritmo è l'argomento della tangente:

$$
\begin{align}
\int \frac{1}{x}\tan(\ln x) \ dx \tag{33}
\end{align}
$$

Poiché nella $(33),$ $1/x$ è la derivata di $\ln x,$ scegliamo il logaritmo come nuova variabile e ricaviamo $dx$:

$$
\begin{align}
u &= \ln x \\[6pt]
du &= \frac{dx}{x} \\[6pt]
dx &= x \ du \tag{34}
\end{align}
$$

Sostituendo nella $(33)$ le espressioni della $(34),$ resta da integrare la tangente. Nel quoziente tra seno e coseno il numeratore è l'opposto della derivata del denominatore, da cui il segno meno davanti al logaritmo.

$$
\begin{align}
\int \frac{1}{x}\tan(\ln x) \ dx
&= \int \frac{1}{x}\tan u \cdot x \ du \\[6pt]
&= \int \frac{\sin u}{\cos u} \ du \\[6pt]
&= -\ln\lvert\cos u\rvert+c \\[12pt]
&= -\ln\lvert\cos(\ln x)\rvert+c \tag{35}
\end{align}
$$

## Esercizio 11

Risolviamo ora il seguente integrale:

$$
\begin{align}
\int \frac{dx}{x^3+x} \tag{36}
\end{align}
$$

Poiché $x\neq 0,$ possiamo riscrivere la $(36)$ dividendo numeratore e denominatore per $x^3,$ ottenendo:

$$
\begin{align}
\int \frac{dx}{x^3+x}
&= \int \frac{1/x^3}{(x^3+x)/x^3} \ dx \\[6pt]
&= \int \frac{1/x^3}{1+1/x^2} \ dx \tag{37}
\end{align}
$$

Dalla $(37)$ possiamo effettuare la seguente sostituzione e ricavare $dx$:

$$
\begin{align}
u &= \frac{1}{x} \\[6pt]
du &= -\frac{1}{x^2} \ dx \\[6pt]
dx &= -x^2 \ du = -\frac{du}{u^2} \tag{38}
\end{align}
$$

Con la $(38)$ il numeratore diventa $u^3$ e il differenziale introduce il fattore $-1/u^2.$ Dopo la semplificazione, la derivata del denominatore è il doppio di $u,$ da cui il fattore $1/2$ davanti al logaritmo:

$$
\begin{align}
\int \frac{dx}{x^3+x}
&= -\int \frac{u^3}{1+u^2}\frac{du}{u^2} \\[6pt]
&= -\frac{1}{2}\int \frac{2u}{1+u^2} \ du \\[6pt]
&= -\frac{1}{2}\ln(1+u^2)+c \\[6pt]
&= -\frac{1}{2}\ln\left(1+\frac{1}{x^2}\right)+c \tag{39}
\end{align}
$$

## Esercizio 12

Consideriamo ora il seguente integrale:

$$
\begin{align}
\int \frac{dx}{1+\cot x} \tag{40}
\end{align}
$$

Nella $(40)$ esprimiamo la cotangente come rapporto tra coseno e seno e otteniamo:

$$
\begin{align}
\int \frac{dx}{1+\frac{\cos x}{\sin x}}
&= \int \frac{\sin x}{\sin x+\cos x} \ dx \tag{41}
\end{align}
$$

Nella $(41)$ la derivata del denominatore è $\cos x-\sin x.$ Sottraendola al denominatore otteniamo $2\sin x,$ cioè il doppio del numeratore. Possiamo quindi scomporre l'integranda nella forma:

$$
\begin{align}
\frac{\sin x}{\sin x+\cos x}
&= \frac{(\sin x+\cos x)-(\cos x-\sin x)}{2(\sin x+\cos x)} \\[6pt]
&= \frac{1}{2}-\frac{1}{2}\frac{\cos x-\sin x}{\sin x+\cos x} \tag{42}
\end{align}
$$

Per integrare il secondo termine della $(42)$ scegliamo il denominatore come nuova variabile. Dove $\cos x-\sin x\neq 0,$ possiamo anche isolare $dx$:

$$
\begin{align}
u &= \sin x+\cos x \\[12pt]
du &= (\cos x-\sin x) \ dx \\[6pt]
dx &= \frac{du}{\cos x-\sin x} \tag{43}
\end{align}
$$

Il primo termine della $(42)$ è costante, mentre nel secondo il numeratore moltiplicato per $dx$ coincide con $du$ per la $(43).$ Otteniamo così:

$$
\begin{align}
\int \frac{dx}{1+\cot x}
&= \frac{x}{2}-\frac{1}{2}\int \frac{du}{u} \\[6pt]
&= \frac{x}{2}-\frac{1}{2}\ln\lvert\sin x+\cos x\rvert+c \tag{44}
\end{align}
$$

Derivando la $(44)$ si ritrova la $(42)$ su ogni intervallo del dominio iniziale, dove $\sin x\neq 0$ e $\sin x+\cos x\neq 0.$

## Esercizio 13

Risolviamo ora il seguente integrale:

$$
\begin{align}
\int \frac{\sin x\cos x}{1+\sin^2 x} \ dx \tag{45}
\end{align}
$$

La derivata di $\sin^2 x$ è $2\sin x\cos x,$ cioè il doppio del numeratore della $(45).$ Scegliamo quindi il denominatore come nuova variabile:

$$
\begin{align}
u &= 1+\sin^2 x \\[6pt]
du &= 2\sin x\cos x \ dx \\[6pt]
dx &= \frac{du}{2\sin x\cos x} \qquad (\sin x\cos x\neq 0) \tag{46}
\end{align}
$$

Sostituendo nella $(45)$ le espressioni della $(46),$ otteniamo:

$$
\begin{align}
\int \frac{\sin x\cos x}{1+\sin^2 x} \ dx
&= \int \frac{\sin x\cos x}{u}\cdot\frac{du}{2\sin x\cos x} \\[6pt]
&= \frac{1}{2}\int \frac{du}{u} \\[6pt]
&= \frac{1}{2}\ln u+c \\[6pt]
&= \frac{1}{2}\ln(1+\sin^2 x)+c \tag{47}
\end{align}
$$

Nella $(47)$ possiamo omettere il valore assoluto perché $1+\sin^2 x\geq 1.$ Derivando il risultato si ritrova l'integranda anche nei punti in cui $\sin x\cos x=0,$ quindi la primitiva vale su tutto $\mathbb{R}.$

## Esercizio 14

Consideriamo ora il seguente integrale per $-1\lt x\lt 1,$ dove la radice al denominatore è strettamente positiva:

$$
\begin{align}
\int \frac{\sin^{-1}x}{\sqrt{1-x^2}} \ dx \tag{48}
\end{align}
$$

Nella $(48)$ la notazione $\sin^{-1}x$ al numeratore indica l'arcoseno, la funzione inversa del seno ristretto all'intervallo $[-\pi/2,\pi/2].$ Usando la notazione $\arcsin x,$ possiamo riscrivere l'integrale nella forma:

$$
\begin{align}
\int \frac{\arcsin x}{\sqrt{1-x^2}} \ dx \tag{49}
\end{align}
$$

A questo punto, nella $(49)$ possiamo notare che il reciproco della radice è proprio la derivata dell'arcoseno che compare al numeratore, quindi scegliamo l'arcoseno come nuova variabile e ricaviamo $dx$:

$$
\begin{align}
u &= \arcsin x \\[6pt]
du &= \frac{dx}{\sqrt{1-x^2}} \\[6pt]
dx &= \sqrt{1-x^2} \ du \tag{50}
\end{align}
$$

Sostituendo nella $(49)$ le espressioni della $(50),$ la radice si semplifica e resta da integrare $u$:

$$
\begin{align}
\int \frac{\arcsin x}{\sqrt{1-x^2}} \ dx
&= \int \frac{u}{\sqrt{1-x^2}}\sqrt{1-x^2} \ du \\[6pt]
&= \int u \ du \\[6pt]
&= \frac{u^2}{2}+c \\[6pt]
&= \frac{(\arcsin x)^2}{2}+c \tag{51}
\end{align}
$$

## Esercizio 15

Negli esercizi precedenti abbiamo calcolato integrali indefiniti mentre ora vediamo come applicare la sostituzione a un integrale definito, per il quale occorre esprimere anche gli estremi di integrazione nella nuova variabile.

$$
\begin{align}
\int_1^2 x^2(x^3+1)^{10} \ dx \tag{52}
\end{align}
$$

Nella $(52)$ scegliamo come nuova variabile il binomio elevato alla decima potenza, perché la sua derivata è il triplo del fattore $x^2.$ Ricaviamo quindi $dx$:

$$
\begin{align}
u &= x^3+1 \\[6pt]
du &= 3x^2 \ dx \\[6pt]
dx &= \frac{du}{3x^2} \tag{53}
\end{align}
$$

Per la $(53)$ il prodotto $x^2 \ dx$ si riduce a $du/3.$ Applichiamo ora la stessa sostituzione ai due estremi della $(52)$ e otteniamo:

$$
\begin{align}
x=1 &\quad\Longrightarrow\quad u=1^3+1=2 \\[6pt]
x=2 &\quad\Longrightarrow\quad u=2^3+1=9 \tag{54}
\end{align}
$$

Con gli estremi della $(54)$ possiamo calcolare la primitiva direttamente nella variabile $u$ e ottenere:

$$
\begin{align}
\int_1^2 x^2(x^3+1)^{10} \ dx
&= \frac{1}{3}\int_2^9 u^{10} \ du \\[6pt]
&= \left[\frac{u^{11}}{33}\right]_2^9 \\[6pt]
&= \frac{9^{11}-2^{11}}{33} \tag{55}
\end{align}
$$

## Esercizio 16

Nell'esercizio precedente la sostituzione conservava l'ordine degli estremi, ma non sempre questo accade. Vediamo ad esempio come cambia il calcolo quando scegliamo una funzione decrescente nell'intervallo di integrazione:

$$
\begin{align}
\int_1^{\sqrt{2}} x2^{-x^2} \ dx \tag{56}
\end{align}
$$

Nella $(56)$ la derivata dell'esponente è $-2x,$ quindi il differenziale della nuova variabile contiene il fattore $x$ che moltiplica l'esponenziale per cui applichiamo la seguente sostituzione:

$$
\begin{align}
u &= -x^2 \\[6pt]
du &= -2x \ dx \\[6pt]
dx &= -\frac{du}{2x} \tag{57}
\end{align}
$$

Per la $(57)$ il prodotto $x \ dx$ diventa $-du/2,$ mentre agli estremi della $(56)$ otteniamo:

$$
\begin{align}
x=1 &\quad\Longrightarrow\quad u=-1 \\[6pt]
x=\sqrt{2} &\quad\Longrightarrow\quad u=-2 \tag{58}
\end{align}
$$

Il nuovo estremo iniziale è maggiore di quello finale. Possiamo scambiare gli estremi della $(58)$ cambiando segno all'integrale, così da eliminare il segno meno introdotto dalla sostituzione:

$$
\begin{align}
\int_1^{\sqrt{2}} x2^{-x^2} \ dx
&= -\frac{1}{2}\int_{-1}^{-2} 2^u \ du \\[6pt]
  &= \frac{1}{2}\int_{-2}^{-1} 2^u \ du \\[6pt]
  &= \frac{1}{2\ln 2}\left[2^u\right]_{-2}^{-1} \\[6pt]
  &= \frac{1}{2\ln 2}\left(\frac{1}{2}-\frac{1}{4}\right) \\[6pt]
  &= \frac{1}{8\ln 2} \tag{59}
\end{align}
$$

## Esercizio 17

Facciamo un'altro esempio di integrale definito:

$$
\begin{align}
\int_0^{\sqrt{3}} \frac{4x}{\sqrt{x^2+1}} \ dx \tag{60}
\end{align}
$$

A questo punto dovremmo aver compreso il meccanismo che ci consente di effettuare nella $(60)$ le seguenti sostituzioni:

$$
\begin{align}
u &= x^2+1 \\[6pt]
du &= 2x \ dx \\[6pt]
dx &= \frac{du}{2x} \tag{61}
\end{align}
$$

A questo punto dobbiamo determinare i nuovi estremi e per farlo applichiamo la sostituzione anche in $x=0,$ dove il radicando vale $1$ e otteniamo:

$$
\begin{align}
x=0 &\quad\Longrightarrow\quad u=1 \\[6pt]
x=\sqrt{3} &\quad\Longrightarrow\quad u=(\sqrt{3})^2+1=4 \tag{62}
\end{align}
$$

Con i nuovi valori degli estremi ricavati con la $(62)$ possiamo quindi riscrivere l'integrale come:

$$
\begin{align}
\int_0^{\sqrt{3}} \frac{4x}{\sqrt{x^2+1}} \ dx
&= 2\int_1^4 u^{-1/2} \ du \\[6pt]
&= \left[4\sqrt{u}\right]_1^4 \\[6pt]
&= 4(2-1)=4 \tag{63}
\end{align}
$$

## Esercizio 18

Risolviamo ora il seguente integrale definito per sostituzione:

$$
\begin{align}
\int_{\pi/6}^{\pi/4} 2\sin(2x) \ dx \tag{64}
\end{align}
$$

Nella $(64)$ il fattore $2$ è la derivata dell'argomento $2x.$ Poniamo quindi:

$$
\begin{align}
u &= 2x \\[6pt]
du &= 2 \ dx \\[6pt]
dx &= \frac{du}{2} \tag{65}
\end{align}
$$

La sostituzione $(65)$ raddoppia entrambi gli estremi e ne conserva l'ordine:

$$
\begin{align}
x=\frac{\pi}{6} &\quad\Longrightarrow\quad u=\frac{\pi}{3} \\[6pt]
x=\frac{\pi}{4} &\quad\Longrightarrow\quad u=\frac{\pi}{2} \tag{66}
\end{align}
$$

Sostituendo $dx$ nella $(64),$ il fattore $2$ si semplifica e con gli estremi della $(66)$ otteniamo:

$$
\begin{align}
\int_{\pi/6}^{\pi/4} 2\sin(2x) \ dx
&= \int_{\pi/3}^{\pi/2} 2\sin u \frac{du}{2} \\[6pt]
&= \int_{\pi/3}^{\pi/2} \sin u \ du \\[6pt]
&= \left[-\cos u\right]_{\pi/3}^{\pi/2} \\[6pt]
&= -\cos\frac{\pi}{2}+\cos\frac{\pi}{3} \\[6pt]
&= \frac{1}{2} \tag{67}
\end{align}
$$

## Esercizio 19

Consideriamo ora un caso leggermente più complicato:

$$
\begin{align}
\int_0^1 \frac{e^{\sqrt{x}}}{\sqrt{x}} \ dx \tag{68}
\end{align}
$$

L'integrale della $(68)$ è un integrale improprio in $x=0$ in quanto, per $x\to 0^+,$ il numeratore tende a $1$ e il denominatore tende a zero il che fa tendere la funzione integranda a $+\infty.$ Per calcolarlo quindi dobbiamo spezzare gli estremi di integrazioni, integrando in un nuovo intervallo, da $a$ a $1,$ con $0\lt a\lt 1,$ e poi facciamo tendere $a$ a zero da destra calcolando il seguente limite:

$$
\begin{align}
\lim_{a\to 0^+}\int_a^1 \frac{e^{\sqrt{x}}}{\sqrt{x}} \ dx \tag{69}
\end{align}
$$

Applichiamo dunque la seguente sostituzione:

$$
\begin{align}
u &= \sqrt{x} \\[6pt]
du &= \frac{dx}{2\sqrt{x}} \\[6pt]
dx &= 2\sqrt{x} \ du = 2u \ du \tag{70}
\end{align}
$$

A questo punto dobbiamo trasformare gli estremi della $(69)$ applicando la stessa sostituzione della $(70)$ e ottenendo:

$$
\begin{align}
x=a &\quad\Longrightarrow\quad u=\sqrt{a} \\[6pt]
x=1 &\quad\Longrightarrow\quad u=1 \tag{71}
\end{align}
$$

In questo modo otteniamo il seguente integrale, il cui limite è finito e dunque l'integrale improprio della $(68)$, converge:

$$
\begin{align}
 \lim_{a\to 0^+} 2\int_{\sqrt{a}}^1 e^u \ du &= \lim_{a\to 0^+} 2\left(e-e^{\sqrt{a}}\right) \\[6pt]
  &= 2(e-1) \tag{72}
\end{align}
$$


## Esercizio 20

Applichiamo ora il cambio degli estremi al seguente integrale:

$$
\begin{align}
\int_1^e \frac{\ln(\ln x)}{x} \ dx \tag{73}
\end{align}
$$

Quando $x$ tende a $1$ da destra, $\ln x$ tende a zero da destra e $\ln(\ln x)$ tende a $-\infty.$ Per calcolare l'integrale improprio scegliamo un punto $a$ con $1\lt a\lt e,$ integriamo su $[a,e]$ e facciamo tendere $a$ a $1$ da destra:

$$
\begin{align}
\lim_{a\to 1^+}\int_a^e \frac{\ln(\ln x)}{x} \ dx \tag{74}
\end{align}
$$

Scegliamo il logaritmo interno come nuova variabile perché il fattore $1/x$ nella $(74)$ è la derivata di $\ln x.$ Calcoliamo il differenziale e ricaviamo $dx$:

$$
\begin{align}
u &= \ln x \\[6pt]
du &= \frac{dx}{x} \\[6pt]
dx &= x \ du = e^u \ du \tag{75}
\end{align}
$$

Per la $(75)$ gli estremi $a$ ed $e$ diventano rispettivamente $\ln a$ e $1.$ Indichiamo con $b=\ln a$ il nuovo estremo inferiore, che tende a zero da destra. Sostituendo anche $x=e^u$ e $dx=e^u \ du,$ otteniamo:

$$
\begin{align}
\lim_{b\to 0^+}\int_b^1 \frac{\ln u}{e^u}e^u \ du = \lim_{b\to 0^+}\int_b^1 \ln u \ du \tag{76}
\end{align}
$$

Per calcolare la primitiva nella $(76)$ integriamo per parti, derivando $\ln u$ e integrando il fattore $1.$ Si ottiene $u\ln u-u,$ che possiamo valutare ai nuovi estremi:

$$
\begin{align}
\lim_{a\to 1^+}\int_a^e \frac{\ln(\ln x)}{x} \ dx &= \lim_{b\to 0^+}\left[u\ln u-u\right]_b^1 \\[6pt]
  &= \lim_{b\to 0^+}\left(-1-b\ln b+b\right) \\[6pt]
  &= -1 \tag{77}
\end{align}
$$
