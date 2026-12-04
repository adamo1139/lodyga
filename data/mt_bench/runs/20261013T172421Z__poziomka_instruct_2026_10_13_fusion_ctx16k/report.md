# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_13_fusion_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T172421Z__poziomka_instruct_2026_10_13_fusion_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.00**  (158 tur, 80 pytań; 95% CI [1.62, 2.40])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.45 (78 tur, 78 pytań)  95% CI [1.94, 2.99] |
| Tura 2 | 1.56 (80 tur, 80 pytań)  95% CI [1.21, 1.94] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.40, 1.60] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.60, 4.00] |
| Matematyka | 1.00 (19 tur, 10 pytań)  95% CI [0.47, 1.50] |
| Wnioskowanie | 1.95 (20 tur, 10 pytań)  95% CI [1.10, 3.05] |
| Odgrywanie ról | 3.20 (20 tur, 10 pytań)  95% CI [2.20, 4.10] |
| Nauki ścisłe | 2.68 (19 tur, 10 pytań)  95% CI [1.89, 3.50] |
| Piśmiennictwo | 3.15 (20 tur, 10 pytań)  95% CI [2.20, 4.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.13 (77 tur, 40 pytań)  95% CI [0.77, 1.55] |
| bez referencji | 2.83 (81 tur, 41 pytań)  95% CI [2.30, 3.35] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.54
- **usefulness**: 0.25
- **polish**: 0.58

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 94.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

## Tury bez oceny

- invalid_json: 2
