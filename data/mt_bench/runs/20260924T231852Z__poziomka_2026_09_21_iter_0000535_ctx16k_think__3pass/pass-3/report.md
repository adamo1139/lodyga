# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T231852Z__poziomka_2026_09_21_iter_0000535_ctx16k_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.28**  (160 tur, 80 pytań; 95% CI [0.11, 0.47])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.36 (80 tur, 80 pytań)  95% CI [0.11, 0.70] |
| Tura 2 | 0.19 (80 tur, 80 pytań)  95% CI [0.03, 0.42] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.50] |
| Ekstrakcja | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.90] |
| Humanistyka | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Matematyka | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.00, 1.50] |
| Odgrywanie ról | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.80] |
| Nauki ścisłe | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Piśmiennictwo | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.38 (79 tur, 40 pytań)  95% CI [0.09, 0.76] |
| bez referencji | 0.17 (81 tur, 41 pytań)  95% CI [0.06, 0.31] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.12
- **task_completion**: 0.09
- **usefulness**: 0.03
- **polish**: 0.04

## Odsetek odpowiedzi w języku polskim

**42.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 68 | 42.5% |
| inny język | 6 | 3.8% |
| brak treści językowej (tabele, kod, liczby) | 8 | 5.0% |
| pusta odpowiedź (model nic nie wygenerował) | 65 | 40.6% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.1% |

Wykryte inne języki — cmn_Hant: 2, glg_Latn: 1, lim_Latn: 1, mlt_Latn: 1, vec_Latn: 1.

## Tury bez oceny

Brak.
