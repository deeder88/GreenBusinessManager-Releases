# 🌿 Green Business Manager

**Applicazione Android nativa offline-first per la gestione completa di aziende di giardinaggio, manutenzione del verde e progettazione di giardini.**

---

## 🚀 Caratteristiche Principali

- **100% Adaptive UX & Layout Multi-Schermo**: Riconoscimento automatico del formato dello schermo (Smartphone, Tablet, Foldable, Desktop) con passaggio dinamico tra `NavigationBar` e `NavigationRail` tramite `NavigationSuiteScaffold` e layout a griglia responsiva (`LazyVerticalGrid`).
- **100% Locale & Offline-First**: Funziona interamente sullo smartphone senza dipendere da server cloud remoti o connessione Internet costante.
- **Database Relazionale SQLite (Room)**: Gestione completa di 29 entità relazionali (Clienti, Giardini, Sopralluoghi, Preventivi, Lavori, Manutenzioni Ricorrenti, Spese, Pagamenti, Attrezzature, Materiali e Magazzino).
- **Personalizzazione Favicon Icona App**: Cambio dinamico dell'icona dell'applicazione visualizzata nella homescreen Android (Smeraldo Classico, Notturno Scuro, Oro Elegante, Salvia & Menta) con supporto ad Adaptive Icons e `<activity-alias>`.
- **Centro Impostazioni App & Azienda**: Nuova schermata dedicata per la gestione centralizzata delle preferenze generali dell'app, sicurezza PIN, backup Google Drive e dati fiscali aziendali.
- **Report Economico & Margini**: Controllo economico dettagliato con calcolo del Margine Operativo Lordo, flussi di cassa, ricerca per cantiere, filtri di stato e interfaccia ad alto contrasto (Dark/Light mode).
- **Generatore di Preventivi PDF**: Elaborazione di preventivi professionali con calcolo automatico di imponibile, IVA, sconti e spese accessorie con esportazione PDF locale.
- **Integrazione WhatsApp & Sharesheet**: Condivisione dei preventivi in formato PDF tramite l'Android Sharesheet ufficiale.
- **Backup & Ripristino Google Drive**: Backup programmato giornaliero con archivio `.zip` / `.gbbackup` cifrato, calcolo checksum SHA-256 e verifica di integrità.
- **Autenticazione & Sicurezza**: Blocco con PIN locale a tentativi limitati e supporto all'autenticazione biometrica Android (`BiometricPrompt`).
- **Sistema di Aggiornamento OTA**: Rilevamento automatico di nuove release pubblicate sul repository GitHub con supporto alla modalità offline.
- **Previsioni Meteo Multi-Sito & Zona Operativa**: Banner meteo in Home basato sulla posizione corrente (con fallback località aziendale/manuale), aggregazione parallela da più servizi (`Open-Meteo`, `MET Norway`, `Wttr.in`, `7Timer!`, più `OpenWeatherMap` e `WeatherAPI.com` opzionali), pagina di dettaglio comparativa e servizi configurabili dalle Impostazioni App.
- **Interfaccia Jetpack Compose Material 3**: Design moderno in Verde Bosco / Salvia, supporto sia per Tema Chiaro che Tema Scuro ad alto contrasto.

---

## 🆕 Changelog Versione 1.5.6

### v1.5.6 (Build 10506) - Rilascio Corrente
- **Vista Mese Calendario stile Google Calendar**:
  - Riprogettata la vista **Mese** con griglia full-width, giorni adiacenti attenuati, celle con badge Oggi/Selezionato e fino a 3 appuntamenti visibili colorati per stato visita (`+N altri` per overflow).
  - Tap su un giorno apre un pannello `ModalBottomSheet` con elenco interventi cliccabili e collegamento rapido alla vista Giorno.
  - Tab modalità full-width su riga singola (`Agenda`, `Giorno`, `Settimana`, `Mese`) e date localizzate in italiano.
- **Fix Contrasto, Badge e Layout UI**:
  - Risolto il problema dei testi/icone grigi illeggibili sostituendo `colorScheme.outline` con `onSurfaceVariant` su 18 schermate dell'app (mantenendo intatti i bordi `BorderStroke`).
  - Corretto `StatusChip` (single-line, contrasto potenziato in light mode) e allineati header/badge in **Scheda Cliente**, **Dettaglio Sopralluogo** e **Scheda Cantiere**.
  - Ridisegnate le azioni rapide di contatto cliente con pulsanti circolari proporzionati, uniformate le altezze delle card azione rapida e compattati header/pulsanti nelle tab **Visite** e **Foto**.

