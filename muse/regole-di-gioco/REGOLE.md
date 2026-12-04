MAREA
Regole di gioco — proposta da approvare
Gioco mobile verticale 9:19,5  •  Stile C: cartoon dipinto, colori saturi, luce del tramonto
Documento breve da dare a chi programma il prototipo

# In breve: la grafica è finita, le regole sono il pezzo che manca

Di Marea esistono la schermata, i 17 oggetti, le coperture, le due posizioni dell'onda, le due pose del granchio, la barca e il faro in cinque fasi di costruzione — tutto approvato. Non esiste ancora codice, e soprattutto non è mai stato definito il giro di gioco: come si scava, dove va un oggetto trovato, quando la partita finisce, che cosa si vince.
Questo documento chiude quel vuoto con una proposta completa e giocabile, costruita solo con i pezzi già disegnati: non serve altra grafica per partire. Le regole sono proposte, non decisioni già prese: in fondo c'è l'elenco breve delle scelte da confermare prima che chi programma inizi.

| Il gioco in una riga: Scava nella spiaggia, consegna i materiali al faro e i tesori alla barca, prima che la marea risalga e copra tutto. |
| --- |


# La schermata e i pezzi che esistono già

La schermata è unica e verticale, vista dall'alto leggermente inclinata. Ogni zona ha già, per come è disegnata, un ruolo naturale nel gioco:

| IN ALTO — Promontorio e faro | Il traguardo. Mostra i progressi: parte rovina e si ricostruisce fase dopo fase, fino ad accendersi. |
| --- | --- |
| AL CENTRO — Spiaggia dopo la tempesta | Il campo di gioco, la parte più grande. Qui si scava tra mucchietti di sabbia e alghe. |
| IN BASSO — Mare e barca a remi | Il mare è l'orologio della partita: l'onda sale e scende. La barca è il contenitore dei tesori raccolti. |


## I 17 oggetti, in quattro gruppi

- Materiali per il faro (5): asse di legno con chiodi, pietra squadrata grigio-azzurra, rotolo di corda, lastra di vetro verde acqua, mattone rosso.
- Relitti e tesori (9): conchiglia rosa, stella marina arancione, bottiglia con messaggio, lanterna d'ottone, ancora arrugginita, salvagente bianco e rosso, barilotto, bussola dorata, stivale di gomma giallo.
- Coperture (2 tipi): due mucchietti di sabbia (nascondono quasi tutto l'oggetto) e due ciuffi di alghe (coprono in parte: un pezzo dell'oggetto si intravede).
- Creatura (1): un granchio rosso in due pose, chele aperte e chele chiuse: oggi è decorativo, nelle regole proposte diventa parte del gioco.
Regola grafica che resta valida anche nel gioco: niente contorni scuri, colori vivi e saturi, ogni oggetto con forma e colore ben diversi dagli altri, riconoscibile anche piccolo e mezzo coperto.

# Il giro di gioco proposto, passo per passo

- Si comincia. La spiaggia si presenta con i mucchietti di sabbia e i ciuffi di alghe sparsi sulla sabbia. Sotto le coperture ci sono gli oggetti della partita — e alcuni mucchietti vuoti.
- Si scava con un tocco. Il giocatore tocca un mucchietto: la sabbia si sposta e l'oggetto sotto si scopre. Sotto le alghe l'oggetto si intravede già in parte, quindi lo scavo è più facile da scegliere.
- Si consegna trascinando. L'oggetto scoperto si trascina con il dito alla sua destinazione: i materiali salgono al faro, i tesori scendono nella barca. In alternativa, per chi fatica a trascinare: tocca l'oggetto, poi tocca la destinazione.
- Ogni consegna si vede subito. Ogni materiale consegnato fa avanzare la costruzione del faro. Ogni tesoro consegnato resta visibile nella barca e vale punti.
- La marea è il tempo. Intanto l'onda avanza e si ritira (le due fasce di mare già disegnate). A fine partita l'alta marea sale più in alto e copre i mucchietti rimasti: quello che è ancora sotto la sabbia, per questa partita è perso.
- Si chiude e si riparte. La partita finisce quando il giocatore ha consegnato il materiale della spiaggia oppure quando l'alta marea copre tutta la spiaggia. Poi si passa alla spiaggia successiva.

