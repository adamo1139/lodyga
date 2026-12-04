# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T111953Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.03**  (159 tur, 80 pytań; 95% CI [0.79, 1.30])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.25 (80 tur, 80 pytań)  95% CI [0.86, 1.70] |
| Tura 2 | 0.81 (79 tur, 79 pytań)  95% CI [0.58, 1.06] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.75] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.70] |
| Humanistyka | 0.95 (20 tur, 10 pytań)  95% CI [0.35, 1.65] |
| Matematyka | 1.63 (19 tur, 10 pytań)  95% CI [0.60, 3.06] |
| Wnioskowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.50, 1.45] |
| Odgrywanie ról | 0.90 (20 tur, 10 pytań)  95% CI [0.30, 1.70] |
| Nauki ścisłe | 1.40 (20 tur, 10 pytań)  95% CI [0.90, 1.90] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [0.95, 2.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (78 tur, 40 pytań)  95% CI [0.54, 1.28] |
| bez referencji | 1.19 (81 tur, 41 pytań)  95% CI [0.85, 1.54] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.36
- **task_completion**: 0.31
- **usefulness**: 0.06
- **polish**: 0.30

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 96.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

Wykryte inne języki — frp_Latn: 1.

## Tury bez oceny

- invalid_json: 1
