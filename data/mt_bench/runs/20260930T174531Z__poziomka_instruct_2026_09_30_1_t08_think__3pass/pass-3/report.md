# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T174531Z__poziomka_instruct_2026_09_30_1_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.06**  (159 tur, 80 pytań; 95% CI [0.77, 1.37])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.23 (79 tur, 79 pytań)  95% CI [0.84, 1.65] |
| Tura 2 | 0.89 (80 tur, 80 pytań)  95% CI [0.59, 1.23] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.20, 1.40] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [0.90, 2.45] |
| Matematyka | 0.21 (19 tur, 10 pytań)  95% CI [0.00, 0.44] |
| Wnioskowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.05, 0.35] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [0.95, 2.80] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.30, 1.15] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [2.30, 3.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.35 (78 tur, 40 pytań)  95% CI [0.17, 0.57] |
| bez referencji | 1.74 (81 tur, 41 pytań)  95% CI [1.30, 2.17] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.40
- **task_completion**: 0.34
- **usefulness**: 0.13
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**86.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 137 | 86.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 12 | 7.5% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

## Tury bez oceny

- invalid_json: 1
