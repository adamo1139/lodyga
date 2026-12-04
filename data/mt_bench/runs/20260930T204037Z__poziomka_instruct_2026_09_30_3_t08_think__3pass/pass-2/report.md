# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T204037Z__poziomka_instruct_2026_09_30_3_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.00**  (158 tur, 80 pytań; 95% CI [0.75, 1.27])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.27 (80 tur, 80 pytań)  95% CI [0.89, 1.71] |
| Tura 2 | 0.72 (78 tur, 78 pytań)  95% CI [0.47, 0.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.10] |
| Humanistyka | 1.55 (20 tur, 10 pytań)  95% CI [0.75, 2.40] |
| Matematyka | 0.42 (19 tur, 10 pytań)  95% CI [0.20, 0.68] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.20, 1.90] |
| Odgrywanie ról | 1.05 (19 tur, 10 pytań)  95% CI [0.59, 1.55] |
| Nauki ścisłe | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.05] |
| Piśmiennictwo | 2.50 (20 tur, 10 pytań)  95% CI [1.75, 3.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.55 (78 tur, 40 pytań)  95% CI [0.30, 0.88] |
| bez referencji | 1.44 (80 tur, 41 pytań)  95% CI [1.07, 1.84] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.33
- **usefulness**: 0.11
- **polish**: 0.18

## Odsetek odpowiedzi w języku polskim

**90.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 90.5% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 7 | 4.4% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — cmn_Hant: 1, deu_Latn: 1.

## Tury bez oceny

- invalid_json: 2
