# st211-quizzes-6805140013

Collection of Python `pytest` lab exercises covering test basics, boundary testing, test organization, markers, parametrization, mocking, and code coverage.

## Environment Setup

The workspace includes a virtual environment at `.venv` with `pytest` (`9.1.1`) on Python `3.12.8`. Run commands from each folder so relative imports and data files (`logins.csv`, `test_cases.json`, `pytest.ini`, `.coveragerc`) resolve properly.

PowerShell helper from the repository root:

```powershell
$py = "$PWD\.venv\Scripts\python.exe"
```

---

## Folder Overview

| Folder | Topic | Total Files | Pytest Status |
| :--- | :--- | :---: | :--- |
| [`quiz-01`](quiz-01/) | Placeholder / initial setup | 3 | 0 collected (empty files, exit code 5) |
| [`quiz-02`](quiz-02/) | Roman numeral conversion | 2 | 1 passed |
| [`quiz-03`](quiz-03/) | Boundary value testing (grades) | 2 | 5 passed |
| [`quiz-04`](quiz-04/) | Descriptive test naming (bank account) | 2 | 4 passed |
| [`quiz-05`](quiz-05/) | Positive vs. negative validation tests | 3 | 8 passed |
| [`quiz-06`](quiz-06/) | Assertions, markers, skips, and xfail | 8 | 15 passed, 1 skipped, 1 xfailed, 1 xpassed |
| [`quiz-07`](quiz-07/) | Parametrization and data-driven tests | 18 | 57 passed, 1 xfailed |
| [`quiz-08`](quiz-08/) | Mocking and `unittest.mock.patch` | 16 | 14 passed, 2 failed |
| [`converge-lab`](converge-lab/) | Branch coverage and test quality | 10 | 14 passed |

---

## `quiz-01`

Placeholder folder for the first quiz. All files are currently empty (0 bytes).

### Files

| File | Role | Description |
| :--- | :--- | :--- |
| `README.md` | Documentation | Empty placeholder file. |
| `solution.py` | Source | Empty placeholder file. |
| `test_solution.py` | Tests | Empty placeholder file. |

### Test & Execute

```powershell
cd quiz-01
..\.venv\Scripts\python.exe -m pytest -v
```

- **Specific file:** `..\.venv\Scripts\python.exe -m pytest test_solution.py -v`
- **Direct execution:** `..\.venv\Scripts\python.exe solution.py`
- **Observed result:** Collects `0 items` (pytest exits with code `5`).

---

## `quiz-02`

Roman numeral to integer converter with an interactive CLI entrypoint and unit test.

### Files

| File | Role | Description |
| :--- | :--- | :--- |
| `roman_to_integer.py` | Source | Defines the `values` numeral map and `convert(roman)` using subtractive notation; includes an `if __name__ == "__main__":` CLI prompt via `input()`. |
| `test_roman_to_integer.py` | Tests | `test_convert` verifies `convert()` on `"III"`, `"IV"`, `"VI"`, `"IX"`, `"LVIII"`, and `"MCMXCIV"`. |

### Test & Execute

```powershell
cd quiz-02
..\.venv\Scripts\python.exe -m pytest test_roman_to_integer.py -v
```

- **Execute the script interactively:**
  ```powershell
  ..\.venv\Scripts\python.exe roman_to_integer.py
  ```
- **Observed result:** `1 passed`.

---

## `quiz-03`

Boundary value testing for numeric-to-letter grade conversion.

### Files

| File | Role | Description |
| :--- | :--- | :--- |
| `grades.py` | Source | Defines `letter_grade(score)`: raises `ValueError` when `score < 0` or `score > 100`, and returns `"A"` (`>= 80`), `"B"` (`>= 70`), `"C"` (`>= 60`), or `"F"` (`< 60`). |
| `test_grades.py` | Tests | 5 tests checking boundary thresholds (`80`/`79`, `60`/`59`), valid extremes (`0`, `100`), and out-of-range error handling (`-1`). |

### Test & Execute

```powershell
cd quiz-03
..\.venv\Scripts\python.exe -m pytest test_grades.py -v
```

- **Observed result:** `5 passed`.

---

## `quiz-04`

Unit tests with descriptive test names for a simple bank account class.

### Files

