# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T212232Z__mistral_small_4_2603_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.52**  (158 tur, 79 pytań; 95% CI [7.01, 7.98])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.38 (79 tur, 79 pytań)  95% CI [7.94, 8.80] |
| Tura 2 | 6.66 (79 tur, 79 pytań)  95% CI [5.94, 7.35] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.05 (20 tur, 10 pytań)  95% CI [5.55, 8.45] |
| Ekstrakcja | 8.30 (20 tur, 10 pytań)  95% CI [6.50, 10.00] |
| Humanistyka | 6.55 (20 tur, 10 pytań)  95% CI [5.10, 7.90] |
| Matematyka | 9.78 (18 tur, 9 pytań)  95% CI [9.33, 10.00] |
| Wnioskowanie | 7.45 (20 tur, 10 pytań)  95% CI [5.75, 8.90] |
| Odgrywanie ról | 7.55 (20 tur, 10 pytań)  95% CI [6.85, 8.30] |
| Nauki ścisłe | 6.65 (20 tur, 10 pytań)  95% CI [5.90, 7.45] |
| Piśmiennictwo | 7.05 (20 tur, 10 pytań)  95% CI [6.00, 8.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.97 (77 tur, 39 pytań)  95% CI [7.25, 8.66] |
| bez referencji | 7.09 (81 tur, 41 pytań)  95% CI [6.44, 7.70] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.75
- **task_completion**: 2.39
- **usefulness**: 1.49
- **polish**: 0.89

## Odsetek odpowiedzi w języku polskim

**87.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 138 | 87.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.7% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 2
