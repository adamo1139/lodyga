# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_4.5b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T152457Z__bielik_4.5b_v3_instruct__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.60**  (159 tur, 80 pytań; 95% CI [5.07, 6.12])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.14 (79 tur, 79 pytań)  95% CI [5.48, 6.77] |
| Tura 2 | 5.06 (80 tur, 80 pytań)  95% CI [4.44, 5.67] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 4.45 (20 tur, 10 pytań)  95% CI [3.45, 5.55] |
| Ekstrakcja | 5.35 (20 tur, 10 pytań)  95% CI [4.00, 6.80] |
| Humanistyka | 5.70 (20 tur, 10 pytań)  95% CI [4.50, 6.90] |
| Matematyka | 8.84 (19 tur, 10 pytań)  95% CI [7.83, 9.74] |
| Wnioskowanie | 4.90 (20 tur, 10 pytań)  95% CI [3.55, 6.25] |
| Odgrywanie ról | 5.75 (20 tur, 10 pytań)  95% CI [4.40, 7.05] |
| Nauki ścisłe | 5.10 (20 tur, 10 pytań)  95% CI [4.10, 6.25] |
| Piśmiennictwo | 4.85 (20 tur, 10 pytań)  95% CI [3.50, 6.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 5.67 (78 tur, 40 pytań)  95% CI [4.82, 6.53] |
| bez referencji | 5.53 (81 tur, 41 pytań)  95% CI [4.94, 6.12] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.97
- **task_completion**: 1.79
- **usefulness**: 1.09
- **polish**: 0.74

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 96.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
