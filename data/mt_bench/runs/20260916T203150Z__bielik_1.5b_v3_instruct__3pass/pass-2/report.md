# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_1.5b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T203150Z__bielik_1.5b_v3_instruct__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**3.96**  (159 tur, 80 pytań; 95% CI [3.47, 4.47])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 4.33 (79 tur, 79 pytań)  95% CI [3.71, 4.95] |
| Tura 2 | 3.60 (80 tur, 80 pytań)  95% CI [3.06, 4.17] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 3.25 (20 tur, 10 pytań)  95% CI [2.25, 4.35] |
| Ekstrakcja | 3.95 (20 tur, 10 pytań)  95% CI [2.45, 5.45] |
| Humanistyka | 3.80 (20 tur, 10 pytań)  95% CI [2.95, 4.50] |
| Matematyka | 6.21 (19 tur, 10 pytań)  95% CI [4.30, 7.95] |
| Wnioskowanie | 3.00 (20 tur, 10 pytań)  95% CI [1.90, 4.15] |
| Odgrywanie ról | 3.80 (20 tur, 10 pytań)  95% CI [2.25, 5.30] |
| Nauki ścisłe | 3.75 (20 tur, 10 pytań)  95% CI [2.70, 4.80] |
| Piśmiennictwo | 4.05 (20 tur, 10 pytań)  95% CI [3.15, 4.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 3.87 (78 tur, 40 pytań)  95% CI [3.05, 4.70] |
| bez referencji | 4.05 (81 tur, 41 pytań)  95% CI [3.52, 4.59] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.35
- **task_completion**: 1.27
- **usefulness**: 0.67
- **polish**: 0.68

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 8 | 5.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 1
