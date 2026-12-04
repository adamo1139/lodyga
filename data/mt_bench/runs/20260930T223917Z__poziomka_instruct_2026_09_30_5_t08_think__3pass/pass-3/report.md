# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223917Z__poziomka_instruct_2026_09_30_5_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.16**  (159 tur, 80 pytań; 95% CI [0.86, 1.49])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.48 (80 tur, 80 pytań)  95% CI [1.04, 1.95] |
| Tura 2 | 0.85 (79 tur, 79 pytań)  95% CI [0.57, 1.16] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.00] |
| Humanistyka | 1.40 (20 tur, 10 pytań)  95% CI [0.80, 2.05] |
| Matematyka | 0.68 (19 tur, 10 pytań)  95% CI [0.22, 1.16] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.40, 2.05] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [0.70, 3.10] |
| Nauki ścisłe | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.30] |
| Piśmiennictwo | 3.00 (20 tur, 10 pytań)  95% CI [2.05, 3.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.53 (78 tur, 40 pytań)  95% CI [0.28, 0.85] |
| bez referencji | 1.78 (81 tur, 41 pytań)  95% CI [1.30, 2.28] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.37
- **usefulness**: 0.14
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 91.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 6 | 3.8% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 1
