# Notes for AI agents

This file holds the decisions of Thomas (the author) that are not visible in the docs. They are
decided: do not reopen them. Thomas sometimes changes his mind; then update this file in the
same pull request.

## Who it is for

Datacenter ops colleagues who know only Windows. [shellenv](https://github.com/guettli/shellenv)
gets them to the command line, git and CI/CD. boring-infra is the next step: GitOps and
Kubernetes. The pages moved here from shellenv on 2026-12-01.

## Docs style

- The same style as shellenv (see its AGENTS.md): English, short sentences, talk to "you".
  Lines wrapped at about 100 characters.
- Link the upstream docs instead of copying them. Each content page ends with
  "See ... for more, or ask your favorite AI tool."
- Link shellenv pages with full URLs (`https://guettli.github.io/shellenv/...`) instead of
  explaining the basics again.
- Plain text must be true without shellenv. Say it when something is a shellenv feature.
- The start page says that these pages are Thomas's personal opinions (signed quote).
- Thomas's opinions are signed quotes, for example `*... — Thomas, author of boring-infra*`.
  Not "the best".
- GitHub is the example host.
- Page order (mkdocs.yml nav): Start, GitOps, Kubernetes, then the goals (Dumb nodes, Drain and
  reboot, Storage, Workloads), then RWX is dead, Piraeus, Goodbye DMZ. Every page must be in
  the nav (`validation.nav.omitted_files`).
- Check with `NO_MKDOCS_2_WARNING=1 uvx --from mkdocs-material==9.8.2 mkdocs build --strict`
  (the version in `.github/workflows/pages.yml`).

## Out of scope

Do not add:

- Terraform as an example (nodes.md says: no Terraform)
- an Ansible playbook example (Ansible is only for Linux machines you manage yourself)
- Ceph and Longhorn as a recommendation (rwx.md says: avoid them, because of operational
  complexity; DRBD, used by Piraeus, is mature and battle-tested)
- a service mesh or shared network storage as a recommendation (they appear only as things the
  goals reject)
- the word "serious" for this site (Thomas renamed it: use "boring")

## Decisions

- **The goal is Kubernetes:** k3s for a single machine, RKE2 with Cilium for real clusters,
  Cluster API in the long run. Ansible only for Linux machines you manage yourself.
- **GitOps:** Flux or Argo CD pull from git. CI only builds and checks, and has no cluster
  credentials. Protect `main`: every change needs a pull request with green CI and a review.
- **Secrets:** sops with an age key in `.env`, which must be in `.gitignore`. The cluster
  (Flux, or Argo CD via a plugin) has its own key; CI has no production key.
- **The goal pages** (`nodes.md`, `drain.md`, `storage.md`, `workloads.md`, and "Rendered
  manifests" in `gitops.md`) hold Thomas's goals (disposable nodes, weekly reboots, no forced
  drain, stateless applications and no shared network storage, pre-rendered YAML for
  Flux/Argo, no service mesh, VMs only via KubeVirt). Do not soften them.
- **Goodbye DMZ** (`dmz.md`): no network zones. One namespace per application, pods see each
  other only inside their namespace, everything else must be allowed explicitly with a
  NetworkPolicy in git.
- **Piraeus** (`piraeus.md`) is only for legacy workloads: the disks of KubeVirt VMs and RWX
  shares for old applications (`rwx.md`). Cloud-native applications do not need it.
- **RWX is dead** (`rwx.md`): cloud-native applications use object storage (S3), not a shared
  file system. RWX only for legacy applications, via Piraeus.

## Workflow

1. Work on a branch. Before pushing, the strict mkdocs build passes. Then open a pull request.
2. A subagent (or a second agent) reviews the diff before every merge. Fix what it finds.
3. CI must be green. Check the exit code of `gh pr checks`; a pipe like
   `gh pr checks N | cut ...` hides a failure.
4. Squash-merge to main. Pages deploys from main.
