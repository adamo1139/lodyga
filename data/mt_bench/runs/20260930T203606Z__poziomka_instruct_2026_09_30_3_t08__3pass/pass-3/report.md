# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T203606Z__poziomka_instruct_2026_09_30_3_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 155 · Tury bez oceny: 5

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.32**  (155 tur, 78 pytań; 95% CI [1.02, 1.64])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.65 (78 tur, 78 pytań)  95% CI [1.21, 2.14] |
| Tura 2 | 0.97 (77 tur, 77 pytań)  95% CI [0.69, 1.27] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.80] |
| Humanistyka | 1.70 (20 tur, 10 pytań)  95% CI [0.85, 2.70] |
| Matematyka | 1.13 (15 tur, 8 pytań)  95% CI [0.33, 2.36] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.55, 1.65] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [0.90, 2.65] |
| Nauki ścisłe | 1.70 (20 tur, 10 pytań)  95% CI [0.90, 2.55] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.40, 3.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.74 (74 tur, 38 pytań)  95% CI [0.45, 1.09] |
| bez referencji | 1.84 (81 tur, 41 pytań)  95% CI [1.39, 2.30] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.50
- **task_completion**: 0.38
- **usefulness**: 0.15
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**92.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 92.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.8% |

Wykryte inne języki — eng_Latn: 1.

## Tury bez oceny

- invalid_json: 5
