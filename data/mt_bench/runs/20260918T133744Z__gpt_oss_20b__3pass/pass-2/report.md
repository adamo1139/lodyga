# Łodyga — wyniki (Łodyga 0.1)

- Model: gpt_oss_20b · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T133744Z__gpt_oss_20b__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.21**  (159 tur, 80 pytań; 95% CI [6.64, 7.77])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.58 (79 tur, 79 pytań)  95% CI [6.94, 8.20] |
| Tura 2 | 6.85 (80 tur, 80 pytań)  95% CI [6.20, 7.49] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.65 (20 tur, 10 pytań)  95% CI [9.45, 9.85] |
| Ekstrakcja | 8.20 (20 tur, 10 pytań)  95% CI [6.85, 9.40] |
| Humanistyka | 5.55 (20 tur, 10 pytań)  95% CI [4.55, 6.60] |
| Matematyka | 9.89 (19 tur, 10 pytań)  95% CI [9.68, 10.00] |
| Wnioskowanie | 7.95 (20 tur, 10 pytań)  95% CI [6.25, 9.25] |
| Odgrywanie ról | 4.80 (20 tur, 10 pytań)  95% CI [3.50, 6.00] |
| Nauki ścisłe | 5.60 (20 tur, 10 pytań)  95% CI [4.45, 6.75] |
| Piśmiennictwo | 6.20 (20 tur, 10 pytań)  95% CI [4.75, 7.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.42 (78 tur, 40 pytań)  95% CI [7.66, 9.09] |
| bez referencji | 6.05 (81 tur, 41 pytań)  95% CI [5.34, 6.77] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.70
- **task_completion**: 2.36
- **usefulness**: 1.45
- **polish**: 0.69

## Odsetek odpowiedzi w języku polskim

**88.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 88.7% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 3 | 1.9% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — cmn_Hant: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
