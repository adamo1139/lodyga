# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000800_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T133350Z__poziomka_v11_iter_0000800_nothink__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.08**  (156 tur, 79 pytań; 95% CI [0.82, 1.35])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.23 (78 tur, 78 pytań)  95% CI [0.88, 1.60] |
| Tura 2 | 0.94 (78 tur, 78 pytań)  95% CI [0.65, 1.26] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.10, 0.40] |
| Humanistyka | 2.20 (20 tur, 10 pytań)  95% CI [1.35, 3.00] |
| Matematyka | 0.71 (17 tur, 9 pytań)  95% CI [0.44, 1.00] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.25] |
| Odgrywanie ról | 2.00 (20 tur, 10 pytań)  95% CI [1.30, 2.75] |
| Nauki ścisłe | 0.74 (19 tur, 10 pytań)  95% CI [0.16, 1.40] |
| Piśmiennictwo | 2.00 (20 tur, 10 pytań)  95% CI [1.40, 2.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.43 (75 tur, 39 pytań)  95% CI [0.25, 0.62] |
| bez referencji | 1.69 (81 tur, 41 pytań)  95% CI [1.30, 2.09] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.36
- **task_completion**: 0.35
- **usefulness**: 0.12
- **polish**: 0.26

## Odsetek odpowiedzi w języku polskim

**92.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 92.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.5% |

## Tury bez oceny

- invalid_json: 4
