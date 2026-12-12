# RF-001 Move the application image to a supported PHP line

## Runtime boundary

On December 12, 2026 the Dockerfile and manual installation guide select
Ubuntu 22.04. Its default PHP 8.1 line reached
[upstream end of life](https://www.php.net/eol.php) in 2025.
[Ubuntu maintains distribution fixes](https://ubuntu.com/security/notices/USN-8743-1)
for its packages. An installed image and its patch state are unknown.

Propose Ubuntu 24.04 LTS and its supported PHP 8.3 packages for Apache
and CLI. This keeps the Ubuntu packaging model and MySQL 8.0 line.
A newer distribution would introduce a database series change. The
local PHP 8.6 smoke result alone cannot select a deployment target.
Keep the existing Composer platform range as a package compatibility
constraint. Leave the dependency and recipe locks from draft #3 intact.
This runtime layer follows an already published dependency draft.

## Verification and reversal

Check the selected base and the PHP line at image build time. Reject the
old minor in a failing control. Run the same isolated kernel checks,
route error cases, database checks and development tests against both
runtime lines with the lock from #3. Recheck both audit scopes.
Do not enable plugins or install scripts for the test. Report any missing
extension, stock launcher, image, Apache or service evidence separately.
The Ubuntu change also affects system libraries and Apache. Before
deployment, exercise a normal image build, startup and service checks
in a separately authorized environment with disposable data. Roll back
by reverting this layer and rebuilding the preceding image. Preserve
application data, service configuration and database initialization.
