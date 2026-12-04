# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_4.5b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T152457Z__bielik_4.5b_v3_instruct__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.62**  (159 tur, 80 pytań; 95% CI [5.06, 6.18])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.22 (80 tur, 80 pytań)  95% CI [5.54, 6.89] |
| Tura 2 | 5.01 (79 tur, 79 pytań)  95% CI [4.38, 5.66] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.90 (20 tur, 10 pytań)  95% CI [4.30, 7.35] |
| Ekstrakcja | 5.70 (20 tur, 10 pytań)  95% CI [4.00, 7.40] |
| Humanistyka | 4.95 (20 tur, 10 pytań)  95% CI [3.55, 6.35] |
| Matematyka | 8.16 (19 tur, 10 pytań)  95% CI [6.32, 9.59] |
| Wnioskowanie | 5.05 (20 tur, 10 pytań)  95% CI [3.60, 6.50] |
| Odgrywanie ról | 5.85 (20 tur, 10 pytań)  95% CI [4.45, 7.20] |
| Nauki ścisłe | 4.70 (20 tur, 10 pytań)  95% CI [3.55, 6.00] |
| Piśmiennictwo | 4.80 (20 tur, 10 pytań)  95% CI [3.85, 5.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 5.87 (78 tur, 40 pytań)  95% CI [4.94, 6.81] |
| bez referencji | 5.38 (81 tur, 41 pytań)  95% CI [4.74, 6.00] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.01
- **task_completion**: 1.79
- **usefulness**: 1.05
- **polish**: 0.77

## Odsetek odpowiedzi w języku polskim

**98.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 156 | 98.1% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
