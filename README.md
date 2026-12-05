# Parole nascoste · Meccanica delle terre

*Parole nascoste* è un gioco didattico a indizi annidati, creato dal prof. Michele Calvello (Università degli Studi di Salerno), sugli argomenti di meccanica delle terre, ispirato a *Cheat Sheet* di TED Games.

Pagina del gioco: https://michelecalvello.github.io/meccanicadelleterre/parolenascoste.html

Visualizzazioni interattive sulla consolidazione monodimensionale: https://michelecalvello.github.io/meccanicadelleterre/consolidazione1d.html

Simulatori delle prove di laboratorio:

- Prova edometrica: https://michelecalvello.github.io/meccanicadelleterre/prova-edometrica.html
- Prova di taglio diretto: https://michelecalvello.github.io/meccanicadelleterre/prova-taglio-diretto.html
- Prove triassiali: https://michelecalvello.github.io/meccanicadelleterre/prove-triassiali.html

## Contenuto del repository

| Percorso | Descrizione |
|---|---|
| `parolenascoste.html` | Il gioco: una sola pagina HTML, senza dipendenze da installare |
| `cheatsheet.html` | Vecchio indirizzo del gioco: rimanda a `parolenascoste.html` |
| `consolidazione1d.html` | Consolidazione monodimensionale di Terzaghi: isocrone, flusso, deformazioni e cedimenti; c<sub>v</sub> dalla prova edometrica (Casagrande e Taylor); carico graduale e terreno stratificato alle differenze finite |
| `prova-edometrica.html` | Simulatore della prova edometrica: curve di consolidazione (Casagrande e Taylor), curva di compressibilità e–log σ'<sub>v</sub>, isocrone, modulo edometrico |
| `prova-taglio-diretto.html` | Simulatore della prova di taglio diretto: curve τ–δ<sub>h</sub> e dilatanza, inviluppo di Mohr-Coulomb, stima di Δu e cerchi di Mohr |
| `prove-triassiali.html` | Simulatore delle prove triassiali (CD, CU, UU) con modelli Cam Clay (MCC e OCC): percorsi di sforzo p'–q, piano e–ln p', q–ε<sub>a</sub> e ε<sub>v</sub>–ε<sub>a</sub> |
| `indagini/modello-indagine.docx` | Modello Word vuoto per scrivere una nuova indagine, con le istruzioni |
| `indagini/*.docx` | Le 18 indagini del gioco, un documento Word per indagine, intitolate `Categoria Ix - Cognome (mm.aaaa)` (Ix = I1, I2, …; mm.aaaa = mese e anno) |

## Categorie

Le indagini sono raccolte in sei categorie, indicate nel titolo di ciascuna:

1. Identificazione e classificazione
2. Tensioni e deformazioni
3. Filtrazione e consolidazione
4. Comportamento meccanico
5. Prove di laboratorio
6. Di tutto un po'

Le categorie ancora senza indagini compaiono nella pagina come "in preparazione".
Le indagini delle categorie 1–5 si basano soprattutto su Berardi R., *Fondamenti di geotecnica*, Città Studi Edizioni (cap. 1–2; cap. 3; cap. 4 e § 5.1–5.2; § 6.1–6.3; § 9.1–9.5), con alcune domande di cultura ingegneristica tratte da altre fonti, citate in ogni domanda.

## Regole del gioco

- Si parte da 100 punti.
- La domanda principale ha 3 parole-indizio e 9 parole oscurate.
- Ogni indizio apre una domanda di strato 1, con 2 indizi che portano a domande di strato 2 (10 domande in tutto).
- Negli strati 1 e 2: risposta errata −2 punti; "Rivela" −5 punti e nessun bonus; risposta esatta +1 bonus.
- Un bonus svela una parola oscurata della domanda principale, al costo di 1 punto.
- A fine partita si possono rivedere tutte le 10 domande con le risposte, le note e le fonti.
- Domanda principale: 3 tentativi; i primi due errori costano 5 punti ciascuno, il terzo chiude l'indagine con 0 punti.
- Un'indagine è in corso dal primo indizio aperto, dalla prima risposta o dal primo bonus: finché non è risolta o persa le altre indagini restano nascoste; per cambiarla bisogna abbandonarla (i suoi progressi si perdono).

## Scaricare o aggiungere un'indagine

Nella pagina del gioco, il pannello **Scarica o aggiungi indagini**, in fondo alla schermata iniziale, permette di:

- scaricare il modello vuoto e il documento Word (.docx) di ogni indagine presente, per correggerlo o usarlo come esempio;
- caricare un documento compilato: la pagina controlla le regole, segnala eventuali errori blocco per blocco e, se il file è valido, aggiunge l'indagine **solo nel browser** in cui è stato caricato.

Per rendere un'indagine visibile a tutti va aggiunto il suo documento in `indagini/` e il suo testo nei dati di `parolenascoste.html` (blocco `indagini-data`).

### Formato del documento

Un documento Word (.docx) per indagine, chiamato come il suo titolo:

- **Titolo** (prima riga, stile Titolo): `Categoria Ix - Cognome (mm.aaaa)`: categoria, numero dell'indagine `Ix` (I1, I2, …), cognome dell'autore e, tra parentesi, mese e anno; per esempio `Tensioni e deformazioni I4 - Rossi (01.2027)`. Il file Word ha lo stesso nome.
- **Blocchi**: un titoletto che inizia con il codice tra parentesi quadre (`[P]`, `[A]`, `[A1]`, `[A2]`, `[B]` … `[C2]`) e una tabella con le righe `Domanda:`, `Risposta:`, `Alternative:`, `Nota:`, `Fonte:`. Le domande di strato 2 (`[A1]` … `[C2]`) hanno solo `Domanda:`, `Risposta:` e `Alternative:`: non hanno nota e fonte.
- **Indizi** `{{parola}}`, in arancione sottolineato; **parole nascoste** `[[parola]]`, in bianco su fondo scuro, solo nella domanda principale. Il gioco legge le parentesi: colori ed evidenziazioni servono solo a riconoscerle a colpo d'occhio.
- La risposta di ogni blocco di strato 1 e 2 coincide con la parola-indizio corrispondente nella domanda superiore.
- I paragrafi in stile **Istruzioni** (grigi, in corsivo) sono note per chi scrive e il gioco non li legge.

## Pubblicazione su GitHub Pages

Settings → Pages → Build and deployment → Source: *Deploy from a branch* → Branch: `main`, cartella `/ (root)`.
