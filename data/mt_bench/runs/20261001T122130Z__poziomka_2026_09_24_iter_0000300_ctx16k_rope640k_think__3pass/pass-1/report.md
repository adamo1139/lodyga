# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx16k_rope640k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T122130Z__poziomka_2026_09_24_iter_0000300_ctx16k_rope640k_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.51**  (158 tur, 80 pytań; 95% CI [0.37, 0.67])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.61 (80 tur, 80 pytań)  95% CI [0.41, 0.84] |
| Tura 2 | 0.41 (78 tur, 78 pytań)  95% CI [0.22, 0.63] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Humanistyka | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Matematyka | 0.78 (18 tur, 10 pytań)  95% CI [0.42, 1.12] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.85] |
| Odgrywanie ról | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.55] |
| Nauki ścisłe | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Piśmiennictwo | 1.10 (20 tur, 10 pytań)  95% CI [0.60, 1.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.38 (77 tur, 40 pytań)  95% CI [0.22, 0.55] |
| bez referencji | 0.64 (81 tur, 41 pytań)  95% CI [0.41, 0.90] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.20
- **task_completion**: 0.13
- **usefulness**: 0.03
- **polish**: 0.15

## Odsetek odpowiedzi w języku polskim

**75.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 120 | 75.9% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 26 | 16.5% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — deu_Latn: 1, ell_Grek: 1.

## Tury bez oceny

- invalid_json: 2
