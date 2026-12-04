# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T214355Z__poziomka_instruct_2026_09_30_4_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.91**  (158 tur, 79 pytań; 95% CI [0.67, 1.17])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.23 (79 tur, 79 pytań)  95% CI [0.85, 1.66] |
| Tura 2 | 0.59 (79 tur, 79 pytań)  95% CI [0.37, 0.84] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.30, 1.15] |
| Humanistyka | 1.55 (20 tur, 10 pytań)  95% CI [0.95, 2.20] |
| Matematyka | 0.72 (18 tur, 9 pytań)  95% CI [0.00, 1.83] |
| Wnioskowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 0.95] |
| Odgrywanie ról | 1.25 (20 tur, 10 pytań)  95% CI [0.70, 1.85] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.05] |
| Piśmiennictwo | 1.95 (20 tur, 10 pytań)  95% CI [1.10, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.42 (77 tur, 39 pytań)  95% CI [0.16, 0.76] |
| bez referencji | 1.38 (81 tur, 41 pytań)  95% CI [1.05, 1.74] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.40
- **task_completion**: 0.28
- **usefulness**: 0.09
- **polish**: 0.13

## Odsetek odpowiedzi w języku polskim

**90.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 90.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 12 | 7.6% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 2
