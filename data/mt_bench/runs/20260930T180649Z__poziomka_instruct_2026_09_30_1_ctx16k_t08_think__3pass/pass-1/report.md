# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T180649Z__poziomka_instruct_2026_09_30_1_ctx16k_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.14**  (158 tur, 80 pytań; 95% CI [0.85, 1.44])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.56 (79 tur, 79 pytań)  95% CI [1.09, 2.08] |
| Tura 2 | 0.72 (79 tur, 79 pytań)  95% CI [0.48, 0.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.50] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.00] |
| Humanistyka | 1.75 (20 tur, 10 pytań)  95% CI [1.10, 2.35] |
| Matematyka | 1.17 (18 tur, 10 pytań)  95% CI [0.39, 2.21] |
| Wnioskowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.25, 0.75] |
| Odgrywanie ról | 1.60 (20 tur, 10 pytań)  95% CI [0.70, 2.60] |
| Nauki ścisłe | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 0.95] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.60, 3.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.61 (77 tur, 40 pytań)  95% CI [0.29, 1.00] |
| bez referencji | 1.64 (81 tur, 41 pytań)  95% CI [1.25, 2.05] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.43
- **task_completion**: 0.39
- **usefulness**: 0.15
- **polish**: 0.17

## Odsetek odpowiedzi w języku polskim

**87.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 138 | 87.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 15 | 9.5% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 2
