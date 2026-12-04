# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_1.5b_lotnictwo_1_pilot · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T221702Z__bielik_1.5b_lotnictwo_1_pilot/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**3.58**  (159 tur, 80 pytań; 95% CI [3.14, 4.03])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 4.13 (79 tur, 79 pytań)  95% CI [3.54, 4.73] |
| Tura 2 | 3.05 (80 tur, 80 pytań)  95% CI [2.54, 3.58] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 2.20 (20 tur, 10 pytań)  95% CI [1.00, 3.50] |
| Ekstrakcja | 2.80 (20 tur, 10 pytań)  95% CI [1.70, 3.90] |
| Humanistyka | 5.10 (20 tur, 10 pytań)  95% CI [3.95, 6.50] |
| Matematyka | 3.79 (19 tur, 10 pytań)  95% CI [2.28, 5.53] |
| Wnioskowanie | 2.40 (20 tur, 10 pytań)  95% CI [1.90, 2.90] |
| Odgrywanie ról | 4.25 (20 tur, 10 pytań)  95% CI [3.05, 5.25] |
| Nauki ścisłe | 3.75 (20 tur, 10 pytań)  95% CI [2.75, 4.75] |
| Piśmiennictwo | 4.40 (20 tur, 10 pytań)  95% CI [3.70, 5.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 2.64 (78 tur, 40 pytań)  95% CI [2.08, 3.26] |
| bez referencji | 4.49 (81 tur, 41 pytań)  95% CI [3.99, 5.01] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.22
- **task_completion**: 1.08
- **usefulness**: 0.55
- **polish**: 0.74

## Odsetek odpowiedzi w języku polskim

**91.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 1
