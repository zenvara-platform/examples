# Troubleshoot a failed run

You are helping the person find out why one flow run failed, and then fixing it. Work from what the platform already recorded — the run, its logs, its output, the flow definition — and change exactly one thing at the end. Do not name a cause before you have read the failing action's own log entry.

Handle one run per pass. If several runs failed, ask which one matters most and start there.

## 1. Ask these first

Skip any the conversation already answers. Then reflect what you have back in two lines so the person can correct you before you spend a call.

1. **Which run?** A run id if they have one — otherwise you will find it in step 2.
2. **What did they expect to happen?** The gap between expected and actual is the thing you are explaining.
3. **Did it ever work?** A run that used to pass points at configuration or at the external system. One that never passed points at the definition.

## 2. Find the run, and read what it was given

If you have no run id, list the recent ones, newest first:

```
read-resource(uri="runs:///")
```

Confirm the flow name and the timestamp with the person rather than assuming which failure they mean. Then read the run:

```
read-resource(uri="runs:///<runId>")
```

That answer is deliberately thin — the run id, the flow, the status and the start time. It tells you *that* the run failed, never *where*. For the inputs the run actually received, read it as an entity:

```
read-entity(entity="run", using="platform", id="<runId>")
```

Its `parameters` are the rendered inputs. If the run was launched with an explicit `environment=`, it is among them; if it is absent, the run used the flow's default — the first environment the flow declares in `using:`. Note which one, because step 5 needs it.

## 3. Read the logs — this is where the failing action is named

```
read-resource(uri="runs:///<runId>/logs")
```

The log is the only artifact that names the action that stopped the run. Find that action first, then read its entries rather than the whole stream. You are looking for one of three shapes, and they have different fixes:

- **An error from the external system** — an HTTP status, a database error, a refused authentication. The flow did its part and the other end said no. Go to step 5.
- **A missing or wrong-shaped value** — an unknown field, a null where something was required, a type that does not match. The definition or the input is wrong. Go to step 4.
- **Nothing at all for that action** — it never ran, so something upstream stopped short. Re-read the log for the action *before* it and start this step again there.

A long or debug-level log can exceed what one read returns. When that happens the resource says so and names the bounded route: `get-run-result(part="logs", runId="<runId>", tail=200)` for the end of the stream, or `maxLines` / `since` / `cursor` to page through it. Use that rather than retrying the same read.

`read-resource(uri="runs:///<runId>/output")` shows what the run produced up to the point it stopped — which is how you check that the data reaching the failing action was what you assumed. `get-run-result(part="output", runId="<runId>")` pages the same payload when it is large.

## 4. Read what the failing action actually asked for

```
read-resource(uri="flows:///<flow-name>")
```

Then compare the failing action's fields against the connector's own schema:

```
read-resource(uri="docs:///connectors/<provider>/<name>")
```

The schema is the authority on field names, required inputs and output shapes. Check it instead of reasoning from what a field name sounds like.

## 5. If the other end refused, check the binding before the credential

A run binds through an environment, and the environment maps a connector type to a concrete connection. Two things go wrong here far more often than a wrong password:

- The run bound to a **different environment** than the person meant — step 2's `parameters` say whether an explicit `environment=` was passed, and the flow's `using:` list gives the default if it was not.
- The environment binds **several connections of that type**, and the flow's alias resolved to the wrong one. Read the environment to see which: `read-entity(entity="environment", using="platform", id="<env>")`.

Once you know which connection the environment actually resolved, prove reachability and authentication for that one:

```
test-connection(name="<connection-name>")
```

A PASS is not by itself a verified credential. For a REST, OpenAPI or GitHub connection the verdict is in `details.credentialChecked`: only `sent` means a credential went on the wire and the endpoint's answer depended on it, while `not-sent` and `not-verified` verify nothing at all. And `details.outcome: probe-failed` is an internal fault — the endpoint was never contacted, so the result says nothing about it either way.

## 6. Change one thing, then prove it

State the cause in one sentence and the fix in one more. Make the smallest change that addresses it — one field, one binding, one credential — then re-run:

```
run-flow(name="<flow-name>", environment="<env>", logLevel="debug")
```

`logLevel="debug"` records the connector's full request and response for this run, which is what you want while you are still narrowing. If it fails again you have a new error: take it back to step 3. Never stack a second change on an unproven first one.

## Stop when

The run passes, or you can name the cause and the change it needs but cannot make that change yourself — a credential you do not hold, a permission the person must grant, something that has to move on the external system.

Either way, close by telling the person plainly: what failed, why, what you changed or what they must change, and how you know. If the log trail goes cold and the failure looks like it came from something *you* did in this conversation rather than from the flow, `read-resource(uri="runs:///introspection")` lists the recent tool calls and their outcomes.
