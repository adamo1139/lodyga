# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run18_kd_bielik_ceeos_conc8 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261020T101310Z__poziomka_run18_kd_bielik_ceeos_conc8/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.03**  (158 tur, 79 pytań; 95% CI [1.63, 2.46])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.13 (79 tur, 79 pytań)  95% CI [1.56, 2.73] |
| Tura 2 | 1.94 (79 tur, 79 pytań)  95% CI [1.51, 2.39] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.00, 1.60] |
| Ekstrakcja | 1.15 (20 tur, 10 pytań)  95% CI [0.65, 1.70] |
| Humanistyka | 3.40 (20 tur, 10 pytań)  95% CI [2.35, 4.50] |
| Matematyka | 0.94 (18 tur, 9 pytań)  95% CI [0.11, 2.28] |
| Wnioskowanie | 1.95 (20 tur, 10 pytań)  95% CI [1.10, 3.05] |
| Odgrywanie ról | 2.80 (20 tur, 10 pytań)  95% CI [1.55, 4.20] |
| Nauki ścisłe | 2.35 (20 tur, 10 pytań)  95% CI [1.20, 3.65] |
| Piśmiennictwo | 2.75 (20 tur, 10 pytań)  95% CI [1.70, 4.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.13 (77 tur, 39 pytań)  95% CI [0.71, 1.62] |
| bez referencji | 2.89 (81 tur, 41 pytań)  95% CI [2.31, 3.50] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.65
- **task_completion**: 0.57
- **usefulness**: 0.29
- **polish**: 0.52

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 94.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 3 | 1.9% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 2
