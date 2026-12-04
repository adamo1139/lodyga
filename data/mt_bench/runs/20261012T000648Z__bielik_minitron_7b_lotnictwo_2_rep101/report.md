# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_lotnictwo_2_rep101 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261012T000648Z__bielik_minitron_7b_lotnictwo_2_rep101/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.44**  (160 tur, 80 pytań; 95% CI [4.91, 5.96])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.21 (80 tur, 80 pytań)  95% CI [5.54, 6.85] |
| Tura 2 | 4.67 (80 tur, 80 pytań)  95% CI [4.10, 5.25] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 2.90 (20 tur, 10 pytań)  95% CI [1.50, 4.40] |
| Ekstrakcja | 6.45 (20 tur, 10 pytań)  95% CI [5.55, 7.30] |
| Humanistyka | 5.45 (20 tur, 10 pytań)  95% CI [4.35, 6.65] |
| Matematyka | 7.65 (20 tur, 10 pytań)  95% CI [6.40, 8.80] |
| Wnioskowanie | 4.25 (20 tur, 10 pytań)  95% CI [2.75, 5.80] |
| Odgrywanie ról | 6.00 (20 tur, 10 pytań)  95% CI [4.65, 7.15] |
| Nauki ścisłe | 5.25 (20 tur, 10 pytań)  95% CI [4.10, 6.35] |
| Piśmiennictwo | 5.60 (20 tur, 10 pytań)  95% CI [4.60, 6.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 4.85 (79 tur, 40 pytań)  95% CI [3.94, 5.74] |
| bez referencji | 6.02 (81 tur, 41 pytań)  95% CI [5.52, 6.53] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.89
- **task_completion**: 1.67
- **usefulness**: 1.02
- **polish**: 0.86

## Odsetek odpowiedzi w języku polskim

**93.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 93.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

Brak.
