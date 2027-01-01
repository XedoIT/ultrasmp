# Dicembre 2026

E prendiamolo, questo dizionario multilingua!

## Novità e Implementazioni

### <mark style="color:green;">NOVITÀ</mark>: Lingue

#### <mark style="color:green;">Novità</mark>: Scegli la tua lingua

* L'Ultra SMP ora parla **4 lingue**: italiano, inglese, polacco e rumeno. Messaggi, GUI, Scoreboard, TAB e bossbar vengono mostrati a ogni giocatore nella propria.
* All'ingresso il server usa in automatico la lingua del tuo Minecraft. Se non è tra le quattro disponibili, vedrai l'italiano.
* Puoi cambiare lingua in chat con `/language <lingua>` (o `/lang`), ad esempio `/language english`. Con `/language auto` attivi o disattivi il rilevamento automatico.
* Preferisci il mouse? Usa il nuovo pulsante nelle **Impostazioni**:
  * **Click sinistro** per la lingua successiva.
  * **Click destro** per la lingua precedente.
  * **Shift + click sinistro** per attivare o disattivare il rilevamento automatico, che segue la lingua impostata in Minecraft.

`[SCREEN: pulsante della lingua nelle Impostazioni]`

#### <mark style="color:green;">Novità</mark>: Ognuno legge nella propria lingua

* Messaggi di ingresso e uscita e annunci arrivano a ciascuno nella lingua che ha scelto.
* Anche i **messaggi di morte** seguono la lingua scelta, compresi i nomi dei mob e degli oggetti che uccidono: `Golem di ferro ha ucciso Fra` diventa `Fra was slain by Iron Golem`.
* I messaggi di morte sono anche più corti: del mob si legge solo il nome. Per vederne livello e Vita, passa il cursore sul nome in chat.
* La lettera della Reputazione in chat e nella TAB è l'iniziale nella lingua di chi legge: un giocatore **Gentile** è `[G]` per chi usa l'italiano e `[K]` (*Kind*) per chi usa l'inglese.
* Sono tradotti anche i nomi e i livelli sopra la testa dei mob: `[Liv. 1] Gelatina` diventa `[Lv. 1] Slime`.
* La lingua scelta vale anche per le Abilità, per i messaggi di quando ti siedi o ti sdrai e per quelli delle stagioni (cambio stagione, temperatura, eventi).

`[SCREEN: lo stesso mob visto in due lingue]`

`[SCREEN: messaggio di morte con il cursore sul nome del mob]`

{% hint style="info" %}
La descrizione del server nella lista Multiplayer resta in italiano, perché in quel momento il server non conosce ancora la tua lingua.
{% endhint %}

#### <mark style="color:green;">Novità</mark>: Aiutaci a tradurre

Puoi aiutarci a tradurre il server: clicca [qui](LINK-CROWDIN), scegli la lingua che ti interessa e inizia! La lingua di riferimento resta l'italiano.

{% hint style="danger" %}
Per aiutarci nelle traduzioni ti serve un account **Crowdin** con l'**autenticazione a due fattori** attiva.
{% endhint %}

### <mark style="color:green;">NOVITÀ</mark>: Soprannomi

* Con `/nick set <soprannome>` (o `/nickname`) scegli il nome con cui ti vedono gli altri. Può farlo **chiunque**. Il soprannome compare in chat, nella TAB, sopra la testa, nei messaggi di ingresso, di morte e dei progressi, nelle GUI e nelle richieste di teletrasporto, duello e scambio.
* In chat, un asterisco dopo il nome indica che è un soprannome: `[N] Fra* » ciao`. Vale anche nei duelli e nell'Arena.
* Il nome vero resta visibile passando il cursore sulla testa del giocatore: la tua in **Equipaggiamento e Statistiche**, quella degli altri nel loro profilo.
* Con `/nick clear` torni al tuo nome vero. Per cambiare soprannome, togli prima quello attuale.
* Gli altri possono usare il tuo soprannome anche nei comandi: se ti chiami "Pippo", basta `/msg Pippo` o `/tpa Pippo`. Funziona con i messaggi privati, `/fame pay`, i teletrasporti, i duelli e gli scambi.

`[SCREEN: un giocatore con il soprannome in chat e sopra la testa]`

