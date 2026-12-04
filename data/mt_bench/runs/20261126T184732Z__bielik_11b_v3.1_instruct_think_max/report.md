# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_think_max · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T184732Z__bielik_11b_v3.1_instruct_think_max/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.34**  (160 tur, 80 pytań; 95% CI [6.86, 7.82])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.22 (80 tur, 80 pytań)  95% CI [7.69, 8.71] |
| Tura 2 | 6.46 (80 tur, 80 pytań)  95% CI [5.80, 7.09] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.45 (20 tur, 10 pytań)  95% CI [3.80, 7.20] |
| Ekstrakcja | 8.40 (20 tur, 10 pytań)  95% CI [6.95, 9.60] |
| Humanistyka | 7.30 (20 tur, 10 pytań)  95% CI [6.10, 8.45] |
| Matematyka | 8.05 (20 tur, 10 pytań)  95% CI [6.60, 9.30] |
| Wnioskowanie | 8.40 (20 tur, 10 pytań)  95% CI [7.35, 9.40] |
| Odgrywanie ról | 7.35 (20 tur, 10 pytań)  95% CI [6.25, 8.35] |
| Nauki ścisłe | 6.50 (20 tur, 10 pytań)  95% CI [5.45, 7.60] |
| Piśmiennictwo | 7.30 (20 tur, 10 pytań)  95% CI [6.65, 8.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.18 (79 tur, 40 pytań)  95% CI [6.35, 7.96] |
| bez referencji | 7.51 (81 tur, 41 pytań)  95% CI [6.97, 8.02] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.71
- **task_completion**: 2.26
- **usefulness**: 1.41
- **polish**: 0.96

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.1% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
