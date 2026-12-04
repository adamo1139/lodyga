# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_ctx16k_rope640k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T012523Z__poziomka_instruct_2026_09_30_7_ctx16k_rope640k_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.21**  (158 tur, 80 pytań; 95% CI [0.93, 1.50])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.57 (79 tur, 79 pytań)  95% CI [1.14, 2.05] |
| Tura 2 | 0.85 (79 tur, 79 pytań)  95% CI [0.57, 1.16] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.05] |
| Humanistyka | 1.45 (20 tur, 10 pytań)  95% CI [0.80, 2.15] |
| Matematyka | 0.83 (18 tur, 10 pytań)  95% CI [0.32, 1.53] |
| Wnioskowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.50] |
| Odgrywanie ról | 1.95 (20 tur, 10 pytań)  95% CI [1.05, 2.85] |
| Nauki ścisłe | 1.25 (20 tur, 10 pytań)  95% CI [0.70, 1.85] |
| Piśmiennictwo | 2.15 (20 tur, 10 pytań)  95% CI [1.25, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.82 (77 tur, 40 pytań)  95% CI [0.50, 1.18] |
| bez referencji | 1.58 (81 tur, 41 pytań)  95% CI [1.17, 2.00] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.41
- **usefulness**: 0.13
- **polish**: 0.26

## Odsetek odpowiedzi w języku polskim

**84.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 134 | 84.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 13 | 8.2% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

## Tury bez oceny

- invalid_json: 2
