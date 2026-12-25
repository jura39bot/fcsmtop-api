# fcsmtop-api ⚽🟡

**Plateforme de statistiques pour le football français** (National + Ligue 2), avec un focus particulier sur le **FC Sochaux-Montbéliard (FCSM)**.

API REST (FastAPI) + CLI (Typer/Rich) + Dashboard web (Chart.js).

---

## Compétitions couvertes

| Saison | Compétition | Statut | Dossier de données |
|--------|-------------|--------|--------------------|
| 2025-2026 | Championnat National | ✅ terminée (FCSM promu L2) | `data/national/2025-2026/` |
| 2026-2027 | Ligue 2 BKT | 🟡 en cours (J15 terminée — FCSM 15e à la trêve ; 16es de CdF le 10/01/2027) | `data/ligue2/2026-2027/` |

---

## Fonctionnalités

| Scope | Feature |
|-------|---------|
| National/Ligue 2 | Classement en temps réel |
| National/Ligue 2 | Top buteurs & passeurs décisifs |
| FCSM | Buteurs, passeurs, cartons |
| FCSM | Derniers résultats (N matchs) |
| FCSM | Forme récente (W/D/L) |
| CLI | Interface riche en terminal |
| Web | Dashboard avec graphiques Chart.js |
| Docker | PostgreSQL 16 + API conteneurisés |

---

## Quick Start

### ⚡ Option 1 — CLI standalone (le plus simple, après `git clone`)

```bash
git clone https://github.com/jura39bot/fcsmtop-api.git
cd fcsmtop-api

# Setup complet en une commande (venv + deps + données)
make dev

# Ou manuellement :
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python3 scripts/seed_data.py   # initialise SQLite + données

# CLI prêt !
python3 cli/main.py buteurs --club FCSM
python3 cli/main.py classement
python3 cli/main.py form --club FCSM --last 5
```

> ℹ️ La base SQLite (`fcsmtop.db`) est créée automatiquement. Aucun serveur nécessaire pour le CLI.

### Option 2 — API + Web (SQLite)

```bash
source .venv/bin/activate
uvicorn api.main:app --reload
# → http://localhost:8000      (dashboard)
# → http://localhost:8000/docs (API Swagger)
```

### Option 3 — Docker Compose (PostgreSQL)

```bash
cp .env.example .env   # adapter les mots de passe
docker compose up -d
docker compose exec api python3 scripts/seed_data.py
```

---

## API — Exemples de routes

```bash
# Classement National
GET /api/v1/national/classement?season=2025

# Top buteurs National
GET /api/v1/national/buteurs?season=2025&limit=20

# Top passeurs National
GET /api/v1/national/passeurs?season=2025

# Buteurs FCSM
GET /api/v1/clubs/FCSM/buteurs?season=2025

# Passeurs FCSM
GET /api/v1/clubs/FCSM/passeurs?season=2025

# 10 derniers matchs FCSM
GET /api/v1/clubs/FCSM/matches?last=10&season=2025

# Forme FCSM (5 derniers matchs)
GET /api/v1/clubs/FCSM/form?last=5&season=2025

# Santé API
GET /health
```

---

## CLI — fcsmtop

```bash
# Installation
pip install -e .  # (ou python cli/main.py)

# Top buteurs National
python cli/main.py buteurs --league national --season 2025

# Top buteurs FCSM
python cli/main.py buteurs --club FCSM --season 2025

# Passeurs FCSM
python cli/main.py passeurs --club FCSM

# Classement
python cli/main.py classement --season 2025

# Derniers matchs FCSM
python cli/main.py matches --club FCSM --last 10

# Forme récente
python cli/main.py form --club FCSM --last 5
```

---

## Architecture

