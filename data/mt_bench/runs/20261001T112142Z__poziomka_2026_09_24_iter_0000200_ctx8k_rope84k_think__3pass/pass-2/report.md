# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T112142Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.04**  (158 tur, 80 pytań; 95% CI [0.80, 1.30])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.40 (80 tur, 80 pytań)  95% CI [1.02, 1.81] |
| Tura 2 | 0.67 (78 tur, 78 pytań)  95% CI [0.42, 0.94] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.10, 1.25] |
| Humanistyka | 0.70 (20 tur, 10 pytań)  95% CI [0.20, 1.35] |
| Matematyka | 1.53 (19 tur, 10 pytań)  95% CI [0.95, 2.30] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.60] |
| Odgrywanie ról | 1.74 (19 tur, 10 pytań)  95% CI [1.05, 2.60] |
| Nauki ścisłe | 0.75 (20 tur, 10 pytań)  95% CI [0.40, 1.10] |
| Piśmiennictwo | 1.90 (20 tur, 10 pytań)  95% CI [1.05, 2.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (78 tur, 40 pytań)  95% CI [0.58, 1.19] |
| bez referencji | 1.20 (80 tur, 41 pytań)  95% CI [0.83, 1.61] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.28
- **usefulness**: 0.09
- **polish**: 0.27

## Odsetek odpowiedzi w języku polskim

**80.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 127 | 80.4% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 17 | 10.8% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

Wykryte inne języki — deu_Latn: 1, frp_Latn: 1.

## Tury bez oceny

- invalid_json: 2
