# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000400_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T135935Z__poziomka_v11_iter_0000400_nothink__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.95**  (159 tur, 80 pytań; 95% CI [0.71, 1.20])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.05 (79 tur, 79 pytań)  95% CI [0.72, 1.41] |
| Tura 2 | 0.85 (80 tur, 80 pytań)  95% CI [0.57, 1.16] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Humanistyka | 1.50 (20 tur, 10 pytań)  95% CI [0.90, 2.10] |
| Matematyka | 0.63 (19 tur, 10 pytań)  95% CI [0.12, 1.20] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.40, 1.75] |
| Odgrywanie ról | 1.25 (20 tur, 10 pytań)  95% CI [0.45, 2.10] |
| Nauki ścisłe | 1.15 (20 tur, 10 pytań)  95% CI [0.40, 2.00] |
| Piśmiennictwo | 1.80 (20 tur, 10 pytań)  95% CI [1.15, 2.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.50 (78 tur, 40 pytań)  95% CI [0.27, 0.77] |
| bez referencji | 1.38 (81 tur, 41 pytań)  95% CI [1.01, 1.75] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.33
- **task_completion**: 0.30
- **usefulness**: 0.11
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**89.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 89.9% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — cmn_Hans: 1, cmn_Hant: 1, glg_Latn: 2.

## Tury bez oceny

- invalid_json: 1
