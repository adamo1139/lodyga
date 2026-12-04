# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603_think_rozum_pl · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T224106Z__mistral_small_4_2603_think_rozum_pl__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.95**  (160 tur, 80 pytań; 95% CI [7.56, 8.33])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.55 (80 tur, 80 pytań)  95% CI [8.09, 8.99] |
| Tura 2 | 7.35 (80 tur, 80 pytań)  95% CI [6.83, 7.89] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.75 (20 tur, 10 pytań)  95% CI [7.90, 9.50] |
| Ekstrakcja | 8.75 (20 tur, 10 pytań)  95% CI [7.50, 9.75] |
| Humanistyka | 7.00 (20 tur, 10 pytań)  95% CI [6.00, 7.95] |
| Matematyka | 9.70 (20 tur, 10 pytań)  95% CI [9.10, 10.00] |
| Wnioskowanie | 8.25 (20 tur, 10 pytań)  95% CI [6.80, 9.50] |
| Odgrywanie ról | 7.15 (20 tur, 10 pytań)  95% CI [6.45, 7.85] |
| Nauki ścisłe | 6.80 (20 tur, 10 pytań)  95% CI [5.95, 7.70] |
| Piśmiennictwo | 7.20 (20 tur, 10 pytań)  95% CI [6.45, 7.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.48 (79 tur, 40 pytań)  95% CI [7.84, 9.05] |
| bez referencji | 7.43 (81 tur, 41 pytań)  95% CI [6.98, 7.89] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.89
- **task_completion**: 2.54
- **usefulness**: 1.59
- **polish**: 0.93

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — cmn_Hant: 1, eus_Latn: 1.

## Tury bez oceny

Brak.
