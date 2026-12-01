# GitOps

**GitOps** means: git decides what runs. A merged pull request is the only way a change
reaches production.

The desired state of your systems is in a git repository. Nobody changes production by hand,
so git always tells the truth: what is merged is what runs, and the history shows who changed
what and why. No more changes via ssh, see
[look, don't touch](https://guettli.github.io/shellenv/ssh/#look-dont-touch).

[Flux](https://fluxcd.io/) or [Argo CD](https://argo-cd.readthedocs.io/) run in the
Kubernetes cluster, watch the repository and apply every change. They *pull* from git.

With Flux or Argo CD, [CI](https://guettli.github.io/shellenv/ci-cd/#ci) only builds and
checks. It does not run `kubectl apply`, and it has no credentials for the cluster. It may
render YAML and commit it to the pull request branch, see
[rendered manifests](#rendered-manifests).

Protect `main`: nobody pushes to it directly, not even admins. Every change needs a pull request,
and the pull request needs green CI and a review. On GitHub, a ruleset for `main` does this
(**Settings**, **Rules**, **Rulesets**).

## Rendered manifests: GitOps applies plain YAML { #rendered-manifests }

Flux and Argo CD *can* render Helm charts in the cluster. Do not let them: they apply only
plain, pre-rendered YAML from git. A Helm chart is a package of templates; *rendering* turns it
into plain YAML. You render the charts in CI first, for example with
[`helm template`](https://helm.sh/docs/helm/helm_template/), and commit the result: the
[Rendered Manifests Pattern](https://akuity.io/blog/the-rendered-manifests-pattern). The
pull request then shows exactly what changes in the cluster, and the cluster never sees a
template.

See the [Flux docs](https://fluxcd.io/flux/) and the
[Argo CD docs](https://argo-cd.readthedocs.io/) for more, or ask your favorite AI tool.

## Secrets in git: sops and age { #sops }

GitOps needs secrets, too: the database password of an app, an API key, a TLS key.
They cannot stay only in your [`.env`](https://guettli.github.io/shellenv/secrets/), because
the cluster needs them. So you commit them, but encrypted:

- [sops](https://getsops.io/) encrypts the values in YAML files. The YAML keys (the names) stay
  readable, so a diff still shows *which* secret changed.
- [age](https://age-encryption.org/) does the encryption. Like GPG, it uses *public-key
  encryption*: anyone can encrypt with a **public key**, only the matching **private key**
  decrypts. age is simpler than GPG, and its keys are short.

```bash
mise use sops age        # install both for this project
age-keygen               # prints a new key pair
```

The output has two parts. The **public key** (`age1...`) may be in git: everyone can encrypt
with it. The **private key** (`AGE-SECRET-KEY-1...`) decrypts. Never commit it.

1. Put the private key into the project's `.env`. If the project's `mise.toml` has
   `_.file = ".env"` (see [Secrets in .env](https://guettli.github.io/shellenv/secrets/)), mise
   sets the variable when you `cd` into the project, and sops finds it:

    ```bash
    SOPS_AGE_KEY=AGE-SECRET-KEY-1...
    ```

    `.env` **must** be in `.gitignore`. Check it with `git status --ignored`. Keep a copy of the
    private key in your password manager: if you lose it, the secrets are lost too.

    This key decrypts every secret in the repository. An AI agent that can read `.env` can
    read the key, too. Do not give agents the production key.

2. Commit a `.sops.yaml` with the public keys. It tells sops which files to encrypt for whom.
   Give every person and the cluster their own key, separated by commas:

    ```yaml
    creation_rules:
      - path_regex: secrets/.*\.yaml$
        age: age1...alice,age1...bob,age1...flux
    ```

3. Create or change a secret file. sops opens it decrypted in your editor and saves it
   encrypted:

    ```bash
    sops edit secrets/prod.yaml
    sops decrypt secrets/prod.yaml   # show it decrypted
    ```

4. Commit `secrets/prod.yaml`. It is encrypted, so this is fine.

When someone leaves, remove their public key from `.sops.yaml` and run
`sops updatekeys secrets/prod.yaml`. They may still have old copies, so change the secrets
themselves, too.

CI needs no key: the encrypted files pass through CI as they are. Only a CI job that really
needs a secret (for example for a test database) gets a key, and then its own key, not the
production key.

Flux can [decrypt sops files](https://fluxcd.io/flux/guides/mozilla-sops/) itself, with its own
key stored in the cluster. Argo CD has no sops support of its own; it needs a plugin, see
[Secret Management](https://argo-cd.readthedocs.io/en/stable/operator-manual/secret-management/).

See the [sops docs](https://getsops.io/docs/) for more, or ask your favorite AI tool.

