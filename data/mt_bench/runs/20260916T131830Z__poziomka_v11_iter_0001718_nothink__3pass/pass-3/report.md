# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001718_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T131830Z__poziomka_v11_iter_0001718_nothink__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.31**  (159 tur, 80 pytań; 95% CI [1.02, 1.61])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.49 (80 tur, 80 pytań)  95% CI [1.09, 1.91] |
| Tura 2 | 1.13 (79 tur, 79 pytań)  95% CI [0.81, 1.48] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.30, 0.85] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.55, 3.45] |
| Matematyka | 0.75 (20 tur, 10 pytań)  95% CI [0.20, 1.45] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.75] |
| Odgrywanie ról | 2.21 (19 tur, 10 pytań)  95% CI [1.18, 3.25] |
| Nauki ścisłe | 1.25 (20 tur, 10 pytań)  95% CI [0.65, 1.90] |
| Piśmiennictwo | 2.15 (20 tur, 10 pytań)  95% CI [1.65, 2.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.61 (79 tur, 40 pytań)  95% CI [0.36, 0.90] |
| bez referencji | 2.00 (80 tur, 41 pytań)  95% CI [1.58, 2.44] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.44
- **usefulness**: 0.15
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.7% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — cmn_Hans: 1, slv_Latn: 1.

## Tury bez oceny

- invalid_json: 1
