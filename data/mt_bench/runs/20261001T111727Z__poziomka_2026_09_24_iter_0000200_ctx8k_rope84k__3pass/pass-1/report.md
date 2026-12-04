# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T111727Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.02**  (160 tur, 80 pytań; 95% CI [0.82, 1.23])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.21 (80 tur, 80 pytań)  95% CI [0.91, 1.52] |
| Tura 2 | 0.82 (80 tur, 80 pytań)  95% CI [0.60, 1.09] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Ekstrakcja | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.85] |
| Humanistyka | 1.35 (20 tur, 10 pytań)  95% CI [0.70, 2.10] |
| Matematyka | 1.30 (20 tur, 10 pytań)  95% CI [0.90, 1.70] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.45, 1.20] |
| Odgrywanie ról | 1.30 (20 tur, 10 pytań)  95% CI [0.70, 2.00] |
| Nauki ścisłe | 0.75 (20 tur, 10 pytań)  95% CI [0.45, 1.10] |
| Piśmiennictwo | 1.85 (20 tur, 10 pytań)  95% CI [1.35, 2.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.78 (79 tur, 40 pytań)  95% CI [0.58, 1.00] |
| bez referencji | 1.25 (81 tur, 41 pytań)  95% CI [0.94, 1.57] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.37
- **task_completion**: 0.24
- **usefulness**: 0.04
- **polish**: 0.36

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

## Tury bez oceny

Brak.
