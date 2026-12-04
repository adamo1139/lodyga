# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_think_t12_minp02 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T142800Z__poziomka_instruct_2026_10_10_fusion_think_t12_minp02/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.95**  (159 tur, 80 pytań; 95% CI [0.66, 1.27])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.06 (80 tur, 80 pytań)  95% CI [0.68, 1.51] |
| Tura 2 | 0.84 (79 tur, 79 pytań)  95% CI [0.52, 1.19] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.30] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.55, 1.85] |
| Matematyka | 0.89 (19 tur, 10 pytań)  95% CI [0.00, 2.53] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.40] |
| Odgrywanie ról | 1.35 (20 tur, 10 pytań)  95% CI [0.65, 2.20] |
| Nauki ścisłe | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.55] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.45, 3.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.59 (78 tur, 40 pytań)  95% CI [0.24, 1.06] |
| bez referencji | 1.30 (81 tur, 41 pytań)  95% CI [0.90, 1.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.33
- **task_completion**: 0.29
- **usefulness**: 0.13
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**71.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 114 | 71.7% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 37 | 23.3% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — cmn_Hant: 2.

## Tury bez oceny

- invalid_json: 1
