# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223453Z__poziomka_instruct_2026_09_30_5_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.65**  (157 tur, 80 pytań; 95% CI [1.31, 1.99])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.86 (80 tur, 80 pytań)  95% CI [1.39, 2.36] |
| Tura 2 | 1.43 (77 tur, 77 pytań)  95% CI [1.08, 1.79] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 1.00] |
| Humanistyka | 2.25 (20 tur, 10 pytań)  95% CI [1.35, 3.20] |
| Matematyka | 1.44 (18 tur, 10 pytań)  95% CI [0.44, 2.63] |
| Wnioskowanie | 1.80 (20 tur, 10 pytań)  95% CI [0.85, 2.90] |
| Odgrywanie ról | 2.16 (19 tur, 10 pytań)  95% CI [1.41, 2.89] |
| Nauki ścisłe | 2.05 (20 tur, 10 pytań)  95% CI [1.20, 3.05] |
| Piśmiennictwo | 2.70 (20 tur, 10 pytań)  95% CI [1.95, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.05 (77 tur, 40 pytań)  95% CI [0.63, 1.52] |
| bez referencji | 2.23 (80 tur, 41 pytań)  95% CI [1.79, 2.67] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.60
- **task_completion**: 0.51
- **usefulness**: 0.20
- **polish**: 0.34

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 94.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — lat_Latn: 1.

## Tury bez oceny

- invalid_json: 3
