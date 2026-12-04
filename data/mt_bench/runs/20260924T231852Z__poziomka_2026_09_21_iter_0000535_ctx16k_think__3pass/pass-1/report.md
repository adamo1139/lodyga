# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T231852Z__poziomka_2026_09_21_iter_0000535_ctx16k_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.20**  (160 tur, 80 pytań; 95% CI [0.07, 0.38])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.26 (80 tur, 80 pytań)  95% CI [0.07, 0.56] |
| Tura 2 | 0.14 (80 tur, 80 pytań)  95% CI [0.03, 0.30] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.00, 1.85] |
| Ekstrakcja | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Humanistyka | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Matematyka | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Wnioskowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Odgrywanie ról | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Nauki ścisłe | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Piśmiennictwo | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.16 (79 tur, 40 pytań)  95% CI [0.01, 0.44] |
| bez referencji | 0.23 (81 tur, 41 pytań)  95% CI [0.09, 0.42] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.09
- **task_completion**: 0.06
- **usefulness**: 0.02
- **polish**: 0.04

## Odsetek odpowiedzi w języku polskim

**43.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 70 | 43.8% |
| inny język | 6 | 3.8% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 57 | 35.6% |
| nierozstrzygnięte (pewność < 0.5) | 20 | 12.5% |

Wykryte inne języki — bod_Tibt: 1, hun_Latn: 2, ktu_Latn: 1, por_Latn: 1, yue_Hant: 1.

## Tury bez oceny

Brak.
