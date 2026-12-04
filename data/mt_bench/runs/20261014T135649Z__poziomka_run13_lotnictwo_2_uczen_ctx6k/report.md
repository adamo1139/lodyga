# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run13_lotnictwo_2_uczen_ctx6k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261014T135649Z__poziomka_run13_lotnictwo_2_uczen_ctx6k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.03**  (159 tur, 80 pytań; 95% CI [1.65, 2.42])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.09 (80 tur, 80 pytań)  95% CI [1.66, 2.52] |
| Tura 2 | 1.96 (79 tur, 79 pytań)  95% CI [1.48, 2.47] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.05, 2.15] |
| Ekstrakcja | 1.15 (20 tur, 10 pytań)  95% CI [0.85, 1.60] |
| Humanistyka | 3.35 (20 tur, 10 pytań)  95% CI [2.50, 4.20] |
| Matematyka | 1.16 (19 tur, 10 pytań)  95% CI [0.61, 1.65] |
| Wnioskowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.60, 1.75] |
| Odgrywanie ról | 3.30 (20 tur, 10 pytań)  95% CI [2.15, 4.45] |
| Nauki ścisłe | 2.10 (20 tur, 10 pytań)  95% CI [1.00, 3.35] |
| Piśmiennictwo | 3.15 (20 tur, 10 pytań)  95% CI [2.60, 3.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.03 (78 tur, 40 pytań)  95% CI [0.68, 1.44] |
| bez referencji | 2.99 (81 tur, 41 pytań)  95% CI [2.51, 3.49] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.55
- **usefulness**: 0.27
- **polish**: 0.58

## Odsetek odpowiedzi w języku polskim

**98.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 157 | 98.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 1
