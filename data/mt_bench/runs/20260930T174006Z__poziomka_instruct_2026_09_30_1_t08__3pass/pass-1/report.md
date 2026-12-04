# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T174006Z__poziomka_instruct_2026_09_30_1_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.52**  (159 tur, 80 pytań; 95% CI [1.20, 1.84])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.57 (80 tur, 80 pytań)  95% CI [1.23, 1.95] |
| Tura 2 | 1.46 (79 tur, 79 pytań)  95% CI [1.05, 1.89] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.05, 0.35] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.35, 1.40] |
| Humanistyka | 2.75 (20 tur, 10 pytań)  95% CI [1.65, 3.80] |
| Matematyka | 0.80 (20 tur, 10 pytań)  95% CI [0.15, 1.60] |
| Wnioskowanie | 1.95 (20 tur, 10 pytań)  95% CI [1.20, 2.90] |
| Odgrywanie ról | 2.11 (19 tur, 10 pytań)  95% CI [1.33, 2.95] |
| Nauki ścisłe | 1.05 (20 tur, 10 pytań)  95% CI [0.50, 1.65] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.85, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.96 (79 tur, 40 pytań)  95% CI [0.62, 1.36] |
| bez referencji | 2.06 (80 tur, 41 pytań)  95% CI [1.62, 2.51] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.47
- **usefulness**: 0.16
- **polish**: 0.35

## Odsetek odpowiedzi w języku polskim

**96.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 1
