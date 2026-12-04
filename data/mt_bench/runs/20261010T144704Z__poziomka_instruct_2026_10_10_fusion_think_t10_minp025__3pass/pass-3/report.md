# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_think_t10_minp025 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T144704Z__poziomka_instruct_2026_10_10_fusion_think_t10_minp025__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.16**  (158 tur, 80 pytań; 95% CI [0.86, 1.49])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.68 (79 tur, 79 pytań)  95% CI [1.15, 2.27] |
| Tura 2 | 0.63 (79 tur, 79 pytań)  95% CI [0.42, 0.87] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.11 (19 tur, 10 pytań)  95% CI [0.00, 0.32] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.50, 2.10] |
| Matematyka | 2.00 (19 tur, 10 pytań)  95% CI [0.84, 3.22] |
| Wnioskowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.50, 1.75] |
| Odgrywanie ról | 1.30 (20 tur, 10 pytań)  95% CI [0.75, 1.90] |
| Nauki ścisłe | 0.95 (20 tur, 10 pytań)  95% CI [0.35, 1.65] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.35, 3.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (77 tur, 40 pytań)  95% CI [0.47, 1.32] |
| bez referencji | 1.43 (81 tur, 41 pytań)  95% CI [1.02, 1.91] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.37
- **task_completion**: 0.41
- **usefulness**: 0.14
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**65.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 103 | 65.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 46 | 29.1% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eng_Latn: 1.

## Tury bez oceny

- invalid_json: 2
