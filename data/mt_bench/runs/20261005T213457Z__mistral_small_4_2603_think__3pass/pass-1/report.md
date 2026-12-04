# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T213457Z__mistral_small_4_2603_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.89**  (160 tur, 80 pytań; 95% CI [7.44, 8.32])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.56 (80 tur, 80 pytań)  95% CI [8.07, 9.01] |
| Tura 2 | 7.21 (80 tur, 80 pytań)  95% CI [6.54, 7.84] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.10 (20 tur, 10 pytań)  95% CI [8.45, 9.65] |
| Ekstrakcja | 8.60 (20 tur, 10 pytań)  95% CI [6.90, 9.90] |
| Humanistyka | 6.40 (20 tur, 10 pytań)  95% CI [5.25, 7.55] |
| Matematyka | 9.65 (20 tur, 10 pytań)  95% CI [8.95, 10.00] |
| Wnioskowanie | 8.60 (20 tur, 10 pytań)  95% CI [7.60, 9.45] |
| Odgrywanie ról | 7.65 (20 tur, 10 pytań)  95% CI [6.50, 8.75] |
| Nauki ścisłe | 6.15 (20 tur, 10 pytań)  95% CI [5.50, 6.75] |
| Piśmiennictwo | 6.95 (20 tur, 10 pytań)  95% CI [5.90, 7.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.63 (79 tur, 40 pytań)  95% CI [8.00, 9.19] |
| bez referencji | 7.16 (81 tur, 41 pytań)  95% CI [6.57, 7.74] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.88
- **task_completion**: 2.52
- **usefulness**: 1.56
- **polish**: 0.93

## Odsetek odpowiedzi w języku polskim

**88.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 88.1% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 5 | 3.1% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — eng_Latn: 1, eus_Latn: 1.

## Tury bez oceny

Brak.
