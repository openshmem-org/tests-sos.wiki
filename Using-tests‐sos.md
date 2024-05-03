Welcome to the `tests-sos` wiki!

The `tests-sos` repository is a collection of tests that originated from the [Sandia OpenSHMEM](github.com/Sandia-OpenSHMEM/SOS) (SOS) project.  It contains unit, app, performance, shmemx, and spec-example tests, each in a respective directory inside `tests-sos/test`.

In an attempt to better align the OpenSHMEM community with the [latest API specification](http://openshmem.org/site/Specification), `tests-sos` moved to the `openshmem-org` Github organization, and as of April 2024  is now treated as an upstream submodule for SOS and other OpenSHMEM implementations.

Users of `tests-sos` can rely on the _exit code_ to indicate whether any particular test has passed (exit code is 0) or failed (exit code is non-zero). For the SOS repo, this is how the Github workflow/action determines which "rows" in the testing matrix passed. You can check out the entire workflow script here: https://github.com/Sandia-OpenSHMEM/SOS/blob/main/.github/workflows/ci.yml
If you're unfamiliar, a prerequisite to understanding that file/script is some details in the Github docs, e.g.: https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions
That said, using Github is not at all required for these tests, for example SOS used Travis CI for a long time and also had success with Jenkins. But right now SOS relies almost entirely on Github Actions for CI/CD.

In other words, what you see within the [SOS "Actions" tab](https://github.com/Sandia-OpenSHMEM/SOS/actions) represents our primary strategy for validating SOS. However, the SOS development team also manually run `make check` on various systems of interest and check measurements from `test/performance/shmem_perf_suite` for performance regressions.