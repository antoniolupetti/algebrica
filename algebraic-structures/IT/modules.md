---
title: Modules
source: https://algebrica.org/modules/
license: CC BY-NC 4.0
tags:
  - abelian-group
  - algebraic-structures
  - basis
  - cyclic-module
  - free-module
  - linear-independence
  - module
  - ring
  - submodule
---

## Definizione

Un modulo su un anello $R$ è un gruppo abeliano $(M,+)$ dotato di una moltiplicazione per scalari a valori in $M,$ distributiva rispetto alle addizioni di $R$ e di $M$ e compatibile con il prodotto in $R.$ Supponiamo che $R$ abbia $1$ come elemento unitario della moltiplicazione e indichiamo il prodotto dello scalare $r$ per l'elemento $v$ come:

$$rv \tag{1}$$

Si dice che $M$ è un modulo sinistro unitario su $R$ se, per ogni $r,s \in R$ e ogni $u,v \in M,$ valgono i seguenti assiomi:

$$
\begin{align}
r(u+v) &= ru+rv \tag{2}\\[6pt]
(r+s)v &= rv+sv \tag{3}\\[6pt]
(rs)v &= r(sv) \tag{4}\\[6pt]
1v &= v \tag{5}
\end{align}
$$

Analogamente alla $(1),$ in un modulo destro lo scalare agisce a destra, per cui il prodotto di un elemento $v \in M$ per uno scalare $r \in R$ si scrive:

$$vr \tag{6}$$

Se $R$ è commutativo, possiamo ricavare la moltiplicazione a destra da quella a sinistra ponendo $vr=rv.$ Per verificarlo, applichiamo la $(4)$ per scrivere $s(rv)=(sr)v$ e poi sostituiamo $sr$ con $rs,$ poiché $R$ è commutativo, ottenendo:

$$
\begin{align}
(vr)s &= s(rv) \notag\\[6pt]
      &= (sr)v \notag\\[6pt]
      &= (rs)v = v(rs) \notag
\end{align}
$$

In questo caso possiamo parlare di $R$-modulo, mentre su un anello non commutativo occorre sempre distinguere tra moduli sinistri e destri. Torniamo ora al modulo sinistro e indichiamo con $0_R$ lo zero dell'anello e con $0_M$ quello del modulo. Per calcolare $0_Rv$ e $r0_M,$ scriviamo ciascuno zero come somma di due zeri e applichiamo rispettivamente la $(3)$ e la $(2),$ ottenendo le seguenti identità:

$$
\begin{align}
0_Rv &= (0_R+0_R)v = 0_Rv+0_Rv \notag\\[6pt]
r0_M &= r(0_M+0_M) = r0_M+r0_M \tag{7}
\end{align}
$$

Sottraendo da entrambi i membri della $(7)$ il termine a sinistra di ciascuna uguaglianza, si ricava:

$$0_Rv=r0_M=0_M \tag{8}$$

Inoltre, dalla $(3)$ segue che:

$$rv+(-r)v=(r-r)v=0_M \tag{9}$$

Per la $(9),$ $(-r)v$ è l'opposto di $rv,$ ossia $(-r)v=-(rv).$ Ponendo $r=1$ e usando la $(5)$ si ottiene $(-1)v=-v.$ Quando gli scalari formano un campo, gli assiomi $(2)$–$(5)$ sono quelli di uno spazio vettoriale.

- - -

Facciamo ora qualche esempio di modulo, partendo dal considerare l'insieme $R^n$ delle $n$-uple di elementi di un anello $R$ con unità e con $n \geq 1.$ La somma e la moltiplicazione per uno scalare si definiscono componente per componente mediante le seguenti identità:

$$
\begin{align}
(a_1,\ldots,a_n)+(b_1,\ldots,b_n) &= (a_1+b_1,\ldots,a_n+b_n) \notag\\[6pt]
r(a_1,\ldots,a_n) &= (ra_1,\ldots,ra_n) \tag{10}
\end{align}
$$

