# Jarvis

Jarvis è una web app personale in italiano, pensata soprattutto per iPad/Safari. Non usa librerie esterne: l'interfaccia e la logica principale sono in `index.html`, mentre `lock.js` aggiunge una schermata di sblocco con Face ID o impronta tramite WebAuthn.

## Funzioni

- Chat testuale e vocale con Gemini, con personalità da maggiordomo high-tech e umorismo nero controllato.
- Sintesi vocale Gemini con fallback alla voce italiana del dispositivo.
- Meteo locale tramite geolocalizzazione, Open-Meteo e reverse geocoding BigDataCloud.
- Orario locale e di alcuni fusi internazionali.
- Controllo di un robot Dreame tramite Comandi Rapidi di iPadOS: avvio pulizia, stop e ritorno alla base.
- Interfaccia animata con occhio, pianeti e stato di ascolto/elaborazione/parlato.
- Schermata Face ID/impronta opzionale, riattivata dopo circa un minuto in background.

## Avvio

Servi la cartella tramite HTTPS (necessario per microfono, geolocalizzazione e WebAuthn) oppure usa GitHub Pages. Poi apri `index.html` in Safari.

Alla prima apertura inserisci nelle impostazioni:

1. Una chiave API Gemini.
2. Il modello chat, se vuoi cambiarlo da quello predefinito.
3. Il modello TTS, se vuoi cambiarlo da quello predefinito.

La chiave e le preferenze vengono salvate nel `localStorage` del browser. Non inserire mai una chiave API nel codice o nel repository.

## Robot Dreame

Crea nell'app Comandi di iPadOS tre comandi con questi nomi predefiniti, oppure cambia i nomi dal pannello Robot di Jarvis:

- `Jarvis Pulisci`
- `Jarvis Stop`
- `Jarvis Base`

Ogni comando dovrebbe eseguire la scena o l'azione Casa corrispondente. Per tornare a Jarvis dopo l'esecuzione, apri la pagina da Safari e non dall'icona aggiunta alla schermata Home.

## Sicurezza e privacy

- La chiave Gemini resta nel browser, ma è salvata in chiaro nel `localStorage`: chi accede al dispositivo o al profilo del browser potrebbe recuperarla. Usa una chiave dedicata e con restrizioni, oppure sposta le chiamate Gemini dietro un backend/proxy.
- `lock.js` è una barriera visiva lato client, non una protezione crittografica della chiave API.
- Se il browser non supporta WebAuthn, Jarvis non disattiva più la protezione in silenzio: chiede una conferma esplicita per continuare senza.
- Per il meteo, le coordinate vengono inviate a Open-Meteo e BigDataCloud. I messaggi vocali/testuali vengono inviati a Gemini quando usi chat o sintesi vocale Gemini.

## Struttura

- `index.html` — interfaccia, chat, voce, meteo, orario, robot e animazioni.
- `lock.js` — schermata di sblocco WebAuthn e impostazioni Face ID/impronta.
- `README.md` — questa documentazione.
