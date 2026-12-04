# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001718_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T131830Z__poziomka_v11_iter_0001718_nothink__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.51**  (158 tur, 80 pytań; 95% CI [1.18, 1.87])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.66 (79 tur, 79 pytań)  95% CI [1.19, 2.16] |
| Tura 2 | 1.35 (79 tur, 79 pytań)  95% CI [1.03, 1.71] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 1.10 (20 tur, 10 pytań)  95% CI [0.55, 1.70] |
| Humanistyka | 2.05 (19 tur, 10 pytań)  95% CI [1.26, 2.94] |
| Matematyka | 1.20 (20 tur, 10 pytań)  95% CI [0.70, 1.75] |
| Wnioskowanie | 2.30 (20 tur, 10 pytań)  95% CI [0.90, 3.95] |
| Odgrywanie ról | 1.95 (19 tur, 10 pytań)  95% CI [1.10, 2.82] |
| Nauki ścisłe | 1.00 (20 tur, 10 pytań)  95% CI [0.55, 1.50] |
| Piśmiennictwo | 2.50 (20 tur, 10 pytań)  95% CI [1.70, 3.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.09 (79 tur, 40 pytań)  95% CI [0.65, 1.62] |
| bez referencji | 1.92 (79 tur, 41 pytań)  95% CI [1.52, 2.35] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.54
- **task_completion**: 0.50
- **usefulness**: 0.17
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**93.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 93.0% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

## Tury bez oceny

- invalid_json: 2