| Perché funziona: Nessun nemico, nessuna vita da perdere, nessun game over secco: la pressione è solo l'acqua che sale. È il ritmo giusto per partite brevi da telefono, da aprire molte volte. |
| --- |


## Durata e ritmo consigliati per il primo prototipo

- Partita breve, indicativamente 2–4 minuti: una spiaggia, una marea. Il valore esatto si fissa giocando la prima versione.
- Feedback immediato a ogni azione: sabbia che si sposta allo scavo, oggetto che «vola» o scorre alla destinazione, suono e piccolo movimento del faro a ogni materiale consegnato.
- Pausa automatica se il giocatore esce dalla schermata: la marea si ferma con lui.

# Due destinazioni, mai ambigue

La scelta più importante delle regole è anche la più semplice: ogni oggetto ha un solo posto giusto, e il posto si capisce dalla natura dell'oggetto. I materiali servono a costruire, quindi vanno in alto, al faro. I tesori non servono al faro, quindi vanno in basso, nella barca — che nella scena originale era già pensata come il posto «dove si mettono gli oggetti».

| Oggetto | Destinazione | Effetto della consegna |
| --- | --- | --- |
| Pietra squadrata | Faro | Avvia la fase 22: muretto riparato, torre che inizia a salire |
| Asse di legno con chiodi | Faro | Completa la fase 22: impalcature montate |
| Mattone rosso | Faro | Fase 23: torre arrivata in cima, senza lanterna |
| Rotolo di corda | Faro | Fase 24: cima e ringhiera pronte, lanterna montata ma spenta |
| Lastra di vetro verde acqua | Faro | Fase 25: il vetro va nella lanterna e il faro si accende |
| Conchiglia, stella marina, bottiglia, lanterna d'ottone | Barca | Tesoro a bordo: punti e collezione visibile in barca |
| Ancora, salvagente, barilotto, bussola, stivale giallo | Barca | Tesoro a bordo: punti e collezione visibile in barca |
| Mucchietti di sabbia e alghe | Restano sulla spiaggia | Sono coperture da scavare, non oggetti da raccogliere |
| Granchio rosso | Resta sulla spiaggia | Si muove e disturba: vedi la sezione dedicata |

Nota onesta sul conteggio: le fasi del faro sono cinque compresa la rovina iniziale (21), quindi i passaggi visivi sono quattro. La tabella li usa tutti senza inventare fasi nuove: pietra e asse condividono la fase 22 (il muretto e le impalcature sono lo stesso cantiere) e il vetro, quinto materiale, fa scattare l'accensione. Se in futuro si vorrà un passaggio per materiale, servirà una sesta immagine intermedia: non è necessaria per il prototipo.
Destinazione sbagliata: Se un oggetto viene trascinato alla destinazione sbagliata, torna indietro da solo con un piccolo scuotimento: niente penalità, niente punteggio perso. L'errore deve insegnare, non punire.

# Le quattro migliorie che trasformano la scena in un gioco


## 1. La marea è un meccanismo, non solo un'animazione

Le due fasce di mare (onda avanti, onda indietro) esistono già. Usarle come orologio visivo costa poco e cambia tutto: durante la partita l'onda oscilla normalmente; quando il tempo sta per finire, la riva sale un po' a ogni oscillazione e i mucchietti più vicini all'acqua spariscono per primi, sommersi. Il giocatore capisce che deve sbrigarsi guardando l'acqua, senza bisogno di un conto alla rovescia scritto.
- Gli oggetti sommersi non sono persi per sempre: la marea successiva li riporta su un'altra spiaggia. Niente frustrazione definitiva.
- Una scelta vera nasce da sola: scavare prima vicino all'acqua (oggetti a rischio) o in alto (oggetti al sicuro)?

