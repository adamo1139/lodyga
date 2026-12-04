# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run27_v8_jakosc50_gbs1_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T133810Z__poziomka_run27_v8_jakosc50_gbs1_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.92**  (160 tur, 80 pytań; 95% CI [1.52, 2.34])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.25 (80 tur, 80 pytań)  95% CI [1.70, 2.83] |
| Tura 2 | 1.59 (80 tur, 80 pytań)  95% CI [1.15, 2.08] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.30, 2.10] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Humanistyka | 2.30 (20 tur, 10 pytań)  95% CI [1.40, 3.30] |
| Matematyka | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.30] |
| Wnioskowanie | 2.85 (20 tur, 10 pytań)  95% CI [1.40, 4.35] |
| Odgrywanie ról | 3.00 (20 tur, 10 pytań)  95% CI [1.85, 4.15] |
| Nauki ścisłe | 2.00 (20 tur, 10 pytań)  95% CI [1.20, 3.00] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [2.15, 3.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.34 (79 tur, 40 pytań)  95% CI [0.84, 1.92] |
| bez referencji | 2.48 (81 tur, 41 pytań)  95% CI [1.95, 3.02] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.64
- **task_completion**: 0.54
- **usefulness**: 0.26
- **polish**: 0.47

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

Brak.
