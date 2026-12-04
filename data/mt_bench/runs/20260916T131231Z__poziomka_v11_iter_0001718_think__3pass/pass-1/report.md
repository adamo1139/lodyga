# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001718_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T131231Z__poziomka_v11_iter_0001718_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.63**  (159 tur, 80 pytań; 95% CI [0.42, 0.87])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.76 (80 tur, 80 pytań)  95% CI [0.44, 1.16] |
| Tura 2 | 0.49 (79 tur, 79 pytań)  95% CI [0.33, 0.67] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.30, 1.90] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.45, 1.70] |
| Matematyka | 0.53 (19 tur, 10 pytań)  95% CI [0.10, 1.12] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.85] |
| Odgrywanie ról | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.60] |
| Nauki ścisłe | 0.45 (20 tur, 10 pytań)  95% CI [0.20, 0.75] |
| Piśmiennictwo | 1.35 (20 tur, 10 pytań)  95% CI [0.50, 2.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.47 (78 tur, 40 pytań)  95% CI [0.23, 0.79] |
| bez referencji | 0.78 (81 tur, 41 pytań)  95% CI [0.48, 1.12] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.23
- **task_completion**: 0.25
- **usefulness**: 0.07
- **polish**: 0.08

## Odsetek odpowiedzi w języku polskim

**67.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 108 | 67.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 45 | 28.3% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 1
