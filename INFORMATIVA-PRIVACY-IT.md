# Informativa sulla privacy — Paz Financeira 3.0.0

Revisione: 16 dicembre 2026

## Dove sono i miei dati?

I dati restano sul dispositivo. La sincronizzazione locale è facoltativa. Cambi, servizi vocali di sistema, annunci e altre funzioni connesse possono usare internet. La disponibilità dipende dalla piattaforma e dalle autorizzazioni.

## Cosa succede se faccio una donazione?

Le donazioni tramite Pix sono facoltative. Verifica il destinatario nella tua app bancaria. L’istituto finanziario elabora il pagamento secondo la propria politica. Donare non rimuove gli annunci e non sblocca funzioni.

## Sincronizzazione locale

La sincronizzazione volontaria collega Android (10 o superiore) e Windows autorizzati sulla stessa rete privata. Windows è l'host. L'associazione tratta credenziali, ID del collegamento e database, IP e porta locali, impronta del certificato, hash, stato e conflitti; TLS 1.3 verifica il certificato associato. Dati finanziari, note, attività e registrazioni compatibili possono essere trasferiti secondo capacità negoziate, permessi, file disponibili e limiti di dimensione. L'automazione dipende dallo stato e disponibilità delle app. Non usa server di sincronizzazione dello sviluppatore. Revocare il collegamento impedisce scambi futuri ma non cancella copie ricevute. PIN e licenza non vengono sincronizzati. Conserva un backup indipendente.

## Bilancio familiare e importazione

Gli strumenti elaborano localmente i dati per pianificare acquisti, previsioni, diagnosi, abbonamenti, registrazione rapida, bilancio familiare e debiti. L'importazione legge file OFX, QFX, CSV e XLSX compatibili scelti dall'utente, con possibili date, importi, descrizioni e ID di transazione; verifica prima di salvare, senza credenziali bancarie. Il bilancio familiare può conservare nomi o soprannomi, entrate, contributi, spese e obiettivi e condividere un riepilogo cifrato di sola lettura con chiave separata. Non è un account familiare online. Verifica il contenuto e trasmetti la chiave separatamente; i destinatari possono conservare copie non revocabili a distanza. Le stime non garantiscono risultati.

## Windows: dati e licenze

Su Windows, i database strutturati usano AES-256-GCM con chiave protetta dall'archivio sicuro Windows (Electron safeStorage/DPAPI); il PIN facoltativo ha 8–16 cifre. L'audio non è automaticamente protetto nello stesso modo. Windows Hello non è pubblicizzato come disponibile. Registrazione, trascrizione locale compatibile e OCR dipendono da autorizzazioni e risorse; WAV temporanei possono rimanere dopo errori. La dettatura Win+H può usare servizi online secondo le impostazioni. Su Windows i backup usano un PIN separato da 8 a 16 cifre e la crittografia AES-256-GCM con scrypt. I backup automatici richiedono l’app aperta e sbloccata. I promemoria possono apparire sullo schermo bloccato. Microsoft può trattare dati di account, dispositivo e installazione per la distribuzione e gli aggiornamenti. Windows non usa AdMob né telemetria remota dello sviluppatore. Le richieste facoltative dei cambi usano codici valuta, non saldi. I dati restano fino all'eliminazione; rimuovi le esportazioni separatamente. Lo sviluppatore non può eliminare o ripristinare database locali a distanza.

## Diagnostica e avvisi facoltativi

Nella versione Android ufficiale, Analytics, Crashlytics, Performance Monitoring e comunicazioni FCM sono facoltativi, indipendenti e disattivati per impostazione predefinita. La diagnostica locale non trasmette i suoi dati. I servizi autorizzati possono trattare eventi d'uso, ID tecnici, dati di dispositivo e connessione, errori, metriche e argomenti linguistici secondo la finalità. Importi, PIN, note, immagini e audio non vengono aggiunti intenzionalmente. La revoca non cancella i dati già ricevuti; componenti tecnici SDK possono continuare a operare. Pubblicità AdMob e verifica degli acquisti sono descritte sotto.

## 1. Applicazione e finalità

