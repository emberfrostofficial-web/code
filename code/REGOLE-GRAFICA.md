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

## L'arena multiplayer

Per una sessione libera apri **Multiplayer**, poi **Free Ride**. Crea un'arena pubblica o scegli **Solo con codice** per tenerla fuori dall'elenco. Chi conosce il codice a sei cifre può entrare. Per raggiungere un amico usa **Entra con codice** o cerca la sua stanza in **Trova partita**. Il paesaggio cambia con la creazione della stanza. Rientrando con lo stesso codice ritrovi il terreno di quel gruppo.

Su Quest metti le mani davanti a te e stringi i due Grip per impugnare il manubrio. In marcia premi A per saltare, B per salutare, X per tornare alla griglia e Y per tornare nella stanza. Vicino all'officina B ti fa provare la moto. Premilo ancora per restituirla. Sul monitor usa WASD, Spazio, B, R e P. Apri **Come si gioca** per vedere il miglior tempo del giro fra gli anelli. Le pedane circolari lanciano la bici in aria.

### Partire in sella

**Sei già in gara quando entri nella lobby.** Gli ospiti possono continuare a pedalare. Solo l'organizzatore avvia il conto alla rovescia. Il tempo di gara parte insieme per tutti, anche per chi sta visitando una casa o sta ancora caricando.

**Se organizzi tu,** premi **A** da fermo o punta il tabellone e premi il grilletto. In Free Ride scegli prima la tappa con lo stick destro o i simboli − e +. Conferma al centro del pannello oppure premi A. B chiude la scelta. Da solo avvii un allenamento senza premi.

**Manubrio e puntatore.** Con una mano sul manubrio puoi sterzare. Se lasci entrambi i Grip la bici rallenta fino a fermarsi. Rimani in sella. Per riprendere la guida, stringi i Grip. Se avevi già premuto il gas, rilascialo e premilo di nuovo.

Nel rifugio e nell'arena punta con la mano libera. Leggi il nome accanto al cerchio luminoso e premi il grilletto di quella mano. Prova con il tabellone della gara, l'ampolla del premio, l'officina, il rifugio e gli altri piloti. Puoi controllare a chi stai mandando un invito e confermare la casa prima dell'invio.

Su schermo usa il pulsante in alto oppure Invio. Scegli la tappa con Q ed E e annulla con Backspace. Il menu con P o Y resta disponibile.

Con almeno due partecipanti, ogni pilota porta 1.000 monete virtuali al montepremi, senza prelievo dal portafoglio. Il server fissa il premio alla partenza. I primi tre ricevono il 50%, il 30% e il 20%. In due il premio si divide al 60% e 40%. Se sei da solo puoi avviare un allenamento senza premi né record.

## Il rifugio e la carriera

All'ingresso in VR compare il panorama del rifugio. Quando una tappa richiede altri dati, la barra mostra la percentuale scaricata. Se la connessione si interrompe, scegli **Riprova** nel rifugio. Controlla entrambe le viste del visore anche durante la preparazione e il passaggio alla pista.

Accelera con il grilletto destro o W e frena con il sinistro o S. Se lasci solo il gas e tieni il manubrio, conservi la velocità raggiunta. Se freni tenendo premuto il gas, rilascialo e premilo di nuovo per accelerare. Il freno interrompe anche il NOS. Urti e ostacoli possono rallentare il mezzo.

In Officina scegli Bici per passare dalla bici da gara a 70 km/h al Cambio Pro da 85 e al Carbonio da 100. In Moto parti da 82 km/h e sblocchi in ordine 110, 135 e 160 km/h. Le modifiche a freni e assetto valgono su tutti i mezzi. Se il limite comfort è acceso, anche il mezzo potenziato si ferma a 55 km/h.

Nei bivi mantieni la continuità in pianta e in quota. Controlla entrambe le ruote sui raccordi, agli estremi delle assi e ai margini delle passerelle. Distingui sempre i salti voluti dai buchi accidentali fra le mesh.

Prima di partire scegli **Guida assistita** per seguire le curve della strada o **Guida libera** per decidere la direzione con il manubrio. In libera, a manubrio dritto la bici continua in linea retta anche se la pista curva. Se esci riparti da fermo su un tratto sicuro della tappa. Il tempo continua e la prova resta valida. Il rientro manuale con X sul controller sinistro o R sulla tastiera rende la tappa un allenamento. In multiplayer la modalità la sceglie chi apre la stanza.

