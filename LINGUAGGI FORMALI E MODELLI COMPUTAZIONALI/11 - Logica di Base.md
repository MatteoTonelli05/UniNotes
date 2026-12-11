## Cos'è la logica e perché usarla

> [!abstract] Definizione
> **È una teoria fondazionale** costruita sopra la teoria degli insiemi che può a sua volta essere usata per definire la teoria degli insiemi

> [!question] **A cosa serve?**
> In generale una logica esprime *proposizioni* e *relazioni* tra di esse
> 
> **In Informatica**
> - fornisce un linguaggio per esprimere proprietà di interesse di un sistema
> - fornisce un modo per far valere (*enacting*) queste proprietà nel sistema

> [!quote] Una logica è un **linguaggio formale** insieme a una **definizione precisa di cosa significa "vero"** per le frasi di quel linguaggio.
## Elementi di base di una logica

### 1. Sintassi

Un insieme di **formule** ($\phi$) ammissibili $\mathcal{F} = \{\phi_0, \phi_1, \dots\}$

> [!hint] tipicamente definito tramite una **grammatica context-free**

### 2. Semantica

Definita da due elementi $\langle \mathcal{M}, \models \rangle$:

- $\mathcal{M}$ è un insieme di **modelli** ($M \in \mathcal{M}$)
- $\models\, \subset \mathcal{M} \times \mathcal{F}$ è la relazione di **soddisfacimento**


> [!hint] Terminologia e notazione
>- $M \models \phi$ significa: il modello $M$ soddisfa la formula $\phi$
>- (oppure: la formula $\phi$ è soddisfatta nell'interpretazione/valutazione $M$)
>- si scrive anche $M \models \phi, \phi', \dots$ per: $M \models \phi$ e $M \models \phi'$ e …
>
>Ricorda: Le parentesi angolari $\langle \ \rangle$ indicano una **coppia ordinata** (due elementi in quest'ordine).

---
# Logica proposizionale

> [!question] Cos'è una proposizione?
> Sono frasi o enunciati che possono essere veri o falsi.
## Sintassi di una formula $\phi$

Dato un insieme finito di **simboli proposizionali** $P = \{p, q, r, \dots\}$, una formula può essere:

- $\top$ (costante *vero*)
- $\bot$ (costante *falso*)

 oppure un simbolo proposizionale $p \in P$ :
 
- del tipo $\neg\,\phi$ (significato informale: *non* $\phi$)
- del tipo $\phi \lor \phi'$ (significato informale: $\phi$ *oppure* $\phi'$)
- del tipo $\phi \land \phi'$ (significato informale: $\phi$ *e* $\phi'$)
- del tipo $\phi \to \phi'$ (significato informale: $\phi$ *implica* $\phi'$)

> [!attention] **Nient'altro può essere una formula.**

