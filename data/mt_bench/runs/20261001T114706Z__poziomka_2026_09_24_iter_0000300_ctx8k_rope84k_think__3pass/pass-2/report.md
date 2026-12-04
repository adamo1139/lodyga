# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T114706Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.78**  (159 tur, 80 pytań; 95% CI [0.56, 1.03])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.05 (80 tur, 80 pytań)  95% CI [0.71, 1.45] |
| Tura 2 | 0.51 (79 tur, 79 pytań)  95% CI [0.30, 0.75] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.65] |
| Humanistyka | 0.65 (20 tur, 10 pytań)  95% CI [0.10, 1.30] |
| Matematyka | 0.89 (19 tur, 10 pytań)  95% CI [0.40, 1.44] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.40, 1.30] |
| Odgrywanie ról | 1.15 (20 tur, 10 pytań)  95% CI [0.60, 1.75] |
| Nauki ścisłe | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [0.95, 2.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.68 (78 tur, 40 pytań)  95% CI [0.40, 1.01] |
| bez referencji | 0.88 (81 tur, 41 pytań)  95% CI [0.56, 1.22] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.27
- **task_completion**: 0.20
- **usefulness**: 0.06
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**72.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 115 | 72.3% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 29 | 18.2% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

Wykryte inne języki — bjn_Latn: 1, ltz_Latn: 1, scn_Latn: 1.

## Tury bez oceny

- invalid_json: 1
