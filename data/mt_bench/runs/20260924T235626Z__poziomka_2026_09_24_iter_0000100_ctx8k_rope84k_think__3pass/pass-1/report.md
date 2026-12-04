# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T235626Z__poziomka_2026_09_24_iter_0000100_ctx8k_rope84k_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.19**  (160 tur, 80 pytań; 95% CI [0.92, 1.48])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.40 (80 tur, 80 pytań)  95% CI [0.99, 1.86] |
| Tura 2 | 0.97 (80 tur, 80 pytań)  95% CI [0.70, 1.27] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.40, 1.25] |
| Humanistyka | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.25] |
| Matematyka | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.45] |
| Wnioskowanie | 1.20 (20 tur, 10 pytań)  95% CI [0.40, 2.15] |
| Odgrywanie ról | 2.05 (20 tur, 10 pytań)  95% CI [1.20, 2.95] |
| Nauki ścisłe | 1.00 (20 tur, 10 pytań)  95% CI [0.40, 1.70] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.30, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.71 (79 tur, 40 pytań)  95% CI [0.44, 1.04] |
| bez referencji | 1.65 (81 tur, 41 pytań)  95% CI [1.24, 2.09] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.43
- **task_completion**: 0.38
- **usefulness**: 0.09
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**81.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 131 | 81.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 19 | 11.9% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

## Tury bez oceny

Brak.
