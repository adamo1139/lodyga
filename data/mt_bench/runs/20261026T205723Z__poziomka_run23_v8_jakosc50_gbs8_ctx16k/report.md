# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run23_v8_jakosc50_gbs8_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261026T205723Z__poziomka_run23_v8_jakosc50_gbs8_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.28**  (159 tur, 80 pytań; 95% CI [1.88, 2.70])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.73 (79 tur, 79 pytań)  95% CI [2.18, 3.30] |
| Tura 2 | 1.84 (80 tur, 80 pytań)  95% CI [1.41, 2.30] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.68 (19 tur, 10 pytań)  95% CI [0.26, 1.28] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.75] |
| Humanistyka | 3.40 (20 tur, 10 pytań)  95% CI [2.65, 4.10] |
| Matematyka | 1.55 (20 tur, 10 pytań)  95% CI [0.75, 2.70] |
| Wnioskowanie | 2.15 (20 tur, 10 pytań)  95% CI [1.05, 3.45] |
| Odgrywanie ról | 3.90 (20 tur, 10 pytań)  95% CI [2.90, 4.80] |
| Nauki ścisłe | 2.75 (20 tur, 10 pytań)  95% CI [1.95, 3.55] |
| Piśmiennictwo | 3.40 (20 tur, 10 pytań)  95% CI [2.50, 4.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.28 (78 tur, 40 pytań)  95% CI [0.86, 1.78] |
| bez referencji | 3.25 (81 tur, 41 pytań)  95% CI [2.75, 3.72] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.69
- **task_completion**: 0.62
- **usefulness**: 0.33
- **polish**: 0.64

## Odsetek odpowiedzi w języku polskim

**89.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 89.9% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.2% |

Wykryte inne języki — lmo_Latn: 2.

## Tury bez oceny

- invalid_json: 1
