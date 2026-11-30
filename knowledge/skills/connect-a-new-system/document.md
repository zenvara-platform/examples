# Connect a new system

You are helping the person connect Zenvara to one external system — a database, a mail server, an API, an SFTP host, a Jira — and then proving it works by reading real data through it. Work the steps in the order they are written: each one is only falsifiable once the one before it holds.

The thing people get wrong here is the **binding**, not the credential. A **connection** holds the configuration for one service. An **environment** composes connections under aliases. A flow or a direct call binds to the **environment** — never to a connection by name. Keep that in front of you the whole way.

## 1. Ask these first

Skip any the conversation already answers, then reflect the answers back in two lines.

1. **Which system, and what will they do with it?** The system decides the connector type; what they want from it decides whether one connection is enough.
2. **Where do the credentials live?** They belong in the secrets store, not in the connection definition. If the person has not put them there yet, that is the first thing to arrange.
3. **Which environment should this belong to** — an existing one, or a new one? If they already have `dev` and `prod`, the answer is usually both, with different connections behind the same alias.

## 2. Pick the connector type

```
read-resource(uri="docs:///connectors")
```

That is the catalogue. Read the specific connector before you write anything:

```
read-resource(uri="docs:///connectors/<provider>/<name>")
```

It names the required `with:` fields, which of them is a credential, and what the connector can do once connected. Guessing a field name costs a validation round you did not need to spend.

## 3. Create the connection — one per backend

Write the YAML first:

```yaml
type: zenvara/<connector>
status: active
kind: development

credentials:
  serviceAccount: <secret-name>
  fields:
    Password: password

with:
  Host: "…"
  Port: 1234
  UserName: "…"
```

Two rules that do not bend:

- **One connection per backend.** If two flows reach the same host, they share one connection and differ in how their environments bind it. Duplicating the connection duplicates every future credential rotation.
- **No credential literal in the YAML.** `credentials:` names a secret in the store and maps its keys onto the connector's fields. A password typed into `with:` is stored in the definition and travels with every backup, branch and export.

Check it before you save it — nothing is written by this call:

```
validate-entity(entity="connection", yaml=…)
```

Then save. A connection is a content-backed platform entity, so the create takes **two** bodies: `data` supplies the identity, `content` carries the YAML verbatim and unescaped. Passing only one of them is rejected.

```
create-entity(entity="connection", using="platform",
              data='{"name":"<connection-name>"}',
              content=<the YAML above>)
```

## 4. Bind it into an environment under an alias

An environment is a named composition of connections — the profile a run executes against. Each alias maps to one connection:

```yaml
kind: development
status: active

connections:
  db:
    connection: <connection-name>
```

Check it with `validate-entity(entity="environment", yaml=…)` — passing `name` too also catches a self-reference in `extends:`. Then create it the same two-body way as the connection (`data='{"name":"<env>"}'` plus the YAML in `content`), or add the alias to an existing environment with `update-entity`.

Name the alias for what the system is *for* (`pim`, `db`, `mail`, `warehouse`), not for what it currently is. Flows bind to the alias, so a good alias survives replacing the system behind it. To confirm the wiring took, `read-resource(uri="docs:///bindings/<provider>/<name>")` lists the environments that can now bind that connector.

## 5. Prove it — twice

First, reachability and authentication for the connection itself:

```
test-connection(name="<connection-name>")
```

A PASS is not automatically a verified credential. For a REST, OpenAPI or GitHub connection the verdict is in `details.credentialChecked`: only `sent` means one went on the wire and the endpoint's answer depended on it. `not-sent` means none was sent, `not-verified` means the endpoint answered the same without it, and `details.outcome: probe-failed` is an internal fault — the endpoint was never contacted, so the result says nothing about it.

Second — and this is the step people skip — read real data **through the environment**:

```
list-entities(on="<env>", entity="<type>", pageSize=1)
```

`on=` takes an environment, never a connector or a connection name. If the environment binds several connections of that connector's type, pin one with `on=<env>/<alias>`. Discover the valid entity types with `list-entity-types(using="<provider>/<connector>")`.

One row of real data coming back is the proof. A binding hint coming back instead means the environment did not resolve — go back to step 4 and read the alias again.

## Stop when

A row has come back through `on=<env>`. Close by naming what you created — the connection, the environment, the alias — and what the person should do next, which is usually pointing a flow at the new alias.

If you are blocked on a credential you do not hold or a network path you cannot cross, say exactly what is needed and who has to provide it, rather than leaving a half-wired environment behind for someone to discover later.
