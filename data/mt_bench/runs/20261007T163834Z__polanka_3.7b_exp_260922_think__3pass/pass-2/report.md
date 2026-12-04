# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_exp_260922_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T163834Z__polanka_3.7b_exp_260922_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.13**  (157 tur, 79 pytań; 95% CI [0.84, 1.43])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.33 (79 tur, 79 pytań)  95% CI [0.87, 1.84] |
| Tura 2 | 0.92 (78 tur, 78 pytań)  95% CI [0.64, 1.24] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.20] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.65, 1.95] |
| Matematyka | 2.29 (17 tur, 9 pytań)  95% CI [0.89, 4.15] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.35, 1.20] |
| Odgrywanie ról | 2.00 (20 tur, 10 pytań)  95% CI [1.15, 2.95] |
| Nauki ścisłe | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.25] |
| Piśmiennictwo | 1.35 (20 tur, 10 pytań)  95% CI [0.85, 1.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (76 tur, 39 pytań)  95% CI [0.46, 1.36] |
| bez referencji | 1.37 (81 tur, 41 pytań)  95% CI [1.02, 1.74] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.36
- **task_completion**: 0.31
- **usefulness**: 0.13
- **polish**: 0.32

## Odsetek odpowiedzi w języku polskim

**87.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 137 | 87.3% |
| inny język | 10 | 6.4% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

Wykryte inne języki — eng_Latn: 9, lmo_Latn: 1.

## Tury bez oceny

- invalid_json: 3
