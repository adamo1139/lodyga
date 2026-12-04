# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T231629Z__poziomka_instruct_2026_09_30_6__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.57**  (158 tur, 79 pytań; 95% CI [1.27, 1.87])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.68 (79 tur, 79 pytań)  95% CI [1.29, 2.11] |
| Tura 2 | 1.46 (79 tur, 79 pytań)  95% CI [1.06, 1.90] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.25, 2.00] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.60, 1.40] |
| Humanistyka | 1.90 (20 tur, 10 pytań)  95% CI [1.20, 2.60] |
| Matematyka | 0.89 (18 tur, 9 pytań)  95% CI [0.39, 1.44] |
| Wnioskowanie | 1.35 (20 tur, 10 pytań)  95% CI [0.60, 2.40] |
| Odgrywanie ról | 2.55 (20 tur, 10 pytań)  95% CI [1.55, 3.50] |
| Nauki ścisłe | 1.60 (20 tur, 10 pytań)  95% CI [0.90, 2.35] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.45, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.04 (77 tur, 39 pytań)  95% CI [0.69, 1.45] |
| bez referencji | 2.07 (81 tur, 41 pytań)  95% CI [1.68, 2.50] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.54
- **task_completion**: 0.44
- **usefulness**: 0.17
- **polish**: 0.42

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 2