### v1.5.5 (Build 10505)
- **Autocompletamento Indirizzi & Mappe Navigatore**:
  - Implementata la ricerca ed autocompletamento in tempo reale degli indirizzi nei form **Clienti**, **Giardini / Proprietà** e **Sopralluoghi** tramite `AddressGeocodingService` (integrazione Geocoder e Nominatim OpenStreetMap): selezionando un suggerimento, i campi **Via**, **Città**, **Provincia** e **CAP** vengono compilati automaticamente.
  - Aggiunto il pulsante **"Naviga"** con avvio diretto a Google Maps / Navigatore installato nelle schede di dettaglio **Cliente**, **Cantiere** e **Sopralluogo**.
- **Perfezionamento Registro Spese**:
  - Aggiunta la barra di ricerca a linea singola `"Cerca spesa"` ed il tasto filtri con pannello a scomparsa `ModalBottomSheet`.

### v1.5.4 (Build 10504)
- **Ottimizzazione Layout Registro Spese**:
  - Riprogettata la schermata **Registro Spese** (`ExpenseListScreen`) per dispositivi compatti: sostituita la card verticale di riepilogo con una card orizzontale a riga singola ed unificati i filtri di periodo e categoria in un'unica barra orizzontale scorrevole (`LazyRow`), liberando oltre il 40% dello spazio verticale utile per la lista delle spese.

### v1.5.3 (Build 10503)
- **Aggregatore Meteo Orario & Restyling Visuale**:
  - Riprogettata la schermata di **Dettaglio Meteo** con navigazione a schede quadrate su 3 livelli: **Servizi / Fonti** (`Aggregato`, `Open-Meteo`, `MET Norway`, `Wttr.in`, `7Timer`, `WeatherAPI`), **Giorni** (con previsione min/max e pioggia) e **Dettaglio Orario** (con situazione ora per ora: temperatura, icone meteo, probabilità di pioggia e vento per ogni ora del giorno).
  - Ottimizzato il layout del **Banner Meteo in Home**: rimossi problemi di sovrapposizione tra badge del provider e testo temperature, ed eliminati gli ingombri eccessivi dei pulsanti di destra.
- **Gestione Permessi Centralizzata & Banner Home**:
  - Implementata la verifica centralizzata di tutti i permessi dell'applicazione (Posizione, Notifiche, Contatti, **Fotocamera**, Installazione OTA e Allarmi esatti) con una nuova schermata in **Impostazioni → Permessi & Autorizzazioni**.
  - Aggiunto un promemoria discreto nella schermata Home in caso di permessi consigliati disattivati con opzione "Non mostrare più".

### v1.5.2 (Build 10502)
- **Modulo Incassi & Crediti Completo**:
  - Nuova schermata **Dettaglio Incasso** con modifica completa, eliminazione, collegamenti rapidi a Cliente/Cantiere/Piano di Manutenzione e azione **Registra Saldo Residuo** con riconciliazione automatica dei crediti precedenti.
  - Potenziata la lista Incassi con ricerca, filtri per periodo (`Tutto`, `Mese`, `Anno`) e stato (`Incassati`, `Parziali`, `In sospeso`, `Scaduti`), e ripartizione per metodo di pagamento.
  - Aggiornato il form Incassi con modifica movimenti esistenti, collegamento a Piani di Manutenzione, `DatePicker`, selettore stato/metodi e calcolo residuo assistito.
  - Inclusi gli acconti `PARTIAL` nei conteggi reali delle entrate (Home, Incassi, Report Economico) e integrati gli incassi dentro **Dettaglio Cliente**, **Dettaglio Cantiere** e **Dettaglio Piano Manutenzione**.
- **Report Economico Potenziato**:
  - Aggiunti **Saldo di Cassa reale (`Incassato - Uscite`)**, **Tasso di Incasso % sul Fatturato**, riepilogo entrate per metodo di pagamento, movimenti del periodo cliccabili e stato **Incassato / Residuo** su ogni card cantiere.

### v1.5.1 (Build 10501)
- **Banner Meteo & Aggregatore Multi-Sito**:
  - Aggiunto banner meteo nella schermata Home con previsione del servizio predefinito nella zona dell'utente (`ACCESS_COARSE_LOCATION` con fallback automatico su città manuale/aziendale).
  - Implementato aggregatore parallelo multi-sito (`Open-Meteo`, `MET Norway`, `Wttr.in`, `7Timer!`, più `OpenWeatherMap` e `WeatherAPI.com` opzionali con API key) e schermata di dettaglio con consenso aggregato e confronto fonti.
  - Aggiunta sezione configurabile in **Impostazioni App → Previsioni Meteo & Fonti** (`DataStore Preferences`).
