# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001331Z__poziomka_instruct_2026_09_30_7_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.62**  (159 tur, 80 pytań; 95% CI [1.27, 1.98])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.63 (79 tur, 79 pytań)  95% CI [1.22, 2.09] |
| Tura 2 | 1.60 (80 tur, 80 pytań)  95% CI [1.20, 2.02] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.00] |
| Humanistyka | 2.40 (20 tur, 10 pytań)  95% CI [1.45, 3.45] |
| Matematyka | 1.05 (19 tur, 10 pytań)  95% CI [0.47, 1.61] |
| Wnioskowanie | 1.65 (20 tur, 10 pytań)  95% CI [0.95, 2.65] |
| Odgrywanie ról | 2.55 (20 tur, 10 pytań)  95% CI [1.45, 3.70] |
| Nauki ścisłe | 1.60 (20 tur, 10 pytań)  95% CI [0.80, 2.45] |
| Piśmiennictwo | 2.80 (20 tur, 10 pytań)  95% CI [1.65, 3.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.88 (78 tur, 40 pytań)  95% CI [0.57, 1.24] |
| bez referencji | 2.32 (81 tur, 41 pytań)  95% CI [1.80, 2.85] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.51
- **usefulness**: 0.21
- **polish**: 0.36

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — eng_Latn: 1.

## Tury bez oceny

- invalid_json: 1
