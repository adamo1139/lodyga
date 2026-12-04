# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_13_fusion_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T172505Z__poziomka_instruct_2026_10_13_fusion_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.08**  (160 tur, 80 pytań; 95% CI [1.69, 2.46])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.35 (80 tur, 80 pytań)  95% CI [1.82, 2.90] |
| Tura 2 | 1.80 (80 tur, 80 pytań)  95% CI [1.38, 2.26] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 1.35 (20 tur, 10 pytań)  95% CI [0.75, 2.00] |
| Humanistyka | 3.20 (20 tur, 10 pytań)  95% CI [2.20, 4.15] |
| Matematyka | 1.40 (20 tur, 10 pytań)  95% CI [0.65, 2.35] |
| Wnioskowanie | 2.00 (20 tur, 10 pytań)  95% CI [1.25, 2.75] |
| Odgrywanie ról | 3.55 (20 tur, 10 pytań)  95% CI [2.40, 4.55] |
| Nauki ścisłe | 1.80 (20 tur, 10 pytań)  95% CI [0.90, 2.75] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [2.15, 3.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.16 (79 tur, 40 pytań)  95% CI [0.80, 1.56] |
| bez referencji | 2.96 (81 tur, 41 pytań)  95% CI [2.45, 3.47] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.66
- **task_completion**: 0.59
- **usefulness**: 0.26
- **polish**: 0.56

## Odsetek odpowiedzi w języku polskim

**96.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 155 | 96.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

Brak.
