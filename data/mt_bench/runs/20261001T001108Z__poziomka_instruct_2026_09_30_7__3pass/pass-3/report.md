# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001108Z__poziomka_instruct_2026_09_30_7__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.28**  (160 tur, 80 pytań; 95% CI [1.04, 1.54])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.48 (80 tur, 80 pytań)  95% CI [1.12, 1.85] |
| Tura 2 | 1.09 (80 tur, 80 pytań)  95% CI [0.80, 1.40] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.60] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.45] |
| Humanistyka | 1.70 (20 tur, 10 pytań)  95% CI [1.05, 2.30] |
| Matematyka | 1.25 (20 tur, 10 pytań)  95% CI [0.80, 1.70] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.55, 1.70] |
| Odgrywanie ról | 2.05 (20 tur, 10 pytań)  95% CI [1.10, 3.15] |
| Nauki ścisłe | 1.25 (20 tur, 10 pytań)  95% CI [0.70, 1.90] |
| Piśmiennictwo | 1.75 (20 tur, 10 pytań)  95% CI [1.10, 2.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.89 (79 tur, 40 pytań)  95% CI [0.64, 1.17] |
| bez referencji | 1.67 (81 tur, 41 pytań)  95% CI [1.30, 2.06] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.32
- **usefulness**: 0.09
- **polish**: 0.46

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

Brak.
