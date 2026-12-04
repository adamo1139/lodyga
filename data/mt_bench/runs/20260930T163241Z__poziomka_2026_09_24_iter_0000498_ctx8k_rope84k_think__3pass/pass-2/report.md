# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T163241Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.18**  (157 tur, 79 pytań; 95% CI [0.91, 1.47])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.38 (78 tur, 78 pytań)  95% CI [1.01, 1.79] |
| Tura 2 | 0.97 (79 tur, 79 pytań)  95% CI [0.68, 1.32] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.21 (19 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.30] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [0.80, 2.60] |
| Matematyka | 0.89 (18 tur, 9 pytań)  95% CI [0.39, 1.50] |
| Wnioskowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 1.00] |
| Odgrywanie ról | 1.85 (20 tur, 10 pytań)  95% CI [0.85, 3.00] |
| Nauki ścisłe | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.25] |
| Piśmiennictwo | 2.55 (20 tur, 10 pytań)  95% CI [1.75, 3.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.58 (76 tur, 39 pytań)  95% CI [0.38, 0.81] |
| bez referencji | 1.74 (81 tur, 41 pytań)  95% CI [1.30, 2.23] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.43
- **task_completion**: 0.33
- **usefulness**: 0.11
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**82.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 130 | 82.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 16 | 10.2% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 3
