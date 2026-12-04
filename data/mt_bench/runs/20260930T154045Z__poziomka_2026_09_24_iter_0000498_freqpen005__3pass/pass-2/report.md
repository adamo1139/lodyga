# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T154045Z__poziomka_2026_09_24_iter_0000498_freqpen005__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.47**  (160 tur, 80 pytań; 95% CI [1.16, 1.80])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.75 (80 tur, 80 pytań)  95% CI [1.34, 2.19] |
| Tura 2 | 1.19 (80 tur, 80 pytań)  95% CI [0.82, 1.61] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.15] |
| Humanistyka | 1.55 (20 tur, 10 pytań)  95% CI [1.00, 2.15] |
| Matematyka | 1.50 (20 tur, 10 pytań)  95% CI [0.65, 2.45] |
| Wnioskowanie | 1.30 (20 tur, 10 pytań)  95% CI [0.50, 2.40] |
| Odgrywanie ról | 2.30 (20 tur, 10 pytań)  95% CI [1.15, 3.50] |
| Nauki ścisłe | 2.20 (20 tur, 10 pytań)  95% CI [1.40, 2.95] |
| Piśmiennictwo | 2.10 (20 tur, 10 pytań)  95% CI [1.35, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.92 (79 tur, 40 pytań)  95% CI [0.55, 1.35] |
| bez referencji | 2.00 (81 tur, 41 pytań)  95% CI [1.58, 2.43] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.52
- **task_completion**: 0.47
- **usefulness**: 0.16
- **polish**: 0.33

## Odsetek odpowiedzi w języku polskim

**95.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 95.0% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — deu_Latn: 1, slv_Latn: 1.

## Tury bez oceny

Brak.
