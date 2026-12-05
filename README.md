# Gioco a indizi · Meccanica delle terre

Gioco didattico a indizi annidati, creato dal prof. Michele Calvello (Università degli Studi di Salerno), sugli argomenti di meccanica delle terre, ispirato a *Cheat Sheet* di TED Games.

Pagina del gioco: https://michelecalvello.github.io/meccanicadelleterre/cheatsheet.html

Visualizzazioni interattive sulla consolidazione monodimensionale: https://michelecalvello.github.io/meccanicadelleterre/consolidazione1d.html

Simulatori delle prove di laboratorio:

- Prova edometrica: https://michelecalvello.github.io/meccanicadelleterre/prova-edometrica.html
- Prova di taglio diretto: https://michelecalvello.github.io/meccanicadelleterre/prova-taglio-diretto.html
- Prove triassiali: https://michelecalvello.github.io/meccanicadelleterre/prove-triassiali.html

## Contenuto del repository

| Percorso | Descrizione |
|---|---|
| `cheatsheet.html` | Il gioco: una sola pagina HTML, senza dipendenze da installare |
| `consolidazione1d.html` | Consolidazione monodimensionale di Terzaghi: isocrone, flusso, deformazioni e cedimenti; c<sub>v</sub> dalla prova edometrica (Casagrande e Taylor); carico graduale e terreno stratificato alle differenze finite |
| `prova-edometrica.html` | Simulatore della prova edometrica: curve di consolidazione (Casagrande e Taylor), curva di compressibilità e–log σ'<sub>v</sub>, isocrone, modulo edometrico |
| `prova-taglio-diretto.html` | Simulatore della prova di taglio diretto: curve τ–δ<sub>h</sub> e dilatanza, inviluppo di Mohr-Coulomb, stima di Δu e cerchi di Mohr |
| `prove-triassiali.html` | Simulatore delle prove triassiali (CD, CU, UU) con modelli Cam Clay (MCC e OCC): percorsi di sforzo p'–q, piano e–ln p', q–ε<sub>a</sub> e ε<sub>v</sub>–ε<sub>a</sub> |
| `fogli/modello-indagine.xlsx` | Modello vuoto per scrivere una nuova indagine |
| `fogli/indagine-di-tutto-un-po-terreni-saturi.xlsx` | "Terreni saturi" (Di tutto un po') |
| `fogli/indagine-di-tutto-un-po-compressibilita.xlsx` | "Compressibilità" (Di tutto un po') |
| `fogli/indagine-di-tutto-un-po-azioni-sismiche.xlsx` | "Azioni sismiche" (Di tutto un po') |
| `fogli/indagine-identificazione-e-classificazione-dimensione-dei-grani.xlsx` | "Dimensione dei grani" (Identificazione e classificazione) |
| `fogli/indagine-identificazione-e-classificazione-consistenza.xlsx` | "Consistenza" (Identificazione e classificazione) |
| `fogli/indagine-identificazione-e-classificazione-stato-delle-sabbie.xlsx` | "Stato delle sabbie" (Identificazione e classificazione) |
| `fogli/indagine-tensioni-e-deformazioni-stato-di-sforzo.xlsx` | "Stato di sforzo" (Tensioni e deformazioni) |
| `fogli/indagine-tensioni-e-deformazioni-acqua-nei-pori.xlsx` | "Acqua nei pori" (Tensioni e deformazioni) |
| `fogli/indagine-tensioni-e-deformazioni-spinte-orizzontali.xlsx` | "Spinte orizzontali" (Tensioni e deformazioni) |
| `fogli/indagine-filtrazione-e-consolidazione-moto-nei-pori.xlsx` | "Moto nei pori" (Filtrazione e consolidazione) |
| `fogli/indagine-filtrazione-e-consolidazione-scavi-sotto-falda.xlsx` | "Scavi sotto falda" (Filtrazione e consolidazione) |
| `fogli/indagine-filtrazione-e-consolidazione-argilla-sotto-carico.xlsx` | "Argilla sotto carico" (Filtrazione e consolidazione) |
| `fogli/indagine-comportamento-meccanico-tensioni-orizzontali.xlsx` | "Tensioni orizzontali" (Comportamento meccanico) |
| `fogli/indagine-comportamento-meccanico-grandi-spostamenti.xlsx` | "Grandi spostamenti" (Comportamento meccanico) |
| `fogli/indagine-comportamento-meccanico-post-picco.xlsx` | "Post-picco" (Comportamento meccanico) |
| `fogli/indagine-prove-di-laboratorio-storia-tensionale.xlsx` | "Storia tensionale" (Prove di laboratorio) |
| `fogli/indagine-prove-di-laboratorio-picco-e-residuo.xlsx` | "Picco e residuo" (Prove di laboratorio) |
| `fogli/indagine-prove-di-laboratorio-breve-termine.xlsx` | "Breve termine" (Prove di laboratorio) |

## Contenitori

Le indagini sono raccolte in sei contenitori, scelti con la colonna `contenitore` del foglio:

1. Identificazione e classificazione
2. Tensioni e deformazioni
3. Filtrazione e consolidazione
4. Comportamento meccanico
5. Prove di laboratorio
6. Di tutto un po'

I contenitori ancora senza indagini compaiono nella pagina come "in preparazione".
Le partite dei contenitori 1–5 si basano soprattutto su Berardi R., *Fondamenti di geotecnica*, Città Studi Edizioni (cap. 1–2; cap. 3; cap. 4 e § 5.1–5.2; § 6.1–6.3; § 9.1–9.5), con alcune domande di cultura ingegneristica tratte da altre fonti, citate in ogni domanda.
I fogli preparati con il vecchio modello (colonna `livello` con 1 - Base, 2 - Intermedio, 3 - Avanzato) sono ancora accettati e finiscono in "Di tutto un po'"; lo stesso vale per i fogli con il vecchio nome "Per iniziare".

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

- scaricare il modello vuoto e il foglio di calcolo (.xlsx) di ogni indagine presente, per correggerlo o usarlo come esempio;
- caricare un foglio compilato: la pagina controlla le regole, segnala eventuali errori riga per riga e, se il foglio è valido, aggiunge l'indagine **solo nel browser** in cui è stato caricato.

Per rendere un'indagine visibile a tutti va aggiunta a `cheatsheet.html` nel repository, insieme al foglio in `fogli/`.

### Come compilare il foglio

Compila una copia di `fogli/modello-indagine.xlsx` (un file = un'indagine da 10 righe; istruzioni nel foglio "Istruzioni"), scegliendo il contenitore dal menu a tendina.
Nella colonna `domanda` scrivi gli indizi come `{{parola}}` e, solo nella riga P, le 9 parole oscurate come `[[parola]]`.

## Pubblicazione su GitHub Pages

Settings → Pages → Build and deployment → Source: *Deploy from a branch* → Branch: `main`, cartella `/ (root)`.
