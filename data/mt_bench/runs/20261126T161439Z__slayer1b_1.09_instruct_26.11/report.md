# Łodyga — wyniki (Łodyga 0.1)

- Model: slayer1b_1.09_instruct_26.11 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T161439Z__slayer1b_1.09_instruct_26.11/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.14**  (160 tur, 80 pytań; 95% CI [1.73, 2.58])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.66 (80 tur, 80 pytań)  95% CI [2.09, 3.26] |
| Tura 2 | 1.62 (80 tur, 80 pytań)  95% CI [1.25, 2.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.95] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.50, 1.35] |
| Humanistyka | 3.50 (20 tur, 10 pytań)  95% CI [2.45, 4.55] |
| Matematyka | 0.95 (20 tur, 10 pytań)  95% CI [0.00, 2.15] |
| Wnioskowanie | 1.65 (20 tur, 10 pytań)  95% CI [1.20, 2.25] |
| Odgrywanie ról | 3.55 (20 tur, 10 pytań)  95% CI [2.10, 4.90] |
| Nauki ścisłe | 2.50 (20 tur, 10 pytań)  95% CI [1.65, 3.35] |
| Piśmiennictwo | 3.65 (20 tur, 10 pytań)  95% CI [2.60, 4.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.00 (79 tur, 40 pytań)  95% CI [0.66, 1.38] |
| bez referencji | 3.26 (81 tur, 41 pytań)  95% CI [2.69, 3.84] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.68
- **task_completion**: 0.61
- **usefulness**: 0.26
- **polish**: 0.59

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 92.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

## Tury bez oceny

Brak.