> [!hint] Tutti gli operatori si possono definire usando solo $\neg$ e $\to$:
>
>$$\begin{aligned}
\top &\equiv p \to p \\
\bot &\equiv \neg(p \to p) \\
\phi \lor \phi' &\equiv (\neg\phi) \to \phi' \\
\phi \land \phi' &\equiv \neg(\phi \to \neg\phi')
\end{aligned}$$
> **Sintassi:** $\phi ::= p \mid \neg\phi \mid \phi \to \phi$
> (Un'altra sintassi semplificata è $\phi ::= p \mid \bot \mid \phi \to \phi$)

## Semantica

### Tavole di verità dei connettivi logici
![[Pasted image 20261210134206.png|418]]
> [!question] Come funziona l'implicazione?
> $\phi \to \psi$ dice una cosa sola: **non si verifica il caso in cui $\phi$ è vera e $\psi$ è falsa**. 
> Si può leggere come una promessa: "se si verifica $\phi$, garantisco $\psi$". L'implicazione è falsa **se e solo se la promessa viene infranta**.

### Definizione della relazione di soddisfacimento $M \models \phi$

> [!hint] Cosa significa $\models$
> $$M \models p \iff M(p) = T$$
> In pratica una lettera $p$ è soddisfatta se il modello le assegna T

- $M \models \top$ per definizione, $\top$ è **sempre** soddisfatta da qualsiasi modello
- $M \not\models \bot$ invece **non** è mai soddisfatta

- $M \models \neg\,\phi \iff$ in pratica $M \not\models \phi$
- $M \models \phi \land \phi' \iff M \models \phi$ *e* $M \models \phi'$
- $M \models \phi \lor \phi' \iff M \models \phi$ *o* $M \models \phi'$
- $M \models \phi \to \phi' \iff M \models \phi$ *implica* $M \models \phi'$


> [!example] Esempio
> $\{p \mapsto F, q \mapsto T\} \models \top,\ \neg\,\bot,\ q,\ \neg\, p,\ q \lor p,\ q \land \neg\, p,\ p \to q$

---
## Concetti generali sulle logiche

Da qui in avanti smettiamo di parlare di _una_ formula in _un_ modello e iniziamo a parlare di **relazioni tra formule**, valide in tutti i modelli.
#### Conseguenza logica

> [!abstract] Definizione di **conseguenza logica**
> $$\phi_1, \dots, \phi_n \models \phi$$
> la formula $\phi$ è **conseguenza logica** di $\phi_1, \dots, \phi_n$ se, per ogni $M$, quando $M \models \phi_1, \dots, \phi_n$ allora anche $M \models \phi$

Se esiste anche un solo modello in cui le premesse sono vere e $\phi$ è falsa, la conseguenza non vale (quel modello si chiama **CONTROESEMPIO**).

> [!example] Esempi
>  - $p, q \models p \land q,\ p \lor q$
>  - $p \land q \models p \lor q$
>$\,$
>- $\alpha \models \beta \to \alpha$
>- $\alpha \to (\beta \to \gamma) \models (\alpha \to \beta) \to (\alpha \to \gamma)$
>- $\neg\alpha \to \neg\beta \models \beta \to \alpha$


> [!attention] Uso di $\models$
> Il simbolo $\models$ può essere usato per indicare:
> - un **modello** $M\models\phi$, esplicitando che $\phi$ è vera in quel modello
> - delle **formule** $\phi_1,\dots,\phi_n\models\phi$, indicando le conseguenze logiche
#### Tautologia / Validità

> [!abstract] Definizione di tautologia 
> Una formula $\phi$ che è conseguenza logica di nessuna formula (cioè è sempre vera in qualsiasi modello) è detta **tautologia**, e si scrive $$\models \phi \quad \text{si dice anche che 𝜙 è valida}$$ 

 > [!example] Esempi in logica proposizionale
 >  $\models \top,\ \neg\,\bot,\ p \to p,\ p \lor \neg p$

#### Dimostrazione per assurdo

> [!question] La dimostrazione per assurdo: di cosa?
> Noi qui parliamo di una tecnica per dimostrare una conseguenza logica tramite 3 punti:
> 1. **Supponi il contrario** della conclusione
>2. Mostra che così si arriva a una **contraddizione**
>3. Concludi che il contrario era impossibile

Vogliamo mostrare che$$\phi_1, \dots, \phi_n \models \phi$$ossia che la conclusione $\phi$ segue dalle premesse $\phi_1, \dots, \phi_n$.

Supponiamo il contrario, ovvero che$$\text{se } \phi_1, \dots, \phi_n, \neg\phi \models \bot \quad\text{allora}\quad \phi_1, \dots, \phi_n \models \phi$$$\bot$ non è soddisfatta da nessun modello. Dire che $\phi_1, \dots, \phi_n, \neg\phi \models \bot$ equivale quindi a dire che **non esiste alcun modello** che soddisfi tutte queste formule insieme.

Allora prendi un modello qualsiasi che soddisfa $\phi_1, \dots, \phi_n$. Non può soddisfare anche $\neg\phi$, altrimenti sarebbe un modello di tutte le formule insieme, e non ne esistono. Quindi non soddisfa $\neg\phi$, cioè soddisfa $\phi$. Questa è esattamente la definizione di $\phi_1, \dots, \phi_n \models \phi$.

> [!success] Conseguenza logica di premesse contraddittorie
> Nessun modello soddisfa insieme $\phi$ e $\neg\phi$, quindi la condizione "in ogni modello che soddisfa le premesse vale $\alpha$" è vera **per qualsiasi** $\alpha$. Questo è l'_ex falso quodlibet_: da una contraddizione segue tutto. È un caso di verità vacua, come per le implicazioni a premessa falsa.
#### Equivalenza logica

> [!abstract] Definizione
> Le formule $\phi$ e $\phi'$ sono **logicamente equivalenti** (si scrive $\phi \equiv \phi'$) se $\phi \models \phi'$ e $\phi' \models \phi$
>
>Due formule sono equivalenti se ciascuna è conseguenza dell'altra, cioè se **hanno gli stessi modelli** (sono vere esattamente negli stessi casi)

