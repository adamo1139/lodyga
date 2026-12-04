# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T182101Z__poziomka_2026_09_24_iter_0000100_freqpen005__2pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.46**  (158 tur, 79 pytań; 95% CI [1.19, 1.74])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.73 (79 tur, 79 pytań)  95% CI [1.33, 2.19] |
| Tura 2 | 1.18 (79 tur, 79 pytań)  95% CI [0.87, 1.52] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.60] |
| Ekstrakcja | 1.25 (20 tur, 10 pytań)  95% CI [0.90, 1.65] |
| Humanistyka | 1.90 (20 tur, 10 pytań)  95% CI [1.30, 2.55] |
| Matematyka | 0.94 (18 tur, 9 pytań)  95% CI [0.61, 1.28] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.90, 2.75] |
| Odgrywanie ról | 2.35 (20 tur, 10 pytań)  95% CI [1.45, 3.35] |
| Nauki ścisłe | 1.20 (20 tur, 10 pytań)  95% CI [0.70, 1.80] |
| Piśmiennictwo | 1.90 (20 tur, 10 pytań)  95% CI [1.05, 2.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.05 (77 tur, 39 pytań)  95% CI [0.75, 1.40] |
| bez referencji | 1.84 (81 tur, 41 pytań)  95% CI [1.45, 2.26] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.42
- **usefulness**: 0.13
- **polish**: 0.43

## Odsetek odpowiedzi w języku polskim

**94.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 2
