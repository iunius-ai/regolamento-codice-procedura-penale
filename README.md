---
tipo: "Decreto"
numero: "334"
data: "1989-09-30"
titolo: "Regolamento per l'esecuzione del codice di procedura penale."
urn: "urn:nir:ministero.grazia.e.giustizia:decreto:1989-09-30;334"
codice_redazionale: "089G0411"
citazione: "D. 30 settembre 1989, n. 334"
slug: "d-1989-09-30-334"
alias: "regolamento-codice-procedura-penale"
pubblicazione_gazzetta: "1989-10-05"
prima_versione: "1989-10-24"
fonte: "Normattiva open data, Istituto Poligrafico e Zecca dello Stato"
licenza: "CC BY 4.0"
---

# Regolamento per l'esecuzione del codice di procedura penale (D. 30 settembre 1989, n. 334)

La storia del testo di questa norma come la pubblica Normattiva: **un commit per ogni versione** del testo coordinato, nell'ordine in cui le versioni sono entrate in vigore. Dopo il commit di una versione i file sono il testo in vigore dal giorno di quella versione.

> Testo coordinato non ufficiale: fa fede la Gazzetta Ufficiale.

## Da dove viene

- **Fonte:** Normattiva open data (API dell'Istituto Poligrafico e Zecca dello Stato), collezione «Codici» in multivigenza, licenza CC BY 4.0. Le parole sono quelle di Normattiva, senza i suoi segni redazionali (vedi sotto, «Solo il testo della legge»).
- **Costruito da** iunius (`iunius-laws git-codes`) dai file del suo corpus normativo, deterministicamente: gli stessi testi danno gli stessi commit. Una nuova versione di Normattiva diventa un commit in più in cima; se Normattiva corregge o ridata una versione già pubblicata, la storia da quella versione in poi si riscrive.
- **La norma su Normattiva:** https://www.normattiva.it/uri-res/N2Ls?urn:nir:ministero.grazia.e.giustizia:decreto:1989-09-30;334

## Come è fatto

- Un file di testo (UTF-8, a capo LF) per ogni articolo o allegato in vigore con la versione, una riga per comma come la scrive la fonte. Il percorso dipende solo dall'unità e non cambia mai: `articoli/0000-0099/art-0001.txt` è sempre lo stesso articolo. Un'unità che esce da una versione è un file tolto; un articolo abrogato che la fonte continua a stampare («ARTICOLO ABROGATO DALLA …») resta, con quel testo.
- Gli articoli stanno in cartelle per centinaia (`0600-0699`), con il numero a quattro cifre perché i file si ordinino come i numeri: sotto il nome che l'allegato dà al codice quando Normattiva pubblica il codice come allegato dell'atto che lo approva (nel codice penale `codice-penale/0600-0699/art-0640.txt`), sotto `articoli` quando sono articoli dell'atto; le tabelle e gli altri allegati sotto `allegati`. Un articolo dell'atto comincia con «Art. <numero>» e la rubrica fra parentesi; un articolo molto lungo (diviso per comma nei file di iunius) è una cartella con `intestazione.txt` e un file per comma, e le righe che la fonte non lega a un comma stanno in `senza-id.txt`.
- `indice.tsv` elenca i file della versione con l'unità di Normattiva (l'identificativo con cui iunius e Normattiva la nominano) e il link a Normattiva.
- **Solo il testo della legge.** Le note di Normattiva («AGGIORNAMENTO (n)», le note sulle sentenze della Corte costituzionale, le deroghe) e le note redazionali della Gazzetta non ci sono: si leggono sulla pagina dell'articolo su iunius e su Normattiva. I file sono le parole di Normattiva **senza i suoi segni redazionali**: i rinvii («(42)», «((1a))») alle note che l'articolo ha in questo testo o in uno precedente, la rubrica senza le parentesi e i punti che la fonte le mette o le toglie, e il doppio tondo «(( ))» con cui Normattiva segna le parole inserite da un atto (le parole restano, i segni no: «((ARTICOLO ABROGATO DALLA L. …))» diventa «ARTICOLO ABROGATO DALLA L. …»). Gli spazi sono uniformati (uno solo, nessuno prima di «,» «.» «;» «:» «)» né dopo «(») e gli apostrofi tipografici sono «'». Maiuscole, accenti, punteggiatura, righe e numeri dei commi restano come nella fonte. Segni e note si leggono sulla pagina dell'articolo su iunius e su Normattiva. Così un commit tocca un articolo quando ne cambia una parola, e quasi mai altrimenti: restano uno spazio accanto a un segno che la fonte aggiunge o toglie («usurari.Sono» / «usurari. Sono») e un rinvio a nota che compare prima della sua nota.

