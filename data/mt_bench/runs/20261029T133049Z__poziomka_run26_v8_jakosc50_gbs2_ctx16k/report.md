# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run26_v8_jakosc50_gbs2_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T133049Z__poziomka_run26_v8_jakosc50_gbs2_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.14**  (159 tur, 80 pytań; 95% CI [1.78, 2.51])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.66 (80 tur, 80 pytań)  95% CI [2.11, 3.24] |
| Tura 2 | 1.61 (79 tur, 79 pytań)  95% CI [1.27, 1.97] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.25, 1.90] |
| Ekstrakcja | 1.45 (20 tur, 10 pytań)  95% CI [0.55, 2.55] |
| Humanistyka | 3.00 (20 tur, 10 pytań)  95% CI [2.25, 3.70] |
| Matematyka | 1.84 (19 tur, 10 pytań)  95% CI [1.00, 2.74] |
| Wnioskowanie | 2.00 (20 tur, 10 pytań)  95% CI [1.00, 3.20] |
| Odgrywanie ról | 3.30 (20 tur, 10 pytań)  95% CI [2.30, 4.40] |
| Nauki ścisłe | 2.25 (20 tur, 10 pytań)  95% CI [1.40, 3.15] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.75, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.41 (78 tur, 40 pytań)  95% CI [0.99, 1.89] |
| bez referencji | 2.84 (81 tur, 41 pytań)  95% CI [2.38, 3.30] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.67
- **task_completion**: 0.58
- **usefulness**: 0.30
- **polish**: 0.59

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

## Tury bez oceny

- invalid_json: 1
