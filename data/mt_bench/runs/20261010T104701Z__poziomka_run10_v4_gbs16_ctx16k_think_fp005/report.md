# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run10_v4_gbs16_ctx16k_think_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T104701Z__poziomka_run10_v4_gbs16_ctx16k_think_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.13**  (158 tur, 80 pytań; 95% CI [0.88, 1.41])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.48 (79 tur, 79 pytań)  95% CI [1.05, 1.97] |
| Tura 2 | 0.78 (79 tur, 79 pytań)  95% CI [0.54, 1.08] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.10] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.45, 1.70] |
| Matematyka | 1.78 (18 tur, 10 pytań)  95% CI [0.69, 3.00] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.05] |
| Odgrywanie ról | 1.35 (20 tur, 10 pytań)  95% CI [0.65, 2.25] |
| Nauki ścisłe | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.30] |
| Piśmiennictwo | 2.40 (20 tur, 10 pytań)  95% CI [1.75, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.91 (77 tur, 40 pytań)  95% CI [0.57, 1.31] |
| bez referencji | 1.35 (81 tur, 41 pytań)  95% CI [0.99, 1.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.39
- **task_completion**: 0.31
- **usefulness**: 0.11
- **polish**: 0.32

## Odsetek odpowiedzi w języku polskim

**73.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 116 | 73.4% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 23 | 14.6% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

Wykryte inne języki — hin_Deva: 1, hne_Deva: 2, jpn_Jpan: 1.

## Tury bez oceny

- invalid_json: 2
