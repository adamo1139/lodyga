# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_sce_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T124913Z__poziomka_instruct_2026_10_07_sce_ctx16k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.92**  (157 tur, 79 pytań; 95% CI [1.57, 2.29])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.23 (78 tur, 78 pytań)  95% CI [1.74, 2.74] |
| Tura 2 | 1.62 (79 tur, 79 pytań)  95% CI [1.25, 1.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.60, 1.45] |
| Humanistyka | 2.55 (20 tur, 10 pytań)  95% CI [1.90, 3.20] |
| Matematyka | 0.94 (18 tur, 9 pytań)  95% CI [0.56, 1.44] |
| Wnioskowanie | 1.45 (20 tur, 10 pytań)  95% CI [0.85, 2.10] |
| Odgrywanie ról | 3.47 (19 tur, 10 pytań)  95% CI [2.33, 4.65] |
| Nauki ścisłe | 2.65 (20 tur, 10 pytań)  95% CI [1.60, 3.70] |
| Piśmiennictwo | 3.00 (20 tur, 10 pytań)  95% CI [2.20, 3.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.96 (77 tur, 39 pytań)  95% CI [0.67, 1.27] |
| bez referencji | 2.85 (80 tur, 41 pytań)  95% CI [2.37, 3.35] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.58
- **task_completion**: 0.54
- **usefulness**: 0.25
- **polish**: 0.56

## Odsetek odpowiedzi w języku polskim

**97.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 97.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 3
