<img width="1220" height="742" alt="Снимок экрана 2026-10-20 144937" src="https://github.com/user-attachments/assets/23b131b3-1ce1-4e27-ac2a-6fa1ca696e60" />

# CleanGamesProject

<p align="center">
  <img src="https://shields.io" alt="Python 3.10+" />
  <img src="https://shields.io" alt="SQLite" />
  <img src="https://shields.io" alt="Tkinter" />
  <img src="https://shields.io" alt="ttkbootstrap" />
</p>

Vienkārša datorprogramma digitālā spēļu veikala datubāzes pārvaldībai (`spelu_veikals.db`). Tajā var ērti skatīt, pievienot, mainīt un dzēst datus par lietotājiem, spēlēm, pasūtījumiem un atsauksmēm.

---

## Ko programma prot

* **Darbs ar tabulām:** var apskatīt visas 10 datubāzes tabulas, pievienot jaunus ierakstus (`+ Pievienot`), labot esošos (`Labot` vai dubultklikšķis uz rindas) un dzēst nevajadzīgos (`Dzēst`).
* **Meklēšana:** var ātri atrast vajadzīgo ierakstu tabulā pēc izvēlētās kolonnas (`Meklēt`).
* **Ērti kopsavilkumi:** apakšējās pogas parāda apvienotu informāciju no vairākām tabulām uzreiz (piemēram, spēles kopā ar izstrādātāju un žanru nosaukumiem, nevis tikai ID numuriem).
* **Kļūdu pārbaude:** programma neļauj ievadīt nepareizus datus (piemēram, burtus cenas vietā) un brīdina, ja ierakstu nevar izdzēst, jo tas ir piesaistīts citai tabulai.
* **Spēļu pirkšanas loģika:** failā `main.py` ir izveidota funkcija `buy_game()`, kas pārbauda lietotāja naudu, aprēķina atlaidi, noformē pasūtījumu un pievieno spēli bibliotēkai.

---

## Kas izmantots

* **Python 3.10+** — programmas kods
* **SQLite** — datubāze datu glabāšanai
* **Tkinter un ttkbootstrap** — programmas logs un dizains

---

## Failu saraksts

```text
CleanGamesProject/
├── app.py               # Galvenais fails ar programmas logu un pogām
├── main.py              # Darbs ar datubāzi (pievienošana, meklēšana, pirkšana)
├── functions.py         # Datubāzes un testa datu izveide
├── CleanDB.sql          # SQL kods datubāzes tabulu izveidei
├── spelu_veikals.db     # Datubāzes fails
└── README.md            # Projekta apraksts
```

---

## Datubāzes tabulas

Datubāzē ir **10 tabulas**:

| Tabula | Kam tā paredzēta |
| :--- | :--- |
| `users` | Lietotāji, e-pasti un konta bilance |
| `developers` | Spēļu izstrādātāji un valstis |
| `genres` | Spēļu žanri (RPG, Shooter u.c.) |
| `games` | Spēļu saraksts un cenas |
| `orders` | Lietotāju pasūtījumi |
| `orderitems` | Spēles, kas iekļautas pasūtījumā |
| `library` | Lietotāja nopirktās spēles |
| `reviews` | Spēļu vērtējumi (no 1 līdz 5) |
| `discounts` | Atlaides spēlēm un to termiņi |
| `payments` | Maksājumu informācija un apmaksas veids |

---

## Kā palaist programmu

### 1. Uzstādīt nepieciešamo bibliotēku
Atver termināli un ieraksti:

```bash
pip install ttkbootstrap
```

### 2. Lejupielādēt projektu
```bash
git clone https://github.com
cd CleanGamesProject
```

### 3. Palaist programmu
```bash
python app.py
```
> Ja fails `spelu_veikals.db` vēl nav izveidots, programma pati to izveidos un pievienos sākuma datus.

---

## Ko vēl var uzlabot

* Pievienot pogu programmas logā (`app.py`), lai varētu nopirkt spēli, izmantojot jau gatavo `buy_game()` funkciju.
* Salabot pogu *Bibliotēka*, lai tā rādītu datus tieši no `library` tabulas.
* Pievienot ierobežojumu tabulai `reviews`, lai viens lietotājs nevarētu novērtēt vienu spēli vairākas reizes.

---

## Autors

* **GitHub:** [WugiMaster](https://github.com)
