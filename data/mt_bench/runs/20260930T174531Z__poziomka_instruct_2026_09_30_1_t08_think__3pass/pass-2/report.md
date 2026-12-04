# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T174531Z__poziomka_instruct_2026_09_30_1_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.10**  (159 tur, 80 pytań; 95% CI [0.85, 1.38])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.49 (79 tur, 79 pytań)  95% CI [1.08, 1.94] |
| Tura 2 | 0.71 (80 tur, 80 pytań)  95% CI [0.47, 0.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.20] |
| Humanistyka | 1.35 (20 tur, 10 pytań)  95% CI [0.80, 2.00] |
| Matematyka | 0.79 (19 tur, 10 pytań)  95% CI [0.30, 1.40] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.35, 1.20] |
| Odgrywanie ról | 1.55 (20 tur, 10 pytań)  95% CI [0.75, 2.50] |
| Nauki ścisłe | 0.90 (20 tur, 10 pytań)  95% CI [0.35, 1.55] |
| Piśmiennictwo | 2.55 (20 tur, 10 pytań)  95% CI [1.60, 3.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.53 (78 tur, 40 pytań)  95% CI [0.32, 0.77] |
| bez referencji | 1.65 (81 tur, 41 pytań)  95% CI [1.26, 2.07] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.37
- **usefulness**: 0.13
- **polish**: 0.22

## Odsetek odpowiedzi w języku polskim

**84.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 134 | 84.3% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 10 | 6.3% |
| nierozstrzygnięte (pewność < 0.5) | 12 | 7.5% |

Wykryte inne języki — cmn_Hans: 1, scn_Latn: 1.

## Tury bez oceny

- invalid_json: 1
