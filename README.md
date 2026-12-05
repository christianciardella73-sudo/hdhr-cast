# hdhr-cast

Ricevitore Chromecast di **HDHRecorder Casa** (app Cast `8B751841`, pagina pubblicata con GitHub Pages).

Lettore proprio (Media Source Extensions) per la diretta che arriva dallo Shield attraverso il tunnel del Riduttore
(HLS fMP4, video e audio in due playlist):

- audio anticipabile al volo (solo l'audio viene spostato, il canale non riparte);
- banner del canale con logo, programma in onda e avanzamento;
- elenco canali (OK / freccia destra), CH su/giù con le frecce del telecomando del televisore;
- pausa, ±30 s.

Messaggi JSON sul canale `urn:x-cast:cloud.shazam.hdhr`:

| dal telefono | |
|---|---|
| `{t:"config", base, k, q, a, canali:[{n,nome,url,logo,prog,img,inizio,fine}]}` | tunnel, qualità, anticipo audio, canali |
| `{t:"vai", n, percorso?}` | canale n (percorso già preparato sullo Shield, facoltativo) |
| `{t:"pausa"}` `{t:"salta", s}` `{t:"anticipo", ms}` `{t:"info"}` | comandi |

| dal televisore | |
|---|---|
| `{t:"stato", n, pausa, anticipo}` | canale in onda (anche se cambiato col telecomando del televisore) |
