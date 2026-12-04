# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_0909_iter_0000400_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T144459Z__poziomka_0909_iter_0000400_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.61**  (160 tur, 80 pytań; 95% CI [0.42, 0.81])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.64 (80 tur, 80 pytań)  95% CI [0.41, 0.88] |
| Tura 2 | 0.57 (80 tur, 80 pytań)  95% CI [0.34, 0.89] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.85] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.60, 1.75] |
| Matematyka | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.30, 1.90] |
| Odgrywanie ról | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.00] |
| Nauki ścisłe | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Piśmiennictwo | 1.35 (20 tur, 10 pytań)  95% CI [0.80, 1.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.33 (79 tur, 40 pytań)  95% CI [0.13, 0.64] |
| bez referencji | 0.88 (81 tur, 41 pytań)  95% CI [0.62, 1.15] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.26
- **task_completion**: 0.19
- **usefulness**: 0.05
- **polish**: 0.11

## Odsetek odpowiedzi w języku polskim

**80.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 129 | 80.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 18 | 11.2% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

Brak.