| File | Role | Description |
| :--- | :--- | :--- |
| `bank.py` | Source | Defines `BankAccount(balance=0)` with `deposit(amount)` (rejects `amount <= 0`) and `withdraw(amount)` (rejects `amount > balance`). |
| `test_named.py` | Tests | 4 tests (`test_deposit_positive_amount_increases_balance`, `test_deposit_negative_amount_raises_value_error`, `test_withdraw_more_than_balance_raises_value_error`, `test_withdraw_exact_balance_leaves_zero`). |

### Test & Execute

```powershell
cd quiz-04
..\.venv\Scripts\python.exe -m pytest test_named.py -v
```

- **Observed result:** `4 passed`.

---

## `quiz-05`

Splitting input validation tests into positive (valid cases) and negative (error/exception cases) test suites.

### Files

| File | Role | Description |
| :--- | :--- | :--- |
| `validators.py` | Source | Defines `validate_email(email)` (regex validation raising `ValueError`) and `validate_age(age)` (raises `TypeError` for non-`int` and `ValueError` outside `0-150`). |
| `test_positive.py` | Tests | 4 tests verifying valid emails (including subdomains) and valid/boundary ages (`25`, `0`, `150`). |
| `test_negative.py` | Tests | 4 tests verifying `ValueError`/`TypeError` on invalid emails (`notanemail.com`, `user@`), negative age (`-5`), and string age (`"twenty"`). |

### Test & Execute

```powershell
cd quiz-05
..\.venv\Scripts\python.exe -m pytest -v
```

- **Run specific test files:**
  ```powershell
  ..\.venv\Scripts\python.exe -m pytest test_positive.py -v
  ..\.venv\Scripts\python.exe -m pytest test_negative.py -v
  ```
- **Observed result:** `8 passed` across both files.

---

## `quiz-06`

Demonstrates `pytest` features: class-based tests, collection/float assertions, custom markers, `skip`/`skipif`, and `xfail`.

### Files

| File | Role | Description |
| :--- | :--- | :--- |
| `pytest.ini` | Config | Registers custom markers: `smoke`, `slow`, and `regression`. |
| `shopping.py` | Source | Defines `ShoppingCart` with `items`, `add(name, price)`, `total()`, and `count()`. |
| `test_shopping.py` | Tests | `TestShoppingCart` class with 4 tests for empty cart, zero total, item count, and price sum. |
| `test_collections.py` | Tests | 4 tests comparing lists, sorted lists, dictionaries, and set intersections. |
| `test_floats.py` | Tests | 2 tests showing `pytest.approx` (`0.1 + 0.2 == approx(0.3)`) vs. exact float inequality. |
| `test_markers.py` | Tests | 4 tests tagged with `@pytest.mark.smoke`, `@pytest.mark.slow`, and `@pytest.mark.regression`. |
| `test_skips.py` | Tests | 2 tests using `@pytest.mark.skip` (always skipped) and `@pytest.mark.skipif` (Python `< 3.8`). |
| `test_xfail.py` | Tests | 2 tests using `@pytest.mark.xfail` (1 expected failure `XFAIL`, 1 unexpected pass `XPASS`). |

### Test & Execute

```powershell
cd quiz-06
..\.venv\Scripts\python.exe -m pytest -v
```

- **Run specific files or markers:**
  ```powershell
  ..\.venv\Scripts\python.exe -m pytest test_shopping.py -v
  ..\.venv\Scripts\python.exe -m pytest test_collections.py test_floats.py -v
  ..\.venv\Scripts\python.exe -m pytest test_skips.py test_xfail.py -v
  ..\.venv\Scripts\python.exe -m pytest -m smoke -v
  ..\.venv\Scripts\python.exe -m pytest -m "not slow" -v
  ```
- **Observed result:** `15 passed, 1 skipped, 1 xfailed, 1 xpassed` (`test_markers.py` with `-m smoke` runs `2 passed, 16 deselected`).

---

## `quiz-07`

Demonstrates `pytest` parametrization, custom test IDs, parametrized fixtures, stacked parameters, `pytest.param` marks, and external JSON/CSV data-driven tests.

### Files

