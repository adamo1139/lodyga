# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T174236Z__poziomka_instruct_2026_09_30_1_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.27**  (159 tur, 80 pytań; 95% CI [0.97, 1.61])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.81 (80 tur, 80 pytań)  95% CI [1.31, 2.36] |
| Tura 2 | 0.72 (79 tur, 79 pytań)  95% CI [0.46, 1.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.35, 1.85] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.45, 1.90] |
| Matematyka | 1.37 (19 tur, 10 pytań)  95% CI [0.45, 2.68] |
| Wnioskowanie | 1.45 (20 tur, 10 pytań)  95% CI [0.45, 2.65] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [0.85, 2.85] |
| Nauki ścisłe | 0.80 (20 tur, 10 pytań)  95% CI [0.45, 1.15] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.65, 3.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.92 (78 tur, 40 pytań)  95% CI [0.53, 1.39] |
| bez referencji | 1.60 (81 tur, 41 pytań)  95% CI [1.17, 2.06] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.50
- **task_completion**: 0.40
- **usefulness**: 0.13
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**83.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 132 | 83.0% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 13 | 8.2% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 1
