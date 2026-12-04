# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001718_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T131830Z__poziomka_v11_iter_0001718_nothink__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.40**  (159 tur, 80 pytań; 95% CI [1.09, 1.72])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.48 (80 tur, 80 pytań)  95% CI [1.07, 1.91] |
| Tura 2 | 1.32 (79 tur, 79 pytań)  95% CI [0.97, 1.71] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.05] |
| Humanistyka | 1.85 (20 tur, 10 pytań)  95% CI [1.10, 2.65] |
| Matematyka | 0.89 (19 tur, 10 pytań)  95% CI [0.32, 1.83] |
| Wnioskowanie | 1.95 (20 tur, 10 pytań)  95% CI [0.85, 3.20] |
| Odgrywanie ról | 2.10 (20 tur, 10 pytań)  95% CI [1.40, 2.80] |
| Nauki ścisłe | 1.50 (20 tur, 10 pytań)  95% CI [0.65, 2.40] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.55, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.82 (78 tur, 40 pytań)  95% CI [0.43, 1.30] |
| bez referencji | 1.95 (81 tur, 41 pytań)  95% CI [1.57, 2.32] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.46
- **usefulness**: 0.18
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.1% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 1
