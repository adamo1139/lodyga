# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_think_max · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T184446Z__bielik_11b_v3.1_instruct_think_max/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.62**  (159 tur, 80 pytań; 95% CI [7.12, 8.08])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.16 (80 tur, 80 pytań)  95% CI [7.60, 8.68] |
| Tura 2 | 7.06 (79 tur, 79 pytań)  95% CI [6.44, 7.67] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.50 (20 tur, 10 pytań)  95% CI [3.95, 7.20] |
| Ekstrakcja | 8.95 (20 tur, 10 pytań)  95% CI [7.80, 9.90] |
| Humanistyka | 7.75 (20 tur, 10 pytań)  95% CI [6.60, 8.90] |
| Matematyka | 8.00 (19 tur, 10 pytań)  95% CI [6.45, 9.32] |
| Wnioskowanie | 8.50 (20 tur, 10 pytań)  95% CI [6.95, 9.70] |
| Odgrywanie ról | 7.85 (20 tur, 10 pytań)  95% CI [6.80, 8.85] |
| Nauki ścisłe | 6.60 (20 tur, 10 pytań)  95% CI [5.75, 7.45] |
| Piśmiennictwo | 7.80 (20 tur, 10 pytań)  95% CI [7.05, 8.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.33 (78 tur, 40 pytań)  95% CI [6.50, 8.13] |
| bez referencji | 7.89 (81 tur, 41 pytań)  95% CI [7.39, 8.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.84
- **task_completion**: 2.35
- **usefulness**: 1.48
- **polish**: 0.95

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.1% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
