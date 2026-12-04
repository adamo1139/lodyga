# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T114224Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.83**  (159 tur, 80 pytań; 95% CI [0.62, 1.05])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.97 (79 tur, 79 pytań)  95% CI [0.68, 1.28] |
| Tura 2 | 0.69 (80 tur, 80 pytań)  95% CI [0.46, 0.94] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 1.05] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.20] |
| Humanistyka | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.65] |
| Matematyka | 0.79 (19 tur, 10 pytań)  95% CI [0.45, 1.11] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.50] |
| Odgrywanie ról | 1.10 (20 tur, 10 pytań)  95% CI [0.40, 1.95] |
| Nauki ścisłe | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.80] |
| Piśmiennictwo | 2.00 (20 tur, 10 pytań)  95% CI [1.50, 2.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.67 (78 tur, 40 pytań)  95% CI [0.42, 0.94] |
| bez referencji | 0.99 (81 tur, 41 pytań)  95% CI [0.68, 1.31] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.27
- **task_completion**: 0.20
- **usefulness**: 0.04
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**89.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 89.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 12 | 7.5% |

Wykryte inne języki — lmo_Latn: 1.

## Tury bez oceny

- invalid_json: 1
