# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_ctx8k_think_t10_minp025 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T151240Z__poziomka_instruct_2026_10_10_fusion_ctx8k_think_t10_minp025__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.07**  (159 tur, 80 pytań; 95% CI [0.78, 1.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.46 (80 tur, 80 pytań)  95% CI [1.02, 1.94] |
| Tura 2 | 0.67 (79 tur, 79 pytań)  95% CI [0.44, 0.92] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 1.00] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.50, 2.25] |
| Matematyka | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.50] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.20, 2.15] |
| Odgrywanie ról | 2.11 (19 tur, 10 pytań)  95% CI [1.06, 3.26] |
| Nauki ścisłe | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.50] |
| Piśmiennictwo | 2.25 (20 tur, 10 pytań)  95% CI [1.55, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.48 (79 tur, 40 pytań)  95% CI [0.23, 0.82] |
| bez referencji | 1.65 (80 tur, 41 pytań)  95% CI [1.20, 2.14] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.42
- **task_completion**: 0.31
- **usefulness**: 0.11
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**71.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 113 | 71.1% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 37 | 23.3% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — lmo_Latn: 1, yue_Hant: 1.

## Tury bez oceny

- invalid_json: 1