Questa informativa riguarda Serenità Finanziaria (precedentemente MyMoney, MeuDinheiro e MiDinero), sviluppata da Anselmo Eller, identificativo Android com.anspro.mymoney.app, versione 3.0.0. L’app consente di organizzare spese, entrate, note, registrazioni vocali, attività, diario e obiettivi di risparmio. Non è una banca, un intermediario finanziario né un servizio di pagamento.

I dati personali principali sono salvati localmente sul dispositivo. Non occorre creare un account online presso lo sviluppatore per inserirli o conservarli.

## 2. Informazioni inserite

In base alle funzioni utilizzate, l’app può conservare importi e date, stato dei pagamenti, fonti di reddito, attività e promemoria, testi di note e diario, obiettivi di risparmio, registrazioni audio, testi riconosciuti da foto, lingua, Paese, valuta, tema e preferenze di accesso.

Il PIN di accesso facoltativo comprende da 8 a 16 cifre. Un PIN impostato è richiesto anche per operazioni di backup protetto e per gestire i file audio. Evita di inserire password bancarie o numeri completi delle carte nelle note.

## 3. Archiviazione locale e sicurezza

I dati strutturati dei profili, comprese operazioni finanziarie, entrate, note testuali e attività, sono cifrati in locale con AES-256-GCM. Le chiavi si trovano nell’archiviazione sicura del sistema operativo. Alcune preferenze dell’interfaccia possono utilizzare protezioni differenti.

I file audio registrati restano nell’area privata dell’app, ma non ricevono automaticamente la stessa cifratura dei database strutturati. PIN, codice di recupero e autenticazione biometrica utilizzano i sistemi di sicurezza del dispositivo. L’app non acquisisce né conserva le impronte digitali.

Non è possibile eliminare ogni rischio, soprattutto sui dispositivi modificati o non adeguatamente protetti.

Il pannello Diagnostica e utilizzo locali nelle Impostazioni conserva sul dispositivo conteggi approssimativi delle aperture, delle visite alle funzioni e delle operazioni, oltre a un elenco limitato di codici tecnici di errore. I contatori sono in preferenze locali; i codici sono nell’archiviazione sicura del sistema. Non vengono registrati PIN, importi, contenuti delle note, identificativi di profilo, messaggi di errore o stack trace. Questi dati non vengono inviati allo sviluppatore né a servizi di analisi, possono essere cancellati separatamente e non misurano le installazioni Google Play.

## 4. Voce, trascrizione, fotocamera e OCR

Con il permesso per il microfono puoi registrare note vocali localmente. La trascrizione di un file già registrato, se disponibile, richiede il riconoscimento sul dispositivo senza elaborazione dell’audio via rete. Serve un modello linguistico locale compatibile; alcuni formati potrebbero non funzionare. La dettatura dal vivo è separata e può usare servizi del sistema o di terzi che elaborano la voce online, in base alla configurazione.

Il riconoscimento di testo da foto (OCR) avviene sul dispositivo. La foto originale non viene allegata automaticamente alla nota. L’app tenta di eliminare i file temporanei; il sistema o altre applicazioni possono conservare copie proprie. Viene salvato soltanto il testo che decidi di conservare.

Puoi eliminare più note di testo o audio. L’eliminazione locale non cancella le copie già condivise o esportate.

## 5. Backup ed esportazioni

Tutte le funzioni sono gratuite, compresi i backup manuali e automatici, i ripristini illimitati e la sincronizzazione locale. Su Android, Pro rimuove solo gli annunci. Su Windows, tutti gli strumenti sono gratuiti, senza annunci né acquisti aggiuntivi. I backup portabili v4 usano AES-256-GCM e scrypt; una chiave casuale è protetta dal PIN e dal codice di recupero validi alla creazione. Le nuove copie automatiche usano queste credenziali e la cartella locale scelta; i file precedenti richiedono le credenziali originali. Cambiare PIN non modifica i vecchi file. Il backup viene tentato ad app aperta o riattivata, senza garanzia ad app chiusa. .mymoney non contiene audio; .myaudio e .myaudiopack sono esportazioni separate protette dalla credenziale pertinente. Ripristina i dati prima di importare audio. PDF, TXT e audio condiviso direttamente non sono automaticamente protetti dal PIN. Gestisci destinazione ed eliminazione. Il backup di sistema Android resta disattivato. I backup non trasferiscono Pro. Lo sviluppatore non offre backup cloud.

