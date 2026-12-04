# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run3_iter_0000535_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `data/mt_bench/runs/20260921T145524Z__poziomka_run3_iter_0000535_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.11**  (156 tur, 79 pytań; 95% CI [0.02, 0.26])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.15 (79 tur, 79 pytań)  95% CI [0.00, 0.43] |
| Tura 2 | 0.06 (77 tur, 77 pytań)  95% CI [0.01, 0.14] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.00 (19 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Humanistyka | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Matematyka | 0.05 (19 tur, 10 pytań)  95% CI [0.00, 0.16] |
| Wnioskowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Odgrywanie ról | 0.17 (18 tur, 9 pytań)  95% CI [0.00, 0.39] |
| Nauki ścisłe | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Piśmiennictwo | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.17 (77 tur, 40 pytań)  95% CI [0.01, 0.45] |
| bez referencji | 0.05 (79 tur, 40 pytań)  95% CI [0.00, 0.11] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.04
- **task_completion**: 0.02
- **usefulness**: 0.01
- **polish**: 0.04

## Odsetek odpowiedzi w języku polskim

**16.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 25 | 16.0% |
| inny język | 9 | 5.8% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.2% |
| pusta odpowiedź (model nic nie wygenerował) | 112 | 71.8% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — hun_Latn: 3, kab_Latn: 1, ltg_Latn: 1, srd_Latn: 1, vec_Latn: 1, wol_Latn: 1, yue_Hant: 1.

## Tury bez oceny

- invalid_json: 4
