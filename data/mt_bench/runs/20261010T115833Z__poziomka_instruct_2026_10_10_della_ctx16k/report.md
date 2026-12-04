# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_della_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T115833Z__poziomka_instruct_2026_10_10_della_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.17**  (158 tur, 79 pytań; 95% CI [1.78, 2.58])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.65 (79 tur, 79 pytań)  95% CI [2.04, 3.27] |
| Tura 2 | 1.70 (79 tur, 79 pytań)  95% CI [1.33, 2.09] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 1.10 (20 tur, 10 pytań)  95% CI [0.65, 1.60] |
| Humanistyka | 2.50 (20 tur, 10 pytań)  95% CI [1.60, 3.70] |
| Matematyka | 1.89 (18 tur, 9 pytań)  95% CI [0.83, 3.17] |
| Wnioskowanie | 2.50 (20 tur, 10 pytań)  95% CI [1.35, 3.85] |
| Odgrywanie ról | 2.95 (20 tur, 10 pytań)  95% CI [1.95, 4.00] |
| Nauki ścisłe | 2.30 (20 tur, 10 pytań)  95% CI [1.50, 3.20] |
| Piśmiennictwo | 3.85 (20 tur, 10 pytań)  95% CI [2.90, 4.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.39 (77 tur, 39 pytań)  95% CI [0.90, 1.96] |
| bez referencji | 2.91 (81 tur, 41 pytań)  95% CI [2.43, 3.42] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.70
- **task_completion**: 0.61
- **usefulness**: 0.30
- **polish**: 0.56

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 2
