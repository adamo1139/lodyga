# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T203344Z__poziomka_instruct_2026_09_30_3__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.60**  (158 tur, 80 pytań; 95% CI [1.24, 1.98])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.95 (79 tur, 79 pytań)  95% CI [1.46, 2.49] |
| Tura 2 | 1.25 (79 tur, 79 pytań)  95% CI [0.90, 1.66] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.10] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [0.70, 2.75] |
| Matematyka | 1.78 (18 tur, 10 pytań)  95% CI [0.50, 3.40] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.70, 3.05] |
| Odgrywanie ról | 2.50 (20 tur, 10 pytań)  95% CI [1.50, 3.45] |
| Nauki ścisłe | 1.75 (20 tur, 10 pytań)  95% CI [0.95, 2.60] |
| Piśmiennictwo | 2.55 (20 tur, 10 pytań)  95% CI [1.95, 3.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.12 (77 tur, 40 pytań)  95% CI [0.63, 1.68] |
| bez referencji | 2.06 (81 tur, 41 pytań)  95% CI [1.59, 2.53] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.61
- **task_completion**: 0.47
- **usefulness**: 0.17
- **polish**: 0.35

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 2
