# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T235242Z__poziomka_2026_09_24_iter_0000100_ctx8k_rope84k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.39**  (160 tur, 80 pytań; 95% CI [1.12, 1.69])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.71 (80 tur, 80 pytań)  95% CI [1.30, 2.16] |
| Tura 2 | 1.07 (80 tur, 80 pytań)  95% CI [0.79, 1.40] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.55] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.60] |
| Humanistyka | 1.55 (20 tur, 10 pytań)  95% CI [0.85, 2.35] |
| Matematyka | 1.20 (20 tur, 10 pytań)  95% CI [0.35, 2.45] |
| Wnioskowanie | 1.40 (20 tur, 10 pytań)  95% CI [1.00, 1.85] |
| Odgrywanie ról | 2.35 (20 tur, 10 pytań)  95% CI [1.30, 3.35] |
| Nauki ścisłe | 1.75 (20 tur, 10 pytań)  95% CI [1.25, 2.25] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [1.00, 2.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.92 (79 tur, 40 pytań)  95% CI [0.62, 1.29] |
| bez referencji | 1.85 (81 tur, 41 pytań)  95% CI [1.44, 2.26] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.49
- **task_completion**: 0.42
- **usefulness**: 0.12
- **polish**: 0.36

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