- **Stabilità, Sicurezza Build & Google Drive OAuth**:
  - Rimosso il fallback silenzioso a `debug.keystore` nella configurazione firma `release` ed estesa la diagnostica Google Drive OAuth (`Status Code 8/10/12500`).
  - Spostata su `Dispatchers.IO` l'importazione del logo aziendale e protette le query contatti contro blocchi ANR sul main thread.
  - Abilitato Predictive Back (`android:enableOnBackInvokedCallback="true"`), migliorata gestione focus/IME nei dropdown editabili e aggiunto `StrictMode` in build debug.

### v1.5.0 (Build 10500)
- **Iter Operativo Coerente (`Sopralluogo → Preventivo → Lavoro / Manutenzione → Calendario`)**:
  - **Sopralluoghi**: Creazione rapida del giardino direttamente durante il sopralluogo, precompilazione superficie ed elementi verdi, preservazione stato in modifica e marcatura `Preventivato` solo a preventivo realmente salvato.
  - **Preventivo Duale (Form Ordinario vs Form Manutenzione)**: Selettore tipologia tra **Lavoro Ordinario** (durata 1 o più giorni, voci e costi accessori), **Manutenzione Annuale** (12 appuntamenti mensili) e **Manutenzione Estiva** (5 appuntamenti mensili da Maggio a Settembre) con calcolo automatico su canone mensile × mesi attivi e riallineamento riepilogo/PDF.
  - **Lavori, Manutenzioni & Calendario**: Conversione guidata dal preventivo accettato verso **Lavori** (`Da programmare` o programmazione data `1 giorno` / `Più giorni` con generazione automatica giornate a calendario) o **Manutenzioni Ricorrenti** (appuntamenti mensili allineati per mese senza salti a fine mese).
  - **Migrazione Database Room (v3 → v4)**: Aggiunte colonne di tracciamento iter senza perdita dati (`MIGRATION_3_4`).
- **Backup & Google Drive**: Miglioramenti alla sincronizzazione, sicurezza archivi ZIP e diagnostica backup.
- **Test & Affidabilità**: Aggiunti test unitari per regole mensili/estive, programmazione lavori ordinari e calcoli preventivo.

### v1.4.1 (Build 10401)
- **Importazione Clienti da Rubrica**: Ottimizzazione importazione clienti dalla rubrica con schermata dedicata.

### v1.4.0 (Build 10400)
- **Gestionale Spese & Clienti**: Restyling gestionale spese e conferma eliminazione clienti.

### v1.3.9 (Build 10309)
- **Diagnostica Avanzata Google Auth**: Aggiornati i messaggi di errore per l'autenticazione Google Drive (Status Code 10/12500) evidenziando le cause comuni (ritardo propagazione SHA-1 su Cloud Console, utenti di test in modalità prova, abilitazione API Google Drive).
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.3.9` (Build `10309`).

### v1.3.8 (Build 10308)
- **Firma Unificata Keystore (SHA-1 Condiviso)**: Integrato il keystore condiviso `debug.keystore` nel progetto per garantire che l'impronta SHA-1 (`49:82:A8:AF:1F:85:3A:DD:E9:7B:1F:FE:7E:BA:46:0E:D7:B9:CD:C2`) sia identica sia sulle build locali di Debug che sugli APK di Release distribuiti tramite GitHub Actions, risolvendo definitivamente l'errore `Status Code 10` su Google Drive Sign-In.
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.3.8` (Build `10308`).

### v1.3.7 (Build 10307)
- **Risoluzione Gestione Icona Launcher Android**: Ripristinato il cambio dinamico dell'icona dell'applicazione tramite `PackageManager.setComponentEnabledSetting` e le varianti di sistema, oltre al supporto per il logo personalizzato (120x120px) per l'interfaccia e l'intestazione aziendale.
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.3.7` (Build `10307`).

### v1.3.6 (Build 10306)
- **Ottimizzazione Layout Form Mobile**: Convertiti tutti i campi di input nei form Clienti e Sopralluoghi in righe verticali a larghezza piena per la massima leggibilità su smartphone.
- **Sincronizzazione Automatizzata Repository Release**: Aggiornato il workflow GitHub Actions per sincronizzare automaticamente sia `version.json` che `README.md` sul repository pubblico `GreenBusinessManager-Releases`.
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.3.6` (Build `10306`).

