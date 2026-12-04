# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run9_v13_gbs768_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T103415Z__poziomka_run9_v13_gbs768_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.78**  (160 tur, 80 pytań; 95% CI [0.56, 1.02])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.01 (80 tur, 80 pytań)  95% CI [0.70, 1.35] |
| Tura 2 | 0.54 (80 tur, 80 pytań)  95% CI [0.35, 0.75] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Humanistyka | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.50] |
| Matematyka | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Wnioskowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 0.90] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [0.95, 2.70] |
| Nauki ścisłe | 0.55 (20 tur, 10 pytań)  95% CI [0.15, 1.10] |
| Piśmiennictwo | 1.75 (20 tur, 10 pytań)  95% CI [1.05, 2.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.29 (79 tur, 40 pytań)  95% CI [0.15, 0.45] |
| bez referencji | 1.25 (81 tur, 41 pytań)  95% CI [0.89, 1.62] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.31
- **task_completion**: 0.18
- **usefulness**: 0.07
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**98.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 158 | 98.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 0 | 0.0% |

## Tury bez oceny

Brak.
