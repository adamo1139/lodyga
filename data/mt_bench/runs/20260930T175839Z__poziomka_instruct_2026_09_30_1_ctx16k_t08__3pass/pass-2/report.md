# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T175839Z__poziomka_instruct_2026_09_30_1_ctx16k_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.52**  (160 tur, 80 pytań; 95% CI [1.18, 1.86])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.70 (80 tur, 80 pytań)  95% CI [1.25, 2.19] |
| Tura 2 | 1.34 (80 tur, 80 pytań)  95% CI [0.97, 1.71] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.20] |
| Humanistyka | 2.75 (20 tur, 10 pytań)  95% CI [1.70, 3.80] |
| Matematyka | 1.40 (20 tur, 10 pytań)  95% CI [0.55, 2.45] |
| Wnioskowanie | 1.25 (20 tur, 10 pytań)  95% CI [0.40, 2.30] |
| Odgrywanie ról | 3.00 (20 tur, 10 pytań)  95% CI [2.20, 3.75] |
| Nauki ścisłe | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.50] |
| Piśmiennictwo | 1.95 (20 tur, 10 pytań)  95% CI [1.10, 2.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.89 (79 tur, 40 pytań)  95% CI [0.52, 1.30] |
| bez referencji | 2.14 (81 tur, 41 pytań)  95% CI [1.65, 2.63] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.51
- **usefulness**: 0.23
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.2% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — cmn_Hant: 2.

## Tury bez oceny

Brak.
