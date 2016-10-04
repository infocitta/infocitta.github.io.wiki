Infocittà è nato dall'idea di avere sempre a portata di mano l'orario delle visite della mia dottoressa.
Sembra una cosa banale, ma quanti di voi hanno la foto con l'orario delle visite e poi quando serve, fanno fatica a ritrovarla. :-)

Quindi sono partito a creare un piccolo database per poter salvare questi dati. Ma dovevo avere la possibilità di poter aggiungere più numeri di telefono, più indirizzi, gli orari di apertura. Morale della favola mi son ritrovato con una decina di tabelle da gestire.

Poi il problema è stato il recupero dei dati.
Non c'è un opendata sui medici ma un motore di ricerca su [ATS - Brianza Trova Medico o Pediatra](http://www.aslmonzabrianza.it/ita/Default.aspx?MOD=MEDFND&SEZ=2&PAG=181). Quindi ho dovuto crearmi degli strumenti per recuperare questi dati.

Per aggiungere ancora qualcosa stavolta ho usato Opendata Lombardia per il recupero di asili nido, materne.

In ultimo un piccolo modulo per poter aggiungere o modificare i dati inseriti.

Cosi ho presentato sul gruppo Facebook della mia città, il mio lavoretto.

Tutto girava su un server di Aruba in **ASP.NET** e **SQL Server**.

L'idea di base era poter coinvolgere le persone ad inserire altri dati su Infocittà per renderlo più completo, ma questa cosa poi si è spenta non avendo una spinta da parte di qualche organizzazione esterna.

Grazie al questo progetto sono stato contattato dal gruppo che in questo momento era agli inizio per la creazione dell'open data per il Comune di Desio, nelle persone di Maurizio De Magnis e Marieva Favoino.

Ho seguito Maurizio su uno dei suoi corsi e su come poter usare GitHub per la pubblicazioni di dati e di siti web.

Ora approfondendo la conoscenza di **GitHub**, files **JSON**, Javascript e **AngularJS** il sito di Infocittà è interamente sulla piattaforma opensource con gli archivi in piccoli file Json chiamate entità. Con una struttura interna che permette di serializzare qualsiasi informazione.

Ogni entità più essere associata a più città e più categorie. Contenere numeri telefonici, email , siti, più indirizzi, calendario con eventi con date fisse o ricorrenti per settimana completi di ora di inizio e fine.

Il tutto adesso è stato trasformato in un unico json utilizzato ad un altro strumento per gestire un bot Telegram
