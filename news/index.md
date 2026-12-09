# Changelog

## marylandedu (development version)

- 2026-12-09: Added available MSDE data (raw files in
  `data-raw/extdata/`):
  - `msde_attendance`: 2026 attendance.
  - `msde_student_mobility`: 2025 and 2026 student mobility.
  - `md_nces_directory`: 2026 and 2027 school directories.
  - `msde_enrollment`: 2026 and 2027 enrollment by grade and by race.
- 2025-10-10: Updated `msde_attendance` (2024 and 2025),
  `msde_student_mobility` (2024), and `md_nces_directory` (2025) with
  recent MSDE data. Styled the MSDE data preparation code in
  `data-raw/msde.R` and updated documentation.
- 2025-07-03: Updated `msde_enrollment` to include 2024 and 2025
  enrollment by grade and by race. Tidied `DESCRIPTION` and updated
  documentation.
- 2024-02-22: Updated `msde_attendance`, `msde_student_mobility`, and
  `msde_enrollment` with 2023 attendance and mobility data and 2024
  enrollment by race. Updated `md_nces_directory` with the 2024 school
  directory.
- 2023-11-28: Added `md_nces_directory`, first with the 2023 NCES
  directory data and then expanded to cover 2003 onward. Fixed school
  number parsing for the directory data. Added package documentation and
  updated the README and `codemeta.json`.
- 2023-10-02: Added 2023 enrollment data to `msde_enrollment`.
- 2023-08-04: Set up a pkgdown site. Fixed a school name in
  `msde_enrollment`.
- 2023-02-11: Renamed the `school_type` column in `msde_attendance` to
  `grade_range`.

## marylandedu 0.1.0

- 2023-02-11: Initial package release with `msde_attendance`,
  `msde_enrollment`, `msde_student_mobility` (2003–2022), and the
  `lss_county_xwalk` crosswalk.
