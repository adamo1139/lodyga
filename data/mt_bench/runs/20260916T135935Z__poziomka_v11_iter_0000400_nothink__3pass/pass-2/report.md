# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000400_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T135935Z__poziomka_v11_iter_0000400_nothink__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.02**  (160 tur, 80 pytań; 95% CI [0.76, 1.31])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.23 (80 tur, 80 pytań)  95% CI [0.88, 1.59] |
| Tura 2 | 0.82 (80 tur, 80 pytań)  95% CI [0.54, 1.12] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.10] |
| Humanistyka | 1.55 (20 tur, 10 pytań)  95% CI [0.70, 2.45] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.05] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.40] |
| Odgrywanie ról | 1.70 (20 tur, 10 pytań)  95% CI [0.75, 2.75] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.15, 1.10] |
| Piśmiennictwo | 2.25 (20 tur, 10 pytań)  95% CI [1.45, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.46 (79 tur, 40 pytań)  95% CI [0.25, 0.69] |
| bez referencji | 1.58 (81 tur, 41 pytań)  95% CI [1.16, 2.01] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.39
- **task_completion**: 0.33
- **usefulness**: 0.12
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 90.6% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — asm_Beng: 1, tat_Cyrl: 2.

## Tury bez oceny

Brak.
