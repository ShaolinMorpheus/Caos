# Caos - Porto abbandonato, Gruppo 7

STATO: pronto

Primo dei tre luoghi nuovi. Stile C (cartoon dipinto, colori saturi e vivi, luce calda da sinistra in alto), niente contorni scuri, sprite su magenta pieno #FF00FF.
I 5 materiali del faro restano quelli gia disegnati e NON sono in questo gruppo.

## Sfondo
- porto-sfondo.webp: banchina di ciottoli e legno dopo la tempesta, barca rovesciata in alto, dettagli solo ai bordi, centro libero e uniforme. QUADRATO 1:1 (scelta utente del 6 dic: la mappa scorre un po' in orizzontale e un po' in verticale).

## Mare (coppia a/b, si alterna per animare l'onda)
- porto-mare-a.webp: onda piu avanti sui ciottoli, acqua verde scura.
- porto-mare-b.webp: onda ritirata, piu ciottoli bagnati visibili sopra la schiuma.
Stessa forma del bordo di schiuma, stessa inquadratura.

## Monumento: Torre dell'orologio del porto (5 fasi)
Stessa piattaforma rotonda di pietra, stessa inquadratura e stessa posizione in tutte le fasi: cambia solo la costruzione. Tutte le fasi sono state ottenute modificando la fase 1 rifatta (la prima fase 1 con piattaforma squadrata e stata scartata). Torre grande nel riquadro, come il faro della spiaggia.
- fase 1: rovina - base rotonda con macerie e travi rotte.
- fase 2: muro riparato, primo anello di pietra della torre.
- fase 3: torre a meta, con impalcature di assi e scala.
- fase 4: torre completa con tetto a punta, alloggio del quadrante VUOTO (cerchio scuro, niente vetro), senza impalcature. Nota: sulla piattaforma sono rimaste 2-3 travi di legno sciolte.
- fase 5: torre finita, quadrante di vetro ACCESO con lancette (niente numeri), segna l'ora.

## Oggetti nuovi (9 tesori del porto)
- gabbiano: gabbiano di legno, grigio-azzurro chiaro con becco giallo.
- cassa: cassa di legno scuro con fasce d'ottone e lucchetto dorato.
- timone: ruota del timone di legno con mozzo d'ottone (nei fori si vede il magenta, come il salvagente del gruppo 3).
- nodo: nodo marinaresco di corda di canapa.
- secchio: secchio di latta grigio-acciaio, ammaccato, con manico.
- lampione: testa di lampione di porto in ferro nero, vetro ambra.
- pesce: pesce azzurro-argento in una rete.
- borraccia: fiaschetta di cuoio marrone con tappo di sughero e cinghia.
- remo: remo incrociato con una pagaia, legno chiaro.

## Coperture (2)
- telo: tela di vela arrotolata beige, grande e piena, copre quasi tutto.
- rete: rete da pesca vuota, in grovigli beige - da stendere sopra un oggetto, si intravede qualcosa. (Un primo tentativo mostrava la rete sopra un salvagente: scartato, questa e solo la rete.)

## Misure rese (nota)
Il generatore rende le immagini nelle sue dimensioni: sfondo e oggetti 1600x1600 (sfondo quadrato 1:1 come richiesto, da ridimensionare a 2048x2048 / 384x384 in gioco), mare 2384x1008, torre 1920x1280. I rapporti richiesti (mare 2352x1568, torre 1100x994) non sono stati rispettati alla lettera: contenuti e inquadrature sono quelli richiesti, da ritagliare/ridimensionare in montaggio.

Caricate come `.b64` (base64, una riga): decodificare per ottenere il WebP originale a piena risoluzione.

