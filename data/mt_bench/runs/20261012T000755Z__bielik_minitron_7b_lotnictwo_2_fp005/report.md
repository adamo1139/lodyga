# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_lotnictwo_2_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261012T000755Z__bielik_minitron_7b_lotnictwo_2_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.41**  (160 tur, 80 pytań; 95% CI [4.89, 5.93])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.00 (80 tur, 80 pytań)  95% CI [5.31, 6.67] |
| Tura 2 | 4.83 (80 tur, 80 pytań)  95% CI [4.25, 5.41] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 3.60 (20 tur, 10 pytań)  95% CI [1.95, 5.50] |
| Ekstrakcja | 5.65 (20 tur, 10 pytań)  95% CI [4.15, 7.15] |
| Humanistyka | 5.00 (20 tur, 10 pytań)  95% CI [3.85, 6.00] |
| Matematyka | 6.65 (20 tur, 10 pytań)  95% CI [5.20, 8.05] |
| Wnioskowanie | 5.30 (20 tur, 10 pytań)  95% CI [3.80, 6.85] |
| Odgrywanie ról | 5.60 (20 tur, 10 pytań)  95% CI [4.25, 6.75] |
| Nauki ścisłe | 5.75 (20 tur, 10 pytań)  95% CI [4.65, 6.80] |
| Piśmiennictwo | 5.75 (20 tur, 10 pytań)  95% CI [4.80, 6.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 5.05 (79 tur, 40 pytań)  95% CI [4.17, 5.92] |
| bez referencji | 5.77 (81 tur, 41 pytań)  95% CI [5.22, 6.29] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.89
- **task_completion**: 1.71
- **usefulness**: 0.98
- **polish**: 0.82

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 90.6% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — eng_Latn: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
