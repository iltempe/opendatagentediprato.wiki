Vuoi creare un portale opendata come questo? E' semplice! Puoi fare tutto online. Ricordati sempre però che il portale sarà uno strumento per divulgare i dati, ma sono i dati la cosa che ti serve, e soprattutto i processi per rilasciare dati utili da riusare per il tuo territorio. Non dimenticarti di [segnalarmi](mailto:pratosmart@gmail.com) il tuo portale per finire sulla mappa dei portali JKAN italiani!

Questo portale è stato creato a partire dal framework JKAN e registrandoti su Github puoi farne uno anche tu. 

Ti consiglio di riusare il codice di questo progetto che si basa su [JKAN](https://jkan.io/#get-started), ma è stato già tradotto in lingua italiana e adattato agli scopi. 

# Creare il Portale:

* Iscriviti a [Github](https://github.com/)
* Crea un repository e chiamalo come vuoi. Sarebbe auspicabile che il nome fosse "OpendataGentedi+NomedeltuoComune"
* Effettua un fork di [questo repository](https://github.com/iltempe/opendatagentediprato) nel tuo repository.
* Apri il file _config.yml ed imposta alcuni parametri. Puoi usare direttamente il pulsante edit su Github. 
* Imposta almeno il titolo del tuo sito e la descrizione, quindi fai click su "Commit changes" in basso.
* Puoi quindi accedere al tuo portale con il link your_github_username.github.io/nomerepository
* A questo punto puoi aggiungere o editare gli archivi dei dati direttamente nella cartella _dataset. In alternativa puoi editare i dati dal portale tramite la schermata di Edit, ma per fare questo devi aver creato una Procedura di Login del portale in modo che sia possibile autenticarsi. 

# Creare la Procedura di Login

* Recati sulla pagina di setup del portale che hai creato. La trovi all'indirizzo https://github.com/user/opendatagentedi.../setup
* [Registra una tua applicazione](https://github.com/settings/applications/new) con GitHub. Imposta Callback URL nel URL del tuo portale JKAN (esempio. http://<your_github_username>.github.io/portale. Cliccando su Register, ti sarà fornito un codice Client ID e un Client Secret. Inserisci il Client ID nella relativa casella.
* Per effettuare una procedura di login con Github, fai il setup dell'applicazione [Gatekeeper](https://github.com/prose/gatekeeper), tool open-source per autenticazione. La piattaforma [Heroku](http://heroku.com/) fornisce la possibilità di fare hosting libero per questo, ti basta fare click sul pulsante che trovi nella pagina di setup per iniziare a fare il setup di Gatekeeper su Heroku.
* Fornisci un nome all’applicazione creata su Heroku in App Name, e configura solo il settaggi di tale applicazione su HEROKU identificati come **Client ID** e **Client Secret** usando i codici della applicazione Github creata in precedenza. Inserisci il nome dell'applicazione Heroku creata nella box relativa della pagina di setup.
* Fai un login con GitHub per salvare i settaggi con l'apposito pulsante nella pagina di setup.
* Salva questa configurazione nel tuo file _config.yml con l'apposito pulsante nella pagina di setup.








