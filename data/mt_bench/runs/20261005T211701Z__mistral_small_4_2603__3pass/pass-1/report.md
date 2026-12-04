# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T211701Z__mistral_small_4_2603__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.41**  (160 tur, 80 pytań; 95% CI [6.95, 7.86])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.91 (80 tur, 80 pytań)  95% CI [7.40, 8.41] |
| Tura 2 | 6.91 (80 tur, 80 pytań)  95% CI [6.31, 7.49] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.85 (20 tur, 10 pytań)  95% CI [6.25, 9.10] |
| Ekstrakcja | 8.75 (20 tur, 10 pytań)  95% CI [7.45, 9.70] |
| Humanistyka | 6.85 (20 tur, 10 pytań)  95% CI [6.20, 7.60] |
| Matematyka | 8.65 (20 tur, 10 pytań)  95% CI [6.90, 10.00] |
| Wnioskowanie | 7.50 (20 tur, 10 pytań)  95% CI [5.90, 8.80] |
| Odgrywanie ról | 6.25 (20 tur, 10 pytań)  95% CI [5.10, 7.25] |
| Nauki ścisłe | 6.55 (20 tur, 10 pytań)  95% CI [6.10, 6.95] |
| Piśmiennictwo | 6.90 (20 tur, 10 pytań)  95% CI [5.80, 7.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.81 (79 tur, 40 pytań)  95% CI [7.01, 8.51] |
| bez referencji | 7.02 (81 tur, 41 pytań)  95% CI [6.50, 7.52] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.65
- **task_completion**: 2.38
- **usefulness**: 1.48
- **polish**: 0.91

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

Brak.
