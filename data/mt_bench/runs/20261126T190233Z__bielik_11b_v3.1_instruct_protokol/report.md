# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_protokol · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T190233Z__bielik_11b_v3.1_instruct_protokol/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.30**  (158 tur, 80 pytań; 95% CI [6.79, 7.79])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.88 (78 tur, 78 pytań)  95% CI [7.26, 8.46] |
| Tura 2 | 6.72 (80 tur, 80 pytań)  95% CI [6.12, 7.31] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.45 (20 tur, 10 pytań)  95% CI [3.35, 7.55] |
| Ekstrakcja | 8.35 (20 tur, 10 pytań)  95% CI [7.15, 9.35] |
| Humanistyka | 7.60 (20 tur, 10 pytań)  95% CI [6.70, 8.50] |
| Matematyka | 8.53 (19 tur, 10 pytań)  95% CI [7.21, 9.58] |
| Wnioskowanie | 6.80 (20 tur, 10 pytań)  95% CI [5.05, 8.35] |
| Odgrywanie ról | 7.85 (20 tur, 10 pytań)  95% CI [6.85, 8.80] |
| Nauki ścisłe | 7.11 (19 tur, 10 pytań)  95% CI [6.53, 7.89] |
| Piśmiennictwo | 6.75 (20 tur, 10 pytań)  95% CI [5.75, 7.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.97 (77 tur, 40 pytań)  95% CI [6.10, 7.82] |
| bez referencji | 7.60 (81 tur, 41 pytań)  95% CI [7.09, 8.11] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.71
- **task_completion**: 2.28
- **usefulness**: 1.39
- **polish**: 0.92

## Odsetek odpowiedzi w języku polskim

**93.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 93.0% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 2
