# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run10_v4_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T102633Z__poziomka_run10_v4_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.03**  (160 tur, 80 pytań; 95% CI [1.65, 2.44])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.51 (80 tur, 80 pytań)  95% CI [1.95, 3.10] |
| Tura 2 | 1.55 (80 tur, 80 pytań)  95% CI [1.21, 1.91] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.40, 1.10] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.65, 1.30] |
| Humanistyka | 3.50 (20 tur, 10 pytań)  95% CI [2.50, 4.50] |
| Matematyka | 1.45 (20 tur, 10 pytań)  95% CI [0.65, 2.65] |
| Wnioskowanie | 1.45 (20 tur, 10 pytań)  95% CI [0.60, 2.70] |
| Odgrywanie ról | 2.65 (20 tur, 10 pytań)  95% CI [1.50, 3.80] |
| Nauki ścisłe | 1.90 (20 tur, 10 pytań)  95% CI [1.10, 2.85] |
| Piśmiennictwo | 3.55 (20 tur, 10 pytań)  95% CI [2.75, 4.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.14 (79 tur, 40 pytań)  95% CI [0.77, 1.61] |
| bez referencji | 2.90 (81 tur, 41 pytań)  95% CI [2.40, 3.41] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.66
- **task_completion**: 0.53
- **usefulness**: 0.24
- **polish**: 0.61

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

## Tury bez oceny

Brak.
