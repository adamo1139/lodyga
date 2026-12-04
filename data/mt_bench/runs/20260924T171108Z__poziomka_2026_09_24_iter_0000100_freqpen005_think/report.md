# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T171108Z__poziomka_2026_09_24_iter_0000100_freqpen005_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.79**  (159 tur, 80 pytań; 95% CI [0.58, 1.01])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.01 (80 tur, 80 pytań)  95% CI [0.65, 1.43] |
| Tura 2 | 0.56 (79 tur, 79 pytań)  95% CI [0.37, 0.77] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 1.00] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.60, 1.50] |
| Matematyka | 1.32 (19 tur, 10 pytań)  95% CI [0.45, 2.32] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.50, 1.35] |
| Odgrywanie ról | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.90] |
| Nauki ścisłe | 1.10 (20 tur, 10 pytań)  95% CI [0.45, 1.80] |
| Piśmiennictwo | 1.10 (20 tur, 10 pytań)  95% CI [0.45, 1.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.79 (78 tur, 40 pytań)  95% CI [0.48, 1.15] |
| bez referencji | 0.78 (81 tur, 41 pytań)  95% CI [0.51, 1.06] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.31
- **task_completion**: 0.26
- **usefulness**: 0.08
- **polish**: 0.14

## Odsetek odpowiedzi w języku polskim

**62.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 100 | 62.9% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 46 | 28.9% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

Wykryte inne języki — deu_Latn: 1, lim_Latn: 1.

## Tury bez oceny

- invalid_json: 1
