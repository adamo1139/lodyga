# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T114706Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.80**  (158 tur, 80 pytań; 95% CI [0.56, 1.06])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.04 (79 tur, 79 pytań)  95% CI [0.66, 1.47] |
| Tura 2 | 0.56 (79 tur, 79 pytań)  95% CI [0.37, 0.76] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Humanistyka | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.20] |
| Matematyka | 0.68 (19 tur, 10 pytań)  95% CI [0.42, 0.95] |
| Wnioskowanie | 1.20 (20 tur, 10 pytań)  95% CI [0.30, 2.25] |
| Odgrywanie ról | 1.16 (19 tur, 10 pytań)  95% CI [0.37, 2.10] |
| Nauki ścisłe | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.85] |
| Piśmiennictwo | 2.00 (20 tur, 10 pytań)  95% CI [1.25, 2.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.62 (78 tur, 40 pytań)  95% CI [0.34, 0.95] |
| bez referencji | 0.97 (80 tur, 41 pytań)  95% CI [0.61, 1.39] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.27
- **task_completion**: 0.23
- **usefulness**: 0.06
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**79.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 125 | 79.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 18 | 11.4% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 7.0% |

## Tury bez oceny

- invalid_json: 2
