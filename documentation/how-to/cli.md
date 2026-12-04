# Temporal CLI

[Temporal CLI](https://docs.temporal.io/cli) is a command-line tool that can be used
to interact with a Temporal Cluster.

The tool is available for use as follows:

## Temporal client Snap

Temporal CLI can be installed as a
[snap](https://snapcraft.io/temporal)
and used on your local machine. The Temporal CLI snap can be used on Temporal server
environments with authorization enabled by enabling Google IAM login. More
instructions can be found on the snap's documentation page.

## Temporal Admin Charm

Temporal CLI commands can be run as an action in the Charmed Temporal Admin K8s
operator. Once deployed and related to the Temporal server, we can run any of
the available commands such as:

### Create Namespace

```bash
juju run temporal-admin-k8s/0 cli args="operator namespace create --namespace default --retention 3d" --wait 1m
```

### List Namespaces

```bash
juju run temporal-admin-k8s/0 cli args="operator namespace list" --wait 1m
```

### Start Workflow Execution

```bash
juju run temporal-admin-k8s/0 cli args='workflow start --task-queue test-queue --type GreetingWorkflow --input '\"World\"'' --wait 1m
```

### With authorization enabled

When the Temporal server runs with `auth-enabled=true`, the `cli` action is
subject to the same authentication as any other client. Every command must
carry a Google OAuth access token via the `--api-key` flag inside `args`:

```bash
juju run temporal-admin-k8s/0 cli args="--api-key=<access_token> operator namespace list" --wait 1m
```

The Temporal CLI enables TLS implicitly when `--api-key` is set. If the
Temporal server's frontend service is not configured with TLS certificates,
explicitly disable TLS with `--tls=false`:

```bash
juju run temporal-admin-k8s/0 cli args="--api-key=<access_token> --tls=false operator namespace list" --wait 1m
```

The token must belong to a user or service account that has been granted access
to the requested namespace through authorization rules. See the
[Authentication](https://discourse.charmhub.io/t/charmed-temporal-k8s-how-to-authentication/12586)
and
[Authorization](https://discourse.charmhub.io/t/charmed-temporal-k8s-how-to-authorization/12587)
pages. Anonymous calls and calls whose token lacks the required permissions
fail with `Request unauthorized`. A system admin's token can administer all
namespaces.
