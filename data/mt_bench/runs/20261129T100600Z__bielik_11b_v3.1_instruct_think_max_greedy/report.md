# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_think_max_greedy · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261129T100600Z__bielik_11b_v3.1_instruct_think_max_greedy/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.74**  (159 tur, 80 pytań; 95% CI [7.26, 8.21])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.44 (80 tur, 80 pytań)  95% CI [7.90, 8.93] |
| Tura 2 | 7.04 (79 tur, 79 pytań)  95% CI [6.38, 7.68] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.00 (20 tur, 10 pytań)  95% CI [4.30, 7.70] |
| Ekstrakcja | 9.10 (20 tur, 10 pytań)  95% CI [8.25, 9.90] |
| Humanistyka | 7.55 (20 tur, 10 pytań)  95% CI [6.30, 8.75] |
| Matematyka | 9.26 (19 tur, 10 pytań)  95% CI [8.25, 10.00] |
| Wnioskowanie | 7.50 (20 tur, 10 pytań)  95% CI [5.85, 8.95] |
| Odgrywanie ról | 7.85 (20 tur, 10 pytań)  95% CI [6.75, 8.90] |
| Nauki ścisłe | 7.05 (20 tur, 10 pytań)  95% CI [6.25, 7.90] |
| Piśmiennictwo | 7.70 (20 tur, 10 pytań)  95% CI [6.90, 8.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.55 (78 tur, 40 pytań)  95% CI [6.75, 8.32] |
| bez referencji | 7.93 (81 tur, 41 pytań)  95% CI [7.43, 8.43] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.92
- **task_completion**: 2.36
- **usefulness**: 1.50
- **polish**: 0.96

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
