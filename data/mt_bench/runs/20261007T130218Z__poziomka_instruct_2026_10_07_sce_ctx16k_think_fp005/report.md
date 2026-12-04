# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_sce_ctx16k_think_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T130218Z__poziomka_instruct_2026_10_07_sce_ctx16k_think_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.90**  (158 tur, 80 pytań; 95% CI [0.65, 1.18])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.36 (80 tur, 80 pytań)  95% CI [0.93, 1.86] |
| Tura 2 | 0.42 (78 tur, 78 pytań)  95% CI [0.24, 0.63] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.16 (19 tur, 10 pytań)  95% CI [0.00, 0.32] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.20, 1.30] |
| Humanistyka | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.50] |
| Matematyka | 1.26 (19 tur, 10 pytań)  95% CI [0.15, 2.75] |
| Wnioskowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.15, 1.05] |
| Odgrywanie ról | 1.15 (20 tur, 10 pytań)  95% CI [0.45, 1.95] |
| Nauki ścisłe | 0.95 (20 tur, 10 pytań)  95% CI [0.40, 1.55] |
| Piśmiennictwo | 1.60 (20 tur, 10 pytań)  95% CI [1.00, 2.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.69 (77 tur, 40 pytań)  95% CI [0.33, 1.11] |
| bez referencji | 1.10 (81 tur, 41 pytań)  95% CI [0.78, 1.44] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.34
- **task_completion**: 0.28
- **usefulness**: 0.08
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**67.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 106 | 67.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 47 | 29.7% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 2
