# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T162811Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.40**  (157 tur, 80 pytań; 95% CI [1.15, 1.67])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.78 (79 tur, 79 pytań)  95% CI [1.38, 2.20] |
| Tura 2 | 1.01 (78 tur, 78 pytań)  95% CI [0.74, 1.29] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.10, 1.30] |
| Ekstrakcja | 0.79 (19 tur, 10 pytań)  95% CI [0.37, 1.28] |
| Humanistyka | 1.68 (19 tur, 10 pytań)  95% CI [1.05, 2.44] |
| Matematyka | 0.95 (19 tur, 10 pytań)  95% CI [0.42, 1.63] |
| Wnioskowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.55, 1.30] |
| Odgrywanie ról | 2.35 (20 tur, 10 pytań)  95% CI [1.60, 3.10] |
| Nauki ścisłe | 1.20 (20 tur, 10 pytań)  95% CI [0.65, 1.80] |
| Piśmiennictwo | 2.60 (20 tur, 10 pytań)  95% CI [2.15, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.82 (77 tur, 40 pytań)  95% CI [0.58, 1.08] |
| bez referencji | 1.96 (80 tur, 41 pytań)  95% CI [1.59, 2.33] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.39
- **usefulness**: 0.13
- **polish**: 0.41

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 3
