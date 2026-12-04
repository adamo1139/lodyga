# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T114456Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.76**  (160 tur, 80 pytań; 95% CI [0.60, 0.93])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.94 (80 tur, 80 pytań)  95% CI [0.68, 1.21] |
| Tura 2 | 0.59 (80 tur, 80 pytań)  95% CI [0.41, 0.79] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.70] |
| Humanistyka | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.05] |
| Matematyka | 1.00 (20 tur, 10 pytań)  95% CI [0.60, 1.40] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.25] |
| Odgrywanie ról | 0.85 (20 tur, 10 pytań)  95% CI [0.55, 1.10] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.05] |
| Piśmiennictwo | 1.65 (20 tur, 10 pytań)  95% CI [1.15, 2.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.61 (79 tur, 40 pytań)  95% CI [0.41, 0.82] |
| bez referencji | 0.91 (81 tur, 41 pytań)  95% CI [0.68, 1.17] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.28
- **task_completion**: 0.24
- **usefulness**: 0.03
- **polish**: 0.22

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 95.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

Brak.
