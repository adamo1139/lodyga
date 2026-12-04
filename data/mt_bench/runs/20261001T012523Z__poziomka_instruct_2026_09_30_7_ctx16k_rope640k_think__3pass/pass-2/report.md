# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_ctx16k_rope640k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T012523Z__poziomka_instruct_2026_09_30_7_ctx16k_rope640k_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.16**  (158 tur, 79 pytań; 95% CI [0.87, 1.48])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.52 (79 tur, 79 pytań)  95% CI [1.06, 2.01] |
| Tura 2 | 0.81 (79 tur, 79 pytań)  95% CI [0.53, 1.13] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.50] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.15, 1.15] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.55, 1.60] |
| Matematyka | 0.78 (18 tur, 9 pytań)  95% CI [0.22, 1.56] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.05, 1.50] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [0.80, 2.90] |
| Nauki ścisłe | 1.10 (20 tur, 10 pytań)  95% CI [0.55, 1.70] |
| Piśmiennictwo | 2.85 (20 tur, 10 pytań)  95% CI [2.35, 3.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.64 (77 tur, 39 pytań)  95% CI [0.29, 1.04] |
| bez referencji | 1.67 (81 tur, 41 pytań)  95% CI [1.26, 2.09] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.43
- **task_completion**: 0.39
- **usefulness**: 0.15
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**87.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 138 | 87.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 13 | 8.2% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 2
