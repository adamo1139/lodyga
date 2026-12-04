# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_ctx16k_rope640k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T012310Z__poziomka_instruct_2026_09_30_7_ctx16k_rope640k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.64**  (158 tur, 80 pytań; 95% CI [1.31, 1.97])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.92 (78 tur, 78 pytań)  95% CI [1.50, 2.37] |
| Tura 2 | 1.36 (80 tur, 80 pytań)  95% CI [1.01, 1.76] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.60] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.25, 1.65] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.55, 3.45] |
| Matematyka | 0.72 (18 tur, 10 pytań)  95% CI [0.25, 1.28] |
| Wnioskowanie | 1.50 (20 tur, 10 pytań)  95% CI [0.75, 2.50] |
| Odgrywanie ról | 2.75 (20 tur, 10 pytań)  95% CI [1.70, 3.75] |
| Nauki ścisłe | 1.60 (20 tur, 10 pytań)  95% CI [1.25, 2.05] |
| Piśmiennictwo | 2.85 (20 tur, 10 pytań)  95% CI [2.10, 3.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.92 (77 tur, 40 pytań)  95% CI [0.61, 1.31] |
| bez referencji | 2.32 (81 tur, 41 pytań)  95% CI [1.88, 2.78] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.56
- **task_completion**: 0.48
- **usefulness**: 0.19
- **polish**: 0.41

## Odsetek odpowiedzi w języku polskim

**93.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 93.0% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

## Tury bez oceny

- invalid_json: 2
