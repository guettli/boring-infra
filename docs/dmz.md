# Goodbye DMZ

A *DMZ* is a network zone between the internet and the internal network, with firewalls on both
sides. Inside a zone, every server can reach every other server. When an attacker takes over
one of them, all its neighbors are open.

Kubernetes does not need zones. It protects each application on its own:

- **One namespace per application.** A *namespace* is a named area in the cluster. It holds the
  pods, services and secrets of one application.
- **Pods see each other only inside their namespace.** Traffic from other namespaces is
  blocked.
- **Everything else must be allowed explicitly**, with a *NetworkPolicy* in git. For example: the
  *ingress controller* (the reverse proxy that takes HTTP from outside and forwards it to the
  pods) may reach the web pods.

This is a first step toward *zero trust*: no connection is trusted just because it comes from
inside the network.

## The rule for every namespace

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: same-namespace-only
spec:
  podSelector: {}          # all pods in this namespace
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: {}  # only from pods in the same namespace
```

Not in `kube-system`: DNS, the ingress controller and the metrics server live there. DNS must
stay reachable from every namespace, the ingress controller from the internet, and the metrics
server from the API server. Use the rule for the namespaces of your applications.

## An explicit exception

The ingress controller runs in its own namespace, here `ingress`. k3s and RKE2 install their
ingress controller in `kube-system`; there, write `kube-system` instead of `ingress` below. The
ingress controller may reach the pods with the label `app: web`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-controller
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress
```

Policies add up: a pod accepts a connection when at least one policy allows it. A pull request
that adds an exception shows exactly who may talk to whom.

## Every namespace, in and out

A pod that no policy selects accepts everything. So the rule belongs in the YAML files of every
application, in git. Forget it in one namespace, and that namespace is open.

The rule controls incoming traffic. Outgoing traffic is still open: a pod can reach the internet
and the servers outside the cluster. Add `Egress` to `policyTypes` to close that, too. Then you
need exceptions for the pods in the same namespace, for DNS (the pods with the label
`k8s-app: kube-dns` in `kube-system`, port 53 UDP and TCP), for the API server, and for every
server outside the cluster.

The network plugin enforces the policies. k3s and RKE2 do this out of the box. With
[Cilium](https://cilium.io/), one `CiliumClusterwideNetworkPolicy` can set the rule for all
namespaces at once, see
[Cilium network policies](https://docs.cilium.io/en/stable/security/policy/).
Without such a plugin, Kubernetes accepts the YAML and silently ignores it.

## Read more

- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/),
  Kubernetes docs
- [Deny traffic from other namespaces](https://github.com/ahmetb/kubernetes-network-policy-recipes/blob/master/04-deny-traffic-from-other-namespaces.md)
  and more [network policy recipes](https://github.com/ahmetb/kubernetes-network-policy-recipes)
- [Cilium network policies](https://docs.cilium.io/en/stable/security/policy/)
- [BeyondCorp: A New Approach to Enterprise Security](https://research.google/pubs/beyondcorp-a-new-approach-to-enterprise-security/),
  Google's paper on leaving the trusted network behind
- [Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final), NIST SP 800-207

See these for more, or ask your favorite AI tool.
