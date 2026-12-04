# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_ctx16k_rope640k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T012310Z__poziomka_instruct_2026_09_30_7_ctx16k_rope640k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.78**  (158 tur, 80 pytań; 95% CI [1.45, 2.13])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.06 (80 tur, 80 pytań)  95% CI [1.61, 2.55] |
| Tura 2 | 1.49 (78 tur, 78 pytań)  95% CI [1.13, 1.87] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Ekstrakcja | 1.05 (20 tur, 10 pytań)  95% CI [0.60, 1.55] |
| Humanistyka | 2.65 (20 tur, 10 pytań)  95% CI [2.05, 3.40] |
| Matematyka | 0.94 (18 tur, 10 pytań)  95% CI [0.26, 2.11] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.95, 2.65] |
| Odgrywanie ról | 2.65 (20 tur, 10 pytań)  95% CI [1.55, 3.75] |
| Nauki ścisłe | 1.95 (20 tur, 10 pytań)  95% CI [1.40, 2.50] |
| Piśmiennictwo | 2.95 (20 tur, 10 pytań)  95% CI [2.10, 3.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.05 (77 tur, 40 pytań)  95% CI [0.69, 1.46] |
| bez referencji | 2.47 (81 tur, 41 pytań)  95% CI [2.04, 2.91] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.61
- **task_completion**: 0.58
- **usefulness**: 0.20
- **polish**: 0.38

## Odsetek odpowiedzi w języku polskim

**94.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

## Tury bez oceny

- invalid_json: 2
