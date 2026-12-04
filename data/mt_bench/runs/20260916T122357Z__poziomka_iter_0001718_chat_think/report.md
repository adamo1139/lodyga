# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_iter_0001718_chat_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T122357Z__poziomka_iter_0001718_chat_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.70**  (159 tur, 80 pytań; 95% CI [0.45, 0.97])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.89 (80 tur, 80 pytań)  95% CI [0.46, 1.40] |
| Tura 2 | 0.51 (79 tur, 79 pytań)  95% CI [0.33, 0.71] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.60] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.20, 1.95] |
| Humanistyka | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.60] |
| Matematyka | 1.00 (20 tur, 10 pytań)  95% CI [0.30, 2.10] |
| Wnioskowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.75] |
| Odgrywanie ról | 0.53 (19 tur, 10 pytań)  95% CI [0.00, 1.15] |
| Nauki ścisłe | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Piśmiennictwo | 1.05 (20 tur, 10 pytań)  95% CI [0.40, 1.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.66 (79 tur, 40 pytań)  95% CI [0.28, 1.14] |
| bez referencji | 0.74 (80 tur, 41 pytań)  95% CI [0.46, 1.04] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.25
- **task_completion**: 0.22
- **usefulness**: 0.10
- **polish**: 0.13

## Odsetek odpowiedzi w języku polskim

**66.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 106 | 66.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 49 | 30.8% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 1
