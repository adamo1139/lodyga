# Łodyga — wyniki (Łodyga 0.1)

- Model: slayer1b_1.09_instruct_26.11 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T163445Z__slayer1b_1.09_instruct_26.11/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.15**  (160 tur, 80 pytań; 95% CI [1.71, 2.62])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.44 (80 tur, 80 pytań)  95% CI [1.86, 3.04] |
| Tura 2 | 1.86 (80 tur, 80 pytań)  95% CI [1.44, 2.34] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.35] |
| Humanistyka | 4.10 (20 tur, 10 pytań)  95% CI [2.95, 5.25] |
| Matematyka | 1.00 (20 tur, 10 pytań)  95% CI [0.20, 1.95] |
| Wnioskowanie | 2.25 (20 tur, 10 pytań)  95% CI [1.25, 3.35] |
| Odgrywanie ról | 3.10 (20 tur, 10 pytań)  95% CI [1.75, 4.50] |
| Nauki ścisłe | 2.80 (20 tur, 10 pytań)  95% CI [1.70, 3.85] |
| Piśmiennictwo | 2.95 (20 tur, 10 pytań)  95% CI [1.90, 4.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.10 (79 tur, 40 pytań)  95% CI [0.70, 1.56] |
| bez referencji | 3.17 (81 tur, 41 pytań)  95% CI [2.57, 3.80] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.71
- **task_completion**: 0.61
- **usefulness**: 0.28
- **polish**: 0.56

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 92.5% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — deu_Latn: 1, min_Latn: 1.

## Tury bez oceny

Brak.
