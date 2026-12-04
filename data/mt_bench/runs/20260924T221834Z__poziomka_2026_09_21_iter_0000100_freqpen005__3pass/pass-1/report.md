# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000100_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T221834Z__poziomka_2026_09_21_iter_0000100_freqpen005__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.75**  (157 tur, 80 pytań; 95% CI [0.55, 0.97])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.96 (78 tur, 78 pytań)  95% CI [0.62, 1.37] |
| Tura 2 | 0.54 (79 tur, 79 pytań)  95% CI [0.37, 0.73] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.00, 1.60] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.05] |
| Humanistyka | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Matematyka | 0.35 (17 tur, 10 pytań)  95% CI [0.11, 0.65] |
| Wnioskowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 0.95] |
| Odgrywanie ról | 1.05 (20 tur, 10 pytań)  95% CI [0.40, 1.80] |
| Nauki ścisłe | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.30] |
| Piśmiennictwo | 1.25 (20 tur, 10 pytań)  95% CI [0.70, 2.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.54 (76 tur, 40 pytań)  95% CI [0.30, 0.86] |
| bez referencji | 0.95 (81 tur, 41 pytań)  95% CI [0.67, 1.27] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.28
- **task_completion**: 0.23
- **usefulness**: 0.04
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**80.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 127 | 80.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 10 | 6.4% |
| pusta odpowiedź (model nic nie wygenerował) | 16 | 10.2% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 3
