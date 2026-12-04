# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_sce_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T110241Z__poziomka_instruct_2026_10_10_sce_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.09**  (160 tur, 80 pytań; 95% CI [1.72, 2.48])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.38 (80 tur, 80 pytań)  95% CI [1.86, 2.91] |
| Tura 2 | 1.80 (80 tur, 80 pytań)  95% CI [1.44, 2.20] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.80] |
| Ekstrakcja | 1.20 (20 tur, 10 pytań)  95% CI [0.75, 1.65] |
| Humanistyka | 2.70 (20 tur, 10 pytań)  95% CI [1.70, 3.75] |
| Matematyka | 1.60 (20 tur, 10 pytań)  95% CI [0.65, 2.85] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [1.00, 2.60] |
| Odgrywanie ról | 3.30 (20 tur, 10 pytań)  95% CI [2.10, 4.40] |
| Nauki ścisłe | 2.40 (20 tur, 10 pytań)  95% CI [1.55, 3.30] |
| Piśmiennictwo | 3.35 (20 tur, 10 pytań)  95% CI [2.40, 4.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.22 (79 tur, 40 pytań)  95% CI [0.82, 1.65] |
| bez referencji | 2.94 (81 tur, 41 pytań)  95% CI [2.43, 3.45] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.65
- **task_completion**: 0.58
- **usefulness**: 0.26
- **polish**: 0.60

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

## Tury bez oceny

Brak.
