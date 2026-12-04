# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run11_v6_gbs16_ctx16k_think_rep110 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T144852Z__poziomka_run11_v6_gbs16_ctx16k_think_rep110/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.09**  (158 tur, 80 pytań; 95% CI [0.83, 1.38])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.33 (78 tur, 78 pytań)  95% CI [0.95, 1.77] |
| Tura 2 | 0.86 (80 tur, 80 pytań)  95% CI [0.60, 1.16] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.90] |
| Humanistyka | 1.74 (19 tur, 10 pytań)  95% CI [0.78, 2.79] |
| Matematyka | 1.21 (19 tur, 10 pytań)  95% CI [0.50, 2.21] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.55] |
| Odgrywanie ról | 1.05 (20 tur, 10 pytań)  95% CI [0.35, 1.90] |
| Nauki ścisłe | 1.05 (20 tur, 10 pytań)  95% CI [0.60, 1.55] |
| Piśmiennictwo | 2.00 (20 tur, 10 pytań)  95% CI [1.20, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.76 (78 tur, 40 pytań)  95% CI [0.48, 1.09] |
| bez referencji | 1.43 (80 tur, 41 pytań)  95% CI [1.02, 1.85] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.35
- **task_completion**: 0.34
- **usefulness**: 0.10
- **polish**: 0.30

## Odsetek odpowiedzi w języku polskim

**81.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 128 | 81.0% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 19 | 12.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

- invalid_json: 2
