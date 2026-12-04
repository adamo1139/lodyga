# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run19_kd_instruktor_ceeos_k40 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261020T205952Z__poziomka_run19_kd_instruktor_ceeos_k40/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.39**  (158 tur, 79 pytań; 95% CI [1.96, 2.87])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.77 (79 tur, 79 pytań)  95% CI [2.22, 3.35] |
| Tura 2 | 2.01 (79 tur, 79 pytań)  95% CI [1.56, 2.51] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.15] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.60] |
| Humanistyka | 3.65 (20 tur, 10 pytań)  95% CI [2.60, 4.65] |
| Matematyka | 1.11 (18 tur, 9 pytań)  95% CI [0.50, 1.78] |
| Wnioskowanie | 1.90 (20 tur, 10 pytań)  95% CI [1.10, 2.70] |
| Odgrywanie ról | 4.55 (20 tur, 10 pytań)  95% CI [3.05, 6.00] |
| Nauki ścisłe | 3.05 (20 tur, 10 pytań)  95% CI [2.15, 4.00] |
| Piśmiennictwo | 3.15 (20 tur, 10 pytań)  95% CI [1.95, 4.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.18 (77 tur, 39 pytań)  95% CI [0.84, 1.55] |
| bez referencji | 3.54 (81 tur, 41 pytań)  95% CI [2.91, 4.18] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.76
- **task_completion**: 0.70
- **usefulness**: 0.33
- **polish**: 0.60

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 2
