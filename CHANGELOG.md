# Changelog del registro

## 2027-01-02

Fonte: l'API pubblica `api.fal.ai/v1/models`, raggiungibile dalla shell (text-to-image 2 pagine, image-to-image 4, image-to-video 3, video-to-video 3; 973 endpoint, data più recente 29 dicembre). Nessun endpoint nuovo negli ultimi 60 giorni oltre a quelli già in `seen`. Prezzi letti dalle pagine `llms.txt` dei modelli su fal.ai (la pagina principale chiedeva un permesso), parametri dallo schema OpenAPI.

### Modelli aggiunti
- Nessuno.

### Prezzi cambiati
- `seedream-5-5` e `seedream-5-5-edit`: 2K passa da $0,0405 a $0,0525 a immagine (prezzo base aggiornato); aggiunta la fascia 4K a $0,1185 (fino a 3840×2160, solo con `image_size` personalizzato). 1K/1,5K invariati a $0,03; per l'edit resta +$0,012 per immagine in input. Copie delle pagine del 1° gennaio.
- `seedream-5-pro-us`: invariato ($0,0675 fino a 1536×1536, $0,135 fino a 2K).
- `iris-z`: invariato ($0,10 fino a 1 MP, $0,20 oltre); parametri ora verificati sullo schema (`image_size`, niente `num_images`).
- `iris-z-small`: prezzo uguale ($0,03 / $0,06) ma la copia della pagina è del 17 novembre, quindi la data `verified` resta al 30 novembre; parametri verificati sullo schema.

### Scartati per categoria
- Nessuno.

### Da valutare
- Restano da ricontrollare `iris-z-small`, `kling-v4-long-image`, `seedream-5-pro-us-edit`, `seedance-2-5-flash` e i prezzi verificati il 1° dicembre.
- Per `seedance-2-6-flash`, `iris360-pro`, `iris360-dev` e `iris360-dev-fast` manca ancora il prezzo (`usd: null`).

### Proposte
- Nessuna nuova proposta.

## 2027-01-01

Fonte: l'API pubblica `api.fal.ai/v1/models`, raggiungibile dalla shell (text-to-image 2 pagine, image-to-image 4, image-to-video 3, video-to-video 3; 973 endpoint, data più recente 29 dicembre). Nessun endpoint nuovo negli ultimi 60 giorni oltre a quelli già in `seen`. Prezzi letti dalle pagine `llms.txt` dei modelli su fal.ai (la pagina principale chiedeva un permesso).

### Modelli aggiunti
- Nessuno.

### Prezzi cambiati
- Ricontrollati 5 prezzi verificati il 30 novembre. `mai-image-2-7`, `mai-image-2-7-edit`, `mai-image-2-7-flash` e `mai-image-2-7-flash-edit` sono invariati (fatturazione a token; copie delle pagine del 16-30 dicembre).
- `kling-v4-long-image`: prezzi webpage invariati; aggiunti i prezzi della variante e-commerce (short $0,235/$0,282, medium $0,470/$0,549, long $0,784/$0,862 a 1K/2K) e verificati i parametri sullo schema. La copia della pagina è del 22 novembre, quindi la data `verified` resta al 30 novembre e il prezzo va riconfermato.

### Scartati per categoria
- Nessuno.

### Da valutare
- Restano 7 prezzi verificati il 30 novembre o il 1° dicembre da ricontrollare, più `kling-v4-long-image`.
- Per `seedance-2-6-flash`, `iris360-pro`, `iris360-dev` e `iris360-dev-fast` manca ancora il prezzo (`usd: null`).

### Proposte
- Nessuna nuova proposta.

## 2026-12-31

Fonte: l'API pubblica `api.fal.ai/v1/models`, oggi raggiungibile direttamente dalla shell (text-to-image 2 pagine, image-to-image 4, image-to-video 3, video-to-video 3; 974 endpoint, data più recente 29 dicembre). Prezzi letti dalle pagine fal.ai dei modelli.

### Modelli aggiunti
- `qwen-image-3-5` (`alibaba/qwen-image-3.5/text-to-image`), sezione `image`: $0,012 a immagine fino a 1K (2,25 MP), $0,024 a 2K.
- `qwen-image-3-5-edit` (`alibaba/qwen-image-3.5/edit`), sezione `image`, editing con 1-10 riferimenti (`--input-image`): $0,012 a immagine 1K / $0,024 a 2K, più $0,008 per ogni immagine in input.
- `mischief-1` (`tbc/mischief/mischief-1/image-to-video`), sezione `video_image_to_video`: $0,005/s a 480p, $0,01/s a 720p (clip 3 o 5 s, senza audio).
- `mischief-2` (`tbc/mischief/mischief-2/image-to-video`), sezione `video_image_to_video`: $0,02/s a 768p, audio incluso (5/10/15 s, 16:9 o 9:16).

### Prezzi cambiati
- Ricontrollati 5 prezzi verificati il 30 novembre: `ideogram-v4-6`, `recraft-v4-1-flash`, `kling-v4-image`, `kling-v4-image-edit` invariati; `ideogram-v4-6-edit` invariato fino a 2K, aggiunti i prezzi oltre 2K ora indicati dalla pagina (low $0,06, medium $0,20, high $0,60).

### Scartati per categoria
- Video-to-video: kling/v4/flash/video-to-video, google/gemini-omni-flash/v1.2/extend, alibaba/happy-wan/prime/edit-video, alibaba/happy-wan/prime/extend-video.

### Da valutare
- Restano 12 prezzi verificati il 30 novembre da ricontrollare nei prossimi giorni (al massimo 5 al giorno).
- Per `seedance-2-6-flash`, `iris360-pro`, `iris360-dev` e `iris360-dev-fast` manca ancora il prezzo (`usd: null`).

### Proposte
- Nessuna nuova proposta di default. `qwen-image-3-5-edit` accetta fino a 10 riferimenti a circa un decimo del prezzo di `nano-banana-pro` ($0,02 contro $0,15 con un riferimento a 1K), ma non risulta chiaramente superiore in qualità: è un'alternativa economica, non un sostituto. I Mischief costano molto meno di `seedance-2-pro` ($0,01-0,02/s contro $0,682/s a 1080p) ma a risoluzione più bassa.

## 2026-12-30

Questo controllo sostituisce quello fatto stamattina su fal.ai/explore/recently-added, la cui copia è ferma al 27 ottobre. Fonte: l'API pubblica `api.fal.ai/v1/models`, letta via WebFetch perché dalla shell l'host non è raggiungibile. Le pagine dell'elenco arrivano da copie salvate tra il 9 ottobre e il 27 dicembre, quindi le ho confrontate con la sezione Recently Added di fal.ai/models e con le query per singolo `endpoint_id`, che hanno dati del 29 dicembre.

### Modelli aggiunti
- `krea-2-large-i2i` (`krea/v2/large/image-to-image`), sezione `image`, editing con una sola immagine (`--input-image`): $0,06 a immagine, $0,065 con `image_style_references`.
- `krea-2-medium-i2i` (`krea/v2/medium/image-to-image`), sezione `image`: $0,03 a immagine, $0,035 con riferimenti di stile.
- `krea-2-medium-turbo-i2i` (`krea/v2/medium/turbo/image-to-image`), sezione `image`: $0,015 a immagine, $0,0175 con riferimenti di stile.

### Prezzi cambiati
- Nessuno. Il prezzo verificato più vecchio è del 30 novembre (esattamente 30 giorni, non di più), quindi non c'era nulla da ricontrollare.

### Scartati per categoria
- 3D: speridlabs/mundus-dev/fast, speridlabs/mundus-dev, speridlabs/mundus-pro.
- Audio: mureka/v9.6/generate/instrumental, mureka/v9.6/generate/instrumental/stream.

### Da valutare
- Ho controllato i modelli rimasti in sospeso nei giorni scorsi. minimax/h3-max-turbo/image-to-video (2 settembre), lightricks/ltx-2.5/image-to-video/fast (11 agosto), topaz/upscale/image/generative (11 agosto) e alibaba/qwen-image-3/text-to-image (21 luglio) hanno date oltre la finestra di 60 giorni, quindi non sono modelli nuovi. La scheda di xai/grok-imagine-video/v1.5/image-to-video non si è aperta.
- Per `seedance-2-6-flash`, `iris360-pro`, `iris360-dev` e `iris360-dev-fast` manca ancora il prezzo (`usd: null`).
- Dal 31 dicembre i 17 prezzi verificati il 30 novembre supereranno i 30 giorni e verranno ricontrollati, al massimo 5 al giorno.

### Proposte
- Nessuna nuova proposta. I Krea 2 image-to-image accettano una sola immagine e servono per restyling e varianti, quindi non sostituiscono `nano-banana-pro` ($0,15), il default per l'editing con più riferimenti.

## 2026-12-29

Oggi nessuna novità per il registro. fal.ai/explore/recently-added restituisce di nuovo la copia salvata del 27 ottobre: 24 modelli, tutti già in `seen`, quindi la pagina 2 non è stata letta.

### Modelli aggiunti
- Nessuno.

### Prezzi cambiati
- Nessuno. Il prezzo verificato più vecchio è del 30 novembre (29 giorni), quindi non c'era nulla da ricontrollare.

### Scartati per categoria
- Nessuno.

