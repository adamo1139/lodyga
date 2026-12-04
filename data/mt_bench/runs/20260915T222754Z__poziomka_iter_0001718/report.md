# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_iter_0001718 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260915T222754Z__poziomka_iter_0001718/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.83**  (157 tur, 80 pytań; 95% CI [0.59, 1.10])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.00 (79 tur, 79 pytań)  95% CI [0.66, 1.39] |
| Tura 2 | 0.67 (78 tur, 78 pytań)  95% CI [0.41, 0.97] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.70, 1.50] |
| Matematyka | 1.11 (18 tur, 10 pytań)  95% CI [0.26, 2.25] |
| Wnioskowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Odgrywanie ról | 1.37 (19 tur, 10 pytań)  95% CI [0.60, 2.28] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 0.85] |
| Piśmiennictwo | 2.10 (20 tur, 10 pytań)  95% CI [1.25, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.42 (77 tur, 40 pytań)  95% CI [0.18, 0.74] |
| bez referencji | 1.24 (80 tur, 41 pytań)  95% CI [0.86, 1.64] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.32
- **task_completion**: 0.29
- **usefulness**: 0.10
- **polish**: 0.11

## Odsetek odpowiedzi w języku polskim

**89.2%** odpowiedzi uznano za polskie (heurystyka: polskie znaki diakrytyczne lub co najmniej dwa charakterystyczne polskie słowa; statystyka opisowa, nie czynnik mnożący wynik).

## Tury bez oceny

- invalid_json: 3
