---
tags: [model-checking, LTL, logiche-temporali, process-algebra, FSP, LTSA, reti-di-petri, TINA]
aliases: [Model Checking, Verifica formale]
---

# Model Checking

> [!abstract] Definizione
> Il **model checking** è la verifica automatica che un modello di un sistema (un automa, un processo, una rete di Petri) soddisfi una proprietà scritta in una logica formale. In queste note si parte dalle **logiche temporali** (in particolare **LTL**) per esprimere le proprietà, si passa agli **LTS** (Labeled Transition Systems) come modelli su cui verificarle, poi alle **process algebra** (FSP, usato dal tool **LTSA**) per costruire modelli di sistemi concorrenti, e infine alle **reti di Petri** (tool **TINA**) come alternativa grafica ai modelli a stati.

```mermaid
flowchart LR
    A[Logiche temporali<br/>LTL] --> D[Model checking]
    B[LTS / automi<br/>modello a stati] --> D
    C[Sistemi concorrenti] --> B
    C --> E[Process algebra FSP]
    C --> F[Reti di Petri]
    E -->|si traduce in| B
    F -->|marking graph| B
```

> [!tip] Filo conduttore
> Tutto converge su un'idea sola: qualunque sia il formalismo con cui descrivo il sistema (FSP o rete di Petri), ne ricavo un **LTS**; l'LTS genera delle **tracce**; ogni traccia è letta come una **sequenza di mondi**; e una formula LTL è vera sull'LTS se è vera su tutte le tracce massimali.

---

## Logiche temporali

### Perché servono

La logica classica (proposizionale o dei predicati) ragiona su un unico "mondo": le proposizioni sono sempre vere o sempre false. Ad esempio "è lunedì" in quel mondo è o vera o falsa per sempre.

I sistemi software però sono **dinamici**: la proposizione "la variabile x contiene il valore 10" è vera in certi istanti e falsa in altri. Le **logiche temporali** permettono di dire che una proprietà è vera in alcuni "mondi" e falsa in altri, dove ogni mondo corrisponde a un diverso **momento temporale**.

### Modi di collegare i mondi

I mondi possono essere messi in relazione in modi diversi, e questo distingue due famiglie di logiche.

| Famiglia | Struttura del tempo | Intuizione |
|---|---|---|
| **Linear time** | una sola sequenza di mondi, ciascuno con un unico successore | esiste un solo futuro possibile per volta |
| **Branching time** | albero di mondi, ciascuno può avere più successori | da ogni istante si aprono più futuri alternativi |

> [!note] Nel corso si usa linear time
> LTL (Linear Temporal Logic) appartiene alla famiglia linear time. Una singola esecuzione del sistema è una sequenza; il sistema nel suo complesso ha tante sequenze (una per ogni scelta non deterministica), e la formula deve valere su tutte.

### Sequenze lineari di mondi

Una sequenza linear time è una sequenza di **insiemi di proposizioni**: ogni insieme contiene i fatti veri in quell'istante.

> [!example] Due esempi di sequenze
> Giorni della settimana: `{lun} {mar} {mer} {gio} {ven} {sab} …` dove in ogni mondo è vera una sola proposizione.
>
> Meteo: `{s} {s,v} {p} {} {v} {s} …` con s = sole, v = vento, p = pioggia. Nel secondo mondo sono veri contemporaneamente sole e vento; nel quarto mondo non è vera nessuna proposizione (insieme vuoto).

---

## Linear Temporal Logic (LTL)

### Idea

LTL **estende la logica proposizionale** aggiungendo operatori per esprimere proprietà su sequenze linear time di mondi.

| Simbolo | Nome | Significato |
|---|---|---|
| $\bigcirc\varphi$ | next | $\varphi$ è vera nel momento successivo |
| $\Box\varphi$ | always | $\varphi$ è vera in tutti i momenti futuri (ora compreso) |
| $\Diamond\varphi$ | sometime | $\varphi$ è vera in qualche momento futuro (ora compreso) |
| $\varphi\ \mathcal{U}\ \psi$ | until | $\varphi$ è vera finché non diventa vera $\psi$ |

> [!example] Primo esempio: passaporto e biglietto
> $\Box((\neg passport \lor \neg ticket) \Rightarrow \bigcirc\neg board\_flight)$
>
> In ogni istante, se manca il passaporto o manca il biglietto, allora nell'istante dopo non si sale sull'aereo.

### Sintassi

Una formula LTL è costruita con la grammatica seguente, dove $p$ è una proposizione atomica:

$$\varphi,\psi \;\to\; p \;\mid\; \top \;\mid\; \bot \;\mid\; \neg\varphi \;\mid\; \varphi\land\psi \;\mid\; \varphi\lor\psi \;\mid\; \bigcirc\varphi \;\mid\; \Box\varphi \;\mid\; \Diamond\varphi \;\mid\; \varphi\,\mathcal{U}\,\psi$$

Le prime sei produzioni sono la logica proposizionale (atomica, vero, falso, complemento, congiunzione, disgiunzione); le ultime quattro sono gli operatori temporali: next time, always, sometime, until. Si usa anche l'implicazione $\Rightarrow$ (o $\to$) come abbreviazione di $\neg\varphi\lor\psi$.

### Modelli: sequenze infinite di mondi

Si considerano formule che usano proposizioni $p \in P$ (insieme delle proposizioni).

Un **modello** $\pi$ è una **sequenza infinita** $\pi_1, \pi_2, \pi_3, \dots$ di "mondi", dove ogni mondo è una funzione

$$\pi_i : P \to \{T, F\}$$

che a ogni proposizione associa vero o falso. Nei disegni si rappresenta più comodamente l'**insieme delle proposizioni vere** in quel mondo.

> [!note] Notazione $\pi^i$
> Con $\pi^i$ si indica la sequenza infinita ottenuta da $\pi$ **partendo dal mondo i-esimo**, cioè $\pi_i, \pi_{i+1}, \dots$. Quindi $\pi^1 = \pi$ e $\pi^2$ è $\pi$ "privata" del primo mondo. La numerazione parte da 1, non da 0.

### Semantica

La relazione $\pi \models \varphi$ si legge "il modello $\pi$ soddisfa la formula $\varphi$". Si definisce per induzione sulla struttura della formula.

I casi proposizionali sono quelli classici:

- $\pi \models p \iff \pi_1(p) = T$
- $\pi \models \top$ e $\pi \not\models \bot$
- $\pi \models \neg\phi \iff$ non $\pi \models \phi$
- $\pi \models \phi \land \phi' \iff \pi \models \phi$ e $\pi \models \phi'$
- $\pi \models \phi \lor \phi' \iff \pi \models \phi$ oppure $\pi \models \phi'$
- $\pi \models \phi \to \phi' \iff$ se $\pi \models \phi$ allora $\pi \models \phi'$

