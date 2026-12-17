# Match analysis prima squadra

App web per calcolare il carico MD e analizzare le partite di calcio dal video (per esempio quello di una XbotGo Chameleon).

- **Analizza partita**: dal video trova i giocatori, li divide per maglia e li mette sul campo visto dall'alto.
- **Campo**: campo a 11 o ridotto con linee personalizzate; la camera può ruotare e zoomare, le misure del campo ridotto si stimano dalla porta.
- **Azioni fluide**: segue i giocatori più volte al secondo e mostra video e campo sincronizzati.
- **Carico MD**: minuti × RPE, riferimento di gara per ogni giocatore, percentuale di ogni allenamento.
- **Diagrammi**: posizioni medie con e senza palla, distanze tra i reparti, rete dei passaggi, movimenti, zone del singolo giocatore.
- **Azioni sul video**: azioni, catene di passaggi, fotografie delle posizioni e misura degli sprint con le linee del campo.

I dati e i video restano nel browser di chi usa l'app e non vengono caricati su GitHub. Usa "Scarica backup" dopo ogni partita.

Non caricare in questo repository backup o video: contengono dati dei giocatori.

## Componenti di terzi

- YOLOX tiny (Megvii), licenza Apache 2.0
- ONNX Runtime Web (Microsoft), licenza MIT
- OpenCV.js, licenza Apache 2.0
