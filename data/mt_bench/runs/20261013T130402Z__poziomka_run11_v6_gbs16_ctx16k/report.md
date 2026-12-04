# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run11_v6_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T130402Z__poziomka_run11_v6_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.12**  (160 tur, 80 pytań; 95% CI [1.76, 2.52])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.42 (80 tur, 80 pytań)  95% CI [1.93, 2.96] |
| Tura 2 | 1.82 (80 tur, 80 pytań)  95% CI [1.41, 2.27] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.30, 2.10] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.55, 1.55] |
| Humanistyka | 3.10 (20 tur, 10 pytań)  95% CI [2.10, 4.15] |
| Matematyka | 1.15 (20 tur, 10 pytań)  95% CI [0.80, 1.50] |
| Wnioskowanie | 2.60 (20 tur, 10 pytań)  95% CI [1.60, 3.70] |
| Odgrywanie ról | 2.90 (20 tur, 10 pytań)  95% CI [1.70, 4.10] |
| Nauki ścisłe | 1.85 (20 tur, 10 pytań)  95% CI [1.05, 2.65] |
| Piśmiennictwo | 3.40 (20 tur, 10 pytań)  95% CI [2.50, 4.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.49 (79 tur, 40 pytań)  95% CI [1.06, 1.97] |
| bez referencji | 2.74 (81 tur, 41 pytań)  95% CI [2.21, 3.27] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.66
- **task_completion**: 0.61
- **usefulness**: 0.27
- **polish**: 0.59

## Odsetek odpowiedzi w języku polskim

**88.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 88.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 14 | 8.8% |

## Tury bez oceny

Brak.
