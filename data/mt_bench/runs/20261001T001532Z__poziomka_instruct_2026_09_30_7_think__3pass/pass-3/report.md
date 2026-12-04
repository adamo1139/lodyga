# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001532Z__poziomka_instruct_2026_09_30_7_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.54**  (158 tur, 80 pytań; 95% CI [1.24, 1.87])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.03 (79 tur, 79 pytań)  95% CI [1.56, 2.53] |
| Tura 2 | 1.06 (79 tur, 79 pytań)  95% CI [0.77, 1.38] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.05, 1.20] |
| Ekstrakcja | 1.15 (20 tur, 10 pytań)  95% CI [0.70, 1.65] |
| Humanistyka | 1.55 (20 tur, 10 pytań)  95% CI [0.85, 2.30] |
| Matematyka | 1.22 (18 tur, 10 pytań)  95% CI [0.38, 2.32] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.50, 1.70] |
| Odgrywanie ról | 2.35 (20 tur, 10 pytań)  95% CI [1.45, 3.40] |
| Nauki ścisłe | 1.85 (20 tur, 10 pytań)  95% CI [1.40, 2.30] |
| Piśmiennictwo | 2.65 (20 tur, 10 pytań)  95% CI [1.70, 3.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.05 (77 tur, 40 pytań)  95% CI [0.70, 1.44] |
| bez referencji | 2.01 (81 tur, 41 pytań)  95% CI [1.59, 2.48] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.55
- **task_completion**: 0.46
- **usefulness**: 0.17
- **polish**: 0.36

## Odsetek odpowiedzi w języku polskim

**84.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 134 | 84.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 13 | 8.2% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

Wykryte inne języki — cmn_Hans: 1.

## Tury bez oceny

- invalid_json: 2
