# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run21_jakosc50_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261025T153039Z__poziomka_run21_jakosc50_ctx16k_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.06**  (160 tur, 80 pytań; 95% CI [0.77, 1.38])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.26 (80 tur, 80 pytań)  95% CI [0.81, 1.79] |
| Tura 2 | 0.86 (80 tur, 80 pytań)  95% CI [0.57, 1.18] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [0.85, 2.45] |
| Matematyka | 0.90 (20 tur, 10 pytań)  95% CI [0.20, 1.95] |
| Wnioskowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.30] |
| Odgrywanie ról | 1.50 (20 tur, 10 pytań)  95% CI [0.60, 2.50] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.20] |
| Piśmiennictwo | 2.10 (20 tur, 10 pytań)  95% CI [1.05, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.68 (79 tur, 40 pytań)  95% CI [0.37, 1.08] |
| bez referencji | 1.43 (81 tur, 41 pytań)  95% CI [0.99, 1.91] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.36
- **task_completion**: 0.34
- **usefulness**: 0.12
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**58.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 93 | 58.1% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 58 | 36.2% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

Brak.
