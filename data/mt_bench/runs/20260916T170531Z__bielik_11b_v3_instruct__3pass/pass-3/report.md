# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T170531Z__bielik_11b_v3_instruct__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.74**  (159 tur, 80 pytań; 95% CI [7.31, 8.14])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.57 (79 tur, 79 pytań)  95% CI [8.10, 9.01] |
| Tura 2 | 6.91 (80 tur, 80 pytań)  95% CI [6.36, 7.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.25 (20 tur, 10 pytań)  95% CI [5.30, 8.90] |
| Ekstrakcja | 8.45 (20 tur, 10 pytań)  95% CI [7.20, 9.60] |
| Humanistyka | 7.89 (19 tur, 10 pytań)  95% CI [7.20, 8.67] |
| Matematyka | 9.50 (20 tur, 10 pytań)  95% CI [8.80, 10.00] |
| Wnioskowanie | 7.30 (20 tur, 10 pytań)  95% CI [6.45, 8.25] |
| Odgrywanie ról | 7.55 (20 tur, 10 pytań)  95% CI [6.10, 8.75] |
| Nauki ścisłe | 7.10 (20 tur, 10 pytań)  95% CI [6.60, 7.65] |
| Piśmiennictwo | 6.85 (20 tur, 10 pytań)  95% CI [6.25, 7.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.86 (79 tur, 40 pytań)  95% CI [7.10, 8.53] |
| bez referencji | 7.61 (80 tur, 41 pytań)  95% CI [7.21, 8.04] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.89
- **task_completion**: 2.36
- **usefulness**: 1.52
- **polish**: 0.97

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
