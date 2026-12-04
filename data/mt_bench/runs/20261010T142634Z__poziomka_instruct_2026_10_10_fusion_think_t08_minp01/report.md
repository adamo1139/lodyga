# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_think_t08_minp01 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T142634Z__poziomka_instruct_2026_10_10_fusion_think_t08_minp01/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.08**  (157 tur, 80 pytań; 95% CI [0.82, 1.37])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.27 (79 tur, 79 pytań)  95% CI [0.92, 1.63] |
| Tura 2 | 0.90 (78 tur, 78 pytań)  95% CI [0.56, 1.28] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 1.40 (20 tur, 10 pytań)  95% CI [0.55, 2.65] |
| Humanistyka | 0.95 (20 tur, 10 pytań)  95% CI [0.35, 1.60] |
| Matematyka | 1.11 (18 tur, 10 pytań)  95% CI [0.33, 2.17] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.25] |
| Odgrywanie ról | 1.79 (19 tur, 10 pytań)  95% CI [1.16, 2.47] |
| Nauki ścisłe | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 0.95] |
| Piśmiennictwo | 1.90 (20 tur, 10 pytań)  95% CI [1.10, 2.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.78 (77 tur, 40 pytań)  95% CI [0.46, 1.18] |
| bez referencji | 1.38 (80 tur, 41 pytań)  95% CI [1.04, 1.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.39
- **task_completion**: 0.33
- **usefulness**: 0.10
- **polish**: 0.27

## Odsetek odpowiedzi w języku polskim

**68.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 107 | 68.2% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 41 | 26.1% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — cmn_Hans: 2.

## Tury bez oceny

- invalid_json: 3
