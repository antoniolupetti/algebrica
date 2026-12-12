---
title: Completing the Square
source: https://algebrica.org/completing-the-square/
license: CC BY-NC 4.0
tags:
  - completing-the-square
  - discriminant
  - quadratic-equation
  - quadratic-formula
  - vertex-form
---

## Definizione del metodo

Il completamento del quadrato è una tecnica che consente di riscrivere un polinomio di secondo grado in una forma in cui la variabile compare soltanto nel quadrato di un binomio. Per capire cosa significa, consideriamo un polinomio di secondo grado nella sua forma standard, con $a \neq 0:$

$$ \tag{1}
p(x) = ax^2 + bx + c
$$

Il nostro obiettivo è quello di determinare due costanti reali $h$ e $k,$ che dipendono dai coefficienti della $(1),$ in modo che $p(x)$ si possa scrivere nella seguente forma:

$$
p(x) = a(x + h)^2 + k \tag{2}
$$

Vediamo ora come si determinano queste due costanti a partire dai coefficienti della $(1),$ riscrivendo l'espressione come segue:

$$ \tag{3}
p(x) = a\left(x^2 + \frac{b}{a}x\right) + c
$$

Cerchiamo per prima cosa il valore di $h$ per cui lo sviluppo di $(x+h)^2$ ha gli stessi termini in $x^2$ e in $x$ dell'espressione tra parentesi nella $(3).$ Sviluppando il quadrato otteniamo:

$$ \tag{4}
(x+h)^2 = x^2 + 2hx + h^2
$$

A questo punto vogliamo che, aggiungendo $h^2$ all'espressione tra parentesi nella $(3),$ si ottenga il quadrato della $(4):$

$$
x^2 + \frac{b}{a}x + h^2 = (x+h)^2
$$

Per trovare $h,$ sostituiamo a destra lo sviluppo della $(4)$ e sottraiamo $x^2+h^2$ da entrambi i membri, ottenendo:

$$
\begin{align}
x^2 + \frac{b}{a}x + h^2 &= x^2 + 2hx + h^2 \\[6pt]
\frac{b}{a}x &= 2hx
\end{align}
$$

I due membri devono essere uguali per ogni $x,$ quindi il fattore che moltiplica $x$ deve essere lo stesso da entrambe le parti, per cui si ottiene:

$$ \tag{5}
\begin{align}
2h &= \frac{b}{a} \\[6pt]
h &= \frac{b}{2a}
\end{align}
$$

Per completare il quadrato aggiungiamo e sottraiamo $h^2$ ottenendo:

$$ \tag{6}
\begin{align}
p(x) &= a\left(x^2 + \frac{b}{a}x + h^2 - h^2\right) + c \\[6pt]
     &= a\left[x^2 + \frac{b}{a}x + \left(\frac{b}{2a}\right)^2 - \left(\frac{b}{2a}\right)^2\right] + c
\end{align}
$$

I primi tre termini tra parentesi nella $(6)$ formano il quadrato di un binomio:

$$
x^2+\frac{b}{a}x+\left(\frac{b}{2a}\right)^2
= \left(x+\frac{b}{2a}\right)^2 \tag{7}
$$

Sostituendo la $(7)$ nella $(6)$ otteniamo:

$$
\begin{align}
p(x) &= a\left[\left(x+\frac{b}{2a}\right)^2-\frac{b^2}{4a^2}\right]+c \\[6pt]
     &= a\left(x+\frac{b}{2a}\right)^2+c-\frac{b^2}{4a}
\end{align}
$$

Confrontando l'ultima espressione con $a(x+h)^2+k$ della $(2),$ otteniamo i valori delle due costanti:

$$\tag{8}
\begin{align}
h &= \frac{b}{2a} \\[6pt]
k &= c-\frac{b^2}{4a}
\end{align}
$$

Con i valori di $h$ e $k$ della $(8)$ abbiamo riscritto il polinomio della $(1)$ nella forma $(2)$ completando così il quadrato. Per rendere il concetto più chiaro, mostriamo qual è l'interpretazione geometrica dietro questo metodo, considerando il seguente polinomio espresso nella forma $(1):$

$$ \tag{9}
x^2 + 6x + 9
$$

Ogni termine della $(9)$ è l'area di una regione geometrica contenuta all'interno di un unico quadrato. Nella figura, $x^2$ corrisponde al quadrato di lato $x,$ $6x$ è la somma delle aree dei due rettangoli (quello in basso e quello a destra), ciascuno di dimensioni $x \times 3,$ e $9$ è l'area dell'ultimo quadrato in basso che ha lato $3.$

![IMG. 1](../svg/completing-the-square-1.svg)


