# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T170159Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.22**  (159 tur, 80 pytań; 95% CI [0.92, 1.55])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.59 (80 tur, 80 pytań)  95% CI [1.11, 2.11] |
| Tura 2 | 0.85 (79 tur, 79 pytań)  95% CI [0.57, 1.16] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.00, 1.85] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.25, 1.60] |
| Humanistyka | 1.50 (20 tur, 10 pytań)  95% CI [0.75, 2.30] |
| Matematyka | 0.95 (19 tur, 10 pytań)  95% CI [0.11, 2.05] |
| Wnioskowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.15, 0.45] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [1.05, 2.60] |
| Nauki ścisłe | 1.00 (20 tur, 10 pytań)  95% CI [0.35, 1.75] |
| Piśmiennictwo | 2.70 (20 tur, 10 pytań)  95% CI [2.00, 3.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.63 (78 tur, 40 pytań)  95% CI [0.29, 1.06] |
| bez referencji | 1.79 (81 tur, 41 pytań)  95% CI [1.39, 2.20] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.45
- **task_completion**: 0.38
- **usefulness**: 0.16
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**85.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 136 | 85.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 15 | 9.4% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 1