### v1.3.5 (Build 10305)
- **Supporto Pacchetto Release (`com.greenbusiness.manager.release`)**: Configurato `applicationIdSuffix = ".release"` per le build di produzione per corrispondere al Client ID OAuth 2.0 registrato su Google Cloud Console.
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.3.5` (Build `10305`).

### v1.3.4 (Build 10304)
- **Integrazione Google Cloud Console**: Configurazione definitiva dei Client ID OAuth 2.0 per Debug e Release, sincronizzazione trasparente con Google Drive e pulizia dell'interfaccia di Backup.
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.3.4` (Build `10304`).

### v1.3.3 (Build 10303)
- **Integrazione Google Cloud Console & Drive API**: Migrazione completa a `GoogleSignInClient` e `GoogleAccountCredential` per la gestione nativa OAuth2 di Google Drive.
- **Strumento Diagnostico SHA-1**: Aggiunto tool integrato per la visualizzazione e la copia rapida del Package Name e dell'impronta digitale SHA-1 per facilitare la configurazione dei Client ID Android su Google Cloud Console.
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.3.3` (Build `10303`).

### v1.3.2 (Build 10302)
- **Listino Prezzi & Servizi**: Tasto eliminazione voce con dialog di conferma, menu a discesa per Categorie ed Unità di misura personalizzabili e dinamici.
- **Importazione Clienti**: Nuova funzione per importare clienti direttamente dai contatti del telefono / Google o tramite file CSV / Excel.
- **Sopralluoghi**: Menu a discesa per Tipo Intervento e Stato Giardino con voci predefinite e personalizzazione a testo libero.
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.3.2` (Build `10302`).

### v1.3.1 (Build 10301)
- **Fix Migrazione Database Room (v1 -> v2)**: Implementata `MIGRATION_1_2` con ricreazione e migrazione sicura dei dati della tabella `surveys` per accogliere le nuove colonne mantenendo retrocompatibilità e prevenendo crash all'avvio dell'app.
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.3.1` (Build `10301`).

### v1.3.0 (Build 10300)
- **Adaptive UX & Riconoscimento Automatico dello Schermo**: Implementazione del rilevamento automatico del formato schermo (`WindowSizeClass`) con switch dinamico tra `NavigationBar` inferiore (su smartphone) e `NavigationRail` laterale (su tablet, foldable e desktop) tramite `NavigationSuiteScaffold`.
- **Griglie Responsive (`LazyVerticalGrid`)**: Convertiti tutti gli elenchi principali (Clienti, Cantieri/Lavori, Preventivi, Sopralluoghi, Spese) in griglie dinamiche che si adattano al numero di colonne disponibili (`GridCells.Adaptive(340.dp)`).
- **Form Ottimizzati su Display Ampi**: Centratura e contenimento responsive per tutti i form di gestione (`widthIn(max = 840.dp)`).
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.3.0` (Build `10300`).

### v1.2.0 (Build 10200)
- **Favicon App Launcher**: Aggiunta la possibilità di personalizzare l'icona dell'app sulla homescreen Android scegliendo tra 4 temi grafici.
- **Impostazioni App**: Creata la nuova schermata generale delle Impostazioni dell'App per accedere a dati aziendali, sicurezza, backup e preferenze.
- **Controllo Economico**: Corretto il bug visivo di contrasto nei testi in modalità scura, introdotta la ricerca cantieri e affinati i calcoli di margine consuntivo e cassa.
- **Aggiornamento Dipendenze & Build**: Bumping versione a `1.2.0` (Build `10200`).

---

## 🛠️ Stack Tecnologico

- **Linguaggio**: Kotlin 2.0
- **UI Framework**: Jetpack Compose con Material 3
- **Architettura**: MVVM + Repository Pattern
- **Iniezione Dipendenze**: Hilt / Dagger 2
- **Database Locale**: Room 2.6
- **Asincronia**: Kotlin Coroutines & Flow
- **Background Jobs**: WorkManager
- **Immagini**: Coil
- **Rete & Persistenza Preferenze**: OkHttp & DataStore Preferences
- **Google Services**: Play Services Auth & Google Drive API v3

---

## 📥 Installazione & Build

### Requisiti
- Android Studio Ladybug (o successivo)
- JDK 17
- Android SDK 35 (Min SDK 26)

### Compilazione via Gradle
```bash
# Compila l'APK di debug (v1.5.6)
./gradlew app:assembleDebug

# Compila l'APK release (richiede RELEASE_STORE_FILE o configurazione release.* in local.properties)
./gradlew app:assembleRelease

# Esegue la suite di test unitari
./gradlew app:testDebugUnitTest
```

---

## 📄 Licenza

Copyright © 2026 Green Business. Tutti i diritti riservati.
