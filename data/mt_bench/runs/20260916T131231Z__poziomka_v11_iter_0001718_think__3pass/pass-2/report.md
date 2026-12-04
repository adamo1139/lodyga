# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001718_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T131231Z__poziomka_v11_iter_0001718_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.59**  (158 tur, 80 pytań; 95% CI [0.39, 0.81])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.71 (79 tur, 79 pytań)  95% CI [0.41, 1.08] |
| Tura 2 | 0.47 (79 tur, 79 pytań)  95% CI [0.29, 0.66] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Humanistyka | 0.85 (20 tur, 10 pytań)  95% CI [0.35, 1.40] |
| Matematyka | 1.05 (19 tur, 10 pytań)  95% CI [0.17, 2.17] |
| Wnioskowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.55] |
| Odgrywanie ról | 0.37 (19 tur, 10 pytań)  95% CI [0.00, 0.83] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.05] |
| Piśmiennictwo | 1.30 (20 tur, 10 pytań)  95% CI [0.55, 2.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.38 (78 tur, 40 pytań)  95% CI [0.14, 0.71] |
| bez referencji | 0.79 (80 tur, 41 pytań)  95% CI [0.51, 1.10] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.20
- **task_completion**: 0.22
- **usefulness**: 0.07
- **polish**: 0.09

## Odsetek odpowiedzi w języku polskim

**66.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 105 | 66.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 48 | 30.4% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 2
