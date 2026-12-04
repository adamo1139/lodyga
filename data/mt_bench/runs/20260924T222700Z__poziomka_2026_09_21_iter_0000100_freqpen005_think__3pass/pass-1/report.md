# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000100_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T222700Z__poziomka_2026_09_21_iter_0000100_freqpen005_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.29**  (158 tur, 80 pytań; 95% CI [0.18, 0.43])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.34 (79 tur, 79 pytań)  95% CI [0.19, 0.52] |
| Tura 2 | 0.24 (79 tur, 79 pytań)  95% CI [0.10, 0.42] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Humanistyka | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Matematyka | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.50] |
| Wnioskowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Odgrywanie ról | 0.84 (19 tur, 10 pytań)  95% CI [0.21, 1.70] |
| Nauki ścisłe | 0.21 (19 tur, 10 pytań)  95% CI [0.00, 0.44] |
| Piśmiennictwo | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.18 (78 tur, 40 pytań)  95% CI [0.09, 0.28] |
| bez referencji | 0.40 (80 tur, 41 pytań)  95% CI [0.20, 0.65] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.12
- **task_completion**: 0.07
- **usefulness**: 0.03
- **polish**: 0.08

## Odsetek odpowiedzi w języku polskim

**43.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 68 | 43.0% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 80 | 50.6% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — cmn_Hant: 1, eng_Latn: 1.

## Tury bez oceny

- invalid_json: 2
