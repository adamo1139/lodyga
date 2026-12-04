# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T180649Z__poziomka_instruct_2026_09_30_1_ctx16k_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.15**  (158 tur, 80 pytań; 95% CI [0.84, 1.48])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.41 (79 tur, 79 pytań)  95% CI [0.92, 1.94] |
| Tura 2 | 0.90 (79 tur, 79 pytań)  95% CI [0.58, 1.24] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.10, 2.00] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.10] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.35, 1.80] |
| Matematyka | 0.72 (18 tur, 10 pytań)  95% CI [0.00, 1.94] |
| Wnioskowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Odgrywanie ról | 2.15 (20 tur, 10 pytań)  95% CI [0.95, 3.35] |
| Nauki ścisłe | 0.90 (20 tur, 10 pytań)  95% CI [0.50, 1.30] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.70, 3.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.62 (77 tur, 40 pytań)  95% CI [0.29, 1.04] |
| bez referencji | 1.65 (81 tur, 41 pytań)  95% CI [1.22, 2.11] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.39
- **task_completion**: 0.41
- **usefulness**: 0.15
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**88.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 140 | 88.6% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.7% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — cmn_Hant: 1, eng_Latn: 1.

## Tury bez oceny

- invalid_json: 2
