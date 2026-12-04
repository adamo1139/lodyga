# Łodyga — wyniki (Łodyga 0.1)

- Model: qwen3.8_flash · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261008T135828Z__qwen3.8_flash/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**6.79**  (160 tur, 80 pytań; 95% CI [6.17, 7.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.25 (80 tur, 80 pytań)  95% CI [6.39, 8.07] |
| Tura 2 | 6.33 (80 tur, 80 pytań)  95% CI [5.42, 7.22] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.05 (20 tur, 10 pytań)  95% CI [6.70, 9.20] |
| Ekstrakcja | 6.35 (20 tur, 10 pytań)  95% CI [4.30, 8.30] |
| Humanistyka | 5.90 (20 tur, 10 pytań)  95% CI [4.45, 7.35] |
| Matematyka | 8.90 (20 tur, 10 pytań)  95% CI [7.50, 10.00] |
| Wnioskowanie | 4.65 (20 tur, 10 pytań)  95% CI [2.70, 6.60] |
| Odgrywanie ról | 7.25 (20 tur, 10 pytań)  95% CI [5.85, 8.55] |
| Nauki ścisłe | 6.75 (20 tur, 10 pytań)  95% CI [5.20, 8.35] |
| Piśmiennictwo | 6.45 (20 tur, 10 pytań)  95% CI [5.35, 7.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.95 (79 tur, 40 pytań)  95% CI [5.92, 7.94] |
| bez referencji | 6.63 (81 tur, 41 pytań)  95% CI [5.91, 7.33] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.59
- **task_completion**: 2.11
- **usefulness**: 1.38
- **polish**: 0.71

## Odsetek odpowiedzi w języku polskim

**68.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 110 | 68.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 35 | 21.9% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

Brak.
