# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T120709Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.85**  (159 tur, 80 pytań; 95% CI [0.61, 1.11])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.18 (79 tur, 79 pytań)  95% CI [0.77, 1.65] |
| Tura 2 | 0.53 (80 tur, 80 pytań)  95% CI [0.34, 0.74] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.15, 2.00] |
| Humanistyka | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.65] |
| Matematyka | 0.84 (19 tur, 10 pytań)  95% CI [0.45, 1.22] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.40] |
| Odgrywanie ról | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.20] |
| Nauki ścisłe | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.65] |
| Piśmiennictwo | 1.60 (20 tur, 10 pytań)  95% CI [0.90, 2.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.73 (78 tur, 40 pytań)  95% CI [0.43, 1.08] |
| bez referencji | 0.96 (81 tur, 41 pytań)  95% CI [0.62, 1.35] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.29
- **task_completion**: 0.25
- **usefulness**: 0.06
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**79.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 126 | 79.2% |
| inny język | 8 | 5.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 18 | 11.3% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — cmn_Hans: 1, cmn_Hant: 1, deu_Latn: 1, epo_Latn: 1, hat_Latn: 1, hne_Deva: 1, kaz_Cyrl: 1, mag_Deva: 1.

## Tury bez oceny

- invalid_json: 1
