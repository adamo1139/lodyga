# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_iter_0001718 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T001437Z__poziomka_iter_0001718__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.92**  (158 tur, 80 pytań; 95% CI [0.68, 1.20])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.20 (80 tur, 80 pytań)  95% CI [0.81, 1.64] |
| Tura 2 | 0.64 (78 tur, 78 pytań)  95% CI [0.44, 0.85] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.15, 0.55] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.70, 1.45] |
| Matematyka | 1.05 (19 tur, 10 pytań)  95% CI [0.21, 2.32] |
| Wnioskowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.10, 1.10] |
| Odgrywanie ról | 1.74 (19 tur, 10 pytań)  95% CI [1.00, 2.40] |
| Nauki ścisłe | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.35, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.50 (78 tur, 40 pytań)  95% CI [0.23, 0.86] |
| bez referencji | 1.34 (80 tur, 41 pytań)  95% CI [0.99, 1.71] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.33
- **task_completion**: 0.33
- **usefulness**: 0.10
- **polish**: 0.16

## Odsetek odpowiedzi w języku polskim

**89.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 89.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 11 | 7.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 2
