# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run5_0212_qnormfix_ctx16k_rope640k_prefill · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261006T175138Z__poziomka_run5_0212_qnormfix_ctx16k_rope640k_prefill__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.72**  (159 tur, 80 pytań; 95% CI [0.46, 1.01])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.00 (79 tur, 79 pytań)  95% CI [0.56, 1.54] |
| Tura 2 | 0.44 (80 tur, 80 pytań)  95% CI [0.28, 0.61] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.65] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.25, 0.80] |
| Humanistyka | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 1.00] |
| Matematyka | 1.65 (20 tur, 10 pytań)  95% CI [0.45, 3.20] |
| Wnioskowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.80] |
| Odgrywanie ról | 0.75 (20 tur, 10 pytań)  95% CI [0.20, 1.40] |
| Nauki ścisłe | 0.26 (19 tur, 10 pytań)  95% CI [0.00, 0.55] |
| Piśmiennictwo | 1.45 (20 tur, 10 pytań)  95% CI [0.45, 2.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.67 (78 tur, 40 pytań)  95% CI [0.28, 1.14] |
| bez referencji | 0.77 (81 tur, 41 pytań)  95% CI [0.44, 1.15] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.25
- **task_completion**: 0.19
- **usefulness**: 0.08
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**62.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 99 | 62.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 56 | 35.2% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — eng_Latn: 1.

## Tury bez oceny

- invalid_json: 1
