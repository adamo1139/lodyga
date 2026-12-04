# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T170159Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.96**  (160 tur, 80 pytań; 95% CI [0.70, 1.26])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.23 (80 tur, 80 pytań)  95% CI [0.82, 1.65] |
| Tura 2 | 0.70 (80 tur, 80 pytań)  95% CI [0.44, 0.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.35] |
| Humanistyka | 0.85 (20 tur, 10 pytań)  95% CI [0.35, 1.45] |
| Matematyka | 1.05 (20 tur, 10 pytań)  95% CI [0.40, 1.90] |
| Wnioskowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.05, 0.80] |
| Odgrywanie ról | 2.05 (20 tur, 10 pytań)  95% CI [0.90, 3.40] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 0.80] |
| Piśmiennictwo | 1.95 (20 tur, 10 pytań)  95% CI [1.25, 2.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.57 (79 tur, 40 pytań)  95% CI [0.33, 0.86] |
| bez referencji | 1.35 (81 tur, 41 pytań)  95% CI [0.93, 1.80] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.37
- **task_completion**: 0.29
- **usefulness**: 0.09
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**88.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 88.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 12 | 7.5% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

Brak.
