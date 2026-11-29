<img width="1220" height="742" alt="Снимок экрана 2026-10-20 144937" src="https://github.com/user-attachments/assets/23b131b3-1ce1-4e27-ac2a-6fa1ca696e60" />

<div align="center">

# 🎮 CleanGamesProject

**Darbvirsmas lietotne digitālā spēļu veikala (`Spēļu veikals`) datubāzes pārvaldībai**

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite" alt="SQLite" />
  <img src="https://img.shields.io/badge/Tkinter-GUI-00A86B?style=for-the-badge" alt="Tkinter" />
  <img src="https://img.shields.io/badge/ttkbootstrap-Modern-5E5CE6?style=for-the-badge" alt="ttkbootstrap" />
</p>


<img width="1150" alt="CleanGamesProject saskarne" src="https://github.com" />

</div>

---

## 📋 Par projektu

**CleanGamesProject** ir Python darbvirsmas lietotne, kas izstrādāta, lai pārvaldītu digitālā spēļu veikala relāciju datubāzi (`spelu_veikals.db`). Lietotāja grafiskā saskarne (GUI) ir veidota ar `Tkinter` un modernizēta ar `ttkbootstrap` (`superhero` tēma).

Projekts apvieno relāciju datubāzes arhitektūru ar ērtu vadības paneli, nodrošinot pilnu datu apstrādes ciklu (CRUD), meklēšanu, apvienotos pārskatus (`JOIN`) un pirkumu apstrādes loģiku.

---

## ✨ Galvenās funkcijas

* **Pilns CRUD visām 10 tabulām:**
  * Ierakstu skatīšana tabulas režīmā.
  * Jaunu ierakstu pievienošana (`+ Pievienot`).
  * Esošo ierakstu rediģēšana (`Labot` vai dubultklikšķis uz rindas).
  * Ierakstu dzēšana ar apstiprinājumu (`Dzēst`).
* **Dinamiskā meklēšana (`Meklēt`):** iespēja filtrēt aktīvās tabulas ierakstus pēc jebkuras izvēlētās kolonnas.
* **Apvienotie pārskati (`JOIN` vaicājumi):** ātra piekļuve pārskatāmiem kopsavilkumiem no vairākām tabulām vienlaikus:
  * *Spēles (ar nosaukumiem)* — spēļu saraksts ar izstrādātāja un žanra nosaukumiem.
  * *Pasūtījumi* — pasūtījumi ar lietotājvārdu, spēles nosaukumu, cenu un apmaksas veidu.
  * *Pasūtījuma preces* — pasūtītās spēles un to cenas.
  * *Bibliotēka* — lietotāju bibliotēkas pārskats.
  * *Recenzija* — lietotāju vērtējumi spēlēm.
* **Datu validācija un integritātes aizsardzība:**
  * Iespējota ārējo atslēgu pārbaude (`PRAGMA foreign_keys = ON`).
  * Datu tipu (`int`, `float`, obligātie lauki) pārbaude Python pusē pirms vaicājuma izpildes.
  * Kļūdu pārtveršana (`sqlite3.IntegrityError`), brīdinot lietotāju, ja dzēšamais ieraksts ir saistīts ar citām tabulām.
* **Pirkumu apstrādes loģika (`main.py`):** iebūvēta funkcija `buy_game(user_id, game_id, method)`, kas pārbauda lietotāja bilanci, pārliecinās, vai spēle jau nav bibliotēkā, aprēķina aktuālo atlaidi, izveido pasūtījumu, reģistrē maksājumu, pievieno spēli bibliotēkai un atskaita naudu no konta.

---

## 🛠 Izmantotās tehnoloģijas

| Komponents | Tehnoloģija |
| :--- | :--- |
| **Programmēšanas valoda** | Python 3.10+ |
| **Datubāze** | SQLite 3 (`sqlite3` standarta bibliotēka) |
| **Grafiskā saskarne (GUI)** | Tkinter + `ttkbootstrap` (`superhero` tēma) |
| **Datubāzes shēma** | SQL skripts (`CleanDB.sql`) + Python inicializators (`functions.py`) |

---

## 📂 Projekta struktūra

```text
CleanGamesProject/
├── app.py               # Galvenā darbvirsmas lietotne (GUI)
├── main.py              # Datubāzes loģika, CRUD operācijas, meklēšana, JOIN un pirkumu funkcija
├── functions.py         # Datubāzes tabulu izveide un sākotnējo testa datu ievade
├── CleanDB.sql          # Tīrs SQL skripts ar datubāzes tabulu struktūru un ierobežojumiem
├── spelu_veikals.db     # SQLite datubāzes fails (tiek izveidots automātiski, ja neeksistē)
└── README.md            # Projekta dokumentācija
```

---

## 🗄 Datubāzes struktūra

Datubāze sastāv no **10 savstarpēji saistītām tabulām**:

| Tabula | Apraksts | Galvenie ierobežojumi |
| :--- | :--- | :--- |
| `users` | Lietotāju profili un maka bilance | `UNIQUE(username, email)`, `balance >= 0` |
| `developers` | Spēļu izstrādātāju studijas | `PRIMARY KEY(dev_id)` |
| `genres` | Spēļu žanri (RPG, Shooter, Sandbox u.c.) | `UNIQUE(name)` |
| `games` | Spēļu katalogs ar saitēm uz izstrādātāju un žanru | `price >= 0`, `FK(dev_id, genre_id)` |
| `orders` | Klientu pasūtījumi | `FK(user_id)` |
| `orderitems` | Konkrētas spēles katrā pasūtījumā | `FK(order_id, game_id)` |
| `library` | Lietotājiem piederošās spēles | `UNIQUE(user_id, game_id)` |
| `reviews` | Lietotāju vērtējumi spēlēm | `rating BETWEEN 1 AND 5` |
| `discounts` | Spēļu atlaides un to derīguma termiņi | `discount_percent BETWEEN 0 AND 100` |
| `payments` | Maksājumu vēsture un apmaksas veidi | `FK(order_id)` |

---

## 🚀 Uzstādīšana un palaišana

### 1. Prasības
Pārliecinieties, ka datorā ir instalēts **Python 3.10+**, un uzstādiet nepieciešamo saskarnes bibliotēku:

```bash
pip install ttkbootstrap
```

### 2. Repozitorija klonēšana
```bash
git clone https://github.com
cd CleanGamesProject
```

### 3. Lietotnes palaišana
```bash
python app.py
```
> **Piezīme:** Ja fails `spelu_veikals.db` vēl neeksistē, lietotne `app.py` palaišanas brīdī automātiski izsauks funkciju `izveidot_datubazi()` no `functions.py`, izveidojot visas tabulas un pievienojot sākotnējos paraugdatus. Datubāzi var izveidot arī manuāli, palaižot `python functions.py`.

---

## 📌 Turpmākie uzlabojumi (Roadmap)

* Pievienot lietotāja saskarnē (`app.py`) atsevišķu pirkuma logu, lai izsauktu jau gatavo `buy_game()` funkciju no `main.py`.
* Atjaunināt pārskata pogu *Bibliotēka* (`app.py`), lai tā atlasītu datus tieši no `library` tabulas.
* Pievienot `UNIQUE(user_id, game_id)` ierobežojumu tabulai `reviews`, lai viens lietotājs nevarētu atstāt vairākas atsauksmes par vienu spēli.

---

## 👤 Autors

* **GitHub:** [WugiMaster](https://github.com)

<p align="center">
  <strong>Built with Python, SQLite, and a clean desktop storefront workflow.</strong>
</p>
