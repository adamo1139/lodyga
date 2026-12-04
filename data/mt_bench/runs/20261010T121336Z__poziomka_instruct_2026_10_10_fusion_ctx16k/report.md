# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T121336Z__poziomka_instruct_2026_10_10_fusion_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.99**  (158 tur, 80 pytań; 95% CI [1.60, 2.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.47 (79 tur, 79 pytań)  95% CI [1.91, 3.03] |
| Tura 2 | 1.52 (79 tur, 79 pytań)  95% CI [1.16, 1.91] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.70] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.40, 1.65] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.60, 4.00] |
| Matematyka | 1.68 (19 tur, 10 pytań)  95% CI [0.89, 2.72] |
| Wnioskowanie | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.20] |
| Odgrywanie ról | 3.47 (19 tur, 10 pytań)  95% CI [2.44, 4.32] |
| Nauki ścisłe | 1.95 (20 tur, 10 pytań)  95% CI [0.90, 3.15] |
| Piśmiennictwo | 3.35 (20 tur, 10 pytań)  95% CI [2.50, 4.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.95 (78 tur, 40 pytań)  95% CI [0.61, 1.34] |
| bez referencji | 3.01 (80 tur, 41 pytań)  95% CI [2.50, 3.52] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.66
- **task_completion**: 0.54
- **usefulness**: 0.24
- **polish**: 0.54

## Odsetek odpowiedzi w języku polskim

**93.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 93.0% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

- invalid_json: 2
