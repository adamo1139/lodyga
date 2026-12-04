# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T180127Z__poziomka_instruct_2026_09_30_1_ctx16k_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.07**  (160 tur, 80 pytań; 95% CI [0.82, 1.34])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.43 (80 tur, 80 pytań)  95% CI [1.02, 1.86] |
| Tura 2 | 0.72 (80 tur, 80 pytań)  95% CI [0.49, 0.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.35] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.60, 1.70] |
| Matematyka | 1.45 (20 tur, 10 pytań)  95% CI [0.65, 2.30] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.45] |
| Odgrywanie ról | 1.95 (20 tur, 10 pytań)  95% CI [1.15, 2.70] |
| Nauki ścisłe | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.80] |
| Piśmiennictwo | 1.85 (20 tur, 10 pytań)  95% CI [1.00, 2.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.77 (79 tur, 40 pytań)  95% CI [0.46, 1.11] |
| bez referencji | 1.37 (81 tur, 41 pytań)  95% CI [1.00, 1.76] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.34
- **usefulness**: 0.09
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**88.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 88.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 6 | 3.8% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

## Tury bez oceny

Brak.
