# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run16_kd_v8_rkl_k10_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261019T120138Z__poziomka_run16_kd_v8_rkl_k10_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.87**  (159 tur, 80 pytań; 95% CI [1.48, 2.27])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.14 (80 tur, 80 pytań)  95% CI [1.61, 2.70] |
| Tura 2 | 1.61 (79 tur, 79 pytań)  95% CI [1.22, 2.04] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.05, 1.80] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.35] |
| Humanistyka | 2.15 (20 tur, 10 pytań)  95% CI [1.20, 3.10] |
| Matematyka | 0.37 (19 tur, 10 pytań)  95% CI [0.06, 0.80] |
| Wnioskowanie | 1.90 (20 tur, 10 pytań)  95% CI [1.10, 2.80] |
| Odgrywanie ról | 3.60 (20 tur, 10 pytań)  95% CI [2.50, 4.70] |
| Nauki ścisłe | 2.30 (20 tur, 10 pytań)  95% CI [1.30, 3.45] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [2.00, 4.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.05 (78 tur, 40 pytań)  95% CI [0.65, 1.49] |
| bez referencji | 2.67 (81 tur, 41 pytań)  95% CI [2.12, 3.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.66
- **task_completion**: 0.50
- **usefulness**: 0.23
- **polish**: 0.48

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 95.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — eng_Latn: 1.

## Tury bez oceny

- invalid_json: 1