> [!example] Esempi in logica proposizionale
>- Legge di De Morgan: $\neg(p \lor q) \equiv (\neg p) \land (\neg q)$
>- $p \to q \equiv (\neg p) \lor q \equiv (\neg q) \to (\neg p)$

#### Soddisfacibilità

> [!abstract] Definizione
> La formula $\phi$ è **soddisfacibile** se $M \models \phi$ per qualche $M$

> [!example] Esempi in logica proposizionale:
  >- $\top$, $p$, $p \lor q$ sono soddisfacibili
  >- $\neg\top$, $\bot$, $p \land \neg p$ **non** sono soddisfacibili

> [!question] Che differenza c'è tra soddisfacibilità e validità?
> $\phi$ è valida se e solo se $\neg\phi$ non è soddisfacibile

> [!hint] Possiamo esprimere conseguenza ed equivalenza in termini di $\to$
>
>**Conseguenza logica**
>$$\phi_1, \dots, \phi_n \models \phi \iff\ \models (\phi_1 \land \dots \land \phi_n) \to \phi$$
>
>**Equivalenza logica (LE)**
>$$\phi \equiv \phi' \iff\ \models (\phi \to \phi') \land (\phi' \to \phi)$$
>> l'operatore $\leftrightarrow$ è talvolta aggiunto per indicare la LE ($\dots \models \phi \leftrightarrow \phi'$)

> [!note] Nota
> Questi fatti non valgono in generale, perché non tutte le logiche hanno l'operatore $\to$; valgono però in tutte le logiche che estendono la logica proposizionale, cioè in tutte le logiche standard.

## Calcolo di equivalenza logica e verifica di tautologia

> [!fail] Per sapere se $\phi \models \phi'$ dovresti controllare **tutti i modelli**. 
> Un modello è un'assegnazione di T/F alle lettere, e i modelli possibili sembrano troppi, quindi non potresti mai finire.

> [!hint] Idea chiave
> Il valore della formula dipende solo dalle lettere che contiene.
> Quindi, se $\phi$ e $\phi'$ usano insieme $n$ lettere, di un modello ti interessa solo cosa assegna a quelle $n$ lettere. I casi _davvero diversi_ sono $2^n$, un numero finito. È questo il senso di "i modelli significativi sono quelli che usano le variabili presenti in $\phi$ e $\phi'$".

> Come sapere se $\phi \models \phi'$? In pratica si tratta di costruire la **tavola di verità** di $\phi$ e $\phi'$

> [!example] Esempio
> **$p \to q \equiv \neg p \lor q$** 
> Ricorda che l'equivalenza richiede che le due formule abbiano gli stessi valori in ogni modello.
> 
> ![[Pasted image 20261210161900.png]]
>
>Le colonne di $p \to q$ e di $\neg p \lor q$ sono identiche in tutte e 4 le righe, quindi sono **equivalenti**.

> [!tip] **L'importanza della "conseguenza logica"**
> Un argomento analogo vale per verificare se $\models \phi$.
> Se riusciamo a mostrare che $\phi_1 \dots \phi_n \models \phi$ significa che sappiamo in un colpo solo che $\phi$ vale per un grande insieme di modelli (quelli in cui valgono $\phi_1 \dots \phi_n$)

### CNF (Conjunctive Normal Form)

> [!fail] Problemi
> La tavola funziona per la logica proposizionale perché i casi sono finiti. Ma ci sono due limiti:
>
>1. **Altre logiche** (come quella dei predicati) hanno modelli con universi infiniti, e la tavola non si può costruire. Serve un altro metodo: un **calcolo**, cioè regole per manipolare le formule passo passo, come quando semplifichi un'espressione algebrica. I sistemi deduttivi (slide 20 e seguenti) vanno in questa direzione.
>2. **Anche nella proposizionale** la tavola può diventare enorme.


**Ricorso alla CNF**

> [!quote] Una formula è in CNF quando è un **"E" di tanti "O"**

