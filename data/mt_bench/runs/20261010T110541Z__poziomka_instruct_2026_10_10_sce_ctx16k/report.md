# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_sce_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T110541Z__poziomka_instruct_2026_10_10_sce_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.08**  (159 tur, 80 pytań; 95% CI [1.68, 2.49])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.42 (79 tur, 79 pytań)  95% CI [1.87, 2.99] |
| Tura 2 | 1.75 (80 tur, 80 pytań)  95% CI [1.35, 2.16] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.05, 0.70] |
| Ekstrakcja | 1.05 (20 tur, 10 pytań)  95% CI [0.30, 1.90] |
| Humanistyka | 3.00 (20 tur, 10 pytań)  95% CI [1.95, 4.10] |
| Matematyka | 1.05 (19 tur, 10 pytań)  95% CI [0.33, 1.90] |
| Wnioskowanie | 1.65 (20 tur, 10 pytań)  95% CI [1.20, 2.10] |
| Odgrywanie ról | 3.80 (20 tur, 10 pytań)  95% CI [2.60, 4.95] |
| Nauki ścisłe | 1.85 (20 tur, 10 pytań)  95% CI [0.95, 2.80] |
| Piśmiennictwo | 3.85 (20 tur, 10 pytań)  95% CI [3.15, 4.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.03 (78 tur, 40 pytań)  95% CI [0.71, 1.39] |
| bez referencji | 3.10 (81 tur, 41 pytań)  95% CI [2.54, 3.67] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.69
- **task_completion**: 0.57
- **usefulness**: 0.28
- **polish**: 0.55

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.7% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 1
