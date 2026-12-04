# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T175839Z__poziomka_instruct_2026_09_30_1_ctx16k_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.48**  (160 tur, 80 pytań; 95% CI [1.16, 1.82])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.71 (80 tur, 80 pytań)  95% CI [1.26, 2.20] |
| Tura 2 | 1.25 (80 tur, 80 pytań)  95% CI [0.93, 1.62] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.25] |
| Humanistyka | 2.20 (20 tur, 10 pytań)  95% CI [1.30, 3.25] |
| Matematyka | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.85] |
| Wnioskowanie | 1.15 (20 tur, 10 pytań)  95% CI [0.45, 2.15] |
| Odgrywanie ról | 2.30 (20 tur, 10 pytań)  95% CI [1.40, 3.15] |
| Nauki ścisłe | 1.40 (20 tur, 10 pytań)  95% CI [0.90, 1.95] |
| Piśmiennictwo | 3.35 (20 tur, 10 pytań)  95% CI [2.60, 4.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.75 (79 tur, 40 pytań)  95% CI [0.46, 1.09] |
| bez referencji | 2.20 (81 tur, 41 pytań)  95% CI [1.72, 2.69] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.54
- **task_completion**: 0.47
- **usefulness**: 0.19
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

Brak.
