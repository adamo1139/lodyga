# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T231902Z__poziomka_instruct_2026_09_30_6_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.62**  (159 tur, 80 pytań; 95% CI [1.32, 1.94])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.76 (80 tur, 80 pytań)  95% CI [1.35, 2.21] |
| Tura 2 | 1.48 (79 tur, 79 pytań)  95% CI [1.10, 1.90] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.10, 1.15] |
| Ekstrakcja | 1.70 (20 tur, 10 pytań)  95% CI [0.75, 2.80] |
| Humanistyka | 2.00 (20 tur, 10 pytań)  95% CI [1.25, 2.80] |
| Matematyka | 0.58 (19 tur, 10 pytań)  95% CI [0.17, 1.05] |
| Wnioskowanie | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.20] |
| Odgrywanie ról | 2.65 (20 tur, 10 pytań)  95% CI [1.70, 3.65] |
| Nauki ścisłe | 1.80 (20 tur, 10 pytań)  95% CI [1.30, 2.30] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.75, 3.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.03 (78 tur, 40 pytań)  95% CI [0.67, 1.44] |
| bez referencji | 2.20 (81 tur, 41 pytań)  95% CI [1.79, 2.60] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.57
- **task_completion**: 0.47
- **usefulness**: 0.18
- **polish**: 0.40

## Odsetek odpowiedzi w języku polskim

**96.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 1
