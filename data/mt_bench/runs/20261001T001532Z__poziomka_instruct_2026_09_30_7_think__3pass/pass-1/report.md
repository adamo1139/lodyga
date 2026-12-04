# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001532Z__poziomka_instruct_2026_09_30_7_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.41**  (156 tur, 79 pytań; 95% CI [1.10, 1.73])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.81 (78 tur, 78 pytań)  95% CI [1.32, 2.36] |
| Tura 2 | 1.01 (78 tur, 78 pytań)  95% CI [0.68, 1.38] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 1.40 (20 tur, 10 pytań)  95% CI [0.75, 2.15] |
| Humanistyka | 1.80 (20 tur, 10 pytań)  95% CI [1.05, 2.50] |
| Matematyka | 1.12 (16 tur, 9 pytań)  95% CI [0.19, 2.40] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.25, 1.80] |
| Odgrywanie ról | 2.00 (20 tur, 10 pytań)  95% CI [1.05, 3.10] |
| Nauki ścisłe | 1.35 (20 tur, 10 pytań)  95% CI [0.90, 1.80] |
| Piśmiennictwo | 2.40 (20 tur, 10 pytań)  95% CI [1.50, 3.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.88 (75 tur, 39 pytań)  95% CI [0.51, 1.30] |
| bez referencji | 1.90 (81 tur, 41 pytań)  95% CI [1.49, 2.34] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.54
- **task_completion**: 0.45
- **usefulness**: 0.13
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**80.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 125 | 80.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 17 | 10.9% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 7.1% |

## Tury bez oceny

- invalid_json: 4
