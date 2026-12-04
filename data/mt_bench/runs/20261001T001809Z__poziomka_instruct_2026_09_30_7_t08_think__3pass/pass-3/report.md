# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001809Z__poziomka_instruct_2026_09_30_7_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.20**  (157 tur, 80 pytań; 95% CI [0.90, 1.53])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.53 (78 tur, 78 pytań)  95% CI [1.05, 2.04] |
| Tura 2 | 0.89 (79 tur, 79 pytań)  95% CI [0.61, 1.22] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.15] |
| Humanistyka | 1.55 (20 tur, 10 pytań)  95% CI [1.05, 2.15] |
| Matematyka | 0.88 (17 tur, 10 pytań)  95% CI [0.20, 1.81] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.20, 2.20] |
| Odgrywanie ról | 1.70 (20 tur, 10 pytań)  95% CI [0.85, 2.65] |
| Nauki ścisłe | 0.85 (20 tur, 10 pytań)  95% CI [0.30, 1.55] |
| Piśmiennictwo | 2.80 (20 tur, 10 pytań)  95% CI [1.90, 3.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.64 (76 tur, 40 pytań)  95% CI [0.31, 1.06] |
| bez referencji | 1.73 (81 tur, 41 pytań)  95% CI [1.31, 2.17] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.46
- **task_completion**: 0.38
- **usefulness**: 0.14
- **polish**: 0.22

## Odsetek odpowiedzi w języku polskim

**89.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 89.8% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 8 | 5.1% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

Wykryte inne języki — cmn_Hans: 2, cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 3
