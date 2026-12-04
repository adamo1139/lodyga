# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run5_0212_qnormfix_prefill_t10_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261006T181558Z__poziomka_run5_0212_qnormfix_prefill_t10_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.90**  (160 tur, 80 pytań; 95% CI [0.64, 1.20])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.16 (80 tur, 80 pytań)  95% CI [0.72, 1.66] |
| Tura 2 | 0.64 (80 tur, 80 pytań)  95% CI [0.40, 0.91] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.10, 0.95] |
| Humanistyka | 1.00 (20 tur, 10 pytań)  95% CI [0.35, 1.80] |
| Matematyka | 1.05 (20 tur, 10 pytań)  95% CI [0.15, 2.25] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.05] |
| Odgrywanie ról | 1.40 (20 tur, 10 pytań)  95% CI [0.50, 2.50] |
| Nauki ścisłe | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.85] |
| Piśmiennictwo | 2.10 (20 tur, 10 pytań)  95% CI [1.30, 2.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.51 (79 tur, 40 pytań)  95% CI [0.21, 0.87] |
| bez referencji | 1.28 (81 tur, 41 pytań)  95% CI [0.89, 1.71] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.33
- **task_completion**: 0.28
- **usefulness**: 0.12
- **polish**: 0.18

## Odsetek odpowiedzi w języku polskim

**78.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 126 | 78.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 32 | 20.0% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

## Tury bez oceny

Brak.
