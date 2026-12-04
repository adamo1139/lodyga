# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T225503Z__poziomka_2026_09_21_iter_0000535_freqpen005_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.41**  (160 tur, 80 pytań; 95% CI [0.28, 0.56])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.59 (80 tur, 80 pytań)  95% CI [0.36, 0.85] |
| Tura 2 | 0.24 (80 tur, 80 pytań)  95% CI [0.12, 0.36] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Humanistyka | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.00] |
| Wnioskowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.75] |
| Odgrywanie ról | 0.70 (20 tur, 10 pytań)  95% CI [0.30, 1.20] |
| Nauki ścisłe | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Piśmiennictwo | 0.95 (20 tur, 10 pytań)  95% CI [0.35, 1.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.30 (79 tur, 40 pytań)  95% CI [0.16, 0.46] |
| bez referencji | 0.52 (81 tur, 41 pytań)  95% CI [0.30, 0.77] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.13
- **task_completion**: 0.12
- **usefulness**: 0.02
- **polish**: 0.14

## Odsetek odpowiedzi w języku polskim

**67.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 108 | 67.5% |
| inny język | 8 | 5.0% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 29 | 18.1% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — afr_Latn: 1, ces_Latn: 1, cmn_Hans: 3, lat_Latn: 1, vec_Latn: 2.

## Tury bez oceny

Brak.
