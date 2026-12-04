# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001200_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T125544Z__poziomka_v11_iter_0001200_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.45**  (159 tur, 80 pytań; 95% CI [0.29, 0.64])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.41 (79 tur, 79 pytań)  95% CI [0.20, 0.63] |
| Tura 2 | 0.50 (80 tur, 80 pytań)  95% CI [0.33, 0.70] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Humanistyka | 1.00 (20 tur, 10 pytań)  95% CI [0.35, 1.75] |
| Matematyka | 0.68 (19 tur, 10 pytań)  95% CI [0.35, 1.00] |
| Wnioskowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Odgrywanie ról | 0.45 (20 tur, 10 pytań)  95% CI [0.05, 0.95] |
| Nauki ścisłe | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Piśmiennictwo | 0.95 (20 tur, 10 pytań)  95% CI [0.20, 1.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.26 (78 tur, 40 pytań)  95% CI [0.14, 0.40] |
| bez referencji | 0.64 (81 tur, 41 pytań)  95% CI [0.35, 0.97] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.13
- **task_completion**: 0.18
- **usefulness**: 0.04
- **polish**: 0.09

## Odsetek odpowiedzi w języku polskim

**62.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 100 | 62.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 55 | 34.6% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 1
