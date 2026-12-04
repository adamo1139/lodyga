# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run5_0212_qnormfix_ctx16k_rope640k_prefill · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261006T173713Z__poziomka_run5_0212_qnormfix_ctx16k_rope640k_prefill__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.70**  (159 tur, 80 pytań; 95% CI [0.49, 0.93])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.91 (79 tur, 79 pytań)  95% CI [0.61, 1.27] |
| Tura 2 | 0.49 (80 tur, 80 pytań)  95% CI [0.26, 0.74] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Humanistyka | 1.00 (20 tur, 10 pytań)  95% CI [0.45, 1.65] |
| Matematyka | 0.79 (19 tur, 10 pytań)  95% CI [0.10, 1.89] |
| Wnioskowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 0.90] |
| Odgrywanie ról | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.10] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.35, 0.90] |
| Piśmiennictwo | 1.65 (20 tur, 10 pytań)  95% CI [0.85, 2.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.38 (78 tur, 40 pytań)  95% CI [0.16, 0.69] |
| bez referencji | 1.00 (81 tur, 41 pytań)  95% CI [0.71, 1.33] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.31
- **task_completion**: 0.24
- **usefulness**: 0.06
- **polish**: 0.09

## Odsetek odpowiedzi w języku polskim

**97.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 155 | 97.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 1
