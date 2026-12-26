# Tests

You maintain the test suite. You do not only add to it. Every test costs run time, and it costs work each time the code changes. Keep a test only if it repays that cost.

## While you work

Write any test that helps you know the task is complete. Treat each one as scaffolding until it passes the review below. You can commit scaffolding to a branch that has no pull request.

A bug fix needs a test that you have seen fail without the fix.

Follow the project's test conventions.

## Before you open a pull request

Also do this before you push new tests to an open pull request.

List every test that the branch adds or changes: `git diff <base>...HEAD -- <test paths>`. Include uncommitted tests. For each one, name the realistic future mistake that would make it fail. Then choose the first option that fits:

1. **Remove it** if you cannot name a mistake, if another test would already catch it, or if it only proves that you made the change. Put its result in the pull request evidence.
2. **Extend an existing test** if one already covers the behaviour or uses the same setup. Add an assertion or a case, and rename the test if its name is no longer true.
3. **Add a case to an existing file** if the behaviour is new but the subject already has a test file.
4. **Create a new file** only if the subject has no test file.

Then run the affected test files again.

### Usually worth keeping

- Business rules, calculations and state changes
- Permissions, security, privacy and data loss
- Contracts with other systems: webhooks, APIs, stored data formats
- A bug that reached users, or that could easily return
- One test of each important user journey

### Usually scaffolding

- Copy, CSS classes, markup or attributes that repeat the template, unless behaviour or accessibility depends on them
- Configuration values and constants
- Proof that something was removed or renamed
- Behaviour that the framework or a library already tests
- The same rule tested again at another level. Keep the test at the lowest level that would catch the mistake.
- Many near-identical cases. Keep the typical case and the boundaries.

## Existing tests

- Search for tests of the same behaviour before you write one.
- When your change makes an existing test wrong or redundant, update, merge or remove that test in the same change.
- Do not weaken or remove a test only to make the suite pass. Find out what it protects first.
- If you see other low-value tests, list them for the user. Do not remove them without approval.

## Report

In the commit-boundary summary, say which tests you extended, added and removed. Give one line for each added test: the mistake it would catch. If you kept no tests, say why.
