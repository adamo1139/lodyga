# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001200_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T130448Z__poziomka_v11_iter_0001200_nothink__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.45**  (159 tur, 80 pytań; 95% CI [1.13, 1.77])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.75 (79 tur, 79 pytań)  95% CI [1.28, 2.24] |
| Tura 2 | 1.15 (80 tur, 80 pytań)  95% CI [0.85, 1.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.60, 1.30] |
| Humanistyka | 2.05 (20 tur, 10 pytań)  95% CI [1.70, 2.40] |
| Matematyka | 1.26 (19 tur, 10 pytań)  95% CI [0.35, 2.53] |
| Wnioskowanie | 1.35 (20 tur, 10 pytań)  95% CI [0.45, 2.55] |
| Odgrywanie ról | 2.05 (20 tur, 10 pytań)  95% CI [1.20, 2.90] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.15, 1.40] |
| Piśmiennictwo | 3.10 (20 tur, 10 pytań)  95% CI [2.50, 3.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.85 (78 tur, 40 pytań)  95% CI [0.46, 1.32] |
| bez referencji | 2.02 (81 tur, 41 pytań)  95% CI [1.64, 2.40] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.54
- **task_completion**: 0.44
- **usefulness**: 0.18
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**89.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 89.3% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — ara_Arab: 1, cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 1
