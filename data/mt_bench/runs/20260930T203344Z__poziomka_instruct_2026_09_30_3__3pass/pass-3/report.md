# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T203344Z__poziomka_instruct_2026_09_30_3__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.49**  (158 tur, 80 pytań; 95% CI [1.16, 1.84])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.72 (79 tur, 79 pytań)  95% CI [1.29, 2.20] |
| Tura 2 | 1.25 (79 tur, 79 pytań)  95% CI [0.89, 1.68] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.45, 1.70] |
| Humanistyka | 1.60 (20 tur, 10 pytań)  95% CI [0.85, 2.40] |
| Matematyka | 1.39 (18 tur, 10 pytań)  95% CI [0.39, 3.00] |
| Wnioskowanie | 1.70 (20 tur, 10 pytań)  95% CI [0.70, 2.95] |
| Odgrywanie ról | 2.25 (20 tur, 10 pytań)  95% CI [1.30, 3.25] |
| Nauki ścisłe | 1.20 (20 tur, 10 pytań)  95% CI [0.70, 1.65] |
| Piśmiennictwo | 2.55 (20 tur, 10 pytań)  95% CI [1.80, 3.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.97 (77 tur, 40 pytań)  95% CI [0.53, 1.53] |
| bez referencji | 1.98 (81 tur, 41 pytań)  95% CI [1.57, 2.39] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.57
- **task_completion**: 0.43
- **usefulness**: 0.15
- **polish**: 0.34

## Odsetek odpowiedzi w języku polskim

**92.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 92.4% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

## Tury bez oceny

- invalid_json: 2
