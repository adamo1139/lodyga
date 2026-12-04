# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_sce_ctx16k_think_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T130917Z__poziomka_instruct_2026_10_07_sce_ctx16k_think_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.03**  (160 tur, 80 pytań; 95% CI [0.77, 1.32])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.41 (80 tur, 80 pytań)  95% CI [0.97, 1.91] |
| Tura 2 | 0.65 (80 tur, 80 pytań)  95% CI [0.40, 0.95] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.30, 1.80] |
| Humanistyka | 0.85 (20 tur, 10 pytań)  95% CI [0.25, 1.55] |
| Matematyka | 1.10 (20 tur, 10 pytań)  95% CI [0.05, 2.55] |
| Wnioskowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.85] |
| Odgrywanie ról | 1.70 (20 tur, 10 pytań)  95% CI [0.95, 2.45] |
| Nauki ścisłe | 1.10 (20 tur, 10 pytań)  95% CI [0.70, 1.55] |
| Piśmiennictwo | 1.90 (20 tur, 10 pytań)  95% CI [1.25, 2.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.65 (79 tur, 40 pytań)  95% CI [0.30, 1.05] |
| bez referencji | 1.41 (81 tur, 41 pytań)  95% CI [1.04, 1.78] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.33
- **usefulness**: 0.10
- **polish**: 0.22

## Odsetek odpowiedzi w języku polskim

**68.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 109 | 68.1% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 46 | 28.7% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — dzo_Tibt: 2.

## Tury bez oceny

Brak.
