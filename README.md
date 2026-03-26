# TP SQL — Médiathèques de Strasbourg

Base de données SQLite modélisant le réseau des médiathèques de Strasbourg : catalogue de livres, exemplaires, membres, inscriptions et emprunts.

## Schéma de la base

```mermaid
erDiagram
    books {
        INTEGER id PK
        INTEGER isbn13
        TEXT title
        TEXT thumbnail
        TEXT description
        INTEGER published_year
        REAL average_rating
        INTEGER num_pages
        INTEGER ratings_count
    }

    authors {
        INTEGER id PK
        TEXT name
    }

    authored {
        INTEGER book_id FK
        INTEGER author_id FK
    }

    mediatheques {
        INTEGER id PK
        TEXT nom
        TEXT adresse
        TEXT code_postal
        TEXT quartier
        TEXT telephone
        TEXT email
        TEXT site_web
        REAL latitude
        REAL longitude
    }

    horaires {
        INTEGER id PK
        INTEGER mediatheque_id FK
        TEXT jour
        TEXT heure_ouverture
        TEXT heure_fermeture
        INTEGER creneau
    }

    membres {
        INTEGER id PK
        TEXT nom
        TEXT prenom
        TEXT date_naissance
        TEXT email
        TEXT telephone
        TEXT adresse
        TEXT code_postal
        TEXT ville
    }

    inscriptions {
        INTEGER id PK
        INTEGER membre_id FK
        INTEGER mediatheque_id FK
        TEXT date_inscription
        TEXT date_expiration
        TEXT type_abonnement
        INTEGER actif
    }

    exemplaires {
        INTEGER id PK
        INTEGER book_id FK
        INTEGER mediatheque_id FK
        TEXT etat
        TEXT date_acquisition
    }

    emprunts {
        INTEGER id PK
        INTEGER exemplaire_id FK
        INTEGER membre_id FK
        TEXT date_emprunt
        TEXT date_retour_prevue
        TEXT date_retour_effective
        INTEGER renouvele
    }

    books ||--o{ authored : ""
    authors ||--o{ authored : ""
    books ||--o{ exemplaires : ""
    mediatheques ||--o{ exemplaires : ""
    mediatheques ||--o{ horaires : ""
    mediatheques ||--o{ inscriptions : ""
    membres ||--o{ inscriptions : ""
    membres ||--o{ emprunts : ""
    exemplaires ||--o{ emprunts : ""
```

## Structure du projet

```
.
├── data/
│   ├── library.db                  # base SQLite
│   ├── books.csv
│   ├── authors.csv
│   ├── authored.csv
│   ├── mediatheques_strasbourg.csv
│   ├── horaires_mediatheques.csv
│   ├── membres.csv
│   ├── inscriptions.csv
│   ├── exemplaires.csv
│   └── emprunts.csv
├── cours_sqlite_python.ipynb       # cours intro sqlite3 + pandas
├── tp_sql_mediatheques.ipynb       # exercices SQL
└── README.md
```

## Données

- **6 810 livres** avec auteurs, notes, descriptions
- **8 médiathèques** du réseau Pass'relle de Strasbourg (horaires réels)
- **50 membres** fictifs avec historique d'inscriptions
- **149 exemplaires** répartis dans le réseau
- **300 emprunts** (dont des en cours et des en retard)

## Setup

```bash
pip install pandas faker
```

```python
import sqlite3
con = sqlite3.connect("data/library.db")
con.execute("PRAGMA foreign_keys = ON")
```