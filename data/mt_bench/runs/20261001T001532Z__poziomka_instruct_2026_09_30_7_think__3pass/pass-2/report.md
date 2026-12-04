# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001532Z__poziomka_instruct_2026_09_30_7_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 155 · Tury bez oceny: 5

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.26**  (155 tur, 79 pytań; 95% CI [0.98, 1.58])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.67 (78 tur, 78 pytań)  95% CI [1.23, 2.17] |
| Tura 2 | 0.86 (77 tur, 77 pytań)  95% CI [0.64, 1.10] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.16 (19 tur, 10 pytań)  95% CI [0.00, 0.33] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.45, 1.25] |
| Humanistyka | 0.90 (20 tur, 10 pytań)  95% CI [0.30, 1.70] |
| Matematyka | 1.72 (18 tur, 10 pytań)  95% CI [0.59, 3.06] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.45, 1.75] |
| Odgrywanie ról | 2.39 (18 tur, 9 pytań)  95% CI [1.61, 3.17] |
| Nauki ścisłe | 0.90 (20 tur, 10 pytań)  95% CI [0.60, 1.15] |
| Piśmiennictwo | 2.25 (20 tur, 10 pytań)  95% CI [1.40, 3.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.93 (76 tur, 40 pytań)  95% CI [0.58, 1.37] |
| bez referencji | 1.58 (79 tur, 40 pytań)  95% CI [1.18, 2.00] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.44
- **task_completion**: 0.39
- **usefulness**: 0.10
- **polish**: 0.34

## Odsetek odpowiedzi w języku polskim

**86.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 134 | 86.5% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 12 | 7.7% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.5% |

Wykryte inne języki — cmn_Hans: 1.

## Tury bez oceny

- invalid_json: 5