> [!important] L'unico caso "nuovo" rispetto alla logica proposizionale
> Una proposizione atomica $p$ è vera su $\pi$ se e solo se è vera **nel primo mondo** della sequenza, cioè $\pi_1(p)=T$. Tutto il resto del comportamento temporale è affidato agli operatori temporali, che "spostano" il punto di osservazione scorrendo la sequenza.

### Operatore next

Serve a dire che qualcosa è vero **nel prossimo momento**.

$$\pi \models \bigcirc\varphi \iff \pi^2 \models \varphi$$

Si guarda la sequenza a partire dal secondo mondo e si controlla $\varphi$ lì.

> [!example] Esempi
> $(sad \land \neg rich) \Rightarrow \bigcirc sad$: se sono triste e non ricco, allora domani sono ancora triste.
>
> $((x=0)\land add3) \Rightarrow \bigcirc(x=3)$: se ora $x$ vale 0 e si esegue l'azione `add3`, allora nell'istante successivo $x$ vale 3. È il modo tipico di descrivere l'effetto di un'istruzione su una variabile.

### Operatore sometime

Serve a dire che qualcosa è vero **ora o in un qualche momento futuro** (non si dice quando).

$$\pi \models \Diamond\varphi \iff \text{esiste } i \ge 1 \text{ tale che } \pi^i \models \varphi$$

> [!note] Ora compreso
> Poiché $i \ge 1$ e $\pi^1=\pi$, il caso "è vera già adesso" è incluso. Anche per $\Box$ vale la stessa convenzione.

> [!example] Esempi
> $(\neg resigned \land sad) \Rightarrow \Diamond famous$: se non mi sono dimesso e sono triste, prima o poi diventerò famoso.
>
> $sad \Rightarrow \Diamond happy$: se sono triste, prima o poi sarò felice.
>
> $send \Rightarrow \Diamond receive$: se un messaggio viene inviato, prima o poi viene ricevuto.

### Operatore always

Serve a dire che qualcosa è vero **ora e in tutti i momenti futuri**.

$$\pi \models \Box\varphi \iff \text{per ogni } i \ge 1 \text{ si ha } \pi^i \models \varphi$$

> [!example] Esempio
> $lottery\text{-}win \Rightarrow \Box rich$: se vinco alla lotteria, da lì in poi sono sempre ricco.

### Operatore until

Mette in relazione **due** proposizioni: la prima è vera ora e in tutti i momenti successivi **fino a** un momento in cui è vera la seconda.

$$\pi \models \varphi\,\mathcal{U}\,\psi \iff \exists i \ge 1 \text{ tale che } \pi^i \models \psi \;\text{ e }\; \forall j = 1\dots i-1 \;\; \pi^j \models \varphi$$

> [!warning] Dettagli che spesso confondono
> L'until richiede che $\psi$ **accada davvero** (esiste un $i$): non basta che $\varphi$ resti vera per sempre. Inoltre $\varphi$ deve valere solo **prima** di $i$ (da 1 a $i-1$), mentre nell'istante $i$ conta solo $\psi$. Se $\psi$ è vera già ora ($i=1$), l'intervallo $1\dots 0$ è vuoto e $\varphi\,\mathcal{U}\,\psi$ è subito vera.

> [!example] Esempi
> $start\_lecture \Rightarrow talk\ \mathcal{U}\ end\_lecture$: iniziata la lezione, si parla fino alla fine della lezione.
>
> $born \Rightarrow alive\ \mathcal{U}\ dead$: dalla nascita si è vivi finché non si muore.
>
> $request \Rightarrow reply\ \mathcal{U}\ acknowledgement$: dopo una richiesta si continua a rispondere finché non arriva la conferma.

### Altri esempi: il sistema che esegue un task

Si descrive un sistema in cui si richiede l'esecuzione di un task; la richiesta viene ricevuta, elaborata ed eseguita. Tre formule ne catturano il comportamento:

$$\Box(requested \Rightarrow \Diamond received)$$
$$\Box(received \Rightarrow \bigcirc processed)$$
$$\Box(processed \Rightarrow \Diamond\Box done)$$

La prima dice che ogni richiesta sarà prima o poi ricevuta; la seconda che ciò che è ricevuto viene elaborato subito dopo; la terza che ciò che è elaborato porterà prima o poi a uno stato in cui `done` resta vero per sempre ($\Diamond\Box$ = "da un certo punto in poi sempre").

Conseguenza: in questo sistema, se si richiede il task, questo verrà sicuramente eseguito. Formalmente, la formula seguente è **falsa** per un tale sistema (nessuna esecuzione la soddisfa):

$$requested \land \Box\neg done$$

> [!tip] Come ragionare sulle formule "false"
> Questa formula descrive il comportamento *cattivo*: richiesta fatta ma `done` mai vero. Se il sistema soddisfa le tre proprietà sopra, un'esecuzione simile non può esistere. Dimostrare che la formula del comportamento indesiderato è falsa è un modo comune di verificare una proprietà.

---

## Operatori minimali ed equivalenze

### Dualità e riduzione

Non servono tutti gli operatori: alcuni si ottengono dagli altri.

$always$ e $sometime$ sono **duali**:
$$\neg\Box\varphi \equiv \Diamond\neg\varphi$$
"non è sempre vero $\varphi$" equivale a "prima o poi è vero $\neg\varphi$".

$sometime$ si esprime con $until$:
$$\Diamond\varphi \equiv \top\,\mathcal{U}\,\varphi$$
"prima o poi $\varphi$" equivale a "vero (cioè qualunque cosa) finché non vale $\varphi$".

> [!important] Conseguenza
> Tutti gli operatori temporali si possono esprimere usando **solo next e until** (e i connettivi proposizionali). Infatti $\Diamond$ si ottiene da $\mathcal{U}$, e $\Box\varphi \equiv \neg\Diamond\neg\varphi$.

### Relazione con gli operatori classici

$sometime$ **distribuisce su or** e $always$ **distribuisce su and**:

$$\Diamond(\varphi\lor\psi) \equiv \Diamond\varphi \lor \Diamond\psi \qquad \Box(\varphi\land\psi) \equiv \Box\varphi \land \Box\psi$$

Relazione con la negazione:

$$\neg\bigcirc\varphi \equiv \bigcirc\neg\varphi$$
$$\neg(\varphi\,\mathcal{U}\,\psi) \equiv (\neg\psi\ \mathcal{U}\ (\neg\varphi\land\neg\psi)) \lor \Box\neg\psi$$

