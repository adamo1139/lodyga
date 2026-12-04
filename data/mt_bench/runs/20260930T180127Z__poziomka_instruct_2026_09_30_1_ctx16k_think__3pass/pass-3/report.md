# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T180127Z__poziomka_instruct_2026_09_30_1_ctx16k_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.16**  (160 tur, 80 pytań; 95% CI [0.88, 1.47])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.36 (80 tur, 80 pytań)  95% CI [0.96, 1.84] |
| Tura 2 | 0.95 (80 tur, 80 pytań)  95% CI [0.65, 1.27] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.85] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [1.10, 2.20] |
| Matematyka | 1.65 (20 tur, 10 pytań)  95% CI [0.55, 3.00] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.40] |
| Odgrywanie ról | 1.95 (20 tur, 10 pytań)  95% CI [0.85, 3.15] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Piśmiennictwo | 1.90 (20 tur, 10 pytań)  95% CI [1.20, 2.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.72 (79 tur, 40 pytań)  95% CI [0.37, 1.16] |
| bez referencji | 1.58 (81 tur, 41 pytań)  95% CI [1.19, 2.01] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.42
- **task_completion**: 0.38
- **usefulness**: 0.12
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**85.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 136 | 85.0% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 16 | 10.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

Brak.
