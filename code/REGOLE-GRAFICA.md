# Vertigo VR · Direzione artistica delle tappe

Queste otto regole valgono per ogni tappa nuova o rifatta. La priorità va alle superfici che il ciclista può raggiungere e vedere da vicino dal Quest 3 o 3S. Il riferimento per gli interni di Venezia è la vista dal manubrio.

1. **Assegna un materiale a ogni superficie.** Prima di modellare, elenca gli elementi visibili lungo ogni variante e dai un nome al materiale e alla finitura. Separa, per esempio, la fibra del tappeto dalla bordatura, il marmo dalle fughe e il metallo dal vetro. Preferisci scansioni adatte di Megascans o altre librerie di provenienza nota. Registra autore, licenza e scala. Usa procedurali originali per ornamenti e superfici fantastiche.
2. **Costruisci la risposta PBR.** Conserva albedo priva di luci impresse, normali tangenti coerenti, rugosità, occlusione ambientale e metallizzazione per i conduttori. Per il tessuto considera la luce radente, per le pietre lucidate la variazione della lucidatura. Mantieni i canali di dati in spazio lineare e decodifica il colore una volta sola.
3. **Lavora in metri.** Una unità equivale a un metro. Parti dall’area fisica della scansione. Orienta UV, venature e trama sul manufatto. Mantieni costante la scala durante le curve. Varia i motivi, l’usura e la tinta in modo coerente con l’uso della superficie. Filtra le ripetizioni fini a distanza.
4. **Dai spessore alla geometria.** Modella profili, smussi, pieghe e dettagli che influenzano il contorno. Dove si incontrano due rivestimenti, ritaglia il supporto o condividi il bordo. Evita facce sovrapposte, superfici quasi coincidenti e duplicati tra i livelli di dettaglio. Mantieni lo spazio utile per manubrio e ciclisti.
5. **Precalcola la luce in Blender.** Usa le geometrie della scena per ricavare luce ambientale, occlusione, primo rimbalzo e contributo delle sorgenti locali. Separa i componenti mobili da quelli fissi. Allinea i campioni al sistema di coordinate del gioco e rigenerali quando cambiano architettura, quota o sorgenti luminose.
6. **Integra riflessi e contatti.** Attenua i riflessi con la rugosità e mantienili coerenti tra gli occhi. Prevedi contatti per ruote, pilastri e oggetti vicini, luce di ritorno e zone d’ombra. Distingui nel resoconto le approssimazioni dai riflessi tracciati sulla scena.
7. **Ottimizza per Quest.** Riusa istanze e materiali, compatta i canali, usa atlanti o texture array con mipmap, LOD e visibilità per settori. Tieni i dettagli fini vicino al giocatore. Limita la memoria residente, il numero di campionamenti e le luci dinamiche. Preserva silhouette, orizzonte stabile e leggibilità del percorso.
8. **Rivedi da vicino e in movimento.** Prima di intervenire, esamina le immagini disponibili e i punti critici da fermo, in curva e durante i salti. Salvo diverse indicazioni dell’utente, dopo le modifiche percorri entrambe le varianti, osserva i materiali a velocità ridotta e al limite di gioco, verifica sfarfallio, cambi di LOD, collisioni, luce e comfort in stereo. Distingui sempre simulazione e prova su visore. Se la prova viene omessa, dichiaralo.

## Venezia · Materiali delle tappe 28 e 29

Per Ca’ del Vento e il Teatro delle Maschere il gioco combina tessuti con ornamenti originali, profili geometrici, riflessi approssimati e illuminazione ambientale precalcolata a cinque altezze. I motivi dei tappeti si chiamano Doge e Fenice.

