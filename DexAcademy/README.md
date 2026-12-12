# DexAcademy data

This directory contains the data files used by the DexAcademy university-admission information and estimation project.

## Folder map

- `catalog/universities.csv`: PTN/PTKIN directory.
- `catalog/programs.csv`: study-program catalogue linked by `university_id`.
- `admissions/capacities.csv`: admission capacity by programme, selection route and year.
- `benchmarks/`: historical benchmark and third-party estimates for SNBP/SNBT.

## Import order

1. `catalog/universities.csv`
2. `catalog/programs.csv`
3. `admissions/capacities.csv`
4. Benchmark CSV files from `benchmarks/` into `admission_benchmarks`.

Check the target Supabase table's column definitions before import. Benchmark files include `id`, `university_id`, `program_id`, `year`, `route`, `type`, `value`, `scale`, `source_url`, `source_category`, `retrieved_at`, `verification` and `notes` fields.

## Benchmark interpretation

- SNPMB does not publish an official per-programme passing-grade or report-card cutoff database. Values labelled `estimated_passing_grade` are estimates from third-party websites, not official minimum scores or actual admitted-student averages.
- `value` in SNBP files is an estimated report-card average on a 0-100 scale. It is not a probability of acceptance.
- SNBT values use the scale declared in each row. Do not compare scores unless the score scales and examination year are compatible.
- Third-party estimates remain `pending` and should not be presented as official/verified values. Keep the source attribution and disclaimer in the user interface.
- Blank or unavailable source values are intentionally not fabricated.

## New coverage extension

`benchmarks/snbp-benchmarks-gap-fill.csv` adds source-backed SNBP estimates not found in the existing SNBP benchmark files at the time of generation. The file was deduplicated by `university_id + program_id + year + route + type`. All added rows are third-party estimates and remain pending verification.

## Source provenance

Each benchmark row includes the original article URL and a short methodology note. Sources include CekKuliah pages for ITB, PNJ, PNB, PENS, POLINES, POLIBAN, UTU, UNTAD, UIN Banten, UIN Malang, UIN Mataram and PNP. These publishers describe their figures as predictions/estimates; some describe a normal-distribution simulation using capacity, applicant competition and survey inputs. The original source, year and explanation remain in each row.
