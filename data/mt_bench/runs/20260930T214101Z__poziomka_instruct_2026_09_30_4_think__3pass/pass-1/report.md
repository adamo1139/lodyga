# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T214101Z__poziomka_instruct_2026_09_30_4_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.99**  (159 tur, 80 pytań; 95% CI [0.78, 1.21])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.28 (79 tur, 79 pytań)  95% CI [0.91, 1.67] |
| Tura 2 | 0.70 (80 tur, 80 pytań)  95% CI [0.47, 0.94] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.25] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.40, 1.10] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.65, 1.80] |
| Matematyka | 0.47 (19 tur, 10 pytań)  95% CI [0.21, 0.75] |
| Wnioskowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.10, 0.95] |
| Odgrywanie ról | 1.60 (20 tur, 10 pytań)  95% CI [0.95, 2.20] |
| Nauki ścisłe | 0.55 (20 tur, 10 pytań)  95% CI [0.30, 0.80] |
| Piśmiennictwo | 2.10 (20 tur, 10 pytań)  95% CI [1.45, 2.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.53 (78 tur, 40 pytań)  95% CI [0.34, 0.72] |
| bez referencji | 1.43 (81 tur, 41 pytań)  95% CI [1.10, 1.77] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.40
- **task_completion**: 0.30
- **usefulness**: 0.08
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**82.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 131 | 82.4% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 17 | 10.7% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

## Tury bez oceny

- invalid_json: 1
