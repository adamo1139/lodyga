# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run25_v8_jakosc50_gbs4_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T131703Z__poziomka_run25_v8_jakosc50_gbs4_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.24**  (160 tur, 80 pytań; 95% CI [1.87, 2.63])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.58 (80 tur, 80 pytań)  95% CI [2.04, 3.12] |
| Tura 2 | 1.91 (80 tur, 80 pytań)  95% CI [1.52, 2.33] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.65, 1.20] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.35] |
| Humanistyka | 3.00 (20 tur, 10 pytań)  95% CI [2.05, 3.90] |
| Matematyka | 1.70 (20 tur, 10 pytań)  95% CI [0.80, 2.90] |
| Wnioskowanie | 2.20 (20 tur, 10 pytań)  95% CI [1.30, 3.25] |
| Odgrywanie ról | 3.75 (20 tur, 10 pytań)  95% CI [2.55, 4.90] |
| Nauki ścisłe | 2.55 (20 tur, 10 pytań)  95% CI [1.60, 3.55] |
| Piśmiennictwo | 3.00 (20 tur, 10 pytań)  95% CI [2.30, 3.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.46 (79 tur, 40 pytań)  95% CI [1.06, 1.91] |
| bez referencji | 3.01 (81 tur, 41 pytań)  95% CI [2.50, 3.52] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.74
- **task_completion**: 0.61
- **usefulness**: 0.26
- **polish**: 0.63

## Odsetek odpowiedzi w języku polskim

**88.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 88.1% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.1% |

Wykryte inne języki — tat_Cyrl: 1.

## Tury bez oceny

Brak.