> [!question] Come si legge la negazione dell'until
> Dire che "$\varphi$ vale fino a $\psi$" è falso significa che succede una di due cose: o **$\varphi$ diventa falsa prima che $\psi$ sia vera** (il primo disgiunto: finché non vale $\psi$ si ha $\neg\psi$, fino a un punto in cui sia $\varphi$ sia $\psi$ sono false), oppure **$\psi$ non è mai vera** (il secondo disgiunto $\Box\neg\psi$). Nel primo caso la richiesta $\neg\psi$ prima del punto di rottura serve a garantire che $\psi$ non sia già diventata vera prima.

> [!warning] Distribuzioni che NON valgono
> $\Diamond$ non distribuisce su and, e $\Box$ non distribuisce su or. Ad esempio $\Diamond(a\land b)$ è più forte di $\Diamond a\land\Diamond b$ (nel secondo caso $a$ e $b$ possono accadere in momenti diversi).

### Notazione alternativa

Esiste una notazione testuale standard (usata dal libro) per gli operatori temporali, con $U$ per until e:

| Simbolo grafico | Notazione libro | Significato | Notazione del tool |
|---|---|---|---|
| $\Diamond$ | **F** | sometime in the **F**uture | `<>` |
| $\Box$ | **G** | **G**lobally in the future | `[]` |
| $\bigcirc$ | **X** | ne**X**ttime | `()` |

Nelle slide e negli esempi del tool si scrive quindi, per esempio, `[](en1 => (-en2 U ex1))`, dove `-` è la negazione, `/\` la congiunzione e `=>` l'implicazione.

---

## Proprietà tipiche dei sistemi software

Esistono tre grandi categorie di proprietà che compaiono continuamente nella verifica dei sistemi informatici.

> [!info] Safety, liveness, fairness in una riga
> **Safety**: qualcosa di cattivo non accadrà mai. **Liveness**: qualcosa di buono prima o poi accadrà. **Fairness**: se qualcosa viene richiesto infinite volte, verrà eseguito infinite volte.

### Safety

"Qualcosa di cattivo non accadrà mai." Si esprime tipicamente nella forma $\Box\neg\dots$

> [!example] Esempio
> $\Box\neg(reactor\_temp > 1000)$: la temperatura del reattore non supera mai 1000.

### Liveness

"Qualcosa di buono accadrà." Si esprime solitamente con $\Diamond\dots$

> [!example] Esempi
> $\Diamond rich$ e $\Diamond(x>5)$: prima o poi si diventa ricchi / $x$ supera 5.
>
> $\Box(start \Rightarrow \Diamond terminate)$: ogni avvio porta a una terminazione.
>
> $\Box(Trying \Rightarrow \Diamond Critical)$: chi prova a entrare in sezione critica ci entrerà prima o poi.

### Fairness

"Se qualcosa è richiesta infinite volte, allora avverrà infinite volte."

$$\Box\Diamond ready \Rightarrow \Box\Diamond run$$

> [!note] Come si legge $\Box\Diamond$
> $\Box\Diamond p$ significa "in ogni istante, prima o poi $p$ è vera", cioè **$p$ è vera infinite volte** (non sparisce definitivamente). Il suo duale $\Diamond\Box p$ significa invece "da un certo punto in poi $p$ è sempre vera". La formula di fairness dice: se un processo è pronto infinite volte, allora viene eseguito infinite volte.

---

## LTL come frammento decidibile della logica dei predicati

LTL può essere vista come un **frammento** della logica dei predicati del primo ordine, ed è un frammento **decidibile** (a differenza della logica del primo ordine in generale).

Le proposizioni $\pi_i(p)$ per $i\ge1$ vengono codificate con **predicati unari** $p(i)$ sui numeri naturali, dove la costante $z$ rappresenta 0 e $s(i)$ è la funzione successore. Una formula LTL $\varphi$ è codificata dalla formula $[\![\varphi]\!]_{s(z)}$ (si parte dall'istante 1 = $s(0)$), dove:

$$[\![p]\!]_t = p(t)$$
$$[\![\bigcirc\varphi]\!]_t = [\![\varphi]\!]_{s(t)}$$
$$[\![\Diamond\varphi]\!]_t = \exists t'\ \ t'\ge t \land [\![\varphi]\!]_{t'}$$
$$[\![\Box\varphi]\!]_t = \forall t'\ \ t'\ge t \to [\![\varphi]\!]_{t'}$$
$$[\![\varphi\,\mathcal{U}\,\psi]\!]_t = \exists t'\ \ t'\ge t \land [\![\psi]\!]_{t'} \land \forall t''\ (t\le t'' \land s(t'')\le t') \to [\![\varphi]\!]_{t''}$$

> [!tip] Come leggerla
> La variabile $t$ è "l'istante corrente". Next sposta $t$ al successore; sometime cerca un istante $t'$ non precedente in cui vale $\varphi$; always richiede $\varphi$ per tutti gli istanti $t'$ non precedenti; until cerca un $t'$ in cui vale $\psi$ e richiede $\varphi$ in tutti gli istanti $t''$ da $t$ fino a quello immediatamente precedente a $t'$ (la condizione $s(t'')\le t'$ equivale a $t''<t'$).

---

## Labeled Transition Systems e logiche temporali

### LTS e tracce

Un **Labeled Transition System (LTS)** è un NFA (automa a stati finiti non deterministico) **senza stati di accettazione**: è una quadrupla $(Q, \Sigma, \delta, q_0)$ con $\Sigma$ insieme di **etichette** (l'alfabeto delle azioni), $\delta$ la funzione di transizione e $q_0$ lo stato iniziale.

Una **traccia** di un LTS è una sequenza di etichette $l_1 l_2 l_3 \dots$ che corrisponde a un cammino che parte dallo stato iniziale. Ricorda le stringhe degli NFA, ma qui interessano soprattutto le tracce **massimali**.

Formalmente: una traccia $\sigma = l_1 l_2 \dots$ di $(Q,\Sigma,\delta,q_0)$ è una sequenza di etichette tale che esistono stati $q_1, q_2,\dots$ con $q_i \in \delta(q_{i-1}, l_i)$ per ogni $i = 1\dots len(\sigma)$, dove $len(\sigma)$ è la lunghezza (può valere $\infty$).

Una traccia è **massimale** se:
- ha lunghezza infinita ($len(\sigma)=\infty$), oppure
- termina in uno **stato di blocco**, cioè $\delta(q_{len(\sigma)}, l)=\emptyset$ per ogni $l \in \Sigma$ (nessuna transizione in uscita).

> [!note] Perché solo le massimali
> Una traccia non massimale è semplicemente un "pezzo iniziale" di un'esecuzione che potrebbe proseguire. Le esecuzioni vere e proprie del sistema sono quelle che non si possono estendere: o non finiscono mai, o si fermano perché il sistema è bloccato.

### Dalle tracce ai modelli LTL

Per applicare LTL a un LTS bisogna trasformare una traccia in una sequenza di mondi. La scelta fatta è: **in ogni stato (mondo) attraversato lungo la traccia vale una sola proposizione, coincidente con l'etichetta della transizione successiva**.

```
traccia:     l1      l2      l3      l4      l5   ...
mondi:     {l1}    {l2}    {l3}    {l4}    {l5}   ...
```

Formalmente, una traccia $\sigma=l_1l_2\dots$ individua il modello $\pi$ (per formule LTL con proposizioni in $\Sigma$) definito da:

$$\pi_i(p)=T \iff i \le len(\sigma) \land p = l_i \qquad (i\ge1,\ p\in\Sigma)$$

> [!warning] Che succede alle tracce finite
> Un modello LTL è per definizione infinito. Se la traccia è finita (termina in un blocco), per $i > len(\sigma)$ nessuna proposizione è vera: dopo la fine, i mondi sono "vuoti". Questo spiega perché la clausola include $i \le len(\sigma)$.

> [!important] Quando un LTS soddisfa una formula
> Un LTS **soddisfa** una formula LTL $\phi$ se i modelli $\pi$ individuati da **tutte** le sue tracce **massimali** sono tali che $\pi \models \phi$. Basta una traccia massimale che la viola perché la formula sia falsa sull'LTS; quella traccia è il **controesempio**.

---

## Esempio: mutua esclusione con LTS

Due utenti competono per entrare in una **sezione critica**. Le etichette sono:

| Etichetta | Significato |
|---|---|
| `re1` / `re2` | utente 1 / utente 2 richiede di entrare |
| `en1` / `en2` | utente 1 / utente 2 entra in sezione critica |
| `ex1` / `ex2` | utente 1 / utente 2 esce dalla sezione critica |

L'LTS ha nove stati (0–8). Lo stato 0 è l'iniziale: da lì `re1` porta in 1 e `re2` porta in 5. Gli stati 1–4 descrivono l'utente 1 che è stato il primo a muoversi, gli stati 5–8 il caso simmetrico.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> 0
    0 --> 1: re1
    0 --> 5: re2
    1 --> 2: en1
    1 --> 3: re2
    2 --> 0: ex1
    2 --> 4: re2
    3 --> 4: en1
    4 --> 5: ex1
    5 --> 6: re1
    5 --> 7: en2
    6 --> 8: en2
    7 --> 0: ex2
    7 --> 8: re1
    8 --> 1: ex2
```

