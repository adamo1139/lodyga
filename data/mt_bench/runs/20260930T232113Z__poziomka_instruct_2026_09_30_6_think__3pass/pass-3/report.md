# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T232113Z__poziomka_instruct_2026_09_30_6_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.11**  (160 tur, 80 pytań; 95% CI [0.82, 1.42])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.45 (80 tur, 80 pytań)  95% CI [0.99, 1.98] |
| Tura 2 | 0.76 (80 tur, 80 pytań)  95% CI [0.54, 1.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.70] |
| Humanistyka | 0.90 (20 tur, 10 pytań)  95% CI [0.35, 1.45] |
| Matematyka | 1.45 (20 tur, 10 pytań)  95% CI [0.35, 2.80] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.25] |
| Odgrywanie ról | 2.15 (20 tur, 10 pytań)  95% CI [1.10, 3.25] |
| Nauki ścisłe | 1.15 (20 tur, 10 pytań)  95% CI [0.65, 1.60] |
| Piśmiennictwo | 2.00 (20 tur, 10 pytań)  95% CI [1.20, 3.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.76 (79 tur, 40 pytań)  95% CI [0.41, 1.19] |
| bez referencji | 1.44 (81 tur, 41 pytań)  95% CI [1.04, 1.89] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.42
- **task_completion**: 0.34
- **usefulness**: 0.11
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**80.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 129 | 80.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 16 | 10.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — eng_Latn: 1.

## Tury bez oceny

Brak.
