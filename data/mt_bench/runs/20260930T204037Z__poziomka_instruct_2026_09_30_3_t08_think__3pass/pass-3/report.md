# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T204037Z__poziomka_instruct_2026_09_30_3_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.01**  (158 tur, 80 pytań; 95% CI [0.75, 1.28])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.43 (79 tur, 79 pytań)  95% CI [1.01, 1.91] |
| Tura 2 | 0.58 (79 tur, 79 pytań)  95% CI [0.34, 0.85] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.15, 1.15] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.55, 1.55] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.00, 1.70] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.25, 2.10] |
| Odgrywanie ról | 1.68 (19 tur, 10 pytań)  95% CI [1.06, 2.32] |
| Nauki ścisłe | 1.11 (19 tur, 10 pytań)  95% CI [0.56, 1.70] |
| Piśmiennictwo | 1.85 (20 tur, 10 pytań)  95% CI [1.15, 2.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.67 (78 tur, 40 pytań)  95% CI [0.33, 1.08] |
| bez referencji | 1.34 (80 tur, 41 pytań)  95% CI [1.01, 1.68] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.34
- **usefulness**: 0.11
- **polish**: 0.15

## Odsetek odpowiedzi w języku polskim

**91.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 91.1% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 5 | 3.2% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 2
