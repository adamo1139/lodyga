# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T123136Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.23**  (158 tur, 79 pytań; 95% CI [0.95, 1.52])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.58 (79 tur, 79 pytań)  95% CI [1.14, 2.06] |
| Tura 2 | 0.87 (79 tur, 79 pytań)  95% CI [0.59, 1.22] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 1.05] |
| Humanistyka | 1.75 (20 tur, 10 pytań)  95% CI [0.85, 2.80] |
| Matematyka | 0.78 (18 tur, 9 pytań)  95% CI [0.28, 1.39] |
| Wnioskowanie | 1.65 (20 tur, 10 pytań)  95% CI [0.65, 2.85] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [1.05, 2.60] |
| Nauki ścisłe | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.50] |
| Piśmiennictwo | 2.25 (20 tur, 10 pytań)  95% CI [1.60, 2.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.71 (77 tur, 39 pytań)  95% CI [0.39, 1.13] |
| bez referencji | 1.72 (81 tur, 41 pytań)  95% CI [1.34, 2.12] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.43
- **task_completion**: 0.37
- **usefulness**: 0.12
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**92.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 92.4% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

## Tury bez oceny

- invalid_json: 2
