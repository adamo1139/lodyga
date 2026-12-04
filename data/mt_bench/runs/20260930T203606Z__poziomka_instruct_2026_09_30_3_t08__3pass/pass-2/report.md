# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T203606Z__poziomka_instruct_2026_09_30_3_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.30**  (159 tur, 80 pytań; 95% CI [1.03, 1.57])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.45 (80 tur, 80 pytań)  95% CI [1.07, 1.88] |
| Tura 2 | 1.14 (79 tur, 79 pytań)  95% CI [0.85, 1.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.55] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [1.05, 2.25] |
| Matematyka | 0.68 (19 tur, 10 pytań)  95% CI [0.33, 1.05] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.55, 1.30] |
| Odgrywanie ról | 2.40 (20 tur, 10 pytań)  95% CI [1.55, 3.25] |
| Nauki ścisłe | 0.95 (20 tur, 10 pytań)  95% CI [0.55, 1.35] |
| Piśmiennictwo | 2.60 (20 tur, 10 pytań)  95% CI [1.70, 3.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.67 (78 tur, 40 pytań)  95% CI [0.47, 0.88] |
| bez referencji | 1.90 (81 tur, 41 pytań)  95% CI [1.49, 2.33] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.49
- **task_completion**: 0.40
- **usefulness**: 0.11
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

## Tury bez oceny

- invalid_json: 1
