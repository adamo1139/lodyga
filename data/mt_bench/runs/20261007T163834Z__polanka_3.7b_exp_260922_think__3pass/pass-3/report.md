# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_exp_260922_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T163834Z__polanka_3.7b_exp_260922_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.89**  (158 tur, 80 pytań; 95% CI [0.69, 1.11])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.10 (79 tur, 79 pytań)  95% CI [0.76, 1.48] |
| Tura 2 | 0.68 (79 tur, 79 pytań)  95% CI [0.47, 0.90] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.60, 1.25] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.50, 1.60] |
| Matematyka | 0.94 (18 tur, 10 pytań)  95% CI [0.53, 1.38] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.50, 1.00] |
| Odgrywanie ról | 1.65 (20 tur, 10 pytań)  95% CI [0.95, 2.55] |
| Nauki ścisłe | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.55] |
| Piśmiennictwo | 1.55 (20 tur, 10 pytań)  95% CI [0.80, 2.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.60 (77 tur, 40 pytań)  95% CI [0.42, 0.78] |
| bez referencji | 1.17 (81 tur, 41 pytań)  95% CI [0.83, 1.54] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.27
- **task_completion**: 0.25
- **usefulness**: 0.07
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**84.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 134 | 84.8% |
| inny język | 13 | 8.2% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

Wykryte inne języki — eng_Latn: 13.

## Tury bez oceny

- invalid_json: 2
