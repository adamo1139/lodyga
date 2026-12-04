# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223638Z__poziomka_instruct_2026_09_30_5_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.24**  (157 tur, 80 pytań; 95% CI [0.95, 1.56])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.64 (80 tur, 80 pytań)  95% CI [1.16, 2.16] |
| Tura 2 | 0.82 (77 tur, 77 pytań)  95% CI [0.56, 1.10] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.50] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.90] |
| Humanistyka | 1.60 (20 tur, 10 pytań)  95% CI [0.70, 2.85] |
| Matematyka | 1.65 (17 tur, 10 pytań)  95% CI [0.44, 3.06] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.95] |
| Odgrywanie ról | 1.40 (20 tur, 10 pytań)  95% CI [0.80, 2.00] |
| Nauki ścisłe | 1.40 (20 tur, 10 pytań)  95% CI [0.90, 1.90] |
| Piśmiennictwo | 2.60 (20 tur, 10 pytań)  95% CI [1.80, 3.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.80 (76 tur, 40 pytań)  95% CI [0.45, 1.23] |
| bez referencji | 1.64 (81 tur, 41 pytań)  95% CI [1.23, 2.10] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.45
- **task_completion**: 0.38
- **usefulness**: 0.15
- **polish**: 0.27

## Odsetek odpowiedzi w języku polskim

**82.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 130 | 82.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 17 | 10.8% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 3
