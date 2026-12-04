# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T183856Z__polanka_3.7b_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.19**  (156 tur, 79 pytań; 95% CI [0.90, 1.51])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.40 (78 tur, 78 pytań)  95% CI [1.03, 1.82] |
| Tura 2 | 0.97 (78 tur, 78 pytań)  95% CI [0.67, 1.33] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 0.95] |
| Humanistyka | 1.40 (20 tur, 10 pytań)  95% CI [0.65, 2.15] |
| Matematyka | 1.71 (17 tur, 9 pytań)  95% CI [1.12, 2.38] |
| Wnioskowanie | 1.35 (20 tur, 10 pytań)  95% CI [0.50, 2.80] |
| Odgrywanie ról | 1.74 (19 tur, 10 pytań)  95% CI [1.00, 2.47] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.20, 0.65] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.40, 3.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (76 tur, 39 pytań)  95% CI [0.51, 1.35] |
| bez referencji | 1.49 (80 tur, 41 pytań)  95% CI [1.09, 1.91] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.39
- **task_completion**: 0.35
- **usefulness**: 0.12
- **polish**: 0.33

## Odsetek odpowiedzi w języku polskim

**91.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 91.7% |
| inny język | 6 | 3.8% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eng_Latn: 6.

## Tury bez oceny

- invalid_json: 4
