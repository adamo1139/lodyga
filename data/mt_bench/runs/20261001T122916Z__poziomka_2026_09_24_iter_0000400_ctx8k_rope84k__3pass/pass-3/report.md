# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T122916Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.34**  (158 tur, 79 pytań; 95% CI [1.04, 1.66])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.81 (79 tur, 79 pytań)  95% CI [1.35, 2.30] |
| Tura 2 | 0.86 (79 tur, 79 pytań)  95% CI [0.58, 1.18] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.55] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.45, 1.05] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.50, 1.85] |
| Matematyka | 1.00 (18 tur, 9 pytań)  95% CI [0.44, 1.67] |
| Wnioskowanie | 1.65 (20 tur, 10 pytań)  95% CI [0.85, 2.60] |
| Odgrywanie ról | 2.50 (20 tur, 10 pytań)  95% CI [1.20, 3.85] |
| Nauki ścisłe | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.30] |
| Piśmiennictwo | 2.55 (20 tur, 10 pytań)  95% CI [1.90, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.84 (77 tur, 39 pytań)  95% CI [0.54, 1.19] |
| bez referencji | 1.80 (81 tur, 41 pytań)  95% CI [1.34, 2.28] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.35
- **usefulness**: 0.13
- **polish**: 0.39

## Odsetek odpowiedzi w języku polskim

**93.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 93.0% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — lvs_Latn: 1.

## Tury bez oceny

- invalid_json: 2
