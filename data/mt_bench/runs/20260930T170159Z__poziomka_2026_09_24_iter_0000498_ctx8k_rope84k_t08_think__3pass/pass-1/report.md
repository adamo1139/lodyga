# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T170159Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.07**  (159 tur, 80 pytań; 95% CI [0.80, 1.36])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.37 (79 tur, 79 pytań)  95% CI [0.94, 1.85] |
| Tura 2 | 0.78 (80 tur, 80 pytań)  95% CI [0.49, 1.09] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.15, 1.00] |
| Humanistyka | 1.50 (20 tur, 10 pytań)  95% CI [0.75, 2.35] |
| Matematyka | 1.16 (19 tur, 10 pytań)  95% CI [0.33, 2.20] |
| Wnioskowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.75] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [0.95, 2.60] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.50, 2.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.69 (78 tur, 40 pytań)  95% CI [0.36, 1.09] |
| bez referencji | 1.43 (81 tur, 41 pytań)  95% CI [1.07, 1.81] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.43
- **task_completion**: 0.38
- **usefulness**: 0.10
- **polish**: 0.15

## Odsetek odpowiedzi w języku polskim

**81.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 130 | 81.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 18 | 11.3% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — nld_Latn: 1.

## Tury bez oceny

- invalid_json: 1
