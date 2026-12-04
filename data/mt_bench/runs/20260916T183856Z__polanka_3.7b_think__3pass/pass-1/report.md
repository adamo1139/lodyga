# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T183856Z__polanka_3.7b_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.92**  (157 tur, 79 pytań; 95% CI [0.69, 1.17])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.03 (78 tur, 78 pytań)  95% CI [0.73, 1.35] |
| Tura 2 | 0.81 (79 tur, 79 pytań)  95% CI [0.53, 1.13] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.80] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.05, 1.25] |
| Humanistyka | 1.00 (20 tur, 10 pytań)  95% CI [0.20, 2.10] |
| Matematyka | 0.76 (17 tur, 9 pytań)  95% CI [0.53, 0.94] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.55, 1.30] |
| Odgrywanie ról | 1.70 (20 tur, 10 pytań)  95% CI [0.80, 2.85] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.35, 0.90] |
| Piśmiennictwo | 1.40 (20 tur, 10 pytań)  95% CI [1.05, 1.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.59 (76 tur, 39 pytań)  95% CI [0.40, 0.83] |
| bez referencji | 1.22 (81 tur, 41 pytań)  95% CI [0.86, 1.65] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.27
- **task_completion**: 0.24
- **usefulness**: 0.08
- **polish**: 0.32

## Odsetek odpowiedzi w języku polskim

**85.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 134 | 85.4% |
| inny język | 5 | 3.2% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 16 | 10.2% |

Wykryte inne języki — deu_Latn: 1, eng_Latn: 4.

## Tury bez oceny

- invalid_json: 3