- [Velour Velvet](https://polyhaven.com/a/velour_velvet) e [Rough Linen](https://polyhaven.com/a/rough_linen), fotografia di colormass ed elaborazione di Rico Cilliers.
- [Marble 01](https://polyhaven.com/a/marble_01), [White Plaster 02](https://polyhaven.com/a/white_plaster_02) e [Metal Plate 02](https://polyhaven.com/a/metal_plate_02), Rob Tuytel.
- [Worn Plaster Wall](https://polyhaven.com/a/worn_plaster_wall), Dimitrios Savva.

Le sei sorgenti di [Poly Haven](https://polyhaven.com/license) sono CC0. Il gioco usa anche le scansioni Quixel Megascans già presenti nel progetto, Wooden Planks (`udrmdjmdy` e `slmmdesk`), Rough Sandstone Rock (`xffjdcs`) e Stone Wall (`uk3lfbyfw`). La licenza CC0 delle risorse Poly Haven non si estende alle risorse Quixel.

Le indicazioni di scala delle sorgenti e la codifica dei canali sono conservate nella procedura di generazione. La scena usa due texture array per combinare colore e occlusione, normali XY, rugosità e metallizzazione. I riflessi delle finestre e delle sorgenti luminose sono approssimazioni basate sulla direzione di osservazione.

## Venezia · Tappa 30 · Il respiro di Murano

La corte e la fornace aggiungono tre scansioni [Poly Haven CC0](https://polyhaven.com/license) all’atlante delle tappe 28 e 29. I metadati originali forniscono la scala.

| Superficie | Risorsa | Autore | Lato della scansione |
| --- | --- | --- | --- |
| Mattoni dei moli e della vetreria | [Red Brick 03](https://polyhaven.com/a/red_brick_03) | Rob Tuytel | 1 m |
| Selciato e banchine | [Cobblestone Floor 05](https://polyhaven.com/a/cobblestone_floor_05) | Rob Tuytel | 2 m |
| Tronchi e rami | [Bark Willow 02](https://polyhaven.com/a/bark_willow_02) | Charlotte Baglioni | 2,15 m |

Albedo e occlusione condividono una texture array. Normali tangenti OpenGL, rugosità e metallizzazione ne occupano una seconda. Le botti usano legno e cerchi metallici distinti. La pista si separa in due nastri di vetro colorato, con bordi in ottone e filamenti procedurali. Le sezioni dei due rami seguono la quota delle ruote. I colletti delle bocche di fuoco, le murrine, la balena e il guscio trasparente sono geometrie originali.

Blender calcola la luce diffusa su cinque quote, con occlusione della scena statica, un rimbalzo approssimato e sei sorgenti nelle fornaci. Le ombre del sole sono proiettate da una mappa statica separata. Il vetro usa la posizione di ciascun occhio per il riflesso radente. Acqua e finestre simulano i riflessi con un modello semplificato di cielo e facciate. Gli oggetti animati restano esclusi dal calcolo statico.

Per questa pubblicazione la regola 8 si limita all’esame dei riferimenti prima dell’intervento. Collaudo in movimento e verifica sul visore omessi su richiesta.

## Venezia · Tappa 31 · Il mercato del pesce

Alle scansioni in uso nelle altre tre tappe veneziane si aggiungono due materiali [Poly Haven CC0](https://polyhaven.com/license). L’atlante usa albedo, normali OpenGL, occlusione, rugosità e metallizzazione.

| Superficie | Risorsa | Autore | Lato della scansione |
| --- | --- | --- | --- |
| Tende pieghettate dei pescivendoli | [Fabric Pattern 07](https://polyhaven.com/a/fabric_pattern_07), variante col_1 | Rob Tuytel | 40 cm |
| Banchi, pontili, alberi e fasciame del galeone | [Wood Table 001](https://polyhaven.com/a/wood_table_001) | Dimitrios Savva e Rico Cilliers | 1,5 m |

La loggia riprende il selciato, il marmo e i mattoni. Le squame, le pieghe delle fauci, il corallo e le superfici iridescenti sono procedurali. L’apertura delle mascelle usa la distanza percorsa dal ciclista e mantiene fissi i bordi esterni. Le conchiglie e i cavallucci d’oro hanno profili e suoni distinti.

Blender calcola la luce diffusa della scena fissa a cinque altezze. Nei pressi delle fauci lo shader modula la luce in base all’apertura. Riflessi e caustiche sono approssimati. Gli elementi animati sono esclusi dalla mappa solare statica. I banchi hanno due livelli di dettaglio e i tratti di galleria vengono caricati per settori.

Per la regola 8 si sono usati i riferimenti già disponibili. Nessuna prova del gioco o verifica in visore dopo le modifiche, su richiesta.

## Dalla 32 alla 100 · Le meraviglie

Dalla 32 alla 40 i percorsi alternano slalom, inseguimenti, salti e passaggi su due quote. La 34 e la 38 offrono due scelte indipendenti. La 33, la 35, la 37 e la 39 non hanno bivi. Le tre tappe in laguna scendono dolcemente. I tratti al luna park hanno variazioni locali di pendenza. Fra la 41 e la 50 ci sono tratti senza bivi, quattro salti consecutivi sui dadi, due scelte indipendenti fra le carte e fra i forzieri, e una corsa senza salti nel caveau. Dalla 51 si mantengono i tracciati precedenti.

Le colonne della tabella indicano il lato alto e il numero di rampe fisse. I salti comandati dal giocatore sono liberi. Dal quarto obiettivo si attiva la festa al traguardo. Il movimento di petali, porte, zampe e fantasmi dipende dai metri che mancano all’incontro. Le cabine restano verticali mentre la ruota gira. Le aste dei cavalli corrono ai lati dei passaggi e le sagome dei piccoli premi cambiano con l’ambientazione.

### Materiali

Le texture qui sotto sono scansioni [Poly Haven CC0](https://polyhaven.com/license) di Rob Tuytel. Sono integrate con i materiali veneziani già elencati, le geometrie della collezione di Vertigo e le superfici procedurali. I canali contengono albedo, occlusione, normali OpenGL, rugosità e metallizzazione.

| Risorsa | Lato | Impiego |
| --- | --- | --- |
| [Coast Sand 01](https://polyhaven.com/a/coast_sand_01) | 15 m | Sabbia e deserto |
| [Grass Path 2](https://polyhaven.com/a/grass_path_2) | 1 m | Sentieri e manti erbosi |
| [Brown Mud 03](https://polyhaven.com/a/brown_mud_03) | 1,3 m | Terra battuta |
| [Asphalt 02](https://polyhaven.com/a/asphalt_02) | 3 m | Piste e piazzali |
| [Snow 02](https://polyhaven.com/a/snow_02) | 2 m | Banchisa e paesaggi polari |
| [Rusty Metal 02](https://polyhaven.com/a/rusty_metal_02) | 1 m | Strutture metalliche |

### Geometria e luce

La sezione del percorso e la superficie di contatto usano le stesse distanze lungo la curva. Le strisce di bordo terminano sul profilo della strada. I modelli delle tappe esistenti sono riposizionati rispetto alle nuove stazioni. Gli oggetti ricorrenti condividono mesh e materiali. I dettagli fini vengono attenuati con la distanza.

La luce indiretta è precalcolata in Blender su tre strati per tappa, seguendo la discesa. I campioni comprendono occlusione, un rimbalzo approssimato e contributi delle sorgenti locali. Gli specchi del caleidoscopio stimano la facciata riflessa dalla direzione di ciascun occhio. Le riflessioni non includono ogni oggetto della scena. Le ombre di contatto delle ruote sono dinamiche.

### Scenografie delle tappe 32–40

I profili, gli ornamenti e le animazioni aggiunti in queste nove scene sono originali. I materiali riusano le mappe esistenti, con intarsi, damasco, tessere e luci delle finestre generati nello shader. La sezione stradale fornisce la distanza dal bordo esterno in metri. In questo modo le fasce decorative seguono variazioni di larghezza e bivi. I riflessi sull’acqua e sul vetro stimano il cielo e le facciate circostanti.

| Tappa | Cosa osservare dal manubrio |
| --- | --- |
| 32 | Gigli, farfalle e prismi in vetro colorato con profili metallici |
| 33 | Botteghe con tende a righe, fiori, ringhiere e merletti sospesi |
| 34 | Spettatori mascherati, lanterne, damasco e riflessi nel canale |
| 35 | Templi sulle rupi, bandiere e fiamme sopra i binari |
| 36 | Mongolfiere al tramonto, catenarie illuminate e intarsi a stella |
| 37 | Coppe di gelato, ruote di arancia e tessuto a quadretti |
| 38 | Roseto, selle decorate e festoni di seta |
| 39 | Palazzi al neon, frecce luminose e dischi volanti |
| 40 | Vetrate a piombo, lampadari, pipistrelli e velluto viola |

La luce delle sorgenti locali è integrata nel calcolo di Blender con attenuazione e ostacoli. Per gli aloni si usa una sola passata additiva per settore illuminato, con verifica della profondità. I piccoli dettagli usano distanze di visibilità più corte. I nuovi modelli con varianti di dettaglio condividono la stessa trasformazione tra le due viste.

### Controlli delle tappe 32–40

Per la revisione del luna park e delle ultime tre tappe veneziane il playground locale usa il motore WebGL del gioco in Edge. Una prima percorrenza documenta le scene precedenti. Le successive usano traiettorie diverse, raccolta dei premi, salti volontari e velocità fino a 55 km/h. Ogni giro registra sei inquadrature per tappa. Le ultime due serie includono due render da posizioni separate di 64 mm in un punto di ciascuna tappa.

Il controllo dei dati legge i vertici, le UV e gli indici dei modelli richiamati, incluse le varianti di dettaglio, e decodifica le 69 mappe della libreria di materiali. Queste prove su PC non misurano il comfort o le prestazioni su Quest. Il collaudo di questa revisione riguarda solo le tappe 32–40.

### Dal circo alla biblioteca · Tappe 41–50

Ogni tappa ha un profilo altimetrico e un oggetto da raccogliere. La medaglia luminosa indica i cinque bersagli. Con quattro centri parte la festa al traguardo. Il tabellone della 42 conta le stelle durante la corsa. Porte, palette, coperchi e fasci di luce si aprono con l’avvicinarsi della bici, anche a bassa velocità.

Le mesh e i motivi decorativi sono originali. I materiali di base riutilizzano le scansioni e le scale indicate nella sezione Materiali. Aggiungiamo bordi e ricami in coordinate metriche, smalto per i dadi, feltro per le carte, ottone e acciaio per la camera blindata, legno per le pedine, pietra per le torri, carta e inchiostro per i libri. Sulla 49 il riflesso dell’acqua è una stima del cielo con onde procedurali. Le luci fisse, le geometrie statiche e i percorsi aggiornati entrano nel calcolo in Blender. Le parti mobili sono escluse dal calcolo statico.

Nel playground WebGL su PC, una percorrenza di riferimento precede gli interventi. Le due serie di confronto usano i comandi della bici, velocità variabile fino a 55 km/h, salti volontari e i due rami dove presenti. Sei viste per giro e due camere distanti 64 mm in un punto per tappa permettono di rivedere il percorso. I test su PC non misurano il comfort o le prestazioni su un visore fisico.

### Itinerari

| Tappa | Attraversamento | Ramo alto | Salti |
| --- | --- | --- | --- |
| 32 | Murano. Le vetrate si aprono petalo per petalo davanti alla bici. | Destra | 3 |
| 33 | Burano. Segui i gomitoli fra le case e passa sotto le zampe del gatto. | — | 1 |
| 34 | Carnevale. Attraversa il sipario e scegli un occhio per ognuna delle due maschere. | Destra, due volte | 2 |
| 35 | Ottovolante. Gareggia a fianco dei vagoni fra le fauci del drago. | — | 4 |
| 36 | Ruota panoramica. Attraversa le cabine sospese al tramonto. | Sinistra | 1 |
| 37 | Tazze pazze. Serpeggia tra le zollette e insegui i biscotti sotto il tè che scende. | — | 0 |
| 38 | Carosello. Gira intorno ai due baldacchini e raccogli i ferri dei cavalli. | Destra, due volte | 2 |
| 39 | Autoscontro. Colpisci le auto contrassegnate per prendere velocità e salta attraverso la bobina. | — | 1 |
| 40 | Casa degli spettri. Segui le chiavi fra occhi, porte scorrevoli e fantasmi. | Destra | 1 |
| 41 | Tendone. Sali verso i trapezi e supera le fauci del leone. | Sinistra | 2 |
| 42 | Flipper. Accendi le stelle passando fra le palette mobili. | — | 2 |
| 43 | Castello di carte. Scegli cuori o picche due volte. | Sinistra × 2 | 0 |
| 44 | Roulette. Segui la pallina fra anelli e pianeti. | — | 1 |
| 45 | Dadi. Salta fra le nuvole ed entra nel sei. | — | 4 |
| 46 | Caveau. Sfila tra le ruote dentate e le porte circolari. | — | 0 |
| 47 | Tavolo degli eroi. Supera il drago di giada e i cavalieri. | Destra | 1 |
| 48 | Fortezza. Sorvola i bastioni insieme alle viverne. | Sinistra | 2 |
| 49 | Baia dei denti. Sfuggi alle mascelle dei forzieri. | Destra × 2 | 1 |
| 50 | Biblioteca. Esci dalla sala di lettura tra libri e origami. | Sinistra | 1 |
| 51 | Segui le bolle nel collo di una bottiglia e scappa sul vetro. | Destra | 3 |
| 52 | Passa tra le torri sulla diagonale e scegli il lato del re. | Sinistra | 2 |
| 53 | Apri la volta delle foglie e supera le rune della foresta. | Destra | 2 |
| 54 | Entra nelle gallerie del formaggio e insegui il topo nella dispensa. | Sinistra | 2 |
| 55 | Sfreccia fra i bracci del mulino e salta la macina. | Destra | 1 |
| 56 | Raggiungi la volta del forno mentre il pane sale sopra la pista. | Sinistra | 2 |
| 57 | Attraversa le colate di cacao sulle due tavolette sospese. | Destra | 2 |
| 58 | Segui la vite di zucchero e salta da un bastoncino al successivo. | Sinistra | 3 |
| 59 | Corri tra le linguette giganti e sfila sotto le lattine volanti. | Destra | 2 |
| 60 | Passa sotto la traversa, corri sulla rete e attraversa il pallone. | Sinistra | 2 |
| 61 | Entra nel canestro dal fianco, attraversa la retina e decolla dal tabellone. | Destra | 2 |
| 62 | Scegli il bordo della buca e infila le pale giganti sul green. | Sinistra | 3 |
| 63 | Attraversa il piatto della racchetta e salta oltre la rete di fondo. | Destra | 1 |
| 64 | Corri lungo le cuciture della palla e attraversa il guantone. | Sinistra | 2 |
| 65 | Entra nel tunnel dei birilli, segui la sfera e prova lo strike. | Destra | 3 |
| 66 | Prendi la sponda, attraversa le stecche e scavalca la buca. | Sinistra | 2 |
| 67 | Sfida i bolidi ai box e cerca il varco sotto i semafori. | Destra | 3 |
| 68 | Corri su tasti d’avorio e passa sotto il coperchio del pianoforte. | Sinistra | 3 |
| 69 | Attraversa la campana della tromba e scegli una canna d’ottone. | Destra | 2 |
| 70 | Segui i solchi del disco e passa sotto la puntina. | Sinistra | 2 |
| 71 | Infila la cruna, segui il filo e schiva i bottoni. | Destra | 2 |
| 72 | Pedala sulle pieghe dei tetti mentre gli origami prendono il volo. | Sinistra | 2 |
| 73 | Tuffati nel quadro e segui le gocce di vernice lungo il telaio. | Destra | 3 |
| 74 | Passa fra i fotogrammi e salta oltre la bobina in movimento. | Sinistra | 2 |
| 75 | Taglia il canyon attraverso i ponti naturali di arenaria rossa. | Destra | 3 |
| 76 | Scorri fra gli obelischi e apri il triangolo della piramide. | Sinistra | 2 |
| 77 | Scendi di terrazza in terrazza seguendo le ruote dei canali. | Destra | 2 |
| 78 | Segui il panda nel bosco con le volte di bambù intrecciato. | Sinistra | 2 |
| 79 | Passa sotto le lamelle dei funghi giganti e insegui le spore luminose. | Destra | 2 |
| 80 | Vola da una cella all’altra nel tunnel esagonale dell’alveare. | Sinistra | 3 |
| 81 | Scegli una pinna e attraversa gli spruzzi delle balene. | Destra | 2 |
| 82 | Sotto le gru sospese, entra nelle casse aperte del porto. | Sinistra | 2 |
| 83 | Infila le campate di ferro e corri accanto alle luci del treno. | Destra | 3 |
| 84 | Attraversa la corona della turbina e passa sotto le pale. | Sinistra | 2 |
| 85 | Tra le ruote dentate il pendolo segna il salto della lancetta. | Destra | 2 |
| 86 | Corri fra i pin dorati e segui le piste del circuito. | Sinistra | 3 |
| 87 | Entra nella catena di montaggio e passa fra le pinze meccaniche. | Destra | 2 |
| 88 | Entra nell’hangar e stacca dalle rampe sotto le ali. | Sinistra | 2 |
| 89 | Insegui le zanne e scappa dalla grotta di cristalli. | Destra | 3 |
| 90 | Fai il giro delle gradinate e salta sotto gli acquedotti. | Sinistra | 2 |
| 91 | Attraversa le vele, supera gli scogli e vola tra gli alberi delle navi. | Destra | 3 |
| 92 | Segui la chiglia del drakkar fra gli scudi del fiordo. | Sinistra | 2 |
| 93 | Fuggi dalla miniera tra cactus e travi di legno. | Destra | 2 |
| 94 | Corri sotto le antenne e salta oltre le fenditure dell’aurora. | Sinistra | 2 |
| 95 | Pedala fra i torii e attraversa una pioggia di lanterne. | Destra | 3 |
| 96 | Segui le maniche a vento e passa attraverso la coda della carpa. | Sinistra | 3 |
| 97 | Scivola sotto le tende delle barche e attraversa il mercato sull’acqua. | Destra | 2 |
| 98 | Sali sotto le pergole e pedala sulle foglie dei giardini. | Sinistra | 2 |
| 99 | Passa nella coda della cometa e balza sulle vele di luce. | Destra | 3 |
| 100 | Raccogli i sigilli delle cento corse e attraversa la corona finale. | Sinistra | 3 |
