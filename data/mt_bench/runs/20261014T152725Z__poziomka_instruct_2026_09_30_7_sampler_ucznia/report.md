# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_sampler_ucznia · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261014T152725Z__poziomka_instruct_2026_09_30_7_sampler_ucznia/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.61**  (160 tur, 80 pytań; 95% CI [1.28, 1.96])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.89 (80 tur, 80 pytań)  95% CI [1.39, 2.44] |
| Tura 2 | 1.32 (80 tur, 80 pytań)  95% CI [0.99, 1.69] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.10] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.80, 3.95] |
| Matematyka | 1.05 (20 tur, 10 pytań)  95% CI [0.20, 2.15] |
| Wnioskowanie | 1.55 (20 tur, 10 pytań)  95% CI [0.70, 2.50] |
| Odgrywanie ról | 2.05 (20 tur, 10 pytań)  95% CI [1.35, 2.80] |
| Nauki ścisłe | 1.45 (20 tur, 10 pytań)  95% CI [0.85, 2.15] |
| Piśmiennictwo | 3.00 (20 tur, 10 pytań)  95% CI [2.45, 3.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.89 (79 tur, 40 pytań)  95% CI [0.53, 1.30] |
| bez referencji | 2.31 (81 tur, 41 pytań)  95% CI [1.89, 2.76] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.59
- **task_completion**: 0.53
- **usefulness**: 0.20
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

## Tury bez oceny

Brak.
