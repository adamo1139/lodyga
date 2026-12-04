# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_think_t10_minp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T143231Z__poziomka_instruct_2026_10_10_fusion_think_t10_minp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.89**  (158 tur, 80 pytań; 95% CI [0.65, 1.15])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.11 (79 tur, 79 pytań)  95% CI [0.75, 1.52] |
| Tura 2 | 0.67 (79 tur, 79 pytań)  95% CI [0.46, 0.92] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.40] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.25, 1.90] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.35, 2.10] |
| Matematyka | 0.37 (19 tur, 10 pytań)  95% CI [0.00, 0.75] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.50] |
| Odgrywanie ról | 1.26 (19 tur, 10 pytań)  95% CI [0.84, 1.71] |
| Nauki ścisłe | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Piśmiennictwo | 1.65 (20 tur, 10 pytań)  95% CI [1.05, 2.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.62 (78 tur, 40 pytań)  95% CI [0.35, 0.95] |
| bez referencji | 1.16 (80 tur, 41 pytań)  95% CI [0.82, 1.52] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.32
- **task_completion**: 0.29
- **usefulness**: 0.09
- **polish**: 0.18

## Odsetek odpowiedzi w języku polskim

**67.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 106 | 67.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 49 | 31.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 2
