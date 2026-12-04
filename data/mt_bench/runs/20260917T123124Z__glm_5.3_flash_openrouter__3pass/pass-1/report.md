# Łodyga — wyniki (Łodyga 0.1)

- Model: glm_5.3_flash_openrouter · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260917T123124Z__glm_5.3_flash_openrouter__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**8.79**  (160 tur, 80 pytań; 95% CI [8.47, 9.10])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 9.10 (80 tur, 80 pytań)  95% CI [8.74, 9.41] |
| Tura 2 | 8.49 (80 tur, 80 pytań)  95% CI [8.00, 8.91] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.60 (20 tur, 10 pytań)  95% CI [9.15, 9.95] |
| Ekstrakcja | 9.05 (20 tur, 10 pytań)  95% CI [8.25, 9.75] |
| Humanistyka | 7.60 (20 tur, 10 pytań)  95% CI [6.45, 8.60] |
| Matematyka | 10.00 (20 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 9.00 (20 tur, 10 pytań)  95% CI [8.00, 9.80] |
| Odgrywanie ról | 8.85 (20 tur, 10 pytań)  95% CI [7.95, 9.55] |
| Nauki ścisłe | 8.40 (20 tur, 10 pytań)  95% CI [7.60, 9.10] |
| Piśmiennictwo | 7.85 (20 tur, 10 pytań)  95% CI [7.10, 8.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 9.33 (79 tur, 40 pytań)  95% CI [8.91, 9.68] |
| bez referencji | 8.27 (81 tur, 41 pytań)  95% CI [7.81, 8.69] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 3.31
- **task_completion**: 2.73
- **usefulness**: 1.82
- **polish**: 0.93

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

Brak.
