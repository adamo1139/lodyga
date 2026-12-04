# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_iter_0001718 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T001437Z__poziomka_iter_0001718__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.09**  (157 tur, 79 pytań; 95% CI [0.83, 1.37])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.53 (78 tur, 78 pytań)  95% CI [1.08, 2.03] |
| Tura 2 | 0.66 (79 tur, 79 pytań)  95% CI [0.44, 0.90] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.30] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.70, 1.80] |
| Matematyka | 1.11 (19 tur, 10 pytań)  95% CI [0.30, 2.16] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.30, 2.00] |
| Odgrywanie ról | 2.06 (18 tur, 9 pytań)  95% CI [1.61, 2.56] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.40, 1.05] |
| Piśmiennictwo | 1.95 (20 tur, 10 pytań)  95% CI [1.10, 2.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.71 (78 tur, 40 pytań)  95% CI [0.37, 1.10] |
| bez referencji | 1.47 (79 tur, 40 pytań)  95% CI [1.11, 1.83] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.37
- **usefulness**: 0.13
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**88.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 139 | 88.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.7% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 3