## 2. Il granchio deve fare qualcosa

Oggi il granchio è un disegno in due pose. Nel gioco proposto si muove lentamente sulla spiaggia e, ogni tanto, sposta un mucchietto di sabbia o ricopre un oggetto già scoperto ma non ancora consegnato. Così la spiaggia cambia sotto le mani del giocatore e le due pose servono davvero: chele aperte quando sta per spostare qualcosa (il giocatore è avvisato), chele chiuse quando cammina.
- Il giocatore può toccare il granchio per farlo ritirare verso la riva per qualche secondo: un gesto divertente, mai violento.
- Il granchio non ruba oggetti già consegnati: faro e barca sono zone sicure.

## 3. Mucchietti-esca: scavare deve essere una scelta

Se ogni mucchietto nascondesse un oggetto, scavare sarebbe solo una lista da spuntare in ordine. Con più mucchietti che oggetti — alcuni vuoti, con dentro al massimo un sassolino o un frammento di conchiglia non raccoglibile — ogni scavo ha un piccolo rischio: il tempo della marea speso per niente. È la differenza tra un passatempo e un gioco.
- Prima spiaggia: pochi esca, per imparare. Spiagge successive: esca in aumento (vedi progressione).
- Le alghe aiutano a scegliere: sotto un ciuffo si intravede qualcosa, quindi un'alga non è mai un esca totale.

## 4. Progressione tra le partite: il faro è il traguardo lungo

Una singola partita è breve; il senso di avanzamento lo dà il faro, che resta costruito tra una partita e l'altra. Ogni spiaggia mette in palio soprattutto il materiale che serve alla fase successiva, più un numero variabile di tesori. In cinque spiagge il faro si accende: è il primo vero traguardo del gioco, raggiungibile in poche sessioni brevi.

| Spiaggia | Materiale in palio | Difficoltà |
| --- | --- | --- |
| 1 — La prima marea | Pietra | Pochi mucchietti, 1–2 esca, granchio fermo o lentissimo, marea lenta |
| 2 — Relitti bassi | Asse di legno | Qualche mucchietto in più, granchio che cammina |
| 3 — Dopo la burrasca | Mattone | Più esca, marea un po' più veloce |
| 4 — La corda perduta | Rotolo di corda | Granchio che ricopre gli oggetti scoperti |
| 5 — Il vetro della lanterna | Lastra di vetro | Marea più veloce, più esca: alla consegna il faro si accende |
| Dopo il faro acceso | Tesori e materiali ripetuti | Spiagge libere: più oggetti sepolti (prima spunta un pezzo, poi tutto coperto), granchio più veloce |


# Vittoria, fine partita e punteggio

- Vittoria: la spiaggia è superata quando il suo materiale viene consegnato al faro, anche se restano tesori da raccogliere: il giocatore può restare a scavare finché la marea glielo permette, o chiudere e passare avanti.
- Fine per marea: quando l'alta marea copre l'ultimo mucchietto, la partita si chiude da sola. I tesori già in barca restano acquisiti; il materiale non consegnato tornerà con la marea successiva. Non esiste una schermata di sconfitta.
- Punteggio: ogni tesoro in barca vale punti; i materiali non danno punti ma costruzione, che vale di più. Un piccolo bonus se la spiaggia viene completata con tutti i tesori prima dell'alta marea.
- Collezione: la collezione dei tesori trovati (i 9 relitti) si conserva tra le partite: vedere la barca riempirsi nel tempo è la ricompensa visiva, insieme al faro che cresce.

# Cosa migliorare, in ordine di priorità


