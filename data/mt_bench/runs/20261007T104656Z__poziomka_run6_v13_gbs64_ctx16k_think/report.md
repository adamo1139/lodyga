# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run6_v13_gbs64_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T104656Z__poziomka_run6_v13_gbs64_ctx16k_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.77**  (160 tur, 80 pytań; 95% CI [0.51, 1.06])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.91 (80 tur, 80 pytań)  95% CI [0.54, 1.36] |
| Tura 2 | 0.62 (80 tur, 80 pytań)  95% CI [0.33, 0.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.50] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.65] |
| Humanistyka | 0.50 (20 tur, 10 pytań)  95% CI [0.05, 1.05] |
| Matematyka | 0.70 (20 tur, 10 pytań)  95% CI [0.05, 1.70] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.10, 1.60] |
| Odgrywanie ról | 1.30 (20 tur, 10 pytań)  95% CI [0.55, 2.20] |
| Nauki ścisłe | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Piśmiennictwo | 1.80 (20 tur, 10 pytań)  95% CI [1.15, 2.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.56 (79 tur, 40 pytań)  95% CI [0.21, 0.99] |
| bez referencji | 0.98 (81 tur, 41 pytań)  95% CI [0.63, 1.36] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.28
- **task_completion**: 0.20
- **usefulness**: 0.09
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**55.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 89 | 55.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 68 | 42.5% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.2% |

## Tury bez oceny

Brak.
