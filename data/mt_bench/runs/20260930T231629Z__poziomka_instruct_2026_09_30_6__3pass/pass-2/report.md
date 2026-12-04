# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T231629Z__poziomka_instruct_2026_09_30_6__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.44**  (160 tur, 80 pytań; 95% CI [1.17, 1.73])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.60 (80 tur, 80 pytań)  95% CI [1.24, 2.01] |
| Tura 2 | 1.29 (80 tur, 80 pytań)  95% CI [0.93, 1.70] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.20, 0.70] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.60, 1.40] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.70, 1.85] |
| Matematyka | 1.20 (20 tur, 10 pytań)  95% CI [0.75, 1.65] |
| Wnioskowanie | 1.80 (20 tur, 10 pytań)  95% CI [0.65, 3.10] |
| Odgrywanie ról | 2.30 (20 tur, 10 pytań)  95% CI [1.35, 3.30] |
| Nauki ścisłe | 1.60 (20 tur, 10 pytań)  95% CI [0.95, 2.30] |
| Piśmiennictwo | 1.95 (20 tur, 10 pytań)  95% CI [1.40, 2.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.20 (79 tur, 40 pytań)  95% CI [0.82, 1.64] |
| bez referencji | 1.68 (81 tur, 41 pytań)  95% CI [1.32, 2.05] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.49
- **task_completion**: 0.40
- **usefulness**: 0.09
- **polish**: 0.46

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

Brak.
