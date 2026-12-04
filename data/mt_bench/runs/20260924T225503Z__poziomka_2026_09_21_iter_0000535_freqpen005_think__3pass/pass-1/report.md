# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T225503Z__poziomka_2026_09_21_iter_0000535_freqpen005_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.52**  (159 tur, 80 pytań; 95% CI [0.35, 0.72])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.74 (80 tur, 80 pytań)  95% CI [0.42, 1.12] |
| Tura 2 | 0.29 (79 tur, 79 pytań)  95% CI [0.16, 0.42] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.65] |
| Humanistyka | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.50] |
| Matematyka | 0.42 (19 tur, 10 pytań)  95% CI [0.20, 0.68] |
| Wnioskowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.80] |
| Odgrywanie ról | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.25] |
| Nauki ścisłe | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Piśmiennictwo | 1.30 (20 tur, 10 pytań)  95% CI [0.70, 1.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.38 (78 tur, 40 pytań)  95% CI [0.17, 0.68] |
| bez referencji | 0.64 (81 tur, 41 pytań)  95% CI [0.40, 0.91] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.20
- **task_completion**: 0.14
- **usefulness**: 0.04
- **polish**: 0.13

## Odsetek odpowiedzi w języku polskim

**61.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 98 | 61.6% |
| inny język | 11 | 6.9% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 31 | 19.5% |
| nierozstrzygnięte (pewność < 0.5) | 14 | 8.8% |

Wykryte inne języki — cmn_Hans: 1, cmn_Hant: 3, deu_Latn: 1, hun_Latn: 1, kin_Latn: 1, min_Latn: 1, tat_Cyrl: 1, vec_Latn: 2.

## Tury bez oceny

- invalid_json: 1
