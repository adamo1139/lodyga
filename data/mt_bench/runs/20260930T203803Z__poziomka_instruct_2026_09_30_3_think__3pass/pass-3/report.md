# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T203803Z__poziomka_instruct_2026_09_30_3_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.05**  (156 tur, 79 pytań; 95% CI [0.78, 1.35])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.38 (78 tur, 78 pytań)  95% CI [0.94, 1.88] |
| Tura 2 | 0.72 (78 tur, 78 pytań)  95% CI [0.49, 0.96] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 1.00] |
| Humanistyka | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.25] |
| Matematyka | 1.62 (16 tur, 9 pytań)  95% CI [0.40, 3.31] |
| Wnioskowanie | 1.30 (20 tur, 10 pytań)  95% CI [0.40, 2.30] |
| Odgrywanie ról | 1.10 (20 tur, 10 pytań)  95% CI [0.40, 2.00] |
| Nauki ścisłe | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.35] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [1.20, 2.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.84 (75 tur, 39 pytań)  95% CI [0.43, 1.33] |
| bez referencji | 1.25 (81 tur, 41 pytań)  95% CI [0.91, 1.60] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.42
- **task_completion**: 0.34
- **usefulness**: 0.12
- **polish**: 0.17

## Odsetek odpowiedzi w języku polskim

**84.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 132 | 84.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 13 | 8.3% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.5% |

Wykryte inne języki — cmn_Hans: 1.

## Tury bez oceny

- invalid_json: 4
