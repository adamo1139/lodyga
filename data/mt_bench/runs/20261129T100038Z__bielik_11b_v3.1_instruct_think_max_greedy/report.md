# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_think_max_greedy · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261129T100038Z__bielik_11b_v3.1_instruct_think_max_greedy/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.60**  (159 tur, 80 pytań; 95% CI [7.13, 8.04])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.28 (79 tur, 79 pytań)  95% CI [7.75, 8.77] |
| Tura 2 | 6.92 (80 tur, 80 pytań)  95% CI [6.31, 7.50] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.80 (20 tur, 10 pytań)  95% CI [4.10, 7.50] |
| Ekstrakcja | 9.05 (20 tur, 10 pytań)  95% CI [8.10, 9.75] |
| Humanistyka | 7.60 (20 tur, 10 pytań)  95% CI [6.30, 8.80] |
| Matematyka | 8.50 (20 tur, 10 pytań)  95% CI [7.40, 9.50] |
| Wnioskowanie | 8.47 (19 tur, 10 pytań)  95% CI [7.32, 9.47] |
| Odgrywanie ról | 7.30 (20 tur, 10 pytań)  95% CI [6.30, 8.30] |
| Nauki ścisłe | 6.40 (20 tur, 10 pytań)  95% CI [5.50, 7.40] |
| Piśmiennictwo | 7.70 (20 tur, 10 pytań)  95% CI [7.10, 8.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.45 (78 tur, 40 pytań)  95% CI [6.68, 8.17] |
| bez referencji | 7.74 (81 tur, 41 pytań)  95% CI [7.22, 8.25] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.79
- **task_completion**: 2.39
- **usefulness**: 1.50
- **polish**: 0.92

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.1% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