### Da valutare
- Restano in sospeso, fuori da `seen`: minimax/h3-max-turbo/image-to-video, xai/grok-imagine-video/v1.5/image-to-video, lightricks/ltx-2.5/image-to-video/fast, topaz/upscale/image/generative e alibaba/qwen-image-3/text-to-image.
- `seedance-2-6-flash`, `iris360-pro`, `iris360-dev`, `iris360-dev-fast`: prezzi (`usd: null`) ancora da verificare.
- Dal 30 dicembre (domani) i prezzi verificati il 30 novembre supereranno i 30 giorni e verranno ricontrollati (al massimo 5 per giorno).

### Proposte
- Nessuna nuova proposta.

## 2026-12-28

Oggi nessuna novità per il registro. fal.ai/explore/recently-added restituisce di nuovo la copia salvata del 27 ottobre: 24 modelli, tutti già in `seen`, quindi la pagina 2 non è stata letta. Nemmeno fal.ai/explore e fal.ai/explore?categories=image-to-video mostrano endpoint nuovi da registrare.

### Modelli aggiunti
- Nessuno.

### Prezzi cambiati
- Nessuno. Il prezzo verificato più vecchio è del 30 novembre (28 giorni), quindi non c'era nulla da ricontrollare.

### Scartati per categoria
- Nessuno.

### Da valutare
- Restano in sospeso, fuori da `seen`: minimax/h3-max-turbo/image-to-video, xai/grok-imagine-video/v1.5/image-to-video, lightricks/ltx-2.5/image-to-video/fast, topaz/upscale/image/generative e alibaba/qwen-image-3/text-to-image. Nella pagina di ricerca (copia del 24 ottobre) compaiono anche openai/gpt-image-2.5 (flare/sunburst) e bytedance/seedream/v5/pro/edit, mai registrati: sono modelli vecchi, non in "recently added".
- `seedance-2-6-flash`, `iris360-pro`, `iris360-dev`, `iris360-dev-fast`: prezzi (`usd: null`) ancora da verificare.
- Dal 30 dicembre i prezzi verificati il 30 novembre supereranno i 30 giorni e verranno ricontrollati (al massimo 5 per giorno).

### Proposte
- Nessuna nuova proposta.

## 2026-12-27

Oggi nessuna novità per il registro. fal.ai/explore/recently-added mostra 24 modelli, tutti già in `seen`, quindi la pagina 2 non è stata letta.

### Modelli aggiunti
- Nessuno.

### Prezzi cambiati
- Nessuno. Il prezzo verificato più vecchio è del 30 novembre (27 giorni), quindi non c'era nulla da ricontrollare.

### Scartati per categoria
- Nessuno.

### Da valutare
- Restano in sospeso, fuori da `seen`: minimax/h3-max-turbo/image-to-video, xai/grok-imagine-video/v1.5/image-to-video, lightricks/ltx-2.5/image-to-video/fast, topaz/upscale/image/generative e alibaba/qwen-image-3/text-to-image.
- `seedance-2-6-flash`, `iris360-pro`, `iris360-dev`, `iris360-dev-fast`: prezzi (`usd: null`) ancora da verificare.
- Dal 30 dicembre i prezzi verificati il 30 novembre supereranno i 30 giorni e verranno ricontrollati (al massimo 5 per giorno).

### Proposte
- Nessuna nuova proposta.

## 2026-12-26

fal.ai/explore/recently-added mostra oggi 24 modelli: 8 sono nuovi, gli altri erano già in `seen`, quindi la pagina 2 non è stata letta. Tutti gli 8 sono stati aggiunti a `seen`.

### Modelli aggiunti
- `minimax-h3-max-loop` (video_image_to_video), fal_id `minimax/h3-max/image-to-video/loop`: video in loop perfetto da un'immagine. $0,05/s a 480P, $0,08/s a 768P, $0,16/s a 1080P (prezzi dopo la promo -35% scaduta il 31 ottobre, come indicato nella pagina del modello).

### Prezzi cambiati
- Nessuno. Il prezzo verificato più vecchio è del 30 novembre (26 giorni), quindi non c'era nulla da ricontrollare.

### Scartati per categoria
- Text-to-video: minimax/h3-max/text-to-video/loop.
- Video-to-video: mirelo-ai/sfx2.1/video-to-video.
- Audio: mirelo-ai/sfx2.1/video-to-audio, mirelo-ai/sfx2.1/text-to-audio, microsoft/mai-voice-2.1/text-to-speech, microsoft/mai-transcribe-2/speech-to-text.
- Realtime: microsoft/mai-transcribe-2-streaming/realtime.

### Da valutare
- `minimax-h3-max-loop`: valori ammessi per `duration` non verificati (la pagina API non era raggiungibile; nel form compare 4.25 s).
- Restano in sospeso, fuori da `seen`: minimax/h3-max-turbo/image-to-video, xai/grok-imagine-video/v1.5/image-to-video, lightricks/ltx-2.5/image-to-video/fast, topaz/upscale/image/generative e alibaba/qwen-image-3/text-to-image.
- `seedance-2-6-flash`, `iris360-pro`, `iris360-dev`, `iris360-dev-fast`: prezzi (`usd: null`) ancora da verificare.

### Proposte
- Nessuna nuova proposta: il modello loop è specializzato e non sostituisce il default `seedance-2-pro`.

## 2026-12-25

Oggi nessuna novità per il registro. fal.ai/explore/recently-added restituisce ancora la copia salvata del 27 ottobre: 24 modelli, tutti già in `seen`, quindi la pagina 2 non è stata letta. Nemmeno fal.ai/explore, fal.ai/explore/new-and-noteworthy e la ricerca ordinata per data mostrano endpoint nuovi nella sezione "Recently Added".

### Modelli aggiunti
- Nessuno.

### Prezzi cambiati
- Nessuno. Il prezzo verificato più vecchio è del 30 novembre (25 giorni), quindi non c'era nulla da ricontrollare.

### Scartati per categoria
- Nessuno.

