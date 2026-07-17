# Slot Game QA Framework v3

## Package contents

1. **Master Prompt** - use with the latest approved slot-game GDD and the Master Reference.
2. **Master Reference Test Strategy** - reusable structure and QA coverage standard.
3. **BonBon Factory Golden Strategy** - approved example output.
4. **BonBon Factory TestRail CSV** - approved hierarchy-aware import example.

## Standard workflow

1. Attach the latest approved GDD, supporting animation/rule documents, Master Prompt, and Master Reference.
2. Generate the Word Test Strategy first.
3. Review game-specific sections, feature combinations, edge cases, Complex Win Matrix, and QA Cheat Inventory.
4. Generate the TestRail CSV from the approved strategy.
5. Import the CSV using the **Sections Hierarchy** field.

## TestRail field mapping

| CSV column | TestRail field |
|---|---|
| Sections Hierarchy | Sections Hierarchy |
| Title | Title |
| Preconditions | Preconditions |
| Steps | Steps |
| Expected Result | Expected Result |
| Type | Type |
| Priority | Priority |
| References | References |

Do not map the helper columns: Case ID, Section, Main Section, Subsection, or Nested Subsection.

## CSV exclusions

The CSV excludes non-executable/reference sections: Complex Win Matrix, QA Cheat Inventory, Risk Areas, Requirements, Build Acceptance Criteria, Scope Exclusions/What We Are Not Covering, Design Feedback Verification, and Device Selection for Coverage.

## Approved formatting rules

- Number all sections and subsections.
- Place only QA cases under executable sections.
- Start every executable case with **Verify**.
- Keep negative cases under Generic Edge Cases.
- Keep Dashboard Tile, Loading and Intro Screen, Bet Up Screen, and Keypad Layout under SPK.
- Keep Challenges, Tournament, Millionaire Machine/Mission, and Top Bar under Container Feature Integration.
- Use a two-column **Complex Win Matrix** table: ID and Complex Win Combination.
- Use a two-column **QA Cheat Inventory** table with concise one-line entries.
