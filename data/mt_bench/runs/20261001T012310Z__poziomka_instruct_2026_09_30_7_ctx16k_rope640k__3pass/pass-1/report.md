# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_ctx16k_rope640k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T012310Z__poziomka_instruct_2026_09_30_7_ctx16k_rope640k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.56**  (159 tur, 80 pytań; 95% CI [1.26, 1.89])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.86 (80 tur, 80 pytań)  95% CI [1.43, 2.33] |
| Tura 2 | 1.25 (79 tur, 79 pytań)  95% CI [0.94, 1.61] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.30, 1.80] |
| Humanistyka | 2.05 (20 tur, 10 pytań)  95% CI [1.15, 3.10] |
| Matematyka | 1.00 (19 tur, 10 pytań)  95% CI [0.53, 1.45] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.70, 1.45] |
| Odgrywanie ról | 2.75 (20 tur, 10 pytań)  95% CI [1.75, 3.85] |
| Nauki ścisłe | 1.60 (20 tur, 10 pytań)  95% CI [1.00, 2.30] |
| Piśmiennictwo | 2.75 (20 tur, 10 pytań)  95% CI [2.00, 3.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.85 (78 tur, 40 pytań)  95% CI [0.59, 1.12] |
| bez referencji | 2.25 (81 tur, 41 pytań)  95% CI [1.79, 2.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.52
- **task_completion**: 0.48
- **usefulness**: 0.18
- **polish**: 0.38

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

- invalid_json: 1
