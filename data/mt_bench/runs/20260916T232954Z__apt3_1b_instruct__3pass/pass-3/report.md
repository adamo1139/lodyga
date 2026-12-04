# Łodyga — wyniki (Łodyga 0.1)

- Model: apt3_1b_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T232954Z__apt3_1b_instruct__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.34**  (160 tur, 80 pytań; 95% CI [0.25, 0.44])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.42 (80 tur, 80 pytań)  95% CI [0.29, 0.57] |
| Tura 2 | 0.26 (80 tur, 80 pytań)  95% CI [0.15, 0.39] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Humanistyka | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.55] |
| Matematyka | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |
| Odgrywanie ról | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.90] |
| Nauki ścisłe | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Piśmiennictwo | 0.50 (20 tur, 10 pytań)  95% CI [0.30, 0.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.33 (79 tur, 40 pytań)  95% CI [0.20, 0.47] |
| bez referencji | 0.36 (81 tur, 41 pytań)  95% CI [0.23, 0.51] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.10
- **task_completion**: 0.04
- **usefulness**: 0.00
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — hun_Latn: 1, kas_Deva: 1.

## Tury bez oceny

Brak.
