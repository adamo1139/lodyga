# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run11_v6_gbs16_ctx16k_think_t08_topk40 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T132639Z__poziomka_run11_v6_gbs16_ctx16k_think_t08_topk40/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.03**  (159 tur, 80 pytań; 95% CI [0.76, 1.33])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.39 (79 tur, 79 pytań)  95% CI [0.94, 1.89] |
| Tura 2 | 0.68 (80 tur, 80 pytań)  95% CI [0.42, 0.95] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.40] |
| Humanistyka | 0.75 (20 tur, 10 pytań)  95% CI [0.10, 1.60] |
| Matematyka | 1.26 (19 tur, 10 pytań)  95% CI [0.26, 2.55] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.55, 1.55] |
| Odgrywanie ról | 1.25 (20 tur, 10 pytań)  95% CI [0.65, 1.90] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.30] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.55, 3.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.71 (78 tur, 40 pytań)  95% CI [0.39, 1.09] |
| bez referencji | 1.35 (81 tur, 41 pytań)  95% CI [0.93, 1.79] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.37
- **task_completion**: 0.33
- **usefulness**: 0.11
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**61.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 98 | 61.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 53 | 33.3% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — cmn_Hans: 1.

## Tury bez oceny

- invalid_json: 1
