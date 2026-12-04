# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_exp_260922_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T163501Z__polanka_3.7b_exp_260922_nothink__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.45**  (159 tur, 80 pytań; 95% CI [1.16, 1.76])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.60 (80 tur, 80 pytań)  95% CI [1.18, 2.09] |
| Tura 2 | 1.30 (79 tur, 79 pytań)  95% CI [0.99, 1.66] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.25, 2.05] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.30, 0.90] |
| Humanistyka | 1.50 (20 tur, 10 pytań)  95% CI [0.65, 2.55] |
| Matematyka | 1.40 (20 tur, 10 pytań)  95% CI [0.85, 1.95] |
| Wnioskowanie | 2.10 (20 tur, 10 pytań)  95% CI [1.15, 3.25] |
| Odgrywanie ról | 2.37 (19 tur, 10 pytań)  95% CI [1.58, 3.11] |
| Nauki ścisłe | 1.20 (20 tur, 10 pytań)  95% CI [0.60, 1.85] |
| Piśmiennictwo | 1.50 (20 tur, 10 pytań)  95% CI [0.90, 2.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.19 (79 tur, 40 pytań)  95% CI [0.78, 1.65] |
| bez referencji | 1.71 (80 tur, 41 pytań)  95% CI [1.33, 2.12] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.43
- **task_completion**: 0.44
- **usefulness**: 0.14
- **polish**: 0.44

## Odsetek odpowiedzi w języku polskim

**87.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 139 | 87.4% |
| inny język | 8 | 5.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — deu_Latn: 1, eng_Latn: 7.

## Tury bez oceny

- invalid_json: 1
