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