> [!note] Come leggere gli stati
> Stato 1: l'utente 1 ha richiesto. Stato 2: l'utente 1 è in sezione critica. Stato 3: entrambi hanno richiesto, nessuno è dentro. Stato 4: l'utente 1 è dentro e anche l'utente 2 ha richiesto (attende). Gli stati 5–8 sono lo specchio per l'utente 2. Per esempio da 4 con `ex1` si va in 5, dove ora è l'utente 2 che ha richiesto e può entrare con `en2`.

### Safety: mutua esclusione

Proprietà: **i due utenti non sono mai contemporaneamente in sezione critica.** In LTL:

```
[](en1 => (-en2 U ex1)) /\ [](en2 => (-en1 U ex2))
```

Significa: dopo che l'utente 1 entra, l'utente 2 non entra finché l'utente 1 non esce, e simmetricamente. **Risultato: TRUE**.

### Liveness: ogni richiesta sarà soddisfatta

Proprietà: ogni volta che un utente richiede di entrare, successivamente entrerà.

```
[](re1 => (<>en1)) /\ [](re2 => (<>en2))
```

**Risultato: TRUE.** Dopo una richiesta (ad esempio `re1` che porta in 1), da quello stato l'unico modo di proseguire è `en1` oppure `re2` (che porta in 3 e poi `en1` è l'unica mossa), quindi `en1` prima o poi avviene.

### Fairness: ma tutti riescono a richiedere?

Si noti che il sistema è sempre pronto ad accettare la richiesta di un utente (a meno che non l'abbia già accettata). Ma siamo sicuri che la richiesta **verrà effettivamente fatta**, da entrambi? Proprietà:

```
<>re1 /\ <>re2
```

**Risultato: FALSE**, con controesempio la traccia infinita `re2-en2-ex2-re2-en2-ex2-…`: l'utente 2 monopolizza il sistema e l'utente 1 non riesce mai a richiedere.

> [!warning] Differenza tra liveness e fairness in questo esempio
> La liveness precedente dice "se richiedi, entri". Qui la fairness dice "tutti riescono prima o poi a richiedere". Sono proprietà diverse: nel primo caso nessun utente è in starvation *dopo aver richiesto*, nel secondo l'utente 1 non riesce nemmeno ad arrivare a richiedere perché l'altro ripete il ciclo all'infinito.

### Seconda versione: alternanza forzata

Nell'automa modificato (stati 0–10) si **forza l'alternanza** tra gli utenti: dopo che un utente è entrato, il turno passa all'altro. Così è sempre vero che entrambi potranno eseguire prima o poi la loro richiesta. Proprietà verificata:

```
[](<>re1 /\ <>re2)
```

**Risultato: TRUE.**

> [!tip] Idea progettuale
> Il difetto del primo automa (starvation) si risolve **cambiando il modello** (aggiungendo uno stato di turno), non la formula. Questo è lo schema tipico del model checking: scrivo la proprietà, il tool trova un controesempio, correggo il modello e riverifico.

---

## Sistemi concorrenti e process algebra

### Perché le process algebra

I sistemi modellati da LTS sono di solito **sistemi concorrenti**: più processi interagiscono (ad esempio i due utenti che interagiscono per accedere alla sezione critica). Disegnare a mano l'LTS globale è scomodo e soggetto a errori. Le **process algebra** sono un modo naturale per rappresentare questi sistemi:

- si descrive **ogni processo da solo**;
- si **combinano** le descrizioni per ottenere l'intero sistema (l'LTS globale è calcolato dal tool).

Esistono molti tipi di process algebra (CCS, ACP, CSP, pi-calculus, ...). Nel corso si tratta **FSP (Finite State Processes)**, usato dal tool **LTSA (Labeled Transition System Analyzer)**.

### FSP: processi come LTS

In FSP un processo è rappresentato come un LTS: si **danno nomi agli stati** e per ogni stato si **descrivono le transizioni** che esso può compiere.

