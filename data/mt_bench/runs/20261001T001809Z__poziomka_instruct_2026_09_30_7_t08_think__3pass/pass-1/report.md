# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001809Z__poziomka_instruct_2026_09_30_7_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.28**  (159 tur, 80 pytań; 95% CI [0.99, 1.60])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.68 (80 tur, 80 pytań)  95% CI [1.19, 2.23] |
| Tura 2 | 0.89 (79 tur, 79 pytań)  95% CI [0.62, 1.18] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.30] |
| Humanistyka | 1.50 (20 tur, 10 pytań)  95% CI [0.95, 2.15] |
| Matematyka | 1.16 (19 tur, 10 pytań)  95% CI [0.26, 2.30] |
| Wnioskowanie | 1.55 (20 tur, 10 pytań)  95% CI [0.40, 2.90] |
| Odgrywanie ról | 1.60 (20 tur, 10 pytań)  95% CI [0.95, 2.35] |
| Nauki ścisłe | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.40] |
| Piśmiennictwo | 2.60 (20 tur, 10 pytań)  95% CI [1.75, 3.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (78 tur, 40 pytań)  95% CI [0.46, 1.35] |
| bez referencji | 1.68 (81 tur, 41 pytań)  95% CI [1.30, 2.06] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.50
- **task_completion**: 0.42
- **usefulness**: 0.13
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**86.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 138 | 86.8% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 15 | 9.4% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

Wykryte inne języki — eng_Latn: 1, jpn_Jpan: 1.

## Tury bez oceny

- invalid_json: 1