$$(p \lor \neg\, q) \land (r) \land (\neg\, p \lor q \lor s)$$
Le principali di un componente
- **Letterale**: una lettera ($p$) o la sua negazione ($\neg \,p$).
- **Clausola**: letterali collegati solo da $\lor$.
- **CNF**: clausole collegate solo da $\land$.

> [!question] A cosa serve?
> 
> Una CNF è valida se e solo se **ogni clausola è valida**, e una clausola è valida se e solo se contiene **una lettera e la sua negazione** ($a$ e $\neg\, a$), perché così non può mai essere tutta falsa.
>
>- $(p \lor \neg\, p \lor q)$ è valida.
>- $(p \lor q)$ non lo è (falsa con $p=F$, $q=F$).
>
Quindi, invece di scrivere la tavola di verità, riscrivi la formula in CNF e controlli le clausole.


##### Come si ottiene

1. **Elimina $\to$**: $\phi \to \psi \equiv \neg\phi \lor \psi$
2. **Porta le $\neg$ sulle lettere** (De Morgan): $\neg\,(\phi \land \psi) \equiv \neg\,\phi \lor \neg\psi$, $\neg(\phi \lor \psi) \equiv \neg\phi \land \neg\psi$, $\neg\,\neg\,\phi \equiv \phi$
3. **Distribuisci $\lor$ su $\land$**: $\phi \lor (\psi \land \chi) \equiv (\phi \lor \psi) \land (\phi \lor \chi)$


> [!example] Esempio
>
>$(p \land q) \to p$
>
>- Passo 1: $\neg(p \land q) \lor p$
>- Passo 2: $\neg p \lor \neg q \lor p$
>
>Una sola clausola con $p$ e $\neg p$, quindi la formula è **valida**.
>>[!attention] La trasformazione può far crescere la formula in modo esponenziale, quindi non è sempre una scorciatoia.

---

# Sistemi deduttivi

> [!abstract] Idea
> Finora, per sapere se una formula è vera in ogni caso, si usava la tavola di verità. Funziona, ma solo se i casi sono pochi e finiti. Serve un altro metodo, che funzioni sempre: **dimostrare la formula**, come in matematica.

> [!example] Esempio
>
>La validità può essere "dedotta" con un ragionamento simile a una dimostrazione:
>
>- $(a \land b \land c \land d \land e) \to c$ è vera, poiché a sinistra c'è una congiunzione che include la formula implicata
>- $\neg\,((a \land b \land c \land d \land e) \to c)$ è falsa
>- **ed una formula falsa IMPLICA qualsiasi formula**, quindi la formula intera è vera
>
>Sono stati usati degli **assiomi**: $\phi \land \phi' \to \phi$, $\neg\neg\top$, $\bot \to \phi$

## La nozione di deduzione logica

Si introduce una relazione di **deduzione** $\vdash$ (**turnstile**):

- $\phi_1, \dots, \phi_n \vdash \phi$ significa che $\phi$ può essere dedotta da $\phi_1, \dots, \phi_n$
- in particolare $\vdash \phi$ significa che $\phi$ può essere dedotta da nessuna formula

> [!question] Che differenza c'è tra implicazione semantica($\models$) e quella sintattica ($\vdash$)?
> - Quando si usa $\models$ , $\phi$ è **vera** quando le premesse lo sono
> - Quando si usa $\vdash$ , $\phi$ è **dimostrabile** dalle premesse
### Definire un sistema deduttivo

La relazione $\models$ si può definire in qualunque modo matematico. La relazione $\vdash$ invece si definisce sempre **costruttivamente**, cioè dicendo come costruire le cose dimostrabili, con due ingredienti:

1. **Assioma**: una formula dimostrabile per definizione, senza premesse. Forma: $\vdash \phi$.

2. **Regola**: un meccanismo per produrre nuove formule dimostrabili da altre già ottenute.
$$\frac{\vdash \phi_1 \quad \dots \quad \vdash \phi_n}{\vdash \phi}$$
> *(significa: $\phi$ vale se tutte le precondizioni $\phi_1, \dots, \phi_n$ valgono)*

