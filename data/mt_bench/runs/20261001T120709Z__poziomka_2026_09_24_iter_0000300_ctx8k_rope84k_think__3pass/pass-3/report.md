# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T120709Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.76**  (160 tur, 80 pytań; 95% CI [0.55, 1.00])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.86 (80 tur, 80 pytań)  95% CI [0.56, 1.21] |
| Tura 2 | 0.66 (80 tur, 80 pytań)  95% CI [0.42, 0.94] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.10, 1.70] |
| Humanistyka | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 0.95] |
| Matematyka | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Wnioskowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 1.00] |
| Odgrywanie ról | 0.90 (20 tur, 10 pytań)  95% CI [0.20, 1.80] |
| Nauki ścisłe | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.20] |
| Piśmiennictwo | 1.90 (20 tur, 10 pytań)  95% CI [1.25, 2.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.43 (79 tur, 40 pytań)  95% CI [0.24, 0.65] |
| bez referencji | 1.09 (81 tur, 41 pytań)  95% CI [0.73, 1.46] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.31
- **task_completion**: 0.21
- **usefulness**: 0.04
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**83.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 133 | 83.1% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 15 | 9.4% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — cmn_Hans: 1, yue_Hant: 1.

## Tury bez oceny

Brak.
