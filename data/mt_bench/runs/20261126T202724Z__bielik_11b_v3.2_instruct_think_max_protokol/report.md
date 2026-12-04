# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.2_instruct_think_max_protokol · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T202724Z__bielik_11b_v3.2_instruct_think_max_protokol/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**6.86**  (159 tur, 80 pytań; 95% CI [6.31, 7.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.58 (79 tur, 79 pytań)  95% CI [7.00, 8.15] |
| Tura 2 | 6.15 (80 tur, 80 pytań)  95% CI [5.49, 6.81] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.15 (20 tur, 10 pytań)  95% CI [5.95, 8.25] |
| Ekstrakcja | 9.00 (20 tur, 10 pytań)  95% CI [8.05, 9.75] |
| Humanistyka | 5.20 (20 tur, 10 pytań)  95% CI [4.20, 6.50] |
| Matematyka | 9.47 (19 tur, 10 pytań)  95% CI [8.59, 10.00] |
| Wnioskowanie | 8.05 (20 tur, 10 pytań)  95% CI [6.35, 9.40] |
| Odgrywanie ról | 5.35 (20 tur, 10 pytań)  95% CI [4.05, 6.60] |
| Nauki ścisłe | 5.50 (20 tur, 10 pytań)  95% CI [4.60, 6.55] |
| Piśmiennictwo | 5.30 (20 tur, 10 pytań)  95% CI [4.50, 6.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.78 (78 tur, 40 pytań)  95% CI [6.99, 8.54] |
| bez referencji | 5.98 (81 tur, 41 pytań)  95% CI [5.37, 6.61] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.48
- **task_completion**: 2.23
- **usefulness**: 1.31
- **polish**: 0.83

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 91.2% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
