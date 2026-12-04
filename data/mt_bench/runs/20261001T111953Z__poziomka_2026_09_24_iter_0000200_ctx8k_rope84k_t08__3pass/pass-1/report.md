# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T111953Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.99**  (158 tur, 80 pytań; 95% CI [0.76, 1.24])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.11 (79 tur, 79 pytań)  95% CI [0.80, 1.48] |
| Tura 2 | 0.86 (79 tur, 79 pytań)  95% CI [0.63, 1.10] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.10, 0.40] |
| Humanistyka | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.50] |
| Matematyka | 1.16 (19 tur, 10 pytań)  95% CI [0.65, 1.80] |
| Wnioskowanie | 1.35 (20 tur, 10 pytań)  95% CI [0.55, 2.50] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [1.20, 2.35] |
| Nauki ścisłe | 0.68 (19 tur, 10 pytań)  95% CI [0.30, 1.10] |
| Piśmiennictwo | 1.50 (20 tur, 10 pytań)  95% CI [0.90, 2.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.74 (77 tur, 40 pytań)  95% CI [0.43, 1.13] |
| bez referencji | 1.22 (81 tur, 41 pytań)  95% CI [0.94, 1.51] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.35
- **task_completion**: 0.28
- **usefulness**: 0.07
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 2
