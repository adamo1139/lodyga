# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_sampler_ucznia · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261014T152901Z__poziomka_instruct_2026_09_30_7_sampler_ucznia/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.38**  (160 tur, 80 pytań; 95% CI [1.08, 1.70])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.46 (80 tur, 80 pytań)  95% CI [1.05, 1.93] |
| Tura 2 | 1.30 (80 tur, 80 pytań)  95% CI [0.97, 1.65] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.00, 1.65] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 0.90] |
| Humanistyka | 2.15 (20 tur, 10 pytań)  95% CI [1.30, 3.10] |
| Matematyka | 0.95 (20 tur, 10 pytań)  95% CI [0.20, 2.10] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.05] |
| Odgrywanie ról | 1.95 (20 tur, 10 pytań)  95% CI [1.10, 2.75] |
| Nauki ścisłe | 1.35 (20 tur, 10 pytań)  95% CI [0.80, 1.95] |
| Piśmiennictwo | 2.80 (20 tur, 10 pytań)  95% CI [2.15, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.68 (79 tur, 40 pytań)  95% CI [0.37, 1.08] |
| bez referencji | 2.06 (81 tur, 41 pytań)  95% CI [1.67, 2.47] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.54
- **task_completion**: 0.42
- **usefulness**: 0.17
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**93.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 93.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

Brak.
