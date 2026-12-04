# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T224116Z__bielik_minitron_7b_v3_instruct__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**6.58**  (159 tur, 80 pytań; 95% CI [6.05, 7.10])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.35 (79 tur, 79 pytań)  95% CI [6.73, 7.96] |
| Tura 2 | 5.81 (80 tur, 80 pytań)  95% CI [5.19, 6.42] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.45 (20 tur, 10 pytań)  95% CI [3.40, 7.55] |
| Ekstrakcja | 7.25 (20 tur, 10 pytań)  95% CI [5.90, 8.65] |
| Humanistyka | 6.50 (20 tur, 10 pytań)  95% CI [5.20, 7.80] |
| Matematyka | 8.55 (20 tur, 10 pytań)  95% CI [7.00, 10.00] |
| Wnioskowanie | 6.00 (20 tur, 10 pytań)  95% CI [4.80, 7.20] |
| Odgrywanie ról | 6.16 (19 tur, 10 pytań)  95% CI [4.72, 7.35] |
| Nauki ścisłe | 6.15 (20 tur, 10 pytań)  95% CI [5.20, 7.15] |
| Piśmiennictwo | 6.55 (20 tur, 10 pytań)  95% CI [5.85, 7.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.46 (79 tur, 40 pytań)  95% CI [5.58, 7.34] |
| bez referencji | 6.70 (80 tur, 41 pytań)  95% CI [6.16, 7.23] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.38
- **task_completion**: 2.09
- **usefulness**: 1.25
- **polish**: 0.86

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.7% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
