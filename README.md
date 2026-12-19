# oracle-media

File video pubblici di **THE ORACLE** (TikTok), usati da Metricool per programmare la pubblicazione.
Il progetto vero (template, pipeline, dati) è nel repository privato del canale; qui arrivano solo gli MP4 finiti.

- `videos/<slug>.mp4` — video verticali 1080×1920 pronti per TikTok, caricati da `pipeline/media.mjs`.
- Link usato da Metricool: `https://raw.githubusercontent.com/edolapp/oracle-media/main/videos/<slug>.mp4`
- Vengono tenuti solo gli ultimi video (i più vecchi sono già su TikTok e vengono tolti dall'albero).

I video sono © THE ORACLE. Le foto dei calciatori hanno il credito indicato nel video; non riutilizzare i file fuori dal canale.
Non usare Git LFS: i link raw di LFS restituiscono un puntatore, non il video.