Con le operazioni della $(10),$ gli assiomi $(2),$ $(3),$ $(4)$ e $(5)$ valgono in ogni componente per le proprietà dell'anello $R,$ e quindi $R^n$ è un $R$-modulo sinistro unitario. Per $n=1,$ identificando la tupla $(a)$ con il suo unico elemento $a,$ la $(10)$ si riduce al prodotto $ra$ dell'anello. In questo modo $R$ è un modulo sinistro su sé stesso. Nell'esempio appena visto gli scalari agivano mediante il prodotto dell'anello. Se prendiamo come scalari gli interi, basta l'addizione di un gruppo abeliano $(A,+)$ per definire il prodotto $na.$ Infatti, per $n \geq 1$ e $a \in A,$ scriviamo $n$ come somma di unità, applichiamo la distributività $(3)$ e usiamo la $(5),$ secondo cui $1a=a:$

$$
\begin{align}
na &= (\underbrace{1+\cdots+1}_{n \text{ addendi}})a \notag\\[6pt]
   &= \underbrace{a+\cdots+a}_{n \text{ addendi}} \tag{11}
\end{align}
$$

Estendiamo ora la $(11)$ a tutti gli interi ponendo, come richiedono la $(8)$ e la $(9),$ le seguenti identità:

$$
\begin{align}
0a &= 0_A \notag\\[6pt]
(-n)a &= -(na) \notag
\end{align}
$$

Le proprietà distributive $(2)$ e $(3)$ seguono dalla possibilità di riordinare e raggruppare gli addendi in $A.$ Per la $(11),$ se $m,n$ sono positivi, sommare $m$ volte il termine $na$ equivale a sommare $mn$ volte il termine $a,$ perciò possiamo scrivere:

$$m(na)=(mn)a \tag{12}$$

Le regole per lo zero e per l'opposto estendono la $(12)$ a tutti gli interi. I multipli interi così definiti soddisfano dunque gli assiomi e rendono $A$ un $\mathbb{Z}$-modulo unitario. Questa struttura è unica perché, fissata l'addizione di $A,$ la $(11)$ determina tutti i multipli positivi e le regole per lo zero e per l'opposto determinano i restanti.

## Sottomoduli e generatori

Definiamo ora cos'è un sottomodulo di $M,$ ovvero un sottogruppo additivo $N$ di $M$ chiuso rispetto alla moltiplicazione per gli scalari di $R.$ Per dimostrare che un generico sottoinsieme non vuoto $N \subseteq M$ è un sottomodulo, devono essere soddisfatte le seguenti condizioni necessarie e sufficienti per cui, per ogni $u,v \in N$ e ogni $r \in R,$ deve valere:

$$
\begin{align}
u-v &\in N \notag\\[6pt]
rv &\in N \tag{13}
\end{align}
$$

Poiché $N$ è non vuoto, la prima condizione della $(13)$ basta a dimostrare che è un sottogruppo additivo di $M,$ mentre la seconda garantisce che, moltiplicando un elemento di $N$ per uno scalare, si ottenga ancora un elemento di $N.$

Facciamo un esempio verificando che gli interi pari sono un sottomodulo di $\mathbb{Z},$ e per dimostrarlo applichiamo il criterio $(13)$ a due generici elementi $2a,2b$ e a uno scalare $r \in \mathbb{Z},$ per cui scriviamo:

$$
\begin{align}
2a-2b &= 2(a-b) \notag\\[6pt]
r(2a) &= 2(ra) \tag{14}
\end{align}
$$