## 6. Pubblicità e scelte sulla privacy

Nella versione gratuita Google AdMob può mostrare annunci. In base al dispositivo, alle scelte di consenso e alle norme Google, i fornitori pubblicitari possono trattare indirizzo IP, identificativi del dispositivo o pubblicitari, interazioni con gli annunci e dati diagnostici tecnici per erogazione, misurazione, sicurezza e prevenzione delle frodi.

L’app utilizza Google User Messaging Platform (UMP) per raccogliere e aggiornare i consensi nelle aree in cui sono richiesti. Richiede annunci solo se consentito da UMP. Le preferenze pubblicitarie compaiono nelle Impostazioni quando necessario. I banner vengono richiesti come non personalizzati, ma possono comunque essere trattati dati tecnici. Il mancato consenso richiesto per la pubblicità non impedisce l’uso delle funzioni personali.

Gli utenti Pro riconosciuti non vedono banner. Le impostazioni relative agli annunci e alle fasce d’età sono applicate tramite l’SDK Google su Android. L’app non invia dati finanziari, note o audio alle reti pubblicitarie.

### Firebase Analytics, Crashlytics e Performance Monitoring — facoltativi

Nella versione Android ufficiale, Serenità Finanziaria offre tre servizi distinti di Google Firebase: Analytics (statistiche d’uso), Crashlytics (diagnostica degli arresti) e Performance Monitoring (misurazioni delle prestazioni). È possibile autorizzare o rifiutare ciascun servizio separatamente in Impostazioni → I tuoi dati e privacy → Permessi e consensi. La raccolta dei tre servizi è disattivata per impostazione predefinita e deve essere attivata solo dopo la relativa scelta. Al primo utilizzo o dopo un aggiornamento, un avviso può invitare a rivedere le opzioni; aprire la schermata o scegliere «Non ora» non costituisce consenso. Queste scelte sono indipendenti dalle preferenze pubblicitarie AdMob.

Quando Analytics è autorizzato, Google può ricevere eventi d’uso quali prime aperture, sessioni e schermate visitate, versione dell’app, modello e sistema del dispositivo, identificatore dell’istanza dell’app e, in base al SDK e alle impostazioni, identificatori pubblicitari e posizione approssimativa dedotta dall’indirizzo IP. Questi dati servono a comprendere l’utilizzo e migliorare l’esperienza. Importi finanziari, descrizioni dei conti, note e altri contenuti inseriti non sono inclusi intenzionalmente.

Quando Crashlytics è autorizzato, Google può ricevere rapporti su arresti anomali ed errori non fatali, tracce tecniche di esecuzione, identificatori di installazione e informazioni su app, sistema e dispositivo per diagnosticare problemi di stabilità. La diagnostica personalizzata impiega soltanto codici tecnici predefiniti. PIN, saldi, testi delle note, audio e contenuti di documenti non vengono aggiunti intenzionalmente ai rapporti.

Quando Performance Monitoring è autorizzato, Google può ricevere tempi di avvio, rendering e operazioni monitorate, metriche di prestazione e rete (come durata delle richieste e indirizzi dei servizi, senza parametri URL o contenuto delle richieste), oltre a dati tecnici del dispositivo, versione dell’app, identificatori di installazione e posizione approssimativa. Le misurazioni personalizzate utilizzano nomi tecnici fissi, senza contenuti finanziari o personali.

Rifiutare o revocare uno dei consensi non impedisce l’uso delle funzioni finanziarie, delle note, delle attività, dei backup locali o di Pro. La revoca interrompe la raccolta futura del relativo servizio, ma non elimina automaticamente i dati già ricevuti da Google. Componenti dell’infrastruttura Firebase, come Firebase Installations, possono utilizzare identificatori tecnici per funzionare; disattivare gli eventi non comporta necessariamente l’arresto di ogni trattamento tecnico dei SDK. Google può trattare dati secondo le proprie regole di conservazione e trasferimento internazionale. Per informazioni consultare le informative sulla privacy di Google e Firebase; per i dati controllati dallo sviluppatore usare il recapito presente in questa pagina.

