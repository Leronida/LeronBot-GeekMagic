# LeronBot GeekMagic · 3.2.2



A Windows desktop companion for the GeekMagic SmallTV-Ultra. Reactions are computed locally using foreground app signals, time of day and optional activity history. English instructions follow below.



[Scarica per Windows / Download for Windows](https://github.com/Leronida/LeronBot-GeekMagic/raw/main/LeronBot-3.2.2-Windows.zip) · [Sorgenti / Source](https://github.com/Leronida/LeronBot-GeekMagic/raw/main/LeronBot-3.2.2-source.zip)

![LeronBot](dashboard3.png)



[Novità della versione / Release notes](CHANGELOG.md)

## Italiano

**Novità della 3.2.2** — Configurazione Wi-Fi del GeekMagic, diagnosi di rete, nuvoletta con ora e temperatura, ricerca per coordinate e avvio automatico aggiornato.



**Come trovare l'IP del GeekMagic** — Scollega e ricollega il cavo di alimentazione del GeekMagic. Durante l'avvio leggi sul display il suo indirizzo IP. Per collegare LeronBot, inserisci questo IP in **Mente e plugin**, salva e attiva **Invia a GeekMagic**.



1. Su Windows x64 con .NET Framework 4.8, estrai lo ZIP dell'app e avvia LeronBot.exe. Chiudi prima le versioni precedenti. La X riduce a icona. Per terminare usa Esci.

2. Puoi provare le animazioni sul PC. In **Mente e plugin** inserisci l'IPv4 privato del tuo SmallTV-Ultra, salva e seleziona **Invia a GeekMagic**. L'app ricorda se l'invio era attivo. Al primo aggiornamento si ricollega al dispositivo configurato. Il firmware previsto è Ultra-V9.0.50, 240 × 240. Usa una rete fidata, il protocollo è HTTP locale.

3. Il programma cambia tema e può sostituire i dieci file da ls260.gif a ls269.gif. Conserva una copia di eventuali immagini con questi nomi. Meteo ripristina la rotazione dei temi 1 e 7. Mostra Leron riattiva l'album. Nessuna modifica al firmware.

4. **Personalizza Leron** gestisce tre personaggi, colori, velocità e associazioni. **Vita e studio** gestisce ritmo, GPU, FPS, pause, memoria locale e studio. Le letture dipendono da hardware e software disponibili.

5. In **Mente e plugin** scegli la personalità e attiva le azioni spontanee. Servono anche reazioni automatiche, vivacità diversa da zero e reazioni emotive abilitate. Sul desktop e durante le pause Leron varia le pose secondo orario, personalità e abitudini. Dopo almeno un minuto nella scena di riposo può salutare al ritorno. Le regole personali hanno precedenza. Il PC deve essere acceso e attivo.

6. Il riconoscimento di ChatGPT e Codex usa segnali visibili della finestra e controlli di accessibilità. Le fasi di lavoro e le attività creative sono stime. Non è presente un modello IA integrato. Preferenze e conteggi locali sono in %LOCALAPPDATA%\LeronDesk. Fai una copia prima di aggiornare.



### Wi-Fi del GeekMagic e diagnosi



Apri il pannello del dispositivo nel browser per configurare il Wi-Fi. Se compare GIFTV, collegati a quella rete e apri http://192.168.4.1 sullo stesso telefono o computer. Dopo il cambio di rete aggiorna l’IP in Mente e plugin. Il controllo del display è separato dai due servizi online usati dal PC per città e temperatura.



### Nuvoletta e avvio



Tortora Paese, Tortora Marina e Praia a Mare sono disponibili offline. Puoi anche inserire Nome;latitudine;longitudine. Per la temperatura serve Internet. Cerca una località, scegli il risultato, verifica ora e meteo, attiva la nuvoletta e salva. Il fuso automatico segue la città. Puoi usare quello del PC o sceglierne un altro. Dopo il salvataggio, la prima nuvoletta compare alla prima pausa utile. Le successive arrivano dopo un intervallo casuale di 1–240 minuti e durano 5–60 secondi. Il meteo usa [Open-Meteo](https://open-meteo.com/) e GeoNames. La ricerca invia il nome e le richieste successive usano le coordinate. Aggiornamento ogni 15 minuti, dati scartati dopo 45 minuti.



Avvia con Windows apre LeronBot nell'area di notifica al login. Doppio clic sulla sua icona per aprire il pannello. Tieni il file in una posizione stabile.



### Estensioni



Installa examples/Studio.leron dal pannello, spunta il nome e salva. Deseleziona e salva per disattivarlo. I plugin sono file di regole, senza codice eseguibile. Ogni riga contiene processo senza .exe, ora iniziale inclusa, ora finale esclusa e numero della posa, separati da |. Esempio: guitarpro|18|23|11. Sono validi gli intervalli notturni. L'asterisco vale solo sul desktop e in pausa. Vince la prima corrispondenza in ordine alfabetico di file e poi di riga. Massimo 100 regole e 16 KB per file. Le righe con # iniziale sono commenti.



Seleziona una posa e importa una GIF animata 240 × 240 fino a 12.288 byte. La sostituzione è immediata per tutti i personaggi e mantiene colori e tempi della GIF. Ripristina GIF torna alla grafica incorporata. Per convertire una striscia PNG orizzontale di 2–64 fotogrammi quadrati, con Python e Pillow 13 esegui `python tools/sprites.py input.png output.gif --delay 160`. Il convertitore usa uno sfondo nero.



Per Home Assistant abilita il ponte locale e configura un'automazione esterna che sostituisca %LOCALAPPDATA%\LeronDesk\home.txt con il numero della posa, ad esempio 10 per il cuore. Il file deve essere raggiungibile dall'automazione. Viene letto ogni tre secondi e vale 30 secondi dalla modifica solo sul desktop o in pausa. Nessun accesso diretto alla casa o token richiesto dall'app.



### Compilazione



Dalla radice dei sorgenti esegui `.\Build.ps1 -Test` in PowerShell con Windows SDK 10.0.26100.0, .NET Framework 4.8 e una sessione desktop. L'app è in build/LeronBot.exe. QA3.exe è solo per i test. Il display è simulato.



## English

**New in 3.2.2** — Device Wi-Fi setup, network checks, time and temperature bubbles, coordinate entry and improved Windows startup.

Open **Wi-Fi del GeekMagic e diagnosi** to access the device console in your browser and check the display, city search and weather separately. If the screen shows GIFTV, join that hotspot from a phone or PC and open http://192.168.4.1 on that device. Save the new display IP in **Mente e plugin**.

For manual location entry use `Name;latitude;longitude`. Current weather requires internet access even when using offline city presets.



Enable the speech bubble in Nuvoletta, search for your city and check the result before saving. Choose the city time zone, PC time or a Windows zone. Set the random interval (1–240 minutes) and duration (5–60 seconds). Search sends a place name to Open-Meteo, weather requests send coordinates. Weather data by [Open-Meteo](https://open-meteo.com/), location data by GeoNames. Startup launches to the system tray at sign-in.



**Find your GeekMagic IP address** — Disconnect and reconnect the power cable. Read the IP address on the GeekMagic display during startup. To connect LeronBot, enter that address in **Mente e plugin**, save and enable **Invia a GeekMagic**.



Extract the app ZIP on Windows x64 with .NET Framework 4.8. Exit older versions and launch LeronBot.exe. The UI is Italian. Close minimizes to tray, **Esci** quits. Preview locally first. Open **Mente e plugin**, enter the private IPv4 address, save and check **Invia a GeekMagic** to connect. Your selection is saved across restarts. Use a trusted LAN. HTTP requests change the theme and can overwrite ls260.gif through ls269.gif on SmallTV-Ultra firmware Ultra-V9.0.50. Back up these files. **Meteo** restores weather rotation. No firmware flashing.



Choose affectionate, lazy, energetic or professional behavior. Enable automatic reactions, emotions and nonzero liveliness. App rules override ambient actions. App detection is heuristic and uses local window and accessibility signals. Settings and optional activity counters stay in %LOCALAPPDATA%\LeronDesk. Back up this folder before upgrades.



Install examples/Studio.leron, check it and save. Uncheck and save to disable. Each rule is process without .exe | start hour inclusive | end hour exclusive | pose ID, without extra spaces. Overnight intervals work. Wildcards only apply on desktop or idle. First match wins in filename then line order. No executable plugins. Up to 100 rules and 16 KB per file.



Import an animated 240 × 240 GIF up to 12,288 bytes per pose. It overrides all characters immediately. Restore defaults with **Ripristina GIF**. For horizontal square PNG sprites use Python and Pillow 13 with `python tools/sprites.py input.png output.gif`. The optional Home Assistant file bridge requires an external automation replacing %LOCALAPPDATA%\LeronDesk\home.txt with a pose ID. Events expire after 30 seconds and apply during idle or desktop activity only.



Build and run mock tests with `.\Build.ps1 -Test` from the source root using Windows SDK 10.0.26100.0 and an interactive desktop. Hardware behavior still requires live verification.



## Pose / Animation IDs



- 0 — In compagnia

- 1 — Tastiera

- 2 — Pensieroso

- 3 — Attenzione

- 4 — Saltello

- 5 — Cuffie

- 6 — Sonnellino

- 7 — Joystick

- 8 — Saluto

- 9 — Scintille

- 10 — Cuoricino

- 11 — Chitarra

- 12 — Libro

- 13 — Caffè

- 14 — Pittore

- 15 — Microfono

- 16 — Fotografo

- 17 — Ballo

- 18 — Palestra

- 19 — Codice

- 20 — Coriandoli

- 21 — Video

- 22 — Lacrime

- 23 — Lente

- 24 — Occhi stellati

- 25 — Pianoforte

- 26 — Bacio

- 27 — Nuvoletta

- 28 — Ingranaggi

- 29 — Conversazione

- 30 — Completato

- 31 — Ventola

- 32 — Calo FPS

- 33 — Turbo

- 34 — Pausa

- 35 — Luna

- 36 — Buongiorno

- 37 — Timer







