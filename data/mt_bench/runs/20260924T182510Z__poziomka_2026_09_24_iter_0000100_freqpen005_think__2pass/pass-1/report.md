# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T182510Z__poziomka_2026_09_24_iter_0000100_freqpen005_think__2pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 152 · Tury bez oceny: 8

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.72**  (152 tur, 80 pytań; 95% CI [0.48, 1.01])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.89 (76 tur, 76 pytań)  95% CI [0.53, 1.33] |
| Tura 2 | 0.55 (76 tur, 76 pytań)  95% CI [0.33, 0.80] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (19 tur, 10 pytań)  95% CI [0.00, 0.16] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.75] |
| Humanistyka | 0.89 (19 tur, 10 pytań)  95% CI [0.33, 1.47] |
| Matematyka | 1.83 (18 tur, 10 pytań)  95% CI [0.47, 3.50] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.05] |
| Odgrywanie ról | 0.37 (19 tur, 10 pytań)  95% CI [0.00, 0.74] |
| Nauki ścisłe | 0.47 (19 tur, 10 pytań)  95% CI [0.16, 0.80] |
| Piśmiennictwo | 1.22 (18 tur, 10 pytań)  95% CI [0.47, 2.11] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.71 (76 tur, 40 pytań)  95% CI [0.33, 1.19] |
| bez referencji | 0.74 (76 tur, 41 pytań)  95% CI [0.45, 1.05] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.27
- **task_completion**: 0.25
- **usefulness**: 0.05
- **polish**: 0.15

## Odsetek odpowiedzi w języku polskim

**65.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 100 | 65.8% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.7% |
| pusta odpowiedź (model nic nie wygenerował) | 42 | 27.6% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.6% |

Wykryte inne języki — eng_Latn: 1, yue_Hant: 1.

## Tury bez oceny

- invalid_json: 8
