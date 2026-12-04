# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T112434Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.73**  (159 tur, 80 pytań; 95% CI [0.55, 0.92])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.94 (79 tur, 79 pytań)  95% CI [0.66, 1.24] |
| Tura 2 | 0.53 (80 tur, 80 pytań)  95% CI [0.34, 0.74] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.05, 0.30] |
| Ekstrakcja | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.90] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.65, 2.00] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.00] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.20, 0.75] |
| Odgrywanie ról | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.35] |
| Nauki ścisłe | 0.32 (19 tur, 10 pytań)  95% CI [0.06, 0.63] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [1.20, 2.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.38 (78 tur, 40 pytań)  95% CI [0.24, 0.54] |
| bez referencji | 1.06 (81 tur, 41 pytań)  95% CI [0.77, 1.37] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.28
- **task_completion**: 0.21
- **usefulness**: 0.03
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**79.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 126 | 79.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 19 | 11.9% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

## Tury bez oceny

- invalid_json: 1
