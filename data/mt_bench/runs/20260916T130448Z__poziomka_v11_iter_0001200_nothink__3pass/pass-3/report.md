# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001200_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T130448Z__poziomka_v11_iter_0001200_nothink__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.30**  (159 tur, 80 pytań; 95% CI [1.00, 1.62])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.51 (79 tur, 79 pytań)  95% CI [1.08, 1.97] |
| Tura 2 | 1.09 (80 tur, 80 pytań)  95% CI [0.75, 1.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.80] |
| Ekstrakcja | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.50] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.60, 3.35] |
| Matematyka | 0.47 (19 tur, 10 pytań)  95% CI [0.20, 0.75] |
| Wnioskowanie | 2.25 (20 tur, 10 pytań)  95% CI [1.10, 3.55] |
| Odgrywanie ról | 1.55 (20 tur, 10 pytań)  95% CI [0.80, 2.40] |
| Nauki ścisłe | 0.95 (20 tur, 10 pytań)  95% CI [0.55, 1.30] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.50, 2.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.79 (78 tur, 40 pytań)  95% CI [0.41, 1.27] |
| bez referencji | 1.78 (81 tur, 41 pytań)  95% CI [1.41, 2.16] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.43
- **usefulness**: 0.17
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 91.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

## Tury bez oceny

- invalid_json: 1
