# Łodyga — wyniki (Łodyga 0.1)

- Model: mimo_v2.5 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T185451Z__mimo_v2.5__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.48**  (159 tur, 80 pytań; 95% CI [6.99, 7.93])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.97 (80 tur, 80 pytań)  95% CI [7.47, 8.45] |
| Tura 2 | 6.97 (79 tur, 79 pytań)  95% CI [6.38, 7.54] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.25 (20 tur, 10 pytań)  95% CI [7.35, 9.15] |
| Ekstrakcja | 8.80 (20 tur, 10 pytań)  95% CI [7.55, 9.80] |
| Humanistyka | 6.50 (20 tur, 10 pytań)  95% CI [5.75, 7.25] |
| Matematyka | 9.74 (19 tur, 10 pytań)  95% CI [9.40, 10.00] |
| Wnioskowanie | 8.55 (20 tur, 10 pytań)  95% CI [7.80, 9.30] |
| Odgrywanie ról | 6.30 (20 tur, 10 pytań)  95% CI [5.05, 7.40] |
| Nauki ścisłe | 6.25 (20 tur, 10 pytań)  95% CI [5.20, 7.30] |
| Piśmiennictwo | 5.55 (20 tur, 10 pytań)  95% CI [4.30, 6.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.24 (78 tur, 40 pytań)  95% CI [7.56, 8.86] |
| bez referencji | 6.74 (81 tur, 41 pytań)  95% CI [6.15, 7.30] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.82
- **task_completion**: 2.48
- **usefulness**: 1.55
- **polish**: 0.62

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — cjk_Latn: 1, deu_Latn: 1, eus_Latn: 1, yue_Hant: 1.

## Tury bez oceny

- invalid_json: 1
