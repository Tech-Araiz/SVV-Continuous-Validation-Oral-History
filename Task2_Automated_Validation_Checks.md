# Task 2: Automated Validation Checks
 
| Criterion | Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| C1 | Functional correctness | `test_publish_blocked_without_consent` | `PermissionError` raised; interview not searchable | `PermissionError` raised; search returned 0 results | Pass |
| C1 | Functional correctness | `test_publish_allowed_with_consent` | Consented interview publishes and appears in search | Published; 1 search result | Pass |
| C2 | Functional correctness / Security | `test_private_interview_not_in_public_search` | 0 private interviews in public search | 0 results | Pass |
| C3 | Functional correctness | `test_incomplete_interview_rejected` | `ValueError` raised for missing interviewee | `ValueError` raised | Pass |
| C8 | Usability | `test_error_message_names_missing_field` | Error text contains "interviewee" | Message: "Missing required field(s): interviewee" | Pass |
| C5 | Security | `test_non_admin_cannot_publish` | `PermissionError` for role "visitor" | `PermissionError` raised | Pass |
| C4 | Performance | `test_search_10000_records_under_1_second` | Search time < 1 s | About 1 ms (55 matches) | Pass |
| C6 | Reliability | `test_repeated_operations_are_stable` | 100 repeated adds: no crash, 1 record | No crash; 1 record | Pass |
| C7 | Maintainability | `flake8 --max-complexity=10` | 0 violations | 0 violations (exit 0) | Pass |
| C7 | Maintainability | `pytest --cov-fail-under=80` | Coverage >= 80% | 100% (31/31 statements) | Pass |
