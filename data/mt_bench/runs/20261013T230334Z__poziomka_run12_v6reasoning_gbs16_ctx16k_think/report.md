# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run12_v6reasoning_gbs16_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T230334Z__poziomka_run12_v6reasoning_gbs16_ctx16k_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.86**  (159 tur, 80 pytań; 95% CI [0.64, 1.09])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.11 (79 tur, 79 pytań)  95% CI [0.75, 1.53] |
| Tura 2 | 0.60 (80 tur, 80 pytań)  95% CI [0.39, 0.84] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 0.95] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.55, 2.10] |
| Matematyka | 1.45 (20 tur, 10 pytań)  95% CI [0.50, 2.60] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.50, 1.40] |
| Odgrywanie ról | 0.90 (20 tur, 10 pytań)  95% CI [0.45, 1.40] |
| Nauki ścisłe | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 0.90] |
| Piśmiennictwo | 1.16 (19 tur, 10 pytań)  95% CI [0.58, 1.83] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.70 (79 tur, 40 pytań)  95% CI [0.39, 1.08] |
| bez referencji | 1.01 (80 tur, 41 pytań)  95% CI [0.72, 1.33] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.28
- **task_completion**: 0.28
- **usefulness**: 0.08
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**77.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 123 | 77.4% |
| inny język | 6 | 3.8% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 21 | 13.2% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — cmn_Hans: 2, cmn_Hant: 1, fas_Arab: 2, lit_Latn: 1.

## Tury bez oceny

- invalid_json: 1
