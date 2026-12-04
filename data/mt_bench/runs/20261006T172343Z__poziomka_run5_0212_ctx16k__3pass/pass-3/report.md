# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run5_0212_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261006T172343Z__poziomka_run5_0212_ctx16k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.65**  (158 tur, 80 pytań; 95% CI [1.30, 2.02])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.94 (80 tur, 80 pytań)  95% CI [1.44, 2.48] |
| Tura 2 | 1.35 (78 tur, 78 pytań)  95% CI [1.01, 1.71] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.65] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.50, 1.10] |
| Humanistyka | 2.30 (20 tur, 10 pytań)  95% CI [1.65, 3.00] |
| Matematyka | 0.79 (19 tur, 10 pytań)  95% CI [0.10, 2.00] |
| Wnioskowanie | 1.60 (20 tur, 10 pytań)  95% CI [0.70, 2.70] |
| Odgrywanie ról | 2.89 (19 tur, 10 pytań)  95% CI [1.94, 3.89] |
| Nauki ścisłe | 1.80 (20 tur, 10 pytań)  95% CI [0.95, 2.80] |
| Piśmiennictwo | 2.75 (20 tur, 10 pytań)  95% CI [1.75, 3.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.82 (78 tur, 40 pytań)  95% CI [0.46, 1.27] |
| bez referencji | 2.45 (80 tur, 41 pytań)  95% CI [2.00, 2.91] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.57
- **task_completion**: 0.45
- **usefulness**: 0.19
- **polish**: 0.44

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 2
