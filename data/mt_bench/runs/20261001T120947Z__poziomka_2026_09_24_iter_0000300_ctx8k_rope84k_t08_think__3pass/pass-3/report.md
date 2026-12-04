# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T120947Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.70**  (159 tur, 80 pytań; 95% CI [0.49, 0.95])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.97 (80 tur, 80 pytań)  95% CI [0.64, 1.38] |
| Tura 2 | 0.43 (79 tur, 79 pytań)  95% CI [0.22, 0.72] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.20, 0.60] |
| Humanistyka | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.20] |
| Matematyka | 0.21 (19 tur, 10 pytań)  95% CI [0.05, 0.39] |
| Wnioskowanie | 1.25 (20 tur, 10 pytań)  95% CI [0.35, 2.40] |
| Odgrywanie ról | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.10] |
| Nauki ścisłe | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Piśmiennictwo | 1.60 (20 tur, 10 pytań)  95% CI [1.15, 2.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.58 (78 tur, 40 pytań)  95% CI [0.24, 1.00] |
| bez referencji | 0.83 (81 tur, 41 pytań)  95% CI [0.58, 1.07] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.29
- **task_completion**: 0.18
- **usefulness**: 0.04
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**80.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 128 | 80.5% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 22 | 13.8% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — cmn_Hans: 2.

## Tury bez oceny

- invalid_json: 1
