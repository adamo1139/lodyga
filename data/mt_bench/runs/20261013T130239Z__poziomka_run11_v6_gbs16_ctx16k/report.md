# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run11_v6_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T130239Z__poziomka_run11_v6_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.16**  (160 tur, 80 pytań; 95% CI [1.80, 2.54])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.38 (80 tur, 80 pytań)  95% CI [1.85, 2.95] |
| Tura 2 | 1.95 (80 tur, 80 pytań)  95% CI [1.56, 2.36] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.25, 0.75] |
| Ekstrakcja | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.25] |
| Humanistyka | 3.20 (20 tur, 10 pytań)  95% CI [2.10, 4.30] |
| Matematyka | 2.15 (20 tur, 10 pytań)  95% CI [1.20, 3.40] |
| Wnioskowanie | 2.15 (20 tur, 10 pytań)  95% CI [1.35, 3.15] |
| Odgrywanie ról | 3.20 (20 tur, 10 pytań)  95% CI [2.25, 4.00] |
| Nauki ścisłe | 1.90 (20 tur, 10 pytań)  95% CI [1.00, 3.00] |
| Piśmiennictwo | 2.80 (20 tur, 10 pytań)  95% CI [2.15, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.53 (79 tur, 40 pytań)  95% CI [1.10, 2.03] |
| bez referencji | 2.78 (81 tur, 41 pytań)  95% CI [2.30, 3.27] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.66
- **task_completion**: 0.61
- **usefulness**: 0.27
- **polish**: 0.62

## Odsetek odpowiedzi w języku polskim

**85.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 136 | 85.0% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 8 | 5.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 15 | 9.4% |

Wykryte inne języki — nno_Latn: 1.

## Tury bez oceny

Brak.
