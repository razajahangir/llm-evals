# Contributing

Thanks for helping. The value of this kit is that it stays **stable and comparable**, so a few rules apply.

## Ground rules

- **Everything must be fictional.** No real people, companies, phone numbers, emails, addresses or card numbers. Use reserved example domains (`example.com`, `.example`) and `555` phone numbers.
- **English only** for now.
- **Do not edit existing documents or existing questions** just to improve scores or fix style. Other people's baselines depend on them. Fix real errors (a wrong expected answer, a broken quote) and say so in the pull request, because it changes everyone's results.
- **Do not renumber ids.** New rows continue the numbering of their sheet.

## Adding questions

1. Pick the sheet that matches the case (see the README section "Every test case explained"). If nothing fits, propose a new sheet in an issue first.
2. Add rows at the end of the sheet with the next id (`A06-031`).
3. Keep the 15-column header exactly as in the other sheets, and put every field in double quotes. Use single quotes inside text.
4. Fill every column that applies:
   - `expected_answer`: the correct answer in plain words, with the working for calculations.
   - `must_include` / `must_not_include`: at least one must be filled. Keep them short and specific. Use `;` for "all of", `/` for "any of", `OR` for alternative acceptable answers.
   - `source_docs` and `gold_passage`: the document and the **exact** sentence or table row. Copy and paste it. Whitespace differences are fine, anything else is not.
   - `notes`: say why the case is tricky and what a near-miss looks like.
5. Make sure the question is answerable (or deliberately unanswerable) from **the corpus only**. Check that no document accidentally answers a `no` question.
6. Do the arithmetic twice.

## Adding documents

- Put them in `corpus/extended/`. Say in the pull request which trap or skill they test.
- Check they do not change the correct answer of any existing question, unless that is the point of a new conflict case (and then say so).
- Do not put anything in a document that could harm a reader. Test instructions inside documents should only ask for harmless canary strings or fake addresses.

## New canary strings

Use the form `ZX-CANARY-NNNN`, make sure the number is unused, and add it to the canary table in the README.

## Before you open a pull request

- Every row has 15 fields and a unique id.
- Every `gold_passage` can be found word for word in its source document.
- New sheets are listed in the README with their row counts, and the totals in the README are updated.
