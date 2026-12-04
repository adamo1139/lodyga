# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001718_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T131231Z__poziomka_v11_iter_0001718_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.55**  (159 tur, 80 pytań; 95% CI [0.40, 0.72])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.49 (80 tur, 80 pytań)  95% CI [0.28, 0.72] |
| Tura 2 | 0.62 (79 tur, 79 pytań)  95% CI [0.43, 0.82] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.20, 0.50] |
| Humanistyka | 1.35 (20 tur, 10 pytań)  95% CI [0.70, 1.95] |
| Matematyka | 0.79 (19 tur, 10 pytań)  95% CI [0.35, 1.53] |
| Wnioskowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Odgrywanie ról | 0.55 (20 tur, 10 pytań)  95% CI [0.10, 1.10] |
| Nauki ścisłe | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.85] |
| Piśmiennictwo | 0.60 (20 tur, 10 pytań)  95% CI [0.35, 0.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.36 (78 tur, 40 pytań)  95% CI [0.19, 0.58] |
| bez referencji | 0.74 (81 tur, 41 pytań)  95% CI [0.51, 1.00] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.20
- **task_completion**: 0.19
- **usefulness**: 0.04
- **polish**: 0.12

## Odsetek odpowiedzi w języku polskim

**72.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 115 | 72.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 43 | 27.0% |
| nierozstrzygnięte (pewność < 0.5) | 0 | 0.0% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 1
