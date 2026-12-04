# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx16k_rope640k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T122130Z__poziomka_2026_09_24_iter_0000300_ctx16k_rope640k_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.54**  (158 tur, 80 pytań; 95% CI [0.36, 0.73])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.74 (80 tur, 80 pytań)  95% CI [0.45, 1.06] |
| Tura 2 | 0.33 (78 tur, 78 pytań)  95% CI [0.18, 0.51] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.05, 0.85] |
| Humanistyka | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.15] |
| Matematyka | 0.44 (18 tur, 10 pytań)  95% CI [0.07, 0.89] |
| Wnioskowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Odgrywanie ról | 1.10 (20 tur, 10 pytań)  95% CI [0.60, 1.60] |
| Nauki ścisłe | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [1.05, 2.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.19 (77 tur, 40 pytań)  95% CI [0.06, 0.36] |
| bez referencji | 0.86 (81 tur, 41 pytań)  95% CI [0.57, 1.18] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.23
- **task_completion**: 0.16
- **usefulness**: 0.05
- **polish**: 0.09

## Odsetek odpowiedzi w języku polskim

**76.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 121 | 76.6% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 24 | 15.2% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

Wykryte inne języki — ces_Latn: 1, cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 2