{% hint style="info" %}
Il soprannome va da **3 a 16 caratteri**: lettere (anche accentate), numeri, `_` e `-`. Non può essere uguale al nome o al soprannome di un altro giocatore, nemmeno cambiando gli accenti: "Nicolò" e "Nicolo" contano come lo stesso nome. Nei comandi gli altri possono scriverlo anche senza accenti. Se entra per la prima volta qualcuno che si chiama davvero così, il soprannome ti viene tolto.
{% endhint %}

### <mark style="color:cyan;">QoL</mark>: Profilo SMP e Profilo giocatore

#### <mark style="color:green;">Novità</mark>: Confronto statistiche

Quando consulti il profilo di un altro giocatore puoi scegliere se vedere le tue statistiche tra parentesi, accanto alle sue. Basta cliccare su **Confronto statistiche**: la scelta viene ricordata.

{% hint style="info" %}
L'opzione <mark style="color:$primary;">**Confronto statistiche**</mark> è attiva di default.
{% endhint %}

`[SCREEN: profilo di un giocatore con il confronto attivo e disattivato]`

#### <mark style="color:yellow;">Rivisitazione</mark>: Enderchest

L'Enderchest aperta dal Profilo SMP ha ora un titolo tutto suo e i pulsanti per tornare indietro o chiudere la GUI.

`[SCREEN: nuova GUI dell'Enderchest]`

### <mark style="color:cyan;">QoL</mark>: Comandi in inglese

Tutti i comandi ora hanno un nome inglese, uguale per ogni lingua. **I vecchi nomi italiani non funzionano più.**

| Prima | Ora |
| :-- | :-- |
| `/fama` | `/fame` (oppure `/f`) |
| `/reputazione` | `/rank` |
| `/profilo` | `/profile` |
| `/impostazioni` | `/settings` |
| `/impostazioni personalizzazione` | `/settings customization` |
| `/impostazioni notifiche` | `/settings alerts` |
| `/cestino` | `/trash` |
| `/calendario` | `/calendar` |
| `/arrenditi` | `/surrender` (oppure `/duelforfeit`) |
| `/arenacombat sì` | `/arenacombat yes` |

### <mark style="color:cyan;">QoL</mark>: Impostazioni

* Le impostazioni sono salvate in un file dedicato a ogni giocatore.
* Tolta l'avvertenza sugli oggetti persi dall'opzione **Sfondo GUI**: non succede più (vedi *Bug risolti*).
* I riquadri di sfondo delle GUI non mostrano più un'etichetta vuota al passaggio del mouse.
* `/impostazioni` ora si chiama `/settings`, e i sottocomandi `personalizzazione` e `notifiche` sono diventati `customization` e `alerts` (vedi *Comandi in inglese*). `privacy` resta invariato.

### <mark style="color:cyan;">QoL</mark>: Duelli e Arena

* L'immunità dello sconfitto a fine duello passa da 3 a **8 secondi**. Se attacca qualcuno, la perde subito.
* All'inizio di un duello il volo viene disattivato a entrambi i duellanti.
* Se la sfida viene accettata mentre uno dei due ha `/god` attivo, la modalità Dio viene disattivata e il duello inizia. *Prima la sfida non si poteva accettare.*
* All'apertura dell'Arena, a chi ha `/god` attivo la modalità Dio viene disattivata.
* Durante un duello o nell'Arena la bossbar dell'evento Volo libero viene nascosta. Quelle delle Abilità continuano ad apparire.

### <mark style="color:cyan;">QoL</mark>: Indicatore danni

Rivisti i colori dei danni generici più alti:

|      QUANTITÀ DANNO     |    PRIMA (novembre)   |    ORA    |
| :---------------------: | :-------------: | :---------: |
|       Minore di 9       | Arancione scuro |    Rosso    |
|       Minore di 14      |      Rosso      | Rosso scuro |
| Uguale o maggiore di 14 |   Rosso scuro   |    Viola    |

### <mark style="color:cyan;">QoL</mark>: Fama e Reputazioni

* La <mark style="color:violet;">✦ Fama</mark> per il tempo di gioco arriva ogni **3 ore** giocate (prima erano 5). Il conteggio usa il tempo di `/playtime` e continua da una sessione all'altra.
* Chi perde la Reputazione massima perde subito anche `/fly` e `/god`. Se stava volando, riceve 30 secondi di caduta lenta.

