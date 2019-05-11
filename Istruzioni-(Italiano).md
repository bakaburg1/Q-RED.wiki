Il primo step è installare R (https://cloud.r-project.org/) e RStudio (https://www.rstudio.com/products/rstudio/download/).


Il secondo step è inserire le informazioni riguardanti i tuoi report nel file excel "Report_data.xlsx", presente nella cartella. Ogni riga rappresenta un report. Vanno riempiti:
  - Il mese e l'anno del report;
  - Il tipo di report;
  - L'ambiente di oggetto del report;
  - Il codice univoco identificativo del reporto. Meglio se tale codice è veramente presente sul report originale per facilitarne il ritrovamento.

Vi sono poi 3 colonne di appunti al report:
  - Note e remind riguardo ai report, per esempio cose che è necessario verificare;
  - Problemi nella stesura del report, come date sbagliate o riferimenti normativi non corretti;
  - Non conformità riportate nel report;

Ad ogni modo non è obbligatorio utilizzare queste tre colonne per questo tipo di appunti, la app ti permette di modificare queste voci (in basso ci sono più info a riguardo). Tenete però in mente che ogni colonna è associata ad un colore nel report, e quello non si può cambiare (per ora).  
Nella cartella al momento sono presenti due tipi di file Report_data, con dei dati di esempio ed in due lingue. Per attivare il file dovete togliere il suffisso _it o _en dal file della lingua che volete utilizzare. 

Infine dovete attivare il file "Labels.xlsx" sempre eliminando il suffisso dal file della lingua che vi interessa. Questo file inoltre, se volete, vi permette di customizzare tutti i testi della app, in modo da customizzarla per le vostre esigenze.  
Notate che le prime 8 righe sono definite "Etichette di colonna"; questo vuol dire che devono essere concordanti con i nomi delle colonne del file Report_data, altrimenti la app non funzionerà. Per esempio se invece di "Note" volete usare come appunti "Pagato", dovete cambiare il nome della colonna relativa nel file Report_Data e il nome nella riga giusta nel file Labels.
IMPORTANTE: NON MODIFICARE MAI LA PRIMA COLONNA O L'APP SMETTERA' DI FUNZIONARE.

Adesso potete far partire la app aprendo Q-RED. Attenzione, la prima apertura sarà particolamente lenta verranno installi tutti i pacchetti R necessari (ovviamente serve essere connessi ad internet).

Quindi riassumendo: 
1. Scaricate R e RStudio.
2. Scegliete la vostra lingua e attivate i file Report_Data e Labels, rimuovendo la parte finale dei loro nomi.
3. Aggiungete le informazioni sui vostri report in Report_Data.
4. Personalizzate la app modificando il file Labels (tenendo a mente che se modificate le Etichette di colonna dovete anche modificare le relative colonne in Report_Data.
5. Fate partire la app aprendo QRed.

Per chiudere la app dovete chiudere RStudio, non basterà chiudere la finestra nel browser!