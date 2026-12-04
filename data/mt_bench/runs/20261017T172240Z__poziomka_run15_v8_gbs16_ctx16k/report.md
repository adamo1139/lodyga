# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run15_v8_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261017T172240Z__poziomka_run15_v8_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.28**  (159 tur, 80 pytań; 95% CI [1.84, 2.74])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.57 (79 tur, 79 pytań)  95% CI [2.00, 3.19] |
| Tura 2 | 1.99 (80 tur, 80 pytań)  95% CI [1.55, 2.45] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.20, 2.15] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.30, 1.50] |
| Humanistyka | 3.30 (20 tur, 10 pytań)  95% CI [2.25, 4.35] |
| Matematyka | 2.32 (19 tur, 10 pytań)  95% CI [0.68, 4.47] |
| Wnioskowanie | 1.40 (20 tur, 10 pytań)  95% CI [0.75, 2.15] |
| Odgrywanie ról | 3.40 (20 tur, 10 pytań)  95% CI [2.40, 4.45] |
| Nauki ścisłe | 2.75 (20 tur, 10 pytań)  95% CI [2.00, 3.70] |
| Piśmiennictwo | 3.20 (20 tur, 10 pytań)  95% CI [2.30, 4.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.45 (78 tur, 40 pytań)  95% CI [0.90, 2.14] |
| bez referencji | 3.07 (81 tur, 41 pytań)  95% CI [2.57, 3.58] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.74
- **task_completion**: 0.64
- **usefulness**: 0.30
- **polish**: 0.61

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

## Tury bez oceny

- invalid_json: 1
