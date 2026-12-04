# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T203344Z__poziomka_instruct_2026_09_30_3__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.41**  (158 tur, 80 pytań; 95% CI [1.13, 1.72])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.73 (80 tur, 80 pytań)  95% CI [1.30, 2.17] |
| Tura 2 | 1.09 (78 tur, 78 pytań)  95% CI [0.82, 1.38] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.30] |
| Humanistyka | 1.80 (20 tur, 10 pytań)  95% CI [1.05, 2.65] |
| Matematyka | 1.79 (19 tur, 10 pytań)  95% CI [1.00, 3.00] |
| Wnioskowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.50, 1.20] |
| Odgrywanie ról | 2.16 (19 tur, 10 pytań)  95% CI [1.26, 3.16] |
| Nauki ścisłe | 1.35 (20 tur, 10 pytań)  95% CI [0.65, 2.10] |
| Piśmiennictwo | 2.40 (20 tur, 10 pytań)  95% CI [1.70, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.91 (78 tur, 40 pytań)  95% CI [0.59, 1.29] |
| bez referencji | 1.90 (80 tur, 41 pytań)  95% CI [1.49, 2.32] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.43
- **usefulness**: 0.13
- **polish**: 0.38

## Odsetek odpowiedzi w języku polskim

**91.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 91.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 2
