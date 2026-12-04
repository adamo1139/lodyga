# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T123633Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.94**  (158 tur, 80 pytań; 95% CI [0.71, 1.19])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.23 (79 tur, 79 pytań)  95% CI [0.89, 1.61] |
| Tura 2 | 0.66 (79 tur, 79 pytań)  95% CI [0.42, 0.95] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.11 (19 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.30, 0.95] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.50, 1.85] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.20] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.10, 1.50] |
| Odgrywanie ról | 1.26 (19 tur, 10 pytań)  95% CI [0.61, 1.94] |
| Nauki ścisłe | 1.25 (20 tur, 10 pytań)  95% CI [0.60, 1.95] |
| Piśmiennictwo | 1.85 (20 tur, 10 pytań)  95% CI [1.15, 2.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.56 (78 tur, 40 pytań)  95% CI [0.33, 0.83] |
| bez referencji | 1.31 (80 tur, 41 pytań)  95% CI [0.95, 1.69] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.35
- **task_completion**: 0.31
- **usefulness**: 0.08
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**85.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 135 | 85.4% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.7% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

Wykryte inne języki — scn_Latn: 2.

## Tury bez oceny

- invalid_json: 2
