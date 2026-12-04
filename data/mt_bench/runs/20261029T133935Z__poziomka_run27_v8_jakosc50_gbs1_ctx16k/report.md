# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run27_v8_jakosc50_gbs1_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T133935Z__poziomka_run27_v8_jakosc50_gbs1_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.96**  (158 tur, 80 pytań; 95% CI [1.61, 2.33])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.37 (79 tur, 79 pytań)  95% CI [1.82, 2.94] |
| Tura 2 | 1.54 (79 tur, 79 pytań)  95% CI [1.22, 1.92] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.79 (19 tur, 10 pytań)  95% CI [0.11, 1.58] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.45, 0.95] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.45, 3.40] |
| Matematyka | 1.42 (19 tur, 10 pytań)  95% CI [0.94, 1.94] |
| Wnioskowanie | 1.85 (20 tur, 10 pytań)  95% CI [0.85, 3.00] |
| Odgrywanie ról | 3.05 (20 tur, 10 pytań)  95% CI [1.90, 4.30] |
| Nauki ścisłe | 2.10 (20 tur, 10 pytań)  95% CI [1.30, 2.95] |
| Piśmiennictwo | 3.20 (20 tur, 10 pytań)  95% CI [2.45, 4.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.23 (77 tur, 40 pytań)  95% CI [0.88, 1.64] |
| bez referencji | 2.64 (81 tur, 41 pytań)  95% CI [2.14, 3.15] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.59
- **task_completion**: 0.56
- **usefulness**: 0.26
- **polish**: 0.55

## Odsetek odpowiedzi w języku polskim

**92.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 92.4% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — jpn_Jpan: 2.

## Tury bez oceny

- invalid_json: 2
