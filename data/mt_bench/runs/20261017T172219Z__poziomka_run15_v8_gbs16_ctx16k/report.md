# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run15_v8_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261017T172219Z__poziomka_run15_v8_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.16**  (159 tur, 80 pytań; 95% CI [1.80, 2.52])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.36 (80 tur, 80 pytań)  95% CI [1.88, 2.90] |
| Tura 2 | 1.95 (79 tur, 79 pytań)  95% CI [1.56, 2.37] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.40] |
| Ekstrakcja | 1.05 (20 tur, 10 pytań)  95% CI [0.45, 1.85] |
| Humanistyka | 3.05 (20 tur, 10 pytań)  95% CI [2.35, 3.90] |
| Matematyka | 1.60 (20 tur, 10 pytań)  95% CI [0.80, 2.65] |
| Wnioskowanie | 2.00 (20 tur, 10 pytań)  95% CI [1.05, 3.10] |
| Odgrywanie ról | 3.47 (19 tur, 10 pytań)  95% CI [2.56, 4.30] |
| Nauki ścisłe | 2.25 (20 tur, 10 pytań)  95% CI [1.45, 3.10] |
| Piśmiennictwo | 3.10 (20 tur, 10 pytań)  95% CI [2.15, 4.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.43 (79 tur, 40 pytań)  95% CI [1.03, 1.88] |
| bez referencji | 2.88 (80 tur, 41 pytań)  95% CI [2.39, 3.36] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.66
- **task_completion**: 0.60
- **usefulness**: 0.27
- **polish**: 0.63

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
