# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T204037Z__poziomka_instruct_2026_09_30_3_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.03**  (158 tur, 79 pytań; 95% CI [0.78, 1.33])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.29 (79 tur, 79 pytań)  95% CI [0.92, 1.68] |
| Tura 2 | 0.77 (79 tur, 79 pytań)  95% CI [0.52, 1.06] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 0.95] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.35, 2.05] |
| Matematyka | 1.06 (18 tur, 9 pytań)  95% CI [0.44, 1.78] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.35] |
| Odgrywanie ról | 1.85 (20 tur, 10 pytań)  95% CI [0.95, 3.10] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.00] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.45, 3.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.68 (77 tur, 39 pytań)  95% CI [0.44, 0.95] |
| bez referencji | 1.37 (81 tur, 41 pytań)  95% CI [0.95, 1.85] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.39
- **task_completion**: 0.30
- **usefulness**: 0.10
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**88.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 140 | 88.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.7% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 2
