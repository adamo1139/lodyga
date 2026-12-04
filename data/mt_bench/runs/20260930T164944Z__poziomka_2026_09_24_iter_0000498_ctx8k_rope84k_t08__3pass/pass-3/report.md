# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T164944Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.43**  (159 tur, 80 pytań; 95% CI [1.13, 1.76])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.74 (80 tur, 80 pytań)  95% CI [1.27, 2.24] |
| Tura 2 | 1.11 (79 tur, 79 pytań)  95% CI [0.81, 1.44] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.30, 0.85] |
| Humanistyka | 1.85 (20 tur, 10 pytań)  95% CI [1.20, 2.70] |
| Matematyka | 1.26 (19 tur, 10 pytań)  95% CI [0.45, 2.33] |
| Wnioskowanie | 1.40 (20 tur, 10 pytań)  95% CI [0.60, 2.30] |
| Odgrywanie ról | 2.10 (20 tur, 10 pytań)  95% CI [1.05, 3.30] |
| Nauki ścisłe | 1.60 (20 tur, 10 pytań)  95% CI [1.00, 2.20] |
| Piśmiennictwo | 2.50 (20 tur, 10 pytań)  95% CI [1.85, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.88 (78 tur, 40 pytań)  95% CI [0.55, 1.29] |
| bez referencji | 1.95 (81 tur, 41 pytań)  95% CI [1.54, 2.39] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.48
- **task_completion**: 0.45
- **usefulness**: 0.16
- **polish**: 0.34

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.7% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — cmn_Hans: 1.

## Tury bez oceny

- invalid_json: 1
