# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T174006Z__poziomka_instruct_2026_09_30_1_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.59**  (159 tur, 80 pytań; 95% CI [1.24, 1.97])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.82 (80 tur, 80 pytań)  95% CI [1.38, 2.31] |
| Tura 2 | 1.35 (79 tur, 79 pytań)  95% CI [1.00, 1.75] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.60] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.35] |
| Humanistyka | 2.00 (20 tur, 10 pytań)  95% CI [1.00, 3.10] |
| Matematyka | 1.65 (20 tur, 10 pytań)  95% CI [0.55, 3.00] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.55, 1.55] |
| Odgrywanie ról | 3.21 (19 tur, 10 pytań)  95% CI [1.88, 4.60] |
| Nauki ścisłe | 1.45 (20 tur, 10 pytań)  95% CI [0.90, 2.05] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.70, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.91 (79 tur, 40 pytań)  95% CI [0.56, 1.34] |
| bez referencji | 2.26 (80 tur, 41 pytań)  95% CI [1.75, 2.80] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.57
- **task_completion**: 0.48
- **usefulness**: 0.18
- **polish**: 0.36

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 95.6% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

Wykryte inne języki — cmn_Hant: 1, deu_Latn: 1.

## Tury bez oceny

- invalid_json: 1
