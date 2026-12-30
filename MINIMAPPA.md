# Minimappa e radar

[Guida completa](GUIDA.md#indice) · [Installazione](GUIDA.md#installazione) · [Scarica la mod](https://github.com/Simone-DigitalOrigin/ShadowAscension-Downloads/releases/latest/download/shadowascension.jar)

La freccia al centro segue lo sguardo. Il nord è sempre in alto, l’ovest a sinistra. Accanto allo zoom, una barretta turchese indica che il radar è acceso. Quando lo spegni diventa viola scuro.

## Comandi

| Tasto predefinito | Azione |
| --- | --- |
| **M** | Mostra o nasconde la minimappa. Finché resta spenta sospende anche il rilevamento del terreno e il radar. |
| **Z** | Cambia scala. Si parte da **2×**, poi si passa a **4×**, **1×** e di nuovo **2×**. |
| **K** | Mostra o nasconde i simboli del radar. Il terreno continua ad aggiornarsi. |
| **J** | Apre il diario. Per il viaggio rapido apri la pagina dei varchi o usa `/ombra mappa`. |

Puoi cambiare i tasti nelle opzioni dei comandi di Minecraft. Il gioco ricorda visibilità, scala e stato del radar tra le partite sullo stesso profilo.

## Come leggere il terreno

Usa **1×** per orientarti su percorsi già esplorati, **2×** per camminare e **4×** per distinguere una riva o una salita. Dal centro al bordo della carta vedi rispettivamente circa 94, 47 e 23 blocchi. Ingrandire la carta mantiene la stessa area esplorata.

La luce simulata arriva da nord-ovest. Il contrasto fra i versanti indica la pendenza. Una sottile linea più scura segna i passaggi tra fasce di otto blocchi di quota. In acqua, il turchese chiaro diventa blu man mano che aumenta la profondità, fino a circa 13 blocchi.

- La griglia scura copre il terreno sconosciuto. La superficie si aggiorna gradualmente entro 48 blocchi dal personaggio. Il viaggio rapido scopre la zona di arrivo e lascia coperto il percorso saltato.
- Nel Nether il raggio di esplorazione è di 24 blocchi. La carta cerca il piano di cammino vicino alla tua altezza, evitando il tetto di roccia. Tornando a una quota diversa puoi vedere un altro piano nella stessa zona.
- Le coordinate rispettano le impostazioni di debug ridotto. La carta si nasconde nei menu, nella schermata di debug o quando disattivi l’interfaccia.

## Seguire una pista

Apri **J → Esplora → Arene** e scegli la Corte, il Chiostro, il Carillon o lo Specchio. Puoi anche selezionare una delle quattro carte in **J → Missioni → [Risonanze](RISONANZE.md)**. Il rombo sulla minimappa riprende la direzione indicata dalla barra di localizzazione di Minecraft. Resta vicino al bordo anche quando ti avvicini. Leggi la distanza sotto la carta.

- **Rombo dorato** e distanza preceduta da `~` indicano una zona da esplorare. Se il terreno è inadatto, cambia zona e ripeti la ricerca.
- **Rombo turchese** indica un luogo confermato. Con il debug ridotto compare la dicitura **zona** o **meta** al posto della distanza.

Puoi seguire una sola destinazione. **K** nasconde i simboli del radar e lascia visibile la pista. Per interromperla scegli **Ferma** in [Sentieri](SENTIERI.md) o in Risonanze, oppure usa `/ombra sentieri stop`. La pista termina all’arrivo, alla morte, all’uscita dal mondo o cambiando dimensione. Il percorso ancora da esplorare resta coperto.

## Legenda del radar

| Simbolo | Cosa indica |
| --- | --- |
| Corona dorata | Custode di Basalto, Tessitrice del Vento, Battitore di Rame, Dama di Brina o una grande minaccia come Drago dell’End, Wither, Sorvegliante o Guardiano anziano |
| Cristallo rosa | Pietra della Faglia |
| Punto esclamativo giallo | Personaggio degli incarichi, come Livia, Rugo o Nerea |
| Altare arancione | Ara di basalto |
| Altare azzurro | Ara del vento |
| Quadrato turchese vuoto | Varco fisico vicino, anche se devi ancora attivarlo |
| Quadrato blu con centro bianco | Altro giocatore visibile |
| Croce lilla | Ombra evocata, anche quella di un boss |
| Punta rossa | Creatura ostile |
| Puntino verde | Fauna terrestre o acquatica, anche pipistrelli |

Al [Carillon e allo Specchio](STRUTTURE.md) segui il rombo fino all’arena e cerca il blocco centrale di rame cesellato o di ghiaccio blu. Questi due altari non hanno un simbolo sul radar. La corona compare quando il boss è in campo e nel raggio del radar.

Il radar controlla solo le zone esplorate e caricate dal client, entro 48 blocchi in orizzontale e circa 24 in verticale. I simboli si muovono con i soggetti. Le creature si aggiornano ogni tre tick. Per trovare varchi e altari possono servire alcuni secondi. Il radar mostra al massimo 24 simboli alla volta, dando priorità ai boss, alle pietre e ai personaggi degli incarichi. I simboli molto vicini alla freccia vengono leggermente spostati per restare visibili.

Uno stesso simbolo può indicare un soggetto su un piano superiore o inferiore. Il radar non conserva le posizioni degli attori quando si allontanano. L’elenco delle destinazioni attivate è disponibile nel diario.

## Salvataggi

Le mappe esistenti restano utilizzabili. Nella cartella di gioco, `shadowascension/atlas-v1` separa il terreno per giocatore, mondo o server e dimensione. La carta salvata conserva un colore per quadrato di 2×2 blocchi. Il dettaglio a un blocco viene ricostruito nelle vicinanze. Per trasferire le scoperte a un altro computer, chiudi il gioco e copia tutta la cartella con le impostazioni `visible.txt` e `radar.txt`.

In multiplayer usa lo stesso indirizzo del server. Se il gestore ricrea il mondo allo stesso indirizzo e con lo stesso seme, potresti rivedere le vecchie scoperte.
