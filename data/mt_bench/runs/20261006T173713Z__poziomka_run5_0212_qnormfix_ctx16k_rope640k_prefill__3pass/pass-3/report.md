# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run5_0212_qnormfix_ctx16k_rope640k_prefill · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261006T173713Z__poziomka_run5_0212_qnormfix_ctx16k_rope640k_prefill__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.64**  (159 tur, 80 pytań; 95% CI [0.45, 0.86])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.91 (79 tur, 79 pytań)  95% CI [0.61, 1.28] |
| Tura 2 | 0.36 (80 tur, 80 pytań)  95% CI [0.19, 0.57] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Humanistyka | 0.90 (20 tur, 10 pytań)  95% CI [0.35, 1.55] |
| Matematyka | 0.58 (19 tur, 10 pytań)  95% CI [0.18, 1.05] |
| Wnioskowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.05] |
| Odgrywanie ról | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 1.00] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.05, 0.80] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [0.85, 2.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.37 (78 tur, 40 pytań)  95% CI [0.20, 0.56] |
| bez referencji | 0.89 (81 tur, 41 pytań)  95% CI [0.57, 1.27] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.25
- **task_completion**: 0.21
- **usefulness**: 0.08
- **polish**: 0.10

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 1
