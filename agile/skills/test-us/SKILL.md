---
name: test-us
description: Create and run tests for a completed user story, fixing code if tests fail. Use when the user wants to test a story, verify acceptance criteria, generate test coverage for a story, or validate implementation. Triggers on "test story", "verify story", "add tests for story", or after story completion.
argument-hint: <story-path>
context: fork
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
  - Agent
---

Create and run tests for the user story at $ARGUMENTS.

<objective>
Generate unit and integration tests for a completed user story.
Run tests and automatically fix code if tests fail.
Ensure story implementation meets acceptance criteria through testing.
Prove each acceptance-criterion test can fail: a test never seen failing proves nothing.
</objective>

<process>

**1. Locate story files:**

Find summary and related files:
```bash
ls -la $(dirname $ARGUMENTS)/
```

Read the summary to understand what was implemented:
```bash
# Find and read summary
cat $(dirname $ARGUMENTS)/US-*-SUMMARY.md 2>/dev/null || cat $ARGUMENTS
```

Extract from summary:
- Story ID and title
- Acceptance criteria
- Files created/modified
- Key functionality implemented

**2. Analyze implementation:**

Read the source files mentioned in the summary to understand:
- Functions/methods to test
- Edge cases to cover
- Integration points
- Dependencies

**3. Detect test framework:**
```bash
# Check for existing test setup
ls package.json pyproject.toml setup.py Cargo.toml go.mod build.gradle build.gradle.kts settings.gradle settings.gradle.kts pom.xml 2>/dev/null

# Check for test directories
ls -d test/ tests/ __tests__ spec/ 2>/dev/null

# Check for existing test patterns
find . -name "*test*" -o -name "*spec*" | head -20
```

Determine:
- Language/framework (Jest, pytest, Go testing, etc.)
- Test directory structure
- Naming conventions
- Existing test patterns to follow

**4. Plan test coverage:**

Present test plan to user:
```
════════════════════════════════════════
TEST PLAN: US-XXX
════════════════════════════════════════

Story: [title]
Files to test: [list]

Unit Tests:
- [function/method]: [what to test]
- [function/method]: [what to test]

Integration Tests:
- [flow]: [what to test]

Acceptance Criteria Coverage:
- AC1: [test, condition it creates, outcome it asserts]
- AC2: [...]
- AC3: [...]

Test framework: [detected framework]
Test location: [where tests will be created]
════════════════════════════════════════
```

Start from the tests named in the plan's success criteria, if any. `/run-us` has already written the AC tests, red before green: find them in the summary's "Verified By" column and complete them (edge cases, error paths, unit tests) rather than writing them again.

Proceed to create the tests.

**5. Create test files:**

For each file to test, create corresponding test file:
- Follow existing naming conventions
- Import necessary dependencies
- Create test structure matching framework

Unit tests should cover:
- Happy path for each function
- Edge cases (empty, null, boundary values)
- Error handling paths

Integration tests should cover:
- End-to-end flows from acceptance criteria
- Component interactions
- API contracts (if applicable)

**6. Run tests:**
```bash
# Run appropriate test command based on framework
npm test        # Node.js
pytest          # Python
go test ./...   # Go
cargo test      # Rust
./gradlew test  # Gradle (or the project's own task, e.g. integrationTest)
mvn test        # Maven
```

Capture output and analyze results.

**7. Handle test failures:**

If tests fail:
```
════════════════════════════════════════
TEST RESULTS: FAILURES DETECTED
════════════════════════════════════════

[N] tests passed, [M] tests failed

Failures:
1. [test name]: [error message]
2. [test name]: [error message]

Analyzing failures to determine fix...
════════════════════════════════════════
```

For each failure, determine if issue is in:
- **Test code**: Fix the test
- **Implementation code**: Fix the source

Apply fixes automatically:
1. Identify root cause
2. Make minimal fix
3. Re-run affected tests
4. Repeat until passing

**8. Iterate until green:**

Loop through fix-and-test cycle:
```
Attempt [N]: Fixing [issue description]
  - Modified: [file]
  - Change: [brief description]
  - Re-running tests...
```

Maximum 5 fix attempts. If still failing, report the remaining failures and stop:
```
Unable to auto-fix after 5 attempts.

Remaining failures:
- [test]: [issue]

Manual intervention required. Review the failing tests and source code.
```

**9. Prove each AC test can fail:**

For each test cited as proof of an AC:
1. Copy the production file you will alter to the scratchpad.
2. Break the behavior the AC describes, in the production code (remove the call, return early, invert the condition).
3. Run that test alone: it must fail, and for the reason the AC names.
4. Restore the file from the copy and check it is identical to the copy (`diff`): `git diff` sees nothing in a file that was never committed.

If the test still passes with the behavior broken, it does not prove the AC: fix the test (usually its setup never reaches the code path), then repeat. Tests that are not AC proofs skip this step, and so do AC tests the summary marks `(red before code)`: they were already seen failing for the AC's reason. Run the check on them anyway if you changed them in this run.

**10. Update the summary:**

In US-XXX-SUMMARY.md, for each AC test you proved in step 9, set the "Verified By" column to the test and how it was seen failing (the behavior you broke), replacing its `pending /test-us` or earlier mention. Keep `(red before code: …)` for the tests step 9 skipped, and the manual method where there is one. Add to "Files Created/Modified" the test files and any source file you fixed, so `/commit-us` stages them.

**11. Report success:**
```
════════════════════════════════════════
TESTS PASSING: US-XXX
════════════════════════════════════════

Story: [title]

Test Results:
- Unit tests: [N] passing
- Integration tests: [N] passing
- Total: [N] tests

Coverage:
- AC1: [test name] — seen failing with [behavior broken]
- AC2: [test name] — seen failing with [behavior broken]
- AC3: [manual check: reason no test reaches it]

Test files created:
- [path/to/test1.test.ts]
- [path/to/test2.test.ts]

[If fixes were made:]
Code fixes applied:
- [file]: [brief fix description]

Next step: commit story with tests using /commit-us
════════════════════════════════════════
```

</process>

<auto_fix_rules>
When fixing code to make tests pass:

**Rule 1: Prefer implementation fixes**
- If test expectation matches AC, fix implementation
- If test expectation is wrong, fix test

**Rule 2: Minimal changes**
- Make smallest change that fixes the issue
- Don't refactor unrelated code
- Don't add features

**Rule 3: Preserve behavior**
- Fixes shouldn't break existing functionality
- Run full test suite after each fix

**Rule 4: Document fixes**
- Track all changes made
- Include in summary output
</auto_fix_rules>

<success_criteria>
- Test files created following project conventions
- All acceptance criteria have test coverage
- Every AC test was seen failing with its behavior broken, and the code restored
- All tests passing (or user opted to skip)
- Code fixes documented if applied
- User informed of results
</success_criteria>