[Firebase: Privacy and Security](https://firebase.google.com/support/privacy) · [Google Privacy Policy](https://policies.google.com/privacy).

## 7. Acquisti Pro e prevenzione delle frodi

Google Play gestisce il pagamento del prodotto Pro permanente. L’app non riceve il numero completo della carta. Per verificare o ripristinare l’accesso, invia tramite HTTPS a un server di verifica licenze su Google Cloud l’identificativo del prodotto, il token di acquisto Google Play, un identificativo casuale della richiesta e un token temporaneo Play Integrity.

Il server verifica titolarità, stato e conferma dell’acquisto mediante Google Play Developer API. Non riceve PIN, movimenti finanziari, note personali o registrazioni. Google Play, Play Integrity e Google Cloud possono trattare autonomamente segnali tecnici, indirizzi IP e log di accesso per operatività e sicurezza, secondo le rispettive norme di conservazione e trasferimento internazionale.

La licenza può essere verificata di nuovo dopo un cambio di dispositivo, un rimborso o un ripristino. Play Integrity può limitare gli acquisti su dispositivi non certificati o non conformi ai requisiti di sicurezza.

## 8. Notifiche e permessi

Con il tuo consenso l’app programma promemoria locali che possono mostrare titoli e date di bollette, note o attività nelle notifiche del dispositivo. A seconda delle impostazioni, alcuni contenuti possono comparire sulla schermata di blocco. Puoi disattivarli nell’app o in Android. La puntualità dipende da permessi e limitazioni della batteria.

I permessi di fotocamera, microfono, notifiche, biometria e selezione dei file vengono richiesti al momento dell’utilizzo. Se abiliti i backup automatici, autorizzi l’accesso persistente soltanto alla cartella locale scelta; puoi revocarlo nelle impostazioni Android o disattivando la funzione.

La schermata Permessi e consensi spiega e gestisce singolarmente fotocamera, microfono, notifiche, sveglie esatte, biometria, selezione di foto e file, preferenze pubblicitarie e i tre servizi Firebase. Non è presente alcun pulsante «Consenti tutto». Dove la gestione spetta ad Android, l’app mostra la richiesta del sistema oppure apre le impostazioni del dispositivo; la selezione di file o cartelle viene richiesta solo quando necessaria. Alcune funzioni possono non essere disponibili senza i relativi permessi, ma le funzioni finanziarie principali restano utilizzabili.

## 9. Tassi di cambio e servizi esterni

Una scheda opzionale nella schermata iniziale consulta tassi di cambio indicativi tramite l’API Frankfurter. Vengono inviati solo i codici valuta necessari, non saldi, importi delle operazioni o note. Il fornitore può ricevere dati tecnici di connessione, come l’indirizzo IP.

I link aperti volontariamente (YouTube, informativa, store, assistenza) e gli aggiornamenti Google Play sono soggetti alle politiche dei rispettivi servizi. I principali fornitori esterni sono Google (Play, Billing, Play Integrity, AdMob/UMP, Google Cloud) e Frankfurter, secondo le funzioni usate. Consulta anche l’Informativa sulla privacy di Google.

[Google Privacy Policy](https://policies.google.com/privacy?hl=it)

## 10. Conservazione e cancellazione

I dati locali si conservano fino a cancellazione, pulizia dati o disinstallazione. Elimina categorie e profili nelle impostazioni; esportazioni e copie ricevute su altri dispositivi vanno cancellate separatamente. Il titolare non gestisce account online o server centrale di sincronizzazione e non può leggere, recuperare o eliminare a distanza i database locali. La conservazione tecnica esterna dipende dai fornitori e obblighi legali. Usa il contatto privacy per i diritti applicabili (accesso, rettifica, cancellazione ecc., inclusi GDPR e LGPD). Non inviare PIN o dati finanziari all’assistenza. I siti ufficiali sono ospitati su GitHub Pages, che può trattare dati tecnici di accesso come l’indirizzo IP. Video e link esterni, inclusi YouTube e store, seguono le informative dei fornitori.

## 11. Bambini e adolescenti

L’app non è rivolta specificamente ai bambini. Deve essere utilizzata secondo la classificazione per età indicata su Google Play, con supervisione dei genitori quando appropriato. Non fornisce servizi finanziari regolamentati.

## 12. Diritti, modifiche e contatti

Puoi accedere ai dati locali, modificarli ed eliminarli nell’app. In base alla legge applicabile, inclusa la LGPD brasiliana e il GDPR europeo/britannico, puoi esercitare i diritti relativi a eventuali dati personali trattati dallo sviluppatore. Per il consenso pubblicitario usa anche le preferenze nell’app e gli strumenti del fornitore. L’assistenza non può recuperare dati locali cifrati senza accesso al dispositivo.

Questa informativa può essere aggiornata a seguito di modifiche a funzioni, fornitori o obblighi di legge. La data indicata rappresenta l’ultima revisione.

## 13. Titolare e contatti

Sviluppatore e referente per la privacy: Anselmo Eller — moneyproapp@gmail.com.

[moneyproapp@gmail.com](mailto:moneyproapp@gmail.com)

## Comunicazioni ufficiali facoltative — Firebase Cloud Messaging

Nelle versioni Android compatibili, Serenità Finanziaria può inviare avvisi generali su aggiornamenti, manutenzione e novità tramite Google Firebase Cloud Messaging (FCM). La funzione è disattivata per impostazione predefinita e richiede la tua scelta esplicita nel Centro notifiche e la relativa autorizzazione Android.

Con il consenso, Firebase può trattare un token tecnico di registrazione e identificatori dell’installazione, l’argomento relativo alla lingua scelta nell’app, l’indirizzo IP e dati tecnici del dispositivo e della consegna. Servono per distribuire gli avvisi. Saldi, spese, PIN, contenuti delle note, registrazioni e backup non vengono inclusi nei messaggi FCM. Lo sviluppatore non gestisce un proprio archivio di token degli utenti.

La lingua dei messaggi segue quella selezionata nell’app, che può differire dalla lingua di Android. Quando cambi lingua, l’app tenta di annullare l’iscrizione precedente prima di attivare quella nuova. Senza connessione, modifiche e disiscrizioni possono restare in sospeso fino al ritorno della rete. La consegna non è garantita e le notifiche possono apparire nella schermata di blocco in base alle impostazioni del telefono.

Puoi disattivare gli avvisi in qualsiasi momento dal Centro notifiche. La scelta è distinta dai promemoria locali, dalle autorizzazioni Analytics, Crashlytics e Performance Monitoring e dalle preferenze pubblicitarie. Google tratta i dati tecnici secondo le proprie informative. Non serve acquistare Pro.

[Firebase Privacy and Security](https://firebase.google.com/support/privacy) · [Google Privacy Policy](https://policies.google.com/privacy)

[Informativa sulla privacy](https://anselmoeller.github.io/mymoney-privacidade/it/) · [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)

## Scarica Paz Financeira dagli store ufficiali

- [Android — Google Play](https://play.google.com/store/apps/details?id=com.anspro.mymoney.app)
- [Windows — Microsoft Store](https://apps.microsoft.com/detail/9N6FN4RZTFW4)

## 3.0.0 · Informativa sulla privacy

Versione di riferimento 3.0.0. Verifica la versione disponibile in ogni store.

Su Android, la dettatura delle note in tempo reale usa il servizio vocale del sistema, che può elaborare la voce online secondo il fornitore e le impostazioni. Nella versione 3.0.0, la registrazione rapida privilegia il riconoscimento locale; se non disponibile, puoi scegliere esplicitamente il servizio del sistema dopo un avviso sul possibile trattamento online. La trascrizione dei file registrati compatibili resta locale. Su Windows il riconoscimento integrato usa un motore locale compatibile. La disponibilità dipende da microfono, permessi, lingua e modelli installati. Il trasferimento delle registrazioni in rete locale è separato e facoltativo, solo se abilitato. I backup compatibili possono conservare preferenze e progressi di esplorazione; non trasferiscono PIN, licenza o credenziali di sincronizzazione.
