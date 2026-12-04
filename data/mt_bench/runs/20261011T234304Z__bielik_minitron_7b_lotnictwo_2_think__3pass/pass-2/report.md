# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_lotnictwo_2_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261011T234304Z__bielik_minitron_7b_lotnictwo_2_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.92**  (158 tur, 80 pytań; 95% CI [1.44, 2.44])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.80 (79 tur, 79 pytań)  95% CI [2.00, 3.62] |
| Tura 2 | 1.05 (79 tur, 79 pytań)  95% CI [0.71, 1.43] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 3.35 (20 tur, 10 pytań)  95% CI [1.75, 5.05] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.40, 2.30] |
| Matematyka | 4.55 (20 tur, 10 pytań)  95% CI [3.10, 5.90] |
| Wnioskowanie | 1.90 (20 tur, 10 pytań)  95% CI [0.50, 3.45] |
| Odgrywanie ról | 1.79 (19 tur, 10 pytań)  95% CI [0.76, 3.05] |
| Nauki ścisłe | 0.47 (19 tur, 10 pytań)  95% CI [0.15, 0.89] |
| Piśmiennictwo | 2.00 (20 tur, 10 pytań)  95% CI [1.25, 2.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 2.10 (79 tur, 40 pytań)  95% CI [1.31, 2.92] |
| bez referencji | 1.75 (79 tur, 41 pytań)  95% CI [1.23, 2.30] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.76
- **task_completion**: 0.64
- **usefulness**: 0.32
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**77.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 123 | 77.8% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 25 | 15.8% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — cmn_Hant: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 2
