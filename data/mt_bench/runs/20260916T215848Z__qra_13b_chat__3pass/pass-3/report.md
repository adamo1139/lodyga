# Łodyga — wyniki (Łodyga 0.1)

- Model: qra_13b_chat · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T215848Z__qra_13b_chat__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**3.38**  (160 tur, 80 pytań; 95% CI [2.94, 3.81])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 3.59 (80 tur, 80 pytań)  95% CI [3.01, 4.17] |
| Tura 2 | 3.16 (80 tur, 80 pytań)  95% CI [2.62, 3.71] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.65, 1.75] |
| Ekstrakcja | 3.70 (20 tur, 10 pytań)  95% CI [2.30, 5.15] |
| Humanistyka | 4.20 (20 tur, 10 pytań)  95% CI [3.20, 5.30] |
| Matematyka | 2.15 (20 tur, 10 pytań)  95% CI [1.35, 3.05] |
| Wnioskowanie | 3.95 (20 tur, 10 pytań)  95% CI [2.80, 5.10] |
| Odgrywanie ról | 4.30 (20 tur, 10 pytań)  95% CI [2.90, 5.45] |
| Nauki ścisłe | 3.65 (20 tur, 10 pytań)  95% CI [2.60, 4.60] |
| Piśmiennictwo | 3.95 (20 tur, 10 pytań)  95% CI [3.15, 4.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 2.43 (79 tur, 40 pytań)  95% CI [1.84, 3.05] |
| bez referencji | 4.30 (81 tur, 41 pytań)  95% CI [3.77, 4.82] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.17
- **task_completion**: 1.02
- **usefulness**: 0.53
- **polish**: 0.66

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 90.6% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, hin_Deva: 1, slv_Latn: 1.

## Tury bez oceny

Brak.
