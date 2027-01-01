# Kolekcja Testów IQ

Zestaw niezależnych, w pełni przeglądarkowych testów inteligencji i logicznego myślenia.
Wszystkie działają **w 100% lokalnie** (HTML + CSS + JS, bez backendu, bez śledzenia).

## 🚀 Testy online

| # | Test | Opis | Link |
|---|------|------|------|
| 1 | **Test IQ 1 — Klasyczny** | 15 zadań: ciągi liczbowe, analogie słowne, matryce SVG. Wyjaśnienia + zapis wyniku. | [▶️ uruchom](https://grzestel.github.io/test-iq/test-iq-1/) |
| 2 | **Test IQ 2** | 20 zadań o rosnącej trudności: ciągi, analogie, wnioskowanie, matryce Ravena. Timer 20 min. | [▶️ uruchom](https://grzestel.github.io/test-iq/test-iq-2/) |
| 3 | **MaRs-IB & Sandia Matrices** | Losowe matryce 3×3 w dwóch stylach, wynik w modelu IRT (2PL), nick/wiek/płeć. | [▶️ uruchom](https://grzestel.github.io/test-iq/test-iq-3/) |
| 4 | **Raven Standard** ⭐ | **Znormalizowany** test matryc 3×3 (wzorce Ravena/MaRs-IB). Wynik w **percentylach** (μ=100, σ=15), nie surowe punkty. | [▶️ uruchom](https://grzestel.github.io/test-iq/test-iq-4/) |
| 5 | **Test Ravena (RPM)** ⭐ | **Prawdziwych 60 matryc** Progressive Matrices Ravena (openrpm-web, GPL). 5 serii, norma z manuala, percentyle + korekta wieku. | [▶️ uruchom](https://grzestel.github.io/test-iq/test-iq-5/) |
| ★ | **Zagadki dla bystrzaków** | 12 łamigłówek dla dzieci: liczby, figury, zagadki słowne. Bez limitu czasu. | [▶️ uruchom](https://grzestel.github.io/test-iq/test-dla-dziecka/) |

**Hub ze wszystkimi testami:** <https://grzestel.github.io/test-iq/>

## 🧮 Normalizacja (test #4 — Raven Standard)

- 12 losowo generowanych matryc 3×3 o rosnącej trudności (poziomy 70–135 IQ)
- Model odpowiedzi: **2PL** (parametr trudności `b`, dyskryminacja `a=0.55`, asymptota zgadywania `c=0.22`)
- Szacowanie IQ metodą **maksymalnej wiarygodności (MLE)** po siatce 40–160
- IQ → percentyl z rozkładu normalnego (μ=100, σ=15)

| Wynik surowy | Szacowane IQ | Percentyl |
|:---:|:---:|:---:|
| 3/12 | 70 | P2 |
| 6/12 | 89 | P23 |
| 9/12 | 109 | P73 |
| 12/12 | 150 | P100 |

> ⚠️ Testy mają charakter **poglądowy i rozrywkowy** — nie zastępują certyfikowanej diagnozy
> psychologicznej (WAIS-IV, Stanford-Binet).

## 🛠️ Uruchomienie lokalne

Wystarczy otworzyć dowolny `index.html` w przeglądarce — nie potrzebujesz serwera.

```bash
# np. z Pythonem:
python -m http.server 8080
# potem wejdź na http://localhost:8080
```

## 📁 Struktura repo

```
test-iq/
├── index.html              # hub — lista testów
├── test-iq-1/              # Test IQ 1 — Klasyczny
├── test-iq-2/              # Test IQ 2
├── test-iq-3/              # MaRs-IB & Sandia Matrices (IRT)
├── test-iq-4/              # Raven Standard (percentyle) ⭐
└── test-dla-dziecka/       # Zagadki dla bystrzaków
```

## 📝 Licencja

Kod otwarty — używaj na own risk. Wyniki w localStorage przeglądarki (nick/wiek/płeć w teście #3)
są opcjonalne i zapisują się tylko lokalnie.