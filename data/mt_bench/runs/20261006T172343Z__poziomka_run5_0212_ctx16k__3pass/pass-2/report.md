# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run5_0212_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261006T172343Z__poziomka_run5_0212_ctx16k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.66**  (160 tur, 80 pytań; 95% CI [1.33, 2.01])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.76 (80 tur, 80 pytań)  95% CI [1.35, 2.20] |
| Tura 2 | 1.56 (80 tur, 80 pytań)  95% CI [1.19, 1.98] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.65] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.80, 4.00] |
| Matematyka | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.00] |
| Wnioskowanie | 1.80 (20 tur, 10 pytań)  95% CI [1.25, 2.45] |
| Odgrywanie ról | 2.25 (20 tur, 10 pytań)  95% CI [1.35, 3.20] |
| Nauki ścisłe | 1.60 (20 tur, 10 pytań)  95% CI [0.90, 2.40] |
| Piśmiennictwo | 3.15 (20 tur, 10 pytań)  95% CI [2.30, 4.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.84 (79 tur, 40 pytań)  95% CI [0.56, 1.15] |
| bez referencji | 2.47 (81 tur, 41 pytań)  95% CI [2.00, 2.98] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.44
- **usefulness**: 0.19
- **polish**: 0.50

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

Brak.
