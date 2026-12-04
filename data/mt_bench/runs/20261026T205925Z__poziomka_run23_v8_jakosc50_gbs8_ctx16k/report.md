# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run23_v8_jakosc50_gbs8_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261026T205925Z__poziomka_run23_v8_jakosc50_gbs8_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.29**  (160 tur, 80 pytań; 95% CI [1.91, 2.69])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.55 (80 tur, 80 pytań)  95% CI [2.01, 3.12] |
| Tura 2 | 2.02 (80 tur, 80 pytań)  95% CI [1.61, 2.48] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.50, 1.10] |
| Ekstrakcja | 1.45 (20 tur, 10 pytań)  95% CI [0.60, 2.55] |
| Humanistyka | 2.85 (20 tur, 10 pytań)  95% CI [2.05, 3.70] |
| Matematyka | 1.55 (20 tur, 10 pytań)  95% CI [0.90, 2.55] |
| Wnioskowanie | 2.65 (20 tur, 10 pytań)  95% CI [1.55, 4.05] |
| Odgrywanie ról | 3.25 (20 tur, 10 pytań)  95% CI [2.10, 4.45] |
| Nauki ścisłe | 2.65 (20 tur, 10 pytań)  95% CI [1.70, 3.60] |
| Piśmiennictwo | 3.10 (20 tur, 10 pytań)  95% CI [2.15, 4.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.54 (79 tur, 40 pytań)  95% CI [1.08, 2.09] |
| bez referencji | 3.01 (81 tur, 41 pytań)  95% CI [2.54, 3.49] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.70
- **task_completion**: 0.64
- **usefulness**: 0.28
- **polish**: 0.67

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

Brak.
