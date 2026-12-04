# Łodyga — wyniki (Łodyga 0.1)

- Model: slayer1b_1.09_instruct_26.11 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T170546Z__slayer1b_1.09_instruct_26.11/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.13**  (160 tur, 80 pytań; 95% CI [1.73, 2.56])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.62 (80 tur, 80 pytań)  95% CI [2.01, 3.26] |
| Tura 2 | 1.64 (80 tur, 80 pytań)  95% CI [1.29, 2.00] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.05, 0.70] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.40, 1.10] |
| Humanistyka | 3.30 (20 tur, 10 pytań)  95% CI [2.35, 4.20] |
| Matematyka | 1.15 (20 tur, 10 pytań)  95% CI [0.15, 2.45] |
| Wnioskowanie | 2.20 (20 tur, 10 pytań)  95% CI [1.30, 3.35] |
| Odgrywanie ról | 3.00 (20 tur, 10 pytań)  95% CI [1.75, 4.35] |
| Nauki ścisłe | 3.00 (20 tur, 10 pytań)  95% CI [1.85, 4.10] |
| Piśmiennictwo | 3.30 (20 tur, 10 pytań)  95% CI [2.45, 4.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.16 (79 tur, 40 pytań)  95% CI [0.75, 1.65] |
| bez referencji | 3.07 (81 tur, 41 pytań)  95% CI [2.54, 3.62] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.68
- **task_completion**: 0.61
- **usefulness**: 0.26
- **polish**: 0.59

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — min_Latn: 1.

## Tury bez oceny

Brak.
