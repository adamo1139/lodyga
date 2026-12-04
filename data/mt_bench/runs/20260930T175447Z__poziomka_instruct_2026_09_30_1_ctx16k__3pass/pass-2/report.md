# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T175447Z__poziomka_instruct_2026_09_30_1_ctx16k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.41**  (158 tur, 80 pytań; 95% CI [1.11, 1.72])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.73 (79 tur, 79 pytań)  95% CI [1.32, 2.19] |
| Tura 2 | 1.08 (79 tur, 79 pytań)  95% CI [0.78, 1.39] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 0.95] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.50] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.55, 2.15] |
| Matematyka | 1.63 (19 tur, 10 pytań)  95% CI [0.83, 2.70] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.85, 2.80] |
| Odgrywanie ról | 1.84 (19 tur, 10 pytań)  95% CI [1.06, 2.68] |
| Nauki ścisłe | 1.05 (20 tur, 10 pytań)  95% CI [0.60, 1.55] |
| Piśmiennictwo | 2.40 (20 tur, 10 pytań)  95% CI [1.45, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.00 (78 tur, 40 pytań)  95% CI [0.60, 1.43] |
| bez referencji | 1.80 (80 tur, 41 pytań)  95% CI [1.41, 2.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.48
- **usefulness**: 0.11
- **polish**: 0.34

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 94.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 2
