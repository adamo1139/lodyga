# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run23_v8_jakosc50_gbs8_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261026T205542Z__poziomka_run23_v8_jakosc50_gbs8_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.11**  (159 tur, 80 pytań; 95% CI [1.75, 2.49])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.28 (79 tur, 79 pytań)  95% CI [1.80, 2.80] |
| Tura 2 | 1.94 (80 tur, 80 pytań)  95% CI [1.54, 2.36] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.25, 1.55] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.40, 1.30] |
| Humanistyka | 3.40 (20 tur, 10 pytań)  95% CI [2.25, 4.50] |
| Matematyka | 1.11 (19 tur, 10 pytań)  95% CI [0.68, 1.47] |
| Wnioskowanie | 2.15 (20 tur, 10 pytań)  95% CI [1.25, 3.25] |
| Odgrywanie ról | 3.10 (20 tur, 10 pytań)  95% CI [1.95, 4.20] |
| Nauki ścisłe | 2.55 (20 tur, 10 pytań)  95% CI [1.70, 3.50] |
| Piśmiennictwo | 2.85 (20 tur, 10 pytań)  95% CI [2.05, 3.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.29 (78 tur, 40 pytań)  95% CI [0.96, 1.69] |
| bez referencji | 2.89 (81 tur, 41 pytań)  95% CI [2.37, 3.41] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.64
- **task_completion**: 0.58
- **usefulness**: 0.28
- **polish**: 0.61

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

## Tury bez oceny

- invalid_json: 1
