---
title: The Synthetic Division Method
source: https://algebrica.org/synthetic-division/
license: CC BY-NC 4.0
tags:
  - factoring
  - factor-theorem
  - polynomial
  - rational-root-theorem
  - remainder-theorem
  - ruffinis-rule
  - synthetic-division
---
## Introduzione

La divisione sintetica, o regola di Ruffini, è un metodo molto utile per scomporre polinomi e semplificare la risoluzione di equazioni di grado superiore al secondo, soprattutto quando non si possono ricondurre direttamente a equazioni di secondo grado, monomi o trinomi in forma canonica. Il metodo permette di calcolare il quoziente $Q(x)$ e il resto $R$ della divisione di un polinomio $P(x)$ di grado $n \geq 1$ per un binomio della forma $x - r.$ Per il teorema del resto si ha:

$$ \tag{1}
\begin{align}
P(x) &= (x - r)Q(x) + R \\[6pt]
R &= P(r)
\end{align}
$$

Se $r$ è una radice di $P(x),$ allora il binomio $x - r$ è un fattore di $P(x)$ e possiamo scrivere:

$$ \tag{2}
P(x) = (x - r) Q(x)
$$

Nella $(2),$ $Q(x)$ è un polinomio di grado $n - 1$ e per trovare le altre soluzioni di $P(x) = 0$ diverse da $r$ basta risolvere l'equazione $Q(x) = 0.$ Per ottenere la scomposizione $(2)$ dobbiamo però prima individuare una radice $r$ di $P(x)$ e, quando i coefficienti sono interi, possiamo usare il teorema delle radici razionali per stabilire quali frazioni scegliere. Per iniziare scriviamo $P(x)$ nella forma seguente, con $a_n \neq 0$:

$$
P(x) = a_nx^n + a_{n-1}x^{n-1} + \dotsb + a_1x + a_0 \tag{3}
$$

Se $a_0 = 0,$ abbiamo già una radice, $r = 0$ mentre se $a_0 \neq 0,$ ogni radice razionale del polinomio $(3),$ scritta come frazione ridotta ai minimi termini, soddisfa le seguenti condizioni:

$$
r = \frac{p}{q}, \quad p \mid a_0, \quad q \mid a_n \tag{4}
$$

Ricordiamo che in generale, per due interi $p$ e $a$ con $p \neq 0,$ la notazione $p \mid a$ si legge $p$ divide $a$ e significa che $a$ è un multiplo intero di $p.$ Nella $(4)$ scegliamo quindi il numeratore $p$ tra i divisori positivi e negativi del termine noto $a_0$ e il denominatore $q$ tra i divisori positivi del coefficiente direttivo $a_n.$ Tra le frazioni così ottenute con $p$ e $q$ coprimi, le radici razionali sono quelle per cui si ha:

$$P(p/q) = 0 \tag{5}$$

Per illustrare come funziona il metodo nella pratica consideriamo un caso reale, cercando un divisore del seguente polinomio:

$$
P(x) = x^3 - 6x^2 + 11x - 6 \tag{6}
$$

Per prima cosa cerchiamo una sua radice razionale che, per il teorema delle radici razionali, deve essere della forma $r=p/q$ come richiesto dalla $(4)$, dove $p$ divide il termine noto $a_0 = -6$ e $q$ divide il coefficiente direttivo $a_3 = 1$. Poiché gli unici divisori di $1$ sono $\pm 1$, l'insieme dei possibili candidati a radici è dato da:

$$
r \in \{\, \pm 1,\ \pm 2,\ \pm 3,\ \pm 6 \,\}
$$

Per stabilire quale candidato è effettivamente una radice, sostituiamo ciascun valore in $P(x)$ e vediamo quando l'equazione è soddisfatta. Provando $x = 1$ si ottiene che $1$ è una radice:

$$ \tag{7}
\begin{align}
P(1) &= 1^3 - 6 \cdot 1^2 + 11 \cdot 1 - 6 \\[6pt]
     &= 1 - 6 + 11 - 6 \\[6pt]
     &= 0
\end{align}
$$

Abbiamo trovato quindi il fattore $(x-r)$ della $(2)$ e possiamo quindi applicare il metodo per dividere $P(x)$ per $(x - 1)$. Cominciamo a impostare lo schema scrivendo nella riga superiore i coefficienti di $P(x)$ in ordine di grado decrescente. Se dovesse mancare un coefficiente di un certo grado, al suo posto dovremmo scrivere $0$. Sotto, a sinistra scriviamo invece il valore della radice, trovata nella $(7)$ che è $1$. Lasciamo per ora vuota la riga inferiore:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &    &    &    \\[4pt]
\hline
  &   &    &    &
\end{array}
$$

A questo punto riportiamo il coefficiente direttivo senza modificarlo, come primo valore della riga inferiore:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &    &    &    \\[4pt]
\hline
  & 1 &    &    &
\end{array}
$$

Moltiplichiamo poi la radice $1$ per il valore appena scritto nella riga inferiore, ovvero $1$ e riportiamo il prodotto nella riga centrale, in corrispondenza del coefficiente successivo:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 &    &    \\[4pt]
\hline
  & 1 &    &    &
\end{array}
$$

Sommiamo ora il coefficiente della riga superiore e il prodotto della riga centrale $(-6 + 1)$ e scriviamo il risultato $-5$ nella riga in basso:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 &    &    \\[4pt]
\hline
  & 1 & -5 &    &