| File | Role | Description |
| :--- | :--- | :--- |
| `discount.py` | Source | Defines `apply_discount(price, percent)` (raises `ValueError` if `percent` is outside `0-100`). |
| `mathutils.py` | Source | Defines `is_even(n)` and `factorial(n)` (raises `ValueError` for `n < 0`). |
| `validate.py` | Source | Defines `is_valid_login(username, password)` returning `True` only when both are non-empty. |
| `logins.csv` | Data | 4 CSV login rows (`username,password,valid`) consumed by `test_csv_driven.py`. |
| `test_cases.json` | Data | 4 JSON uppercase test objects (`input`, `expected`) consumed by `test_data_driven.py`. |
| `test_browsers.py` | Tests | `@pytest.fixture(params=["Chrome", "Firefox", "Safari"])` with setup/teardown `yield` across 2 tests (6 cases). |
| `test_csv_driven.py` | Tests | Reads `logins.csv` with `csv.DictReader` to parametrize `test_login_validation` (4 cases). |
| `test_custom_ids.py` | Tests | `@pytest.mark.parametrize` with `ids=["alice-adult", "bob-adult"]` (2 cases). |
| `test_data_driven.py` | Tests | Reads `test_cases.json` with `json.load` to parametrize `test_uppercase` (4 cases). |
| `test_default_ids.py` | Tests | `@pytest.mark.parametrize` with dict inputs using default generated IDs `user0`, `user1` (2 cases). |
| `test_discount.py` | Tests | Parametrized `apply_discount` calculation checks (5 cases). |
| `test_discount_errors.py` | Tests | Parametrized invalid percentage checks expecting `ValueError` (`-1`, `-50`, `101`, `200`). |
| `test_factorial.py` | Tests | Parametrized `factorial(0)` through `factorial(5)` checks (6 cases). |
| `test_multi.py` | Tests | Stacked `@pytest.mark.parametrize` decorators (`x` in `[1, 2, 3]` x `y` in `[10, 20]`, 6 cases). |
| `test_param_fixture.py` | Tests | `@pytest.fixture(params=["sqlite", "postgres", "mysql"])` returning `request.param` (3 cases). |
| `test_param_ids.py` | Tests | `pytest.param(..., id=...)` custom case names for `apply_discount` (3 cases). |
| `test_param_lab.py` | Tests | Parametrized `test_even_numbers` and `test_odd_numbers` checks on `is_even` (10 cases). |
| `test_param_marks.py` | Tests | `pytest.param` with `marks=pytest.mark.xfail` on `test_square` (2 passed, 1 xfailed). |

### Test & Execute

```powershell
cd quiz-07
..\.venv\Scripts\python.exe -m pytest -v
```

- **Run specific files (run from `quiz-07` so relative paths `logins.csv` and `test_cases.json` are found):**
  ```powershell
  ..\.venv\Scripts\python.exe -m pytest test_csv_driven.py test_data_driven.py -v
  ..\.venv\Scripts\python.exe -m pytest test_discount.py test_discount_errors.py test_param_ids.py -v
  ..\.venv\Scripts\python.exe -m pytest test_factorial.py test_param_lab.py -v
  ..\.venv\Scripts\python.exe -m pytest test_browsers.py test_param_fixture.py -s -v
  ```
- **Observed result:** `57 passed, 1 xfailed`.

---

## `quiz-08`

Demonstrates `unittest.mock` (`Mock`, `patch`, `patch.object`, `side_effect`, and call assertions) for isolating dependencies like payment gateways, random values, time, and email sending.

### Files

| File | Role | Description |
| :--- | :--- | :--- |
| `notification.py` | Source | Defines `send_email(to, subject)` (via `smtplib.SMTP`) and `notify_user(user_email)`. |
| `payment.py` | Source | Defines `PaymentGateway` (`charge` raises `NotImplementedError`) and `OrderProcessor(gateway)`. |
| `retry.py` | Source | Defines `charge_with_retry(gateway, amount, max_attempts=3)` retrying on `ConnectionError` (no test file yet). |
| `weather.py` | Source | Defines `get_temperature()` (`random.randint(-10, 40)`) and `describe_weather()`. |
| `test_mock_basics.py` | Tests | 3 tests showing `Mock` `return_value`, arbitrary method calls, and attribute assignment. |
| `test_mock_exceptions.py` | Tests | Tests `gateway.charge.side_effect = ConnectionError(...)` with `OrderProcessor` (currently fails with `NameError` due to missing `OrderProcessor` import). |
| `test_mock_time.py` | Tests | Defines `get_timestamp()` and tests it with `patch("time.time", return_value=1000000)`. |
| `test_notification.py` | Tests | Tests `notify_user()` while patching `"notifications.send_email"` (currently fails with `ModuleNotFoundError` because the module is named `notification.py`). |
| `test_patch_method.py` | Tests | Uses `patch.object(PaymentGateway, "charge", return_value="MOCKED")` with `OrderProcessor`. |
| `test_payment.py` | Tests | Injects a `Mock()` gateway into `OrderProcessor` and checks the formatted result. |
| `test_problem.py` | Tests | Calls `describe_weather()` without mocking and asserts the result is one of the 4 weather labels. |
| `test_return_values.py` | Tests | Demonstrates sequential mock returns with `side_effect = [1, 2, 3]`. |
| `test_side_effect_func.py` | Tests | Demonstrates dynamic mock returns with `side_effect = lambda x: x * 2`. |
| `test_solution_preview.py` | Tests | Uses `patch("weather.get_temperature", ...)` to deterministically test `"Hot"` and `"Freezing"`. |
| `test_verify_calls.py` | Tests | Verifies mock invocations with `assert_called()` and `assert_called_once()`. |
| `test_verify_payment.py` | Tests | Verifies `gateway.charge.assert_called_once_with(250)`. |

