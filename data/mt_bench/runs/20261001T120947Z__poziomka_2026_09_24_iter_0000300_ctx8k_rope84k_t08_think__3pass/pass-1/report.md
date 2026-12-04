# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T120947Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.73**  (159 tur, 80 pytań; 95% CI [0.50, 0.97])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.01 (80 tur, 80 pytań)  95% CI [0.66, 1.41] |
| Tura 2 | 0.44 (79 tur, 79 pytań)  95% CI [0.22, 0.75] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.55, 1.55] |
| Matematyka | 0.85 (20 tur, 10 pytań)  95% CI [0.15, 1.90] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.20, 1.35] |
| Odgrywanie ról | 0.89 (19 tur, 10 pytań)  95% CI [0.33, 1.55] |
| Nauki ścisłe | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.75] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [0.80, 2.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.49 (79 tur, 40 pytań)  95% CI [0.23, 0.84] |
| bez referencji | 0.96 (80 tur, 41 pytań)  95% CI [0.63, 1.34] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.30
- **task_completion**: 0.23
- **usefulness**: 0.05
- **polish**: 0.16

## Odsetek odpowiedzi w języku polskim

**78.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 124 | 78.0% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 21 | 13.2% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — cmn_Hant: 1, epo_Latn: 1.

## Tury bez oceny

- invalid_json: 1
