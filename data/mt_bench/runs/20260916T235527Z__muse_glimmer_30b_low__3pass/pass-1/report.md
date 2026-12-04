# Łodyga — wyniki (Łodyga 0.1)

- Model: muse_glimmer_30b_low · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T235527Z__muse_glimmer_30b_low__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**8.29**  (160 tur, 80 pytań; 95% CI [7.93, 8.63])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.64 (80 tur, 80 pytań)  95% CI [8.22, 9.03] |
| Tura 2 | 7.94 (80 tur, 80 pytań)  95% CI [7.45, 8.40] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.00 (20 tur, 10 pytań)  95% CI [8.45, 9.50] |
| Ekstrakcja | 9.05 (20 tur, 10 pytań)  95% CI [8.20, 9.75] |
| Humanistyka | 7.70 (20 tur, 10 pytań)  95% CI [6.70, 8.65] |
| Matematyka | 10.00 (20 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 8.50 (20 tur, 10 pytań)  95% CI [7.55, 9.40] |
| Odgrywanie ról | 7.95 (20 tur, 10 pytań)  95% CI [7.25, 8.60] |
| Nauki ścisłe | 7.00 (20 tur, 10 pytań)  95% CI [6.05, 7.85] |
| Piśmiennictwo | 7.10 (20 tur, 10 pytań)  95% CI [6.15, 8.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.72 (79 tur, 40 pytań)  95% CI [8.19, 9.18] |
| bez referencji | 7.86 (81 tur, 41 pytań)  95% CI [7.38, 8.34] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 3.08
- **task_completion**: 2.61
- **usefulness**: 1.70
- **polish**: 0.91

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