### <mark style="color:cyan;">QoL</mark>: Hardcore

* I fantasmi ora sono in **modalità avventura** e, finché non tornano in vita, non possono più interagire con il mondo: niente blocchi, contenitori, leve, veicoli, mob, oggetti da lanciare o esperienza da raccogliere. Restano utilizzabili porte, botole, cancelletti e pedane, per potersi muovere. *Prima potevano ancora usare molti blocchi e oggetti.*
* I fantasmi non possono più morire di nuovo. Se cadono nel vuoto dell'End, vengono riportati in alto, sopra il portale di ritorno. *Prima nel vuoto morivano un'altra volta.*

### EXTRA

* **`/back` sicuro**: se la tua ultima posizione è pericolosa (lava, fuoco, vuoto, a mezz'aria, sott'acqua), `/back` ti porta nel posto sicuro più vicino e ti avvisa in chat che non sei nel punto esatto. Se torni dove sei morto, per **10 secondi** non subisci danni, a meno che tu non attacchi. Nell'Arena, invece, in quei secondi possono ferirti solo gli altri partecipanti. *Prima si tornava nel punto esatto, anche dentro la lava.*
* **Informazioni in chat**: passando il cursore sul nome di chi scrive in chat, ora leggi il suo nome vero, la Fama, la Reputazione, la dimensione in cui si trova e le ore di gioco totali. Vale anche nei duelli e nell'Arena. Di chi ha nascosto il proprio profilo si vedono solo il nome e la Reputazione.
* **Oggetti droppati luminescenti**: raddoppiato (da 5 a 10 blocchi) il raggio in cui vengono riconosciuti gli oggetti rilasciati alla morte.
* **Comandi incompleti**: se dimentichi una parte di un comando, il server ti spiega come usarlo, nella tua lingua.
* **Suono per le richieste**: quando ricevi una richiesta di teletrasporto, di scambio o di duello, ora senti anche un suono di avviso.
* **Bossbar per le richieste**: quando invii o ricevi una richiesta di teletrasporto, di scambio o di duello, una bossbar mostra il tempo rimasto per accettarla. Il tempo è verde all'inizio, poi giallo e infine rosso, anche nella votazione per l'Arena. Se uno dei due esce dal server, la richiesta viene annullata e l'altro riceve un avviso.
* **Ordine delle bossbar**: quando ce ne sono più di una, ora restano ferme in ordine di apparizione, con la meno recente in alto. *Prima si scambiavano di posto a ogni aggiornamento.*
* **Suggerimenti dei comandi**: premendo il tasto TAB non compare più il tuo nome nei comandi che non ha senso usare su di te, come `/tpa`, `/msg`, `/duel` e `/trade`.
* **Chiusure e riavvii programmati**: anche i riavvii del server ora vengono annunciati in anticipo. Il conto alla rovescia ora è preciso al secondo, con avvisi a 5, 4, 3, 2 e 1 minuto, poi a 30, 10, 5, 4, 3, 2 e 1 secondo. Una bossbar mostra a tutti il tempo rimasto. Un ultimo messaggio in chat ti avvisa poco prima della disconnessione, anche quando la chiusura o il riavvio non erano programmati.

## Ottimizzazioni e Aggiornamenti

### Versioni

* Aggiornata la versione del server alla <mark style="color:$primary;">**BETA v0.5**</mark>, con l'arrivo delle **lingue** e dei **soprannomi**, il **confronto statistiche** e la correzione di molti bug.

### Prestazioni

* Scoreboard, TAB, nametag, profili e statistiche si aggiornano solo quando serve, con meno carico sul server.
* Riorganizzati tutti gli script del server.

### Eventi

#### Volo libero

* Alla fine dell'evento chi è ancora in aria riceve 30 secondi di caduta lenta.

### Bug risolti

#### BETA v0.4.1

**Teletrasporto**

* [x] Ora i comandi di teletrasporto funzionano anche mentre si è a letto: il giocatore viene prima svegliato. *Prima arrivava il messaggio di conferma, ma il teletrasporto non partiva.*

**GUI e oggetti**

