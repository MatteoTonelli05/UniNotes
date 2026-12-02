## Inference Tasks nei Modelli Generativi

> [!question] Cosa sono le **Inference Tasks** (attività di inferenza)?
> Sono i compiti concreti che un modello di AI o machine learning già addestrato svolge su dati nuovi per produrre un risultato, o, come una previsione, una risposta, una classificazione o una decisione

> [!abstract] Idea di fondo 
> In un modello generativo con strutture nascoste (alberi sintattici, categorie, sequenze di stati) l'**inferenza** consiste nel ricostruire la struttura nascosta a partire da una stringa osservata $\mathbf{w}$, considerando **tutti i modi possibili** in cui il modello può generarla.
> $$\text{Inferenza significa ricostruire ciò che non osseriviamo}$$

> [!example] Modelli e strutture nascoste
> 
> - **PCFG** **(Probabilistic Context-Free Grammar)**: inferenza = parsing, ovvero dato una frase si identifica l'albero sintattico più probabile con cui la frase è stata generata
> 
> - **Mixture of BOW**: inferenza = classificazione del testo, determinare la categoria più probabile di un testo
> 
> - **HMM**: inferenza = POS tagging, ovvero trovare la sequenza di categorie generanti più probabile

### Attività di inferenza nei modelli generativi

> [!info] Tre Task Principali
> 
> 1. **PROBABILITÀ DELLA STRINGA OSSERVATA** (_likelihood_): calcolare la probabilità totale che il modello generi una certa stringa osservata $w$. $$P(\mathbf{w}) = \sum_{S} P(S, \mathbf{w})$$
> 2. **MAP** (_Maximum A Posteriori_): trovare la struttura nascosta più probabile data $\mathbf{w}$. $$S' = \arg\max_{S} P(S, \mathbf{w})$$
> 3. **DISTRIBUZIONE  A POSTERIORI**: ottenere la distribuzione di probabilità su **tutte le possibili strutture nascoste**, considerando come dato osservato la frase \(w\).$$P(S \mid \mathbf{w}) = \dfrac{P(S, \mathbf{w})}{P(\mathbf{w})}$$

