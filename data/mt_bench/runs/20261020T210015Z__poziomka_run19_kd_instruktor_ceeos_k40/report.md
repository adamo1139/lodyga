# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run19_kd_instruktor_ceeos_k40 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261020T210015Z__poziomka_run19_kd_instruktor_ceeos_k40/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.32**  (158 tur, 79 pytań; 95% CI [1.90, 2.77])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.96 (79 tur, 79 pytań)  95% CI [2.34, 3.62] |
| Tura 2 | 1.68 (79 tur, 79 pytań)  95% CI [1.32, 2.08] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.05, 1.90] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.10] |
| Humanistyka | 3.20 (20 tur, 10 pytań)  95% CI [2.15, 4.20] |
| Matematyka | 1.67 (18 tur, 9 pytań)  95% CI [1.06, 2.50] |
| Wnioskowanie | 1.80 (20 tur, 10 pytań)  95% CI [1.05, 2.80] |
| Odgrywanie ról | 4.30 (20 tur, 10 pytań)  95% CI [2.95, 5.60] |
| Nauki ścisłe | 2.70 (20 tur, 10 pytań)  95% CI [2.00, 3.30] |
| Piśmiennictwo | 3.40 (20 tur, 10 pytań)  95% CI [2.40, 4.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.35 (77 tur, 39 pytań)  95% CI [0.93, 1.81] |
| bez referencji | 3.25 (81 tur, 41 pytań)  95% CI [2.67, 3.83] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.71
- **task_completion**: 0.68
- **usefulness**: 0.32
- **polish**: 0.61

## Odsetek odpowiedzi w języku polskim

**96.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 96.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 2
