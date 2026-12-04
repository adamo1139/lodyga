# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T164944Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.54**  (159 tur, 80 pytań; 95% CI [1.21, 1.89])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.75 (79 tur, 79 pytań)  95% CI [1.29, 2.23] |
| Tura 2 | 1.34 (80 tur, 80 pytań)  95% CI [1.00, 1.70] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.40, 1.05] |
| Humanistyka | 2.35 (20 tur, 10 pytań)  95% CI [1.45, 3.25] |
| Matematyka | 1.95 (19 tur, 10 pytań)  95% CI [0.67, 3.50] |
| Wnioskowanie | 1.25 (20 tur, 10 pytań)  95% CI [0.75, 1.80] |
| Odgrywanie ról | 2.50 (20 tur, 10 pytań)  95% CI [1.50, 3.50] |
| Nauki ścisłe | 1.00 (20 tur, 10 pytań)  95% CI [0.45, 1.60] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.65, 3.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.99 (78 tur, 40 pytań)  95% CI [0.60, 1.47] |
| bez referencji | 2.07 (81 tur, 41 pytań)  95% CI [1.63, 2.52] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.55
- **task_completion**: 0.45
- **usefulness**: 0.17
- **polish**: 0.37

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — hin_Deva: 1.

## Tury bez oceny

- invalid_json: 1
