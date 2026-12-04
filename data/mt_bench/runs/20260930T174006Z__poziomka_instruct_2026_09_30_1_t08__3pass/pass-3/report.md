# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T174006Z__poziomka_instruct_2026_09_30_1_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.85**  (158 tur, 80 pytań; 95% CI [1.49, 2.25])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.00 (80 tur, 80 pytań)  95% CI [1.56, 2.46] |
| Tura 2 | 1.71 (78 tur, 78 pytań)  95% CI [1.27, 2.18] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.10, 2.05] |
| Humanistyka | 2.50 (20 tur, 10 pytań)  95% CI [1.65, 3.30] |
| Matematyka | 1.83 (18 tur, 10 pytań)  95% CI [0.90, 3.06] |
| Wnioskowanie | 2.20 (20 tur, 10 pytań)  95% CI [1.00, 4.05] |
| Odgrywanie ról | 2.65 (20 tur, 10 pytań)  95% CI [1.95, 3.55] |
| Nauki ścisłe | 1.65 (20 tur, 10 pytań)  95% CI [0.95, 2.40] |
| Piśmiennictwo | 2.65 (20 tur, 10 pytań)  95% CI [2.10, 3.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.35 (77 tur, 40 pytań)  95% CI [0.82, 2.00] |
| bez referencji | 2.33 (81 tur, 41 pytań)  95% CI [1.95, 2.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.65
- **task_completion**: 0.53
- **usefulness**: 0.22
- **polish**: 0.46

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 2
