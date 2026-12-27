# Test strategy

## 1. Scope

I am testing the functionality of the nopCommerce web shop: registration, login, search, shopping cart, logout, checkout and the admin area (prices and orders). Performance and security are out of scope, because the assignment requires functional testing only.

## 2. Test levels and tools

Manual testing: manual test cases written in Markdown.

E2E (through the browser): Playwright + TypeScript, used for critical user flows.

API: Playwright, used for a quick check of the logic without the UI.

Unit: unit tests are for later task (task 4). It will be written in the repository of my earlier project (the link is in the README), because they are written for code that I know well.

## 3. Test data and environment

I test a local nopCommerce instance in Docker (PostgreSQL) at http://localhost. I use an admin account, sample data and test user accounts. I reset the state with the command down -v and a new installation, so that tests do not depend on leftovers from previous ones.

## 4. Entry/exit criteria

Entry: the shop is running, admin access exists, test accounts are created and all tools are installed.

Exit: all 15 tests are executed, the results are recorded, the bugs found are reported and the automated tests pass locally.

## 5. Risks

The application in Docker sometimes shuts down by itself, so tests may fail because of the environment and not because of bugs. Mitigation: I run docker start before testing.

Resetting the database deletes data, so the test data must be kept repeatable.

Test data can depend on each other, so the tests must be written independently.