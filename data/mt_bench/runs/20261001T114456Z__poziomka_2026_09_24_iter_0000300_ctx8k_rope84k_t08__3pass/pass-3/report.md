# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T114456Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.83**  (160 tur, 80 pytań; 95% CI [0.59, 1.10])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.05 (80 tur, 80 pytań)  95% CI [0.71, 1.44] |
| Tura 2 | 0.61 (80 tur, 80 pytań)  95% CI [0.34, 0.96] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.45 (20 tur, 10 pytań)  95% CI [0.00, 1.05] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.50, 1.60] |
| Matematyka | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |
| Wnioskowanie | 1.25 (20 tur, 10 pytań)  95% CI [0.00, 2.80] |
| Odgrywanie ról | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.40] |
| Nauki ścisłe | 0.75 (20 tur, 10 pytań)  95% CI [0.45, 1.05] |
| Piśmiennictwo | 1.75 (20 tur, 10 pytań)  95% CI [1.20, 2.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.62 (79 tur, 40 pytań)  95% CI [0.25, 1.09] |
| bez referencji | 1.04 (81 tur, 41 pytań)  95% CI [0.76, 1.32] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.37
- **task_completion**: 0.22
- **usefulness**: 0.09
- **polish**: 0.16

## Odsetek odpowiedzi w języku polskim

**95.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 95.0% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — hrv_Latn: 1, lat_Latn: 1.

## Tury bez oceny

Brak.
