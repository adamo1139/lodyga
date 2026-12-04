# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T235626Z__poziomka_2026_09_24_iter_0000100_ctx8k_rope84k_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.44**  (158 tur, 80 pytań; 95% CI [1.12, 1.77])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.86 (79 tur, 79 pytań)  95% CI [1.39, 2.37] |
| Tura 2 | 1.01 (79 tur, 79 pytań)  95% CI [0.72, 1.33] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 1.25 (20 tur, 10 pytań)  95% CI [0.90, 1.60] |
| Humanistyka | 2.00 (20 tur, 10 pytań)  95% CI [1.35, 2.70] |
| Matematyka | 0.67 (18 tur, 10 pytań)  95% CI [0.18, 1.32] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.40] |
| Odgrywanie ról | 3.25 (20 tur, 10 pytań)  95% CI [2.05, 4.55] |
| Nauki ścisłe | 1.05 (20 tur, 10 pytań)  95% CI [0.60, 1.55] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.45, 3.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.68 (77 tur, 40 pytań)  95% CI [0.43, 0.95] |
| bez referencji | 2.16 (81 tur, 41 pytań)  95% CI [1.69, 2.65] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.54
- **task_completion**: 0.43
- **usefulness**: 0.16
- **polish**: 0.30

## Odsetek odpowiedzi w języku polskim

**84.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 134 | 84.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 13 | 8.2% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

- invalid_json: 2
