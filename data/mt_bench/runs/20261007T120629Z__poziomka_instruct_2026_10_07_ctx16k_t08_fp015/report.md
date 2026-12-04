# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_ctx16k_t08_fp015 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T120629Z__poziomka_instruct_2026_10_07_ctx16k_t08_fp015/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.72**  (159 tur, 80 pytań; 95% CI [1.35, 2.14])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.15 (80 tur, 80 pytań)  95% CI [1.60, 2.71] |
| Tura 2 | 1.29 (79 tur, 79 pytań)  95% CI [0.95, 1.66] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Ekstrakcja | 1.15 (20 tur, 10 pytań)  95% CI [0.35, 2.05] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.40, 3.55] |
| Matematyka | 0.37 (19 tur, 10 pytań)  95% CI [0.12, 0.61] |
| Wnioskowanie | 2.05 (20 tur, 10 pytań)  95% CI [0.75, 3.50] |
| Odgrywanie ról | 2.20 (20 tur, 10 pytań)  95% CI [1.30, 3.10] |
| Nauki ścisłe | 1.80 (20 tur, 10 pytań)  95% CI [0.90, 2.90] |
| Piśmiennictwo | 3.40 (20 tur, 10 pytań)  95% CI [2.65, 4.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (78 tur, 40 pytań)  95% CI [0.45, 1.38] |
| bez referencji | 2.54 (81 tur, 41 pytań)  95% CI [2.05, 3.04] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.50
- **usefulness**: 0.21
- **polish**: 0.38

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 1
