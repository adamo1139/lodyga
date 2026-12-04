# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run9_v13_gbs768_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T104550Z__poziomka_run9_v13_gbs768_ctx16k_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.14**  (160 tur, 80 pytań; 95% CI [0.00, 0.33])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.25 (80 tur, 80 pytań)  95% CI [0.00, 0.62] |
| Tura 2 | 0.03 (80 tur, 80 pytań)  95% CI [0.00, 0.07] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.50] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.50] |
| Humanistyka | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Matematyka | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Wnioskowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Odgrywanie ról | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Nauki ścisłe | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Piśmiennictwo | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.25 (79 tur, 40 pytań)  95% CI [0.00, 0.63] |
| bez referencji | 0.02 (81 tur, 41 pytań)  95% CI [0.00, 0.07] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.06
- **task_completion**: 0.04
- **usefulness**: 0.03
- **polish**: 0.01

## Odsetek odpowiedzi w języku polskim

**13.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 21 | 13.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 139 | 86.9% |
| nierozstrzygnięte (pewność < 0.5) | 0 | 0.0% |

## Tury bez oceny

Brak.
