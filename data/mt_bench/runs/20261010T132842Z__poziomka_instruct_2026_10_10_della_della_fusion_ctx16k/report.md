# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_della_della_fusion_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T132842Z__poziomka_instruct_2026_10_10_della_della_fusion_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.04**  (160 tur, 80 pytań; 95% CI [1.64, 2.46])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.30 (80 tur, 80 pytań)  95% CI [1.76, 2.86] |
| Tura 2 | 1.77 (80 tur, 80 pytań)  95% CI [1.36, 2.23] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.50] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.50] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [2.20, 3.45] |
| Matematyka | 1.60 (20 tur, 10 pytań)  95% CI [0.35, 3.20] |
| Wnioskowanie | 2.15 (20 tur, 10 pytań)  95% CI [1.20, 3.10] |
| Odgrywanie ról | 3.15 (20 tur, 10 pytań)  95% CI [1.70, 4.55] |
| Nauki ścisłe | 2.45 (20 tur, 10 pytań)  95% CI [1.55, 3.50] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [2.25, 3.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.29 (79 tur, 40 pytań)  95% CI [0.81, 1.82] |
| bez referencji | 2.77 (81 tur, 41 pytań)  95% CI [2.22, 3.31] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.60
- **usefulness**: 0.30
- **polish**: 0.51

## Odsetek odpowiedzi w języku polskim

**96.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 155 | 96.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.2% |

## Tury bez oceny

Brak.
