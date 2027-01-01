# Rilascio BETA v0.5

Previsto per il 1° gennaio 2027 (al massimo il 2). Confrontata con il BETA vero (unità `V:`) il 29 e il 31 dicembre 2026 e provata per intero su una copia isolata con i suoi dati (31 dicembre).

"Locale" = questa cartella sul PC. "BETA" = il server dei giocatori.

## 1. Situazione del BETA

- Gira la v0.4.2, ma parziale: script di inizio dicembre, senza traduzioni.
- Case, warp, InvSee e impostazioni sono già in `plugins/Skript/Dati`, nello stesso formato: **niente da spostare o convertire**.
- Le variabili sono già in `variables.db`.
- È attivo l'evento Volo libero: i permessi scadono il 4 gennaio alle 00:00.
- Gira su Linux e carica i plugin in un ordine diverso da quello del PC: gli script sono stati provati anche con quell'ordine.

## 2. Da copiare dal locale al BETA

### Skript

- [ ] `plugins/Skript/scripts`: **sostituire l'intera cartella**, senza unirla a quella vecchia. Molti file hanno cambiato nome o posizione: se restano anche i vecchi, comandi e funzioni risultano doppi.
- [x] `plugins/Skript/translations`: cartella nuova (it, en, pl, ro), copiata sul BETA il 31 dicembre. Se una traduzione cambia prima del rilascio, va ricopiata.

Non servono sul BETA: `istruzioni.txt`, `changelog-dicembre-2026.md` e questo file.

### Plugin

- [x] Sostituiti sul BETA il 31 dicembre, valgono dal prossimo avvio. I vecchi `.jar` sono sul Desktop, nella cartella `Plugin vecchi BETA`.

| Tolto | Messo |
| :-- | :-- |
| AuraSkills 2.4.0 | `AuraSkills-2.4.2.jar` |
| AuraMobs 2.2.1 | `AuraMobs-2.3.0.jar` |
| LuckPerms 5.5.87 | `LuckPerms-Bukkit-5.5.96.jar` |
| packetevents 2.14.0 | `packetevents-spigot-2.15.1.jar` |

Già aggiornati: Paper (build 277) e Skript 2.17.2.

GSit è alla 3.9.0 sia qui sia sul BETA.

Al primo avvio, LuckPerms 5.5.96 scarica da solo 4 librerie: serve internet. Se non ci riesce, copiarle dal locale (`plugins/LuckPerms/libs`): `commodore-2.3.jar`, `commodore-file-1.1.jar` e le rispettive `-remapped`.

### File di lingua dei plugin

Già copiati sul BETA il 31 dicembre, valgono dal prossimo avvio:

- [x] `plugins/AuraSkills/messages/messages_ro.yml`
- [x] `plugins/AuraMobs/messages/messages_pl.yml` e `messages_ro.yml`
- [x] `plugins/GSit/lang/ro_ro.yml`

I file italiani restano quelli del BETA.

## 3. Da modificare a mano sul BETA

I tre file sono già stati modificati il 31 dicembre, valgono dal prossimo avvio.

- [x] `plugins/AuraMobs/config.yml`: in `custom_name.format`, `[Lvl {lvl}]` diventa `[Liv. {lvl}]`. Senza, il livello dei mob non viene tradotto.
- [x] `plugins/AuraSkills/config.yml`: sotto `languages`, aggiungere `en`, `ro` e `pl`.
- [x] `spigot.yml`: tra le esclusioni dello spam, `/profilo` diventa `/profile`. Solo quella riga: `restart-script` è diverso.
- [x] LuckPerms: al gruppo `default` mancava `et.admin.transferwarp`, aggiunto il 31 dicembre. Durante la BETA `/transferwarp` è aperto a tutti. Finita la BETA, i giocatori useranno soltanto `/warp` e i permessi degli altri comandi dei warp andranno tolti.

## 4. Modifiche fatte solo sul BETA

- [x] MOTD dell'evento ("EVENTO VOLO LIBERO FINO AL 03/01/2027"): deciso, resta fino alla fine dell'evento, poi si mette quello nuovo. In locale c'è già quello nuovo: copiando gli script prima della fine, in `CoreCodes.sk` del BETA, alla riga 21, va rimesso il testo dell'evento (provato il 31 dicembre): `set {_line2} to " &b&lEVENTO &6&lVOLO LIBERO &b&lFINO AL &a&l03/01/2027"`. Poi `/sk reload corecodes`.
- `clear drops` nei duelli: già presente in locale.

## 5. Da NON copiare dal locale

