# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T180556Z__polanka_3.7b_nothink__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.97**  (160 tur, 80 pytań; 95% CI [0.74, 1.22])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.20 (80 tur, 80 pytań)  95% CI [0.82, 1.61] |
| Tura 2 | 0.74 (80 tur, 80 pytań)  95% CI [0.50, 1.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.00, 1.00] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.30, 0.80] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.50, 2.25] |
| Matematyka | 1.30 (20 tur, 10 pytań)  95% CI [0.65, 2.30] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.70, 1.40] |
| Odgrywanie ról | 1.45 (20 tur, 10 pytań)  95% CI [0.60, 2.35] |
| Nauki ścisłe | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.55] |
| Piśmiennictwo | 1.35 (20 tur, 10 pytań)  95% CI [0.80, 1.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.75 (79 tur, 40 pytań)  95% CI [0.47, 1.09] |
| bez referencji | 1.19 (81 tur, 41 pytań)  95% CI [0.84, 1.56] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.31
- **task_completion**: 0.26
- **usefulness**: 0.09
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**85.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 137 | 85.6% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 6 | 3.8% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

Wykryte inne języki — eng_Latn: 4.

## Tury bez oceny

Brak.
