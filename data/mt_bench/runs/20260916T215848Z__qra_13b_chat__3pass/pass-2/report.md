# Łodyga — wyniki (Łodyga 0.1)

- Model: qra_13b_chat · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T215848Z__qra_13b_chat__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**3.12**  (160 tur, 80 pytań; 95% CI [2.68, 3.59])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 3.65 (80 tur, 80 pytań)  95% CI [3.05, 4.26] |
| Tura 2 | 2.59 (80 tur, 80 pytań)  95% CI [2.12, 3.06] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.70, 3.30] |
| Ekstrakcja | 2.75 (20 tur, 10 pytań)  95% CI [1.45, 4.25] |
| Humanistyka | 4.20 (20 tur, 10 pytań)  95% CI [3.40, 5.00] |
| Matematyka | 1.90 (20 tur, 10 pytań)  95% CI [1.15, 2.85] |
| Wnioskowanie | 3.20 (20 tur, 10 pytań)  95% CI [1.90, 4.65] |
| Odgrywanie ról | 4.00 (20 tur, 10 pytań)  95% CI [2.55, 5.25] |
| Nauki ścisłe | 3.25 (20 tur, 10 pytań)  95% CI [2.20, 4.30] |
| Piśmiennictwo | 3.90 (20 tur, 10 pytań)  95% CI [3.20, 4.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 2.00 (79 tur, 40 pytań)  95% CI [1.48, 2.59] |
| bez referencji | 4.21 (81 tur, 41 pytań)  95% CI [3.67, 4.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.07
- **task_completion**: 0.94
- **usefulness**: 0.47
- **polish**: 0.63

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

Brak.
