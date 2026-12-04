# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_ctx8k_think_t10_minp025 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T151240Z__poziomka_instruct_2026_10_10_fusion_ctx8k_think_t10_minp025__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.14**  (159 tur, 80 pytań; 95% CI [0.85, 1.46])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.59 (79 tur, 79 pytań)  95% CI [1.10, 2.13] |
| Tura 2 | 0.69 (80 tur, 80 pytań)  95% CI [0.45, 0.95] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.00, 2.00] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.25, 1.55] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.25, 2.05] |
| Matematyka | 0.89 (19 tur, 10 pytań)  95% CI [0.00, 2.15] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.40] |
| Odgrywanie ról | 1.35 (20 tur, 10 pytań)  95% CI [0.75, 2.10] |
| Nauki ścisłe | 1.35 (20 tur, 10 pytań)  95% CI [0.75, 2.05] |
| Piśmiennictwo | 2.10 (20 tur, 10 pytań)  95% CI [1.30, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.74 (78 tur, 40 pytań)  95% CI [0.37, 1.20] |
| bez referencji | 1.52 (81 tur, 41 pytań)  95% CI [1.12, 1.95] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.40
- **task_completion**: 0.35
- **usefulness**: 0.11
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**76.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 122 | 76.7% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 31 | 19.5% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — cmn_Hant: 1, nld_Latn: 1, vec_Latn: 1.

## Tury bez oceny

- invalid_json: 1
