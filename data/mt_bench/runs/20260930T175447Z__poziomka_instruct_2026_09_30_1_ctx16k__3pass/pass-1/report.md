# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T175447Z__poziomka_instruct_2026_09_30_1_ctx16k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.36**  (160 tur, 80 pytań; 95% CI [1.06, 1.69])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.66 (80 tur, 80 pytań)  95% CI [1.23, 2.14] |
| Tura 2 | 1.05 (80 tur, 80 pytań)  95% CI [0.76, 1.36] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.65] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.50] |
| Humanistyka | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.20] |
| Matematyka | 1.20 (20 tur, 10 pytań)  95% CI [0.60, 1.95] |
| Wnioskowanie | 1.55 (20 tur, 10 pytań)  95% CI [0.75, 2.50] |
| Odgrywanie ról | 2.35 (20 tur, 10 pytań)  95% CI [1.05, 3.75] |
| Nauki ścisłe | 1.30 (20 tur, 10 pytań)  95% CI [0.85, 1.80] |
| Piśmiennictwo | 2.60 (20 tur, 10 pytań)  95% CI [1.85, 3.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.91 (79 tur, 40 pytań)  95% CI [0.59, 1.27] |
| bez referencji | 1.79 (81 tur, 41 pytań)  95% CI [1.32, 2.29] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.51
- **task_completion**: 0.39
- **usefulness**: 0.12
- **polish**: 0.34

## Odsetek odpowiedzi w języku polskim

**93.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 93.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

Brak.
