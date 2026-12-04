# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001108Z__poziomka_instruct_2026_09_30_7__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.88**  (160 tur, 80 pytań; 95% CI [1.54, 2.24])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.20 (80 tur, 80 pytań)  95% CI [1.68, 2.76] |
| Tura 2 | 1.56 (80 tur, 80 pytań)  95% CI [1.19, 1.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 0.95] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.50, 1.10] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.45, 3.45] |
| Matematyka | 1.85 (20 tur, 10 pytań)  95% CI [0.75, 3.25] |
| Wnioskowanie | 2.50 (20 tur, 10 pytań)  95% CI [1.50, 3.55] |
| Odgrywanie ról | 2.15 (20 tur, 10 pytań)  95% CI [1.10, 3.30] |
| Nauki ścisłe | 1.75 (20 tur, 10 pytań)  95% CI [1.10, 2.40] |
| Piśmiennictwo | 2.90 (20 tur, 10 pytań)  95% CI [2.15, 3.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.44 (79 tur, 40 pytań)  95% CI [0.96, 1.98] |
| bez referencji | 2.31 (81 tur, 41 pytań)  95% CI [1.85, 2.77] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.64
- **task_completion**: 0.49
- **usefulness**: 0.20
- **polish**: 0.56

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

## Tury bez oceny

Brak.
