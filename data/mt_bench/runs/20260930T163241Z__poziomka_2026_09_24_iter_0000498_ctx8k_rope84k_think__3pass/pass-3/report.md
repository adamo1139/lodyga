# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T163241Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.08**  (159 tur, 80 pytań; 95% CI [0.84, 1.35])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.23 (80 tur, 80 pytań)  95% CI [0.86, 1.62] |
| Tura 2 | 0.92 (79 tur, 79 pytań)  95% CI [0.66, 1.23] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.35, 1.75] |
| Humanistyka | 1.35 (20 tur, 10 pytań)  95% CI [0.75, 1.95] |
| Matematyka | 0.79 (19 tur, 10 pytań)  95% CI [0.39, 1.37] |
| Wnioskowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.80] |
| Odgrywanie ról | 1.70 (20 tur, 10 pytań)  95% CI [1.00, 2.55] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.30, 1.15] |
| Piśmiennictwo | 2.40 (20 tur, 10 pytań)  95% CI [1.55, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.58 (78 tur, 40 pytań)  95% CI [0.35, 0.84] |
| bez referencji | 1.56 (81 tur, 41 pytań)  95% CI [1.18, 1.96] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.32
- **usefulness**: 0.11
- **polish**: 0.26

## Odsetek odpowiedzi w języku polskim

**84.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 135 | 84.9% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 12 | 7.5% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — cmn_Hant: 1, deu_Latn: 1.

## Tury bez oceny

- invalid_json: 1