* [x] Ora lo shift + click dal proprio inventario non fa più perdere oggetti nelle GUI. *Prima succedeva con l'opzione "Sfondo GUI" disattivata.*
* [x] Ora non è più possibile spostare l'oggetto del Profilo SMP con il tasto `9`.
* [x] Ora, cliccando sull'oggetto del Profilo SMP dall'inventario, non ne compare più una copia in un altro slot. *Prima, chiudendo il profilo e riaprendo l'inventario, si vedeva una seconda stella, che spariva cliccando su uno slot.*
* [x] Ora una sella messa nel banco da fabbricazione restituisce 3 unità di cuoio, le stesse che servono per crearla. *Prima ne restituiva 5: creando e scomponendo selle si poteva ottenere sempre più cuoio.*

**Fama e Reputazioni**

* [x] Ora la Fama per il tempo di gioco viene assegnata. *Prima non arrivava mai.*
* [x] Ora la Reputazione non sale e scende di continuo con certi valori decimali di Fama.
* [x] Ora i piglin zombificati danno di nuovo Fama. *Avevano smesso a inizio dicembre, dopo un aggiornamento.*
* [x] Ora le raffiche di vento non fanno più guadagnare Fama dai minerali piazzati. *Prima, colpendo con una raffica un minerale piazzato, il gioco lo considerava di nuovo naturale: raccogliendolo con Tocco di velluto e ripiazzandolo si poteva ottenere Fama all'infinito.*

**Duelli, Arena e PvP**

* [x] Ora chi è in un duello può colpire soltanto il proprio avversario. *Prima poteva colpire anche chi stava affrontando un altro duello.*
* [x] Ora, se un giocatore muore davvero durante un duello, i suoi oggetti restano soltanto nel suo inventario. *Prima venivano anche rilasciati a terra, rischiando di duplicarsi.*
* [x] Ora nell'Arena non si perde Fama, qualunque sia la causa della morte. *Prima era al sicuro solo se si moriva per mano di un partecipante.*
* [x] Ora non si può più uscire dall'Arena tornando con `/back` a un punto precedente alla sua apertura.
* [x] Ora colpirsi da soli nell'Arena non aumenta più i danni inflitti e gli assist.
* [x] Ora il riepilogo di un duello perso per disconnessione viene mostrato una volta sola. *Prima poteva ricomparire dopo un riavvio del server.*
* [x] Ora, a PvP disattivato, si subiscono i danni causati da sé. *Prima, per esempio, la propria TNT non faceva danni.*

**Nuovi giocatori**

* [x] Ora chiudere con Esc la conferma della schermata iniziale non rende più invulnerabili.

**Altro**

* [x] Ora la telecinesi raccoglie anche l'esperienza dei minerali. *Prima andava persa.*
* [x] Ora sopra chi è in posa (`/lay` e simili) compaiono il soprannome e la Vita. *Prima si vedeva solo il nome vero.*
* [x] Ora il ping nella TAB compare appena si entra nel server. *Prima potevano passare fino a 2 secondi.*
* [x] Ora un ping superiore a 10000 ms viene mostrato nella TAB come `-1`. *Prima compariva il numero intero, ad esempio 20350.*
* [x] Ora, disattivando la Scoreboard, sparisce completamente. *Prima restava un piccolo rettangolo vuoto a destra dello schermo.*
* [x] Ora i giocatori immobilizzati non possono più usare i comandi.
* [x] Ora nei messaggi privati non è più possibile inserire scritte cliccabili che nascondono un comando. *Prima un giocatore poteva inviare, ad esempio, un finto "Clicca qui" che faceva eseguire un comando a chi ci cliccava.*
* [x] Ora in chat e nei messaggi privati non si può più cambiare il colore o lo stile del testo con i codici: compaiono così come sono stati scritti. *Prima, scrivendo ad esempio `&cciao`, il messaggio diventava rosso, e in un testo come "Q&A" spariva una parte.*
* [x] Ora la password di un warp protetto, scritta in chat dopo averlo scelto dalla GUI, non viene più inviata al canale Discord del server. *Prima in gioco non la vedeva nessuno, ma poteva comparire su Discord.*
* [x] Ora in chat vengono colorati soltanto i nomi dei giocatori scritti per intero. *Prima succedeva anche con le parole che li contenevano: scrivendo "finale", ad esempio, veniva menzionato un giocatore di nome "Ale", che sentiva anche il suono di avviso.*
* [x] Ora, attivando `/god`, la Sazietà viene riempita senza superare il massimo. *Prima venivano aggiunti 20 punti a quelli già presenti e nel Profilo SMP si poteva leggere, ad esempio, "40/20".*
* [x] Ora i nomi dei biomi di Terralith sono scritti correttamente nella Scoreboard, nei profili e nel messaggio di bentornato, per esempio "Frostfire Caves". *Prima potevano comparire con i trattini bassi e, nel messaggio di bentornato, anche con il prefisso `terralith:`.*

