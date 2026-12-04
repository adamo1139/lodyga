# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223453Z__poziomka_instruct_2026_09_30_5_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.70**  (158 tur, 80 pytań; 95% CI [1.39, 2.04])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.96 (79 tur, 79 pytań)  95% CI [1.53, 2.41] |
| Tura 2 | 1.44 (79 tur, 79 pytań)  95% CI [1.10, 1.80] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.05] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Humanistyka | 2.90 (20 tur, 10 pytań)  95% CI [2.10, 3.80] |
| Matematyka | 1.28 (18 tur, 10 pytań)  95% CI [0.50, 2.21] |
| Wnioskowanie | 1.25 (20 tur, 10 pytań)  95% CI [0.60, 1.95] |
| Odgrywanie ról | 2.20 (20 tur, 10 pytań)  95% CI [1.40, 3.00] |
| Nauki ścisłe | 1.85 (20 tur, 10 pytań)  95% CI [1.15, 2.55] |
| Piśmiennictwo | 2.90 (20 tur, 10 pytań)  95% CI [2.05, 3.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.95 (77 tur, 40 pytań)  95% CI [0.65, 1.29] |
| bez referencji | 2.42 (81 tur, 41 pytań)  95% CI [1.99, 2.86] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.56
- **task_completion**: 0.49
- **usefulness**: 0.22
- **polish**: 0.44

## Odsetek odpowiedzi w języku polskim

**96.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 96.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

## Tury bez oceny

- invalid_json: 2
