# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_lotnictwo_2_think_fp005_rep101 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261012T002904Z__bielik_minitron_7b_lotnictwo_2_think_fp005_rep101/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**3.50**  (158 tur, 80 pytań; 95% CI [2.92, 4.11])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 3.96 (79 tur, 79 pytań)  95% CI [3.23, 4.71] |
| Tura 2 | 3.04 (79 tur, 79 pytań)  95% CI [2.38, 3.73] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.15 (20 tur, 10 pytań)  95% CI [0.10, 2.30] |
| Ekstrakcja | 5.20 (20 tur, 10 pytań)  95% CI [3.35, 7.05] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.35, 3.70] |
| Matematyka | 4.74 (19 tur, 10 pytań)  95% CI [2.95, 6.74] |
| Wnioskowanie | 3.75 (20 tur, 10 pytań)  95% CI [2.25, 5.35] |
| Odgrywanie ról | 4.20 (20 tur, 10 pytań)  95% CI [2.65, 5.55] |
| Nauki ścisłe | 3.26 (19 tur, 10 pytań)  95% CI [2.06, 4.40] |
| Piśmiennictwo | 3.30 (20 tur, 10 pytań)  95% CI [1.95, 4.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 3.52 (77 tur, 40 pytań)  95% CI [2.56, 4.49] |
| bez referencji | 3.48 (81 tur, 41 pytań)  95% CI [2.83, 4.15] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.22
- **task_completion**: 1.18
- **usefulness**: 0.66
- **polish**: 0.45

## Odsetek odpowiedzi w języku polskim

**75.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 120 | 75.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 30 | 19.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

## Tury bez oceny

- invalid_json: 2
