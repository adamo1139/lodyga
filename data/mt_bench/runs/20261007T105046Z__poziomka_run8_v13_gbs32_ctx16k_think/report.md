# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run8_v13_gbs32_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T105046Z__poziomka_run8_v13_gbs32_ctx16k_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.57**  (160 tur, 80 pytań; 95% CI [0.36, 0.82])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.85 (80 tur, 80 pytań)  95% CI [0.49, 1.30] |
| Tura 2 | 0.29 (80 tur, 80 pytań)  95% CI [0.11, 0.53] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Humanistyka | 0.70 (20 tur, 10 pytań)  95% CI [0.05, 1.70] |
| Matematyka | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Wnioskowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 0.90] |
| Odgrywanie ról | 1.20 (20 tur, 10 pytań)  95% CI [0.50, 2.00] |
| Nauki ścisłe | 0.20 (20 tur, 10 pytań)  95% CI [0.05, 0.35] |
| Piśmiennictwo | 1.10 (20 tur, 10 pytań)  95% CI [0.35, 1.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.38 (79 tur, 40 pytań)  95% CI [0.16, 0.69] |
| bez referencji | 0.75 (81 tur, 41 pytań)  95% CI [0.41, 1.15] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.22
- **task_completion**: 0.16
- **usefulness**: 0.06
- **polish**: 0.13

## Odsetek odpowiedzi w języku polskim

**49.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 79 | 49.4% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 75 | 46.9% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.2% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

Brak.