La $(14)$ mostra che sia la differenza sia il prodotto sono pari, quindi per il criterio $(13)$ l'insieme $2\mathbb{Z}$ è un sottomodulo di $\mathbb{Z}.$ Un elemento $v \in N$ genera da solo un $R$-modulo $N$ se ogni elemento di $N$ si può scrivere nella forma $rv$ per qualche scalare $r \in R.$ Nell'esempio precedente $2$ è un generatore di $2\mathbb{Z},$ perché ogni intero pari è un multiplo intero di $2.$

Più in generale, dato un sottoinsieme $S \subseteq M,$ il sottomodulo generato da $S$ è il più piccolo sottomodulo di $M$ che contiene $S.$ Ogni sottomodulo contenente $S$ deve infatti contenere tutte le combinazioni lineari finite dei suoi elementi. L'insieme di queste combinazioni contiene $0_M$ ed è chiuso rispetto alla differenza e alla moltiplicazione per scalari, perciò è un sottomodulo per il criterio $(13)$ e contiene $S,$ perché $s=1s$ per ogni $s \in S.$ Se il sottomodulo generato da $S$ coincide con $M,$ allora $S$ si dice un insieme di generatori di $M.$ Quando un solo elemento $v$ genera tutto $M,$ il modulo si dice ciclico e si ha:

$$M=Rv=\{rv \mid r \in R\}$$

## Moduli liberi e basi

Consideriamo ora un modulo  $M$ su un anello $R$ e definiamo $B$ un sottoinsieme di $M.$ Dire che $B$ genera $M$ significa che ogni elemento di $M$ si può scrivere come combinazione lineare finita di elementi di $B$ con coefficienti in $R.$ Per stabilire quando i coefficienti sono unici, consideriamo le combinazioni lineari degli elementi di $B$ che hanno per somma $0_M,$ ovvero l'elemento neutro dell'addizione nel nostro modulo $M.$ $B$ si dice linearmente indipendente se, per ogni scelta di elementi distinti $v_1,\ldots,v_k \in B$ e di scalari $r_1,\ldots,r_k \in R,$ vale la seguente implicazione:

$$
\begin{align}
r_1v_1+\cdots+r_kv_k=0_M \quad &\Longrightarrow \quad r_1=\cdots=r_k=0_R \tag{15}
\end{align}
$$

Sottraendo due rappresentazioni dello stesso elemento si ottiene una combinazione nulla. Se $B$ è linearmente indipendente, per la $(15)$ le differenze tra i coefficienti corrispondenti sono tutte nulle. Passiamo ora a definire una base di $M,$ ovvero un sottoinsieme linearmente indipendente che genera $M.$ Quando un modulo ammette una base, si definisce libero. Consideriamo, ad esempio, $e_1=(1,0)$ ed $e_2=(0,1)$ nel modulo $\mathbb{Z}^2.$ Per la $(10)$ si ha:

$$ae_1+be_2=(a,b) \tag{16}$$

Quindi per la $(16),$ $e_1$ ed $e_2$ generano ogni coppia di interi. La combinazione lineare della $(16)$ è uguale a $(0,0)$ solo se $a=b=0,$ perciò, per la $(15),$ i due elementi sono linearmente indipendenti e formano una base. Ripetendo il calcolo si può dimostrare che, per ogni anello $R$ con $1 \neq 0,$ le $n$-uple con $1$ in una posizione e $0$ nelle altre formano una base di $R^n.$ Questa base si chiama canonica perché la struttura di $R^n$ come insieme di tuple ordinate individua un elemento $e_i$ per ogni posizione $i,$ quello con $1$ in quella posizione e $0$ nelle altre.

Nel $\mathbb{Z}$-modulo $\mathbb{Z}/6\mathbb{Z},$ la classe $\bar{1}$ genera ogni classe $\bar{a},$ poiché $\bar{a}=a\bar{1}.$ Per ogni $\bar{a}$ vale però $6\bar{a}=\overline{6a}=\bar{0}$ e poiché il coefficiente $6$ è non nullo in $\mathbb{Z},$ per la $(15)$ nessuna classe può appartenere a una base.