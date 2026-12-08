# SalesFlow - Giro Visite & Target (PWA)

Web App progressiva (PWA) ottimizzata per smartphone Android/iOS in **OLED Dark Mode (`#000000`)**, progettata per la gestione rapida del giro visite settimanale (Lunedì - Sabato) e delle **visite extra occasionali**.

## Funzionalità principali
- **Giro Fisso Settimanale (Lun-Sab):** Anagrafica clienti persistente divisa per giorno della settimana e fascia (A, B, C).
- **Visite Extra (Passaggio Occasionale):** Tasto `+ Visita Extra` su ogni giornata per registrare clienti fuori giro o ripassi urgenti legati **esclusivamente alla data selezionata**, senza sporcare il giro fisso delle settimane successive.
- **Autocompilazione intelligente:** Digitando un cliente già presente in un altro giorno della settimana, la fascia viene riconosciuta automaticamente.
- **Report immediati:** Conteggio separato tra clienti del giro fisso e visite extra nell'esportazione **WhatsApp** e **CSV**.
- **Funzionamento Offline:** Service Worker integrato per l'uso senza connessione dati durante il giro.

## Come pubblicare su GitHub Pages
1. Crea un nuovo repository su GitHub (es. `salesflow-app`).
2. Carica tutti i file contenuti in questo archivio ZIP nella root del repository (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`).
3. Vai su **Settings > Pages** nel repository GitHub.
4. Sotto **Build and deployment > Branch**, seleziona `main` e la cartella `/ (root)`, poi clicca **Save**.
5. Apri il link generato da Chrome sul telefono e seleziona **Aggiungi a schermata Home** per installarla come app nativa.
