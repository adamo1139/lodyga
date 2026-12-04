# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T213856Z__poziomka_instruct_2026_09_30_4_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.70**  (159 tur, 80 pytań; 95% CI [1.34, 2.09])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.98 (80 tur, 80 pytań)  95% CI [1.49, 2.50] |
| Tura 2 | 1.43 (79 tur, 79 pytań)  95% CI [1.10, 1.78] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.75] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.55] |
| Humanistyka | 2.40 (20 tur, 10 pytań)  95% CI [1.55, 3.35] |
| Matematyka | 0.70 (20 tur, 10 pytań)  95% CI [0.30, 1.10] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.70, 3.05] |
| Odgrywanie ról | 2.95 (19 tur, 10 pytań)  95% CI [1.58, 4.35] |
| Nauki ścisłe | 1.75 (20 tur, 10 pytań)  95% CI [0.95, 2.60] |
| Piśmiennictwo | 2.75 (20 tur, 10 pytań)  95% CI [1.80, 3.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.90 (79 tur, 40 pytań)  95% CI [0.56, 1.32] |
| bez referencji | 2.50 (80 tur, 41 pytań)  95% CI [2.00, 3.01] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.61
- **task_completion**: 0.50
- **usefulness**: 0.21
- **polish**: 0.39

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 1