- `plugins/Skript/variables.db`: contiene solo 3 giocatori di prova.
- `plugins/Skript/Dati`: sul BETA ci sono 182 case, 27 warp e 16 giocatori reali.
- `plugins/Skript/config.sk`: quello del BETA va già bene.
- `plugins/LuckPerms` (interromperebbe anche l'evento), `plugins/CoreProtect`, `plugins/RealisticSeasons` e i dati di AuraSkills.
- Il mondo `smp`, `server.properties`, whitelist, op e ban.
- L'intera cartella `plugins`: sul BETA ci sono DiscordSRV, DriveBackupV2 e voicechat, assenti in locale.

## 6. Permessi nuovi

Servono solo a chi non è op.

| Permesso | A cosa serve |
| :-- | :-- |
| `repairitem.use`, `repairitem.use.others` | `/repairitem` |
| `autoshutdown.*` | Vedere la sintassi di `/autoshutdown` (prima serviva `maintenance.*`) |
| `autorestart.*` | `/autorestart`, il riavvio programmato (anche singoli: `.set`, `.cancel`, `.add`, `.remove`, `.info`) |
| `translations.reload` | `/trreload` |
| `whois.use` | `/whois` e il pulsante "Giocatori del server" in Utilità Server, o nel Profilo SMP per chi non ha `admin.manage.server` (mostra anche gli IP: solo staff) |
| `nick.set.other`, `nick.clear.other` | Impostare o togliere il soprannome di un altro giocatore |
| `nick.list` | `/nick list` (mostra anche i nomi veri) |
| `minecraft.command.stop`, `bukkit.command.restart` | `/stop` e `/restart`, compresi i pulsanti in Utilità Server |
| `spy.use` | `/spy` e la GUI "Opzioni Spy" in Utilità Server (mostra comandi e messaggi privati degli altri: solo staff fidato) |
| `spy.exempt` | Le proprie azioni si vedono solo se chi spia è op. Gli op ce l'hanno già |

`/nick set` e `/nick clear` su sé stessi non richiedono permessi: li può usare chiunque.

**Permesso da controllare:** `et.admin.warp.others` (`/warp <warp> <giocatore>`) porta un altro giocatore anche nei warp protetti, senza password. Con il proprio nome ora la password serve: sul BETA la scappatoia si chiude con il rilascio.

`/yamltype`, `/yamlcolors`, `/map` e le Medaglie restano disattivati.

## 7. Prima del rilascio

- [x] MOTD: testo deciso e centrato, in cima a `CoreCodes.sk` (31 dicembre): "TRADUZIONI e SOPRANNOMI".
- [x] `CoreCodes.sk`, riga 136: il link punta al changelog di dicembre (`.../changelog/2026/dicembre-2026`, 31 dicembre). La pagina va pubblicata con quell'indirizzo: fino ad allora il link non funziona.
- [x] Controllo generale di tutti gli script e delle traduzioni nelle 4 lingue (31 dicembre), con le correzioni già in questa cartella.
- [x] Prova completa su una copia isolata con i dati del BETA, GSit 3.9.0 e l'evento attivo: 29 dicembre e, a modifiche finite, **31 dicembre**. L'ultima ha seguito i passaggi del punto 8, con i plugin caricati nell'ordine del BETA: 182 case, 27 warp, Fama, statistiche, tempo di gioco e impostazioni dei 16 giocatori sono giusti. Ha trovato un difetto che si sarebbe visto solo sul BETA (in `/calendar` mancava il nome del mese), già corretto e riprovato. Da ripetere se cambia ancora qualcosa di importante.
- [x] Con un client vero, nametag, bossbar ed Enderchest dal Profilo SMP (29 dicembre).
- [x] Con un client vero, `/msg` e `/tpa` con il soprannome (29 dicembre).
- [x] Con un client vero, ping nella TAB per chi entra con un soprannome già impostato (29 dicembre).
- [x] Con un client vero, ping nella TAB visibile appena entrati e coordinate della Scoreboard fluide, anche nel Nether, nell'End e uscendo da Arena e duelli (`TAB.sk` e `Scoreboard.sk`). Provati in gioco (30 dicembre).
- [x] Con un client vero, nametag in posa con soprannome e vita (29 dicembre, provate alcune pose). L'altezza si regola con le opzioni `pose_...` in `NametagManager.sk`.
- [x] Con un client vero, clic sulla stella nello slot 9 a inventario aperto: chiuso il Profilo SMP non resta più una stella fantasma (29 dicembre).
- [x] Con un client vero, il resto della stella del profilo (`LockedItemHotbar.sk` e `Scoreboard.sk`), provato in gioco:
  - dopo `/clear` e dopo il respawn, nella scoreboard non lampeggia "ERRORE"; con `LockedItemHotbar.sk` disattivato e dopo un `/clear`, "ERRORE" compare e resta;
  - disattivare lo script, spostare la stella in un altro slot e riattivarlo: resta solo quella nello slot 9;
  - disattivare lo script, mettere un oggetto nello slot 9 e riattivarlo: l'oggetto va in uno slot libero, o a terra se l'inventario è pieno.
- [x] Con lo stesso client, i suggerimenti TAB (provati in gioco, 30 dicembre): in `/tpa` e `/msg` non compare il proprio nome; dopo `/nick set <nick> ` e `/warp <warp> ` (con lo spazio finale) compaiono i giocatori, se si è staff. Un giocatore normale non deve vedere `/nick list`.
- [x] Con un client vero, un soprannome accentato: `/nick set Nicolò`, poi `/msg Nicolò ciao` e `/msg Nicolo ciao` da un altro giocatore. Provato in gioco (30 dicembre).
- [x] Con un client vero, l'asterisco dopo il soprannome in chat (normale, duello, Arena, fantasma) e "Nome vero" sulla testa in Equipaggiamento e Statistiche e nel profilo di un altro giocatore (provati in gioco, 30 dicembre). Senza soprannome non deve comparire nulla di tutto questo.
- [x] Con un client vero, il riquadro passando sul nome in chat (provato in gioco, 30 dicembre): nome vero, Fama, dimensione e ore di gioco, nella lingua di chi legge. Vale nella chat normale, in duello, nell'Arena e da fantasma, con e senza soprannome.
- [x] Con un client vero, le ultime modifiche al riquadro sul nome in chat (provate in gioco, 30 dicembre): la Reputazione sotto la Fama; per chi ha nascosto il proprio profilo, solo nome e Reputazione.
- [x] Con un client vero, i colori nel riquadro in chat (provati in gioco, 30 dicembre): "Nome" blu per i maschi e rosa per le femmine, "Fama" viola scuro.
- [x] Uno scambio vero tra due giocatori, poi leggere `trade.log` (provato in gioco, 31 dicembre): oggetti uguali sommati, incantamenti, durabilità e contenuto delle shulker box.
- [x] Bossbar delle richieste di teletrasporto (`RequestBar.sk`): provata in gioco (30 dicembre).
- [x] Bossbar di `/duel` e `/trade` (provata in gioco, 30 dicembre): deve comparire a entrambi e sparire se la richiesta viene accettata, rifiutata, annullata o scade, e quando uno dei due esce.
- [x] Richieste annullate all'uscita (provate in gioco, 30 dicembre): in `/tpa`, `/tpahere`, `/duel` e `/trade`, se chi l'ha inviata o ricevuta esce e rientra entro 30 secondi, la richiesta non deve più essere valida. Chi resta nel server riceve un avviso.
- [x] Con un client vero, l'ordine delle bossbar (`BossBars.sk`, 30 dicembre): tre richieste insieme restano ferme, la meno recente in alto.
- [x] Con un client vero, il colore del tempo nelle richieste e nella votazione per l'Arena (30 dicembre): verde, giallo dal 50% della barra, rosso dal 17%.
- [x] Bossbar dell'Arena aperta (`BossBars.sk`, provata in gioco, 30 dicembre): il tempo scorre e la barra sparisce alla chiusura o quando si esce.
- [x] Con un client vero, accettare un duello in creativa o con `/god` attivo (30 dicembre): si torna in sopravvivenza e senza god; durante il duello F3 + F4 non deve funzionare.
- [x] Statistiche sanguinarie solo in sopravvivenza (provate in gioco, 30 dicembre): in creativa, avventura o spettatore non devono cambiare danni, uccisioni, morti e serie di uccisioni, né con i giocatori né con i mob.
- [x] Apertura dell'Arena in creativa o con `/god` attivo (provata in gioco, 30 dicembre): si torna in sopravvivenza, senza god e senza volo; finché si è nell'Arena non devono funzionare F3 + F4, `/gmc <giocatore>` e `/god <giocatore>` dalla console.
- [x] Con un client vero, la nuova GUI di `/whois` (provata in gioco, 30 dicembre): click sul blocco d'erba (modalità), sulla bussola (teletrasporto) e sul baule (sinistro inventario, destro Enderchest), freccia per tornare a `/whois`. Le frecce delle pagine compaiono solo con più di 14 giocatori e non sono mai state provate (vedi punto 9).
- [x] Messaggi in inglese con he/she (provati in gioco, 30 dicembre): per esempio `/tpahere`, richieste annullate, `/whois` e profilo di un giocatore a mani vuote.
- [x] Con un client vero, la nuova Utilità Server (provata in gioco, 30 dicembre): pagine, "Opzioni Spy", conferma di chiusura e riavvio.
- [x] Con un client vero, i fantasmi dell'Hardcore (provati in gioco, 30 dicembre): volo dopo il respawn, porte e pedane utilizzabili, contenitori, barche e mob bloccati, stella del profilo funzionante, modalità restituita al ritorno in vita.
- [x] Chi diventa fantasma durante la votazione per l'Arena ne esce e non entra nell'Arena (provato in gioco, 30 dicembre).
- [x] Un fantasma non può essere ucciso di nuovo, nemmeno colpendolo in creativa (`Difficulty.sk`, provato in gioco, 30 dicembre).
- [x] Un fantasma che cade nel vuoto dell'End (`Difficulty.sk`, provato in gioco, 31 dicembre) viene riportato sopra il portale di ritorno (0, 200, 0), con la stessa visuale e lo stesso stato di volo. Nelle altre dimensioni non succede nulla.
- [x] `/back` sicuro (`TP.sk`, provato in gioco, 31 dicembre): morire nella lava, nel vuoto dell'End e in un punto normale, poi `/back`. Si deve arrivare in un posto sicuro (se non è il punto esatto, in chat deve comparire solo "La tua ultima posizione era pericolosa: ti ho portato nel posto sicuro più vicino.") e non subire danni per 10 secondi, finché non si attacca. Nell'Arena, in quei secondi possono ferire solo gli altri partecipanti. Il secondo `/back` riporta dov'eri prima, senza protezione. La parte nell'Arena è stata provata solo con giocatori finti (31 dicembre): funziona.
- [x] Con un client vero, la bossbar di `/autorestart` (gialla) e `/autoshutdown` (rossa) (`AutoShutdownRestart.sk`, provata in gioco, 31 dicembre): compare a tutti, anche a chi entra dopo, in duello e nell'Arena; segue `add` e `remove` e sparisce con `cancel`.
- [x] Nomi dei biomi (`biomeName` in `CoreCodes.sk` e `WelcomeBackMessage.sk`, provati in gioco, 31 dicembre): in un bioma di Terralith, Scoreboard, Profilo SMP e messaggio di bentornato (con la Scoreboard disattivata) devono mostrare il nome senza `terralith:` e senza trattini bassi, per esempio "Frostfire Caves".
- [x] Manutenzione (`Maintenance.sk`, provata in gioco, 31 dicembre): con la manutenzione attiva, chi non ha `maintenance.kick.bypass` viene respinto prima di entrare. Deve vedere la schermata con il motivo; in chat nessun messaggio di ingresso o uscita e nessuna sessione in più. Chi ha il permesso (op compresi) deve entrare.
- [x] Codici colore dei giocatori (`plainText` in `CoreCodes.sk`, `ColoredChatNames.sk`, `MSG.sk`, provati in gioco, 31 dicembre): scrivere `&cciao <red>ciao Q&A` in chat e con `/msg`. Si deve leggere tutto così com'è, senza colori; i nomi citati in chat restano colorati.
- [x] Ping nella TAB aggiornato ogni 2 secondi invece di ogni mezzo secondo (`TAB.sk`, 31 dicembre).
- [x] Scoreboard disattivata con `/sbtoggle`: a destra non resta più un piccolo rettangolo vuoto (`Scoreboard.sk`, provata in gioco, 31 dicembre).
- [x] Con un client in italiano e `/language english`, messaggio di morte in inglese in chat e nella schermata di morte, con livello e vita del mob al passaggio del cursore (29 dicembre).
- [ ] Crowdin: caricare i 4 zip pronti sul Desktop, nella cartella `Crowdin v0.5` (31 dicembre, 50 file per lingua). Se una traduzione cambia prima del caricamento, vanno rifatti.
  1. *Sources > Files*: eliminare i vecchi file e caricare `1-sorgenti-italiano.zip`. Così spariscono anche `calendario.yml`, `telecinesi.yml` e `miscellanous.yml`, che non servono più.
  2. *Translations > Upload existing translations*: caricare gli zip di inglese, polacco e rumeno, e controllare che ogni file sia abbinato alla lingua giusta.
  3. Nelle opzioni dell'importazione: approvazione automatica disattivata, traduzioni uguali al sorgente incluse. Poi *Import*.
- [ ] Wiki e Discord: nuovi nomi dei comandi.
- [ ] GitBook: riportare nella pagina di dicembre le ultime modifiche di `changelog-dicembre-2026.md`, senza pubblicarla. Non devono esserci le righe sulla Scoreboard con l'inventario vuoto e su cesoie e sculk: non sono più vere.

## 8. Il giorno del rilascio

1. [ ] `/manutenzione enable` (sul BETA ha ancora il vecchio nome), poi spegnere il server.
2. [ ] Backup completo: `plugins`, mondo e file nella cartella principale.
3. [ ] Punto 2: solo `scripts`. Traduzioni, plugin, file di lingua e punto 3 sono già fatti.
4. [ ] Avviare e controllare la console: "All scripts loaded without errors". È normale che AuraSkills segnali 14 messaggi di `messages_it.yml` reimpostati: li cambia l'aggiornamento.
5. [ ] Provare `/homes`, `/warps`, `/profile`, `/settings`, `/fame`, `/language english`, `/language auto`, `/nick set` e `/nick clear`.
   Nella lista Multiplayer devono comparire **BETA v0.5** e il MOTD scelto.
6. [ ] Controllare che Fama, statistiche e tempo di gioco di un giocatore siano quelli di prima.
7. [ ] Se l'evento è ancora attivo, controllare bossbar e tempo rimasto.
8. [ ] `/maintenance disable` per riaprire, poi pubblicare il changelog. **Non prima:** descrive quattro exploit che sul BETA funzionano finché non c'è la v0.5 (Fama infinita con le raffiche di vento, cuoio infinito con le selle, comandi nascosti nei messaggi privati e `/god` attivo nell'Arena).

