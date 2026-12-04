# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_1.5b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T203150Z__bielik_1.5b_v3_instruct__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**3.82**  (159 tur, 80 pytań; 95% CI [3.28, 4.36])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 4.03 (79 tur, 79 pytań)  95% CI [3.37, 4.71] |
| Tura 2 | 3.61 (80 tur, 80 pytań)  95% CI [2.99, 4.26] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 2.45 (20 tur, 10 pytań)  95% CI [1.20, 3.95] |
| Ekstrakcja | 4.25 (20 tur, 10 pytań)  95% CI [2.85, 5.80] |
| Humanistyka | 3.65 (20 tur, 10 pytań)  95% CI [2.50, 4.90] |
| Matematyka | 6.53 (19 tur, 10 pytań)  95% CI [4.32, 8.45] |
| Wnioskowanie | 3.40 (20 tur, 10 pytań)  95% CI [2.40, 4.45] |
| Odgrywanie ról | 3.70 (20 tur, 10 pytań)  95% CI [2.35, 4.95] |
| Nauki ścisłe | 2.95 (20 tur, 10 pytań)  95% CI [2.10, 3.85] |
| Piśmiennictwo | 3.75 (20 tur, 10 pytań)  95% CI [2.55, 4.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 3.67 (78 tur, 40 pytań)  95% CI [2.77, 4.62] |
| bez referencji | 3.96 (81 tur, 41 pytań)  95% CI [3.38, 4.54] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.29
- **task_completion**: 1.26
- **usefulness**: 0.66
- **polish**: 0.61

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 1
