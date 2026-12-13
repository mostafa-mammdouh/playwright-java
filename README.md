# Playwright with Java

Browser tests for a fictional book catalog. A Page Object handles browser interactions, and a TestNG test verifies the book list on a local demo page.

## Run the tests

Install JDK 21, Maven, and Google Chrome. To skip Playwright-managed browser downloads, set PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 before running Maven.

Run mvn test from the repository root. Reports are in target/surefire-reports.