---

# MATERIALE PER TE (da non pubblicare)

## Da controllare prima di pubblicare

1. **Link di Crowdin:** al posto di `LINK-CROWDIN`, in *Aiutaci a tradurre*, va messo quello che hai già su GitBook.
2. **Rilascio:** il changelog va pubblicato dopo il passaggio sul BETA (vedi `rilascio-beta-v0.5.md`).
3. **Link nel codice:** `CoreCodes.sk`, riga 136, punta già a `.../changelog/2026/dicembre-2026`. La pagina va pubblicata con quell'indirizzo.
4. **Wiki e Discord:** i vecchi nomi dei comandi sono ancora nelle pagine *Profilo SMP* (`/profilo`, `/impostazioni` e `/smp`, che non esiste più) e *Fama e Reputazioni* (`/fama`, `/reputazione`).
5. **Aspetto in gioco:** provato tutto con un client vero (29–31 dicembre), tranne `/back` nell'Arena (solo con giocatori finti: funziona) e le frecce delle pagine di `/whois`, che compaiono con più di 14 giocatori online.
6. **Traduzioni:** polacco e rumeno andrebbero riletti da un madrelingua, su Crowdin.
7. **Exploit:** quattro righe descrivono trucchi che sul BETA funzionano finché non c'è la v0.5: cuoio dalle selle, Fama con le raffiche di vento, comandi nascosti nei messaggi privati e `/god` nell'Arena. Si pubblicano solo dopo il rilascio.

## Cronologia

| Quando | Cosa |
| :-- | :-- |
| 1–3 dicembre | Duelli e Arena, impostazioni su file, sfondo GUI senza etichette, passaggio a DEV v0.4.2 |
| 4–6 dicembre | Nasce il sistema di traduzione: Scoreboard, TAB, messaggi privati, Profilo SMP, Impostazioni |
| 9–11 dicembre | Traducibili Fama, Reputazioni, case, warp, teletrasporto, duelli, Arena e scambi; pulsante della lingua |
| 13–14 dicembre | Traducibili difficoltà, manutenzione, PvP e uptime; comando `/repairitem` |
| 21 dicembre | Passaggio a BETA v0.4.2 |
| 28 dicembre | Traduzione degli script restanti, inglese, polacco e rumeno completi, lingua sincronizzata con i plugin, controllo di bug ed exploit, Enderchest e Confronto statistiche |
| 29 dicembre | `/autoshutdown` riscritto, Fama dei piglin zombificati, comandi rinominati in inglese, soprannomi in tutto il server, suggerimenti TAB senza chi scrive, password dei warp anche con il proprio nome, suoni riuniti nelle `options` di ogni script, versione portata a BETA v0.5, MOTD in cima a `CoreCodes.sk`, prefissi e colori scritti con la `&`, `/whois` e `/spy`, messaggi di morte tradotti, suono per le richieste, nametag in posa, stella del profilo senza copie, GSit 3.9.0, controllo di tutte le modifiche del giorno su un server di prova |
| 30 dicembre | Pronomi he/she nei messaggi in inglese, bossbar con il tempo rimasto per le richieste, bossbar in ordine fisso, richieste annullate all'uscita, modalità di gioco e god sistemati all'inizio dei duelli e dell'Arena, nuova Utilità Server, `/restart` corretto, asterisco in chat e nome vero nel profilo per chi ha un soprannome, informazioni sul nome in chat, fantasmi che non possono più morire di nuovo, log degli scambi più chiaro |
| 31 dicembre | `/autorestart` e durate come `30m` in `/autoshutdown`, con bossbar, `/back` sicuro, fantasmi riportati sopra il portale dal vuoto dell'End, manutenzione che respinge prima dell'ingresso, codici colore bloccati in chat, password dei warp che non arrivano più su Discord, nomi dei biomi di Terralith, MOTD della v0.5, controllo generale di script e traduzioni, prova completa con i dati del BETA e con i plugin caricati nel suo stesso ordine |

