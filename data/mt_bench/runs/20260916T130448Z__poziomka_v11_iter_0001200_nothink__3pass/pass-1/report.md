# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001200_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T130448Z__poziomka_v11_iter_0001200_nothink__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.46**  (159 tur, 80 pytań; 95% CI [1.13, 1.82])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.65 (79 tur, 79 pytań)  95% CI [1.15, 2.19] |
| Tura 2 | 1.27 (80 tur, 80 pytań)  95% CI [0.94, 1.64] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.45 (20 tur, 10 pytań)  95% CI [0.20, 0.75] |
| Humanistyka | 2.30 (20 tur, 10 pytań)  95% CI [1.50, 3.20] |
| Matematyka | 2.00 (20 tur, 10 pytań)  95% CI [0.85, 3.45] |
| Wnioskowanie | 1.25 (20 tur, 10 pytań)  95% CI [0.35, 2.35] |
| Odgrywanie ról | 2.42 (19 tur, 10 pytań)  95% CI [1.44, 3.37] |
| Nauki ścisłe | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.30] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.80, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.90 (79 tur, 40 pytań)  95% CI [0.46, 1.43] |
| bez referencji | 2.01 (80 tur, 41 pytań)  95% CI [1.63, 2.41] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.45
- **usefulness**: 0.18
- **polish**: 0.30

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 90.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — lit_Latn: 1.

## Tury bez oceny

- invalid_json: 1
