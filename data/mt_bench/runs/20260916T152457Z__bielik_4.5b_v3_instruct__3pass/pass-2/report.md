# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_4.5b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T152457Z__bielik_4.5b_v3_instruct__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.86**  (159 tur, 80 pytań; 95% CI [5.30, 6.42])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.55 (80 tur, 80 pytań)  95% CI [5.90, 7.17] |
| Tura 2 | 5.16 (79 tur, 79 pytań)  95% CI [4.54, 5.81] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 4.25 (20 tur, 10 pytań)  95% CI [2.55, 6.10] |
| Ekstrakcja | 6.50 (20 tur, 10 pytań)  95% CI [4.90, 8.10] |
| Humanistyka | 6.00 (20 tur, 10 pytań)  95% CI [4.95, 7.05] |
| Matematyka | 8.63 (19 tur, 10 pytań)  95% CI [7.11, 9.82] |
| Wnioskowanie | 6.10 (20 tur, 10 pytań)  95% CI [4.45, 7.65] |
| Odgrywanie ról | 5.60 (20 tur, 10 pytań)  95% CI [4.25, 6.85] |
| Nauki ścisłe | 5.30 (20 tur, 10 pytań)  95% CI [4.05, 6.30] |
| Piśmiennictwo | 4.65 (20 tur, 10 pytań)  95% CI [4.00, 5.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 5.99 (78 tur, 40 pytań)  95% CI [5.01, 6.95] |
| bez referencji | 5.74 (81 tur, 41 pytań)  95% CI [5.18, 6.32] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.11
- **task_completion**: 1.85
- **usefulness**: 1.08
- **polish**: 0.83

## Odsetek odpowiedzi w języku polskim

**96.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
