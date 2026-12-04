# Łodyga — wyniki (Łodyga 0.1)

- Model: qwen3.8_flash · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261008T132300Z__qwen3.8_flash/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.75**  (159 tur, 80 pytań; 95% CI [7.21, 8.26])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.13 (79 tur, 79 pytań)  95% CI [7.38, 8.81] |
| Tura 2 | 7.38 (80 tur, 80 pytań)  95% CI [6.56, 8.15] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.74 (19 tur, 10 pytań)  95% CI [7.37, 9.83] |
| Ekstrakcja | 7.60 (20 tur, 10 pytań)  95% CI [5.65, 9.30] |
| Humanistyka | 7.55 (20 tur, 10 pytań)  95% CI [6.40, 8.60] |
| Matematyka | 8.00 (20 tur, 10 pytań)  95% CI [6.50, 9.50] |
| Wnioskowanie | 9.25 (20 tur, 10 pytań)  95% CI [8.20, 9.95] |
| Odgrywanie ról | 7.05 (20 tur, 10 pytań)  95% CI [5.80, 8.30] |
| Nauki ścisłe | 7.10 (20 tur, 10 pytań)  95% CI [5.65, 8.50] |
| Piśmiennictwo | 6.75 (20 tur, 10 pytań)  95% CI [4.85, 8.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.59 (78 tur, 40 pytań)  95% CI [7.91, 9.22] |
| bez referencji | 6.94 (81 tur, 41 pytań)  95% CI [6.12, 7.70] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.97
- **task_completion**: 2.43
- **usefulness**: 1.58
- **polish**: 0.77

## Odsetek odpowiedzi w języku polskim

**78.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 124 | 78.0% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 23 | 14.5% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
