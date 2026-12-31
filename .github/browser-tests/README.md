# The browser tests of Coolify with two packages

This demo fork runs the browser tests of [Coolify](https://github.com/coollabsio/coolify) with
[pest-plugin-browser](https://github.com/pestphp/pest-plugin-browser) and with
[pest-plugin-browser-cdp](https://github.com/sorge-it/pest-plugin-browser-cdp).

- **The original** is Coolify at commit
  [`077debbb7b`](https://github.com/coollabsio/coolify/commit/077debbb7ba728a12332f3243424d8cc425e1121), cloned from its own repository.
- **The fork** is one commit on top of it. In `composer.json` and `composer.lock`, that commit
  replaces pest-plugin-browser with pest-plugin-browser-cdp v1.1.1 from Packagist. It adds the
  notice at the top of the README and this directory. It replaces the workflows of the original with
  [its own](../workflows/browser-tests.yml). It changes no test and no application code.
- **Both runs** use the same machine, one after the other, with 4 processes, 4 CPUs and the same
  version of `chrome-headless-shell`.

## Run it yourself

You need Git, `make` and Docker with at least 4 CPUs and 8 GB of memory. In a clone of this fork, run:

```sh
make -C .github/browser-tests
```

It builds an image for each package, runs the tests with each and prints the comparison. The logs,
the JUnit reports and the measurements are then in `.github/browser-tests/output/`.

## Read the comparison

[Each run of the workflow](https://github.com/sorge-it/coolify-pest-browser-cdp-demo/actions/workflows/browser-tests.yml) shows the
comparison in its summary. The CPU time is that of the container, with PostgreSQL and Redis. The
peak memory is that of Pest and the processes it starts. Each package runs once, so compare several
runs of the workflow before you rely on a small difference.

The workflow fails when a test fails only with pest-plugin-browser-cdp and this file does not
explain why. It also fails when a test is missing from the run with pest-plugin-browser-cdp, or when
no test passes with both. A test that skips itself, such as by the time of day, is only listed. A
newer commit of Coolify first goes to the branch `candidate`. It becomes the default
branch `pest-plugin-browser-cdp` after the workflow passes.

## Tests that fail with both packages

Coolify's tests at this commit do not all pass with pest-plugin-browser. The comparison lists the
tests that fail with both. Both runs leave out the tests that wait forever with
pest-plugin-browser; the [Dockerfile](Dockerfile) names them in its `--filter`.

## Tests that can fail only with pest-plugin-browser-cdp

- `v4\Browser\DatabaseBackupDatabasesToBackupTest › it saves a removed database from the databases to back up`:
  300 ms after the page loads, Coolify shows a reminder that covers the button for 10 s. The test
  waits 5 s for the button. It passes when the click comes before the reminder, which is the usual
  case with both packages.


## License

Coolify is under the
[Apache License 2.0](https://github.com/coollabsio/coolify/blob/077debbb7ba728a12332f3243424d8cc425e1121/LICENSE), and so is this fork.
pest-plugin-browser-cdp has
[its own licenses](https://github.com/sorge-it/pest-plugin-browser-cdp#license).
