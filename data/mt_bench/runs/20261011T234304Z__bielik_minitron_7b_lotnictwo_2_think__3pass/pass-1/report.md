# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_lotnictwo_2_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261011T234304Z__bielik_minitron_7b_lotnictwo_2_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.54**  (160 tur, 80 pytań; 95% CI [1.12, 2.01])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.89 (80 tur, 80 pytań)  95% CI [1.29, 2.54] |
| Tura 2 | 1.19 (80 tur, 80 pytań)  95% CI [0.76, 1.66] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Ekstrakcja | 3.20 (20 tur, 10 pytań)  95% CI [1.50, 4.95] |
| Humanistyka | 1.35 (20 tur, 10 pytań)  95% CI [0.50, 2.70] |
| Matematyka | 2.80 (20 tur, 10 pytań)  95% CI [1.20, 4.55] |
| Wnioskowanie | 1.40 (20 tur, 10 pytań)  95% CI [0.40, 2.50] |
| Odgrywanie ról | 1.45 (20 tur, 10 pytań)  95% CI [0.65, 2.40] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.70] |
| Piśmiennictwo | 1.55 (20 tur, 10 pytań)  95% CI [0.95, 2.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.47 (79 tur, 40 pytań)  95% CI [0.84, 2.17] |
| bez referencji | 1.60 (81 tur, 41 pytań)  95% CI [1.09, 2.20] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.57
- **usefulness**: 0.24
- **polish**: 0.11

## Odsetek odpowiedzi w języku polskim

**80.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 128 | 80.0% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 25 | 15.6% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

Brak.