> [!info] Sintassi essenziale FSP
> `a -> P` prefisso: esegue `a` e poi si comporta come `P`.
> `(a -> P | b -> Q)` scelta: esegue `a` oppure `b`.
> `STOP` stato di blocco (nessuna transizione).
> `P || Q` composizione parallela.
> `P @{a,b}` limita l'alfabeto di `P` ad `{a,b}` (hiding).
> Il nome di un processo composto si scrive con il prefisso `||`.

### Esempio: interruttore

```
OFF = (on -> ON),
ON  = (off -> OFF).
```

Due stati con `on` e `off` che si alternano. Versione concisa equivalente:

```
SWITCH = (on -> off -> SWITCH).
```

### Esempio: semaforo

```
TRAFFICLIGHT = (red -> orange -> green -> orange -> TRAFFICLIGHT).
```

Un ciclo di quattro stati. Notare che `orange` compare due volte: sono due transizioni diverse, uscenti da stati diversi, con la stessa etichetta.

### Esempio: lancio della moneta

```
COIN  = (toss -> HEADS | toss -> TAILS),
HEADS = (heads -> COIN),
TAILS = (tails -> COIN).
```

> [!note] Non determinismo
> Dallo stato `COIN` partono **due transizioni con la stessa etichetta** `toss`, verso stati diversi. L'LTS è quindi non deterministico: l'esito del lancio non è controllato dal chiamante. È il modo FSP di modellare una scelta che dipende dall'ambiente.

### Concorrenza e sincronizzazione

Due concetti da non confondere:

> [!info] Definizioni
> **Concorrenza (interleaving)**: esecuzione *logicamente* parallela di processi, come in un sistema multitasking dove le azioni si alternano in un ordine arbitrario.
> **Sincronizzazione**: esecuzione *fisicamente* contemporanea di azioni: più processi compiono insieme la stessa azione.

Nella composizione parallela di LTS valgono queste regole:

- **Interleaving** per le transizioni specifiche di un processo (cioè assenti negli altri): si esegue **una azione alla volta in ordine arbitrario**, senza alcuna assunzione sulla velocità relativa dei processi.
- **Sincronizzazione** sulle **etichette comuni** (quelle presenti nell'alfabeto di più LTS): l'azione è eseguita **simultaneamente** da tutti gli LTS che la hanno nel proprio alfabeto; se uno dei processi non è pronto a eseguirla, l'azione non può avvenire.

### Esempio: interleaving (alfabeti disgiunti)

```
ITCH     = (scratch -> STOP).
CONVERSE = (think -> talk -> STOP).
||CONVERSE_ITCH = (ITCH || CONVERSE).
```

Gli alfabeti sono disgiunti ({scratch} e {think, talk}), quindi tutte le azioni vanno in interleaving. L'LTS risultante ha 6 stati (2 × 3 = prodotto degli stati dei due processi, tutti raggiungibili) e termina in `(STOP,STOP)`. `scratch` può avvenire prima di `think`, tra `think` e `talk`, o dopo `talk`, mentre `think` precede sempre `talk`.

### Esempio: sincronizzazione

```
MAKER = (make -> ready -> used -> MAKER).
USER  = (ready -> use -> used -> USER).
||MAKER_USER = (MAKER || USER).
```

Le etichette `ready` e `used` sono in entrambi gli alfabeti, quindi **devono sincronizzarsi**. `make` e `use` sono private di un solo processo. Risultato: un ciclo di quattro stati `make → ready → use → used`. Notare che `make` e `use` non vanno mai in interleaving tra loro perché sono separate dalle sincronizzazioni.

### Definizione formale di composizione parallela

Dati due LTS $A_i=(Q_i,\Sigma_i,\delta_i,q_0^i)$, la loro composizione parallela $A_1\|A_2$ è l'LTS $(Q_1\times Q_2,\ \Sigma_1\cup\Sigma_2,\ \delta,\ (q_0^1,q_0^2))$, dove $\delta$ è definita così:

**Sincronizzazione**, per ogni $a\in\Sigma_1\cap\Sigma_2$:
$$\delta((p,q),a)=\delta_1(p,a)\times\delta_2(q,a)$$
cioè se $p\xrightarrow{a}p'$ e $q\xrightarrow{a}q'$ allora $(p,q)\xrightarrow{a}(p',q')$.

**Interleaving**, per ogni $a\notin\Sigma_1\cap\Sigma_2$:
- se $a\in\Sigma_1$: $\delta((p,q),a)=\delta_1(p,a)\times\{q\}$, cioè se $p\xrightarrow{a}p'$ allora $(p,q)\xrightarrow{a}(p',q)$;
- se $a\in\Sigma_2$: $\delta((p,q),a)=\{p\}\times\delta_2(q,a)$, cioè se $q\xrightarrow{a}q'$ allora $(p,q)\xrightarrow{a}(p,q')$.

> [!tip] A parole
> Gli stati del sistema composto sono **coppie** di stati. Un'azione comune si fa solo se *entrambi* i processi possono farla in quel momento, e li fa avanzare entrambi. Un'azione non comune fa avanzare solo il processo a cui appartiene, lasciando fermo l'altro.

### Proprietà della composizione parallela

La composizione parallela è **commutativa** e **associativa**:

- l'LTS di $A_1\|A_2$ è lo stesso di $A_2\|A_1$ (a meno del nome degli stati);
- l'LTS di $(A_1\|A_2)\|A_3$ è lo stesso di $A_1\|(A_2\|A_3)$.

Si può quindi scrivere semplicemente $A_1\|A_2\|\dots\|A_n$ senza parentesi.

### Esempio: composizione di tre processi

```
MAKE_A   = (makeA -> ready -> used -> MAKE_A).
MAKE_B   = (makeB -> ready -> used -> MAKE_B).
ASSEMBLE = (ready -> assemble -> used -> ASSEMBLE).
||FACTORY = (MAKE_A || MAKE_B || ASSEMBLE).
```

`ready` e `used` appartengono a **tutti e tre** gli alfabeti, quindi i tre processi devono sincronizzarsi su di essi. Le azioni `makeA` e `makeB`, invece, sono private e quindi vanno in interleaving: si possono fare in qualunque ordine. Ma `ready` può avvenire solo quando **sia** `MAKE_A` **sia** `MAKE_B` hanno prodotto il loro pezzo **e** `ASSEMBLE` è pronto. L'LTS ha 6 stati: i due stati intermedi `makeA`/`makeB` in entrambi gli ordini, poi `ready`, `assemble`, `used`.

### Esempio: mutua esclusione in FSP (versione 1)

