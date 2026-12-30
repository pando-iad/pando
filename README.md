# Sito Pandò

## Immagini da esportare da Figma (cartella assets/)
pane.png, focaccia.png, guanti.png, tarocco.png (disegno originale, il ritaglio è nel CSS)

## Pubblicazione
1. Con l'account GitHub di chi gestirà il sito, crea un repository pubblico (es. pando).
2. Carica tutti i file di questa cartella, mantenendo la struttura.
3. Settings > Pages > Deploy from a branch > main, cartella root.

## Listino prezzi (/menu/)
Link da mettere su Instagram: https://UTENTE.github.io/pando/menu/
La pagina ha il tag noindex e non è collegata dal sito, ma chiunque abbia il link può aprirla.
Prezzi, prodotti, indirizzo e orari si modificano dal CMS.

## Catalogo (/catalogo/)
Collegato dal bottone in home. Usa i prodotti del CMS, senza prezzi.
La cartella _backup-30dic è una copia locale: non caricarla su GitHub.

## Accesso al CMS (/admin/)
1. GitHub > Settings > Developer settings > Fine-grained tokens > Generate new token.
2. Repository access: solo il repository del sito. Permissions: Contents, Read and write.
3. Apri https://UTENTE.github.io/pando/admin/ e inserisci utente, repository e token.

Il token resta salvato nel browser: usare solo dispositivi personali. Quando scade va rigenerato.
