# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603_think_rozum_en · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T234922Z__mistral_small_4_2603_think_rozum_en/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.48**  (160 tur, 80 pytań; 95% CI [4.61, 6.34])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.22 (80 tur, 80 pytań)  95% CI [5.28, 7.15] |
| Tura 2 | 4.74 (80 tur, 80 pytań)  95% CI [3.80, 5.69] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 3.40 (20 tur, 10 pytań)  95% CI [0.90, 6.20] |
| Ekstrakcja | 5.40 (20 tur, 10 pytań)  95% CI [3.05, 7.60] |
| Humanistyka | 1.10 (20 tur, 10 pytań)  95% CI [0.00, 2.65] |
| Matematyka | 8.30 (20 tur, 10 pytań)  95% CI [6.10, 10.00] |
| Wnioskowanie | 8.70 (20 tur, 10 pytań)  95% CI [7.15, 9.80] |
| Odgrywanie ról | 7.65 (20 tur, 10 pytań)  95% CI [6.85, 8.45] |
| Nauki ścisłe | 2.85 (20 tur, 10 pytań)  95% CI [0.95, 4.85] |
| Piśmiennictwo | 6.45 (20 tur, 10 pytań)  95% CI [5.00, 7.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.29 (79 tur, 40 pytań)  95% CI [5.05, 7.44] |
| bez referencji | 4.69 (81 tur, 41 pytań)  95% CI [3.51, 5.84] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.02
- **task_completion**: 1.73
- **usefulness**: 1.09
- **polish**: 0.64

## Odsetek odpowiedzi w języku polskim

**60.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 97 | 60.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 55 | 34.4% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

Brak.
