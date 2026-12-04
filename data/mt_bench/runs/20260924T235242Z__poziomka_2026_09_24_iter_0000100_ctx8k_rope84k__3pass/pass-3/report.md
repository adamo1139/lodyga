# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T235242Z__poziomka_2026_09_24_iter_0000100_ctx8k_rope84k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.60**  (159 tur, 80 pytań; 95% CI [1.30, 1.91])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.92 (79 tur, 79 pytań)  95% CI [1.47, 2.41] |
| Tura 2 | 1.27 (80 tur, 80 pytań)  95% CI [0.95, 1.64] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 1.05] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.20] |
| Humanistyka | 2.30 (20 tur, 10 pytań)  95% CI [1.45, 3.10] |
| Matematyka | 2.00 (19 tur, 10 pytań)  95% CI [0.95, 3.21] |
| Wnioskowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.70, 1.55] |
| Odgrywanie ról | 2.10 (20 tur, 10 pytań)  95% CI [1.25, 3.05] |
| Nauki ścisłe | 2.00 (20 tur, 10 pytań)  95% CI [1.20, 2.80] |
| Piśmiennictwo | 2.15 (20 tur, 10 pytań)  95% CI [1.50, 2.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.21 (78 tur, 40 pytań)  95% CI [0.79, 1.66] |
| bez referencji | 1.98 (81 tur, 41 pytań)  95% CI [1.57, 2.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.48
- **usefulness**: 0.16
- **polish**: 0.42

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 95.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

- invalid_json: 1
