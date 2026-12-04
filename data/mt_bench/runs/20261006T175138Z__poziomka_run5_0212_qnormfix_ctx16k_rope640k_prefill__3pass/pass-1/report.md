# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run5_0212_qnormfix_ctx16k_rope640k_prefill · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261006T175138Z__poziomka_run5_0212_qnormfix_ctx16k_rope640k_prefill__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.62**  (159 tur, 80 pytań; 95% CI [0.41, 0.86])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.79 (80 tur, 80 pytań)  95% CI [0.46, 1.19] |
| Tura 2 | 0.46 (79 tur, 79 pytań)  95% CI [0.27, 0.68] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.55] |
| Humanistyka | 0.90 (20 tur, 10 pytań)  95% CI [0.10, 1.95] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.00, 1.70] |
| Wnioskowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Odgrywanie ról | 1.32 (19 tur, 10 pytań)  95% CI [0.78, 1.89] |
| Nauki ścisłe | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Piśmiennictwo | 1.35 (20 tur, 10 pytań)  95% CI [0.75, 2.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.32 (79 tur, 40 pytań)  95% CI [0.11, 0.62] |
| bez referencji | 0.93 (80 tur, 41 pytań)  95% CI [0.59, 1.29] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.25
- **task_completion**: 0.16
- **usefulness**: 0.07
- **polish**: 0.15

## Odsetek odpowiedzi w języku polskim

**56.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 89 | 56.0% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 69 | 43.4% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

## Tury bez oceny

- invalid_json: 1
