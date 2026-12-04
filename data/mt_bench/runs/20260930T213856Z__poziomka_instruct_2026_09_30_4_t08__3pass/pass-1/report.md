# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T213856Z__poziomka_instruct_2026_09_30_4_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.44**  (159 tur, 80 pytań; 95% CI [1.16, 1.74])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.75 (79 tur, 79 pytań)  95% CI [1.35, 2.16] |
| Tura 2 | 1.14 (80 tur, 80 pytań)  95% CI [0.79, 1.52] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.05] |
| Humanistyka | 2.30 (20 tur, 10 pytań)  95% CI [1.70, 3.00] |
| Matematyka | 1.47 (19 tur, 10 pytań)  95% CI [0.53, 2.70] |
| Wnioskowanie | 1.45 (20 tur, 10 pytań)  95% CI [0.80, 2.30] |
| Odgrywanie ról | 2.20 (20 tur, 10 pytań)  95% CI [1.30, 3.05] |
| Nauki ścisłe | 1.05 (20 tur, 10 pytań)  95% CI [0.80, 1.30] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.70, 2.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.97 (78 tur, 40 pytań)  95% CI [0.62, 1.40] |
| bez referencji | 1.89 (81 tur, 41 pytań)  95% CI [1.53, 2.26] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.48
- **task_completion**: 0.45
- **usefulness**: 0.15
- **polish**: 0.36

## Odsetek odpowiedzi w języku polskim

**91.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

## Tury bez oceny

- invalid_json: 1
