---
title: Telescoping Series
source: https://algebrica.org/telescoping-series/
license: CC BY-NC 4.0
tags:
  - partial-fractions
  - partial-sums
  - series
  - telescoping-series
---
## Definizione

Consideriamo una serie nella seguente forma:

$$\sum_{k=1}^{\infty} a_k \tag{1}$$ 
La $(1)$ si dice serie telescopica se il suo termine generale si può scrivere come differenza tra due termini consecutivi di una successione ausiliaria $\{b_k\}$ secondo la seguente relazione:

$$
a_k = b_k - b_{k+1} \tag{2}
$$

Per esempio, la seguente serie è telescopica:

$$\sum_{k=1}^{\infty} 2^{-k}$$

Infatti, ponendo $b_k = 2^{1-k},$ il suo termine generale si scrive nella forma $(2):$

$$
\frac{1}{2^k} = \frac{1}{2^{k-1}} - \frac{1}{2^k} = b_k - b_{k+1}
$$

Consideriamo ora la somma parziale $S_n$ costruita a partire dalla $(2):$

$$S_n = \sum_{k=1}^{n} (b_k - b_{k+1}) \tag{3}$$

Nella $(3)$ ogni termine da $b_2$ a $b_n$ compare con segno negativo in un addendo e con segno positivo in quello successivo e quindi questi termini si cancellano a due a due. Dalla $(3)$ quindi si ottiene:

$$ \tag{4}
\begin{align}
S_n &= (b_1 - b_2) + (b_2 - b_3) + \dots + (b_n - b_{n+1}) \notag \\[6pt]
    &= b_1 - b_{n+1}
\end{align}
$$

Poiché $b_1$ è costante, dalla $(4)$ segue che le somme parziali hanno limite finito se e solo se la successione $\{b_n\}$ converge. Se indichiamo con $L$ il suo limite, possiamo ottenere la somma della serie che è data da:

$$
\begin{align}
\sum_{k=1}^{\infty} (b_k - b_{k+1}) &= \lim_{n \to \infty} S_n \notag \\[6pt]
&= \lim_{n \to \infty} (b_1 - b_{n+1}) = b_1 - L \tag{5}
\end{align}
$$

La cancellazione dei termini intermedi vale per ogni somma parziale, anche quando la serie diverge.

Consideriamo, per esempio, la somma parziale dei primi $99$ termini della serie di Mengoli:

$$\sum_{k=1}^{\infty} \frac{1}{k(k+1)} \tag{6}$$

Possiamo scrivere la sua somma parziale nel seguente modo:

$$
S_{99} = \frac{1}{1 \cdot 2} + \frac{1}{2 \cdot 3} + \dots + \frac{1}{99 \cdot 100}
$$

Per scrivere il termine generale nella forma $(2),$ osserviamo che i fattori del denominatore di ogni addendo differiscono di un'unità. Quindi possiamo sostituire il numeratore $1$ con $(k+1)-k$ e separare in questo modo le due frazioni:

$$
\begin{align}
\frac{1}{k(k+1)} &= \frac{(k+1)-k}{k(k+1)} \notag \\[6pt]
&= \frac{1}{k} - \frac{1}{k+1} \tag{7}
\end{align}
$$

Dalla $(7)$ si riconosce che $b_k = 1/k,$ perciò la $(4)$ dà $S_n = 1 - 1/(n+1).$ Per i primi $99$ termini si ottiene:

$$
S_{99} = 1 - \frac{1}{100} = \frac{99}{100} \tag{8}
$$

Poiché $1/(n+1)$ tende a zero per $n \to \infty,$ passando al limite nelle somme parziali si ottiene la somma della serie $(6)$ che converge a $1$:

$$
\begin{align}
\sum_{k=1}^{\infty} \frac{1}{k(k+1)} &= \lim_{n \to \infty} S_n \notag \\[6pt]
&= \lim_{n \to \infty} \left(1 - \frac{1}{n+1}\right) = 1 \tag{9}
\end{align}
$$

La convergenza della serie di Mengoli $(6)$ permette di applicare il criterio del confronto. Immaginiamo che per ogni $k$ sufficientemente grande valga la seguente catena di disuguaglianze:

$$0 \leq a_k \leq \frac{1}{k(k+1)}$$

Per il criterio del confronto, anche la serie $\sum_{k=1}^{\infty} a_k$ converge.

## Termini con indici a distanza fissa

Nella $(6)$ abbiamo visto che la scomposizione $(7)$ genera una differenza tra termini contigui di indice $k$ e $k+1.$ Più in generale, fissato un intero $p \geq 1,$ consideriamo il caso in cui gli indici differiscono di una distanza fissa di $p$ unità. In termini formali possiamo riscrivere la $(2)$ nel seguente modo:

$$
a_k = b_k - b_{k+p} \tag{10}
$$

Nella somma dei primi $n$ termini della $(10),$ il termine $b_{k+p}$ compare con segno negativo nell'addendo di indice $k$ e con segno positivo in quello di indice $k+p,$ quando $k+p \leq n.$ Quando $n \geq p,$ dopo le cancellazioni rimangono i primi $p$ termini con segno positivo e gli ultimi $p$ con segno negativo, per cui la somma parziale diventa:

$$
\begin{align}
S_n &= \sum_{j=1}^{n} b_j - \sum_{j=p+1}^{n+p} b_j \notag \\[6pt]
    &= \sum_{j=1}^{p} b_j - \sum_{j=1}^{p} b_{n+j} \tag{11}
\end{align}
$$

Poiché la prima somma nella $(11)$ è costante, la serie converge se e solo se la seconda somma ha limite finito. In particolare, se $b_n \to L,$ ciascuno dei suoi $p$ termini tende a $L$ e si ottiene:

$$
\sum_{k=1}^{\infty} (b_k - b_{k+p}) = \sum_{j=1}^{p} b_j - pL \tag{12}
$$

Per esempio, se sostituiamo $k+1$ con $k+2$ nel denominatore della $(6)$, i due fattori differiscono di due unità e, poiché $(k+2)-k=2,$ la scomposizione in fratti semplici diventa:

$$
\frac{1}{k(k+2)} = \frac{1}{2}\left(\frac{1}{k} - \frac{1}{k+2}\right) \tag{13}
$$

Raccogliendo il fattore $1/2$ della $(13),$ possiamo applicare la $(12)$ con $p=2$ e $b_k=1/k$ e notare che, poiché $b_k \to 0,$ alla somma contribuiscono soltanto $b_1$ e $b_2,$ per cui otteniamo:

$$
\begin{align}
\sum_{k=1}^{\infty} \frac{1}{k(k+2)} &= \frac{1}{2}(b_1+b_2) \notag \\[6pt]
&= \frac{1}{2}\left(1+\frac{1}{2}\right) = \frac{3}{4} \tag{14}
\end{align}
$$

- - -

Vediamo ora come calcolare una somma parziale quando nel termine generale c'è un fattoriale. Consideriamo ad esempio la seguente somma:

$$
S_n = \sum_{k=1}^{n} (k^2+1)k!
$$

Come nella $(13),$ cerchiamo di esprimere ogni addendo come differenza e in questo caso usiamo la seguente relazione tra due fattoriali consecutivi:

$$
(k+1)k! = (k+1)!
$$

Per far comparire il prodotto al primo membro, riscriviamo il coefficiente di $k!$ nel modo seguente:

$$
\begin{align}
(k^2+1)k! &= \bigl[k(k+1)-(k-1)\bigr]k! \notag \\[6pt]
&= k(k+1)!-(k-1)k! \tag{15}
\end{align}
$$

Ponendo $c_k=(k-1)k!,$ la differenza nella $(15)$ diventa $c_{k+1}-c_k.$ A questo punto, sommando da $1$ a $n,$ i termini intermedi si cancellano e, poiché $c_1=0,$ si ottiene:

$$
\begin{align}
S_n &= \sum_{k=1}^{n}(c_{k+1}-c_k) \notag \\[6pt]
&= c_{n+1}-c_1 = n(n+1)! \tag{16}
\end{align}
$$

Dalla $(16)$ segue che $S_n \to +\infty$ per $n \to \infty,$ quindi la serie diverge.

## Prodotti telescopici

Come abbiamo visto sopra, nella somma $(16)$ i termini intermedi si cancellano perché compaiono con i segni opposti. Un'analoga semplificazione si può ottenere se al posto della somma consideriamo una produttoria quando gli stessi fattori compaiono al numeratore e al denominatore. Ad esempio, calcoliamo, per $N \geq 2,$ il prodotto parziale dato dalla seguente espressione:

$$
P_N = \prod_{k=2}^{N} \frac{k^2}{k^2-1} \tag{17}
$$

Scomponendo la differenza di quadrati al denominatore della $(17),$ possiamo separare ciascun fattore in due rapporti:

$$
\frac{k^2}{k^2-1} = \frac{k}{k-1} \cdot \frac{k}{k+1} \tag{18}
$$

Raggruppando i rapporti della $(18)$ in due prodotti, otteniamo che nel primo ogni numeratore si semplifica con il denominatore successivo, mentre nel secondo ogni denominatore si semplifica con il numeratore successivo:

$$
\begin{align}
\prod_{k=2}^{N} \frac{k}{k-1}
&= \frac{2}{1} \cdot \frac{3}{2} \cdots \frac{N}{N-1} = N \notag \\[6pt]
\prod_{k=2}^{N} \frac{k}{k+1}
&= \frac{2}{3} \cdot \frac{3}{4} \cdots \frac{N}{N+1} = \frac{2}{N+1} \tag{19}
\end{align}
$$

Moltiplicando i risultati della $(19)$ si ottiene $P_N = 2N/(N+1)$ e dal limite dei prodotti parziali otteniamo quindi il valore del prodotto infinito:

$$
\prod_{k=2}^{\infty} \frac{k^2}{k^2-1} = \lim_{N \to \infty} \frac{2N}{N+1} = 2 \tag{20}
$$
