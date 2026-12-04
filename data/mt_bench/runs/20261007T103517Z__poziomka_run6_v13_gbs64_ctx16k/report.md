# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run6_v13_gbs64_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T103517Z__poziomka_run6_v13_gbs64_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.89**  (159 tur, 80 pytań; 95% CI [1.48, 2.31])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.05 (80 tur, 80 pytań)  95% CI [1.54, 2.61] |
| Tura 2 | 1.72 (79 tur, 79 pytań)  95% CI [1.30, 2.16] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 1.05 (20 tur, 10 pytań)  95% CI [0.50, 1.60] |
| Humanistyka | 3.40 (20 tur, 10 pytań)  95% CI [2.15, 4.55] |
| Matematyka | 0.68 (19 tur, 10 pytań)  95% CI [0.00, 1.83] |
| Wnioskowanie | 1.65 (20 tur, 10 pytań)  95% CI [0.90, 2.40] |
| Odgrywanie ról | 2.75 (20 tur, 10 pytań)  95% CI [1.75, 3.70] |
| Nauki ścisłe | 2.25 (20 tur, 10 pytań)  95% CI [1.15, 3.45] |
| Piśmiennictwo | 3.15 (20 tur, 10 pytań)  95% CI [2.20, 4.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.79 (78 tur, 40 pytań)  95% CI [0.44, 1.19] |
| bez referencji | 2.94 (81 tur, 41 pytań)  95% CI [2.42, 3.47] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.57
- **usefulness**: 0.26
- **polish**: 0.43

## Odsetek odpowiedzi w języku polskim

**96.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 1
