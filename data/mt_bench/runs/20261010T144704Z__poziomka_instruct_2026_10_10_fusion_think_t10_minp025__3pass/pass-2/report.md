# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_think_t10_minp025 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T144704Z__poziomka_instruct_2026_10_10_fusion_think_t10_minp025__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.18**  (158 tur, 80 pytań; 95% CI [0.88, 1.53])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.76 (80 tur, 80 pytań)  95% CI [1.23, 2.35] |
| Tura 2 | 0.59 (78 tur, 78 pytań)  95% CI [0.37, 0.85] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.40, 0.80] |
| Humanistyka | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.30] |
| Matematyka | 1.79 (19 tur, 10 pytań)  95% CI [0.82, 2.90] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.25, 1.90] |
| Odgrywanie ról | 1.37 (19 tur, 10 pytań)  95% CI [0.67, 2.11] |
| Nauki ścisłe | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.55] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [1.90, 4.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.82 (78 tur, 40 pytań)  95% CI [0.45, 1.24] |
| bez referencji | 1.54 (80 tur, 41 pytań)  95% CI [1.10, 2.04] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.46
- **task_completion**: 0.35
- **usefulness**: 0.15
- **polish**: 0.22

## Odsetek odpowiedzi w języku polskim

**65.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 103 | 65.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 42 | 26.6% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

## Tury bez oceny

- invalid_json: 2
