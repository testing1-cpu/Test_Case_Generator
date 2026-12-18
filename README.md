# GemPundit Test Case Generator

A Claude skill that generates the GemPundit Shopify test case Excel workbook for any page, in the exact format of the bundled team template.

## Golden rule

The workbook is **never recreated by hand**. Claude writes a spec JSON, and `build_workbook.py` fills the bundled template. The structure, sizes, colours, merges and dropdowns stay identical every time.

## Workbook (4 sheets)

1. **Test Scenario**: S.NO, Category, REQ#ID, SCENARIO
2. **Test Cases (How to be Tested)**: Test Case ID, Title, Req ID, Section, Testing Mode, Description, Pre condition, Priority, Steps, Test Data, Expected result (columns A-K are filled; L-W are left for the tester)
3. **Requirement Traceability Matrix**: Requirement ID, Test Case ID, Status dropdown, Comments
4. **Screen resolution stats**: India / USA / UK device usage (reference data, untouched)

## How it works

1. Decide the URL. Steps always use the Shopify staging URL (`https://gempundit-in.myshopify.com/<path>`), even when the live page is used for analysis
2. Analyse the page: headings, forms, filters, tabs, popups, links, copy issues
3. Write the spec JSON (sections and test cases)
4. Run the build script
5. Verify row counts, dropdown values and the section breakdown

```bash
python scripts/build_workbook.py spec.json -o outputs/Shopify_Test_Case_<Page_Name>.xlsx
```

Use `--template <path>` if you have a newer template with the same 4 sheets.

## Writing rules

- Titles start with `Verify that ...`, one behaviour per case
- Section names must be real headings on the page
- Priority values: Immediate, Urgent, High, Normal, low
- Testing Mode defaults to `Mobile & Laptop & Tablet`; `Mobile` or `Laptop` only for device-specific behaviour
- Always-present blocks: Page Load / URL, GemPundit Directory, Footer, Browser, WhatsApp / Chat icon
- Interactive elements (filters, forms, calculators, tabs, popups) get full coverage

## Structure

```
gempundit-test-case-generator/
├── SKILL.md
├── assets/
│   └── GemPundit_Shopify_Test_Case_Template.xlsx
├── references/
│   └── section-checklists.md
└── scripts/
    └── build_workbook.py
```

## Requirements

- Python 3
- openpyxl
