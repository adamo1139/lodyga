# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T205105Z__poziomka_2026_09_24_iter_0000100_freqpen005_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.21**  (159 tur, 80 pytań; 95% CI [0.96, 1.49])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.68 (79 tur, 79 pytań)  95% CI [1.23, 2.19] |
| Tura 2 | 0.75 (80 tur, 80 pytań)  95% CI [0.54, 0.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.55] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.70, 1.95] |
| Matematyka | 0.89 (19 tur, 10 pytań)  95% CI [0.40, 1.60] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.60, 1.40] |
| Odgrywanie ról | 1.30 (20 tur, 10 pytań)  95% CI [0.60, 2.05] |
| Nauki ścisłe | 1.15 (20 tur, 10 pytań)  95% CI [0.60, 1.70] |
| Piśmiennictwo | 2.50 (20 tur, 10 pytań)  95% CI [1.80, 3.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.99 (78 tur, 40 pytań)  95% CI [0.66, 1.36] |
| bez referencji | 1.43 (81 tur, 41 pytań)  95% CI [1.06, 1.82] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.45
- **task_completion**: 0.42
- **usefulness**: 0.11
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**84.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 135 | 84.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 13 | 8.2% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

## Tury bez oceny

- invalid_json: 1
