# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T114224Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.89**  (159 tur, 80 pytań; 95% CI [0.68, 1.14])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.07 (80 tur, 80 pytań)  95% CI [0.76, 1.45] |
| Tura 2 | 0.71 (79 tur, 79 pytań)  95% CI [0.46, 1.04] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.65] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.05, 0.85] |
| Humanistyka | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.15] |
| Matematyka | 1.11 (19 tur, 10 pytań)  95% CI [0.60, 1.78] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.70, 3.00] |
| Odgrywanie ról | 0.75 (20 tur, 10 pytań)  95% CI [0.40, 1.15] |
| Nauki ścisłe | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.85] |
| Piśmiennictwo | 1.65 (20 tur, 10 pytań)  95% CI [1.10, 2.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.92 (78 tur, 40 pytań)  95% CI [0.57, 1.36] |
| bez referencji | 0.86 (81 tur, 41 pytań)  95% CI [0.62, 1.13] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.28
- **task_completion**: 0.24
- **usefulness**: 0.06
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 1
