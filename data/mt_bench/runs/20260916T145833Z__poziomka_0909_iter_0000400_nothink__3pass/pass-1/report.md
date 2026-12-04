# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_0909_iter_0000400_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T145833Z__poziomka_0909_iter_0000400_nothink__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.72**  (158 tur, 79 pytań; 95% CI [0.53, 0.95])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.91 (79 tur, 79 pytań)  95% CI [0.58, 1.29] |
| Tura 2 | 0.53 (79 tur, 79 pytań)  95% CI [0.37, 0.72] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 1.05] |
| Ekstrakcja | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.65, 1.50] |
| Matematyka | 0.22 (18 tur, 9 pytań)  95% CI [0.00, 0.44] |
| Wnioskowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.20, 1.85] |
| Odgrywanie ról | 0.75 (20 tur, 10 pytań)  95% CI [0.40, 1.20] |
| Nauki ścisłe | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.40] |
| Piśmiennictwo | 1.55 (20 tur, 10 pytań)  95% CI [1.05, 2.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.39 (77 tur, 39 pytań)  95% CI [0.13, 0.74] |
| bez referencji | 1.04 (81 tur, 41 pytań)  95% CI [0.79, 1.30] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.33
- **task_completion**: 0.25
- **usefulness**: 0.06
- **polish**: 0.08

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 2
