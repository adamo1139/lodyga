# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T170531Z__bielik_11b_v3_instruct__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.30**  (158 tur, 80 pytań; 95% CI [6.83, 7.75])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.95 (79 tur, 79 pytań)  95% CI [7.37, 8.48] |
| Tura 2 | 6.65 (79 tur, 79 pytań)  95% CI [6.03, 7.27] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.00 (20 tur, 10 pytań)  95% CI [4.05, 8.00] |
| Ekstrakcja | 7.85 (20 tur, 10 pytań)  95% CI [6.75, 8.95] |
| Humanistyka | 7.90 (20 tur, 10 pytań)  95% CI [6.95, 8.80] |
| Matematyka | 8.67 (18 tur, 10 pytań)  95% CI [7.68, 9.62] |
| Wnioskowanie | 7.35 (20 tur, 10 pytań)  95% CI [5.60, 8.85] |
| Odgrywanie ról | 7.50 (20 tur, 10 pytań)  95% CI [6.50, 8.45] |
| Nauki ścisłe | 6.75 (20 tur, 10 pytań)  95% CI [6.05, 7.55] |
| Piśmiennictwo | 6.50 (20 tur, 10 pytań)  95% CI [5.90, 7.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.21 (77 tur, 40 pytań)  95% CI [6.39, 7.99] |
| bez referencji | 7.38 (81 tur, 41 pytań)  95% CI [6.94, 7.83] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.69
- **task_completion**: 2.27
- **usefulness**: 1.40
- **polish**: 0.94

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.7% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 2
