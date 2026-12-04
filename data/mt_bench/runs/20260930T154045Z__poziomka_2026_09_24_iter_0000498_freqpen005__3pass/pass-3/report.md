# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T154045Z__poziomka_2026_09_24_iter_0000498_freqpen005__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.50**  (157 tur, 80 pytań; 95% CI [1.19, 1.83])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.94 (77 tur, 77 pytań)  95% CI [1.48, 2.42] |
| Tura 2 | 1.07 (80 tur, 80 pytań)  95% CI [0.76, 1.44] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.50] |
| Ekstrakcja | 1.05 (20 tur, 10 pytań)  95% CI [0.55, 1.60] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [0.75, 2.65] |
| Matematyka | 0.67 (18 tur, 10 pytań)  95% CI [0.20, 1.24] |
| Wnioskowanie | 1.35 (20 tur, 10 pytań)  95% CI [0.70, 2.35] |
| Odgrywanie ról | 2.55 (20 tur, 10 pytań)  95% CI [1.45, 3.70] |
| Nauki ścisłe | 1.53 (19 tur, 10 pytań)  95% CI [0.94, 2.15] |
| Piśmiennictwo | 2.80 (20 tur, 10 pytań)  95% CI [2.30, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.75 (76 tur, 40 pytań)  95% CI [0.48, 1.09] |
| bez referencji | 2.20 (81 tur, 41 pytań)  95% CI [1.76, 2.64] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.54
- **task_completion**: 0.44
- **usefulness**: 0.17
- **polish**: 0.35

## Odsetek odpowiedzi w języku polskim

**95.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 95.5% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — slv_Latn: 1.

## Tury bez oceny

- invalid_json: 3