## Novità solo per lo staff

* `/repairitem [giocatore]`: ripara l'oggetto in mano (`repairitem.use`, `repairitem.use.others`).
* `/spy` (`spy.use`): mostra in tempo reale comandi, messaggi privati, cartelli, libri e oggetti rinominati degli altri giocatori. Si gestisce anche da Utilità Server. `/spy <commands|messages|signs|books|anvils>` accende o spegne una categoria, `/spy player <giocatore>` segue solo chi si sceglie. Le password dei warp restano nascoste. Funziona anche dalla console, che ha il proprio interruttore e i propri filtri.
* `/whois <giocatore>` (o `/playerinfo`, permesso `whois.use`): apre una GUI con tutte le informazioni di un giocatore, anche offline. Il pulsante "Giocatori del server" in Utilità Server apre l'elenco completo. Funziona anche dalla console. Dalla GUI si può anche cambiare la modalità di gioco (`minecraft.command.gamemode`), teletrasportarsi e aprire inventario ed Enderchest (`invsee.use`), anche di chi è offline. Il nome vero viene prima del soprannome: `Nome (Soprannome)`.
* `/reloadsettings [giocatore]`: rilegge le impostazioni dai file.
* `/resetsettings <all|customization|alerts|privacy> [giocatore]`: ripristina tutto o una sola categoria.
* `/autoshutdown`: tempo preciso al secondo, annullabile fino alla chiusura, sintassi visibile con `autoshutdown.*`. Le durate si scrivono come in `/flyevent` (`30s`, `10m`, `2h`, `1d`) e sono obbligatorie. *Prima erano in minuti, 30 se non specificati.*
* `/autorestart`: come `/autoshutdown`, ma riavvia il server (permessi `autorestart.*`). Si può programmare una sola cosa alla volta: o la chiusura o il riavvio.
* `/nick set <soprannome> <giocatore>` e `/nick clear <giocatore>`: gestiscono il soprannome di un altro (`nick.set.other`, `nick.clear.other`). `/nick list` mostra i soprannomi attivi con i nomi veri (`nick.list`).
* Nei comandi dello staff va scritto il nome vero, non il soprannome.
* Anche nei comandi dello staff i suggerimenti TAB non mostrano chi scrive, tranne dove serve il proprio nome (per esempio `/flyspeed` e `/whois`).
* `/warp <warp> <giocatore>` (`et.admin.warp.others`) porta un altro giocatore senza chiedere la password. Se si scrive il proprio nome, ora la password serve. *Prima bastava per entrare in qualsiasi warp protetto.*
* `/god` su un altro giocatore ora attiva o disattiva sempre lo stato giusto.
* Chi accetta un duello in una modalità diversa dalla sopravvivenza, o con `/god` attivo, viene riportato in sopravvivenza e senza god, e lo stesso vale per chi l'ha sfidato. Durante il duello non si può cambiare modalità, nemmeno con F3 + F4 o dalla console, né attivare `/god`.
* Lo stesso vale per l'Arena, dall'apertura fino a quando la si lascia.
* Le statistiche sanguinarie (danni, uccisioni, morti e serie di uccisioni) cambiano solo per chi è in sopravvivenza, anche con i mob. Se in uno scontro tra giocatori uno dei due è in un'altra modalità, non contano per nessuno. *Prima chi uccideva in creativa otteneva l'uccisione e all'altro restavano danni subiti e morte.*
* `/tpinfo` (su chi non è ancora entrato dopo un riavvio) e `/warpinfo` (senza nessun warp nel server) non mostrano più `<none>`.
* `/resetbloodstats`, `/resetlootingstats`, `/resetdamages`, `/resetbug`, `/resetfeedback` e `/resetalltpsettings`, dalla console e senza un nome, chiedono di quale giocatore si tratta. Prima rispondevano "azzerate per `<none>`" e salvavano dati inutili.
* GUI Utilità Server rifatta: una pagina principale con i pulsanti per chiudere o riavviare il server (due click per confermare), i giocatori del server, lo Spy, la difficoltà, la modalità di gioco e l'ora di gioco, ognuno con la propria pagina.
* "Opzioni Spy", da Utilità Server: si sceglie cosa spiare e quali giocatori seguire senza usare i comandi. L'elenco dei giocatori si aggiorna da solo quando qualcuno entra o esce.
* `/restart` ora espelle tutti e poi riavvia, come `/stop`. Due secondi prima dell'espulsione, entrambi avvisano in chat. *Prima riavviava subito e il tempo di gioco si invertiva: fermo con i giocatori online, in movimento senza nessuno.* Lo stato del tempo viene corretto anche all'avvio, per esempio dopo un crash.
* Nel log degli scambi (`trade.log`) gli oggetti identici sono sommati (`128 stone`) e si leggono nome personalizzato, incantamenti, pozione, titolo e autore dei libri, proprietario delle teste, durabilità e contenuto di shulker box e sacche. *Prima ogni stack era ripetuto e di un libro incantato si leggeva solo `enchanted book`.*
* I comandi con "reload" fanno ripartire il ricaricamento solo da console, op o con `debug.commands`.
* Il MOTD si modifica direttamente in cima a `CoreCodes.sk`, non più nei file di lingua.
* Durante la manutenzione, chi non può entrare viene respinto prima dell'ingresso. *Prima entrava per un attimo: comparivano i messaggi di ingresso e uscita in chat e su Discord e la sessione veniva conteggiata.*
* `/mappa` è disattivato (nel codice ora si chiama `/map`).
* Comandi rinominati: `/manutenzione` → `/maintenance`, `/manutenzionekick` → `/maintenancekick`, `/telecinesi` → `/telekinesis`, `/annuncio` → `/broadcast`, `/debugpiazzati` → `/debugplaced`, `/resetdebugpiazzati` → `/resetdebugplaced`. I permessi non cambiano.
* `/freeze` e `/unfreeze` senza giocatore mostrano la sintassi nella lingua di chi scrive.
* Chi muore in Hardcore riottiene i propri gruppi di LuckPerms quando torna in vita, tranne quelli a tempo. Prima restava solo con `default`, quindi un membro dello Staff perdeva il grado.
* Chi torna in vita riottiene anche la modalità di gioco che aveva prima di morire in Hardcore. Se da fantasma un admin l'ha messo in creativa o spettatore, resta in quella.
* Un fantasma non può più essere ucciso di nuovo, nemmeno da chi è in creativa o con `/kill`.
* `/kill <giocatore>`: l'uccisione e la Fama non vanno più a chi l'aveva colpito per ultimo. *Prima succedeva anche se il colpo era di molto tempo prima.*
* `/fame idle`: se si disattiva l'assegnazione automatica della Fama, resta disattivata anche dopo un riavvio. *Prima si riattivava da sola.*
* In Utilità Server, il nome scritto in chat per cambiare la modalità di gioco di un giocatore non viene più inviato al canale Discord.
* Se il server si chiude senza `/stop` (per esempio con Ctrl + C), sessione di gioco, ultima posizione e inventario di chi è ancora dentro vengono salvati. *Prima la sessione e la posizione si perdevano e l'inventario visibile da offline poteva essere vecchio di un minuto.*
* `/maintenance`, `/hidecmd`, `/actionbar`, `/homeinfo` e `/rank effect`, se scritti a metà o in modo sbagliato, mostrano la sintassi giusta.
* `/god <proprio nome>` equivale a `/god`. `/playtime total <giocatore>` funziona anche con chi è al suo primo ingresso.
* `/resetsettings all` mantiene la lingua di chi usa il rilevamento automatico.
* `/arrowfont` richiede `debug.commands`.
* Le raffiche di vento dei breeze non fanno più scrivere migliaia di variabili inutili: erano quasi certamente la causa degli avvisi `Cannot write variables to the database` in console.

