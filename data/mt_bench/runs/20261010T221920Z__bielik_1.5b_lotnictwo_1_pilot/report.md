# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_1.5b_lotnictwo_1_pilot · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T221920Z__bielik_1.5b_lotnictwo_1_pilot/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**3.95**  (159 tur, 80 pytań; 95% CI [3.42, 4.50])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 4.70 (80 tur, 80 pytań)  95% CI [3.99, 5.41] |
| Tura 2 | 3.19 (79 tur, 79 pytań)  95% CI [2.63, 3.77] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 2.20 (20 tur, 10 pytań)  95% CI [1.05, 3.50] |
| Ekstrakcja | 3.70 (20 tur, 10 pytań)  95% CI [2.05, 5.55] |
| Humanistyka | 4.70 (20 tur, 10 pytań)  95% CI [3.25, 6.10] |
| Matematyka | 4.80 (20 tur, 10 pytań)  95% CI [3.30, 6.45] |
| Wnioskowanie | 2.80 (20 tur, 10 pytań)  95% CI [1.75, 4.15] |
| Odgrywanie ról | 5.53 (19 tur, 10 pytań)  95% CI [3.89, 7.20] |
| Nauki ścisłe | 3.50 (20 tur, 10 pytań)  95% CI [2.40, 4.75] |
| Piśmiennictwo | 4.45 (20 tur, 10 pytań)  95% CI [3.80, 5.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 3.20 (79 tur, 40 pytań)  95% CI [2.44, 4.01] |
| bez referencji | 4.69 (80 tur, 41 pytań)  95% CI [4.04, 5.34] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.35
- **task_completion**: 1.19
- **usefulness**: 0.64
- **polish**: 0.77

## Odsetek odpowiedzi w języku polskim

**88.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 88.7% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 12 | 7.5% |

Wykryte inne języki — eus_Latn: 1, jpn_Jpan: 1.

## Tury bez oceny

- invalid_json: 1
