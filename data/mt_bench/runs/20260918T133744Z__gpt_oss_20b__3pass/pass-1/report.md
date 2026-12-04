# Łodyga — wyniki (Łodyga 0.1)

- Model: gpt_oss_20b · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T133744Z__gpt_oss_20b__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.25**  (160 tur, 80 pytań; 95% CI [6.73, 7.76])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.61 (80 tur, 80 pytań)  95% CI [7.04, 8.16] |
| Tura 2 | 6.89 (80 tur, 80 pytań)  95% CI [6.29, 7.49] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.80 (20 tur, 10 pytań)  95% CI [7.85, 9.55] |
| Ekstrakcja | 8.40 (20 tur, 10 pytań)  95% CI [7.30, 9.40] |
| Humanistyka | 5.70 (20 tur, 10 pytań)  95% CI [4.70, 6.75] |
| Matematyka | 9.75 (20 tur, 10 pytań)  95% CI [9.35, 10.00] |
| Wnioskowanie | 7.65 (20 tur, 10 pytań)  95% CI [5.85, 9.20] |
| Odgrywanie ról | 5.65 (20 tur, 10 pytań)  95% CI [4.65, 6.55] |
| Nauki ścisłe | 5.90 (20 tur, 10 pytań)  95% CI [4.95, 7.00] |
| Piśmiennictwo | 6.15 (20 tur, 10 pytań)  95% CI [4.75, 7.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.20 (79 tur, 40 pytań)  95% CI [7.47, 8.85] |
| bez referencji | 6.32 (81 tur, 41 pytań)  95% CI [5.69, 6.96] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.67
- **task_completion**: 2.40
- **usefulness**: 1.46
- **polish**: 0.72

## Odsetek odpowiedzi w języku polskim

**89.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 89.4% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

Wykryte inne języki — cmn_Hant: 1, ekk_Latn: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
