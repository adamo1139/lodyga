# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T213856Z__poziomka_instruct_2026_09_30_4_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.58**  (158 tur, 79 pytań; 95% CI [1.27, 1.92])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.77 (79 tur, 79 pytań)  95% CI [1.32, 2.28] |
| Tura 2 | 1.39 (79 tur, 79 pytań)  95% CI [1.08, 1.73] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.50] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.30, 1.20] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.60, 3.35] |
| Matematyka | 0.56 (18 tur, 9 pytań)  95% CI [0.22, 0.89] |
| Wnioskowanie | 1.60 (20 tur, 10 pytań)  95% CI [0.80, 2.60] |
| Odgrywanie ról | 2.55 (20 tur, 10 pytań)  95% CI [1.50, 3.60] |
| Nauki ścisłe | 1.70 (20 tur, 10 pytań)  95% CI [1.15, 2.20] |
| Piśmiennictwo | 2.70 (20 tur, 10 pytań)  95% CI [1.80, 3.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (77 tur, 39 pytań)  95% CI [0.58, 1.21] |
| bez referencji | 2.26 (81 tur, 41 pytań)  95% CI [1.79, 2.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.46
- **usefulness**: 0.19
- **polish**: 0.41

## Odsetek odpowiedzi w języku polskim

**91.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 91.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

- invalid_json: 2
