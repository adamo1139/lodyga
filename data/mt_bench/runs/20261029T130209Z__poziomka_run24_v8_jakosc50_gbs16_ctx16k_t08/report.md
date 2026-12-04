# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run24_v8_jakosc50_gbs16_ctx16k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T130209Z__poziomka_run24_v8_jakosc50_gbs16_ctx16k_t08/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.14**  (159 tur, 80 pytań; 95% CI [1.76, 2.53])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.35 (79 tur, 79 pytań)  95% CI [1.82, 2.92] |
| Tura 2 | 1.93 (80 tur, 80 pytań)  95% CI [1.49, 2.39] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.20, 1.95] |
| Ekstrakcja | 1.11 (19 tur, 10 pytań)  95% CI [0.39, 2.21] |
| Humanistyka | 3.25 (20 tur, 10 pytań)  95% CI [2.50, 3.90] |
| Matematyka | 1.25 (20 tur, 10 pytań)  95% CI [0.70, 1.90] |
| Wnioskowanie | 1.95 (20 tur, 10 pytań)  95% CI [1.25, 2.90] |
| Odgrywanie ról | 3.25 (20 tur, 10 pytań)  95% CI [2.05, 4.50] |
| Nauki ścisłe | 2.35 (20 tur, 10 pytań)  95% CI [1.35, 3.35] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [2.25, 3.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.41 (79 tur, 40 pytań)  95% CI [0.97, 1.90] |
| bez referencji | 2.86 (80 tur, 41 pytań)  95% CI [2.36, 3.35] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.65
- **task_completion**: 0.58
- **usefulness**: 0.29
- **polish**: 0.61

## Odsetek odpowiedzi w języku polskim

**87.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 139 | 87.4% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 16 | 10.1% |

Wykryte inne języki — fas_Arab: 2.

## Tury bez oceny

- invalid_json: 1
