# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run7_v13_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T103736Z__poziomka_run7_v13_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.93**  (160 tur, 80 pytań; 95% CI [1.50, 2.38])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.30 (80 tur, 80 pytań)  95% CI [1.70, 2.92] |
| Tura 2 | 1.55 (80 tur, 80 pytań)  95% CI [1.12, 2.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.50, 1.05] |
| Humanistyka | 3.25 (20 tur, 10 pytań)  95% CI [2.00, 4.55] |
| Matematyka | 1.05 (20 tur, 10 pytań)  95% CI [0.05, 2.40] |
| Wnioskowanie | 2.15 (20 tur, 10 pytań)  95% CI [0.95, 3.50] |
| Odgrywanie ról | 2.75 (20 tur, 10 pytań)  95% CI [1.75, 3.75] |
| Nauki ścisłe | 2.15 (20 tur, 10 pytań)  95% CI [0.95, 3.60] |
| Piśmiennictwo | 3.10 (20 tur, 10 pytań)  95% CI [2.15, 4.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.04 (79 tur, 40 pytań)  95% CI [0.57, 1.56] |
| bez referencji | 2.79 (81 tur, 41 pytań)  95% CI [2.20, 3.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.68
- **task_completion**: 0.57
- **usefulness**: 0.27
- **polish**: 0.40

## Odsetek odpowiedzi w języku polskim

**93.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 93.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

Brak.