> [!note] Nota
> Le formule negli assiomi e nelle regole sono spesso **schemi di formula**: contengono variabili come $\alpha, \beta, \gamma$ che possono essere sostituite da **qualunque formula**. Un solo schema rappresenta quindi infiniti assiomi concreti. 
> 
> Per esempio $\alpha \to (\beta \to \alpha)$ diventa, con $\alpha := p$, $\beta := q \land r$, la formula $p \to ((q \land r) \to p)$.

## Sistema deduttivo di Hilbert (logica proposizionale)

> [!abstract] Cos'è
> È un **gioco con regole** per dimostrare formule della logica proposizionale, senza usare tavole di verità. Ha solo:
>
>- tre **assiomi** (formule che puoi scrivere quando vuoi)
>- una **regola** (una mossa per ottenere nuove formule)

**SINTASSI MINIMALE**: $\phi ::= p \mid \neg\,\phi \mid \phi \to \phi$

**ASSIOMI**

- **A1**: $\vdash \alpha \to (\beta \to \alpha)\qquad$ 	se $\alpha$ è vera, resta vera anche aggiungendo un'altra ipotesi $\beta$
- **A2**: $\vdash (\alpha \to (\beta \to \gamma)) \to ((\alpha \to \beta) \to (\alpha \to \gamma))\qquad$se da $\alpha$ segue ($\beta$ implica $\gamma$), e da $\alpha$ segue $\beta$, allora da $\alpha$ segue $\gamma$
- **A3**: $\vdash (\neg\alpha \to \neg\beta) \to (\beta \to \alpha)\qquad$se negare $\alpha$ porta a negare $\beta$, allora $\beta$ porta ad $\alpha$

**REGOLA**

- **MP** (*Modus Ponens*):
$$\frac{\vdash \alpha \quad \vdash \alpha \to \beta}{\vdash \beta}$$
> [!quote] MP dice che se hai scritto $X$ e hai scritto $X \to Y$, puoi scrivere $Y$.

> [!attention] Attenzione
> Le parentesi non fanno parte del linguaggio: sono solo un modo per raggruppare le sotto-espressioni.

> [!important] Definizione di dimostrazione
> Dimostrare $\phi_1 \dots \phi_n \vdash \phi$ significa dimostrare
> $$\frac{\vdash \phi_1 \ \dots\ \vdash \phi_n}{\vdash \phi}$$
> cioè **derivare** $\vdash \phi$ sotto le assunzioni $\vdash \phi_1 \dots \vdash \phi_n$.

> [!example] Esempio di dimostrazione
> Dimostrare $\alpha \to \gamma,\ \gamma \to \beta \vdash \alpha \to \beta$.
> Cioè:
>
>$$\frac{\vdash \alpha \to \gamma \quad \vdash \gamma \to \beta}{\vdash \alpha \to \beta}$$
>
>Derivazione, passo per passo:
>
>- A1 (istanza): $\vdash (\gamma \to \beta) \to (\alpha \to (\gamma \to \beta))$
>- MP:
$$\frac{\vdash \gamma \to \beta \qquad \vdash (\gamma \to \beta) \to (\alpha \to (\gamma \to \beta))}{\vdash \alpha \to (\gamma \to \beta)}$$
>
>- A2 (istanza): $\vdash (\alpha \to (\gamma \to \beta)) \to ((\alpha \to \gamma) \to (\alpha \to \beta))$
>- MP:
$$\frac{\vdash \alpha \to (\gamma \to \beta) \qquad \vdash (\alpha \to (\gamma \to \beta)) \to ((\alpha \to \gamma) \to (\alpha \to \beta))}{\vdash (\alpha \to \gamma) \to (\alpha \to \beta)}$$
>
>- MP:
>$$\frac{\vdash \alpha \to \gamma \qquad \vdash (\alpha \to \gamma) \to (\alpha \to \beta)}{\vdash \alpha \to \beta}$$


## Caratteristiche del sistema di Hilbert

##### **CORRETTEZZA** (*soundness*) di $\vdash$ rispetto a $\models$

Se $\phi_1, \dots, \phi_n \vdash \phi$ allora $\phi_1, \dots, \phi_n \models \phi$
Cioè: le deduzioni derivate sono davvero conseguenze logiche!

##### **COMPLETEZZA** (*completeness*) di $\vdash$ rispetto a $\models$

Se $\phi_1, \dots, \phi_n \models \phi$ allora $\phi_1, \dots, \phi_n \vdash \phi$
Tutte le deduzioni che sono conseguenze logiche possono essere derivate!

