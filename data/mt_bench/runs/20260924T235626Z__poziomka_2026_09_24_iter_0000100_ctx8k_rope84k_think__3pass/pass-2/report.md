# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T235626Z__poziomka_2026_09_24_iter_0000100_ctx8k_rope84k_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.11**  (158 tur, 80 pytań; 95% CI [0.85, 1.38])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.44 (80 tur, 80 pytań)  95% CI [1.05, 1.85] |
| Tura 2 | 0.77 (78 tur, 78 pytań)  95% CI [0.53, 1.05] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.40, 1.20] |
| Humanistyka | 1.20 (20 tur, 10 pytań)  95% CI [0.55, 1.90] |
| Matematyka | 1.00 (18 tur, 10 pytań)  95% CI [0.19, 2.00] |
| Wnioskowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.35, 0.90] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [1.00, 2.50] |
| Nauki ścisłe | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.40] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.70, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.55 (77 tur, 40 pytań)  95% CI [0.30, 0.82] |
| bez referencji | 1.64 (81 tur, 41 pytań)  95% CI [1.28, 2.02] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.43
- **task_completion**: 0.34
- **usefulness**: 0.09
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**82.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 130 | 82.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 19 | 12.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 2
