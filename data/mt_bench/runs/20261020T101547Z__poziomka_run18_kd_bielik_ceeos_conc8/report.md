# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run18_kd_bielik_ceeos_conc8 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261020T101547Z__poziomka_run18_kd_bielik_ceeos_conc8/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.03**  (159 tur, 80 pytań; 95% CI [1.66, 2.41])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.37 (79 tur, 79 pytań)  95% CI [1.84, 2.92] |
| Tura 2 | 1.69 (80 tur, 80 pytań)  95% CI [1.30, 2.09] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.05, 0.70] |
| Ekstrakcja | 1.35 (20 tur, 10 pytań)  95% CI [0.70, 2.10] |
| Humanistyka | 3.05 (20 tur, 10 pytań)  95% CI [2.05, 4.15] |
| Matematyka | 1.00 (19 tur, 10 pytań)  95% CI [0.25, 2.06] |
| Wnioskowanie | 1.60 (20 tur, 10 pytań)  95% CI [1.15, 2.10] |
| Odgrywanie ról | 3.25 (20 tur, 10 pytań)  95% CI [2.25, 4.15] |
| Nauki ścisłe | 2.15 (20 tur, 10 pytań)  95% CI [1.25, 3.10] |
| Piśmiennictwo | 3.40 (20 tur, 10 pytań)  95% CI [2.70, 4.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.09 (78 tur, 40 pytań)  95% CI [0.73, 1.49] |
| bez referencji | 2.93 (81 tur, 41 pytań)  95% CI [2.45, 3.43] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.69
- **task_completion**: 0.57
- **usefulness**: 0.28
- **polish**: 0.48

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 1
