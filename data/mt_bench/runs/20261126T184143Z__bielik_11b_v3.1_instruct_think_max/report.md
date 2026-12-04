# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_think_max · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T184143Z__bielik_11b_v3.1_instruct_think_max/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.72**  (158 tur, 80 pytań; 95% CI [7.27, 8.16])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.48 (79 tur, 79 pytań)  95% CI [8.03, 8.92] |
| Tura 2 | 6.96 (79 tur, 79 pytań)  95% CI [6.30, 7.59] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.00 (20 tur, 10 pytań)  95% CI [4.75, 7.35] |
| Ekstrakcja | 9.15 (20 tur, 10 pytań)  95% CI [8.15, 9.90] |
| Humanistyka | 7.65 (20 tur, 10 pytań)  95% CI [6.50, 8.90] |
| Matematyka | 8.58 (19 tur, 10 pytań)  95% CI [7.05, 9.75] |
| Wnioskowanie | 8.80 (20 tur, 10 pytań)  95% CI [7.80, 9.70] |
| Odgrywanie ról | 7.55 (20 tur, 10 pytań)  95% CI [6.60, 8.50] |
| Nauki ścisłe | 6.53 (19 tur, 10 pytań)  95% CI [5.63, 7.25] |
| Piśmiennictwo | 7.50 (20 tur, 10 pytań)  95% CI [6.55, 8.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.73 (77 tur, 40 pytań)  95% CI [6.99, 8.45] |
| bez referencji | 7.72 (81 tur, 41 pytań)  95% CI [7.21, 8.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.89
- **task_completion**: 2.37
- **usefulness**: 1.51
- **polish**: 0.94

## Odsetek odpowiedzi w języku polskim

**92.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 92.4% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 2