```
USER1 = (request1 -> enter1 -> exit1 -> USER1).
USER2 = (request2 -> enter2 -> exit2 -> USER2).

CONTROLLER = (request1 -> enter1 -> exit1 -> CONTROLLER
            | request2 -> enter2 -> exit2 -> CONTROLLER).

||MUTUAL_EXCLUSION = (USER1 || USER2 || CONTROLLER).
```

Tutte le azioni sono comuni a un utente e al controllore, quindi si sincronizzano sempre. Il `CONTROLLER` scegliendo il ramo 1 o il ramo 2 forza un **intero ciclo** `request → enter → exit` prima di poter servire l'altro. L'LTS risultante ha 5 stati: da 0, o si fa il ciclo dell'utente 1 (`request1, enter1, exit1`), o quello dell'utente 2 (`request2, enter2, exit2`).

> [!warning] Limite di questa soluzione
> Poiché il controllore non permette a un utente di richiedere mentre l'altro è in sezione critica, il sistema è corretto per la mutua esclusione ma poco "reattivo": una richiesta arrivata durante la sezione critica dell'altro non è nemmeno modellata.

### Esempio: mutua esclusione (versione 2)

```
USER1 = (request1 -> enter1 -> exit1 -> USER1).
USER2 = (request2 -> enter2 -> exit2 -> USER2).

CONTROLLER = ( request1 -> TURN1
             | request2 -> TURN2 ),
TURN1 = ( request2 -> enter1 -> exit1 -> TURN2
        | enter1 -> ( request2 -> exit1 -> TURN2
                    | exit1 -> CONTROLLER ) ),
TURN2 = ( request1 -> enter2 -> exit2 -> TURN1
        | enter2 -> ( request1 -> exit2 -> TURN1
                    | exit2 -> CONTROLLER ) ).

||MUTUAL_EXCLUSION = (USER1 || USER2 || CONTROLLER).
```

Qui il controllore **ricorda chi ha richiesto per primo** (`TURN1`/`TURN2`) e permette all'altro utente di mettersi in coda con la propria richiesta anche mentre il primo è in sezione critica. Poi serve a turno: chi ha atteso entra subito dopo che l'altro è uscito. L'LTS prodotto ha 11 stati (0–10).

### Hiding: nascondere azioni

