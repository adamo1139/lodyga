# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T203606Z__poziomka_instruct_2026_09_30_3_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.28**  (160 tur, 80 pytań; 95% CI [1.01, 1.57])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.29 (80 tur, 80 pytań)  95% CI [0.93, 1.68] |
| Tura 2 | 1.27 (80 tur, 80 pytań)  95% CI [0.93, 1.66] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.90] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.05] |
| Humanistyka | 1.60 (20 tur, 10 pytań)  95% CI [0.95, 2.30] |
| Matematyka | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 0.90] |
| Wnioskowanie | 1.25 (20 tur, 10 pytań)  95% CI [0.50, 2.20] |
| Odgrywanie ról | 2.10 (20 tur, 10 pytań)  95% CI [1.05, 3.25] |
| Nauki ścisłe | 1.50 (20 tur, 10 pytań)  95% CI [0.95, 2.10] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.55, 2.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.67 (79 tur, 40 pytań)  95% CI [0.41, 1.00] |
| bez referencji | 1.88 (81 tur, 41 pytań)  95% CI [1.50, 2.27] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.48
- **task_completion**: 0.39
- **usefulness**: 0.17
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

Brak.
