# SauceDemo Automation - Cycle 2

Selenium WebDriver + TestNG + Page Object Model suite for the manual cases TC-SD-001 to TC-SD-041
from `SauceDemo-Manual-Testing-07-12-2026`.

## Requirements

- JDK 17 or newer (`java -version`)
- Google Chrome installed (ChromeDriver is resolved automatically by Selenium Manager)
- Internet access for the first run (Maven distribution and dependencies are downloaded once)

Maven does not have to be installed - the wrapper in this folder downloads and uses Maven 3.9.16.

## Run

Windows (Git Bash or cmd):

```
./mvnw test
mvnw.cmd test
```

Linux / macOS:

```
./mvnw test
```

Run without the browser window, or with a longer timeout:

```
./mvnw test -Dheadless=false -Dtimeout=15
```

The suite is defined in `testng.xml`; results are written to `target/surefire-reports/` (open
`index.html` or `emailable-report.html`). The build stays green because the five defect tests fail on
purpose, so check the report for the pass / fail numbers.

## IntelliJ IDEA

The folder is a plain Maven project, so IntelliJ opens it directly:

1. `File -> Open` and pick this folder (or `pom.xml` -> *Open as Project*). IntelliJ imports it and marks
   `src/test/java` as a test source root on its own.
2. `Settings -> Build, Execution, Deployment -> Build Tools -> Maven`: set *Maven home path* to
   **Use Maven wrapper** (or leave IntelliJ's bundled Maven). 
3. `File -> Project Structure -> Project`: set the SDK to JDK 17 or newer (JDK 25 is installed here) and
   the language level to 17.
4. Wait for the Maven import / `Reload All Maven Projects` to finish - `selenium-java` and `testng` appear
   under *External Libraries*.

Two ready-made run configurations are included in `.idea/runConfigurations/`:

| Configuration | What it does |
|---|---|
| `SauceDemo - ceo suite (testng.xml)` | runs the whole suite through TestNG with Chrome **visible** (`-Dheadless=false`) |
| `SauceDemo - ceo suite (Maven wrapper)` | runs `mvnw test`, i.e. the same command as on the command line |

If IntelliJ reports *Module not specified* on the TestNG configuration, choose the project module in the
`Use classpath of module` dropdown and apply - it is stored once and works afterwards.

Running a single case: open the test class, click the green arrow next to the method, or right-click
`testng.xml` -> *Run*.

Note: the five known defects show up **red** in the IntelliJ TestNG runner even though the Maven build is
configured to stay green - that is expected, the IDE shows the raw result. To run only the passing
cases, edit the TestNG configuration and set *Groups* to `-known-defect` (minus = exclude).

## Expected result

41 tests: 36 pass and 5 fail. The five failures are the defects recorded in the manual cycle and are
marked with the TestNG group `known-defect`:

| Test | Defect |
|---|---|
| TC-SD-011 problem_user product images | BUG-PROD-002 |
| TC-SD-019 problem_user sorting | BUG-PROD-001 |
| TC-SD-020 sorting after a reload | BUG-PROD-003 |
| TC-SD-027 error_user last name field | BUG-CHECKOUT-005 |
| TC-SD-041 visual_user cart icon position | BUG-UI-004 |

## Layout

- `src/test/java/saucedemo/core/` - driver setup, waits, money parsing, base page and base test
- `src/test/java/saucedemo/data/` - accounts, products, catalogue values and checkout data
- `src/test/java/saucedemo/pages/` - page objects (login, products, product detail, cart, checkout, header and footer)
- `src/test/java/saucedemo/tests/` - one class per module, method names follow the manual test case IDs
- `.mvn/wrapper/` + `mvnw` / `mvnw.cmd` - Maven Wrapper 3.3.4 with Maven 3.9.16

Copy the whole folder to another computer (or clone the repository): nothing else has to be installed
besides the JDK and Chrome.
