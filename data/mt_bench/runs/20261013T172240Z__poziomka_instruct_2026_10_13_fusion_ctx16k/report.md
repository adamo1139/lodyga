# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_13_fusion_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T172240Z__poziomka_instruct_2026_10_13_fusion_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.92**  (158 tur, 79 pytań; 95% CI [1.58, 2.28])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.29 (79 tur, 79 pytań)  95% CI [1.80, 2.81] |
| Tura 2 | 1.54 (79 tur, 79 pytań)  95% CI [1.18, 1.94] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.75] |
| Ekstrakcja | 1.10 (20 tur, 10 pytań)  95% CI [0.55, 1.70] |
| Humanistyka | 2.55 (20 tur, 10 pytań)  95% CI [1.75, 3.40] |
| Matematyka | 0.83 (18 tur, 9 pytań)  95% CI [0.39, 1.33] |
| Wnioskowanie | 1.20 (20 tur, 10 pytań)  95% CI [0.60, 1.80] |
| Odgrywanie ról | 3.05 (20 tur, 10 pytań)  95% CI [1.90, 4.25] |
| Nauki ścisłe | 2.60 (20 tur, 10 pytań)  95% CI [1.85, 3.35] |
| Piśmiennictwo | 3.50 (20 tur, 10 pytań)  95% CI [2.85, 4.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.91 (77 tur, 39 pytań)  95% CI [0.65, 1.18] |
| bez referencji | 2.88 (81 tur, 41 pytań)  95% CI [2.41, 3.34] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.56
- **task_completion**: 0.58
- **usefulness**: 0.27
- **polish**: 0.51

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 2
