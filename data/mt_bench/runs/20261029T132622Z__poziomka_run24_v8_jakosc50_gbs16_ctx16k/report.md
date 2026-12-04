# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run24_v8_jakosc50_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T132622Z__poziomka_run24_v8_jakosc50_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.44**  (160 tur, 80 pytań; 95% CI [2.02, 2.88])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.91 (80 tur, 80 pytań)  95% CI [2.35, 3.50] |
| Tura 2 | 1.96 (80 tur, 80 pytań)  95% CI [1.56, 2.38] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.55 (20 tur, 10 pytań)  95% CI [0.60, 2.75] |
| Ekstrakcja | 1.25 (20 tur, 10 pytań)  95% CI [0.55, 2.05] |
| Humanistyka | 3.00 (20 tur, 10 pytań)  95% CI [2.00, 4.00] |
| Matematyka | 1.50 (20 tur, 10 pytań)  95% CI [0.45, 2.90] |
| Wnioskowanie | 2.10 (20 tur, 10 pytań)  95% CI [1.20, 3.35] |
| Odgrywanie ról | 4.00 (20 tur, 10 pytań)  95% CI [2.85, 5.10] |
| Nauki ścisłe | 3.20 (20 tur, 10 pytań)  95% CI [2.45, 4.05] |
| Piśmiennictwo | 2.90 (20 tur, 10 pytań)  95% CI [1.90, 3.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.66 (79 tur, 40 pytań)  95% CI [1.15, 2.23] |
| bez referencji | 3.20 (81 tur, 41 pytań)  95% CI [2.67, 3.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.79
- **task_completion**: 0.66
- **usefulness**: 0.33
- **polish**: 0.66

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

Brak.
