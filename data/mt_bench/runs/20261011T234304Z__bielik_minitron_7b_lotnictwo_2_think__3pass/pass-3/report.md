# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_lotnictwo_2_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261011T234304Z__bielik_minitron_7b_lotnictwo_2_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.48**  (160 tur, 80 pytań; 95% CI [1.02, 1.98])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.98 (80 tur, 80 pytań)  95% CI [1.32, 2.66] |
| Tura 2 | 0.97 (80 tur, 80 pytań)  95% CI [0.56, 1.45] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 2.65 (20 tur, 10 pytań)  95% CI [1.30, 4.05] |
| Humanistyka | 0.90 (20 tur, 10 pytań)  95% CI [0.35, 1.55] |
| Matematyka | 3.60 (20 tur, 10 pytań)  95% CI [1.45, 6.05] |
| Wnioskowanie | 1.15 (20 tur, 10 pytań)  95% CI [0.00, 2.50] |
| Odgrywanie ról | 0.80 (20 tur, 10 pytań)  95% CI [0.15, 1.65] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.70] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.45, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.70 (79 tur, 40 pytań)  95% CI [0.90, 2.61] |
| bez referencji | 1.26 (81 tur, 41 pytań)  95% CI [0.86, 1.69] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.60
- **task_completion**: 0.53
- **usefulness**: 0.24
- **polish**: 0.11

## Odsetek odpowiedzi w języku polskim

**71.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 115 | 71.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 35 | 21.9% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

Brak.
