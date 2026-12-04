# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_ctx8k_think_t10_minp025 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T151240Z__poziomka_instruct_2026_10_10_fusion_ctx8k_think_t10_minp025__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.00**  (159 tur, 80 pytań; 95% CI [0.75, 1.28])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.16 (79 tur, 79 pytań)  95% CI [0.78, 1.59] |
| Tura 2 | 0.84 (80 tur, 80 pytań)  95% CI [0.54, 1.16] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 1.10] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.65] |
| Humanistyka | 1.45 (20 tur, 10 pytań)  95% CI [0.60, 2.45] |
| Matematyka | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.65] |
| Wnioskowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.30, 1.00] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [0.90, 2.70] |
| Nauki ścisłe | 1.26 (19 tur, 10 pytań)  95% CI [0.55, 2.10] |
| Piśmiennictwo | 1.75 (20 tur, 10 pytań)  95% CI [1.05, 2.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.46 (78 tur, 40 pytań)  95% CI [0.27, 0.69] |
| bez referencji | 1.52 (81 tur, 41 pytań)  95% CI [1.12, 1.95] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.33
- **task_completion**: 0.27
- **usefulness**: 0.11
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**69.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 110 | 69.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 41 | 25.8% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
