# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_lotnictwo_2 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261011T232837Z__bielik_minitron_7b_lotnictwo_2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.33**  (160 tur, 80 pytań; 95% CI [4.77, 5.89])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 5.90 (80 tur, 80 pytań)  95% CI [5.21, 6.59] |
| Tura 2 | 4.76 (80 tur, 80 pytań)  95% CI [4.09, 5.42] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 2.90 (20 tur, 10 pytań)  95% CI [1.20, 4.95] |
| Ekstrakcja | 6.10 (20 tur, 10 pytań)  95% CI [4.60, 7.65] |
| Humanistyka | 5.40 (20 tur, 10 pytań)  95% CI [4.05, 6.75] |
| Matematyka | 6.95 (20 tur, 10 pytań)  95% CI [6.05, 7.95] |
| Wnioskowanie | 4.10 (20 tur, 10 pytań)  95% CI [2.65, 5.80] |
| Odgrywanie ról | 5.75 (20 tur, 10 pytań)  95% CI [4.20, 7.10] |
| Nauki ścisłe | 5.10 (20 tur, 10 pytań)  95% CI [3.90, 6.20] |
| Piśmiennictwo | 6.35 (20 tur, 10 pytań)  95% CI [5.50, 7.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 4.65 (79 tur, 40 pytań)  95% CI [3.73, 5.56] |
| bez referencji | 6.00 (81 tur, 41 pytań)  95% CI [5.38, 6.59] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.93
- **task_completion**: 1.61
- **usefulness**: 0.96
- **polish**: 0.82

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
