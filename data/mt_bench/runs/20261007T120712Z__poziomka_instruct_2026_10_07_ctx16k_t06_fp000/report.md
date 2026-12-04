# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_ctx16k_t06_fp000 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T120712Z__poziomka_instruct_2026_10_07_ctx16k_t06_fp000/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.63**  (158 tur, 80 pytań; 95% CI [1.29, 1.99])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.95 (80 tur, 80 pytań)  95% CI [1.46, 2.46] |
| Tura 2 | 1.31 (78 tur, 78 pytań)  95% CI [0.92, 1.74] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.35] |
| Humanistyka | 1.95 (20 tur, 10 pytań)  95% CI [1.20, 2.65] |
| Matematyka | 1.84 (19 tur, 10 pytań)  95% CI [0.82, 3.06] |
| Wnioskowanie | 1.50 (20 tur, 10 pytań)  95% CI [0.75, 2.40] |
| Odgrywanie ról | 2.89 (19 tur, 10 pytań)  95% CI [1.70, 4.00] |
| Nauki ścisłe | 1.90 (20 tur, 10 pytań)  95% CI [1.10, 2.75] |
| Piśmiennictwo | 2.15 (20 tur, 10 pytań)  95% CI [1.20, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.08 (78 tur, 40 pytań)  95% CI [0.68, 1.55] |
| bez referencji | 2.17 (80 tur, 41 pytań)  95% CI [1.71, 2.65] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.55
- **task_completion**: 0.49
- **usefulness**: 0.22
- **polish**: 0.38

## Odsetek odpowiedzi w języku polskim

**89.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 89.9% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — deu_Latn: 1, lat_Latn: 1.

## Tury bez oceny

- invalid_json: 2
