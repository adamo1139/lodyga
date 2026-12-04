# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run27_v8_jakosc50_gbs1_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T134022Z__poziomka_run27_v8_jakosc50_gbs1_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.27**  (160 tur, 80 pytań; 95% CI [1.87, 2.71])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.64 (80 tur, 80 pytań)  95% CI [2.05, 3.27] |
| Tura 2 | 1.90 (80 tur, 80 pytań)  95% CI [1.46, 2.38] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.40, 2.10] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.40, 1.05] |
| Humanistyka | 2.25 (20 tur, 10 pytań)  95% CI [1.45, 3.05] |
| Matematyka | 1.85 (20 tur, 10 pytań)  95% CI [0.85, 3.05] |
| Wnioskowanie | 2.50 (20 tur, 10 pytań)  95% CI [1.20, 3.95] |
| Odgrywanie ról | 3.85 (20 tur, 10 pytań)  95% CI [2.65, 5.05] |
| Nauki ścisłe | 2.25 (20 tur, 10 pytań)  95% CI [1.30, 3.25] |
| Piśmiennictwo | 3.60 (20 tur, 10 pytań)  95% CI [2.70, 4.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.56 (79 tur, 40 pytań)  95% CI [1.05, 2.15] |
| bez referencji | 2.96 (81 tur, 41 pytań)  95% CI [2.44, 3.51] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.76
- **task_completion**: 0.62
- **usefulness**: 0.29
- **polish**: 0.60

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

## Tury bez oceny

Brak.
