# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T180127Z__poziomka_instruct_2026_09_30_1_ctx16k_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.87**  (159 tur, 80 pytań; 95% CI [0.66, 1.11])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.21 (80 tur, 80 pytań)  95% CI [0.86, 1.61] |
| Tura 2 | 0.53 (79 tur, 79 pytań)  95% CI [0.34, 0.73] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.05, 1.05] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.30] |
| Humanistyka | 0.95 (20 tur, 10 pytań)  95% CI [0.60, 1.35] |
| Matematyka | 1.20 (20 tur, 10 pytań)  95% CI [0.50, 2.15] |
| Wnioskowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Odgrywanie ról | 1.58 (19 tur, 10 pytań)  95% CI [0.67, 2.58] |
| Nauki ścisłe | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Piśmiennictwo | 1.45 (20 tur, 10 pytań)  95% CI [1.00, 1.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.66 (79 tur, 40 pytań)  95% CI [0.38, 0.99] |
| bez referencji | 1.09 (80 tur, 41 pytań)  95% CI [0.79, 1.41] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.33
- **task_completion**: 0.28
- **usefulness**: 0.07
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**82.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 131 | 82.4% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 12 | 7.5% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.2% |

## Tury bez oceny

- invalid_json: 1
