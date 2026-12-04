# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T162811Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.49**  (160 tur, 80 pytań; 95% CI [1.17, 1.82])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.77 (80 tur, 80 pytań)  95% CI [1.29, 2.29] |
| Tura 2 | 1.20 (80 tur, 80 pytań)  95% CI [0.85, 1.61] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.90] |
| Humanistyka | 1.45 (20 tur, 10 pytań)  95% CI [0.65, 2.35] |
| Matematyka | 1.55 (20 tur, 10 pytań)  95% CI [0.60, 2.65] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.80, 2.90] |
| Odgrywanie ról | 2.75 (20 tur, 10 pytań)  95% CI [1.75, 3.70] |
| Nauki ścisłe | 1.20 (20 tur, 10 pytań)  95% CI [0.65, 1.80] |
| Piśmiennictwo | 2.40 (20 tur, 10 pytań)  95% CI [1.75, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.06 (79 tur, 40 pytań)  95% CI [0.66, 1.54] |
| bez referencji | 1.90 (81 tur, 41 pytań)  95% CI [1.46, 2.35] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.55
- **task_completion**: 0.42
- **usefulness**: 0.14
- **polish**: 0.38

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.1% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — deu_Latn: 1, lmo_Latn: 1, oci_Latn: 1, yue_Hant: 1.

## Tury bez oceny

Brak.
