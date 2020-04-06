Il dipartimento di psicologia si avvale di Qualtrix per la messa a punto e l’erogazione di
questionari.
L’obiettivo dello stage è la realizzazione di un’app che possa usare l’utente finale che deve
rispondere al questionario. La app deve essere in grado di:
- erogare il questionario embeddandolo all’interno di una Webview
- raccogliere informazioni su chi compila il questionario (profilazione). Ad esempio, età,
hobby, e così via
- visualizzare istruzioni attraverso la visualizzazione di file pdf, note txt, video, audio
- raccogliere eventuali upload che l’utente deve inviare
La app deve essere configurabile in modo tale che le informazioni da raccogliere siano
facilmente adattabili a seconda di chi deve compilare il questionario e sul tipo di
questionario che deve essere erogato. Ad esempio, devo poter profilare chiedendo dolo
età e abitudini, oppure mi serve sapere che tipo di lavoro svolge la persona e da quanto
tempo. Anche le istruzioni chiaramente sono diverse a seconda del questionario. E così via.
La app appena descritta prevede l’esistenza di un back-end che da una parte “recuperi”
le informazioni sulla compilazione del questionario (profilazione) e le salvi. Dall’altra parte il
back-end deve poter mettere a disposizione meccanismi che permettano la
configurazione ‘ad hoc’ dell’app a seconda del tipo di questionario da somministrare (tipo
di profilazione, link al questionario, istruzioni da inviare ed eventuale upload atteso) e la
distribuzione di questa configurazione alla app così che la app possa in automatico
configurarsi per erogare lo specifico questionario.
Il back-end dovrà avere un front end che permetta all’operatore di specificare le
configurazioni specifiche per questionario da erogare.