### Test & Execute

```powershell
cd quiz-08
..\.venv\Scripts\python.exe -m pytest -v
```

- **Run specific files:**
  ```powershell
  ..\.venv\Scripts\python.exe -m pytest test_payment.py test_patch_method.py test_verify_payment.py -v
  ..\.venv\Scripts\python.exe -m pytest test_problem.py test_solution_preview.py -v
  ..\.venv\Scripts\python.exe -m pytest test_mock_basics.py test_mock_time.py test_return_values.py test_side_effect_func.py test_verify_calls.py -v
  ```
- **Observed result:** `14 passed, 2 failed` (`test_mock_exceptions.py::test_handles_gateway_failure` raises `NameError` for `OrderProcessor`; `test_notification.py::test_notify_user_without_sending_email` raises `ModuleNotFoundError` for `'notifications'`).

---

## `converge-lab`

Demonstrates code coverage configuration, branch coverage completeness vs. weak/misleading tests, and `# pragma: no cover`.

### Files

| File | Role | Description |
| :--- | :--- | :--- |
| `.coveragerc` | Config | `coverage.py` settings: enables `branch = True`, `source = .`, omits `*/venv/*`, `*/.venv/*`, and `*/test_*.py`, sets `fail_under = 80`, `show_missing = True`, and outputs HTML to `htmlcov`. |
| `access.py` | Source | Defines `check_access(user_role, is_active)` returning `"granted"` only when `user_role == "admin"` and `is_active` is truthy. |
| `shipping.py` | Source | Defines `calculate_shipping(weight, express=False)` (weight validation, express multiplier, heavy surcharge over 100) and `free_shipping_eligible(order_total)`. |
| `anchor.py` | Source | Identical copy of `shipping.py` (`calculate_shipping` and `free_shipping_eligible`). |
| `utils.py` | Source | Defines `process(data)` (`data * 2`) with an `if __name__ == "__main__":  # pragma: no cover` block printing `process(21)`. |
| `test_access_weak.py` | Tests | 2 tests covering only `("admin", True)` and `("user", False)`, leaving partial branches untested. |
| `test_access_complete.py` | Tests | 4 tests covering all 4 `(user_role, is_active)` combinations for `check_access`. |
| `test_misleading.py` | Tests | Calls `calculate_shipping(10)` then runs `assert True` (achieves line execution without verifying behavior). |
| `test_shipping.py` | Tests | 2 tests for standard (`10 -> 20`) and express (`10, express=True -> 30`) shipping. |
| `test_shipping_complete.py` | Tests | 5 tests adding negative-weight `ValueError`, heavy surcharge (`150 -> 350`), and `free_shipping_eligible` checks. |

### Test & Execute

```powershell
cd converge-lab
..\.venv\Scripts\python.exe -m pytest -v
```

- **Run specific test suites or execute `utils.py`:**
  ```powershell
  ..\.venv\Scripts\python.exe -m pytest test_access_weak.py test_access_complete.py -v
  ..\.venv\Scripts\python.exe -m pytest test_misleading.py test_shipping.py test_shipping_complete.py -v
  ..\.venv\Scripts\python.exe utils.py
  ```
- **Coverage measurement (requires installing `coverage` or `pytest-cov`, not currently installed in `.venv`):**
  ```powershell
  ..\.venv\Scripts\python.exe -m coverage run -m pytest
  ..\.venv\Scripts\python.exe -m coverage report
  ```
- **Observed result:** `14 passed` with `pytest`; `utils.py` prints `42`.
