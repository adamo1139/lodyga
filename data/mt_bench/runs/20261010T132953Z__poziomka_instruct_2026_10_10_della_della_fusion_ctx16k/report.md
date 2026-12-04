# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_della_della_fusion_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T132953Z__poziomka_instruct_2026_10_10_della_della_fusion_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.99**  (160 tur, 80 pytań; 95% CI [1.59, 2.41])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.38 (80 tur, 80 pytań)  95% CI [1.80, 2.96] |
| Tura 2 | 1.60 (80 tur, 80 pytań)  95% CI [1.23, 2.00] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.70] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.50, 1.30] |
| Humanistyka | 3.05 (20 tur, 10 pytań)  95% CI [1.80, 4.35] |
| Matematyka | 1.20 (20 tur, 10 pytań)  95% CI [0.35, 2.40] |
| Wnioskowanie | 2.05 (20 tur, 10 pytań)  95% CI [1.10, 3.15] |
| Odgrywanie ról | 3.05 (20 tur, 10 pytań)  95% CI [1.90, 4.20] |
| Nauki ścisłe | 2.25 (20 tur, 10 pytań)  95% CI [1.35, 3.20] |
| Piśmiennictwo | 3.00 (20 tur, 10 pytań)  95% CI [2.10, 3.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.11 (79 tur, 40 pytań)  95% CI [0.70, 1.59] |
| bez referencji | 2.84 (81 tur, 41 pytań)  95% CI [2.32, 3.39] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.64
- **task_completion**: 0.57
- **usefulness**: 0.25
- **polish**: 0.53

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 95.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

Brak.
