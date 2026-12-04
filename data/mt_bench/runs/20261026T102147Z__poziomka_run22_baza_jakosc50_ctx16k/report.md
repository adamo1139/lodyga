# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run22_baza_jakosc50_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261026T102147Z__poziomka_run22_baza_jakosc50_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.82**  (157 tur, 79 pytań; 95% CI [1.47, 2.20])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.13 (79 tur, 79 pytań)  95% CI [1.66, 2.63] |
| Tura 2 | 1.51 (78 tur, 78 pytań)  95% CI [1.14, 1.91] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.50, 1.00] |
| Humanistyka | 2.65 (20 tur, 10 pytań)  95% CI [1.85, 3.45] |
| Matematyka | 0.94 (17 tur, 9 pytań)  95% CI [0.67, 1.33] |
| Wnioskowanie | 1.60 (20 tur, 10 pytań)  95% CI [0.95, 2.30] |
| Odgrywanie ról | 3.95 (20 tur, 10 pytań)  95% CI [2.60, 5.15] |
| Nauki ścisłe | 1.65 (20 tur, 10 pytań)  95% CI [0.95, 2.40] |
| Piśmiennictwo | 2.65 (20 tur, 10 pytań)  95% CI [1.85, 3.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (76 tur, 39 pytań)  95% CI [0.62, 1.15] |
| bez referencji | 2.72 (81 tur, 41 pytań)  95% CI [2.18, 3.25] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.59
- **task_completion**: 0.53
- **usefulness**: 0.22
- **polish**: 0.49

## Odsetek odpowiedzi w języku polskim

**96.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 3
