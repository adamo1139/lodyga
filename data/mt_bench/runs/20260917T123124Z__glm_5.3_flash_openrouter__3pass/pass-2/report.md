# Łodyga — wyniki (Łodyga 0.1)

- Model: glm_5.3_flash_openrouter · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260917T123124Z__glm_5.3_flash_openrouter__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**8.77**  (160 tur, 80 pytań; 95% CI [8.44, 9.07])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 9.09 (80 tur, 80 pytań)  95% CI [8.69, 9.44] |
| Tura 2 | 8.45 (80 tur, 80 pytań)  95% CI [8.04, 8.84] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.70 (20 tur, 10 pytań)  95% CI [9.55, 9.85] |
| Ekstrakcja | 9.10 (20 tur, 10 pytań)  95% CI [8.15, 10.00] |
| Humanistyka | 8.45 (20 tur, 10 pytań)  95% CI [7.55, 9.30] |
| Matematyka | 10.00 (20 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 8.75 (20 tur, 10 pytań)  95% CI [7.70, 9.65] |
| Odgrywanie ról | 8.20 (20 tur, 10 pytań)  95% CI [7.25, 9.00] |
| Nauki ścisłe | 8.30 (20 tur, 10 pytań)  95% CI [7.75, 8.80] |
| Piśmiennictwo | 7.65 (20 tur, 10 pytań)  95% CI [6.55, 8.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 9.24 (79 tur, 40 pytań)  95% CI [8.78, 9.62] |
| bez referencji | 8.31 (81 tur, 41 pytań)  95% CI [7.86, 8.72] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 3.31
- **task_completion**: 2.73
- **usefulness**: 1.81
- **polish**: 0.93

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

Brak.
