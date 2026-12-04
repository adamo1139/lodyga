# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T123403Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.05**  (159 tur, 80 pytań; 95% CI [0.81, 1.32])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.42 (79 tur, 79 pytań)  95% CI [1.01, 1.87] |
| Tura 2 | 0.69 (80 tur, 80 pytań)  95% CI [0.46, 0.94] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 1.15 (20 tur, 10 pytań)  95% CI [0.45, 2.05] |
| Humanistyka | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.10] |
| Matematyka | 0.89 (19 tur, 10 pytań)  95% CI [0.44, 1.35] |
| Wnioskowanie | 1.15 (20 tur, 10 pytań)  95% CI [0.50, 2.10] |
| Odgrywanie ról | 1.30 (20 tur, 10 pytań)  95% CI [0.75, 1.90] |
| Nauki ścisłe | 1.05 (20 tur, 10 pytań)  95% CI [0.60, 1.50] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.45, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.72 (78 tur, 40 pytań)  95% CI [0.45, 1.05] |
| bez referencji | 1.37 (81 tur, 41 pytań)  95% CI [1.00, 1.76] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.35
- **task_completion**: 0.33
- **usefulness**: 0.10
- **polish**: 0.26

## Odsetek odpowiedzi w języku polskim

**83.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 133 | 83.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 16 | 10.1% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 1
