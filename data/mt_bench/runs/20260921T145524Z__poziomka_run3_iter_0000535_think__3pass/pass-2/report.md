# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run3_iter_0000535_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260921T145524Z__poziomka_run3_iter_0000535_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.04**  (160 tur, 80 pytań; 95% CI [0.01, 0.08])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.06 (80 tur, 80 pytań)  95% CI [0.01, 0.14] |
| Tura 2 | 0.03 (80 tur, 80 pytań)  95% CI [0.00, 0.06] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Humanistyka | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Matematyka | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Wnioskowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Odgrywanie ról | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Nauki ścisłe | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Piśmiennictwo | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.08 (79 tur, 40 pytań)  95% CI [0.01, 0.15] |
| bez referencji | 0.01 (81 tur, 41 pytań)  95% CI [0.00, 0.04] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.01
- **task_completion**: 0.01
- **usefulness**: 0.00
- **polish**: 0.03

## Odsetek odpowiedzi w języku polskim

**15.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 24 | 15.0% |
| inny język | 7 | 4.4% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 123 | 76.9% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — bug_Latn: 1, fur_Latn: 1, min_Latn: 1, srd_Latn: 2, tat_Cyrl: 1, tel_Telu: 1.

## Tury bez oceny

Brak.
