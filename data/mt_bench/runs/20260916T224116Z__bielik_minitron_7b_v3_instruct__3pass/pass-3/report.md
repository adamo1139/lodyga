# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T224116Z__bielik_minitron_7b_v3_instruct__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**6.37**  (160 tur, 80 pytań; 95% CI [5.84, 6.89])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.89 (80 tur, 80 pytań)  95% CI [6.21, 7.54] |
| Tura 2 | 5.85 (80 tur, 80 pytań)  95% CI [5.25, 6.44] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.00 (20 tur, 10 pytań)  95% CI [3.25, 6.95] |
| Ekstrakcja | 6.75 (20 tur, 10 pytań)  95% CI [5.05, 8.40] |
| Humanistyka | 6.55 (20 tur, 10 pytań)  95% CI [5.30, 7.90] |
| Matematyka | 9.05 (20 tur, 10 pytań)  95% CI [8.30, 9.80] |
| Wnioskowanie | 5.20 (20 tur, 10 pytań)  95% CI [3.90, 6.50] |
| Odgrywanie ról | 6.05 (20 tur, 10 pytań)  95% CI [4.65, 7.25] |
| Nauki ścisłe | 6.05 (20 tur, 10 pytań)  95% CI [5.10, 7.05] |
| Piśmiennictwo | 6.30 (20 tur, 10 pytań)  95% CI [5.50, 7.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.11 (79 tur, 40 pytań)  95% CI [5.25, 6.97] |
| bez referencji | 6.62 (81 tur, 41 pytań)  95% CI [6.01, 7.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.30
- **task_completion**: 1.99
- **usefulness**: 1.20
- **polish**: 0.88

## Odsetek odpowiedzi w języku polskim

**93.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 93.8% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
