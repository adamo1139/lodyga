# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T123633Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.18**  (160 tur, 80 pytań; 95% CI [0.90, 1.49])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.49 (80 tur, 80 pytań)  95% CI [1.02, 2.00] |
| Tura 2 | 0.88 (80 tur, 80 pytań)  95% CI [0.64, 1.14] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.15, 2.00] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.15, 1.05] |
| Humanistyka | 1.35 (20 tur, 10 pytań)  95% CI [0.60, 2.25] |
| Matematyka | 1.05 (20 tur, 10 pytań)  95% CI [0.45, 1.85] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.20, 1.80] |
| Odgrywanie ról | 1.20 (20 tur, 10 pytań)  95% CI [0.70, 1.75] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.05] |
| Piśmiennictwo | 2.85 (20 tur, 10 pytań)  95% CI [2.15, 3.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.85 (79 tur, 40 pytań)  95% CI [0.49, 1.27] |
| bez referencji | 1.51 (81 tur, 41 pytań)  95% CI [1.11, 1.94] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.44
- **task_completion**: 0.36
- **usefulness**: 0.13
- **polish**: 0.26

## Odsetek odpowiedzi w języku polskim

**83.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 133 | 83.1% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 12 | 7.5% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — ast_Latn: 1, yue_Hant: 1.

## Tury bez oceny

Brak.
