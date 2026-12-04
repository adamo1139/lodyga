# Łodyga — wyniki (Łodyga 0.1)

- Model: lfm3_1.7b · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T174049Z__lfm3_1.7b/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.02**  (159 tur, 80 pytań; 95% CI [4.45, 5.59])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 5.44 (79 tur, 79 pytań)  95% CI [4.80, 6.10] |
| Tura 2 | 4.60 (80 tur, 80 pytań)  95% CI [3.92, 5.30] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.95 (20 tur, 10 pytań)  95% CI [5.55, 8.25] |
| Ekstrakcja | 5.85 (20 tur, 10 pytań)  95% CI [4.45, 7.30] |
| Humanistyka | 4.40 (20 tur, 10 pytań)  95% CI [3.35, 5.75] |
| Matematyka | 8.32 (19 tur, 10 pytań)  95% CI [7.16, 9.44] |
| Wnioskowanie | 4.35 (20 tur, 10 pytań)  95% CI [2.65, 6.05] |
| Odgrywanie ról | 3.50 (20 tur, 10 pytań)  95% CI [2.70, 4.25] |
| Nauki ścisłe | 3.45 (20 tur, 10 pytań)  95% CI [2.75, 4.35] |
| Piśmiennictwo | 3.50 (20 tur, 10 pytań)  95% CI [2.45, 4.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.04 (78 tur, 40 pytań)  95% CI [5.10, 6.95] |
| bez referencji | 4.04 (81 tur, 41 pytań)  95% CI [3.51, 4.59] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.87
- **task_completion**: 1.72
- **usefulness**: 0.99
- **polish**: 0.43

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.1% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — eng_Latn: 2, por_Latn: 1.

## Tury bez oceny

- invalid_json: 1