```
fcsmtop-api/
├── api/
│   ├── main.py          # FastAPI app + CORS + static files
│   ├── models.py        # SQLAlchemy : Team, Player, Match, Goal, Assist, Card
│   ├── schemas.py       # Pydantic : ScorerOut, StandingOut, FormOut…
│   ├── database.py      # Engine async (PostgreSQL ou SQLite)
│   └── routers/
│       ├── national.py  # /api/v1/national/*
│       └── clubs.py     # /api/v1/clubs/{club}/*
├── web/
│   ├── index.html       # Dashboard National
│   ├── fcsm.html        # Page FCSM
│   └── static/
│       ├── style.css    # Thème sombre jaune/bleu
│       └── app.js       # Fetch API + Chart.js
├── cli/
│   └── main.py          # CLI Typer + Rich
├── scripts/
│   ├── seed_data.py     # Données initiales (16 équipes, 20 matchs FCSM…)
│   └── scrape_fff.py    # Scraper squelette (FFF, footmercato)
├── data/
│   ├── national/2025-2026/   # Saison National terminée (FCSM 2e, promu L2)
│   │   ├── matches.csv      # 32 journées + matches N1/J8 Ajaccio forfait
│   │   ├── players.json     # Effectif FCSM fin de saison
│   │   ├── scorers.json     # Top buteurs FCSM + National
│   │   ├── standings.json   # Classement final 18 clubs (Dijon 1er, FCSM 2e)
│   │   └── season_summary.json  # Bilan, manager Hognon, trophées, promotion
│   └── ligue2/2026-2027/    # Saison L2 en cours (J15 terminée, trêve hivernale)
│       ├── matches.csv      # 34 journées, FCSM J1-J15 joués (prochain le 02/01/2027)
│       ├── players.json     # Effectif FCSM L2 (recrues : Clairicia)
│       ├── scorers.json     # Top buteurs L2 + FCSM scorers
│       ├── standings.json   # Classement après J15 (14/12/2026), FCSM 15e
│       └── season_summary.json  # Contexte L2, manager, calendrier, format
├── docker-compose.yml   # PostgreSQL 16 + API
├── Dockerfile
└── requirements.txt
```

---

## Stack technique

| Composant | Technologie |
|-----------|------------|
| API | FastAPI 0.115 + Uvicorn |
| ORM | SQLAlchemy 2.0 async |
| DB prod | PostgreSQL 16 |
| DB dev | SQLite (aiosqlite) |
| CLI | Typer + Rich |
| Frontend | HTML + Chart.js 4 |
| Docker | Docker Compose v3 |

---

## Sources de données

