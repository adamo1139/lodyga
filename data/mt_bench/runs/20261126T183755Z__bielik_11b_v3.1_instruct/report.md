# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T183755Z__bielik_11b_v3.1_instruct/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.12**  (159 tur, 80 pytań; 95% CI [6.61, 7.61])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.70 (79 tur, 79 pytań)  95% CI [7.06, 8.28] |
| Tura 2 | 6.55 (80 tur, 80 pytań)  95% CI [5.89, 7.20] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.30 (20 tur, 10 pytań)  95% CI [4.75, 7.90] |
| Ekstrakcja | 8.10 (20 tur, 10 pytań)  95% CI [6.50, 9.35] |
| Humanistyka | 7.85 (20 tur, 10 pytań)  95% CI [6.85, 8.80] |
| Matematyka | 7.63 (19 tur, 10 pytań)  95% CI [5.94, 9.05] |
| Wnioskowanie | 6.30 (20 tur, 10 pytań)  95% CI [4.65, 7.95] |
| Odgrywanie ról | 7.70 (20 tur, 10 pytań)  95% CI [6.55, 8.75] |
| Nauki ścisłe | 6.35 (20 tur, 10 pytań)  95% CI [5.30, 7.45] |
| Piśmiennictwo | 6.75 (20 tur, 10 pytań)  95% CI [5.70, 7.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.65 (78 tur, 40 pytań)  95% CI [5.86, 7.42] |
| bez referencji | 7.57 (81 tur, 41 pytań)  95% CI [6.99, 8.12] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.62
- **task_completion**: 2.19
- **usefulness**: 1.37
- **polish**: 0.93

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.1% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