## I commit

- **Autore e committente sono sempre «Normattiva (testo coordinato)».** Una versione non ha un autore: nasce da tutti gli atti che entrano in vigore quel giorno, o dall'effetto differito di un atto già nominato.
- **Il messaggio** dice il giorno, il numero della versione (`V<n>` di Normattiva) e gli atti che la versione nomina per la prima volta, con il loro URN. **Quale atto abbia cambiato quale articolo Normattiva non lo dice, e questo repository nemmeno.** In fondo, le righe `Vigente-dal:`, `Versione:`, `Fonte:`, `Avvertenza:`.
- Una versione che non cambia alcuna parola del testo (solo note, per esempio) è un commit **vuoto**, con lo stesso albero del precedente: così i commit sono esattamente le versioni.
- Due versioni nello stesso giorno restano due commit, in ordine di numero.
- **Date.** La data del commit è la mezzanotte UTC del giorno di vigenza. Per i giorni prima del 1970 è 1970-01-01: git (2.39, con cui il repository è costruito) non scrive né mostra date anteriori. Per quei commit `git log --since/--until` e le viste ordinate per data non valgono: il giorno vero è nella riga `Vigente-dal:` e nel tag.
- **Versioni future.** Normattiva pubblica anche versioni che entreranno in vigore dopo: il loro commit ha una data futura. `main` è l'ultima versione pubblicata, non necessariamente il testo in vigore oggi: per quello si usa il tag del giorno o `git log --until`.
- **Tag.** `vigente/<giorno>` è la versione in vigore quel giorno, una per ogni giorno di vigenza; se due versioni hanno lo stesso giorno il tag è sull'ultima, e ciascuna ha anche `vigente/<giorno>-V<n>`.

## Come si legge

```sh
git log --oneline                          # le versioni, dalla più recente
git log --follow --format='%h %s' -- articoli/0000-0099/art-0001.txt    # i testi di un articolo
git log -p --word-diff -- articoli/0000-0099/art-0001.txt               # che cosa è cambiato, parola per parola
git checkout vigente/1989-10-24          # il codice com'era il primo giorno
git blame articoli/0000-0099/art-0001.txt                               # da quale versione viene ogni riga
git log --format='%(trailers:key=Vigente-dal,valueonly)%x09%s'   # il giorno vero di ogni commit
```

## Che cosa non c'è

- L'attribuzione di una modifica a un atto: il repository dice solo quali atti una versione nomina per la prima volta.
- Le note di Normattiva e della Gazzetta, e il testo pubblicato in Gazzetta: questo è il testo coordinato, non ufficiale.
- La data da cui una norma «si applica» a un caso: le date sono di vigenza, come le dà Normattiva.

## Come citare

> Regolamento per l'esecuzione del codice di procedura penale, D. 30 settembre 1989, n. 334, testo coordinato da Normattiva vigente al <giorno>, dal repository git di iunius (commit <hash>). Fonte: Normattiva, Istituto Poligrafico e Zecca dello Stato, CC BY 4.0. Testo non ufficiale: fa fede la Gazzetta Ufficiale.

Un atto citato con il suo URN si apre su `https://www.normattiva.it/uri-res/N2Ls?<urn>`; su iunius un articolo si trova con il suo identificativo (`art_1`, colonna `unita` di `indice.tsv`) nella pagina della norma `d-1989-09-30-334`.

## Licenza

Vedi `LICENSE`: testi di Normattiva open data (IPZS) in CC BY 4.0; struttura e messaggi dei commit di iunius, CC BY 4.0.