## File
- `porto-sfondo.webp.b64` -> decodifica base64 = `porto-sfondo.webp` (1600x1600, 1002732 byte, sha256 ab00da9aea0240848914165a6902288b1162dbba796fe43098eb192948b9c29e)
- `porto-mare-a.webp.b64` -> decodifica base64 = `porto-mare-a.webp` (2384x1008, 462630 byte, sha256 66f99000e1c1b15057a4a2878205d460584f6a58e8f8782f1eee9956f17946f7)
- `porto-mare-b.webp.b64` -> decodifica base64 = `porto-mare-b.webp` (2384x1008, 589150 byte, sha256 a83f5389d08ca9ebe469070971eae690ccb93a21da698eb5ab4a6630b91b881c)
- `porto-torre-fase1.webp.b64` -> decodifica base64 = `porto-torre-fase1.webp` (1920x1280, 617146 byte, sha256 53c47092f8ad427392cdf24197f06f022f9b69fd016acd2284ed1182dc15c4fa)
- `porto-torre-fase2.webp.b64` -> decodifica base64 = `porto-torre-fase2.webp` (1920x1280, 636662 byte, sha256 d7f21ebd6de3e504c5f965332bfc0fd0d6bec0c0a3f7c960203610eabfdc588d)
- `porto-torre-fase3.webp.b64` -> decodifica base64 = `porto-torre-fase3.webp` (1920x1280, 535740 byte, sha256 11b4e08b41636ead76125956aed72712f2310f168dc5f041859b8fe6f0f30d9a)
- `porto-torre-fase4.webp.b64` -> decodifica base64 = `porto-torre-fase4.webp` (1920x1280, 453084 byte, sha256 7754528cc5387838db0c315487d8974df8a49ff8f06b3c773258d0533d6a5d8e)
- `porto-torre-fase5.webp.b64` -> decodifica base64 = `porto-torre-fase5.webp` (1920x1280, 479994 byte, sha256 27d459780f8a21e493975b50f08ff0d1ae69920c022d76bfd09c20d44831f108)
- `porto-oggetto-gabbiano.webp.b64` -> decodifica base64 = `porto-oggetto-gabbiano.webp` (1600x1600, 219670 byte, sha256 2e6860768afe89474653b91db2c2898269691e948d5b0eaa4de9fae02a5a716e)
- `porto-oggetto-cassa.webp.b64` -> decodifica base64 = `porto-oggetto-cassa.webp` (1600x1600, 260990 byte, sha256 b7fee3337132b9192c27710172298e0b79b46d4e21540e57059c517a28ba9b28)
- `porto-oggetto-timone.webp.b64` -> decodifica base64 = `porto-oggetto-timone.webp` (1600x1600, 219238 byte, sha256 2feb832d3996a08453d980a02250b395871af6ddf26fbb577e91b0d40435f8dd)
- `porto-oggetto-nodo.webp.b64` -> decodifica base64 = `porto-oggetto-nodo.webp` (1600x1600, 240608 byte, sha256 5598c45bfb85fd9f539bf84e052035f7878f39db130091ce3d7eb29cb8f657c2)
- `porto-oggetto-secchio.webp.b64` -> decodifica base64 = `porto-oggetto-secchio.webp` (1600x1600, 206234 byte, sha256 badb14844eb32f8fa431c5fe3f0d9811c98b3875ee83e966eabb9f7390353371)
- `porto-oggetto-lampione.webp.b64` -> decodifica base64 = `porto-oggetto-lampione.webp` (1600x1600, 163360 byte, sha256 fe794c755275e5f810bd3897445efddb5dcead1da85402846d94874922db6970)
- `porto-oggetto-pesce.webp.b64` -> decodifica base64 = `porto-oggetto-pesce.webp` (1600x1600, 252774 byte, sha256 6ac5c645c52fc84590ea64607214bce169cf6c31b399c1160447e03daf1ae9d8)
- `porto-oggetto-borraccia.webp.b64` -> decodifica base64 = `porto-oggetto-borraccia.webp` (1600x1600, 237810 byte, sha256 d3d5e04b1972ab45515343909abaf68aa9e2f59677c0f62f97e729f8ac16ea19)
- `porto-oggetto-remo.webp.b64` -> decodifica base64 = `porto-oggetto-remo.webp` (1600x1600, 151460 byte, sha256 2ac8eee17c0b4ec71d360d1e4591e37229cb5f655b027b570749521c92953b19)
- `porto-copertura-telo.webp.b64` -> decodifica base64 = `porto-copertura-telo.webp` (1600x1600, 294610 byte, sha256 fd4182c7c590bcfbb1f5971c7011705d3bc44c9560e420af1f3fad8d80d4e2b2)
- `porto-copertura-rete.webp.b64` -> decodifica base64 = `porto-copertura-rete.webp` (1600x1600, 411454 byte, sha256 1624afc519c58f1f80741f727ab4911245f5ae96534166066f4c30f86d1a57b8)

## Elenco file
- LEGGIMI.md (questo file)
- porto-sfondo.webp.b64
- porto-mare-a.webp.b64
- porto-mare-b.webp.b64
- porto-torre-fase1.webp.b64
- porto-torre-fase2.webp.b64
- porto-torre-fase3.webp.b64
- porto-torre-fase4.webp.b64
- porto-torre-fase5.webp.b64
- porto-oggetto-gabbiano.webp.b64
- porto-oggetto-cassa.webp.b64
- porto-oggetto-timone.webp.b64
- porto-oggetto-nodo.webp.b64
- porto-oggetto-secchio.webp.b64
- porto-oggetto-lampione.webp.b64
- porto-oggetto-pesce.webp.b64
- porto-oggetto-borraccia.webp.b64
- porto-oggetto-remo.webp.b64
- porto-copertura-telo.webp.b64
- porto-copertura-rete.webp.b64

In attesa dell'ok dell'utente. Dopo l'ok: Gruppo 8 Scogliera.