\end{array}
$$

Moltiplichiamo di nuovo la radice a sinistra $1$ per il nuovo valore della riga inferiore $-5$ e riportiamo il prodotto in corrispondenza del coefficiente successivo:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 & -5 &    \\[4pt]
\hline
  & 1 & -5 &    &
\end{array}
$$

Ripetiamo la somma vista prima, sommando il coefficiente $11$ e il prodotto $-5$ ottenuto nel precedente passaggio e scriviamo il risultato nella riga inferiore:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 & -5 &    \\[4pt]
\hline
  & 1 & -5 &  6 &
\end{array}
$$

Ripetiamo la moltiplicazione per l'ultima colonna tra la radice $1$ e il risultato della somma $6$ e scriviamo il risultato sotto il coefficiente $-6$:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 & -5 &  6 \\[4pt]
\hline
  & 1 & -5 &  6 &
\end{array}
$$

Infine sommiamo l'ultimo coefficiente e il prodotto appena ottenuto per ricavare l'ultimo valore della riga inferiore che è il resto della divisione:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 & -5 &  6 \\[4pt]
\hline
  & 1 & -5 &  6 &  0
\end{array}
$$

In questo caso il resto vale zero e ciò conferma che $x = 1$ è una radice di $P(x)$ e che $(x - 1)$ è un fattore del polinomio. I primi tre valori ottenuti nell'ultima riga sono invece i coefficienti del quoziente $Q(x)$, quindi possiamo riscrivere la $(6)$ nella forma $(2)$ nel seguente modo:

$$
P(x) = (x - 1)(x^2 - 5x + 6)
$$

L'equazione $P(x) = 0$ è ora più semplice da risolvere. Nel primo fattore sappiamo che la radice è $1$, mentre per il secondo fattore basta scomporlo nel prodotto di due binomi usando le tecniche elementari di scomposizione: 
$$
x^2 - 5x + 6 = (x - 2)(x - 3)
$$

Quindi le radici di $P(x)$ sono $1$, $2$ e $3$. Attenzione perché non sempre il resto nell'ultimo passaggio del metodo è zero. Se il resto è diverso da zero, la radice candidata non è una radice effettiva del polinomio e quindi occorre ripetere il procedimento con un altro candidato tra quelli forniti dal teorema delle radici razionali. Se nessuno dei candidati annulla il polinomio, non ci sono radici razionali.

- - -

In generale il metodo della divisione sintetica è molto utile perché consiste in una successione di operazioni che richiede una moltiplicazione e un'addizione per ogni coefficiente dopo il primo. La sua complessità in termini di operazioni aritmetiche è quindi lineare, $O(n),$ dove $n$ è il grado del polinomio. Il costo cresce in proporzione al numero dei coefficienti, quindi la divisione per $x - r$ risulta abbastanza efficiente anche per polinomi di grado elevato.

Se confrontiamo il metodo con la divisione in colonna tra polinomi ci accorgiamo che anche quest'ultima ha complessità lineare quando il divisore è di primo grado.

## Esempi

Vediamo ora alcuni esempi, in cui è mostrata per brevità la tabella al completo senza l'elenco dei singoli passaggi. Iniziamo dividendo il polinomio $P(x)$ per il polinomio $D(x)$:

$$ \tag{8}
\begin{align}
P(x) &= 3x^3 + 9x^2 - x - 14 \\[6pt]
D(x) &= x + 2
\end{align}
$$

Risolvendo $x + 2 = 0$ otteniamo $x = -2,$ la radice del divisore. Con questo valore completiamo il seguente schema:

$$
\begin{array}{c|cccc}
   & 3 &  9 & -1 & -14 \\[4pt]
-2 &   & -6 & -6 &  14 \\[4pt]
\hline
   & 3 &  3 & -7 &   0
\end{array}
$$

Cerchiamo ora le radici razionali del seguente polinomio:

$$
P(x) = x^3 - 4x^2 + 5x - 2 \tag{9}
$$

Poiché il coefficiente direttivo è $1,$ per il teorema delle radici razionali i candidati sono i divisori del termine noto $-2,$ ossia $\pm 1$ e $\pm 2.$ Proviamo prima con $r = -1$ e dividiamo il polinomio della $(9)$ per $x + 1$ ottenendo:

$$
\begin{array}{c|cccc}
   & 1 & -4 &  5 &  -2 \\[4pt]
-1 &   & -1 &  5 & -10 \\[4pt]
\hline
   & 1 & -5 & 10 & -12
\end{array}
$$

Il resto è $-12,$ quindi $-1$ non è una radice di $P(x).$ Proviamo allora con $r = 1$ e dividiamo lo stesso polinomio per $x - 1$:

$$
\begin{array}{c|cccc}
  & 1 & -4 &  5 & -2 \\[4pt]
1 &   &  1 & -3 &  2 \\[4pt]
\hline
  & 1 & -3 &  2 &  0
\end{array}
$$

Questa volta il resto è nullo, quindi $1$ è una radice di $P(x).$ Scomponendo il quoziente $x^2 - 3x + 2$ possiamo riscrivere il polinomio $(9)$ nella forma:

$$
\begin{align}
P(x) &= (x - 1)(x^2 - 3x + 2) \\[6pt]
     &= (x - 1)^2(x - 2)
\end{align}
$$

Il polinomio ha quindi una radice doppia in $x = 1$ e una radice semplice in $x = 2.$
