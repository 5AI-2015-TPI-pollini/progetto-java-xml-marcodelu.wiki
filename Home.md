# DeluWeather (BETA)
## Configurazione File
DeluWeather usa due file di configurazione, uno per salvare le impostazioni del Proxy (se necessario) e uno per salvare la chiave privata necessaria per ottenere l'accesso alle Api di OpenWeather

## Recupero Dati
Il programma utilizza le richieste http per ottenere i dati, utilizza le api del sito web "Google Maps" per ottenere le coordinate partendo dall'indirizzo fornito dall'utente mentre per le informazioni meteo utilizza "OpenWeather". I dati sono scaricati in formato XLM e vengono interpretati dalla macchina utilizzando XPath.

## Interfaccia Utente
Il programma è dotato sia di una interfaccia grafica che di una interfaccia per linea di comando.
L'interfaccia grafica utilizza JavaFX ed è stata sviluppata attraverso l'applicativo "SceneBuilder" rilasciato da [Gluon](http://gluonhq.com/open-source/scene-builder/).