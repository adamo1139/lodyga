# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T235242Z__poziomka_2026_09_24_iter_0000100_ctx8k_rope84k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.44**  (158 tur, 80 pytań; 95% CI [1.16, 1.74])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.66 (80 tur, 80 pytań)  95% CI [1.25, 2.09] |
| Tura 2 | 1.22 (78 tur, 78 pytań)  95% CI [0.94, 1.53] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 1.30 (20 tur, 10 pytań)  95% CI [0.65, 2.10] |
| Humanistyka | 1.60 (20 tur, 10 pytań)  95% CI [0.95, 2.30] |
| Matematyka | 1.53 (19 tur, 10 pytań)  95% CI [0.74, 2.37] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.50] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [0.90, 2.75] |
| Nauki ścisłe | 2.00 (20 tur, 10 pytań)  95% CI [1.35, 2.70] |
| Piśmiennictwo | 2.21 (19 tur, 10 pytań)  95% CI [1.35, 3.11] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.08 (78 tur, 40 pytań)  95% CI [0.73, 1.44] |
| bez referencji | 1.80 (80 tur, 41 pytań)  95% CI [1.41, 2.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.46
- **usefulness**: 0.12
- **polish**: 0.39

## Odsetek odpowiedzi w języku polskim

**92.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 92.4% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — deu_Latn: 1, eus_Latn: 1.

## Tury bez oceny

- invalid_json: 2
