# Łodyga — wyniki (Łodyga 0.1)

- Model: deepseek_v4.1_flash · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T163249Z__deepseek_v4.1_flash__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**9.22**  (160 tur, 80 pytań; 95% CI [8.95, 9.47])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 9.50 (80 tur, 80 pytań)  95% CI [9.18, 9.75] |
| Tura 2 | 8.95 (80 tur, 80 pytań)  95% CI [8.56, 9.30] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.80 (20 tur, 10 pytań)  95% CI [9.60, 10.00] |
| Ekstrakcja | 9.25 (20 tur, 10 pytań)  95% CI [8.00, 10.00] |
| Humanistyka | 8.65 (20 tur, 10 pytań)  95% CI [7.80, 9.45] |
| Matematyka | 10.00 (20 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 9.15 (20 tur, 10 pytań)  95% CI [8.20, 9.85] |
| Odgrywanie ról | 9.45 (20 tur, 10 pytań)  95% CI [9.05, 9.80] |
| Nauki ścisłe | 8.95 (20 tur, 10 pytań)  95% CI [8.40, 9.45] |
| Piśmiennictwo | 8.55 (20 tur, 10 pytań)  95% CI [7.90, 9.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 9.41 (79 tur, 40 pytań)  95% CI [8.95, 9.75] |
| bez referencji | 9.05 (81 tur, 41 pytań)  95% CI [8.71, 9.36] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 3.57
- **task_completion**: 2.83
- **usefulness**: 1.85
- **polish**: 0.98

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — cmn_Hant: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
