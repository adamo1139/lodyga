# Łodyga — wyniki (Łodyga 0.1)

- Model: mimo_v2.5 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T185451Z__mimo_v2.5__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.48**  (160 tur, 80 pytań; 95% CI [6.96, 7.97])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.74 (80 tur, 80 pytań)  95% CI [7.14, 8.31] |
| Tura 2 | 7.22 (80 tur, 80 pytań)  95% CI [6.64, 7.79] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.35 (20 tur, 10 pytań)  95% CI [6.20, 8.50] |
| Ekstrakcja | 8.90 (20 tur, 10 pytań)  95% CI [7.55, 10.00] |
| Humanistyka | 5.75 (20 tur, 10 pytań)  95% CI [4.65, 6.80] |
| Matematyka | 10.00 (20 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 8.25 (20 tur, 10 pytań)  95% CI [6.65, 9.60] |
| Odgrywanie ról | 6.95 (20 tur, 10 pytań)  95% CI [5.50, 8.20] |
| Nauki ścisłe | 6.50 (20 tur, 10 pytań)  95% CI [5.60, 7.40] |
| Piśmiennictwo | 6.15 (20 tur, 10 pytań)  95% CI [5.00, 7.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.35 (79 tur, 40 pytań)  95% CI [7.59, 9.03] |
| bez referencji | 6.63 (81 tur, 41 pytań)  95% CI [6.04, 7.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.81
- **task_completion**: 2.42
- **usefulness**: 1.56
- **polish**: 0.69

## Odsetek odpowiedzi w języku polskim

**88.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 88.8% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — cmn_Hans: 1, deu_Latn: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
