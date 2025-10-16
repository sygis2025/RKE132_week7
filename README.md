# 🧾 Python – Kasutajafunktsioonid (def) ja moodul `datetime` – Spikker

Selles tunnis õpime, kuidas:  
- kasutada **`datetime`** moodulit, et saada süsteemi kuupäev ja kellaaeg;  
- luua oma **funktsioone** käsuga `def`;  
- kasutada **argumente** ja **`return`**;  
- jagada koodi **mitmesse faili (moodulitesse)**.

---

## 🕓 `datetime` – Kuupäev ja kellaaeg

| Toiming | Kood | Selgitus |
|----------|------|----------|
| **Mooduli importimine** | `import datetime` | Toob programmi sisse kuupäeva ja kellaaja mooduli. |
| **Praegune aeg** | `now = datetime.datetime.now()` | Saab süsteemist hetkeaja. |
| **Aasta** | `now.year` | Tagastab praeguse aasta. |
| **Kuu** | `now.month` | Tagastab kuu numbrina (1–12). |
| **Päev** | `now.day` | Tagastab kuupäeva (1–31). |
| **Tund** | `now.hour` | Näitab kellaaega (0–23). |
| **Minutid ja sekundid** | `now.minute`, `now.second` | Näitab minuteid ja sekundeid. |

---

### 🧱 Vormindamine `strftime()` abil

| Vorming | Näide | Tähendus |
|----------|--------|----------|
| `%Y` | `2025` | Aasta nelja numbriga |
| `%B` | `October` | Kuu nimi |
| `%d` | `15` | Päev |
| `%A` | `Wednesday` | Nädalapäev |
| `%H:%M` | `14:45` | Kellaaeg 24h vormis |
| `%I:%M %p` | `02:45 PM` | Kellaaeg 12h vormis |

🧩 **Näide:**
```python
import datetime
now = datetime.datetime.now()
print(now.strftime("%A, %d %B %Y"))
```

## 🧩 Funktsioonid – `def`

**Funktsioon** on koodilõik, mida saab hiljem korduvalt kasutada.  
See aitab muuta programmi puhtamaks ja arusaadavamaks.

| Toiming | Kood | Selgitus |
|----------|------|-----------|
| **Funktsiooni loomine** | `def say_hello():` | Loob uue funktsiooni nimega `say_hello`. |
| **Koodi plokk** | `print("Tere tulemast!")` | Täidetakse, kui funktsioon käivitatakse. |
| **Kutsumine** | `say_hello()` | Käivitab funktsiooni. |

🧩 **Näide:**
```python
def say_hello():
    print("Tere tulemast Pythonisse!")

say_hello()
```


### Funktsioonid argumentidega
| Toiming               | Kood                          | Selgitus                           |
| --------------------- | ----------------------------- | ---------------------------------- |
| **Argument**          | `def greet_user(name):`       | Funktsioon võtab vastu nime.       |
| **Väljakutse**        | `greet_user("Anna")`          | Funktsioon saab väärtuse *Anna*.   |
| **Mitme argumendiga** | `def add(a, b): return a + b` | Võtab kaks arvu ja tagastab summa. |
| **Väljakutse**        | `add(a, b)`                   | Võtab kaks arvu ja tagastab summa. |

## 🔁 `return` – väärtuse tagastamine

`return` jätab funktsiooni töö tulemuse alles, et seda saaks hiljem kasutada.

| Toiming | Kood | Selgitus |
|----------|------|-----------|
| **Lihtne näide** | `def add(a, b): return a + b` | Tagastab kahe arvu summa. |
| **Tulemuse salvestamine** | `result = add(5, 3)` | Salvestab tagastatud väärtuse muutujasse. |
| **Tulemuse kuvamine** | `print(result)` | Kuvab arvutatud tulemuse. |

🧩 **Näide:**
```python
def add(a, b):
    return a + b
   
result = add(5, 3)
print(result)  # 8
```




## 🧹 `.gitignore` ja `__pycache__`

Python loob käivitamisel kausta `__pycache__`, kuhu salvestatakse vahefailid `.pyc`.  
Need pole vajalikud versioonihalduses.