### Da valutare
- Restano in sospeso, fuori da `seen`: minimax/h3-max-turbo/image-to-video, xai/grok-imagine-video/v1.5/image-to-video, lightricks/ltx-2.5/image-to-video/fast, topaz/upscale/image/generative e alibaba/qwen-image-3/text-to-image (quest'ultimo è in evidenza su fal.ai/explore/new-and-noteworthy).
- `seedance-2-6-flash`, `iris360-pro`, `iris360-dev`, `iris360-dev-fast`: prezzi (`usd: null`) ancora da verificare. Oggi la pagina fal di Seedance 2.6 Flash non riportava il prezzo.

### Proposte
- Nessuna nuova proposta.

## 2026-12-24

Oggi nessuna novità per il registro. fal.ai/explore/recently-added restituisce ancora la copia salvata del 27 ottobre: 24 modelli, tutti già in `seen`. La pagina 2 non è stata letta. Nella sezione "Recently Added" di fal.ai/explore c'era un solo endpoint mai visto, fuori categoria: è stato aggiunto a `seen` e scartato.

### Modelli aggiunti
- Nessuno.

### Prezzi cambiati
- Nessuno. Il prezzo verificato più vecchio è del 30 novembre (24 giorni), quindi non c'era nulla da ricontrollare.

### Scartati per categoria
- Reference-to-video: kling/v4.5-preview/reference-to-video.

### Da valutare
- Nella lista in evidenza di fal.ai/explore (non in "Recently Added") ci sono endpoint delle categorie del registro che non risultano né in `seen` né nel registro: minimax/h3-max-turbo/image-to-video, xai/grok-imagine-video/v1.5/image-to-video (versione completa; nel registro c'è solo la Lite), lightricks/ltx-2.5/image-to-video/fast e topaz/upscale/image/generative. Non sono stati elaborati né aggiunti a `seen`, così verranno presi in carico se compaiono tra i "Recently Added".
- `seedance-2-6-flash`, `iris360-pro`, `iris360-dev`, `iris360-dev-fast`: prezzi (`usd: null`) e schemi ancora da verificare.

### Proposte
- Nessuna nuova proposta.

## 2026-12-23

Controllo senza novità per il registro. fal.ai/explore/recently-added restituisce ancora la copia salvata del 27 ottobre (24 modelli, tutti già in `seen`; pagina 2 non letta). La sezione "Recently Added" di fal.ai/models mostra 8 endpoint mai visti, tutti fuori dalle categorie del registro: sono stati aggiunti a `seen` e scartati.

### Modelli aggiunti
- Nessuno.

### Prezzi cambiati
- Nessuno. Il prezzo verificato più vecchio è del 30 novembre (23 giorni), quindi non c'era nulla da ricontrollare.

### Scartati per categoria
- 3D / materiali: comfy-org/tatami/image-to-material (materiali PBR da immagine).
- Audio: ace-music/v1/flash/text-to-music (musica), mirelo-ai/sfx2.1/text-to-audio/mono, mirelo-ai/sfx2.1/video-to-audio/mono (effetti sonori).
- Video-to-video: mirelo-ai/sfx2.1/video-to-video/mono (aggiunge effetti sonori a un video).
- Realtime / world model: alibaba/happy-oyster-1-5 (mondo interattivo).
- Lip sync / avatar parlanti: veed/fabric-2.0 (richiede traccia audio).
- Altro: ideogram/v4.6/layerize (scomposizione in livelli).

### Da ricontrollare
- `seedance-2-6-flash`, `iris360-pro`, `iris360-dev`, `iris360-dev-fast`: le pagine fal non erano leggibili nemmeno oggi; prezzi (`usd: null`) e schemi restano da verificare.

### Proposte
- Nessuna nuova proposta.

## 2026-12-22

fal.ai/explore/recently-added restituisce ancora la copia salvata del 27 ottobre (24 modelli, tutti già in `seen`; pagina 2 non letta). I modelli nuovi vengono dalla sezione "Recently Added" di fal.ai/models: 8 endpoint mai visti (Iris360 in tre varianti, Seedance 2.6 Flash in tre varianti, MAI Voice 2.1 Flash, MAI Transcribe 2 Streaming). Tutti e 8 sono stati aggiunti a `seen`. Le pagine fal dei modelli nuovi non erano leggibili oggi (permesso di lettura non concesso in un'esecuzione automatica), quindi prezzi e parametri dei nuovi modelli non sono verificati.

### Modelli aggiunti (nessuno è predefinito)

**image**
- `iris360-pro` (speridlabs/iris360-pro): panorami 360° equirettangolari 2:1 da prompt e/o fino a 10 foto, 2K/3K/4K. **Prezzo non verificato** (`usd: null`; terze parti indicano $0,324 a immagine).
- `iris360-dev` (speridlabs/iris360-dev): variante open source, 3200x1600, 50 step, fino a 4 foto. **Prezzo non verificato** (`usd: null`; terze parti indicano $0,15).
- `iris360-dev-fast` (speridlabs/iris360-dev/fast): variante Dev a 8 step, in pochi secondi. **Prezzo non verificato** (`usd: null`; terze parti indicano $0,05).
- Per tutti e tre: output `images[0].url` dedotto da Iris-Z, `default_args` vuoto. Da usare solo quando serve un panorama 360°.

**video_image_to_video**
- `seedance-2-6-flash` (bytedance/seedance-2.6/flash/image-to-video): tier veloce di Seedance 2.6, 4-30 s a 720p/1080p con audio nativo, niente 4K. **Prezzo non verificato** (`usd: null`; terze parti indicano circa $0,10-0,16/s a 720p). Parametri e output `video.url` dedotti da Seedance 2.6.

### Prezzi cambiati / ricontrollati
- `seedance-2-6`: prezzi ora verificati sulla pagina dell'endpoint image-to-video (prima erano dedotti dalla pagina reference-to-video): stessi valori, **$0,488/s a 720p**, $1,205/s a 1080p, $1,944/s a 4K. Schema confermato; `duration` in `default_args` corretto da `5` a `"5"`, perché lo schema fal accetta solo stringhe (`"auto"`, `"4"`-`"30"`).
- Nessun altro prezzo nel registro è più vecchio di 30 giorni (il più vecchio è del 30 novembre), quindi non c'erano altri controlli da fare.

### Scartati per categoria
- Reference-to-video: bytedance/seedance-2.6/flash/reference-to-video.
- Text-to-video: bytedance/seedance-2.6/flash/text-to-video.
- Audio: microsoft/mai-voice-2.1/flash/text-to-speech (sintesi vocale), microsoft/mai-transcribe-2-streaming/speech-to-text (trascrizione).

### Da ricontrollare
- `seedance-2-6-flash`, `iris360-pro`, `iris360-dev`, `iris360-dev-fast`: leggere prezzo, schema e campo di output sulle pagine fal appena sono accessibili.
- Le altre voci Seedance 2.x hanno `duration: 5` numerico: verificare se anche i loro schemi vogliono la stringa.

### Proposte
- Nessuna nuova proposta. `seedance-2-6-flash` potrebbe essere molto più economico del default `seedance-2-pro` ($0,682/s a 1080p), ma il prezzo su fal non è verificato e la qualità nemmeno. Iris360 è un modello di nicchia (solo panorami 360°) e non è un candidato a default.

## 2026-12-20

fal.ai/explore/recently-added restituisce di nuovo la copia salvata del 27 ottobre (24 modelli, tutti già in `seen`; pagina 2 non letta). Anche la sezione "Recently Added" di fal.ai/models mostra gli stessi 8 modelli di ieri. L'unico elenco con modelli mai visti è la pagina fal.ai/explore/models (copia del 26 ottobre): Krea 3 Text to Image ha il badge "New" e non era mai entrato nel registro; la pagina fal.ai/explore/krea elenca anche Krea 3 Edit e la ricerca ha fatto emergere Krea 3 Realtime. Non sono modelli usciti oggi. Tutti e 3 sono stati aggiunti a `seen`.

### Modelli aggiunti (nessuno è predefinito)

**image**
- `krea-3` (krea/v3/text-to-image): Krea 3 text-to-image con espansione del prompt. **$0,03 a immagine a 1K, $0,06 sopra 1K** (il default `image_size: auto` produce circa 2048x2048, quindi $0,06); reasoning high +$0,02. Una immagine per richiesta.
- `krea-3-edit` (krea/v3/edit): editing e composizione con Krea 3 da 1 a 8 riferimenti, con modifiche per regioni; da usare con --input-image (campo `image_urls`). **$0,03 a 1K, $0,06 sopra 1K** per l'output, più $0,02 / $0,07 per ogni riferimento (un edit con un riferimento a 1K costa $0,05).

### Prezzi cambiati / ricontrollati
- `pixelcut-expand`: prezzo ora verificato, **$0,02 a immagine** (prima `null`). Schema confermato: `image_url`, `left`/`top`/`right`/`bottom` obbligatori (0-2000 px), output `image.url`. Aggiornato `best_for` per dire che i quattro margini vanno sempre passati.
- Nessun prezzo nel registro è più vecchio di 30 giorni (il più vecchio è del 30 novembre), quindi non c'erano altri controlli da fare.

### Scartati per categoria
- Realtime: krea/v3/realtime.

### Da ricontrollare
- `seedance-2-6`: la pagina bytedance/seedance-2.6/image-to-video non è ancora leggibile; prezzi e schema restano dedotti.
- `krea-3`: lo schema letto non elenca i valori ammessi di `image_size` oltre ad `auto`; una copia più vecchia della pagina indicava i preset fal standard (square_hd, landscape_16_9, ecc.).

### Proposte
- Nessuna nuova proposta. Krea 3 costa molto meno di `nano-banana-pro` ($0,06 contro $0,15 a 2K) e Krea 3 Edit meno di `nano-banana-pro-edit`, ma la qualità non è stata verificata e fal non pubblica confronti: conviene provarli sulla stessa richiesta prima di valutarli come default.

## 2026-12-19

fal.ai/explore/recently-added: 24 modelli in pagina 1, di cui 3 mai visti (le tre varianti di Dreamina Seedance 2.6); gli altri 21 erano già in `seen`, quindi la pagina 2 non è stata letta. Tutti e 3 sono stati aggiunti a `seen`.

### Modelli aggiunti (nessuno è predefinito)

**video_image_to_video**
- `seedance-2-6` (bytedance/seedance-2.6/image-to-video): Seedance 2.6 di ByteDance, clip 4-30 s a 720p/1080p/4K con audio nativo. **$0,488/s a 720p**, $1,205/s a 1080p, $1,944/s a 4K (clip 5 s a 720p circa $2,44). La pagina dell'endpoint image-to-video non era leggibile: i prezzi al secondo sono calcolati dalle tariffe a token di Seedance 2.6 pubblicate da fal sulla pagina reference-to-video ($0,0226 / $0,0248 / $0,0100 per 1.000 token) e coincidono con un confronto prezzi di terze parti. Campo immagine `image_url` e parametri dedotti da Seedance 2.5.

### Prezzi cambiati
- Nessuno. Nessun prezzo nel registro è più vecchio di 30 giorni (il più vecchio è del 30 novembre), quindi non c'era nulla da ricontrollare.

### Scartati per categoria
- Reference-to-video: bytedance/seedance-2.6/reference-to-video.
- Text-to-video: bytedance/seedance-2.6/text-to-video.

### Da ricontrollare
- `seedance-2-6`: leggere prezzo e schema su fal.ai/models/bytedance/seedance-2.6/image-to-video appena la pagina è accessibile.
- `pixelcut-expand`: prezzo e schema ancora non verificati (pagina non trovata nemmeno oggi).

### Proposte
- Nessuna nuova proposta. `seedance-2-6` è la versione più recente della famiglia del default `seedance-2-pro` (Seedance 2.0) e aggiunge 4K e clip fino a 30 s, ma a 1080p costa $1,205/s contro $0,682/s (+77%) e la qualità non è stata verificata: conviene provarlo sulla stessa richiesta prima di valutarlo come default.

## 2026-12-18

fal.ai/explore/recently-added: 24 modelli in pagina 1, di cui 3 mai visti (Meshy T3 Preview in due varianti e Pixelcut Expand); gli altri 21 erano già in `seen`, quindi la pagina 2 non è stata letta. Tutti e 3 sono stati aggiunti a `seen`.

### Modelli aggiunti (nessuno è predefinito)

**image**
- `pixelcut-expand` (pixelcut/expand): outpainting di Pixelcut, allarga un'immagine esistente oltre i bordi; da usare con --input-image. **Prezzo non verificato** (`usd: null`): la pagina del modello non era leggibile oggi. Campo `image_url` e output `image.url` dedotti da Pixelcut Background Remover.

### Prezzi cambiati / ricontrollati
- `muse-image-2-edit`: prezzo ora verificato, **$0,01 a immagine** (prima `null`). Confermati anche i parametri (image_urls 1-10, aspect_ratio, image_size, num_images) e l'output images[0].url.
- `muse-video-2`: prezzo pieno confermato a $0,08/s. Fino alla mezzanotte PT del 1° gennaio 2027 c'è uno sconto del 50% ($0,04/s), annotato nella nota ma non nel prezzo base. Confermati `duration` (4-30 s), `resolution` (solo 720p) e `aspect_ratio`.
- Nessun prezzo nel registro è più vecchio di 30 giorni, quindi non c'erano altri controlli da fare.

### Scartati per categoria
- 3D: meshy/t3-preview/text-to-3d, meshy/t3-preview/image-to-3d.

### Da ricontrollare
- `pixelcut-expand`: leggere prezzo e schema (parametri di espansione, campo di output) su fal.ai/models/pixelcut/expand appena la pagina è accessibile.

### Proposte
- Nessuna nuova proposta. Pixelcut Expand fa solo outpainting e non è confrontabile con `nano-banana-pro`.

## 2026-12-17

fal.ai/explore/recently-added oggi è aggiornata (non più la copia del 27 ottobre): 24 modelli in pagina 1, di cui 8 mai visti (Muse Video 2 e Muse Image 2 di Meta, più una sessione MiniMax H3 Max Director); gli altri 16 erano già in `seen`, quindi la pagina 2 non è stata letta. Tutti gli 8 sono stati aggiunti a `seen`.

### Modelli aggiunti (nessuno è predefinito)

**image**
- `muse-image-2` (meta/muse-image-2): Muse Image 2 di Meta, text-to-image, $0,01 a immagine (fino a 10 per richiesta). `aspect_ratio` e `num_images` dedotti da Muse Image 1 (schema della v2 non leggibile).
- `muse-image-2-edit` (meta/muse-image-2/edit): editing con Muse Image 2, da usare con --input-image. **Prezzo non verificato** (`usd: null`): la pagina del modello non è stata leggibile oggi; il text-to-image e l'edit di Muse Image 1 costano $0,01 a immagine. Parametri dedotti da Muse Image 1 Edit.

**video_image_to_video**
- `muse-video-2` (meta/muse-video-2/image-to-video): Muse Video 2 di Meta, $0,08/s a 720p con audio (clip 5 s $0,40, 10 s $0,80), 4-30 s. Campo immagine `image_url` dedotto dall'etichetta del modulo; nome del campo `duration` non confermato.

### Prezzi cambiati
- Nessuno. Nessun prezzo nel registro è più vecchio di 30 giorni, quindi oggi non c'era nulla da ricontrollare.

### Scartati per categoria
- Video-to-video: meta/muse-video-2/video-to-video (editing video), meta/muse-video-2/continue-video (estensione).
- Reference-to-video: meta/muse-video-2/reference-to-video.
- Text-to-video: meta/muse-video-2/text-to-video.
- Realtime / sessioni: minimax/h3-max/director/start-session.

### Da ricontrollare
- `muse-image-2-edit`: leggere prezzo e schema su fal.ai/models/meta/muse-image-2/edit appena la pagina è accessibile.

### Proposte
- Nessuna nuova proposta. `muse-image-2` costa $0,01 contro $0,15 di `nano-banana-pro` e `muse-video-2` $0,08/s contro $0,682/s di `seedance-2-pro` a 1080p, ma Muse Video 2 arriva solo a 720p e per entrambi la qualità non è verificata: conviene provarli sulla stessa richiesta prima di valutarli come default.

## 2026-12-16

fal.ai/explore/recently-added restituisce ancora la copia salvata del 27 ottobre (24 modelli, tutti già in `seen`; pagina 2 non letta). I modelli nuovi vengono dalla sezione "Recently Added" di fal.ai/models (5 endpoint mai visti) e dalla coda dell'elenco Explore della stessa pagina (5 endpoint Topaz e Bria mai entrati in `seen`). Tutti e 10 sono stati aggiunti a `seen`.

### Modelli aggiunti (nessuno è predefinito)

**upscale_video**
- `topaz-video-generative` (topaz/upscale/video/generative): upscaler Topaz Starlight a diffusione, per footage vecchio o molto compresso. Circa $0,12/s fino a 1080p e $0,26/s in 4K a 30 fps (Starlight Precise 2.6, HQ, Mini, Sharp); Starlight Fast 2 costa la metà; a 60 fps il prezzo raddoppia circa. I prezzi al secondo sono ricavati dagli esempi a 10 s della pagina, che non dà una tariffa al secondo. Parametri letti dallo schema llms.txt.

### Prezzi ricontrollati (nessuna variazione)
- `minimax-h3-image`: $2,30/1M token testo in input, $3,80/1M token immagine in output. Tolta dalla nota la tariffa per le immagini in input, che vale solo per l'edit.
- `minimax-h3-image-edit`: $2,30 / $1,50 / $3,80 per 1M token (testo in input / immagine in input / immagine in output).
- `minimax-h3-highspeed`: $23/10M token testo in input, $76/10M token immagine in output.
- `minimax-h3-highspeed-edit`: $23 / $30 / $76 per 10M token.
- `kandinsky6-vsr-lite`: $0,00036 per megapixel × frame a 5 step, come `kandinsky6-vsr`. Corretti `best_for` e `default_args`: lo schema non ha un campo prompt, `upscale_factor` 2 / 2,25 (default) / 4, massimo 121 frame.
- Con questo controllo non resta nessun prezzo più vecchio di 30 giorni.

### Scartati per categoria
- 3D: bytedance/seed3d/v3, bytedance/seed3d/v3/texture.
- Video-to-video: lightricks/ltx-2.5/layout-to-render (da layout/blockout 3D a video realistico).
- Lip sync: descript/lipsync/v2.5.
- Altro (ritocco video, non upscale): topaz/bit-depth/video, topaz/sdr-to-hdr/video.
- Altro (rimozione sfondo): bria/background/remove, bria/video/background-removal, bria/video/background-removal/realtime.

### Proposte
- Nessuna nuova proposta. `topaz-video-generative` non sostituisce `topaz-video`: costa circa 6 volte tanto a 1080p ($0,12/s contro $0,02/s) e serve solo quando il sorgente è molto degradato.

## 2026-12-15

fal.ai/explore/recently-added restituisce ancora la copia salvata del 27 ottobre (24 modelli, tutti già in `seen`; pagina 2 non letta). I modelli nuovi vengono dalla sezione "Recently Added" di fal.ai/models: PixVerse V7 (uscito su fal oggi, 15 dicembre) e Kling 4.5 Preview. Dall'elenco Explore della stessa pagina è emerso anche Wan 3.0 Prime, mai entrato nel registro. Gli altri endpoint dell'elenco Explore non ancora in `seen` sono stati aggiunti a `seen` e scartati (elenco sotto).

### Modelli aggiunti (nessuno è predefinito)

**video_image_to_video**
- `pixverse-v7` (pixverse/v7/image-to-video): $0,03552/s (480p), $0,07104/s (720p), $0,14208/s (1080p), $0,2664/s (2K). Audio incluso senza sovrapprezzo, 3-60 s. Clip 5 s a 1080p ~$0,71. Campo immagine `image_url` dedotto dal modulo; `duration` e `resolution` dedotti da PixVerse V6 (schema non leggibile).
- `kling-v4-5-preview` (kling/v4.5-preview/image-to-video): $0,049/s in modalità bozza 480p, $0,197/s a 1080p (anche la conversione bozza→1080p costa $0,197/s). 3-45 s, frame iniziale e/o finale. Clip 5 s a 1080p ~$0,985. Audio non menzionato.
- `wan-3-prime` (alibaba/wan-3.0-prime/image-to-video): $0,068/s (480p), $0,14/s (720p), $0,28/s (1080p), audio generato, frame finale opzionale, 2-30 s. Parametri letti dallo schema.

### Limiti dello script media-gen
- `kling-v4-5-preview` e `wan-3-prime` usano `start_image_url` come `kling-v4` e gli HappyWan: con `generate.py` l'immagine rischia di essere ignorata. `pixverse-v7` dovrebbe usare `image_url` (compatibile), ma il nome non è confermato dallo schema.

### Prezzi ricontrollati (nessuna variazione)
- `kandinsky6-pro`: $1,40 a clip 5 s 480p a 50 step (20 step $0,58, 8 step $0,25); upscale 1080p totale $1,58, 4x $1,98.
- `kandinsky6-lite`: $0,17 a clip 5 s 480p a 10 step.
- `ltx-2-5-upscale`: $0,08/s (1080p), $0,30/s (4K), $1,20/s (8K) di video in input.
- `flashvsr-plus`: $0,0005 per megapixel di output × frame; `temporal_compression` 2 raddoppia, 1 quadruplica.
- `kandinsky6-vsr`: $0,00036 per megapixel × frame a 5 step. Corretti `best_for` e `default_args`: lo schema non ha un campo prompt (non serve), `upscale_factor` 2 / 2,25 (default) / 4, massimo 121 frame.
- Le pagine lette sono copie salvate da fal (dal 28 novembre al 10 dicembre). Restano da ricontrollare le altre voci del 2026-11-13: `minimax-h3-image` e varianti (4) e `kandinsky6-vsr-lite`.

### Scartati per categoria
- Text-to-video: pixverse/v7/text-to-video, kling/v4.5-preview/text-to-video, blackforestlabs/flux-3-max/text-to-video, bytedance/seedance-2.5/us/text-to-video.
- Reference-to-video: pixverse/v7/reference-to-video, minimax/h3-max/reference-to-video, bytedance/seedance-2.5/us/reference-to-video.
- Video-to-video: kling/v4.5-preview/draft-to-video (bozza 480p → 1080p), minimax/h3-max/extend-video.
- Lip sync: minimax/h3-max/lip-sync/image-to-video.
- Realtime / world model: minimax/h3-max/director, minimax/h3-max/reference-director, robbyant/lingbot-world-2, alibaba/abot-world-0.
- Altro (più fotogrammi chiave): blackforestlabs/flux-3-max/keyframes-to-video.

### Proposte
- Nessuna nuova proposta. `pixverse-v7` costa $0,142/s a 1080p con audio contro $0,682/s di `seedance-2-pro` (clip 5 s ~$0,71 contro ~$3,41) e arriva a 60 s e 2K; è appena uscito e la qualità non è verificata, quindi conviene aggiungerlo al confronto sulla stessa immagine con `gemini-omni-flash-1-2` ($0,1229/s) e `vidu-q4` ($0,12/s).

## 2026-12-14

Nessun modello nuovo. fal.ai/explore/recently-added restituisce ancora la copia salvata del 27 ottobre (24 modelli, tutti già in `seen`; pagina 2 non letta). Anche le sezioni "Recently Added" di fal.ai/models e fal.ai/explore e il carosello in evidenza mostrano solo modelli già visti, e le note di rilascio fal (aggiornate al 12 dicembre) non annunciano modelli nuovi dopo il 10 dicembre.

### Prezzi cambiati
- `vidu-q4`: la promozione -30% è scaduta il 30 novembre 2026. Nuove tariffe al secondo: 540p $0,045 (era $0,0315), 720p $0,095 (era $0,0665), 1080p $0,12 (era $0,084), 2K $0,19 (era $0,133), 4K $0,39 (era $0,273). Clip 5 s a 1080p: ~$0,60 invece di ~$0,42. Tolto "molto economico" da `best_for`.

### Prezzi ricontrollati (nessuna variazione)
- `pixverse-v6-max`: con audio $0,081 / $0,099 / $0,135 / $0,252 al secondo (360p-1080p); senza audio $0,054 / $0,081 / $0,099 / $0,198.
- `grok-imagine-1-5-lite`: $0,02/s (480p), $0,03/s (720p), $0,14/s (1080p), +$0,01 per immagine in input.
- `topaz-video`: $0,01/s fino a 720p, $0,02/s fino a 1080p, $0,08/s oltre; doppio a 60 fps, Gaia 2 a metà prezzo.
- `flux-3-edit`: $0,048 per immagine 1K (1 MP); la pagina dice che il prezzo varia con la risoluzione ma non dà le altre fasce. Letta da una copia salvata del 27 ottobre.
- Restano da ricontrollare le altre voci del 2026-11-13: `minimax-h3-image` e varianti (4), `kandinsky6-pro`, `kandinsky6-lite`, `ltx-2-5-upscale`, `flashvsr-plus`, `kandinsky6-vsr`, `kandinsky6-vsr-lite`.

### Scartati per categoria
- Nessuno (nessun modello nuovo).

### Proposte
- Nessuna nuova proposta. Aggiornata la proposta del 2026-11-13 su `vidu-q4`: ora costa $0,12/s a 1080p contro $0,682/s di `seedance-2-pro` e $0,1229/s di `gemini-omni-flash-1-2`, quindi il vantaggio di prezzo su Gemini Omni Flash è quasi sparito.

## 2026-12-13

fal.ai/explore/recently-added restituisce di nuovo un elenco aggiornato (24 modelli, senza date). Nuovi rispetto a `seen`: i tre endpoint Magi-2 di Sand AI (usciti il 24 novembre 2026). `fal-ai/recast-pro` era già in `seen` come `recast-pro`: aggiunto l'id completo. La pagina 1 conteneva modelli già visti, quindi la pagina 2 non è stata letta.

### Modelli aggiunti (nessuno è predefinito)

**video_image_to_video**
- `magi-2` (sand-ai/magi-2/image-to-video): $0,10/s, solo 1080p a 25 fps, audio incluso allo stesso prezzo, 4-30 s, frame finale opzionale. Clip da 5 s circa $0,50. Il campo immagine `image_url` è dedotto dal modulo della pagina: lo schema API non era leggibile.

### Prezzi ricontrollati (nessuna variazione)
- `nano-banana-2-1`: $0,040 (1K), $0,059 (2K), $0,134 (4K).
- `nano-banana-2-1-edit`: $0,044 (1K), $0,063 (2K), $0,138 (4K).
- `seedance-2-fast`: $0,2419/s a 720p.
- `kling-v3-pro`: $0,112/s senza audio, $0,168/s con audio, $0,196/s con controllo voce.
- `kling-v3-4k`: $0,42/s con o senza audio.
- Le pagine lette sono copie salvate da fal del 26-27 ottobre 2026: i valori coincidono con il registro, ma non sono stati letti su una pagina aggiornata oggi. Restano da ricontrollare le altre voci del 2026-11-13 (tra cui `flux-3-edit`, `pixverse-v6-max`, `vidu-q4` e gli upscaler video).

### Scartati per categoria
- Text-to-video: sand-ai/magi-2/text-to-video.
- Reference-to-video: sand-ai/magi-2/reference-to-video.
- Video-to-video: fal-ai/recast-pro (trasferimento di movimento, già scartato come `recast-pro`).

### Proposte
- Nessuna nuova proposta. `magi-2` costa $0,10/s a 1080p con audio contro $0,682/s di `seedance-2-pro` (clip 5 s: ~$0,50 contro ~$3,41). Costa anche meno di `gemini-omni-flash-1-2` ($0,1229/s, già proposto), ma più di `vidu-q4` ($0,084/s). Mancano benchmark pubblici, quindi la qualità non è verificata: conviene includerlo nel confronto sulla stessa immagine, soprattutto per clip oltre 15 s.

## 2026-12-12

fal.ai/explore/recently-added restituisce ancora la copia salvata del 27 ottobre. La sezione "Recently Added" di fal.ai/explore (letta oggi) contiene gli stessi 8 modelli di ieri, già visti. I modelli nuovi vengono dal carosello in evidenza della stessa pagina: MiniMax H3, MiniMax H3 Max e Seedance 2.5 US non erano mai entrati nel registro. La versione globale di Seedance 2.5 image-to-video è stata aggiunta insieme alla versione US. Non sono modelli usciti oggi: sono disponibili su fal almeno da fine ottobre.

### Modelli aggiunti (nessuno è predefinito)

**video_image_to_video**
- `minimax-h3` (minimax/h3/image-to-video): $0,05/s (480P), $0,06/s (768P), $0,13/s (2K), $0,16/s (4K). 2K e 4K sono upscale da 768P. Niente audio generato. Usa `image_url`.
- `minimax-h3-max` (minimax/h3-max/image-to-video): $0,05/s (480P), $0,08/s (768P), $0,16/s (1080P). Variante post-addestrata, più fedele al prompt. Usa `image_url`.
- `seedance-2-5` (bytedance/seedance-2.5/image-to-video): $0,2205/s (480p), $0,473/s (720p), $1,164/s (1080p), $1,84/s (4K). Audio incluso, 4-30 s, frame finale opzionale.
- `seedance-2-5-us` (bytedance/seedance-2.5/us/image-to-video): stessi prezzi (4K senza prezzo sulla pagina US), hosting negli Stati Uniti.
- I prezzi MiniMax vengono da copie salvate della pagina (26-27 ottobre) e da un articolo fal di settembre: sono concordanti, ma non sono stati letti su una pagina aggiornata oggi. Le pagine API non riportano cifre.

### Prezzi ricontrollati
- Nessuno: nessun modello ha `pricing.verified` più vecchio di 30 giorni (i più vecchi sono del 2026-11-13, 29 giorni fa). Da domani le voci del 2026-11-13 entrano nel ricontrollo.

### Scartati per categoria
- Text-to-video: minimax/h3-max/text-to-video.

### Proposte
- Nessuna nuova proposta. `seedance-2-5` costa più di `seedance-2-pro` a pari risoluzione ($1,164/s contro $0,682/s a 1080p; $0,473/s contro $0,3034/s a 720p): conviene solo per clip oltre 15 s o in 4K. `minimax-h3` costa $0,13/s a 2K, ma `gemini-omni-flash-1-2` e `vidu-q4` sono già proposti a un prezzo simile o inferiore: conviene includerlo nel confronto sulla stessa immagine.

## 2026-12-11

fal.ai/explore/recently-added restituisce ancora la copia salvata del 27 ottobre (tutti modelli già visti). I modelli nuovi sono stati presi dalla sezione "Recently Added" di fal.ai/models e dal banner in cima alla stessa pagina (FLUX 3 Max Image to Video); `flux-3/image-to-video` e la sua modalità draft, mai entrati nel registro, sono emersi da una ricerca sullo stesso tema. Ripresi anche i due modelli rimasti in sospeso ieri.

### Modelli aggiunti (nessuno è predefinito)

**video_image_to_video**
- `flux-3-max-video` (blackforestlabs/flux-3-max/image-to-video): $0,17/s (720p), $0,29/s (1080p), $0,40/s (2K), $0,80/s (4K); audio nativo, frame finale opzionale, 5-20 s. Campo immagine `image_url`.
- `flux-3-video` (blackforestlabs/flux-3/image-to-video): $0,17/s (720p), $0,29/s (1080p), $0,32/s (1440p), $0,47/s (4K); audio nativo, 5-20 s.
- `flux-3-video-draft` (blackforestlabs/flux-3/image-to-video/draft): $0,06/s, solo 720p; anteprima economica.
- `flux-3-1-video` (blackforestlabs/flux-3.1/image-to-video): $0,12/s (720p), $0,22/s (1080p), $0,28/s (1440p), $0,41/s (4K); audio incluso, 5-20 s. Era in sospeso dal 2026-12-10.
- `flux-3-1-video-fast` (blackforestlabs/flux-3.1/fast/image-to-video): $0,10/s (720p), $0,20/s (1080p), $0,26/s (1440p), $0,39/s (4K).
- `kling-v4-flash` (kling/v4/flash/image-to-video): $0,094/s, solo 720p, 3-20 s. Era in sospeso dal 2026-12-10.
- Per tutti i FLUX la generazione avviene a 720p: le risoluzioni superiori sono ottenute con un upscale.

### Limiti dello script media-gen
- `kling-v4-flash` usa `start_image_url` come `kling-v4` e gli HappyWan: con `generate.py` l'immagine rischia di essere ignorata. I modelli FLUX usano `image_url` e sono compatibili.

### Prezzi ricontrollati
- Nessuno: nessun modello ha `pricing.verified` più vecchio di 30 giorni (i più vecchi sono del 2026-11-13, 28 giorni fa).

### Scartati per categoria
- Text-to-video: blackforestlabs/flux-3.1/fast/text-to-video.
- Reference-to-video: blackforestlabs/flux-3.1/fast/reference-to-video.
- Altro (più fotogrammi chiave, non un singolo frame iniziale): blackforestlabs/flux-3/keyframes-to-video, blackforestlabs/flux-3/keyframes-to-video/draft, blackforestlabs/flux-3/first-last-frame-to-video.

### Proposte
- Nessuna nuova proposta. `flux-3-max-video` costa $0,29/s a 1080p contro $0,682/s di `seedance-2-pro`, ma è più caro di `gemini-omni-flash-1-2` ($0,1229/s, già proposto) e la qualità non è verificata: conviene includerlo nel confronto sulla stessa immagine.

## 2026-12-10

fal.ai/explore/recently-added restituiva ancora una copia salvata del 27 ottobre. La sezione "Recently Added" di oggi è stata letta da `fal.ai/explore?categories=image-to-video`: mostra 8 modelli, tutti nuovi. Altri modelli mancanti dal registro (Nano Banana 3, GPT Image 2.6, HappyWan, Gemini Omni Flash 1.2) sono stati trovati con la ricerca web. L'elenco completo non era leggibile, quindi potrebbe essere sfuggito qualche modello uscito nelle ultime settimane.

### Modelli aggiunti (nessuno è predefinito)

**image**
- `nano-banana-3-edit` (google/nano-banana-3/edit): a token, stesse tariffe di `nano-banana-3` (`usd: null`). Parametri non verificati, `default_args` vuoto.
- `gpt-image-2-6-flare` e `gpt-image-2-6-flare-edit` (openai/gpt-image-2.6/flare): a token, output immagine $30/1M, input $8/1M (`usd: null`).
- `gpt-image-2-6-sunburst` e `gpt-image-2-6-sunburst-edit` (openai/gpt-image-2.6/sunburst): stesse tariffe, più precisi e più lenti.

**video_image_to_video**
- `happy-wan` (alibaba/happy-wan/image-to-video): $0,05/s (480p), $0,10/s (720p), $0,20/s (1080p), audio incluso, fino a 45 s. Promo -50% fino al 14/12/2026, non considerata.
- `happy-wan-prime` (alibaba/happy-wan/prime/image-to-video): $0,068/s (480p), $0,14/s (720p), $0,28/s (1080p).
- `happy-wan-us-prime` (alibaba/happy-wan/us/prime/image-to-video): stessi prezzi, endpoint USA.
- `gemini-omni-flash-1-2` (google/gemini-omni-flash/v1.2/image-to-video): $0,0273/s (360p), $0,0819/s (720p), $0,1229/s (1080p), $0,2457/s (4K), audio incluso, 3-15 s.

**upscale_video**
- `gemini-omni-flash-1-2-upscale` (google/gemini-omni-flash/v1.2/upscale): $0,041/s (da 720p a 1080p), $0,0819/s (da 360p a 1080p), $0,1638/s (a 4K); video fino a 15 s.

**upscale_image**
- `nano-banana-3-upsample` (google/nano-banana-3/upsample): fino a 8K, a token (`usd: null`); output `images[0].url`.

### Voci aggiornate
- `nano-banana-3`: ora sono noti i parametri; `default_args` = aspect_ratio auto, resolution 2K, num_images 1. Prezzo invariato.

### Limiti dello script media-gen
- `generate.py` invia sempre l'immagine come `image_url`. `happy-wan`, `happy-wan-prime`, `happy-wan-us-prime` e il già presente `kling-v4` usano `start_image_url`: l'immagine rischia di essere ignorata e la clip pagata lo stesso.
- `gemini-omni-flash-1-2-upscale` e `nano-banana-3-upsample` richiedono un prompt e usano `resolution` invece di `upscale_factor`: con lo script attuale probabilmente falliscono.

### Da riprovare al prossimo controllo
- blackforestlabs/flux-3.1/image-to-video e kling/v4/flash/image-to-video: pagine non raggiungibili da questa esecuzione. Non aggiunti né al registro né a `seen`.

### Prezzi ricontrollati (nessuna variazione)
- `nano-banana-pro`: $0,15 a 1K/2K, $0,30 a 4K (pagina letta oggi).
- `nano-banana-pro-edit`: $0,15 confermato su fal.ai/pricing (copia del 9 dicembre); 4K il doppio.
- `gpt-image-2`: tariffe a token confermate (copia del 10 dicembre). La pagina ora usa l'id `openai/gpt-image-2`; `fal_id` non modificato.
- `topaz-image`: $0,08 / $0,16 / $0,32 / $1,36 (copia del 9 dicembre).
- `seedance-2-pro`: confermata solo la tariffa a token da cui derivano i prezzi ($0,014 per 1.000 token, copia del 9 dicembre); i valori al secondo non sono stati riletti su una pagina aggiornata.

### Scartati per categoria
- Text-to-video: alibaba/happy-wan/text-to-video, alibaba/happy-wan/prime/text-to-video, alibaba/happy-wan/us/prime/text-to-video, blackforestlabs/flux-3.1/text-to-video.
- Reference-to-video (riferimenti multipli, non frame iniziale): alibaba/happy-wan/reference-to-video, alibaba/happy-wan/prime/reference-to-video, alibaba/happy-wan/us/prime/reference-to-video, blackforestlabs/flux-3.1/reference-to-video, google/gemini-omni-flash/v1.2/reference-to-video.
- Video-to-video: alibaba/happy-wan/edit-video, alibaba/happy-wan/extend-video, alibaba/happy-wan/us/prime/extend-video, google/gemini-omni-flash/v1.2/edit.
- Altro: google/nano-banana-3/segment (ritaglio oggetti), google/nano-banana-3/layer-decomposition (scomposizione in livelli), google/nano-banana-3/dense-perception (segmentazione e profondità), recraft/remove-background (rimozione sfondo).

### Proposte
- Vedi la proposta del 2026-12-10 in "## Proposte": valutare `gemini-omni-flash-1-2` come default di `video_image_to_video`. Per `nano-banana-3` ora ci sono l'endpoint edit e i valori dei parametri: manca solo misurare il costo reale.

## 2026-12-09

fal.ai/explore/recently-added non era leggibile in versione aggiornata: WebFetch restituiva solo una copia salvata del 27 ottobre (tutti modelli già visti) e la pagina `?page=1` richiedeva un permesso che in un'esecuzione automatica non arriva. È stata usata la sezione "Recently Added" di fal.ai/models (letta in diretta), che mostra solo 8 modelli, tutti nuovi; a questi si aggiunge `google/nano-banana-3` (text-to-image), trovato con una ricerca. I controlli del 2026-12-06 e 2026-12-07 ("nessuna novità") potrebbero aver letto la stessa copia vecchia e quindi aver perso modelli usciti in quei giorni.

### Modelli aggiunti (nessuno è predefinito)

**image**
- `nano-banana-3` (google/nano-banana-3): nuova generazione Google, output fino a 8K, sfondi trasparenti, controllo di colori e font, livelli SVG modificabili; output `images[0].url`. Prezzo a token: output immagine $35,294/1M (come Nano Banana 2.1), input testo e immagine $1,764/1M, output testo e ragionamento $8,823/1M; la pagina non dà un costo per immagine, quindi `usd` è null. La pagina mostra solo `aspect_ratio` 1:1 e `resolution` 4K nell'esempio: `default_args` vuoto.

### Da riprovare al prossimo controllo
- google/nano-banana-3/edit (image editing) e google/nano-banana-3/upsample (upscale immagini): categorie da tenere, ma le pagine dei modelli non erano raggiungibili da questa esecuzione. Non sono stati aggiunti a `seen`, così il prossimo controllo li riprende.

### Prezzi ricontrollati
- Nessuno: nessun modello ha `pricing.verified` più vecchio di 30 giorni (i più vecchi sono del 2026-11-09, esattamente 30 giorni fa; il prossimo controllo li ricontrolla).

### Scartati per categoria
- 3D: meshy/v7.5/multi-image-to-3d, meshy/v7.5/image-to-3d, meshy/v7.5/text-to-3d.
- Video-to-video: recast-pro (motion transfer; id come mostrato nell'elenco).
- Altro: google/nano-banana-3/svg-layering (scomposizione in livelli SVG), google/nano-banana-3/video-to-image (video-to-image).

### Proposte
- Vedi la proposta del 2026-12-09 in "## Proposte": valutare `nano-banana-3` come default di `image`.

## 2026-12-05

Controllo di fal.ai/explore/recently-added, pagina 1 (24 modelli): 11 nuovi, 13 già visti. La pagina 2 non è stata aperta. Nota: la prima lettura della pagina ha restituito una versione vecchia dell'elenco (tutti modelli già visti); una seconda lettura con `?page=1` ha mostrato quella aggiornata, usata qui.

### Modelli aggiunti (nessuno è predefinito)

**image**
- `flux-3-1-edit` (blackforestlabs/flux-3.1/edit-image): $0,03 a immagine (1K), $0,06 (2K), $0,28 (4K); fino a 10 riferimenti, controllo del layout; output `images[0].url`. Ripreso dal controllo del 2026-12-04.
- `flux-3-1-fast` (blackforestlabs/flux-3.1/fast/text-to-image): $0,015 (1K), $0,04 (2K), $0,11 (4K); modalità veloce per volumi alti; output `images[0].url`.
- `flux-3-1-fast-edit` (blackforestlabs/flux-3.1/fast/edit-image): $0,015 (1K), $0,04 (2K), $0,11 (4K); fino a 10 riferimenti; output `images[0].url`.
- Per tutti e tre il prezzo dipende solo dalla risoluzione; la pagina non elenca i parametri (schema OpenAPI bloccato), quindi `default_args` è vuoto.

**upscale_video**
- `kandinsky-vsr-v2` (kandinsky/video-sr/v2): $0,0003 per megapixel di output × frame (1920×1080 con 121 frame ~ $0,075, circa $0,015/s a 24 fps); output `video.url`. `usd` lasciato a null perché il prezzo non è al secondo.

**upscale_image**
- `kandinsky-isr-v2` (kandinsky/image-sr/v2): $0,001 per megapixel di output, arrotondato al MP intero (output 4096×2304 ~ $0,009); ~2 s; output `image.url`. `usd` lasciato a null perché il prezzo è a megapixel.

### Prezzi ricontrollati
- Nessuno: nessun modello ha `pricing.verified` più vecchio di 30 giorni (il più vecchio è del 2026-11-09, 26 giorni fa).

### Scartati per categoria
- 3D: tripo3d/h3.5/multiview-to-3d, tripo3d/h3.5/image-to-3d, tripo3d/h3.5/text-to-3d.
- Video-to-video: lightricks/ltx-2.5/shot-edit, fal-ai/rife/exr (interpolazione fotogrammi).
- Altro: baidu/unlimited-svg (vettorializzazione da immagine a SVG).

### Proposte
- Nessuna nuova proposta. `kandinsky-isr-v2` costa circa un decimo di `topaz-image` (~$0,009 contro $0,08 per un output di 9 MP) e `kandinsky-vsr-v2` costa meno di `topaz-video` (~$0,015/s contro $0,02/s a 1080p), ma la qualità non è verificata e mancano i parametri (fattore di scala, modello): restano alternative economiche da provare. `flux-3-1-fast` ($0,015 a 1K) è la scelta più economica della famiglia FLUX, non un sostituto di `nano-banana-pro`.

## 2026-12-04

Controllo di fal.ai/explore/recently-added, pagina 1 (24 modelli): 6 nuovi, 18 già visti. La pagina 2 non è stata aperta.

### Modelli aggiunti (nessuno è predefinito)

**image**
- `flux-3-1` (blackforestlabs/flux-3.1/text-to-image): $0,03 a immagine (1K), $0,06 (2K), $0,28 (4K); il prezzo dipende solo dalla risoluzione. Layout controllabile per regioni, texture più realistiche, testo migliorato; output `images[0].url`. Parametri non verificati, `default_args` vuoto.

### Da riprovare al prossimo controllo
- blackforestlabs/flux-3.1/fast/text-to-image, blackforestlabs/flux-3.1/edit-image, blackforestlabs/flux-3.1/fast/edit-image: categorie text-to-image e image editing, ma le pagine dei modelli non erano raggiungibili da questa esecuzione. Non sono stati aggiunti a `seen`, così il prossimo controllo li riprende.

### Prezzi ricontrollati
- `flux-3`: la pagina ora indica tutti i livelli: $0,041 (768×768), $0,048 (1K, invariato), $0,07 (1,5K), $0,10 (2K), $0,607 (4K). Aggiornati `by_resolution` e `verified`.
- Nessun modello ha `pricing.verified` più vecchio di 30 giorni (il più vecchio è del 2026-11-09).

### Scartati per categoria
- Video-to-video: lightricks/ltx-2.5/compositing, veed/reframe.

### Proposte
- Nessuna nuova proposta. `flux-3-1` costa molto meno di `nano-banana-pro` ($0,03 contro $0,15 a 1K; $0,28 contro $0,30 a 4K) ed è più economico di `flux-3` a ogni risoluzione, ma la qualità fotografica non è verificata e l'editing 3.1 non è ancora nel registro.

## 2026-12-02

Controllo di fal.ai/explore/recently-added, pagina 1 (24 modelli): 5 nuovi, 19 già visti. La pagina 2 non è stata aperta.

### Modelli aggiunti (nessuno è predefinito)

**upscale_image**
- `bria-upscale-exact` (bria/upscale/image/exact): $0,08 a immagine fino a 24 MP di output, $0,16 fino a 48 MP, $0,24 fino a 72 MP. Upscale fedele che conserva volti, testo e colori; output `image.url`. La pagina non indica i valori ammessi per `upscale_factor` (l'esempio è 4x), quindi `default_args` è vuoto.

### Prezzi ricontrollati
- Nessuno: nessun modello ha `pricing.verified` più vecchio di 30 giorni (il più vecchio è del 2026-11-09).

### Scartati per categoria
- Audio: bytedance/seed-audio-1.5/stem-separation, bytedance/seed-audio-1.5/text-to-audio, bytedance/seed-audio-1.5/video-dubbing.
- Video-to-video: bytedance/seed-audio-1.5/video-translation (traduzione e doppiaggio di video).

### Proposte
- Nessuna nuova proposta. `bria-upscale-exact` costa come `topaz-image` fino a 48 MP ($0,08 / $0,16) e meno tra 48 e 72 MP ($0,24 contro $0,32), ma la qualità non è verificata e non ha la scelta del modello di Topaz: resta un'alternativa, non un sostituto.

## 2026-12-01

Controllo di fal.ai/explore/recently-added, pagine 1 e 2 (48 modelli): 24 nuovi in pagina 1, pagina 2 tutta già vista.

### Modelli aggiunti (nessuno è predefinito)

**image**
- `fibo-2` (bria/fibo-2/generate): $0,04 a immagine (~1 MP). Addestrato solo su dati con licenza, 21 formati, prompt strutturato VGL.
- `fibo-2-edit` (bria/fibo-2/edit): $0,04 a immagine; campo `image_urls` (1-4 immagini), testo in `instruction`, maschera opzionale.
- `ideogram-vector` (ideogram/vector/text-to-vector): output SVG; $0,13 (low), $0,16 (medium), $0,20 (high) per SVG, high con riferimenti $0,32.

**video_image_to_video**
- `kling-v4` (kling/v4/image-to-video): $0,157/s (720p), $0,235/s (1080p); 3-30 s, keyframe intermedi e finali, multi-shot. Audio non menzionato.
- `heygen-video` (heygen/heygen-video/image-to-video): $0,02/s (480p/768p), $0,06/s (1080p/2K), con suono generato; 5-15 s. La pagina mostra ancora una promo -50% scaduta il 31/10/2026, non considerata.

### Prezzi ricontrollati
- Nessuno: nessun modello ha `pricing.verified` più vecchio di 30 giorni (il più vecchio è del 2026-11-09).

### Scartati per categoria
- Training/LoRA: blackforestlabs/flux-3/klein edit-image/lora, text-to-image/lora, base/edit-image/lora, base/text-to-image/lora, base/trainer, base/trainer/edit.
- Realtime/mondi interattivi: vast/eden-live-5b-game, vast/eden-live-14b-game.
- Video-to-video: vast/eden-live-5b-video, vast/eden-live-14b-video, kling/v4/video-to-video/edit, kling/v4/reference-to-video, minimax/h3-max/reframe-video, heygen/heygen-video/reference-to-video (nuova scena da riferimenti multipli, non frame iniziale).
- Text-to-video: heygen/heygen-video/text-to-video, kling/v4/text-to-video.
- Audio: heygen/heygen-voice, heygen/heygen-voice/turbo.
- Altro: ideogram/vector/image-to-vector (vettorializzazione).

### Proposte
- Nessuna nuova proposta. Restano aperte quelle del 2026-11-13. `kling-v4` ($0,235/s a 1080p) e `heygen-video` ($0,06/s a 1080p) sono candidati da confrontare con `seedance-2-pro` ($0,682/s) insieme a `vidu-q4`, ma la qualità non è verificata.

## 2026-11-30

Controllo di fal.ai/explore/recently-added, pagine 1 e 2 (48 modelli, 47 nuovi).

### Modelli aggiunti (nessuno è predefinito)

**image**
- `ideogram-v4-6` (ideogram/v4.6): $0,06 a immagine (medium, fino a 2K); da $0,008 (very_low) a $0,20 (high oltre 2K). Sfondo trasparente.
- `ideogram-v4-6-edit` (ideogram/v4.6/edit): $0,06 (medium, fino a 2K), high $0,22; campo immagine `image_url`, maschera opzionale.
- `recraft-v4-1-flash` (recraft/v4.1/flash/v2/text-to-image): $0,007 a immagine.
- `mai-image-2-7` e `mai-image-2-7-edit` (Microsoft): a token, ~$0,035 / ~$0,043 per 1024×1024 (`usd: null`).
- `mai-image-2-7-flash` e `mai-image-2-7-flash-edit`: a token, ~$0,010 / ~$0,013 per 1024×1024 (`usd: null`).
- `kling-v4-image` e `kling-v4-image-edit`: $0,063 (2K), $0,094 (4K), $0,157 (8K); edit +$0,003 per riferimento.
- `kling-v4-long-image` (layout lunghi web/e-commerce): $0,549 (1K), $0,596 (2K); output `image.url`.
- `seedream-5-5` e `seedream-5-5-edit`: $0,03 (1K/1,5K), $0,0405 (2K); edit +$0,012 per immagine in input.
- `seedream-5-pro-us` e `seedream-5-pro-us-edit` (endpoint USA): $0,0675 fino a 1536², $0,135 fino a 2048²; edit provvisorio +$0,0045 per immagine aggiuntiva.
- `iris-z` ($0,10 fino a 1 MP) e `iris-z-small` ($0,03 fino a 1 MP); parametri non verificati.

**video_image_to_video**
- `seedance-2-5-flash` (bytedance/seedance-2.5/flash/image-to-video): ~$0,1442/s (480p), ~$0,3094/s (720p), audio incluso; max 720p, 4-30 s.

### Prezzi ricontrollati
- Nessuno: nessun modello ha `pricing.verified` più vecchio di 30 giorni.

### Scartati per categoria
- 3D: hunyuan-3d/v3.6 (image-to-3d, text-to-3d), hyper3d/lowpoly (mesh-to-3d, text-to-3d, image-to-3d), hyper3d/rigging, hyper3d/rigging/animations, speridlabs/idol/max, speridlabs/idol/max/turbo.
- Training/LoRA: krea/v3/edit/lora, krea/v3/text-to-image/lora, krea/v3/trainer, krea/v3/trainer/edit.
- Audio: bytedance/seed-tts/v3.
- Text-to-video: heygen/avatar-6/identity-to-video, heygen/avatar-6/turbo/identity-to-video, bytedance/seedance-2.5/flash/text-to-video.
- Video-to-video: heygen/avatar-6/ref-video-to-video, heygen/avatar-6/turbo/ref-video-to-video, bytedance/seedance-2.5/flash/reference-to-video (riferimenti multipli, non frame iniziale).
- Avatar parlanti (richiedono traccia audio, non adatti all'image-to-video generico): heygen/avatar-6/image-to-video ($0,10/s 1080p), heygen/avatar-6/turbo/image-to-video ($0,05/s 1080p).
- Altro: recraft/vectorize/pro (vettorializzazione), bria/rmbg-3 (rimozione sfondo), speridlabs/iris-z e iris-z/small (stima di profondità), iris-z depth-to-image e text-to-rgbd (normale e small).

### Proposte
- Nessuna nuova proposta. Restano aperte quelle del 2026-11-13.

## 2026-11-13

Primo controllo di fal.ai/explore/recently-added (pagine 1 e 2, 48 modelli).

### Modelli aggiunti (nessuno è predefinito)

**image**
- `nano-banana-2-1` (google/nano-banana-2.1): ~$0,04 (1K), $0,059 (2K), $0,134 (4K) a immagine, stime fal, fatturazione a token.
- `nano-banana-2-1-edit` (google/nano-banana-2.1/edit): ~$0,044 / $0,063 / $0,138 a immagine (1K/2K/4K).
- `flux-3` (blackforestlabs/flux-3/text-to-image): $0,048 a 1K; 2K/4K non indicati.
- `flux-3-edit` (blackforestlabs/flux-3/edit-image): $0,048 a 1K.
- `minimax-h3-image`, `minimax-h3-image-edit`, `minimax-h3-highspeed`, `minimax-h3-highspeed-edit`: solo prezzo a token, nessun prezzo fisso (`usd: null`).

**video_image_to_video**
- `pixverse-v6-max`: $0,252/s a 1080p con audio ($0,198 senza).
- `vidu-q4`: $0,084/s a 1080p, audio nativo; da $0,0315 (540p) a $0,273 (4K).
- `kandinsky6-pro`: $1,40 a clip 5 s 480p (~$0,28/s).
- `kandinsky6-lite`: $0,17 a clip 5 s 480p (~$0,034/s).
- `grok-imagine-1-5-lite`: $0,03/s a 720p, $0,14/s a 1080p, +$0,01 per immagine.

**upscale_video**
- `ltx-2-5-upscale`: $0,08/s (1080p), $0,30/s (4K), $1,20/s (8K).
- `flashvsr-plus`: $0,0005 per megapixel × frame (`usd: null`, vedi nota).
- `kandinsky6-vsr`, `kandinsky6-vsr-lite`: $0,00036 per megapixel × frame (`usd: null`); parametri non verificati.

### Prezzi ricontrollati (invariati, data aggiornata)
- `seedance-2-fast`: $0,2419/s (720p).
- `kling-v3-pro`: $0,168/s con audio, $0,112 senza; aggiunto voice control $0,196/s.
- `kling-v3-4k`: $0,42/s, uguale con o senza audio.
- `topaz-video`: $0,01 / $0,02 / $0,08 al secondo; aggiunto blocco `pricing`. Gaia 2 costa la metà.

### Non aggiunti
- Seedream 5.5 text-to-image ed edit: pagine fal non leggibili oggi. Lasciati fuori da `seen` per riprovarli domani.

### Scartati per categoria
- 3D: meshy/rigging, meshy/rigging/multi-animation, meshy/t2 (text/image-to-3d), meshy/t2.5 (text/image-to-3d), meshy/relief, meshy/n1/retexture, meshy/v6-lite/retexture, microsoft/moge-3, microsoft/moge-2.
- Audio/testo: mureka podcast, song, instrumental, lyrics, lyrics-video.
- Text-to-video: pixverse/v6/max, kandinsky6-pro, kandinsky6-lite, grok-imagine-video/v1.5/lite.
- Video-to-video: ltx-2.5 hdr, reframe, alpha-gen; minimax h3-max relight, recast, h3-max-turbo extend-video; vidu/q4/reference-to-video.
- Altro: bytedance/seedream/v5.5/layerize (scomposizione in livelli), fal-ai/marigold-v2 (stima di profondità).

### Proposte
Vedi sotto: Nano Banana 2.1 per "image" e Vidu Q4 per "video_image_to_video".

## 2026-11-09 — prima versione

- Aggiunto il blocco `pricing` a ogni modello.
- Nano Banana Pro e Nano Banana Pro Edit: $0,15/immagine (4K il doppio). Il vecchio "~$0,04" era sbagliato.
- Seedance 2.0 Pro: 720p $0,3034/s, 1080p $0,682/s.
- GPT Image 2: prezzo a token, nessun prezzo fisso per immagine.
- Topaz image upscale: $0,08 fino a 24MP, $0,16 fino a 48MP, $0,32 fino a 96MP, $1,36 fino a 512MP.
- Aggiunta la sezione `recently_added` per tenere traccia dei modelli già esaminati.

## Proposte

- **2026-11-13, image: valutare `nano-banana-2-1` come default al posto di `nano-banana-pro`.** È il modello Google più recente, forte sul testo nelle immagini e sui formati larghi, e costa molto meno: ~$0,059 a 2K contro $0,15 (4K: $0,134 contro $0,30). Da provare prima su qualche prompt realistico, perché la qualità fotografica rispetto al Pro non è verificata.
- **2026-11-13, video_image_to_video: valutare `vidu-q4` al posto di `seedance-2-pro`.** Audio nativo, fino a 4K e 16 s, a $0,084/s a 1080p contro $0,682/s (circa 8 volte meno: clip 5 s ~$0,42 contro ~$3,41). Da confrontare sulla qualità del movimento prima di cambiare. *Aggiornamento 2026-12-14: la promozione è finita il 30 novembre; ora costa $0,12/s a 1080p (clip 5 s ~$0,60), sempre circa 5,7 volte meno di `seedance-2-pro` e poco meno di `gemini-omni-flash-1-2` ($0,1229/s).*
- **2026-12-09, image: valutare `nano-banana-3` come default al posto di `nano-banana-pro`.** È il successore diretto di Nano Banana Pro: output fino a 8K (il Pro arriva a 4K), sfondi trasparenti, controllo di colori e font. Prezzo: il Pro costa $0,15 a immagine ($0,30 a 4K); Nano Banana 3 è a token con lo stesso prezzo dell'output immagine di Nano Banana 2.1 ($35,294/1M), ma fal non pubblica un costo per immagine, quindi va misurato con una generazione di prova a 2K. Prima di cambiare servono anche l'endpoint edit (non ancora nel registro) e i valori ammessi di `aspect_ratio` e `resolution`.
- **2026-12-10, video_image_to_video: valutare `gemini-omni-flash-1-2` come default al posto di `seedance-2-pro`.** Audio nativo, frame finale opzionale, fino a 4K e 15 s, a $0,1229/s a 1080p contro $0,682/s (circa 5,5 volte meno: clip 5 s ~$0,61 contro ~$3,41). Usa `image_url`, quindi è compatibile con lo script attuale. `vidu-q4` resta più economico ($0,084/s a 1080p; dal 2026-12-14 $0,12/s, quasi alla pari). La qualità non è verificata: conviene confrontare i tre sulla stessa immagine prima di cambiare.
