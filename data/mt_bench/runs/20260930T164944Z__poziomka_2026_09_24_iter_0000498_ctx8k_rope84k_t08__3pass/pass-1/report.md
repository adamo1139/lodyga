# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T164944Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.36**  (160 tur, 80 pytań; 95% CI [1.07, 1.65])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.68 (80 tur, 80 pytań)  95% CI [1.25, 2.11] |
| Tura 2 | 1.04 (80 tur, 80 pytań)  95% CI [0.76, 1.34] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.15, 1.05] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 0.80] |
| Humanistyka | 2.10 (20 tur, 10 pytań)  95% CI [1.45, 2.70] |
| Matematyka | 1.25 (20 tur, 10 pytań)  95% CI [0.70, 1.90] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.15] |
| Odgrywanie ról | 2.15 (20 tur, 10 pytań)  95% CI [1.15, 3.15] |
| Nauki ścisłe | 1.05 (20 tur, 10 pytań)  95% CI [0.60, 1.50] |
| Piśmiennictwo | 2.70 (20 tur, 10 pytań)  95% CI [1.95, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.73 (79 tur, 40 pytań)  95% CI [0.49, 1.00] |
| bez referencji | 1.96 (81 tur, 41 pytań)  95% CI [1.54, 2.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.48
- **task_completion**: 0.44
- **usefulness**: 0.16
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**93.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 93.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

Brak.
