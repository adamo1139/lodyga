# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T232113Z__poziomka_instruct_2026_09_30_6_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.29**  (159 tur, 80 pytań; 95% CI [0.99, 1.61])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.66 (79 tur, 79 pytań)  95% CI [1.20, 2.16] |
| Tura 2 | 0.93 (80 tur, 80 pytań)  95% CI [0.59, 1.32] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.05, 1.65] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.45, 1.40] |
| Humanistyka | 1.40 (20 tur, 10 pytań)  95% CI [0.75, 2.10] |
| Matematyka | 1.26 (19 tur, 10 pytań)  95% CI [0.16, 2.68] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.20, 1.65] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [0.95, 2.60] |
| Nauki ścisłe | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.15] |
| Piśmiennictwo | 2.15 (20 tur, 10 pytań)  95% CI [1.50, 2.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.04 (78 tur, 40 pytań)  95% CI [0.59, 1.53] |
| bez referencji | 1.53 (81 tur, 41 pytań)  95% CI [1.16, 1.90] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.52
- **task_completion**: 0.38
- **usefulness**: 0.16
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**78.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 125 | 78.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 20 | 12.6% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — ces_Latn: 1.

## Tury bez oceny

- invalid_json: 1
