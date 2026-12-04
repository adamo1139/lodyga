# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T170531Z__bielik_11b_v3_instruct__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.55**  (160 tur, 80 pytań; 95% CI [7.11, 7.98])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.10 (80 tur, 80 pytań)  95% CI [7.55, 8.60] |
| Tura 2 | 7.00 (80 tur, 80 pytań)  95% CI [6.40, 7.59] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.40 (20 tur, 10 pytań)  95% CI [4.70, 8.10] |
| Ekstrakcja | 8.45 (20 tur, 10 pytań)  95% CI [7.30, 9.50] |
| Humanistyka | 7.55 (20 tur, 10 pytań)  95% CI [6.45, 8.65] |
| Matematyka | 9.00 (20 tur, 10 pytań)  95% CI [7.75, 10.00] |
| Wnioskowanie | 7.40 (20 tur, 10 pytań)  95% CI [6.55, 8.40] |
| Odgrywanie ról | 7.30 (20 tur, 10 pytań)  95% CI [6.05, 8.45] |
| Nauki ścisłe | 7.15 (20 tur, 10 pytań)  95% CI [6.50, 7.80] |
| Piśmiennictwo | 7.15 (20 tur, 10 pytań)  95% CI [6.20, 8.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.49 (79 tur, 40 pytań)  95% CI [6.76, 8.18] |
| bez referencji | 7.60 (81 tur, 41 pytań)  95% CI [7.10, 8.10] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.84
- **task_completion**: 2.32
- **usefulness**: 1.51
- **polish**: 0.89

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
