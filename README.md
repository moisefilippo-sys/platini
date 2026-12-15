# Platini

App per cacciatori di trofei PlayStation: la collezione dei tuoi platini con le icone dei giochi, i trofei divisi in platino, oro, argento e bronzo, le guide e i giochi oltre il 50%.

Ognuno che apre il sito ha la sua pagina: i dati restano nel browser di chi li mette e non li vede nessun altro.

## Cosa c'è nella cartella

- `index.html`: tutta l'app, in un solo file.
- `covers/`: le icone dei giochi, una per gioco, in formato WebP.
- `README.md`: questo file.

## Come metterla online con GitHub Pages

1. Vai su [github.com](https://github.com) e accedi.
2. In alto a destra premi **+** e poi **New repository**.
3. Come nome scrivi `platini`, lascia **Public** e premi **Create repository**.
4. Nella pagina del repository premi **uploading an existing file**.
5. Trascina dentro **il contenuto** della cartella (il file `index.html`, il file `README.md` e la cartella `covers`), non la cartella `platini-sito` intera.
6. In fondo premi **Commit changes**.
7. Vai in **Settings** → **Pages**.
8. Sotto **Branch** scegli `main` e la cartella `/ (root)`, poi premi **Save**.
9. Dopo uno o due minuti il sito è online a questo indirizzo:
   `https://IL-TUO-NOME-GITHUB.github.io/platini/`

Per aggiornare il sito in futuro, carica di nuovo i file che cambiano con **Add file** → **Upload files**.

## Cosa funziona sul sito

- **Account PSN**: si collega incollando il proprio profilo PSNProfiles.
- **Platini**: la lista dei platini, con i trofei divisi per tipo.
- **Giochi oltre il 50%**: i giochi senza platino in cui hai già almeno metà dei trofei.
- **Icone**: quelle nella cartella `covers` si vedono per tutti. Ognuno può aggiungerne altre dall'app, ma restano nel suo browser.
- **Foto profilo**: si mette copiando l'immagine da PSNProfiles e incollandola.
- **Trofei spuntati**: ognuno segna i trofei delle sue guide.
- **Importare le guide**: copi la guida da PSNProfiles e la incolli nell'app. L'app la prepara da sola, gratis e senza chiavi: trofei con il loro grado, missabili, fasi, consigli e cosa fare prima.
- **Traduzione in italiano**: la fa il traduttore già dentro il browser, quindi serve **Google Chrome** o **Microsoft Edge** aggiornati, sul computer o su Android. La prima volta il browser scarica il traduttore (qualche minuto), poi va subito. I nomi dei trofei restano in inglese.

## Cosa non funziona sul sito

- **Traduzione su iPhone, Safari e Firefox**: questi browser non hanno il traduttore. La guida si salva lo stesso, ma i consigli restano in inglese. Se poi la reimporti da Chrome o Edge si traduce.
- **Ricerca web della guida**: cercare la guida scrivendo solo il nome del gioco funziona solo dentro Claude. Sul sito si usa sempre copia e incolla.
- **Riassunto fatto da Claude**: sul sito la guida è tradotta frase per frase, non riassunta. Cosa fare prima lo decide l'app con regole fisse (missabili, trofei online, trofei che si buggano, fasi in ordine), quindi è meno ragionato di quello di Claude.
- **Dati su più dispositivi**: i dati restano nel browser in cui li metti. Su un altro telefono o computer si riparte da zero, e se cancelli i dati del browser si perdono.
- **I dati della versione su Claude**: i platini, le guide e il profilo salvati su Claude non passano al sito. Sul sito basta ricollegare l'account PSN.

## Aggiungere un'icona per tutti

1. Metti l'immagine nella cartella `covers`, in formato `.webp`.
2. Dalle il nome del gioco in minuscolo, senza accenti e con i trattini al posto di spazi e simboli. Per esempio `God of War Ragnarök` diventa `god-of-war-ragnarok.webp` e `Marvel's Spider-Man 2` diventa `marvel-s-spider-man-2.webp`.
3. In `index.html` cerca `SITE_COVERS` e aggiungi lo stesso nome, senza `.webp`, alla lista.

Le icone dei giochi appartengono ai rispettivi editori.
