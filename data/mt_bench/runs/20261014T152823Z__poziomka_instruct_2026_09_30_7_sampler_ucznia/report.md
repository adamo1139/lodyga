# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_sampler_ucznia · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261014T152823Z__poziomka_instruct_2026_09_30_7_sampler_ucznia/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.62**  (160 tur, 80 pytań; 95% CI [1.27, 1.99])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.77 (80 tur, 80 pytań)  95% CI [1.30, 2.29] |
| Tura 2 | 1.48 (80 tur, 80 pytań)  95% CI [1.07, 1.91] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 1.10 (20 tur, 10 pytań)  95% CI [0.45, 1.90] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.90, 3.70] |
| Matematyka | 1.05 (20 tur, 10 pytań)  95% CI [0.20, 2.10] |
| Wnioskowanie | 1.40 (20 tur, 10 pytań)  95% CI [0.45, 2.65] |
| Odgrywanie ról | 1.95 (20 tur, 10 pytań)  95% CI [1.05, 3.05] |
| Nauki ścisłe | 1.75 (20 tur, 10 pytań)  95% CI [0.95, 2.55] |
| Piśmiennictwo | 2.85 (20 tur, 10 pytań)  95% CI [2.35, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.86 (79 tur, 40 pytań)  95% CI [0.45, 1.33] |
| bez referencji | 2.37 (81 tur, 41 pytań)  95% CI [1.95, 2.79] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.51
- **usefulness**: 0.22
- **polish**: 0.27

## Odsetek odpowiedzi w języku polskim

**96.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 155 | 96.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

## Tury bez oceny

Brak.
