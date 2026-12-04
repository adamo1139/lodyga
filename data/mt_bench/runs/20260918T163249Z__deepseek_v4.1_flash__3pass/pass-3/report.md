# Łodyga — wyniki (Łodyga 0.1)

- Model: deepseek_v4.1_flash · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T163249Z__deepseek_v4.1_flash__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**9.32**  (160 tur, 80 pytań; 95% CI [9.04, 9.56])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 9.53 (80 tur, 80 pytań)  95% CI [9.21, 9.76] |
| Tura 2 | 9.11 (80 tur, 80 pytań)  95% CI [8.72, 9.45] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.80 (20 tur, 10 pytań)  95% CI [9.60, 10.00] |
| Ekstrakcja | 9.25 (20 tur, 10 pytań)  95% CI [8.20, 9.90] |
| Humanistyka | 9.45 (20 tur, 10 pytań)  95% CI [9.00, 9.85] |
| Matematyka | 9.80 (20 tur, 10 pytań)  95% CI [9.40, 10.00] |
| Wnioskowanie | 8.95 (20 tur, 10 pytań)  95% CI [7.50, 10.00] |
| Odgrywanie ról | 9.55 (20 tur, 10 pytań)  95% CI [9.25, 9.80] |
| Nauki ścisłe | 8.95 (20 tur, 10 pytań)  95% CI [8.45, 9.45] |
| Piśmiennictwo | 8.80 (20 tur, 10 pytań)  95% CI [8.05, 9.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 9.33 (79 tur, 40 pytań)  95% CI [8.80, 9.73] |
| bez referencji | 9.31 (81 tur, 41 pytań)  95% CI [9.04, 9.54] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 3.61
- **task_completion**: 2.84
- **usefulness**: 1.89
- **polish**: 0.98

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.2% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — cmn_Hant: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
