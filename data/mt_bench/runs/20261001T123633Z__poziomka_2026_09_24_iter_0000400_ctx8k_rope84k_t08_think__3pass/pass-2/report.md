# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T123633Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.02**  (158 tur, 80 pytań; 95% CI [0.73, 1.33])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.23 (79 tur, 79 pytań)  95% CI [0.85, 1.66] |
| Tura 2 | 0.81 (79 tur, 79 pytań)  95% CI [0.52, 1.14] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.10, 1.25] |
| Humanistyka | 1.55 (20 tur, 10 pytań)  95% CI [0.65, 2.65] |
| Matematyka | 0.58 (19 tur, 10 pytań)  95% CI [0.25, 0.94] |
| Wnioskowanie | 1.20 (20 tur, 10 pytań)  95% CI [0.45, 2.20] |
| Odgrywanie ról | 1.74 (19 tur, 10 pytań)  95% CI [0.72, 2.95] |
| Nauki ścisłe | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 0.95] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.45, 2.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.59 (78 tur, 40 pytań)  95% CI [0.31, 0.95] |
| bez referencji | 1.44 (80 tur, 41 pytań)  95% CI [1.00, 1.91] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.32
- **usefulness**: 0.09
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**83.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 132 | 83.5% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 15 | 9.5% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — ces_Latn: 1, lmo_Latn: 1.

## Tury bez oceny

- invalid_json: 2
