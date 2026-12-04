# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_ctx8k_think_stary · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T151805Z__poziomka_instruct_2026_10_10_fusion_ctx8k_think_stary/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.15**  (159 tur, 80 pytań; 95% CI [0.85, 1.49])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.57 (80 tur, 80 pytań)  95% CI [1.09, 2.12] |
| Tura 2 | 0.72 (79 tur, 79 pytań)  95% CI [0.49, 0.97] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.15, 1.10] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 0.95] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.60, 1.85] |
| Matematyka | 1.26 (19 tur, 10 pytań)  95% CI [0.00, 2.80] |
| Wnioskowanie | 1.15 (20 tur, 10 pytań)  95% CI [0.40, 2.15] |
| Odgrywanie ról | 1.10 (20 tur, 10 pytań)  95% CI [0.30, 2.05] |
| Nauki ścisłe | 1.15 (20 tur, 10 pytań)  95% CI [0.45, 2.00] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.30, 3.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.83 (78 tur, 40 pytań)  95% CI [0.42, 1.32] |
| bez referencji | 1.46 (81 tur, 41 pytań)  95% CI [1.02, 1.91] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.42
- **task_completion**: 0.33
- **usefulness**: 0.13
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**71.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 113 | 71.1% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 37 | 23.3% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — yue_Hant: 1.

## Tury bez oceny

- invalid_json: 1
