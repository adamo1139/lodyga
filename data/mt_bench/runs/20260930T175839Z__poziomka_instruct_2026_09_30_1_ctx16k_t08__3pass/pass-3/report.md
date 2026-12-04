# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T175839Z__poziomka_instruct_2026_09_30_1_ctx16k_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.42**  (158 tur, 80 pytań; 95% CI [1.13, 1.74])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.68 (79 tur, 79 pytań)  95% CI [1.27, 2.13] |
| Tura 2 | 1.16 (79 tur, 79 pytań)  95% CI [0.84, 1.54] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 1.30 (20 tur, 10 pytań)  95% CI [0.50, 2.35] |
| Humanistyka | 1.80 (20 tur, 10 pytań)  95% CI [0.85, 2.80] |
| Matematyka | 0.68 (19 tur, 10 pytań)  95% CI [0.11, 1.50] |
| Wnioskowanie | 1.15 (20 tur, 10 pytań)  95% CI [0.65, 1.70] |
| Odgrywanie ról | 2.10 (20 tur, 10 pytań)  95% CI [1.10, 3.10] |
| Nauki ścisłe | 1.63 (19 tur, 10 pytań)  95% CI [1.00, 2.25] |
| Piśmiennictwo | 2.55 (20 tur, 10 pytań)  95% CI [1.90, 3.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.77 (77 tur, 40 pytań)  95% CI [0.43, 1.16] |
| bez referencji | 2.05 (81 tur, 41 pytań)  95% CI [1.65, 2.45] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.44
- **usefulness**: 0.16
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 95.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 2
