# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T112434Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.89**  (157 tur, 80 pytań; 95% CI [0.66, 1.16])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.34 (79 tur, 79 pytań)  95% CI [0.92, 1.81] |
| Tura 2 | 0.44 (78 tur, 78 pytań)  95% CI [0.23, 0.69] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Humanistyka | 1.10 (20 tur, 10 pytań)  95% CI [0.60, 1.65] |
| Matematyka | 1.00 (19 tur, 10 pytań)  95% CI [0.40, 1.63] |
| Wnioskowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.30, 1.95] |
| Odgrywanie ról | 1.00 (19 tur, 10 pytań)  95% CI [0.33, 1.84] |
| Nauki ścisłe | 0.68 (19 tur, 10 pytań)  95% CI [0.25, 1.15] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [1.15, 2.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.70 (77 tur, 40 pytań)  95% CI [0.36, 1.11] |
| bez referencji | 1.07 (80 tur, 41 pytań)  95% CI [0.78, 1.39] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.32
- **task_completion**: 0.25
- **usefulness**: 0.09
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**83.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 131 | 83.4% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 15 | 9.6% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — cmn_Hant: 1, gla_Latn: 1, hrv_Latn: 1.

## Tury bez oceny

- invalid_json: 3
