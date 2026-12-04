# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run22_baza_jakosc50_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261026T102547Z__poziomka_run22_baza_jakosc50_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.01**  (156 tur, 79 pytań; 95% CI [1.62, 2.43])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.30 (77 tur, 77 pytań)  95% CI [1.79, 2.84] |
| Tura 2 | 1.72 (79 tur, 79 pytań)  95% CI [1.34, 2.13] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.15] |
| Humanistyka | 2.70 (20 tur, 10 pytań)  95% CI [1.75, 3.65] |
| Matematyka | 1.22 (18 tur, 10 pytań)  95% CI [0.74, 1.87] |
| Wnioskowanie | 1.85 (20 tur, 10 pytań)  95% CI [1.15, 2.65] |
| Odgrywanie ról | 4.05 (20 tur, 10 pytań)  95% CI [2.60, 5.30] |
| Nauki ścisłe | 2.06 (18 tur, 9 pytań)  95% CI [1.33, 3.06] |
| Piśmiennictwo | 3.15 (20 tur, 10 pytań)  95% CI [2.25, 4.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.07 (75 tur, 39 pytań)  95% CI [0.77, 1.41] |
| bez referencji | 2.88 (81 tur, 41 pytań)  95% CI [2.28, 3.48] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.69
- **task_completion**: 0.54
- **usefulness**: 0.24
- **polish**: 0.54

## Odsetek odpowiedzi w języku polskim

**94.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 94.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 4
