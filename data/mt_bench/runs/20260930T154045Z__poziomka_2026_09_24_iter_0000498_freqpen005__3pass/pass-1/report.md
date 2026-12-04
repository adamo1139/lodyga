# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T154045Z__poziomka_2026_09_24_iter_0000498_freqpen005__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.30**  (158 tur, 80 pytań; 95% CI [1.00, 1.62])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.50 (78 tur, 78 pytań)  95% CI [1.08, 1.97] |
| Tura 2 | 1.10 (80 tur, 80 pytań)  95% CI [0.84, 1.39] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 1.00] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [0.90, 2.40] |
| Matematyka | 1.56 (18 tur, 10 pytań)  95% CI [0.55, 3.06] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.35, 1.25] |
| Odgrywanie ról | 2.15 (20 tur, 10 pytań)  95% CI [1.25, 3.20] |
| Nauki ścisłe | 1.45 (20 tur, 10 pytań)  95% CI [0.80, 2.20] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.30, 2.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.79 (77 tur, 40 pytań)  95% CI [0.47, 1.23] |
| bez referencji | 1.78 (81 tur, 41 pytań)  95% CI [1.36, 2.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.38
- **usefulness**: 0.09
- **polish**: 0.35

## Odsetek odpowiedzi w języku polskim

**94.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — slv_Latn: 1.

## Tury bez oceny

- invalid_json: 2
