# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T211701Z__mistral_small_4_2603__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.58**  (159 tur, 80 pytań; 95% CI [7.14, 8.01])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.30 (80 tur, 80 pytań)  95% CI [7.78, 8.78] |
| Tura 2 | 6.86 (79 tur, 79 pytań)  95% CI [6.29, 7.43] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.60 (20 tur, 10 pytań)  95% CI [6.50, 8.55] |
| Ekstrakcja | 9.30 (20 tur, 10 pytań)  95% CI [8.30, 9.95] |
| Humanistyka | 6.90 (20 tur, 10 pytań)  95% CI [5.95, 7.80] |
| Matematyka | 9.63 (19 tur, 10 pytań)  95% CI [8.83, 10.00] |
| Wnioskowanie | 6.90 (20 tur, 10 pytań)  95% CI [5.25, 8.30] |
| Odgrywanie ról | 6.75 (20 tur, 10 pytań)  95% CI [5.85, 7.55] |
| Nauki ścisłe | 6.20 (20 tur, 10 pytań)  95% CI [5.50, 6.90] |
| Piśmiennictwo | 7.50 (20 tur, 10 pytań)  95% CI [6.45, 8.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.74 (78 tur, 40 pytań)  95% CI [6.99, 8.43] |
| bez referencji | 7.43 (81 tur, 41 pytań)  95% CI [6.95, 7.92] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.74
- **task_completion**: 2.41
- **usefulness**: 1.48
- **polish**: 0.96

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
