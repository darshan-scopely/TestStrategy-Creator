# TestRail CSV Rules
## Based on BonBon Factory TestRail Final Review CSV

## 1. Purpose
These rules define the required CSV structure for generating and importing slot-game test cases into TestRail. They are derived from the BonBon Factory TestRail CSV and should be reused for future games by replacing game-specific names, features, references, and case IDs.

## 2. Required Column Order
The CSV must contain exactly these columns in this order:

1. `Case ID`
2. `Sections Hierarchy`
3. `Section`
4. `Main Section`
5. `Subsection`
6. `Nested Subsection`
7. `Title`
8. `Preconditions`
9. `Steps`
10. `Expected Result`
11. `Type`
12. `Priority`
13. `References`

Do not rename, remove, reorder, or add columns unless the target TestRail project requires a separately approved mapping.

## 3. Column Rules

### Case ID
- Required and unique for every row.
- Use a game-specific prefix followed by a four-digit sequential number.
- Format: `<GAME_PREFIX>-0001`
- Example: `BBF-0001`
- IDs must have no duplicates or skipped formatting.
- Continue numbering sequentially through the complete suite.

### Sections Hierarchy
- Required.
- Contains the complete section path used to recreate the suite hierarchy.
- Separate each level with ` > `, including one space on both sides.
- One-level example: `6. Base Game`
- Two-level example: `7. BonBon Respins > 7.1 - Unlock Boosters`
- Three-level example: `11. Container Feature Integration > 11.1 - Challenges > 11.1.1 - General Checks`

### Section
- Required.
- Contains the lowest or most specific section in which the case belongs.
- For a main-section case, repeat the main section.
- For a subsection case, use the subsection.
- For a nested-subsection case, use the nested subsection.

### Main Section
- Required.
- Contains only the top-level numbered section.
- Example: `11. Container Feature Integration`

### Subsection
- Optional when the case belongs directly to the main section.
- Required for second-level hierarchy cases.
- Example: `11.1 - Challenges`
- Keep blank for direct main-section cases.

### Nested Subsection
- Optional.
- Required only for third-level hierarchy cases.
- Example: `11.1.7 - Seasonal Challenges - Bet N Tokens`
- Keep blank when no third level is used.

### Title
- Required.
- Must describe one independently verifiable behavior.
- Start with an action such as `Verify`, `Validate`, or `Confirm`; `Verify` is preferred for consistency.
- Mention the condition, feature, and expected behavior clearly.
- Avoid combining unrelated validations in one case.
- Keep titles unique wherever possible.
- Example: `Verify the Base Game uses a 5x3 reel grid.`

### Preconditions
- Required.
- State the environment, game availability, player/configuration state, and deterministic setup needs.
- Reusable base format:

  `<Game Name> is available in the QA environment with the required configuration, player state, and deterministic backend response or QA cheat.`

- Add case-specific preconditions only when they are essential and not already clear from the title or steps.

### Steps
- Required.
- Use numbered multiline steps inside a single CSV cell.
- Minimum recommended structure:

  `1. Configure the player, bet, reel state, feature state, and backend response required by the case.`

  `2. Launch <Game Name> and execute the described scenario.`

  `3. Observe gameplay, UI, animation, payout, state persistence, analytics, and backend data as applicable.`

- For complex cases, replace generic wording with exact actions, test data, trigger conditions, interruption points, and verification checkpoints.
- Each numbered step must be on a new line.

### Expected Result
- Required.
- Must directly correspond to the title and steps.
- State the observable successful outcome, not an instruction.
- Use clear present-tense wording.
- Avoid vague phrases such as `works fine`, `behaves correctly`, or `as expected` without defining the behavior.
- Do not introduce requirements that are absent from the title, GDD, test strategy, or approved specification.

### Type
- Required.
- Use only an approved value from this controlled list:
  - `Functional`
  - `Math / Payout`
  - `Analytics`
  - `Recovery / Network`
  - `Animation / UI`
  - `Integration`
  - `Audio`
  - `Performance`
- Select the single best primary type for each case.

### Priority
- Required.
- Approved values in the reference file:
  - `High`
  - `Medium`
- Use `High` for critical gameplay, payout, feature entry/exit, transaction, recovery, persistence, compliance, or blocking cases.
- Use `Medium` for standard functional, presentation, secondary integration, and non-blocking coverage.

### References
- Required.
- List the source documents used to create the case.
- Separate multiple references with a semicolon and a space.
- Example: `<Game Name> GDD; Final <Game Name> Test Strategy`
- Use the exact approved document titles consistently across the file.

## 4. Section Hierarchy Rules
- Number main sections sequentially: `1.`, `2.`, `3.`, and so on.
- Number subsections using the parent number: `6.1`, `6.2`, `6.3`.
- Number nested subsections using three levels: `11.1.1`, `11.1.2`.
- Use a period after main-section numbers and a hyphen after subsection numbers, matching the reference format.
- All cases belonging to the same hierarchy path must be placed together in consecutive rows.
- Do not mix cases from different sections within the same block.
- `Sections Hierarchy`, `Section`, `Main Section`, `Subsection`, and `Nested Subsection` must agree with one another.

