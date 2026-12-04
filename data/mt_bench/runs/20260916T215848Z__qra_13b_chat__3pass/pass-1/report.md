# Łodyga — wyniki (Łodyga 0.1)

- Model: qra_13b_chat · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T215848Z__qra_13b_chat__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**3.40**  (160 tur, 80 pytań; 95% CI [2.95, 3.86])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 3.54 (80 tur, 80 pytań)  95% CI [2.95, 4.14] |
| Tura 2 | 3.26 (80 tur, 80 pytań)  95% CI [2.75, 3.80] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.85, 2.75] |
| Ekstrakcja | 3.50 (20 tur, 10 pytań)  95% CI [2.15, 4.85] |
| Humanistyka | 3.95 (20 tur, 10 pytań)  95% CI [2.55, 5.35] |
| Matematyka | 2.10 (20 tur, 10 pytań)  95% CI [1.60, 2.60] |
| Wnioskowanie | 4.45 (20 tur, 10 pytań)  95% CI [3.05, 6.00] |
| Odgrywanie ról | 3.80 (20 tur, 10 pytań)  95% CI [2.60, 5.00] |
| Nauki ścisłe | 3.80 (20 tur, 10 pytań)  95% CI [2.70, 4.80] |
| Piśmiennictwo | 3.85 (20 tur, 10 pytań)  95% CI [3.05, 4.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 2.62 (79 tur, 40 pytań)  95% CI [2.03, 3.28] |
| bez referencji | 4.16 (81 tur, 41 pytań)  95% CI [3.60, 4.69] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.14
- **task_completion**: 1.07
- **usefulness**: 0.53
- **polish**: 0.66

## Odsetek odpowiedzi w języku polskim

**86.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 139 | 86.9% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 8 | 5.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — cmn_Hant: 2.

## Tury bez oceny

Brak.
