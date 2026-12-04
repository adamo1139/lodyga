# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T183856Z__polanka_3.7b_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.81**  (159 tur, 80 pytań; 95% CI [0.62, 1.03])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.97 (80 tur, 80 pytań)  95% CI [0.65, 1.35] |
| Tura 2 | 0.65 (79 tur, 79 pytań)  95% CI [0.46, 0.85] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.10, 1.90] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.30, 0.95] |
| Humanistyka | 0.85 (20 tur, 10 pytań)  95% CI [0.35, 1.45] |
| Matematyka | 0.84 (19 tur, 10 pytań)  95% CI [0.58, 1.10] |
| Wnioskowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.50] |
| Odgrywanie ról | 1.15 (20 tur, 10 pytań)  95% CI [0.70, 1.70] |
| Nauki ścisłe | 0.20 (20 tur, 10 pytań)  95% CI [0.05, 0.35] |
| Piśmiennictwo | 1.10 (20 tur, 10 pytań)  95% CI [0.55, 1.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.74 (78 tur, 40 pytań)  95% CI [0.47, 1.09] |
| bez referencji | 0.88 (81 tur, 41 pytań)  95% CI [0.63, 1.15] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.23
- **task_completion**: 0.25
- **usefulness**: 0.05
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**88.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 140 | 88.1% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 12 | 7.5% |

Wykryte inne języki — eng_Latn: 2, lmo_Latn: 1, tso_Latn: 1.

## Tury bez oceny

- invalid_json: 1