> [!note] Nota
> - La posteriore può essere **marginalizzata** su una sola componente della struttura (es. _filtering_ sull'ultimo stato di un HMM).


> [!abstract] Algoritmi associati (PCFG / HMM)
> 
> - **MAP**: PCYK / Viterbi, complessità $O(n^3)$ / $O(n)$
> - **$P(\mathbf{w})$**: Inside / Forward, complessità $O(n^3)$ / $O(n)$
> - **Posteriore**: $P(S,\mathbf{w})$ diviso $P(\mathbf{w})$, quindi si appoggia a Inside / Forward
> - **Filtering**: solo HMM, Forward normalizzato, $O(n)$
> > [!tip] Per l'HMM $O(n)$ vale con numero di stati fissato.

### PCFG

#### Esempio: parsing di "I can fish"

> [!example] Grammatica
> 
>![[Pasted image 20261202113614.png]]
> 
> Due alberi generano $\mathbf{w}$:
> 
> - $T_1$ (`can` modale, `fish` verbo): $P(T_1) = 1 \cdot 0.4 \cdot 0.4 \cdot 0.2 \cdot 0.3 \cdot 0.1 = 0.00096$
> - $T_2$ (`can` verbo, `fish` nome): $P(T_2) = 1 \cdot 0.4 \cdot 0.4 \cdot 0.8 \cdot 0.01 \cdot 0.6 \cdot 0.3 = 0.0002304$
> 
> **Likelihood**: $P(\mathbf{w}) = 0.00096 + 0.0002304 = 0.0011904$
> 
> **MAP**: $T_1$
> 
> **Posteriore**: $P(T_1\mid\mathbf{w}) = 0.00096/0.0011904 \approx 0.80645$, $P(T_2\mid\mathbf{w}) \approx 0.19355$

> [!fail] Problema
> Il numero di alberi possibili cresce in modo esponenziale con la lunghezza della frase.
> Usiamo per questo motivo degli algoritmi per rendere tutto più efficiente
> - **Probabilistic Cocke-Younger-Kasami (PCYK)** per trovare l'albero più probabile;
> - **Inside algorithm** per calcolare le probabilità complessive.
#### Forma normale di Chomsky (CNF)

Come accade per l'algoritmo CYK, anche le sue versioni probabilistiche, **PCYK** e **Inside**, richiedono che la grammatica probabilistica (PCFG) sia espressa in **Forma Normale di Chomsky (CNF)**.

> [!hint] Ricorda
> Una PCFG \((V,\Sigma,P,S,D)\) è in Forma Normale di Chomsky se tutte le produzioni hanno una delle seguenti forme:
>
>- \(A \rightarrow BC\ [p]\), dove \(A\), \(B\) e \(C\) sono variabili non terminali;
>- \(A \rightarrow a\ [p]\), dove \(A\) è una variabile e \(a\) è un simbolo terminale.
>
>Inoltre, per ogni PCFG consistente \(G\) tale che \(P_G(\varepsilon)=0\), esiste una PCFG equivalente \(G'\) in Forma Normale di Chomsky.

> [!example] PCFG in CNF usata per gli esempi
> 
> ![[Pasted image 20261202120232.png]]
> 
> > [!attention] Genera frasi ambigue come _fall leaves fall_ e _I can fish and they can salt_.

#### PCYK (MAP)

> [!abstract] L'obiettivo dell'algoritmo è individuare l'albero sintattico che genera la frase \(w\) con probabilità massima:
>$$ T'=\arg\max_{T\in Tree_G(w)} P_G(T) $$
>L'algoritmo **Probabilistic Cocke-Younger-Kasami (PCYK)** esegue il compito di inferenza **Maximum A Posteriori (MAP)**.

Per descrivere il funzionamento dell'algoritmo viene introdotto l'insieme $Tree_G(t_i,t_{i+1},...,t_j)$
Indica l'insieme di tutti gli alberi sintattici che:
- hanno come radice una qualsiasi variabile $A$ (non necessariamente il simbolo iniziale $S$);
- generano la sottostringa composta dalle parole comprese tra $t_i$ e $t_j$

> [!example] "fall leaves fall"
> 
>![[Pasted image 20261202122858.png|571]]
>L'algoritmo è uguale al backpointing, con qualche aggiunta.
>
>1. La probabilità viene sempre calcolata come:
>$$P = P(\text{produzione}) \times P(\text{sottoalbero sinistro}) \times P(\text{sottoalbero destro})$$
>
>2. Teniamo i **keep backpointers** alla coppia di **variabili** che genera il sotto-albero con la **massima probabilità**

#### Inside (likelihood)

L'algoritmo **Inside** esegue il compito di inferenza relativo alla **probabilità della stringa osservata** (_observed string probability inference task_).

> [!question] Che differenza c'è dal PCYK?
> Si tratta, anche in questo caso, di una variante probabilistica dell'algoritmo **CYK**. 
> A differenza del PCYK, **non sono necessari i backpointer**, poiché l'obiettivo non è ricostruire l'albero sintattico più probabile, ma calcolare la probabilità complessiva della frase.

> [!abstract] Stessa struttura di PCYK, ma al posto del $\max$ si **somma**
>  ogni variabile $A$ di una cella è associata a $\sum_{T \in Tree_G(t_i..t_j):\ root(T)=A} P_G(T)$


> [!example]
> ![[Pasted image 20261202131511.png]]

> [!tip] Posteriore su PCFG 
> Con Inside si ottiene $P(\mathbf{w})$, poi $P(T\mid\mathbf{w}) = P_G(T)/P_G(\mathbf{w})$ per ogni albero.

### Mixture of BOW

> [!example] Consideriamo come esempio la frase: *"Heavy rain continued to pound"*
> Il modello prevede due possibili categorie (**Business** e **Wrather**)
> Calcoliamo quindi le probabilità congiunte
> - $P(Business,\mathbf{w}) = 5.76\cdot10^{-9}$
> - $P(Weather,\mathbf{w}) = 6.4512\cdot10^{-9}$
>
>Calcoliamo quindi:
> - Probabilità complessiva della frase $P(\mathbf{w}) = P(w)=P(Business,w)+P(Weather,w) = 1.22112\cdot10^{-8}$
> - **MAP**: _Weather_
> - **Posteriore**: $P(Business\mid\mathbf{w}) \approx 0.4717$, $P(Weather\mid\mathbf{w}) \approx 0.5283$

> [!note] Nessun algoritmo speciale 
> Il numero di categorie è **fisso**, quindi basta calcolare $P(Categ,\mathbf{w})$ per ogni categoria e sommare/massimizzare.

#### Teorema di Bayes e Naïve Bayes

> [!hint] Ricorda
> $$P(A, B) = P(A)P(B|A)$$
> > [!quote] In pratica la probabilità che capitino sia A che B equivale alla probabilità che accada A per la probabilità che accata B dato A

##### Bayes

Poiché $P(Categ,\mathbf{w}) = P(Categ)\,P(\mathbf{w}\mid Categ)$: $$P(Categ\mid\mathbf{w}) = \frac{P(Categ)\,P(\mathbf{w}\mid Categ)}{P(\mathbf{w})}$$ 
In generale: $P(Hypoth\mid obs) = \dfrac{P(Hypoth)\,P(obs\mid Hypoth)}{P(obs)}$

Con
- **Prior** $P(Hypoth)$: distribuzione prima dell'osservazione, determinata direttamente dai parametri del modello.
- **Posterior** $P(Hypoth\mid obs)$: distribuzione dopo l'osservazione.

> [!example] Nell'esempio precedente
> $$P(Business)=0.6\qquad P(Weather)=0.4$$
> Queste sono le probabilità iniziali delle due categorie.
> Dopo aver osservato la frase "Heavy rain continued to pound" si ottiene invece la distribuzione a posteriori:
>$$P(Business|w)\approx0.4717 \qquad P(Weather|w)\approx0.5283$$
>**Quindi l'osservazione modifica la nostra convinzione iniziale.**

##### Naïve Bayes

> [!abstract] Idea
> Con $\mathbf{w}=t_1\dots t_{N+1}$ e $t_{N+1}=\langle EOS\rangle$: 
>$P(w|Categ)$ può essere scomposta come prodotto delle singole parole:$$P(w\mid Categ)=\prod_{i=1}^{N+1} P(t_i\mid Categ)$$ dove ogni parola viene considerata indipendente dalle altre
>> Il termine **Naïve** deriva proprio dall'ipotesi semplificativa che tutte le parole siano generate indipendentemente una dall'altra.

> [!attention] Le parole dipendono dal contesto.
> Quindi l'assunzione spesso non è realistica, nonostante ciò funziona bene per la classificazione.
> La Mixture of BOW infatti può generare frasi sbagliate, ma può comunque essere molto efficace nel classificare una frase in una categoria.

$$P(Categ\mid\mathbf{w}) = \frac{P(Categ)\prod_{i=1}^{N+1} P(t_i\mid Categ)}{P(\mathbf{w})}$$ 
> Su $M$ feature: $P(Hypoth\mid o_1..o_M) = \dfrac{P(Hypoth)\prod_i P(o_i\mid Hypoth)}{P(o_1..o_M)}$


> [!note] Modelli Generativi vs discriminativi
> La differenza sta nell'addestramento, in cui 
> - il modello **generativo** impara $P(x,label)$, cioè come i dati vengono prodotti
> - il modello **discriminativo** impara $P(label,x)$, cioè la relazione tra dato e categoria
>
> Per cui i modelli discriminativi come la Logistic Regression sarà più specializzato nella classificazione rispetto ad un generativo.

### HMM e Terminating HMM

> [!hint] Ricorda
> Un modello HMM: $$(Q,\Sigma,\delta,O,\pi)$$
>dove:
>
>- $Q$ è l'insieme degli stati nascosti;
>- $\Sigma$ è l'insieme delle osservazioni;
>- $\delta$ rappresenta le probabilità di transizione tra stati;
>- $O$ rappresenta le probabilità delle osservazioni;
>- $\pi$ rappresenta la distribuzione iniziale degli stati.

> [!example] Modello Sunny/Rainy con ombrello
> - Stati $Q=\{Sunny, Rainy\}$, osservazioni $\Sigma=\{true, false\}$ (ombrello sì/no)
> - Iniziale $\pi$: $Sunny=.7$, $Rainy=.3$
> - Transizioni $\delta$: $S\to S=.8$, $S\to R=.2$, $R\to R=.6$, $R\to S=.4$
> - Emissioni $O$: 
> 	- $Sunny$: $true=.2$, $false=.8$; 
> 	- $Rainy$: $true=.9$, $false=.1$
> 
> Stringa $\mathbf{w}=$ `true false true true`.
> 
> ![[Pasted image 20261202162655.png]]

#### Probabilità di generazione

La sequenza di osservazioni che andiamo a prendere è $w =$ `true false true true`, e si può prendere come possibile sequenza di stati nascosti
$$Seq = Sunny \rightarrow Sunny \rightarrow Rainy \rightarrow Rainy $$
dobbiamo quindi calcolare la probabilità che il modello abbia seguito quella sequenza di stati e abbia prodotto quelle osservazioni:
$$P(Seq,w)=P(Seq)P(w\mid Seq)$$

> [!info] Probabilità di generazione 
> $$P(Seq,\mathbf{w}) = P(Seq)\,P(\mathbf{w}\mid Seq) = P(Seq)\prod_i P(o_i\mid Categ_i)$$ Con $Seq = Sunny\to Sunny\to Rainy\to Rainy$:
> 
> - $P(Seq) = 0.7\cdot0.8\cdot0.2\cdot0.6 = 0.0672$
> - $P(Seq,\mathbf{w}) = 0.0672\cdot0.2\cdot0.8\cdot0.9\cdot0.9 = 0.00870912$

> [!note] Lunghezza delle sequenze $Seq(\mathbf{w})$ = sequenze di stati con $|Seq| = N(\mathbf{w})$.
> 
> - **HMM**: $N(\mathbf{w}) = |\mathbf{w}|$
> - **Terminating HMM**: $N(\mathbf{w}) = |\mathbf{w}| + 1$, per il token finale $o_{N+1} = \langle EOS\rangle$
> 
> Nell'esempio $|Seq(\mathbf{w})| = 2^4 = 16$ sequenze possibili.

> [!question] Task sull'esempio
> 
> - **MAP**: $Seq' = \arg\max_{Seq} P(Seq,\mathbf{w}) = Sunny\to Sunny\to Rainy\to Rainy$ (Viterbi)
> - **Likelihood**: $P(\mathbf{w}) = 0.036094$ (Forward)
> - **Posteriore** di $Seq'$: $0.00870912/0.036094 \approx 0.24129$. Il prior era $0.0672$: l'osservazione lo alza.
> - **Filtering**: $P(Sunny\mid\mathbf{w}) \approx 0.224525$, $P(Rainy\mid\mathbf{w}) \approx 0.775475$

> [!tip] Prefissi $Seq(o_1..o_i)$ = sequenze di lunghezza $i$ che generano il prefisso $o_1..o_i$. Probabilità incrementale dell'esempio: $0.14 \to 0.0896 \to 0.016128 \to 0.00870912$.

#### Viterbi (MAP)

> [!abstract] Idea Una cella per osservazione; in ogni cella ogni stato $Categ$ ha $$Viterbi(o_1..o_i, Categ) = \max_{Seq \in Seq(o_1..o_i):\ last(Seq)=Categ} P(Seq, o_1..o_i)$$ cioè la probabilità della **miglior sequenza che termina in $Categ$**.
> 
> - **Cella 1**: $\pi(Categ)\cdot O(o_1\mid Categ)$
> - **Celle successive**: $\max_{Categ'}\big[Viterbi_{i-1}(Categ')\cdot\delta(Categ'\to Categ)\big]\cdot O(o_i\mid Categ)$
> - **Backpointer** allo stato predecessore che dà il massimo.
> - Alla fine: massimo sull'ultima cella, poi **traceback**.
> - Analogo di PCYK, $O(n)$.

> [!example] Celle su `true false true true`
> 
> - **R**: .27 → .0162 → .016128 → **.00870912**
> - **S**: .14 → .0896 → .014336 → .00229376

> [!note] Passi di Viterbi (max sui predecessori, poi emissione)
> 
> - **Cella 2**, R: $\max(.27\cdot.6=.162,\ .14\cdot.2=.028)\cdot.1 = .0162$ (backpointer a R)
> - **Cella 2**, S: $\max(.27\cdot.4=.108,\ .14\cdot.8=.112)\cdot.8 = .0896$ (backpointer a S)
> - **Cella 3**, R: $\max(.0162\cdot.6=.00972,\ .0896\cdot.2=.01792)\cdot.9 = .016128$ (backpointer a S)
> - **Cella 3**, S: $\max(.0162\cdot.4=.00648,\ .0896\cdot.8=.07168)\cdot.2 = .014336$ (backpointer a S)
> - **Cella 4**, R: $\max(.016128\cdot.6=.0096768,\ .014336\cdot.2=.0028672)\cdot.9 = .00870912$ (backpointer a R)
> - **Cella 4**, S: $\max(.016128\cdot.4=.0064512,\ .014336\cdot.8=.0114688)\cdot.2 = .00229376$ (backpointer a S)
> 
> **Traceback**: si parte dallo stato con probabilità massima nell'ultima cella (R, $.00870912$) e si seguono i backpointer: $R_4 \leftarrow R_3 \leftarrow S_2 \leftarrow S_1$, cioè $Sunny\to Sunny\to Rainy\to Rainy$.

> [!success] Risultato $Seq' = Sunny\to Sunny\to Rainy\to Rainy$ con $P(Seq',\mathbf{w}) = 0.00870912$.
> 
> - HMM: $P(Seq',\mathbf{w}) = \max_{Categ} Viterbi(o_1..o_N, Categ)$
> - Terminating HMM: $\max_{Categ} Viterbi(o_1..o_N, \langle EOS\rangle, Categ)$
> 
> Interpretazione: con un prior alto su Sunny (.7), osservazione `false` e transizioni rare, un solo `true` non basta a passare a Rainy; ne servono **due consecutivi**.

#### Forward (likelihood)

> [!abstract] Idea Come Viterbi, ma con **somma** al posto del $\max$ (analogo di Inside, niente backpointer): $$Forward(o_1..o_i, Categ) = \sum_{Seq \in Seq(o_1..o_i):\ last(Seq)=Categ} P(Seq, o_1..o_i) = P(o_1..o_i, Categ)$$
> 
> - **Cella 1**: $\pi(Categ)\cdot O(o_1\mid Categ)$
> - **Celle successive**: $\Big[\sum_{Categ'} Forward_{i-1}(Categ')\cdot\delta(Categ'\to Categ)\Big]\cdot O(o_i\mid Categ)$
> - $O(n)$.

> [!example] Celle su `true false true true`
> 
> - **R**: .27 → .019 → .04194 → **.02799**
> - **S**: .14 → .176 → .02968 → **.008104**

> [!note] Passi della Forward (somma sui predecessori, poi emissione)
> 
> - **Cella 2**, R: $(.27\cdot.6 + .14\cdot.2)\cdot.1 = .19\cdot.1 = .019$
> - **Cella 2**, S: $(.27\cdot.4 + .14\cdot.8)\cdot.8 = .22\cdot.8 = .176$
> - **Cella 3**, R: $(.019\cdot.6 + .176\cdot.2)\cdot.9 = .0466\cdot.9 = .04194$
> - **Cella 3**, S: $(.019\cdot.4 + .176\cdot.8)\cdot.2 = .1484\cdot.2 = .02968$
> - **Cella 4**, R: $(.04194\cdot.6 + .02968\cdot.2)\cdot.9 = .0311\cdot.9 = .02799$
> - **Cella 4**, S: $(.04194\cdot.4 + .02968\cdot.8)\cdot.2 = .04052\cdot.2 = .008104$

> [!success] Risultato
> 
> - HMM: $P(\mathbf{w}) = \sum_{Categ} Forward(o_1..o_N, Categ) = 0.02799 + 0.008104 = \mathbf{0.036094}$
> - Terminating HMM: $\sum_{Categ} Forward(o_1..o_N, \langle EOS\rangle, Categ)$

#### Filtering

> [!abstract] Definizione Posteriore **marginalizzata sull'ultimo stato**: la credenza sullo stato attuale dati osservazioni **presenti e passate**. $$P(Categ\mid o_1..o_i) = \frac{Forward(o_1..o_i, Categ)}{\sum_{Categ'} Forward(o_1..o_i, Categ')}$$
> 
> - Si calcola con i risultati di Forward, normalizzando per $P(o_1..o_i)$.
> - Definita su **qualsiasi prefisso** di lunghezza $i$.

> [!example] Sull'esempio ($P(\mathbf{w})=0.036094$)
> 
> - $P(Rainy\mid\mathbf{w}) = 0.02799/0.036094 \approx 0.775475$
> - $P(Sunny\mid\mathbf{w}) = 0.008104/0.036094 \approx 0.224525$

> [!note] Smoothing Il filtering **non usa** le osservazioni future $o_{i+1}..o_{N}$. Il **smoothing** usa passato, presente e futuro: ad esempio, su osservazioni rumorose di posizione produce una traiettoria stimata più liscia.

#### Forward normalizzato

> [!abstract] Idea Variante di Forward che calcola il filtering **in modo incrementale**: in ogni cella $i$, dopo il calcolo, si **normalizzano** le probabilità degli stati: $$P(Categ\mid o_1..o_i) = \frac{Forward(o_1..o_i, Categ)}{P(o_1..o_i)}$$
> 
> - Il divisore usato nella cella $i$ (somma delle probabilità degli stati) è $P(o_i\mid o_1..o_{i-1})$.
> - Idea della dimostrazione: normalizzare con questo divisore le probabilità ottenute dalla cella $i-1$ già normalizzata restituisce proprio la posteriore della cella $i$.
> - Il nome _filtering_ indica che si conserva solo l'informazione probabilistica essenziale del passato.

> [!tip] Proprietà utili
> 
> - **Stabilità numerica**: evita l'underflow delle probabilità che si moltiplicano.
> - $P(\mathbf{w})$ si ricostruisce moltiplicando i divisori di normalizzazione di tutte le celle.
> - **Predizione**: prima di considerare $o_{i+1}$, la somma $\sum_{Categ'} P(Categ'\mid o_1..o_i)\,\delta(Categ'\to Categ)$ dà la probabilità dello stato al passo $i+1$ (es. se domani sarà Sunny o Rainy).

> [!example] Esempio completo di Forward normalizzato Sull'esempio `true false true true` (probabilità normalizzate, valori arrotondati):
> 
> - **Cella 1**: non normalizzato R $.27$, S $.14$, divisore $.41$ $\to$ R $\approx .6585$, S $\approx .3415$
> - **Cella 2**: R $.019$, S $.176$, divisore $.195$ $\to$ R $\approx .0974$, S $\approx .9026$
> - **Cella 3**: R $.04194$, S $.02968$, divisore $.07162$ $\to$ R $\approx .5856$, S $\approx .4144$
> - **Cella 4**: R $.02799$, S $.008104$, divisore $.036094$ $\to$ R $\approx .7755$, S $\approx .2245$
> 
> I divisori sono $P(o_i\mid o_1..o_{i-1})$ e il loro prodotto **telescopa** in $P(\mathbf{w})$: $.41 \cdot \frac{.195}{.41} \cdot \frac{.07162}{.195} \cdot \frac{.036094}{.07162} = .036094$.
> 
> **Predizione** (applicando le transizioni alla cella 4 prima di vedere $o_5$): $P(Sunny_5) = .2245\cdot.8 + .7755\cdot.4 \approx .4898$, $P(Rainy_5) \approx .5102$.

### Corrispondenze PCFG ↔ HMM

> [!info] Cosa corrisponde a cosa
> 
> - **MAP**: PCYK ↔ Viterbi (entrambi con $\max$ e backpointer)
> - **$P(\mathbf{w})$**: Inside ↔ Forward (entrambi con somma)
> - **Struttura inferita**: albero sintattico ↔ sequenza di stati
> - **Tabella DP**: sottostringhe $(i,j)$ ↔ prefissi $i$