## Nuove variabili e dati salvati

Rispetto agli script del BETA prima della v0.5. Le variabili sono in `plugins/Skript/variables.db` e restano dopo un riavvio.

| Variabile | Script | Cosa salva |
| :-- | :-- | :-- |
| `{nick::<giocatore>}` | `Nickname.sk` | Soprannome (non impostata se non ne ha uno) |
| `{fama.playtime::<giocatore>}` | `MainFame.sk` | Tempo di gioco, in secondi, già contato per la Fama ogni 3 ore. Al primo ingresso dopo l'aggiornamento parte da zero, senza premi arretrati |
| `{rank.level::<giocatore>}` | `Ranks.sk` | Livello della Reputazione, da -5 a 11 |
| `{whois.data::<giocatore>::<dato>}` | `WhoIs.sk` | Dati dell'ultima uscita: Vita, Sazietà, esperienza, bioma, modalità di gioco, slot liberi e Abilità |
| `{spy.on::<staff>}` | `Spy.sk` | Spy attivo |
| `{spy.off::<staff>::<categoria>}` | `Spy.sk` | Categoria spenta (non impostata = accesa) |
| `{spy.follow::<staff>::<giocatore>}` | `Spy.sk` | Giocatori seguiti (nessuno = si vedono tutti) |
| `{spy.console_ready}` | `Spy.sk` | Valori iniziali della console già impostati |
| `{difficulty.info.gamemode::<giocatore>}` | `Difficulty.sk` | Modalità di gioco da restituire a un fantasma quando torna in vita |
| `{difficulty.info.groups::<giocatore>::*}` | `Difficulty.sk` | Gruppi di LuckPerms da restituire a un fantasma quando torna in vita |
| `{pvp.disabled}` | `PvP.sk` | PvP disattivato. Sostituisce `{pvp.status}` |
| `{fama.idle.disabled}` | `MainFame.sk` | Assegnazione automatica della Fama disattivata. Sostituisce `{fama.idle}` |
| `{duel.pending::<giocatore>::winner}` e `::duration` | `Duels.sk` | Riepilogo del duello perso uscendo dal server: viene cancellato dopo essere stato mostrato |

