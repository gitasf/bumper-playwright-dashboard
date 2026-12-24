# Wrightful

Wrightful records Playwright test runs and reports how each test behaves over time.

## Runs

**Run**:
One invocation of a test suite, including every shard of it. A run comes either from CI or from a monitor.
_Avoid_: Build, job, session

**Interrupted**:
How a **Run** ends when it was stopped before all its tests finished. A signal that arrives after the last test has finished does not make a run interrupted.
_Avoid_: Cancelled, aborted, killed

## Test outcomes

**Execution**:
A test's result in one run where the test actually ran: passed, flaky, failed or timed out. Skipped tests and tests still waiting to run are not executions.
_Avoid_: **Run** (a run contains many tests), result

**Flaky**:
An **Execution** that failed at first and then passed on a retry.
_Avoid_: Unstable, intermittent

**Flake rate**:
Of the **Executions** that ended up passing, the share that were **Flaky**. Executions that stayed failed or timed out are not part of it.
_Avoid_: Flakiness rate, flaky percentage

**Pass rate**:
The share of all **Executions** that passed without a retry.
_Avoid_: Success rate

**Latest result**:
The most recent reported outcome of a test, including skipped. A test still waiting to run has no outcome yet, so it is never the latest result.
_Avoid_: Current status, last run

## Monitors

**Monitor**:
A scheduled probe of something outside Wrightful. Its kind is Browser, HTTP or TCP, and never changes after it is created.
_Avoid_: Uptime monitor, ping monitor, synthetic

**Check**:
One scheduled probe by a **Monitor**. It ends as pass, degraded, fail or error, where error means the probe itself could not be carried out.
_Avoid_: **Execution** (that is a test's result), ping

**Degraded**:
A **Check** that succeeded but was slower than the **Monitor** allows. The target counts as up.
_Avoid_: Slow, warning

**Uptime**:
Of a **Monitor**'s **Checks** that ended as pass, degraded or fail, the share that were pass or degraded.
_Avoid_: Availability; using "uptime" as the name of a kind of monitor
