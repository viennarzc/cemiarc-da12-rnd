# CEMIARC project audit

## Purpose
CEMIARC is an offline research information system and virtual library for agricultural crop research. The application lets users browse and search research records, researchers, implementing agencies, and funding agencies, while authenticated staff can add and edit records.

## Primary use case
- Internal catalog of agricultural research outputs.
- Browse research by location, abstract, results and discussions, recommendations, approved budget, and status.
- Search across research, researchers, implementing agencies, and funding agencies.
- Admin workflows for creating and updating research-related records.

## Language and framework
- **Backend language:** PHP.
- **Backend framework:** CodeIgniter 2.2.0.
- **Architecture:** Server-rendered MVC with controllers, views, and a shared model.
- **Database:** MySQL via CodeIgniter's legacy `mysql` driver.

## Front-end stack
- Bootstrap 3.2.0.
- jQuery 2.1.1.
- Summernote 0.5.2.
- Bootstrap Datepicker.
- bootstrap-select 1.6.0.
- DataTables 1.10.2.
- bootstrap-touchspin 3.0.1 is present in the repository.

## What is outdated
1. **CodeIgniter 2.2.0** is a legacy framework version and is not a good fit for modern PHP runtimes.
2. **The `mysql` driver** is configured instead of `mysqli` or PDO.
3. **Bundled front-end libraries** are from an older Bootstrap 3 / jQuery 2 generation.
4. **PHP compatibility issues** already show up under PHP 8.4 in the framework core.

## Bad practices relative to the language/framework
1. **MD5 password hashing** is used in the login flow instead of `password_hash()` / `password_verify()`.
2. **Deprecated sanitization** uses `FILTER_SANITIZE_STRING` in multiple controllers.
3. **Large shared model** (`research_and_development`) mixes many unrelated data concerns into one class.
4. **Controllers are too heavy** and repeat the same layout loading pattern in many actions.
5. **Inconsistent update flow return handling** exists in agency controllers because update methods rely on ambiguous truthiness from model calls.
6. **Manual asset loading** includes a likely broken filename reference to `jquery-latest.js` even though the repository contains `jquery-latest.min.js`.

## Typos and wording issues observed
- `New Data is save!`
- `Data is Update!`
- `Researcher Profile Exist!`
- Mixed capitalization and phrasing in flash messages.

## Suggested improvements
### High priority
1. Upgrade to a supported CodeIgniter version or migrate to a maintained PHP framework.
2. Replace MD5 authentication with modern password hashing.
3. Move the database driver to `mysqli` or PDO.
4. Add a reproducible database schema or seed dump for easier local setup.
5. Introduce automated smoke tests for routes and CRUD flows.

### Medium priority
1. Split the large model into domain-specific models.
2. Extract shared controller/view boilerplate into a layout helper.
3. Replace deprecated input sanitization with validation + output escaping.
4. Standardize flash messages and clean up UI copy.
5. Fix asset references and reduce duplicated vendor files in the repo.

## Test run summary
### Commands run
- `php -l application/controllers/researches.php`
- `php -l application/controllers/home.php`
- `php -l application/views/pages/dashboard.php`
- `find application system -path '*/node_modules/*' -prune -o -name '*.php' -print0 | xargs -0 -n1 php -l`
- `php -d display_errors=1 -S 127.0.0.1:8080 >/tmp/cemiarc_server.log 2>&1 & curl -I -s http://127.0.0.1:8080/`

### Results
- Targeted PHP lint checks on the touched application files passed.
- Full PHP lint failed in legacy framework core code (`system/libraries/Profiler.php`) under PHP 8.4.
- The built-in PHP server returned `200 OK` for `/`, but the server log showed multiple deprecation notices from the legacy framework core.

## Overall assessment
The project is understandable and functional as a legacy internal CRUD/search system, but it is heavily tied to an old CodeIgniter + Bootstrap 3 stack. The biggest risks are framework age, PHP compatibility, insecure authentication practices, and lack of automated tests.
