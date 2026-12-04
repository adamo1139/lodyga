# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_13_della_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T163547Z__poziomka_instruct_2026_10_13_della_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.24**  (159 tur, 80 pytań; 95% CI [1.82, 2.69])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.54 (80 tur, 80 pytań)  95% CI [1.94, 3.16] |
| Tura 2 | 1.94 (79 tur, 79 pytań)  95% CI [1.51, 2.39] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.25, 1.90] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.50, 1.35] |
| Humanistyka | 3.40 (20 tur, 10 pytań)  95% CI [2.40, 4.45] |
| Matematyka | 1.70 (20 tur, 10 pytań)  95% CI [0.60, 3.00] |
| Wnioskowanie | 2.05 (20 tur, 10 pytań)  95% CI [1.05, 3.30] |
| Odgrywanie ról | 3.47 (19 tur, 10 pytań)  95% CI [2.11, 4.75] |
| Nauki ścisłe | 2.40 (20 tur, 10 pytań)  95% CI [1.50, 3.40] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [1.90, 4.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.42 (79 tur, 40 pytań)  95% CI [0.93, 1.95] |
| bez referencji | 3.05 (80 tur, 41 pytań)  95% CI [2.49, 3.62] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.74
- **task_completion**: 0.65
- **usefulness**: 0.28
- **polish**: 0.57

## Odsetek odpowiedzi w języku polskim

**89.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 89.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 1