### Hierarchy Mapping Examples

| Case Location | Sections Hierarchy | Section | Main Section | Subsection | Nested Subsection |
|---|---|---|---|---|---|
| Main section | `6. Base Game` | `6. Base Game` | `6. Base Game` | blank | blank |
| Subsection | `7. BonBon Respins > 7.1 - Unlock Boosters` | `7.1 - Unlock Boosters` | `7. BonBon Respins` | `7.1 - Unlock Boosters` | blank |
| Nested subsection | `11. Container Feature Integration > 11.1 - Challenges > 11.1.1 - General Checks` | `11.1.1 - General Checks` | `11. Container Feature Integration` | `11.1 - Challenges` | `11.1.1 - General Checks` |

## 5. Test Case Format Rules
Each CSV row represents one TestRail test case.

A complete case must include:
- One unique Case ID.
- One valid hierarchy path.
- One atomic verification title.
- Complete preconditions.
- Numbered execution steps.
- A measurable expected result.
- One approved type.
- One approved priority.
- At least one source reference.

### Recommended Title Pattern
`Verify <feature/condition> <expected behavior>.`

### Recommended Case Design
- One primary objective per row.
- Split different configurations, game modes, trigger sources, or outcomes into separate cases when they can fail independently.
- Use separate cases for positive, negative, boundary, recovery, persistence, analytics, payout, and integration behavior.
- Include exact values, combinations, symbol counts, bet states, feature states, and timing conditions when applicable.
- Preserve game-specific terminology exactly as approved in the GDD.

## 6. CSV Formatting Requirements
- File format: `.csv`
- Encoding: UTF-8 with BOM is recommended for compatibility with Excel and special characters.
- Delimiter: comma.
- Text qualifier: double quotation mark.
- Any cell containing commas, line breaks, semicolons, apostrophes, or double quotes must be correctly CSV-quoted.
- Escape a double quote inside a field by doubling it: `""`.
- Preserve line breaks inside `Steps` cells.
- Do not use formulas, merged cells, styling, hidden rows, or multiple worksheets.
- Do not leave blank rows between cases.
- Do not include notes above the header row.
- The first row must be the exact header row.

## 7. TestRail Import Requirements
Before importing:
1. Create or select the correct TestRail project, suite, and test-case template.
2. Confirm that TestRail custom fields exist for all columns that need mapping, especially `Case ID`, hierarchy fields, `Type`, `Priority`, and `References`.
3. Confirm that every controlled value in `Type` and `Priority` already exists in the destination project or map it to the corresponding TestRail value.
4. Use `Sections Hierarchy` as the source for recreating section paths when supported by the importer.
5. Map `Title` to the TestRail case title field.
6. Map `Preconditions`, `Steps`, and `Expected Result` to the matching case-template fields.
7. Map `References` to the References field or the approved custom reference field.
8. Treat `Case ID` as an external/custom identifier unless importing into an existing case-update workflow.
9. Run a small trial import first, using cases from one main section, one subsection, and one nested subsection.
10. Verify hierarchy, multiline steps, special characters, types, priorities, and references after the trial import before importing the full file.

## 8. Pre-Import Validation Checklist
- Header contains all 13 required columns in the correct order.
- Every row has exactly 13 fields.
- All Case IDs are unique and follow the approved prefix-number format.
- Case IDs are sequential.
- No required field is blank.
- Hierarchy paths use ` > ` consistently.
- Main, subsection, and nested-subsection values match the hierarchy path.
- Titles are atomic, clear, and preferably unique.
- Steps are numbered and contain valid line breaks.
- Expected results are observable and aligned with each title.
- Type values use only the approved controlled list.
- Priority values are only `High` or `Medium`, unless the project approves more values.
- References use exact document names and consistent separators.
- No blank rows, malformed quotes, or extra commas exist.
- File opens correctly in both a CSV reader and the TestRail import preview.

## 9. Game Conversion Rules
When adapting the BonBon Factory structure to another game:
- Replace `BBF` with the approved game prefix.
- Replace `BonBon Factory` with the new game name.
- Replace game-specific main sections and subsections with features from the new GDD.
- Retain applicable generic sections such as payout, analytics, network, gesture, gifted spins, math, performance, audio, localization, token validation, and win-tier validation.
- Remove BonBon-specific features that do not exist in the new game.
- Add all new game mechanics, variants, nested features, configurations, and integration points.
- Update the References field to the new GDD and final test strategy names.
- Restart Case ID numbering at `0001` unless the project requires continuation.

## 10. Quality Note From the Reference File
The reference CSV is structurally consistent, but generated cases should still receive a grammar and specificity review. Expected results must avoid duplicated wording such as `The the`, and generic steps should be replaced with detailed execution steps wherever the case requires a precise trigger or validation method.
