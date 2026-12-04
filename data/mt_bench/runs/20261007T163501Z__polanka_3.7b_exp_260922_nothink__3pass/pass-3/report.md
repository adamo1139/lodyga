# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_exp_260922_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T163501Z__polanka_3.7b_exp_260922_nothink__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.26**  (160 tur, 80 pytań; 95% CI [1.00, 1.52])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.31 (80 tur, 80 pytań)  95% CI [0.97, 1.66] |
| Tura 2 | 1.20 (80 tur, 80 pytań)  95% CI [0.90, 1.54] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.15, 1.25] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.30, 1.45] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [0.85, 2.50] |
| Matematyka | 1.10 (20 tur, 10 pytań)  95% CI [0.70, 1.50] |
| Wnioskowanie | 1.30 (20 tur, 10 pytań)  95% CI [0.60, 2.15] |
| Odgrywanie ról | 2.15 (20 tur, 10 pytań)  95% CI [1.45, 2.90] |
| Nauki ścisłe | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.25] |
| Piśmiennictwo | 1.60 (20 tur, 10 pytań)  95% CI [0.85, 2.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.89 (79 tur, 40 pytań)  95% CI [0.59, 1.22] |
| bez referencji | 1.62 (81 tur, 41 pytań)  95% CI [1.26, 1.99] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.37
- **usefulness**: 0.13
- **polish**: 0.38

## Odsetek odpowiedzi w języku polskim

**90.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 90.0% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

Wykryte inne języki — deu_Latn: 1, eng_Latn: 1, lmo_Latn: 1.

## Tury bez oceny

Brak.