Le variabili booleane valgono `true` o non esistono: nessuna viene salvata su `false`.

Nei file:

* `plugins/Skript/Dati/Giocatori/Impostazioni/<uuid>.yml`: aggiunti `language`, `auto-detect_language` e, in `customization`, `compare_own_stats`.
* `plugins/Skript/translations`: cartella nuova con i testi delle 4 lingue, senza dati dei giocatori.

## Versioni dei plugin (30 novembre → 29 dicembre)

| Plugin | Prima | Ora |
| :-- | :-- | :-- |
| Paper 26.3 | build 263 | build 277 |
| Skript | 2.17.1 | 2.17.2 |
| AuraSkills | 2.4.0 | 2.4.2 |
| AuraMobs | 2.2.1 | 2.3.0 |
| LuckPerms | 5.5.87 | 5.5.96 |
| packetevents | 2.14.0 | 2.15.1 |
| GSit | 3.8.0 | 3.9.0 |

## Lasciato fuori apposta

* **Bug nati e corretti a dicembre**, che i giocatori non hanno visto a novembre: `{letter}` nella GUI delle Reputazioni, "Accovacciati to get up", giocatori non suggeriti subito dopo il nome del warp in `/warp` e `/transferwarp`, nome vero al posto del soprannome nel messaggio di un profilo che non si può vedere, nome del mese assente in `/calendar` (sarebbe successo solo sul BETA), Reputazione e statistiche sbagliate per chi non è ancora rientrato dopo l'aggiornamento.
* **Correzioni a inglese, polacco e rumeno** (31 dicembre): sul BETA le traduzioni non ci sono ancora, quindi nessuno ha visto gli errori.
* **"ERRORE" nella Scoreboard** al posto dello spazio disponibile: è voluto, compare quando nello slot 9 manca la stella del profilo.
* **Protezioni aggiunte senza un bug riprodotto**: nomi di case e warp con `../`, duplicazioni negli scambi con il doppio click, comandi e teletrasporto durante i duelli, case sparite dopo aver eliminato l'ultima.
* **Suoni riuniti nelle `options`, prefissi e colori con la `&` e MOTD spostato in cima a `CoreCodes.sk`**: cambia solo il codice, in gioco è tutto uguale. È già compreso in "Riorganizzati tutti gli script del server".

## Fonti

Cronologia locale di VS Code (versioni di novembre e di dicembre a confronto), log del server, sessioni di lavoro dal 28 al 31 dicembre, changelog di novembre sulla wiki.
