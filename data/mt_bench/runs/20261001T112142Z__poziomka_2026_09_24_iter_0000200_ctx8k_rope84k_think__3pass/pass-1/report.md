# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T112142Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.70**  (159 tur, 80 pytań; 95% CI [0.51, 0.90])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.99 (79 tur, 79 pytań)  95% CI [0.68, 1.32] |
| Tura 2 | 0.41 (80 tur, 80 pytań)  95% CI [0.25, 0.59] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.75] |
| Humanistyka | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.85] |
| Matematyka | 0.84 (19 tur, 10 pytań)  95% CI [0.50, 1.21] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.90] |
| Odgrywanie ról | 1.05 (20 tur, 10 pytań)  95% CI [0.35, 1.85] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.05] |
| Piśmiennictwo | 1.60 (20 tur, 10 pytań)  95% CI [0.90, 2.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.51 (78 tur, 40 pytań)  95% CI [0.33, 0.71] |
| bez referencji | 0.88 (81 tur, 41 pytań)  95% CI [0.57, 1.20] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.26
- **task_completion**: 0.18
- **usefulness**: 0.04
- **polish**: 0.22

## Odsetek odpowiedzi w języku polskim

**78.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 125 | 78.6% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 22 | 13.8% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — bos_Latn: 1, cmn_Hant: 1, lmo_Latn: 2.

## Tury bez oceny

- invalid_json: 1
