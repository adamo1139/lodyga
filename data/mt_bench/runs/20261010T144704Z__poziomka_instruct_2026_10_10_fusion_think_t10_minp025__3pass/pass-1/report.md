# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_think_t10_minp025 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T144704Z__poziomka_instruct_2026_10_10_fusion_think_t10_minp025__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.05**  (159 tur, 80 pytań; 95% CI [0.79, 1.33])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.42 (79 tur, 79 pytań)  95% CI [1.03, 1.86] |
| Tura 2 | 0.69 (80 tur, 80 pytań)  95% CI [0.39, 1.02] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.30] |
| Humanistyka | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.40] |
| Matematyka | 1.11 (19 tur, 10 pytań)  95% CI [0.37, 2.00] |
| Wnioskowanie | 1.50 (20 tur, 10 pytań)  95% CI [0.65, 2.50] |
| Odgrywanie ról | 1.50 (20 tur, 10 pytań)  95% CI [0.60, 2.55] |
| Nauki ścisłe | 1.20 (20 tur, 10 pytań)  95% CI [0.55, 1.90] |
| Piśmiennictwo | 1.60 (20 tur, 10 pytań)  95% CI [1.00, 2.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.86 (78 tur, 40 pytań)  95% CI [0.51, 1.26] |
| bez referencji | 1.23 (81 tur, 41 pytań)  95% CI [0.86, 1.62] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.33
- **usefulness**: 0.10
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**70.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 112 | 70.4% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 41 | 25.8% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 1
