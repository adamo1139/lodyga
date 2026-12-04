# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T175447Z__poziomka_instruct_2026_09_30_1_ctx16k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.36**  (160 tur, 80 pytań; 95% CI [1.08, 1.66])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.64 (80 tur, 80 pytań)  95% CI [1.23, 2.08] |
| Tura 2 | 1.07 (80 tur, 80 pytań)  95% CI [0.79, 1.40] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.00, 1.15] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.10] |
| Humanistyka | 1.90 (20 tur, 10 pytań)  95% CI [1.25, 2.50] |
| Matematyka | 1.10 (20 tur, 10 pytań)  95% CI [0.55, 1.80] |
| Wnioskowanie | 1.20 (20 tur, 10 pytań)  95% CI [0.60, 1.80] |
| Odgrywanie ról | 2.40 (20 tur, 10 pytań)  95% CI [1.30, 3.55] |
| Nauki ścisłe | 1.30 (20 tur, 10 pytań)  95% CI [0.65, 2.00] |
| Piśmiennictwo | 1.80 (20 tur, 10 pytań)  95% CI [1.05, 2.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (79 tur, 40 pytań)  95% CI [0.58, 1.19] |
| bez referencji | 1.83 (81 tur, 41 pytań)  95% CI [1.40, 2.27] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.44
- **usefulness**: 0.11
- **polish**: 0.33

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

Brak.
