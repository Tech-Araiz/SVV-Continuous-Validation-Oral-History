# Task 3: Continuous Validation Evidence
 
| Evidence required | Information to be recorded | Source / file |
|---|---|---|
| Validation test results | Number of tests passed, failed, skipped; execution time | `evidence/results.xml` (JUnit), `evidence/test-log.txt` |
| Quality check outcomes | Each criterion C1-C8 marked satisfied / not satisfied; coverage %; lint violation count | `evidence/coverage.xml`, flake8 output |
| Failed validation conditions | Failing test name, assertion message, stack trace, related criterion ID | `evidence/test-log.txt` |
| Software version | Git commit identifier (SHA), branch, author | `evidence/summary.txt` (`github.sha`) |
| Pipeline execution status | Successful or failed; run ID; timestamp | `evidence/summary.txt`, GitHub Actions run |
| Validation report | Overall summary: pass/fail totals, criteria met, performance timing, final verdict | `evidence/summary.txt` |
