# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run10_v4_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T103132Z__poziomka_run10_v4_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.07**  (159 tur, 80 pytań; 95% CI [1.69, 2.45])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.48 (80 tur, 80 pytań)  95% CI [1.94, 3.02] |
| Tura 2 | 1.66 (79 tur, 79 pytań)  95% CI [1.27, 2.06] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.58 (19 tur, 10 pytań)  95% CI [0.15, 1.11] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.50, 1.10] |
| Humanistyka | 3.45 (20 tur, 10 pytań)  95% CI [2.65, 4.25] |
| Matematyka | 2.10 (20 tur, 10 pytań)  95% CI [1.00, 3.35] |
| Wnioskowanie | 2.25 (20 tur, 10 pytań)  95% CI [1.35, 3.30] |
| Odgrywanie ról | 2.60 (20 tur, 10 pytań)  95% CI [1.60, 3.60] |
| Nauki ścisłe | 2.05 (20 tur, 10 pytań)  95% CI [1.05, 3.15] |
| Piśmiennictwo | 2.65 (20 tur, 10 pytań)  95% CI [1.60, 3.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.44 (78 tur, 40 pytań)  95% CI [0.97, 1.95] |
| bez referencji | 2.68 (81 tur, 41 pytań)  95% CI [2.18, 3.18] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.70
- **task_completion**: 0.62
- **usefulness**: 0.25
- **polish**: 0.51

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 90.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — nld_Latn: 1.

## Tury bez oceny

- invalid_json: 1
