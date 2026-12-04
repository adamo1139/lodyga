# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_0909_iter_0000400_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T144459Z__poziomka_0909_iter_0000400_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.71**  (159 tur, 80 pytań; 95% CI [0.51, 0.93])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.80 (80 tur, 80 pytań)  95% CI [0.53, 1.10] |
| Tura 2 | 0.62 (79 tur, 79 pytań)  95% CI [0.34, 0.97] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.60] |
| Humanistyka | 0.80 (20 tur, 10 pytań)  95% CI [0.45, 1.15] |
| Matematyka | 0.74 (19 tur, 10 pytań)  95% CI [0.21, 1.39] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.20, 2.10] |
| Odgrywanie ról | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.50] |
| Nauki ścisłe | 0.45 (20 tur, 10 pytań)  95% CI [0.00, 0.95] |
| Piśmiennictwo | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.49 (78 tur, 40 pytań)  95% CI [0.21, 0.85] |
| bez referencji | 0.93 (81 tur, 41 pytań)  95% CI [0.66, 1.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.25
- **task_completion**: 0.24
- **usefulness**: 0.08
- **polish**: 0.15

## Odsetek odpowiedzi w języku polskim

**76.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 121 | 76.1% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 28 | 17.6% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — cmn_Hant: 1, frp_Latn: 1.

## Tury bez oceny

- invalid_json: 1
