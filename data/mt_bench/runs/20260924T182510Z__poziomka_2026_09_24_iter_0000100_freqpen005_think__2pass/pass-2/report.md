# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T182510Z__poziomka_2026_09_24_iter_0000100_freqpen005_think__2pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.69**  (158 tur, 80 pytań; 95% CI [0.49, 0.91])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.75 (79 tur, 79 pytań)  95% CI [0.42, 1.14] |
| Tura 2 | 0.63 (79 tur, 79 pytań)  95% CI [0.42, 0.86] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.00, 1.80] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.15] |
| Humanistyka | 0.80 (20 tur, 10 pytań)  95% CI [0.50, 1.15] |
| Matematyka | 0.68 (19 tur, 10 pytań)  95% CI [0.22, 1.32] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.15, 1.40] |
| Odgrywanie ról | 0.58 (19 tur, 10 pytań)  95% CI [0.11, 1.15] |
| Nauki ścisłe | 0.35 (20 tur, 10 pytań)  95% CI [0.15, 0.55] |
| Piśmiennictwo | 1.00 (20 tur, 10 pytań)  95% CI [0.30, 1.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.63 (78 tur, 40 pytań)  95% CI [0.33, 0.99] |
| bez referencji | 0.75 (80 tur, 41 pytań)  95% CI [0.50, 1.02] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.27
- **task_completion**: 0.22
- **usefulness**: 0.06
- **polish**: 0.15

## Odsetek odpowiedzi w języku polskim

**65.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 104 | 65.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 44 | 27.8% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 2
