# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T120709Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.92**  (156 tur, 80 pytań; 95% CI [0.67, 1.21])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.21 (80 tur, 80 pytań)  95% CI [0.79, 1.70] |
| Tura 2 | 0.62 (76 tur, 76 pytań)  95% CI [0.36, 0.92] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.00, 1.70] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.00, 1.35] |
| Humanistyka | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.15] |
| Matematyka | 0.53 (17 tur, 10 pytań)  95% CI [0.28, 0.79] |
| Wnioskowanie | 1.55 (20 tur, 10 pytań)  95% CI [0.55, 2.70] |
| Odgrywanie ról | 1.21 (19 tur, 10 pytań)  95% CI [0.68, 1.79] |
| Nauki ścisłe | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Piśmiennictwo | 1.80 (20 tur, 10 pytań)  95% CI [1.00, 2.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.76 (76 tur, 40 pytań)  95% CI [0.39, 1.21] |
| bez referencji | 1.07 (80 tur, 41 pytań)  95% CI [0.74, 1.43] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.36
- **task_completion**: 0.27
- **usefulness**: 0.08
- **polish**: 0.22

## Odsetek odpowiedzi w języku polskim

**77.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 121 | 77.6% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.6% |
| pusta odpowiedź (model nic nie wygenerował) | 20 | 12.8% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

Wykryte inne języki — cmn_Hans: 1, cmn_Hant: 2.

## Tury bez oceny

- invalid_json: 4
