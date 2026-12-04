# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T163241Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.25**  (157 tur, 79 pytań; 95% CI [0.92, 1.61])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.71 (78 tur, 78 pytań)  95% CI [1.21, 2.24] |
| Tura 2 | 0.80 (79 tur, 79 pytań)  95% CI [0.48, 1.16] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.45, 2.30] |
| Matematyka | 1.76 (17 tur, 9 pytań)  95% CI [0.29, 3.56] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.35, 1.70] |
| Odgrywanie ról | 2.00 (20 tur, 10 pytań)  95% CI [1.05, 3.00] |
| Nauki ścisłe | 1.40 (20 tur, 10 pytań)  95% CI [0.75, 2.15] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.40, 3.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.84 (76 tur, 39 pytań)  95% CI [0.41, 1.36] |
| bez referencji | 1.63 (81 tur, 41 pytań)  95% CI [1.18, 2.10] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.48
- **task_completion**: 0.42
- **usefulness**: 0.15
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**86.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 135 | 86.0% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 14 | 8.9% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eng_Latn: 1, hin_Deva: 1.

## Tury bez oceny

- invalid_json: 3