Se qualcosa va storto: spegnere, rimettere il backup e riavviare. Il backup contiene già i 4 plugin nuovi: per tornare anche ai vecchi, togliere i nuovi `.jar` e rimettere quelli in `Plugin vecchi BETA`.

## 9. Dopo il primo avvio

- [ ] Sul BETA, `/restart` (30 dicembre): deve avvisare in chat, espellere tutti dopo 2 secondi, attendere 3 secondi e riavviare con `restart.sh`. In locale non può ripartire da solo: il `restart-script` di `spigot.yml` non esiste, quindi il server si spegne e basta. Lo stesso vale per `/autorestart` (31 dicembre): provare `/autorestart set 10s`.
- [ ] Manutenzione e Discord (`Maintenance.sk`, 31 dicembre): con la manutenzione attiva, far provare a entrare un giocatore normale. Nel canale Discord non devono comparire ingresso e uscita. In locale DiscordSRV non c'è.
- [ ] Password dei warp e Discord (`WarpsGUI.sk`, 31 dicembre): dalla GUI, entrare in un warp protetto altrui scrivendo la password in chat (senza essere op). Nel canale Discord non deve comparire. In locale DiscordSRV non c'è: provato solo con un sostituto.
- [ ] Utilità Server e Discord (`SMPProfile.sk`, 31 dicembre): cambiare la modalità di gioco di un giocatore scrivendone il nome in chat. Nel canale Discord il nome non deve comparire.
- [ ] `/calendar` (31 dicembre): nella data si deve leggere il nome del mese.
- [ ] Cercare nel canale Discord le password dei warp già finite lì: cancellare i messaggi e avvisare i proprietari di cambiarle.
- [ ] Con più di 14 giocatori online, le frecce delle pagine di `/whois`.
- [ ] Tenere il backup per qualche settimana.
- `/whois` su un giocatore offline mostra "?" per vita, abilità, bioma e simili finché quel giocatore non entra ed esce almeno una volta: prima non venivano salvati.
- Chi ha Minecraft in un'altra lingua vede in italiano il proprio messaggio d'ingresso solo la prima volta dopo l'aggiornamento: poi la sua lingua è salvata.
- Dopo il primo avvio si possono togliere da "on load" le righe sulle vecchie variabili: `{pvp}` e `{pvp.status}` in `PvP.sk` (righe 44-48), `{fama.idle}` in `MainFame.sk` (righe 494-497). Ora PvP e Fama automatica usano `{pvp.disabled}` e `{fama.idle.disabled}`: `true` se sono disattivati, inesistenti se sono attivi.
- `delete {autoshutdown.cooldown}` in `AutoShutdownRestart.sk` si può togliere dopo il primo avvio, insieme al suo `on load`.
