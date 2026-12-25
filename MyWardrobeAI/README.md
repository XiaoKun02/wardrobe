# My Wardrobe AI — progetto iniziale

Progetto Android di partenza per il guardaroba digitale personale.

## Stato della versione 0.1.0
- App Android nativa con interfaccia WebView locale.
- Importazione di fotografie dalla galleria.
- Catalogazione locale dei capi per nome e categoria.
- Prima bozza di manichino 2D con selezione maschile/femminile, vista davanti/dietro e cursori proporzioni.
- Selezione e salvataggio di outfit.
- Nessun account, server o servizio a pagamento.

## Importante
Questa è una base di sviluppo, non ancora l'APK definitivo. Il manichino e l'adattamento dei capi sono prototipali: scontorno AI offline, deformazione realistica dei vestiti, retro fotografico, backup/esportazione e suggerimenti meteo sono attività successive.

## Come generare l'APK
1. Aprire la cartella `MyWardrobeAI` con Android Studio.
2. Attendere la sincronizzazione Gradle.
3. Collegare un telefono Android o usare un emulatore.
4. Selezionare **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. L'APK debug sarà creato in `app/build/outputs/apk/debug/`.

Requisiti: Android Studio recente, Android SDK 35 e connessione internet durante il primo download delle dipendenze Gradle. Dopo aver installato l'app, l'interfaccia e i dati salvati funzionano localmente.

## Scelte tecniche
- Kotlin + Android WebView per il contenitore Android.
- HTML/CSS/JavaScript locale per l'interfaccia.
- `localStorage` per il prototipo; in una versione successiva migrazione a un archivio persistente più robusto.
