# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_della_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T120009Z__poziomka_instruct_2026_10_10_della_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.01**  (160 tur, 80 pytań; 95% CI [1.66, 2.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.55 (80 tur, 80 pytań)  95% CI [2.00, 3.09] |
| Tura 2 | 1.48 (80 tur, 80 pytań)  95% CI [1.18, 1.77] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.50] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.45, 1.25] |
| Humanistyka | 2.95 (20 tur, 10 pytań)  95% CI [2.40, 3.50] |
| Matematyka | 1.55 (20 tur, 10 pytań)  95% CI [0.60, 2.75] |
| Wnioskowanie | 1.85 (20 tur, 10 pytań)  95% CI [0.85, 3.15] |
| Odgrywanie ról | 2.95 (20 tur, 10 pytań)  95% CI [1.95, 3.90] |
| Nauki ścisłe | 2.35 (20 tur, 10 pytań)  95% CI [1.45, 3.25] |
| Piśmiennictwo | 3.30 (20 tur, 10 pytań)  95% CI [2.55, 3.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.20 (79 tur, 40 pytań)  95% CI [0.77, 1.70] |
| bez referencji | 2.80 (81 tur, 41 pytań)  95% CI [2.37, 3.24] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.64
- **task_completion**: 0.57
- **usefulness**: 0.26
- **polish**: 0.54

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
