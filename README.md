# Argine, APK

Questo repository pubblica gli APK di **Argine**, app Android personale. Il codice sorgente sta in un repository privato: qui ci sono solo le release.

## Installare

1. Apri l'[ultima release](https://github.com/andreaferraboli/argine-apk/releases/latest) dal telefono.
2. Scarica `argine.apk`.
3. Apri il file e consenti l'installazione da questa fonte quando Android lo chiede.
4. Gli aggiornamenti successivi si installano sopra la versione esistente: l'APK è sempre firmato con la stessa chiave.

## Verificare il file

Ogni release include `argine.apk.sha256`. Dopo il download controlla che l'hash coincida:

```
sha256sum -c argine.apk.sha256
```

Oppure confronta a mano l'output di `sha256sum argine.apk` con il contenuto del file `.sha256`.

## Come nascono le release

Una GitHub Action del repository privato firma l'APK e lo deposita sul branch `drop` di questo repository. Il workflow `publish.yml` crea la release `vX.Y.Z` con APK, hash e note. Il branch `drop` viene riscritto a ogni versione, così la storia non cresce con i file binari.
