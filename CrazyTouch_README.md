# CrazyTouch

Progetto Android nativo scritto in Kotlin per l'acquisizione di una selezione dello schermo,
l'estrazione dei contorni mediante OpenCV e l'iniezione dei tracciati tramite
`AccessibilityService`.

## Requisiti

- JDK 11
- Android SDK Platform 33
- Android Gradle Plugin 7.4.2
- Dispositivo Android 8.0 o superiore

## Prima esecuzione

1. Aprire il progetto in Android Studio.
2. Attivare il permesso overlay nella schermata principale.
3. Attivare `CrazyTouchAccessibilityService` nelle impostazioni di Accessibilità.
4. Concedere la cattura dello schermo.
5. Avviare l'overlay.

## Funzioni incluse

- Overlay flottante trascinabile
- Selezione e trascinamento dell'area
- Cattura MediaProjection
- Rilevamento contorni OpenCV
- Riproduzione, pausa e stop mediante gesture di accessibilità
- Archivio locale JSON dei tracciati