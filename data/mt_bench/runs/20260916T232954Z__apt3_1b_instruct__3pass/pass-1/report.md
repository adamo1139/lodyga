# Łodyga — wyniki (Łodyga 0.1)

- Model: apt3_1b_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T232954Z__apt3_1b_instruct__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.44**  (160 tur, 80 pytań; 95% CI [0.33, 0.56])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.62 (80 tur, 80 pytań)  95% CI [0.45, 0.81] |
| Tura 2 | 0.25 (80 tur, 80 pytań)  95% CI [0.16, 0.35] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.05, 0.35] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.20, 0.65] |
| Humanistyka | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.75] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.40, 0.90] |
| Wnioskowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.05, 0.70] |
| Odgrywanie ról | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.00] |
| Nauki ścisłe | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Piśmiennictwo | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.33 (79 tur, 40 pytań)  95% CI [0.20, 0.47] |
| bez referencji | 0.54 (81 tur, 41 pytań)  95% CI [0.38, 0.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.11
- **task_completion**: 0.05
- **usefulness**: 0.01
- **polish**: 0.26

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.1% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — slk_Latn: 1, slv_Latn: 1.

## Tury bez oceny

Brak.
