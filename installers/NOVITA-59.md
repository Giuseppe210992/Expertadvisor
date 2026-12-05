# giot.ai: installatore 59 · Centralino che chiede quando non è sicuro, e GPU gratuita (Kaggle)

## Installazione

Comando e impronta sha256 nel messaggio di consegna (file `installa-giot-chat-59.sh`).

## 1. Il centralino (idea presa da rizzo-flow)
rizzo-flow non scrive testo: dà **decisioni chiuse con una probabilità**. Il modello non gira sul server da 1 GB, ma l'idea sì:
- **Scelta chiusa.** Quando c'è di mezzo una foto, un modello (Gemini, con la classifica di qualità) sceglie **una sola** tra quattro azioni:
  - modificare l'immagine;
  - crearne una;
  - cercare sul web;
  - rispondere senza web.

  Insieme alla scelta dà un **grado di sicurezza** da 0 a 100.
- **Se è sotto 60 non tira a indovinare.** Chiede «Cosa intendi?» con 2-3 pulsanti, per esempio «Togliere gli occhiali dalla foto» o «Cercare occhiali simili sul web». Tocchi e parte l'azione giusta.
- **«Cerca» vuol dire che cerca davvero**, con la domanda riscritta chiara. «Rispondi» vuol dire niente ricerca automatica: era la ricerca partita per sbaglio con «rimuovili dalla foto».
- **Le risposte strane del modello vengono scartate**: azioni non ammesse o testo libero.

## 2. GPU in cloud (Kaggle) per i lavori pesanti
Kaggle dà circa **30 ore di GPU gratis a settimana**. giot la usa per i lavori che possono aspettare qualche minuto:
- **Togliere oggetti con LaMa**, un modello specializzato nel ricostruire le zone tolte. Dopo una rimozione fatta da giot nel telefono, o se il controllo non è convinto, compare **«Rifallo con la GPU»**. Il risultato arriva in chat.
- **Trascrivere registrazioni** (riunioni, telefonate, note vocali: mp3, m4a, wav, ogg… fino a 30 MB) con **Whisper large-v3**. Alleghi il file, confermi e ricevi:
  - il testo con i tempi in chat;
  - i file .txt e .srt da scaricare;
  - la proposta di un riassunto.
- **Come funziona.** Il server manda a Kaggle un piccolo script, in un notebook **privato** del tuo account. Lo script scarica i file da un indirizzo usa-e-getta del tuo server e lavora sulla GPU. Il server riprende i risultati, ti manda una **notifica** e **cancella il notebook e i file**. Puoi chiudere l'app nel frattempo.
- **Collegamento:** Impostazioni → **GPU in cloud (Kaggle)** → token da kaggle.com → Settings → API. Il token resta solo sul server, in un file 600. Il pannello mostra le ore GPU rimaste e gli ultimi lavori.
- **Serve il numero di telefono verificato su Kaggle**: senza, Kaggle spegne GPU e internet nei notebook (giot te lo dice).
- **Due lavori alla volta al massimo** (limite di Kaggle); si possono annullare.

## Collaudi
- Centralino: 12/12.
  - decisione insicura → domanda con pulsanti;
  - pulsante «togliere» → lavora sulla foto;
  - pulsante «cercare» → ricerca vera;
  - sicuro → nessuna domanda;
  - discorso → nessuna ricerca.
- GPU sul server: 25/25. Un finto Kaggle **esegue davvero lo script generato** (in modalità prova, senza i modelli). Verificati:
  - token sbagliato rifiutato, file 600, token mai restituito all'app;
  - notebook privato con GPU, ingressi scaricati, risultati ripresi;
  - notebook e ingressi cancellati, indirizzo usa-e-getta spento;
  - errori di Kaggle riportati, telefono non verificato spiegato;
  - file troppo grandi rifiutati, annullamento.
- GPU nell'app: 13/13 (collegamento, «Rifallo con la GPU», trascrizione con i file da scaricare).
- Tutti i collaudi precedenti ripetuti.

## Limiti onesti
- **Non provato con il vero Kaggle.** Da qui Kaggle non è raggiungibile. Il protocollo è quello dell'SDK ufficiale (lo stesso della tua app GPU Pool), ma la prima volta potrebbe servire un piccolo aggiustamento: se compare un errore, mandamelo.
- **Il primo lavoro è più lento.** Kaggle scarica i pacchetti e il modello: Whisper large-v3 circa 3 GB, LaMa circa 200 MB.
- **La trascrizione non distingue ancora chi parla.** Servirebbe pyannote, che chiede un account Hugging Face con un'autorizzazione a parte.
- **Il centralino non usa le probabilità «vere» delle parole.** Usa la sicurezza dichiarata dal modello: i modelli gratuiti, passando dalla classifica, non le forniscono in modo affidabile.
