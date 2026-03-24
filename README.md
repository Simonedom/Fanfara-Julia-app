# Fanfara Julia - App Android

App Android WebView wrapper per la Fanfara Julia. L'app carica la Progressive Web App (PWA) ospitata su Firebase Hosting.

## Descrizione

Questa app è un semplice wrapper WebView che carica l'URL:
```
https://fanfara-julia.web.app
```

L'app fornisce:
- 🏠 Home con carosello e 4 pulsanti rapidi
- 🔐 Pannello amministratore per gestire contenuti
- 📱 Installabile come app nativa su Android
- 🔔 Supporto per notifiche push

## Build

### Prerequisiti
- Android Studio 2023.1 o superiore
- JDK 11 o superiore
- Gradle 8.0 o superiore

### Build Locale
```bash
./gradlew assembleRelease
```

L'APK sarà generato in: `app/build/outputs/apk/release/app-release.apk`

### Build Automatica (GitHub Actions)
Ogni push su `main` triggerera automaticamente una build e creerà un release con l'APK.

## Installazione

### Da GitHub Releases
1. Vai a [Releases](../../releases)
2. Scarica il file `fanfara-julia-release.apk`
3. Installa su Android (abilita "Origini sconosciute" nelle impostazioni)

### Da Android Studio
1. Apri il progetto in Android Studio
2. Seleziona "Build" → "Build Bundle(s) / APK(s)" → "Build APK(s)"
3. L'APK sarà disponibile in `app/build/outputs/apk/release/`

## Configurazione

### Cambiare l'URL
Modifica `MainActivity.java`:
```java
webView.loadUrl("https://fanfara-julia.web.app");
```

### Icona e Nome App
- Icona: `app/src/main/res/mipmap/ic_launcher.png`
- Nome: `app/src/main/res/values/strings.xml`

## Struttura Progetto

```
fanfara-julia-apk/
├── .github/
│   └── workflows/
│       └── android.yml          # GitHub Actions workflow
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── MainActivity.java
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   └── activity_main.xml
│   │       │   ├── mipmap/
│   │       │   ├── values/
│   │       │   └── AndroidManifest.xml
│   └── build.gradle
├── settings.gradle
├── gradle.properties
└── README.md
```

## Licenza

Proprietario - Fanfara Julia Banda Militare

## Supporto

Per problemi o domande, contatta l'amministratore della Fanfara Julia.