##### **DECIDIBILITÀ**

Esiste un algoritmo che stabilisce se esiste una derivazione per $\phi_1 \dots \phi_n \vdash \phi$, cioè per
$$\frac{\vdash \phi_1 \ \dots\ \vdash \phi_n}{\vdash \phi}$$
(usando assiomi e regole e istanziandone le variabili), e che calcola tale derivazione.

---

# Logica dei predicati (del primo ordine)

> [!question] Cosa cambia dalla logica proposizionale?
> Con la logica proposizionale avresti tre lettere separate: $p$ = "tutti gli uomini sono mortali", $q$ = "Socrate è un uomo", $r$ = "Socrate è mortale". Ma $p, q \models r$ **non vale**, perché le lettere non hanno struttura interna e non si vede il legame tra "uomini", "Socrate" e "mortale".
>
> Serve un linguaggio che parli di **individui** (Socrate), di loro **proprietà** (essere uomo, essere mortale) e di **tutti/qualcuno**. È la logica dei predicati, detta anche **del primo ordine**.

> [!example] **Esempio 1**
>
>- Tutti gli uomini sono mortali, Socrate è un uomo. Quindi Socrate è mortale
> $$\models (\forall X(man(X) \to mort(X)) \land man(socrat)) \to mort(socrat)$$

> [!example] **Esempio 2**
>
>- Ogni studente è più giovane di qualche docente
>$$M \models (\forall X(stud(X) \to (\exists Y(instr(Y) \land younger(X, Y)))))$$

> [!abstract] Ingredienti rispetto alla logica proposizionale
>
>- quantificazione **universale** ($\forall$) ed **esistenziale** ($\exists$)
>- le formule atomiche non sono più solo simboli proposizionali $p, q, \dots$
>- ma sono **predicati applicati a termini** (`man/1`, `younger/2`, …)
>- i termini possono essere **variabili** ($X$) o **costanti** ($socrat$)

## Interpretazione

Riprendendo i due esempi:
![[Pasted image 20261211113500.png]]
**Come si interpreta la logica del primo ordine**

- il primo esempio è una tautologia **indipendentemente** dal significato di `man/1`, `mort/1` e della costante `socrat`, cioè indipendentemente dal modello $M$
- il secondo esempio è vero solo se $M$ è introdotto in modo opportuno, definendo come funzionano `stud/1`, `instr/1` e `younger/2`

> [!hint] Ricorda
> Una **tautologia** è una formula logica sempre vera per struttura (qualunque sia il valore delle parti che la compongono), mentre un **assioma** è un punto di partenza assunto per vero all'interno di una teoria per ricavarne altri risultati
## Sintassi

### Termini

Un termine $t$ su $(C, F)$ ha sintassi:
$$t ::= x \mid c \mid f(t_1, \dots, t_n)$$
- una **variabile** ($x, y, z, \dots$)
- una **costante** ($c, d, e, \dots \in C$)
- un **termine composto**: una funzione $n$-aria ($f \in F$) con $t_i$ termini come argomenti

Un termine produce un **individuo** nel dominio del discorso

> [!quote] Un termine indica un nome di individuo: una variabile ($X$) o una costante ($socrat$)

### Formule

Una formula $\phi$ su $(C, F, P)$ ha sintassi:
$$\phi ::= p(t_1, \dots, t_n) \mid \top \mid \bot \mid \neg\phi \mid \phi \land \phi \mid \phi \lor \phi \mid \phi \to \phi \mid \forall x\,\phi \mid \exists x\,\phi$$
- una **formula atomica**: un predicato $n$-ario ($p \in P$) con $t_i$ termini su $(C, F)$ come argomenti ($n$ può essere 0)
- una formula $\top, \bot, \neg\phi, \phi \land \phi, \phi \lor \phi, \phi \to \phi$ (come per le proposizioni)
- una **quantificazione universale** di $x$ in $\phi$
- una **quantificazione esistenziale** di $x$ in $\phi$

## Interpretazione: struttura di un modello

Un modello $M$ per formule su $(C, F, P)$ è del tipo $\langle A, \mathcal{C}, \mathcal{F}, \mathcal{P} \rangle$:

- $A$ è un universo **non vuoto** di valori concreti (gli *individui*)
- $\mathcal{C} : C \mapsto A$ associa a ogni costante un valore concreto
- $\mathcal{F} : F \mapsto (A^n \mapsto A)$ associa a ogni nome di funzione una funzione concreta
- $\mathcal{P} : P \mapsto (A^n \mapsto \{F, T\})$ associa a ogni nome di predicato un predicato concreto

**Comprensione**

Un modello specifico $M$ associa:

- un termine $t$ (una volta sostituite le sue variabili con valori concreti) a un **valore concreto**
- una formula atomica $p(t_1, \dots, t_n)$ a un **valore booleano**

## Esempio di modello: studenti e docenti

Formula: $M \models (\forall X(stud(X) \to (\exists Y(instr(Y) \land younger(X, Y)))))$

Segnatura: $C = \{\}$, $F = \{\}$, $P = \{stud/1,\ instr/1,\ younger/2\}$

**Modello $M = \langle A, \mathcal{C}, \mathcal{F}, \mathcal{P} \rangle$**

- $A = \{bravetti, rossi, omicini, bianchi, natali\}$
- $\mathcal{C} = \{\}$, $\mathcal{F} = \{\}$
- $\mathcal{P} = \{$
  - `stud(bravetti)=F`, `stud(rossi)=T`, `stud(omicini)=F`, `stud(bianchi)=T`, `stud(natali)=F`
  - `instr(bravetti)=T`, `instr(rossi)=F`, `instr(omicini)=T`, `instr(bianchi)=F`, `instr(natali)=T`
  - `younger(rossi,natali)=T`, `younger(natali,omicini)=F`, `younger(bianchi,bravetti)=T`, …
  - $\}$

## Esempio di modello: $M_P$, aritmetica di Peano

**Formule**

- costante $z$
- funzioni $s/1$, $+/2$, $*/2$ (in notazione infissa)
- predicati $>/2$, $=/2$ (in notazione infissa)

**Il modello $\langle A, \mathcal{C}, \mathcal{F}, \mathcal{P} \rangle$**

- $A$: l'insieme $\mathbb{N} = \{0, 1, 2, \dots\}$ dei numeri naturali
- $\mathcal{C}$ associa la costante $z$ a $0$
- $\mathcal{F}$ associa il nome di funzione $s/1$ alla funzione che calcola il successore, $+/2$ alla somma matematica (ad es. $s(z) + s(z)$ è associato a $2$), …
- $\mathcal{P}$ associa il nome di predicato $>/2$ al predicato "maggiore di" tra numeri

## Esempi di formule

**Queste relazioni di soddisfacimento valgono?**

I naturali non sono chiusi rispetto alla radice quadrata:

- $M_P \models \exists y\,\neg\exists x\,(x * x = y)$

Esistenza di un valore maggiore:

- $M_P \models \forall x\,\exists y\,(y > x)$

Di cosa parla la seguente?

- $M_P \models \forall q\,\exists p\,(p > q \land \forall x\,\forall y\,((x > s(z) \land y > s(z)) \to \neg(x * y = p)))$

> [!success] Commento
> - La prima vale (es. $y = 2$ non è un quadrato).
> - La seconda vale (basta prendere $y = x + 1$).
> - La terza dice che per ogni $q$ esiste un $p > q$ che non è prodotto di due numeri entrambi maggiori di 1, cioè **esistono numeri primi arbitrariamente grandi** (infinità dei numeri primi).

## Formule chiuse

### Variabili libere e legate

- l'occorrenza di una variabile $x$ in una formula $\phi$ è detta **legata** se si trova all'interno di un *binder* del tipo $\forall x$ o $\exists x$
- l'occorrenza di una variabile $x$ in una formula $\phi$ è detta **libera** se non è legata
- Esempio: in $p(x) \land \forall x(p(x) \lor c)$ l'occorrenza più a sinistra di $x$ è **libera**, quella più a destra è **legata**

### Formule chiuse

$\phi$ è una **formula chiusa** se non include occorrenze libere di variabili.

Si considerano solo formule chiuse, salvo diversa indicazione.

## Semantica della logica dei predicati

### Semantica (per formule chiuse)

Definizione della relazione di soddisfacimento $M \models \phi$:

- $M \models p(t_1, \dots, t_n) \iff M(p(t_1, \dots, t_n)) = T$
- $M \models \top$, $M \not\models \bot$
- $M \models \neg\phi \iff M \not\models \phi$
- $M \models \phi \land \phi' \iff M \models \phi$ *e* $M \models \phi'$
- $M \models \phi \lor \phi' \iff M \models \phi$ *o* $M \models \phi'$
- $M \models \phi \to \phi' \iff M \models \phi$ *implica* $M \models \phi'$
- $M \models \forall x\,\phi \iff$ *per ogni* $v \in A$ si ha $M \models \phi[v/x]$
- $M \models \exists x\,\phi \iff$ *esiste* $v \in A$ tale che $M \models \phi[v/x]$

dove $\phi[v/x]$ significa sostituire le **occorrenze libere** di $x$ in $\phi$ con $v$.

> [!note] Nota
> La definizione di $M \models \phi$ si basa sul verificare $M \models \phi'$ per (sotto)formule $\phi'$ che includono valori $v$ al posto delle variabili libere $x$.

### Definizione formale di $M(p(t_1, \dots, t_n))$

Ricorda: modello $M = \langle A, \mathcal{C}, \mathcal{F}, \mathcal{P} \rangle$

**$M()$ sulle formule atomiche**

- $M(p(t_1, \dots, t_n)) = \mathcal{P}(p)(M(t_1), \dots, M(t_n))$

**$M()$ sui termini $t$** (con le variabili $x$ sostituite da valori $v$)

- $M(v) = v$
- $M(c) = \mathcal{C}(c)$
- $M(f(t_1, \dots, t_n)) = \mathcal{F}(f)(M(t_1), \dots, M(t_n))$

## Conseguenza / Equivalenza, Validità / Soddisfacibilità

Stesse definizioni della logica proposizionale.

**Esempio di equivalenza logica**

- $\exists x\,\phi \equiv \neg\forall x\,\neg\phi$

**Una versione semplificata della logica dei predicati**

$$\phi ::= p(t_1, \dots, t_n) \mid \neg\phi \mid \phi \to \phi \mid \forall x\,\phi$$

(la semantica è la versione semplificata di quella vista prima)

## La validità in logica dei predicati è indecidibile!

### Indecidibilità del problema della validità

**Turing** e **Church** hanno dimostrato indipendentemente che:

- il problema $\models \phi$ è in generale **indecidibile** (su formule $\phi$ che usano l'uguaglianza e un altro predicato di arità almeno 2)

### Semi-decidibilità del problema della validità

Esiste una procedura che implementa $\models \phi$, per una $\phi$ generale, tale che:

- se $\models \phi$, viene fornita una risposta positiva in un tempo finito
- se $\not\models \phi$, la procedura **non termina**

La procedura consiste nel provare derivazioni in un sistema deduttivo (corretto e completo) in ordine di lunghezza crescente.

## Sistema deduttivo di Hilbert (logica dei predicati)

**Sintassi minimale**: $\phi ::= p(t_1, \dots, t_n) \mid \neg\phi \mid \phi \to \phi \mid \forall x\,\phi$

**Assiomi**

- quelli della logica proposizionale, e inoltre:
- $\vdash (\forall x\,\alpha) \to \alpha[t/x]$, con la condizione che nessuna variabile libera in $t$ diventi legata
- $\vdash \forall x(\alpha \to \beta) \to (\alpha \to \forall x\,\beta)$, con $x$ non libera in $\alpha$

**Regole**

- **Modus Ponens**:

$$\frac{\vdash \alpha \quad \vdash \alpha \to \beta}{\vdash \beta}$$

- **Generalizzazione universale**:

$$\frac{\vdash \phi}{\vdash \forall x\,\phi}$$

dove $\phi[t/x]$ significa sostituire le occorrenze libere di $x$ in $\phi$ con $t$.

Ad esempio, l'ultima regola può essere usata per derivare $\forall x\; p(x) \to (q(x) \to p(x))$ (nei passi *intermedi* delle derivazioni si lavora con formule aperte).

## Correttezza, completezza e indecidibilità

**Correttezza e completezza**

Si può dimostrare che $\vdash$ è ancora corretto e completo (**Gödel**):

> una formula è valida se e solo se ha una dimostrazione, cioè una derivazione

**Indecidibilità**

$\vdash$ è indecidibile (conseguenza dell'indecidibilità di $\models$).

