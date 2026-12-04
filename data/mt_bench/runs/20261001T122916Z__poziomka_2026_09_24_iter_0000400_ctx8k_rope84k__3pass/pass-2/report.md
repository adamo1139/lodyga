# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T122916Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.42**  (158 tur, 79 pytań; 95% CI [1.11, 1.74])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.84 (79 tur, 79 pytań)  95% CI [1.35, 2.35] |
| Tura 2 | 1.00 (79 tur, 79 pytań)  95% CI [0.71, 1.33] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 1.20 (20 tur, 10 pytań)  95% CI [0.45, 2.10] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.50, 1.65] |
| Matematyka | 0.94 (18 tur, 9 pytań)  95% CI [0.50, 1.39] |
| Wnioskowanie | 2.40 (20 tur, 10 pytań)  95% CI [1.35, 3.55] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [0.95, 2.55] |
| Nauki ścisłe | 1.30 (20 tur, 10 pytań)  95% CI [0.65, 1.95] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.55, 3.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.22 (77 tur, 39 pytań)  95% CI [0.81, 1.70] |
| bez referencji | 1.60 (81 tur, 41 pytań)  95% CI [1.20, 2.01] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.42
- **usefulness**: 0.15
- **polish**: 0.37

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.7% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — hun_Latn: 1, taq_Tfng: 1.

## Tury bez oceny

- invalid_json: 2