In questo modo abbiamo ottenuto un quadrato più grande di lato $x + 3$ che spiega la seguente identità, dove nel membro di destra è riportata la formula dell'area del quadrato (lato per lato):

$$ \tag{10}
x^2 + 6x + 9 = (x + 3)^2
$$

Nella figura $x$ rappresenta una lunghezza positiva. Sviluppando il quadrato si verifica che la $(10)$ vale per ogni $x$ reale. Possiamo quindi usarla per risolvere l'equazione $x^2+6x+9=0:$

$$
\begin{align}
(x+3)^2 &= 0 \\[6pt]
x+3 &= 0 \\[6pt]
x &= -3 \tag{11}
\end{align}
$$
- - -

Vediamo ora come dalla $(2)$ è possibile ricavare il vertice della parabola espressa dal polinomio di secondo grado della $(1),$ considerando che $p$ raggiunge il suo minimo o il suo massimo (a seconda dell'orientamento del grafico che è determinato dal segno di $a$) quando il quadrato $(x+h)^2$ si annulla. Questo accade quando $x=-h,$ e sostituendo questo valore nella $(2)$ si ottiene $p(-h)=k.$ Il vertice ha quindi coordinate $(-h,k).$ Sempre la $(2)$ permette di stabilire dove la parabola incontra l'asse $x$ e quindi di determinarne le radici, ponendo $p(x)=0$ e ricavando:

$$
\begin{align}
a(x+h)^2+k &= 0 \\[6pt]
(x+h)^2 &= -\frac{k}{a} \tag{12}
\end{align}
$$

La $(12)$ ammette soluzioni reali solo se $-k/a\ge 0$ e in tal caso le ascisse dei punti di intersezione con l'asse $x$ sono date da:

$$x=-h\pm\sqrt{-k/a} \tag{13}$$

Abbiamo quindi espresso il vertice e le eventuali radici reali in funzione di $h$ e $k.$

## Deduzione della formula risolutiva delle equazioni di secondo grado

Per ricavare la formula risolutiva delle equazioni di secondo grado poniamo $p(x)=0$ nella $(1),$ dividiamo entrambi i membri per $a$ e portiamo il termine costante al secondo membro:

$$ \tag{14}
x^2 + \frac{b}{a}x = -\frac{c}{a}
$$

Aggiungendo $\left(\dfrac{b}{2a}\right)^{2}$ a entrambi i membri si completa il quadrato al primo membro:

$$\tag{15}
x^2 + \frac{b}{a}x + \left(\frac{b}{2a}\right)^{2} = \left(\frac{b}{2a}\right)^{2} - \frac{c}{a}
$$

Nella $(15)$ riscriviamo il primo membro come un quadrato e riduciamo il secondo al denominatore comune $4a^2.$ Moltiplicando poi entrambi i membri per $4a^2$ otteniamo:

$$ \tag{16}
\begin{align}
\left(x+\frac{b}{2a}\right)^2 &= \frac{b^2-4ac}{4a^2} \\[6pt]
(2ax+b)^2 &= b^2-4ac
\end{align}
$$

Dalla $(16)$ ricaviamo $x$ e troviamo le radici:

$$
\begin{align}
2ax+b &= \pm\sqrt{b^2-4ac} \\[6pt]
x &= \frac{-b\pm\sqrt{b^2-4ac}}{2a}
\end{align}
$$

Vediamo un'applicazione pratica del metodo tenendo conto della seguente equazione:

$$ \tag{17}
3x^2 - 4x - 1 = 0
$$

Per completare il quadrato nella $(17),$ portiamo il termine costante al secondo membro e dividiamo per $3$ in modo che il coefficiente di $x^2$ sia $1:$

$$
\begin{align}
3x^2-4x &= 1 \\[6pt]
x^2-\frac{4}{3}x &= \frac{1}{3}
\end{align}
$$

Il coefficiente di $x$ è ora $-4/3$ e la sua metà è $-2/3.$ Quindi, per ottenere il quadrato di $x-2/3$ aggiungiamo $(-2/3)^2$ a entrambi i membri e otteniamo:

$$
\begin{align}
x^2-\frac{4}{3}x+\frac{4}{9} &= \frac{1}{3}+\frac{4}{9} \\[6pt]
\left(x-\frac{2}{3}\right)^2 &= \frac{7}{9} \tag{18}
\end{align}
$$

Poiché il secondo membro della $(18)$ è positivo, estraendo la radice quadrata e tenendo conto di entrambi i segni ricaviamo le due soluzioni reali della $(17):$

$$
\begin{align}
x-\frac{2}{3} &= \pm\frac{\sqrt{7}}{3} \\[6pt]
x_{1,2} &= \frac{2\pm\sqrt{7}}{3}
\end{align}
$$