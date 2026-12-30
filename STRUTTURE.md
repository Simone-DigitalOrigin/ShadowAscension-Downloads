# Luoghi d’avventura

[Guida completa](GUIDA.md#indice) · [Installazione](GUIDA.md#installazione) · [Scarica la mod](https://github.com/Simone-DigitalOrigin/ShadowAscension-Downloads/releases/latest/download/shadowascension.jar)

Esplora una pianura asciutta nel mondo principale. Torre, accampamento e santuario hanno ingressi rivolti a sud e una piattaforma rialzata. Ogni luogo ha un personaggio con cui parlare e un barile di provviste condiviso. Il contenuto si raccoglie una volta sola, anche in multiplayer.

| Luogo | Come riconoscerlo | Dove cercare il tesoro |
|---|---|---|
| Torre della Vedetta | Livia accoglie i viaggiatori sotto una torre di abete, con un tetto verde e una bandiera rossa. | Sali sulla scala a pioli dietro Livia fino alla balconata. Troverai un cannocchiale, sei frecce, due pani e una pergamena. |
| Campo delle Braci | Rugo presidia due tende a strisce, una rossa e una azzurra. Candele e lanterne illuminano il passaggio centrale. | Entra nella tenda azzurra. Il barile sul fondo contiene due lingotti di ferro, sei torce, due bistecche e una pergamena. |
| Santuario del Crepuscolo | Nerea si trova ai piedi di un arco di ametista, sotto un cristallo sospeso. Segui il tappeto viola. | Guarda a est del tappeto. Troverai un frammento della Faglia, tre schegge di ametista, una bottiglia di esperienza e due pani. |

Nei villaggi già esistenti puoi incontrare uno dei tre personaggi vicino alla campana. L’incaricato ha un posto fisso. Un secondo campanile nello stesso villaggio non crea un secondo incaricato. Le campane isolate costruite fuori dai villaggi non attirano personaggi.

## Come orientarsi

Per trovare una persona specifica, apri **J → Esplora → Incarichi**, scegli il ritratto e premi **Cerca**. Le missioni si accettano e si consegnano sul posto. Per cercare un boss, scegli una delle quattro arene in **J → Esplora → Arene** o scrivi `/ombra arena`.

| Comando | Obiettivo |
|---|---|
| `/ombra cerca` | Il luogo conosciuto più vicino con un personaggio, compresi i villaggi visitati. |
| `/ombra arena basalto` | La Corte di Basalto, riconoscibile dal portale di pietra scura e dal nucleo luminoso. |
| `/ombra arena vento` | Il Chiostro del Vento, con le ali di quarzo e le otto colonne dove ripararsi dalle raffiche. |
| `/ombra arena rame` | Il Carillon di Rame, con tre campane sospese, canne di rame e un altare di rame cesellato al centro. |
| `/ombra arena brina` | Lo Specchio di Brina, con guglie di ghiaccio, specchi azzurri e un altare di ghiaccio blu al centro. |

Segui la barra di localizzazione di Minecraft o il rombo sulla [minimappa](MINIMAPPA.md). Tre coordinate in chat e un rombo turchese indicano un luogo registrato dal server. Se compare solo una coppia X e Z, il rombo dorato indica la zona da esplorare. Se il terreno è inadatto, spostati verso un’altra radura e ripeti la ricerca. Puoi seguire una sola pista alla volta. Per interromperla usa **J → Esplora → Sentieri → Ferma** o `/ombra sentieri stop`.

## Le quattro arene

Scegli una classe e imposta almeno la difficoltà Facile. Tieni il **Richiamo** nella mano principale e fai clic destro sull’altare centrale. Ogni evocazione costa **tre frammenti della Faglia**. Solo nel Chiostro serve anche il nucleo ottenuto dal Custode di Basalto. Il nucleo e il Richiamo restano con te. Un altro boss attivo entro 48 blocchi impedisce di avviare il rituale.

| Arena | Boss | Come reagire |
|---|---|---|
| Corte di Basalto | Custode di Basalto | Spostati di lato durante la carica e colpisci il nucleo. |
| Chiostro del Vento | Tessitrice del Vento | Riparati dietro i pilastri luminosi durante le raffiche. |
| Carillon di Rame | Battitore di Rame | Salta l’onda quando ti raggiunge. Attacca quando la barra mostra **STORDITO**. |
| Specchio di Brina | Dama di Brina | Esci dai cerchi di neve prima che scatti il gelo. I cerchi restano dove sono apparsi. |

Nel Carillon e nello Specchio puoi guadagnare i tre frammenti sul posto, anche in Pacifica. Entra da sud e usa il **Richiamo** con il clic destro sui tre intarsi luminosi del pavimento. Sono a quattro blocchi dall’altare. Nel Carillon segui l’ordine **ovest, nord, est**. Nello Specchio accendi tutte e tre le luci in **20 secondi**, in qualsiasi ordine. Puoi riprovare gratis. Ogni prova è facoltativa e premia ciascun giocatore una volta. Funziona solo nelle arene registrate dal mondo.

Segui i quattro obiettivi da **J → Esplora → Arene → [Risonanze](RISONANZE.md)**. Le cinque pagine di [Sentieri](SENTIERI.md) si trovano ancora nei tre avamposti, nella Corte e nel Chiostro. Il Sovrano delle Ombre può tentare di [estrarre l’ombra](MAGIE.md) di tutti e quattro i boss.

## Generazione e salvataggio

- Il server esamina anche le regioni di mondi preesistenti durante l’esplorazione. Usa soltanto chunk già caricati con le entità attive. Il comando di ricerca non carica regioni lontane.
- Il seme del mondo stabilisce il tipo di luogo e l’ordine dei punti da controllare per ogni settore di 96 × 96 blocchi. Ogni settore ospita al massimo una struttura della mod. Dalla versione 1.3.0, in otto settori consecutivi lungo un asse sono previsti una torre, un campo, due santuari e un’arena per ciascun boss. Il terreno determina quali strutture appaiono effettivamente. I luoghi già registrati conservano posizione e tipo.
- Ogni secondo vengono valutati fino a nove punti per giocatore. La costruzione si limita a un luogo al secondo per mondo. Il server evita i siti occupati, il punto di nascita del mondo, i villaggi e le aree con tracce di costruzione. Richiede suolo naturale e un dislivello massimo di tre blocchi, compreso l’ingresso. La piattaforma può salire per lasciare spazio alle piante. I supporti possono scendere fino a quattro blocchi. La mod colloca blocchi soltanto nell’aria. Un prato creato artificialmente con materiali naturali può risultare indistinguibile da una radura.
- La posizione di ogni luogo rimane nel registro del mondo. Smontare l’edificio o svuotare il barile non rigenera il bottino. Ogni cinque secondi il server controlla i personaggi vicini. Se ne manca uno, lo ricrea soltanto nella posizione originale, quando il posto è libero e la campana o la pietra centrale sono ancora presenti.
- I villaggi vengono riconosciuti dai riferimenti alla struttura del villaggio e dal punto d’incontro della campana. Il registro usa il chunk di origine del villaggio anche se il villaggio è caricato solo in parte. L’incaricato viene collocato senza modificare alcun blocco.

## Collaudo

Nel mondo piatto di prova, `StructureTests` controlla gli avamposti, il rilevamento durante l’esplorazione, la conservazione di costruzioni e vegetazione, il salvataggio del registro, il recupero dei personaggi e le campane dei villaggi. `ArenaTests` copre la Corte e il Chiostro, il costo dei rituali, il blocco di nuove evocazioni durante la battaglia, la barra della salute e le ricompense. `PadiglioniTests` verifica il Carillon e lo Specchio, compresi ingressi, altari, intarsi e spazio per schivare. Per le prove di luce e i due nuovi boss vedi `RisonanzeTests` e `NuoviBossTests`.