| Priorità | Miglioramento | Perché |
| --- | --- | --- |
| P0 — Prima di programmare | Definire e approvare le regole (questo documento) | Senza giro di gioco, chi programma dovrebbe inventarlo: meglio deciderlo prima, sulla carta |
| P0 — Prima di programmare | Destinazioni doppie: materiali al faro, tesori in barca | È lo scopo di ogni ritrovamento; senza, gli oggetti sono solo da trovare e basta |
| P1 — Nel prototipo | Marea come orologio visivo della partita | Dà urgenza e ritmo usando solo le due fasce d'onda già approvate |
| P1 — Nel prototipo | Granchio attivo che sposta e ricopre | La spiaggia smette di essere ferma; le sue due pose diventano animazione utile |
| P1 — Nel prototipo | Mucchietti-esca in numero crescente | Scavare diventa una scelta con un rischio, non una lista da spuntare |
| P2 — Dopo la prima prova | Progressione in 5 spiagge fino al faro acceso | Dà un traguardo lungo a partite brevi; si bilancia solo giocando |
| P2 — Dopo la prima prova | Suoni, vibrazione leggera allo scavo e alla consegna | Rinforzano i gesti principali; vanno provati, non decisi sulla carta |
| P2 — Tecnica, al primo montaggio | Verifica di risoluzione e scontorno magenta | Vedi le note tecniche qui sotto: si controlla in minuti, ma prima di montare tutto |


# Note tecniche per chi programma

- Risoluzione della spiaggia: la spiaggia vuota (file 18) è stata resa a 1008×2128, non ai 1440×3120 richiesti per il formato 9:19,5. Va deciso al montaggio se accettarla così (stesso rapporto, risoluzione minore) o rifarla: sul telefono si verifica a schermo intero, non a tavolino.
- Aloni magenta: gli sprite sono stati consegnati su fondo magenta pieno #FF00FF. Allo scontorno possono restare sottili aloni rosa sui bordi: vanno controllati sul primo montaggio, soprattutto sugli oggetti chiari appoggiati sulla sabbia chiara (salvagente bianco e rosso, bottiglia, lastra di vetro).
- Dove sono i file: le grafiche definitive stanno nel repository ShaolinMorpheus/Caos, solo nella cartella muse/, nei gruppi approvati: oggetti gruppi 1–4 (con le versioni corrette v2 dove indicate), scena gruppo 5 (fasce di mare 20a/20b nella versione v4), faro gruppo 6 (fasi 21–25). Le versioni superate non vanno montate.
- Faro: il faro va mostrato sempre nella stessa inquadratura e posizione: cambia solo la fase di costruzione. Le cinque fasi sono state derivate dalla stessa immagine apposta per tenere rocce e inquadratura identiche.

# Decisioni da confermare prima di programmare

Sei scelte brevi. Con queste risposte, le regole sono chiuse e chi programma può iniziare dal giro di gioco senza dover inventare nulla:
1.  Durata e materiale — il materiale va consegnato entro la stessa partita (proposta: sì) o può restare in un inventario tra partite?
2.  Gesto di consegna — trascinamento come gesto principale, con tocco + tocco come alternativa (proposta: entrambi).
3.  Oggetti sommersi — gli oggetti sommersi dall'alta marea tornano alla spiaggia successiva (proposta: sì, nessuna perdita definitiva).
4.  Ordine di costruzione — il vetro come quinta e ultima consegna che accende il faro, con pietra e asse che condividono la fase 22 (proposta: sì).
5.  Punteggio — tesori a punti con collezione permanente dei 9 relitti (proposta: sì); valore dei punti da fissare giocando.
6.  Suoni — suoni e vibrazione leggera solo su scavo e consegna, disattivabili (proposta: sì, da provare nel prototipo).

| Prossimo passo consigliato: Il prototipo da costruire è uno solo: una spiaggia giocabile con scavo, consegne doppie, marea che sale e granchio attivo. Tutto il resto — progressione completa, punteggio fine, suoni — viene dopo averlo giocato. |
| --- |
