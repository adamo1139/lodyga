# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T183604Z__bielik_11b_v3.1_instruct/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**6.87**  (159 tur, 80 pytań; 95% CI [6.33, 7.40])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.68 (79 tur, 79 pytań)  95% CI [7.04, 8.29] |
| Tura 2 | 6.08 (80 tur, 80 pytań)  95% CI [5.45, 6.70] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.00 (20 tur, 10 pytań)  95% CI [3.90, 8.05] |
| Ekstrakcja | 7.60 (20 tur, 10 pytań)  95% CI [5.90, 9.05] |
| Humanistyka | 7.30 (20 tur, 10 pytań)  95% CI [6.15, 8.45] |
| Matematyka | 7.47 (19 tur, 10 pytań)  95% CI [5.67, 8.95] |
| Wnioskowanie | 5.75 (20 tur, 10 pytań)  95% CI [4.10, 7.35] |
| Odgrywanie ról | 7.20 (20 tur, 10 pytań)  95% CI [5.75, 8.30] |
| Nauki ścisłe | 7.00 (20 tur, 10 pytań)  95% CI [6.40, 7.70] |
| Piśmiennictwo | 6.70 (20 tur, 10 pytań)  95% CI [5.70, 7.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.31 (78 tur, 40 pytań)  95% CI [5.43, 7.17] |
| bez referencji | 7.42 (81 tur, 41 pytań)  95% CI [6.87, 7.95] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.49
- **task_completion**: 2.14
- **usefulness**: 1.30
- **polish**: 0.94

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.7% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