Le due modalità usano la stessa carreggiata. Lascia spazio per impostare la curva prima dei tornanti, raccorda ponti e sentieri e conserva le luci di passaggio degli interni. Dimensiona la mesh e i limiti di guida con lo stesso profilo. L'inclinazione della bici dipende dai contatti delle ruote con la superficie. In VR mantieni l'orizzonte indipendente dal telaio.

La Grande avventura percorre le tappe dalla 1 alla 50. La stessa selezione è suddivisa in dieci campionati tematici oppure in quattro gruppi di difficoltà. I tracciati oltre la cinquantesima tappa sono archiviati. La mappa dei percorsi nel rifugio è il tavolo con dieci miniature, una per tema. Per selezionarle punta il controller e usa il grilletto o A.

Ogni tappa ha 12 terreni lungo la strada. Si possono anche selezionare i palazzi di Venezia e della tappa 39 che hanno una propria posizione nella scena. Sui palazzi compare una targa con il nome e il livello della proprietà. Conserva l'ordine degli edifici e gli identificativi dei terreni durante le revisioni. Le case nuove crescono dalle fondamenta alla dimora completa. Dal secondo livello si entra nel salotto e nel garage. Gli arredi, i trofei e i veicoli si gestiscono nel rifugio. Il cartello deve essere leggibile dalla direzione di marcia. Controlla la vista dal manubrio prima di inserire ostacoli sul bordo. Le ruote e la moto modificano anche il mezzo in primo piano.

In Multiplayer → Crea partita scegli una tappa, uno dei dieci campionati a tema, uno dei quattro livelli di difficoltà, la Grande avventura di 50 tappe o un giro personalizzato di 2–50 tappe distinte. L’ordine di selezione determina l’itinerario. Tutti partono con lo stesso cronometro e la classifica si chiude per ogni pilota all’arrivo nell’ultima tappa. Il salvataggio della gara in solitaria resta separato. Ogni stanza accetta fino a 100 iscritti e identifica chi corre con uno pseudonimo. Per non affollare la pista vengono disegnati al massimo otto avversari vicini senza collisioni fra giocatori. Il pannello Piloti mostra tutti gli iscritti e la classifica si può consultare dalla pausa o all'arrivo. I rivali si vedono solo nella propria tappa. La posizione a terra usa il tratto di pista, la distanza lungo la curva, lo scostamento laterale e il ramo percorso. Per orientare le ruote, campiona anche il profilo della superficie davanti e dietro la bici. Conserva gli stati distinti per i salti, il volo e il fuoripista. In due, il manubrio mostra il distacco stimato lungo il percorso.

In gara e in arena il gioco ricostruisce il movimento degli altri piloti a ogni fotogramma. Mantiene un piccolo margine di tempo per assorbire i ritardi della rete. Su una connessione instabile la posizione visibile può essere leggermente in ritardo. Il server determina l'ordine di arrivo.

Per tornare in pista durante la corsa premi una volta X sul controller sinistro oppure R sulla tastiera. Il display del manubrio ricorda il comando quando esci di pista. In pausa, se sei fuori pista, puoi scegliere «Rientra in pista». Il recupero manuale riporta la bici sulla carreggiata nella tappa corrente. Su Quest lascia il gas e premilo di nuovo per ripartire. La tappa diventa di allenamento e non assegna monete o record. In multiplayer il cronometro della stanza continua.

Prima della partenza, il pulsante Visite permette di invitare un altro pilota della stessa stanza. Dopo l'accettazione entrambi possono scegliere salotto, vetrina delle coppe, finestra e garage. Il comando Raggiungi apre la vista dell'altro partecipante. Gli oggetti vengono ricostruiti dallo stato al momento dell'invito. I mezzi riposti rimangono nascosti. Per i nomi si usano gli pseudonimi della lobby. La visita termina alla chiusura dell'invito, all'uscita dalla lobby, alla partenza della gara o dopo 30 minuti.

I dati grafici sono distribuiti in pacchetti con il nome che dipende dal contenuto. Aggiorna la pagina e le sue sei dipendenze insieme. Conserva le dipendenze precedenti per i browser che hanno ancora una copia della vecchia pagina.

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

## Dalla 32 alla 50 · Le meraviglie

Dalla 32 alla 40 i percorsi alternano slalom, inseguimenti, salti e passaggi su due quote. La 34 e la 38 offrono due scelte indipendenti. La 33, la 35, la 37 e la 39 non hanno bivi. Le tre tappe in laguna scendono dolcemente. I tratti al luna park hanno variazioni locali di pendenza. Fra la 41 e la 50 ci sono tratti senza bivi, quattro salti consecutivi sui dadi, due scelte indipendenti fra le carte e fra i forzieri, e una corsa senza salti nel caveau.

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
