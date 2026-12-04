# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run5_0212_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261006T172343Z__poziomka_run5_0212_ctx16k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.89**  (160 tur, 80 pytań; 95% CI [1.51, 2.29])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.15 (80 tur, 80 pytań)  95% CI [1.62, 2.70] |
| Tura 2 | 1.64 (80 tur, 80 pytań)  95% CI [1.25, 2.04] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Ekstrakcja | 1.15 (20 tur, 10 pytań)  95% CI [0.65, 1.70] |
| Humanistyka | 2.70 (20 tur, 10 pytań)  95% CI [1.55, 3.80] |
| Matematyka | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.00] |
| Wnioskowanie | 2.40 (20 tur, 10 pytań)  95% CI [1.25, 3.70] |
| Odgrywanie ról | 2.85 (20 tur, 10 pytań)  95% CI [1.90, 3.75] |
| Nauki ścisłe | 2.35 (20 tur, 10 pytań)  95% CI [1.30, 3.45] |
| Piśmiennictwo | 2.85 (20 tur, 10 pytań)  95% CI [2.00, 3.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.04 (79 tur, 40 pytań)  95% CI [0.63, 1.51] |
| bez referencji | 2.73 (81 tur, 41 pytań)  95% CI [2.24, 3.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.53
- **usefulness**: 0.25
- **polish**: 0.49

## Odsetek odpowiedzi w języku polskim

**98.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 157 | 98.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.2% |

## Tury bez oceny

Brak.
