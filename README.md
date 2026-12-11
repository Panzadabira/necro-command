# Necro Command

Gestore di non morti per D&D 5e, pensato per telefono e tablet. Serve a chi gioca un negromante e deve tenere sotto controllo una squadra di scheletri, zombi e altri non morti, singoli o in orda.

È un'unica pagina (`index.html`), senza dipendenze e senza server: funziona anche aprendola da file.

## Cosa fa

- **Orda:** i non morti dello stesso gruppo hanno una scheda unica. "Tira danni di tutti" tira i danni di ogni membro e li somma. Toccando un numero lo escludi dal totale (colpo mancato).
- **Singoli:** scheda con PF, attacchi e danni tirabili.
- **Tiri salvezza:** gli attacchi che ne richiedono uno li mostrano in evidenza (per esempio la paralisi degli artigli del ghoul).
- **Servitori non morti:** inserisci il livello da mago e l'app aggiunge PF massimi e bonus ai danni ai non morti che crei.
- **Turni:** round, "Fatto" per ogni unità o orda, registro di tutto ciò che succede.
- **Annulla**, esporta e importa per fare un backup dei dati.

L'app non tira per colpire e non confronta la CA: quello si fa al tavolo con i dadi veri.

## Come si usa

Apri `index.html` in un browser. Se pubblichi il repo con GitHub Pages (Settings → Pages → Deploy from a branch → `main`, cartella `/`), avrai un link da aprire da telefono o tablet.

I dati si salvano nel browser del dispositivo (`localStorage`). Per spostarli su un altro dispositivo usa Esporta e Importa in ⚙.

## Dati di gioco

Le statistiche dei non morti sono ricostruite dal System Reference Document 5.1 e possono contenere errori: controllale sul tuo manuale e correggile con ✎ Modifica.

Questa opera include materiale dal System Reference Document 5.1 di Wizards of the Coast LLC, disponibile su https://dnd.wizards.com/resources/systems-reference-document, ed è concesso in licenza [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/legalcode).

Non è un prodotto ufficiale e non è affiliato a Wizards of the Coast o a D&D Beyond.
