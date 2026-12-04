# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T224116Z__bielik_minitron_7b_v3_instruct__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**6.29**  (159 tur, 80 pytań; 95% CI [5.74, 6.82])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.83 (80 tur, 80 pytań)  95% CI [6.19, 7.45] |
| Tura 2 | 5.75 (79 tur, 79 pytań)  95% CI [5.11, 6.38] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 4.55 (20 tur, 10 pytań)  95% CI [2.70, 6.60] |
| Ekstrakcja | 7.20 (20 tur, 10 pytań)  95% CI [5.90, 8.50] |
| Humanistyka | 6.45 (20 tur, 10 pytań)  95% CI [5.50, 7.40] |
| Matematyka | 8.37 (19 tur, 10 pytań)  95% CI [6.40, 10.00] |
| Wnioskowanie | 6.10 (20 tur, 10 pytań)  95% CI [4.45, 7.60] |
| Odgrywanie ról | 5.75 (20 tur, 10 pytań)  95% CI [4.35, 7.15] |
| Nauki ścisłe | 6.10 (20 tur, 10 pytań)  95% CI [5.40, 6.80] |
| Piśmiennictwo | 5.90 (20 tur, 10 pytań)  95% CI [4.95, 7.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.13 (78 tur, 40 pytań)  95% CI [5.22, 7.01] |
| bez referencji | 6.44 (81 tur, 41 pytań)  95% CI [5.88, 7.03] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.25
- **task_completion**: 2.01
- **usefulness**: 1.18
- **polish**: 0.84

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.7% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
