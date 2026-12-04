# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T211701Z__mistral_small_4_2603__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.30**  (160 tur, 80 pytań; 95% CI [6.83, 7.76])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.96 (80 tur, 80 pytań)  95% CI [7.40, 8.50] |
| Tura 2 | 6.64 (80 tur, 80 pytań)  95% CI [6.03, 7.24] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.15 (20 tur, 10 pytań)  95% CI [7.05, 9.10] |
| Ekstrakcja | 8.95 (20 tur, 10 pytań)  95% CI [7.55, 10.00] |
| Humanistyka | 6.50 (20 tur, 10 pytań)  95% CI [5.20, 7.70] |
| Matematyka | 8.35 (20 tur, 10 pytań)  95% CI [7.10, 9.60] |
| Wnioskowanie | 7.35 (20 tur, 10 pytań)  95% CI [5.60, 8.90] |
| Odgrywanie ról | 6.50 (20 tur, 10 pytań)  95% CI [5.55, 7.45] |
| Nauki ścisłe | 6.30 (20 tur, 10 pytań)  95% CI [5.80, 6.75] |
| Piśmiennictwo | 6.30 (20 tur, 10 pytań)  95% CI [5.00, 7.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.81 (79 tur, 40 pytań)  95% CI [7.08, 8.49] |
| bez referencji | 6.80 (81 tur, 41 pytań)  95% CI [6.21, 7.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.62
- **task_completion**: 2.33
- **usefulness**: 1.42
- **polish**: 0.93

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 90.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

Brak.
