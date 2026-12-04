# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603_think_rozum_pl · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T224106Z__mistral_small_4_2603_think_rozum_pl__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.81**  (159 tur, 80 pytań; 95% CI [7.33, 8.25])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.45 (80 tur, 80 pytań)  95% CI [7.95, 8.91] |
| Tura 2 | 7.15 (79 tur, 79 pytań)  95% CI [6.56, 7.73] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.95 (20 tur, 10 pytań)  95% CI [6.20, 9.35] |
| Ekstrakcja | 9.15 (20 tur, 10 pytań)  95% CI [8.15, 9.90] |
| Humanistyka | 6.80 (20 tur, 10 pytań)  95% CI [5.70, 7.95] |
| Matematyka | 10.00 (19 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 8.05 (20 tur, 10 pytań)  95% CI [6.25, 9.50] |
| Odgrywanie ról | 6.90 (20 tur, 10 pytań)  95% CI [5.80, 8.05] |
| Nauki ścisłe | 6.95 (20 tur, 10 pytań)  95% CI [6.45, 7.40] |
| Piśmiennictwo | 6.75 (20 tur, 10 pytań)  95% CI [5.70, 7.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.47 (78 tur, 40 pytań)  95% CI [7.73, 9.13] |
| bez referencji | 7.16 (81 tur, 41 pytań)  95% CI [6.60, 7.71] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.84
- **task_completion**: 2.49
- **usefulness**: 1.54
- **polish**: 0.94

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 91.2% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

Wykryte inne języki — cmn_Hant: 1, eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
