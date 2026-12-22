# Periodicità dei profili di espressione
Codice della traccia: A24

## Obiettivo
Verificare se alcuni geni di Saccharomyces cerevisiae mostrano un andamento
periodico più marcato di altri durante il ciclo cellulare. Il punteggio di
periodicità, calcolato con l'autocorrelazione, viene confrontato con quello
ottenuto permutando l'ordine dei tempi.

## Dati

Serie temporale del ciclo cellulare di Spellman et al. (1998), sincronizzazione con fattore alfa, dataset SPELL 2856: https://www.alliancegenome.org/spell/sgd/#/dataset/2856
Il file originale non è incluso nel repository. Le istruzioni per scaricarlo sono in `data/README.md`.

## Esecuzione

1. Installare le dipendenze: `py -m pip install -r requirements.txt`
2. Scaricare i dati seguendo `data/README.md`
3. Avviare JupyterLab ed eseguire nell'ordine:
   - `notebooks/01_dataset.ipynb`: dati, tempi mancanti, campione di 500 geni
   - `notebooks/02_periodicita.ipynb`: punteggio, permutazioni, geni candidati

Versione di Python usata: 3.11.9. Seed: 42.
Figure e tabelle vengono salvate in `results/`. 
La relazione è in `report.pdf`.