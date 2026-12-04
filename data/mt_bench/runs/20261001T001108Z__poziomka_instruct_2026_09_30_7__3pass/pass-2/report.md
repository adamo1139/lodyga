# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001108Z__poziomka_instruct_2026_09_30_7__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.56**  (158 tur, 80 pytań; 95% CI [1.23, 1.91])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.85 (79 tur, 79 pytań)  95% CI [1.41, 2.32] |
| Tura 2 | 1.27 (79 tur, 79 pytań)  95% CI [0.89, 1.70] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Ekstrakcja | 1.20 (20 tur, 10 pytań)  95% CI [0.65, 1.85] |
| Humanistyka | 2.00 (20 tur, 10 pytań)  95% CI [1.35, 2.60] |
| Matematyka | 0.94 (18 tur, 10 pytań)  95% CI [0.59, 1.39] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.75, 3.00] |
| Odgrywanie ról | 2.50 (20 tur, 10 pytań)  95% CI [1.20, 3.90] |
| Nauki ścisłe | 1.45 (20 tur, 10 pytań)  95% CI [0.60, 2.40] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.70, 3.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.03 (77 tur, 40 pytań)  95% CI [0.67, 1.45] |
| bez referencji | 2.06 (81 tur, 41 pytań)  95% CI [1.59, 2.54] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.43
- **usefulness**: 0.16
- **polish**: 0.43

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — bjn_Latn: 1.

## Tury bez oceny

- invalid_json: 2