Con `P @ {a1,...,ax}` si **limita l'alfabeto** di `P` alle azioni `{a1,...,ax}`: le altre azioni non scompaiono, ma vengono **trasformate nell'azione locale `tau`**. In questo modo si evita che tali azioni vengano sincronizzate con altri processi (diventano invisibili all'esterno).

```
USER = (acquire -> use -> release -> USER) @ {acquire, release}.
```

L'LTS ha le transizioni `acquire`, `tau` (che era `use`), `release`.

Formalmente, dato $A=(Q,\Sigma,\delta,q_0)$ e $\Sigma'\subseteq\Sigma$, l'LTS $A@\Sigma'=(Q,\Sigma',\delta',q_0)$ ha:

- per l'azione speciale `tau`: $\delta'(p,tau)=\bigcup_{a\notin\Sigma'}\delta(p,a)$, cioè se $p\xrightarrow{a}p'$ con $a\notin\Sigma'$ allora $p\xrightarrow{tau}p'$;
- per ogni $a\in\Sigma'$: $\delta'(p,a)=\delta(p,a)$, cioè le azioni mantenute restano invariate.

> [!note] Che cos'è `tau`
> `tau` è l'azione **interna/invisibile**: sta per "qualcosa è successo ma da fuori non lo vedo". Non può mai essere sincronizzata con un altro processo, e non fa parte dell'alfabeto osservabile.

### Esempio: mutua esclusione (versione 3)

Si possono **nascondere le azioni di richiesta**, così da poter comporre l'LTS risultante con un altro LTS che usa azioni di richiesta con lo stesso nome **senza che avvenga sincronizzazione**:

```
||MUTUAL_EXCLUSION =
   (USER1 || USER2 || CONTROLLER) @ {enter1, enter2, exit1, exit2}.
```

Nel grafo risultante tutte le transizioni `request1`/`request2` diventano `tau`, mentre `enter` ed `exit` restano visibili.

---

## Reti di Petri

### Idea generale

Le **reti di Petri (Petri nets)** sono un approccio **grafico** alla rappresentazione dei sistemi concorrenti. Si possono considerare un'estensione naturale degli automi per sistemi concorrenti:

- gli stati sono detti **piazze (place)**;
- **più piazze sono contemporaneamente attive**, indicato dalla presenza di **token** (gettoni) al loro interno;
- le **transizioni** modificano gli stati attivi: **consumano** un multi-insieme di token dalle piazze di ingresso e **generano** un nuovo multi-insieme di token nelle piazze di uscita.

> [!tip] Differenza chiave con un automa
> In un automa ordinario il sistema è in **un solo stato** alla volta. In una rete di Petri lo "stato" globale è la distribuzione dei token su **tutte** le piazze, quindi più parti del sistema sono attive insieme. Questo la rende molto più compatta per descrivere sistemi paralleli: l'equivalente automa dovrebbe elencare tutte le combinazioni.

### Esempio: distributore automatico

Il distributore fornisce due tipi di snack, da **15 e 20 centesimi**. Si usano monete da **10 e 5 centesimi** e il distributore **non dà resto**. Le piazze rappresentano il credito accumulato: `0c`, `5c`, `10c`, `15c`, `20c`. Le transizioni sono i depositi di monete e il ritiro della barretta.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> 0c
    0c --> 5c: deposit 5c
    0c --> 10c: deposit 10c
    5c --> 10c: deposit 5c
    5c --> 15c: deposit 10c
    10c --> 15c: deposit 5c
    10c --> 20c: deposit 10c
    15c --> 20c: deposit 5c
    15c --> 0c: take 15c bar
    20c --> 0c: take 20c bar
```

> [!note] Nota sul diagramma
> Dalle slide si legge solo la struttura del distributore (stati di credito e transizioni etichettate); il disegno originale è una rete in cui il credito corrente è indicato dal token nella piazza corrispondente, quindi qui è riportato come automa equivalente per chiarezza. Si noti che da 15c si può prendere la barretta da 15 oppure aggiungere altri 5c per arrivare a 20c e prendere quella da 20; l'importo massimo è 20c perché non si dà resto.

### Esempio: ristorante

Una rete con tre attori: un **cameriere (Waiter)** con piazza `free` e due **clienti (Customer 1, Customer 2)**. Il flusso per ciascun cliente è: richiesta di prendere l'ordine (`Take order`), `Order taken`, il cameriere comunica alla cucina (`Tell kitchen`), il cliente attende (`wait`), il cibo viene servito (`Serve food`), il cliente mangia (`eating`).

> [!important] Il punto da capire: risorsa condivisa
> Il cameriere è **uno solo**, quindi la piazza `free` contiene un solo token. Entrambe le transizioni `Take order` dei due clienti consumano quel token: sono **in conflitto**. Solo una delle due può scattare. Questo è esattamente il meccanismo con cui le reti di Petri modellano la mutua esclusione e la competizione per le risorse.

Le slide mostrano poi due **scenari**: nello scenario 1 il cameriere serve prima il cliente 1, nello scenario 2 prima il cliente 2. Sono due possibili evoluzioni della stessa rete, a seconda di quale transizione in conflitto scatta per prima. Mentre il cameriere è occupato col primo cliente, l'altro resta nello stato di attesa.

### Esempio: produttore / consumatori

Un **produttore** produce elementi e li invia in un **buffer** (`p3`), da cui due **consumatori** li prelevano e li consumano. Il produttore ha le piazze `ready` e `idle` e le transizioni `produce` e `send`. I consumatori accettano (`accept`), poi consumano (`consume`) e tornano `ready`. Il buffer, essendo una piazza che accumula token, funge da coda tra produttore e consumatori.

> [!note] Numeri nel disegno
> Nella figura compaiono i numeri 3 e 2 nei pressi del buffer e dei consumatori; dalle slide non è possibile distinguere con certezza se siano pesi degli archi o marcature iniziali. Il significato generale resta quello descritto: il numero di token rappresenta la capacità o il numero di consumatori/elementi disponibili.

Le slide successive mostrano l'evoluzione passo passo della rete con lo spostamento dei token.

### Definizione formale

Una **Petri Net (PN)** è una quintupla

$$PN = (P, T, F, W, M_0)$$

| Componente | Significato |
|---|---|
| $P=\{p_0,\dots,p_m\}$ | insieme finito di **piazze** |
| $T=\{t_1,\dots,t_n\}$ | insieme finito di **transizioni** |
| $F\subseteq(P\times T)\cup(T\times P)$ | insieme di **archi** (flow relation): collegano piazze a transizioni e transizioni a piazze, mai due piazze o due transizioni tra loro |
| $W:F\to\{1,2,3,\dots\}$ | **funzione peso**: quanti token un arco trasporta |
| $M_0:P\to\{0,1,2,\dots\}$ | **marking iniziale**: quanti token ha ogni piazza all'inizio |

con $P\cap T=\emptyset$ e $P\cup T\neq\emptyset$.

### Marking, abilitazione, scatto

Un **marking** $M$ è un multi-insieme di piazze, cioè una funzione $M:P\to\{0,1,2,\dots\}$ che dice quanti token ci sono in ciascuna piazza. Si scrive spesso come vettore, ad esempio $M_0=(1,0,0,0,0)$ per una rete con 5 piazze.

Una transizione $t\in T$ è **abilitata** in un marking $M$ se per ogni piazza $p\in P$:
$$M(p)\ge W(p,t)$$
cioè ogni piazza di ingresso contiene almeno tanti token quanti ne richiede l'arco verso $t$.

L'**esecuzione (scatto)** di una transizione abilitata $t$ nel marking $M$ porta la rete al marking $M'$ dato da, per ogni $p\in P$:
$$M'(p)=M(p)-W(p,t)+W(t,p)$$
cioè si tolgono i token consumati e si aggiungono quelli prodotti.

> [!note] Convenzione sui pesi
> Si assume che il peso $W$ di un arco **non appartenente a $F$ sia 0**. Così la formula vale per tutte le piazze, anche per quelle non collegate a $t$ (dove non cambia nulla).

### Esempio di marking

Rete con 5 piazze $p_1,\dots,p_5$ e transizioni $t_1,t_2,t_3$: $t_1$ consuma da $p_1$ e produce in $p_2$ e $p_3$; $t_2$ porta il token da $p_2$ a $p_4$; $t_3$ da $p_3$ a $p_5$.

| Marking | Vettore $(p_1,p_2,p_3,p_4,p_5)$ | Come si ottiene |
|---|---|---|
| $M_0$ | $(1,0,0,0,0)$ | iniziale |
| $M_1$ | $(0,1,1,0,0)$ | scatta $t_1$ (fork: un token diventa due) |
| $M_2$ | $(0,0,1,1,0)$ | scatta $t_2$ |
| $M_3$ | $(0,0,0,1,1)$ | scatta $t_3$ |

> [!tip] Concorrenza visibile
> Dopo $M_1$ sono abilitate sia $t_2$ sia $t_3$ e agiscono su piazze diverse: sono **concorrenti**. Se scatta prima $t_3$ si passa per il marking $(0,1,0,0,1)$ e poi, con $t_2$, si arriva sempre a $M_3$. Nel marking graph questo genera un "rombo".

### Marking graph

Il **marking graph** di una rete di Petri è un **LTS** che ne definisce il comportamento:

- gli **stati** sono i possibili **marking** (le configurazioni della rete);
- lo **stato iniziale** è il marking iniziale $M_0$;
- le **transizioni** dell'LTS corrispondono allo scatto di una transizione della rete: da $M$ a $M'$ etichettata con la transizione scattata $t$.

Esempio nelle slide: una rete con 9 transizioni ($t_1\dots t_9$) e 5 piazze in cui un solo token si sposta; ha 5 marking, $M_0=(1,0,0,0,0)$, $M_1=(0,1,0,0,0)$, $M_2=(0,0,1,0,0)$, $M_3=(0,0,0,1,0)$, $M_4=(0,0,0,0,1)$, e le transizioni del marking graph sono le varie $t_i$ che portano da un marking all'altro (ciclo e scorciatoie).

### Reti unbounded

A volte il marking graph risulta **infinito**: succede quando la rete è **unbounded**, cioè può produrre una **quantità illimitata di token** in qualche piazza.

> [!example] Esempio di rete unbounded
> Si riprende la rete del fork con una transizione aggiuntiva $t_4$ che consuma i token di $p_4$ e $p_5$ e produce un token in $p_1$ e uno in $p_2$. Allora:
>
> $M_0=(1,0,0,0,0)$, $M_1=(0,1,1,0,0)$, $M_3=(0,0,0,1,1)$,
> $M_4=(1,1,0,0,0)$ (dopo $t_4$), $M_5=(0,2,1,0,0)$ (dopo di nuovo $t_1$).
>
> Ogni giro di ciclo lascia un token in più in $p_2$: i marking non si ripetono mai e il grafo è infinito.

> [!warning] Conseguenza per la verifica
> Il model checking basato sul marking graph richiede che il grafo sia **finito**, quindi funziona solo per reti **bounded**.

### Model checking di una rete di Petri

Su Petri net **bounded** si verifica se una formula LTL è soddisfatta **come già visto per gli LTS**:

1. si considera il marking graph come un LTS che rappresenta il comportamento della rete;
2. si considerano i modelli $\pi$ di tutte le sue tracce massimali;
3. si controlla che ciascuno soddisfi la formula.

> [!important] Cosa cambia rispetto agli LTS visti prima
> Nel caso degli LTS etichettati le proposizioni erano le **etichette delle transizioni**. Qui le proposizioni parlano degli **stati**: gli stati sono i marking, e sono definite proposizioni che consentono di osservare le piazze. La proposizione "$p$" è **vera se e solo se la piazza $p$ contiene almeno un token**. Quindi in ogni mondo della sequenza sono vere tutte le proposizioni relative alle piazze marcate in quel marking.

### Esempio: i quattro filosofi a cena

Quattro filosofi siedono a un tavolo con quattro forchette, una tra ogni coppia di filosofi vicini. Per mangiare un filosofo ha bisogno di **entrambe** le forchette adiacenti. Nella rete (modello dello strumento **TINA**):

- le piazze $p_8,p_9,p_{10},p_{11}$ rappresentano le **forchette** (token = forchetta libera);
- per ogni filosofo c'è una coppia di piazze: ad esempio $p_0$ (non sta mangiando) e $p_1$ (sta mangiando) per il filosofo 1;
- le transizioni $t_0,t_1$ fanno prendere e rilasciare le forchette del filosofo 1 (prendere = consumare i token delle due forchette e di $p_0$, produrre in $p_1$; rilasciare = l'inverso), e così le altre coppie per gli altri filosofi.

Le slide propongono quattro proprietà da verificare con TINA (alcune vere, alcune false):

| Formula | Significato | Valutazione |
|---|---|---|
| `[](-(p1 /\ p3))` | due filosofi vicini non mangiano contemporaneamente | si aspetta vera: due filosofi vicini condividono una forchetta, e quella forchetta è un solo token |
| `[]((-p8) => (<>p8))` | una forchetta in uso verrà rilasciata | da verificare: non vale se esiste un'esecuzione in cui un filosofo non smette mai di mangiare |
| `<>p1` | il primo filosofo mangerà | da verificare: non vale se esiste un'esecuzione in cui gli altri tengono sempre occupate le sue forchette o il sistema non lo fa mai avanzare |
| `-(<>(p1 /\ p5))` | non si raggiunge uno stato in cui due filosofi lontani mangiano insieme | falsa: i filosofi opposti usano forchette diverse, quindi possono mangiare insieme |

> [!warning] Valutazioni da confermare con il tool
> Le slide chiedono esplicitamente di usare TINA per controllare; le valutazioni nella tabella sono un ragionamento sulla struttura della rete e vanno confermate eseguendo il model checker. In particolare le formule senza ipotesi di fairness sono spesso false proprio perché esistono tracce infinite "sbilanciate" (un filosofo monopolizza il sistema), esattamente come visto con `<>re1 /\ <>re2` nella mutua esclusione.

---

## Riepilogo e confronti

### Mappa dei concetti

| Concetto | In una frase |
|---|---|
| Logica temporale | logica con operatori che permettono di parlare di istanti diversi |
| LTL | logica temporale linear time: ogni esecuzione è una singola sequenza |
| Modello LTL | sequenza infinita di mondi, ciascuno insieme di proposizioni vere |
| LTS | NFA senza stati finali, con etichette sulle transizioni |
| Traccia massimale | sequenza di etichette infinita o che termina in uno stato di blocco |
| Soddisfacimento su LTS | la formula vale per tutte le tracce massimali |
| Safety | $\Box\neg$ cattivo |
| Liveness | $\Diamond$ buono |
| Fairness | $\Box\Diamond$ richiesta $\Rightarrow$ $\Box\Diamond$ esecuzione |
| Interleaving | azioni non comuni eseguite una alla volta in ordine arbitrario |
| Sincronizzazione | azioni comuni eseguite insieme da tutti i processi coinvolti |
| Hiding (`@`) | azioni fuori dall'alfabeto mantenuto diventano `tau` |
| Piazza / token / transizione | stato parziale / "gettone" di attività / evento che consuma e produce token |
| Marking | distribuzione dei token sulle piazze (stato globale) |
| Marking graph | LTS che ha per stati i marking |
| Rete bounded | nessuna piazza può accumulare token senza limite (grafo finito) |

### Operatori temporali: formule da ricordare

| Cosa | Formula |
|---|---|
| Dualità | $\neg\Box\varphi\equiv\Diamond\neg\varphi$ |
| Sometime via until | $\Diamond\varphi\equiv\top\,\mathcal{U}\,\varphi$ |
| Distribuzione | $\Diamond(\varphi\lor\psi)\equiv\Diamond\varphi\lor\Diamond\psi$, $\ \Box(\varphi\land\psi)\equiv\Box\varphi\land\Box\psi$ |
| Negazione di next | $\neg\bigcirc\varphi\equiv\bigcirc\neg\varphi$ |
| Negazione di until | $\neg(\varphi\,\mathcal{U}\,\psi)\equiv(\neg\psi\,\mathcal{U}\,(\neg\varphi\land\neg\psi))\lor\Box\neg\psi$ |

### Flusso tipico di verifica

```mermaid
flowchart TD
    S[Sistema reale] --> M{Come lo modello?}
    M -->|processi concorrenti| FSP[FSP in LTSA]
    M -->|piazze e token| PN[Rete di Petri in TINA]
    FSP --> L[LTS]
    PN --> MG[Marking graph = LTS]
    MG --> L
    L --> V[Model checker]
    P[Proprietà in LTL<br/>safety, liveness, fairness] --> V
    V -->|vera| OK[Proprietà soddisfatta]
    V -->|falsa| CE[Controesempio:<br/>traccia che la viola]
    CE --> FIX[Correggo il modello]
    FIX --> M
```

> [!question] Domande di autoverifica
> Perché in LTL $\Diamond\varphi$ equivale a $\top\,\mathcal{U}\,\varphi$? Che differenza c'è tra "se richiedi, entrerai" e "riuscirai a richiedere"? Perché un LTS che bloccandosi termina comunque una traccia massimale? Che cosa succede ai mondi dopo la fine di una traccia finita? Cosa differenzia interleaving e sincronizzazione nella composizione parallela e come entra in gioco l'hiding? Perché una rete di Petri unbounded non si può verificare con il marking graph?