- **FFF Officiel** : [fff.fr/competition/national](https://www.fff.fr/competition/national/)
- **LFP Officiel** : [lfp.fr](https://www.lfp.fr/) — Ligue 2 BKT, classement et calendrier
- **Footmercato / FBref / ladepeche.fr / L'Est Républicain** : classements, buteurs, calendriers
- **FCSM Officiel** : [fcsochaux.fr](https://www.fcsochaux.fr/) — effectif, résultats
- **APIs tierces** : football-data.org, worldfootball.net

> Le scraper respecte les `robots.txt` et applique un délai de 2s entre requêtes.

---

## Contribuer

```bash
git clone https://github.com/jura39bot/fcsmtop-api.git
cd fcsmtop-api
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python scripts/seed_data.py
uvicorn api.main:app --reload
```

---

---

## 📊 Saison 2025-2026 — Championnat National (terminée)

> **FCSM 2e (58 pts)** — promotion en Ligue 2 avec Dijon FCO (champion, 65 pts).  
> Saison terminée le 16/05/2026 (32 journées). AC Ajaccio exclu (forfait général).

### 🏆 Classement final

| Pos | Club | Pts | J | V | N | D | Diff |
|-----|------|-----|---|---|---|---|------|
| 1 | Dijon FCO | 65 | 32 | 18 | 11 | 3 | +27 |
| 2 | **FCSM** | **58** | **32** | **16** | **10** | **6** | **+25** |
| 3 | Le Mans | 58 | 32 | 16 | 10 | 6 | +17 |

> Manager : **Vincent Hognon**. Nomination aux Trophées National 2026 meilleur entraîneur.  
> Gomel (12 buts) et Boutoutaou (6) cités pour le trophée meilleur joueur.  
> Sources : FFF officiel + classement vérifié.

➡️ Détail complet : `data/national/2025-2026/`

---

## 🟡 Saison 2026-2027 — Ligue 2 BKT (en cours)

> **Snapshot au 25/12/2026 (J15 terminée)** — trêve hivernale, reprise le 02/01/2027. Coupe de France : 32es gagnés 3-2 au Paris FC (L1) le 20/12, 16es à Saint-Pryvé Saint-Hilaire (N1) le 10/01/2027.
> FCSM **15e (13 pts, 2V-7N-6D, 10-18)** — **hors de la zone rouge** : 0-0 contre Montpellier à Bonal le 14/12, à égalité de points avec Laval (16e) mais devant à la différence de buts.
> Leader : Saint-Étienne 33 pts, Nancy 30, Reims 27, Montpellier 26, Dunkerque 24.

### 🏆 Classement (J15, 14/12/2026)

| Pos | Club | Pts | J | V | N | D | Diff |
|-----|------|---|---|---|---|---|------|
| 1 | AS Saint-Étienne | 33 | 15 | 10 | 3 | 2 | +15 |
| 2 | AS Nancy Lorraine | 30 | 15 | 9 | 3 | 3 | +9 |
| 3 | Stade de Reims | 27 | 15 | 7 | 6 | 2 | +10 |
| 4 | Montpellier HSC | 26 | 15 | 7 | 5 | 3 | +8 |
| 5 | USL Dunkerque | 24 | 15 | 7 | 3 | 5 | +4 |
| 6 | FC Metz | 23 | 15 | 6 | 5 | 4 | +4 |
| 7 | Red Star FC | 23 | 15 | 7 | 2 | 6 | -2 |
| 8 | Dijon FCO | 22 | 15 | 6 | 4 | 5 | +2 |
| 9 | Pau FC | 21 | 15 | 6 | 3 | 6 | +1 |
| 10 | FC Annecy | 21 | 15 | 6 | 3 | 6 | -2 |
| 11 | US Boulogne CO | 19 | 15 | 4 | 7 | 4 | +3 |
| 12 | FC Nantes | 17 | 15 | 4 | 5 | 6 | -3 |
| 13 | En Avant Guingamp | 17 | 15 | 5 | 2 | 8 | -4 |
| 14 | Rodez Aveyron Football | 16 | 15 | 5 | 1 | 9 | -6 |
| 15 | **FC Sochaux-Montbéliard** | **13** | **15** | **2** | **7** | **6** | **-8** |
| 16 | Stade Lavallois | 13 | 15 | 3 | 4 | 8 | -10 |
| 17 | Clermont Foot 63 | 12 | 15 | 1 | 9 | 5 | -9 |
| 18 | Grenoble Foot 38 | 11 | 15 | 3 | 2 | 10 | -12 |

> 16e = barrage, 17e et 18e = relégation directe en Ligue 3. FCSM 15e, un point devant Clermont (17e) et deux devant Grenoble (18e).
> Manager : **Vincent Hognon** (continuité après promotion).
> Recrue L2 : Mathias Clairicia (ex-Bochum).
> J15 (11/12) : Boulogne 3-2 Rodez, Guingamp 0-1 Dijon, Laval 2-4 Dunkerque, Nancy 1-1 Clermont, Nantes 2-2 Annecy. (12/12) : Pau 3-3 Saint-Étienne, Red Star 1-0 Grenoble, Metz 1-2 Reims. (14/12) : **FCSM 0-0 Montpellier**.
> Coupe de France : 8e tour passé à Saint-Dié Kellermann (R1) le 29/11 (0-0, **3-1 aux tirs au but**). 32es de finale : **Paris FC (L1) - FCSM, dimanche 20/12/2026 à 14h45**.
> Sources : LFP / Foot National (classement et résultats) + ici.fr (compte rendu FCSM-Montpellier : 13 500 spectateurs, penalty non sifflé, déclarations Hognon) + L'Équipe / Le Figaro / beIN SPORTS, vérifié 2026-12-18.

### 📊 Derniers résultats FCSM

| J | Date | Match | Score | Buteurs |
|---|------|-------|-------|---------|
| 12 | 06/11/2026 | Nancy - FCSM | 1-0 | Fdaouch 74' (Nancy à 10 dès la 35e) |
| 13 | 23/11/2026 | FCSM - Dunkerque | 2-3 | Deedson 6', Demoncy 85' (sp) // Nadé 40', 56', Ayari 58' |
| 14 | 04/12/2026 | Dijon - FCSM | 0-0 | Aucun but (jaunes : N'Gatta 37', Vitelli 86') |
| 15 | 14/12/2026 | FCSM - Montpellier | 0-0 | Aucun but (13 500 spect.) |

### ⚽ Buteurs FCSM en L2

| Joueur | Buts | Match |
|--------|------|-------|
| Benjamin Gomel | 3 | J6 vs Nantes (61e), J8 vs Boulogne (8e), J9 à Metz (46e) |
| Deedson Louicius | 2 | J9 à Metz (3-2, 90+1), J13 vs Dunkerque (2-3, 6e) |
| Boubacar Fofana | 1 | J3 vs Guingamp (1-0, 14e) |
| Mathis Clairicia | 1 | J5 à Pau (1-1) |
| Samy Baghdadi | 1 | J7 à Laval (1-1, 79e) |
| Honoré Bayanginisa | 1 | J10 vs Annecy (1-3, 65e) |
| Yohan Demoncy | 1 | J13 vs Dunkerque (2-3, 85e sur penalty) |

### 📅 Prochains matchs FCSM

| J | Date | Domicile | Extérieur |
|---|------|----------|-----------|
| CdF 32es | 20/12/2026 | Paris FC (L1) | FCSM (14h45) |
| 16 | 02/01/2027 | Grenoble | FCSM |
| 17 | 15/01/2027 | FCSM | Rodez |


➡️ Détail complet : `data/ligue2/2026-2027/`

---

*Fait avec ❤️ et ⚽ — Allez Sochaux !*
