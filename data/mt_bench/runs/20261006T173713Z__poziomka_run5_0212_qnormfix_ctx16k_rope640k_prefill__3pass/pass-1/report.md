# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run5_0212_qnormfix_ctx16k_rope640k_prefill · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261006T173713Z__poziomka_run5_0212_qnormfix_ctx16k_rope640k_prefill__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.72**  (160 tur, 80 pytań; 95% CI [0.51, 0.97])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.80 (80 tur, 80 pytań)  95% CI [0.49, 1.16] |
| Tura 2 | 0.64 (80 tur, 80 pytań)  95% CI [0.40, 0.93] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 1.05] |
| Humanistyka | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.35] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.00, 1.75] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.15] |
| Odgrywanie ról | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.40] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.05] |
| Piśmiennictwo | 1.60 (20 tur, 10 pytań)  95% CI [0.90, 2.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.48 (79 tur, 40 pytań)  95% CI [0.23, 0.82] |
| bez referencji | 0.95 (81 tur, 41 pytań)  95% CI [0.65, 1.28] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.34
- **task_completion**: 0.21
- **usefulness**: 0.05
- **polish**: 0.12

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 95.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — eng_Latn: 1.

## Tury bez oceny

Brak.
