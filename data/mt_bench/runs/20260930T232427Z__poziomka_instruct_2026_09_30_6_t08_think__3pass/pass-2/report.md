# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T232427Z__poziomka_instruct_2026_09_30_6_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.19**  (158 tur, 80 pytań; 95% CI [0.90, 1.50])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.59 (80 tur, 80 pytań)  95% CI [1.11, 2.14] |
| Tura 2 | 0.78 (78 tur, 78 pytań)  95% CI [0.54, 1.05] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.05] |
| Humanistyka | 1.60 (20 tur, 10 pytań)  95% CI [0.95, 2.30] |
| Matematyka | 0.84 (19 tur, 10 pytań)  95% CI [0.11, 1.90] |
| Wnioskowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.20, 1.85] |
| Odgrywanie ról | 2.16 (19 tur, 10 pytań)  95% CI [1.41, 2.85] |
| Nauki ścisłe | 0.95 (20 tur, 10 pytań)  95% CI [0.50, 1.50] |
| Piśmiennictwo | 2.40 (20 tur, 10 pytań)  95% CI [1.40, 3.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.56 (78 tur, 40 pytań)  95% CI [0.26, 0.96] |
| bez referencji | 1.80 (80 tur, 41 pytań)  95% CI [1.40, 2.23] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.46
- **task_completion**: 0.37
- **usefulness**: 0.16
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**88.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 140 | 88.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.7% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — hin_Deva: 1.

## Tury bez oceny

- invalid_json: 2
