# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx16k_rope640k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T122130Z__poziomka_2026_09_24_iter_0000300_ctx16k_rope640k_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.52**  (158 tur, 80 pytań; 95% CI [0.35, 0.72])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.71 (79 tur, 79 pytań)  95% CI [0.42, 1.06] |
| Tura 2 | 0.33 (79 tur, 79 pytań)  95% CI [0.19, 0.47] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Humanistyka | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Matematyka | 0.56 (18 tur, 10 pytań)  95% CI [0.18, 0.95] |
| Wnioskowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.05, 0.85] |
| Odgrywanie ról | 0.55 (20 tur, 10 pytań)  95% CI [0.10, 1.10] |
| Nauki ścisłe | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Piśmiennictwo | 1.35 (20 tur, 10 pytań)  95% CI [0.85, 1.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.44 (77 tur, 40 pytań)  95% CI [0.20, 0.77] |
| bez referencji | 0.59 (81 tur, 41 pytań)  95% CI [0.37, 0.84] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.20
- **task_completion**: 0.15
- **usefulness**: 0.03
- **polish**: 0.15

## Odsetek odpowiedzi w języku polskim

**72.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 115 | 72.8% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 32 | 20.3% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — epo_Latn: 1, fur_Latn: 1.

## Tury bez oceny

- invalid_json: 2
