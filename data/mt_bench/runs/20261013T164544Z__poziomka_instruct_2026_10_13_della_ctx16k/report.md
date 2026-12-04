# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_13_della_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T164544Z__poziomka_instruct_2026_10_13_della_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.99**  (160 tur, 80 pytań; 95% CI [1.62, 2.36])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.23 (80 tur, 80 pytań)  95% CI [1.73, 2.75] |
| Tura 2 | 1.75 (80 tur, 80 pytań)  95% CI [1.39, 2.12] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.30, 1.15] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.70, 1.10] |
| Humanistyka | 2.85 (20 tur, 10 pytań)  95% CI [1.70, 4.10] |
| Matematyka | 1.95 (20 tur, 10 pytań)  95% CI [1.10, 3.00] |
| Wnioskowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.55, 1.70] |
| Odgrywanie ról | 3.60 (20 tur, 10 pytań)  95% CI [2.50, 4.70] |
| Nauki ścisłe | 2.05 (20 tur, 10 pytań)  95% CI [1.30, 2.95] |
| Piśmiennictwo | 2.75 (20 tur, 10 pytań)  95% CI [2.00, 3.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.19 (79 tur, 40 pytań)  95% CI [0.88, 1.56] |
| bez referencji | 2.77 (81 tur, 41 pytań)  95% CI [2.24, 3.30] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.61
- **task_completion**: 0.57
- **usefulness**: 0.23
- **polish**: 0.59

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

## Tury bez oceny

Brak.
