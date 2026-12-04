# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T214101Z__poziomka_instruct_2026_09_30_4_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.94**  (159 tur, 80 pytań; 95% CI [0.69, 1.21])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.20 (80 tur, 80 pytań)  95% CI [0.80, 1.65] |
| Tura 2 | 0.67 (79 tur, 79 pytań)  95% CI [0.44, 0.94] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (19 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.85] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.65, 1.45] |
| Matematyka | 0.70 (20 tur, 10 pytań)  95% CI [0.00, 1.60] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.45] |
| Odgrywanie ról | 1.85 (20 tur, 10 pytań)  95% CI [1.10, 2.65] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.05] |
| Piśmiennictwo | 2.00 (20 tur, 10 pytań)  95% CI [1.15, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.55 (78 tur, 40 pytań)  95% CI [0.28, 0.86] |
| bez referencji | 1.31 (81 tur, 41 pytań)  95% CI [0.94, 1.71] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.29
- **usefulness**: 0.09
- **polish**: 0.17

## Odsetek odpowiedzi w języku polskim

**75.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 120 | 75.5% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 28 | 17.6% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — deu_Latn: 1, mag_Deva: 1.

## Tury bez oceny

- invalid_json: 1
