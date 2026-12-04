# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run10_v4_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T103056Z__poziomka_run10_v4_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.05**  (160 tur, 80 pytań; 95% CI [1.66, 2.46])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.48 (80 tur, 80 pytań)  95% CI [1.89, 3.08] |
| Tura 2 | 1.62 (80 tur, 80 pytań)  95% CI [1.25, 2.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.10, 1.40] |
| Ekstrakcja | 1.15 (20 tur, 10 pytań)  95% CI [0.60, 1.90] |
| Humanistyka | 2.35 (20 tur, 10 pytań)  95% CI [1.50, 3.15] |
| Matematyka | 1.90 (20 tur, 10 pytań)  95% CI [0.75, 3.30] |
| Wnioskowanie | 2.00 (20 tur, 10 pytań)  95% CI [0.90, 3.25] |
| Odgrywanie ról | 3.30 (20 tur, 10 pytań)  95% CI [2.05, 4.45] |
| Nauki ścisłe | 1.85 (20 tur, 10 pytań)  95% CI [1.05, 2.70] |
| Piśmiennictwo | 3.25 (20 tur, 10 pytań)  95% CI [2.30, 4.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.24 (79 tur, 40 pytań)  95% CI [0.75, 1.80] |
| bez referencji | 2.84 (81 tur, 41 pytań)  95% CI [2.35, 3.32] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.66
- **task_completion**: 0.55
- **usefulness**: 0.27
- **polish**: 0.57

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

## Tury bez oceny

Brak.
