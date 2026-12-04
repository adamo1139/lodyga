# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223917Z__poziomka_instruct_2026_09_30_5_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.14**  (159 tur, 80 pytań; 95% CI [0.87, 1.44])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.56 (80 tur, 80 pytań)  95% CI [1.11, 2.06] |
| Tura 2 | 0.72 (79 tur, 79 pytań)  95% CI [0.48, 0.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.45, 1.30] |
| Humanistyka | 1.90 (20 tur, 10 pytań)  95% CI [1.10, 2.70] |
| Matematyka | 1.11 (19 tur, 10 pytań)  95% CI [0.44, 2.00] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.10, 1.80] |
| Odgrywanie ról | 1.30 (20 tur, 10 pytań)  95% CI [0.50, 2.20] |
| Nauki ścisłe | 0.90 (20 tur, 10 pytań)  95% CI [0.20, 1.85] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.55, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.64 (78 tur, 40 pytań)  95% CI [0.34, 1.01] |
| bez referencji | 1.63 (81 tur, 41 pytań)  95% CI [1.22, 2.06] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.45
- **task_completion**: 0.35
- **usefulness**: 0.15
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**86.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 137 | 86.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 8 | 5.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — cmn_Hans: 1.

## Tury bez oceny

- invalid_json: 1
