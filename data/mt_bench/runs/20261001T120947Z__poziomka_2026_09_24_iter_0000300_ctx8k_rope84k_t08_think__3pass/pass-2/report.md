# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T120947Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.66**  (158 tur, 80 pytań; 95% CI [0.47, 0.90])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.86 (79 tur, 79 pytań)  95% CI [0.57, 1.22] |
| Tura 2 | 0.47 (79 tur, 79 pytań)  95% CI [0.24, 0.77] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.00, 1.75] |
| Humanistyka | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Matematyka | 1.06 (18 tur, 10 pytań)  95% CI [0.28, 2.26] |
| Wnioskowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.85] |
| Odgrywanie ról | 0.75 (20 tur, 10 pytań)  95% CI [0.55, 0.95] |
| Nauki ścisłe | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Piśmiennictwo | 1.35 (20 tur, 10 pytań)  95% CI [0.85, 1.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.61 (77 tur, 40 pytań)  95% CI [0.28, 1.04] |
| bez referencji | 0.72 (81 tur, 41 pytań)  95% CI [0.51, 0.94] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.24
- **task_completion**: 0.22
- **usefulness**: 0.04
- **polish**: 0.17

## Odsetek odpowiedzi w języku polskim

**82.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 131 | 82.9% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 12 | 7.6% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

Wykryte inne języki — cmn_Hant: 1, kas_Deva: 1, vec_Latn: 1.

## Tury bez oceny

- invalid_json: 2
