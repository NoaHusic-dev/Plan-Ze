# PlanZe

**PlanZe** je web aplikacija za organizaciju školskih obveza. Omogućuje praćenje zadaća i ispita, upravljanje predmetima te pregled rokova u kalendaru.
Web Apk je aktivna za pregled (nije funkcionalna nego samo se može vidjeti statična stranica): https://noahusic-dev.github.io/Plan-Ze/
---

## Glavne funkcionalnosti

- **Korisnički račun i profil:** Registracija, prijava i postavljanje podataka o školi, razredu i smjeru.
- **Dashboard:** Brzi pregled nadolazećih zadaća, ispita i dnevnih obveza.
- **Zadaće i ispiti:** Dodavanje, uređivanje i praćenje rokova za domaće zadaće i provjere znanja.
- **Predmeti i kalendar:** Pregled svih predmeta te kalendarski prikaz važnih datuma.

---

## Korištene tehnologije

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python, Flask
- **Baza podataka:** MariaDB

---

## Struktura projekta

```text
Plan-Ze/
├── backend/
│   ├── app.py                # Pokretanje Flask aplikacije
│   ├── auth.py               # Registracija, prijava i sesije
│   ├── config.py             # Konfiguracija aplikacije
│   ├── database.py           # Povezivanje s MariaDB bazom
│   ├── models.py             # Modeli i struktura podataka
│   ├── routes_calendar.py    # Rute za kalendar i događaje
│   ├── routes_planner.py     # Rute za zadaće, ispite i predmete
│   └── routes_users.py       # Rute za korisnike i profil
├── database/
│   ├── schema.sql            # SQL shema tablica i odnosa
│   └── seed.sql              # Početni/testni podaci
├── frontend/
│   ├── User/
│   │   ├── login.html        # Prijava korisnika
│   │   └── register.html     # Registracija korisnika
│   ├── css/                  # Stilovi stranica i responzivnost
│   ├── js/                   # Logika korisničkog sučelja
│   ├── dashboard.html        # Glavni pregled
│   ├── index.html            # Početna stranica
│   └── tasks.html            # Zadaće (ostale stranice u izradi)
├── .env.example              # Primjer konfiguracijskih varijabli
├── .gitignore                # Datoteke i mape isključene iz Gita
├── requirements.txt          # Potrebni Python paketi
└── README.md                 # Dokumentacija projekta
