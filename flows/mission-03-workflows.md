# Mission 03: Reviewed Mermaid Workflows

> Based on the seven reported Mission 3 experiments in `missions/03-deployments/notes.md`. These are reported observations, not independently reproduced terminal logs. Read each diagram top-to-bottom: situation, change, question, mechanism, result, key understanding. Controller loops are asynchronous; arrows show a logical learning path rather than guaranteed event timing.

## 1. Deployment ownership
**Mapped evidence:** Experiment 1

```mermaid
flowchart TB
 A["Situation: chefs Deployment<br/>replicas: 3"] --> Q{"Who owns the three NGINX Pods?"}
 Q --> D["Deployment: chefs"]
 D -->|owns| R["ReplicaSet: chefs-6cd9564575"]
 R -->|owns| P1["NGINX Pod 1"]
 R -->|owns| P2["NGINX Pod 2"]
 R -->|owns| P3["NGINX Pod 3"]
 P1 --> V["Verify: ownerReferences<br/>pod-template-hash: 6cd9564575"]
 P2 --> V
 P3 --> V
 V --> K["Key: ownership is not execution<br/>Deployment controller manages ReplicaSets;<br/>ReplicaSet controller maintains Pods"]
 classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e40af,stroke-width:1.5px
 classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:1.5px
 classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px
 classDef purple fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px
 class A,D,R blue
 class Q amber
 class P1,P2,P3,V green
 class K purple
```

**Accuracy note:** The reported Pod owner references pointed to the ReplicaSet, and its owner reference pointed to the Deployment. Revision 1; the Deployment had no owner.

## 2A. Deployment scaling
**Mapped evidence:** Experiment 2

```mermaid
flowchart TB
 A["Situation: chefs<br/>3 Pods; revision 1"] --> B["Change Deployment replicas: 3 to 5"]
 B --> Q{"Who adds the two Pods?"}
 Q --> C["Deployment controller sets ReplicaSet desired count to 5"]
 C --> D["ReplicaSet controller creates 2 Pods"]
 D --> E["Observed: 5 Ready; same ReplicaSet and revision"]
 E --> F["Scale Deployment back to 3"]
 F --> G["ReplicaSet controller removes 2 Pods"]
 G --> K["Key: scaling does not change Pod template or revision"]
 classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e40af,stroke-width:1.5px
 classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:1.5px
 classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px
 classDef purple fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px
 class A,B,F blue
 class Q amber
 class C,D,E,G green
 class K purple
```

**Accuracy note:** The two newly created Pods were removed during the reported scale-down; deletion order is not universally newest-first.

## 2B. Controller authority
**Mapped evidence:** Experiment 6, manual-scaling portion

```mermaid
flowchart TB
 A["Situation: active ReplicaSet 3; old ReplicaSet 0"] --> B["Change ReplicaSets directly:<br/>active 3 to 5; old 0 to 1"]
 B --> Q{"Will manual counts persist?"}
 Q --> C["ReplicaSet controllers may create temporary Pods"]
 C --> D["Deployment controller reconciles managed ReplicaSet counts"]
 D --> E["Observed: active 5 to 3; old 1 to 0"]
 E --> V["Verify: ScalingReplicaSet Events<br/>source: deployment-controller"]
 V --> K["Key: change Deployment intent,<br/>not its managed ReplicaSet counts"]
 classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e40af,stroke-width:1.5px
 classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:1.5px
 classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px
 classDef purple fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px
 class A,B blue
 class Q amber
 class C,D,E,V green
 class K purple
```

**Accuracy note:** Controller loops are asynchronous; temporary Pod creation and Deployment correction can overlap.

## 3. Rolling update
**Mapped evidence:** Experiment 3

```mermaid
flowchart TB
 A["Situation: 3 Pods on nginx:1.27"] --> B["Change image to nginx:1.27-alpine"]
 B --> Q{"How are old Pods replaced gradually?"}
 Q --> C["Deployment controller coordinates old and new ReplicaSets"]
 C --> L["maxSurge 25% = 1 extra<br/>maxUnavailable 25% = 0"]
 L --> N["New ReplicaSet scales up: 0, 1, 2, 3"]
 L --> O["Old ReplicaSet scales down: 3, 2, 1, 0"]
 N --> R["Result: new template at 3 replicas;<br/>old ReplicaSet at 0"]
 O --> R
 R --> K["Key: rollout coordinates overlapping ReplicaSet changes"]
 classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e40af,stroke-width:1.5px
 classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:1.5px
 classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px
 classDef purple fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px
 class A,B blue
 class Q amber
 class C,L,N,O,R green
 class K purple
```

**Accuracy note:** For three replicas the default percentage rounding is surge 1 and unavailable 0. Terminating Pods can make the visible Pod object count temporarily higher than the non-terminating surge bound.

## 4. Failed rollout
**Mapped evidence:** Experiment 4

```mermaid
flowchart TB
 A["Situation: 3 old Pods available"] --> B["Change image to nginx:doesnotexist"]
 B --> Q{"What if the new image cannot be pulled?"}
 Q --> C["New ReplicaSet requests a Pod"]
 C --> D["Observed: Pod Pending;<br/>container ImagePullBackOff"]
 D --> E["New Pod not Ready; 3 old Pods remain available"]
 E --> F["Inspect image, Pod Events and Deployment conditions"]
 F --> G["rollout status timeout: 60s (client wait)"]
 G --> H["Later: ProgressDeadlineExceeded (Deployment condition)"]
 H --> K["Key: no automatic rollback;<br/>READY 3/3 is not rollout success"]
 classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e40af,stroke-width:1.5px
 classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:1.5px
 classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px
 classDef purple fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px
 class A,B blue
 class Q,D amber
 class C,E,F,G,H green
 class K purple
```

**Accuracy note:** The reported status was READY 3/3, UP-TO-DATE 1, AVAILABLE 3. A command timeout is distinct from the Deployment progress deadline. Available Pods do not prove end-user traffic success.

## 5A. Default rollback
**Mapped evidence:** Experiment 5

```mermaid
flowchart TB
 A["Situation: revision 4 invalid image"] --> B["Run: kubectl rollout undo deploy/chefs"]
 B --> Q{"Which revision is selected?"}
 Q --> C["Previous revision 3: nginx:1.23"]
 C --> D["Deployment restores template as revision 5"]
 D --> E["Existing matching ReplicaSet reused:<br/>chefs-7b7658444c"]
 E --> F["Bad ReplicaSet scaled to 0; matching Pods retained"]
 F --> G["History observed: 1,2,3,4 to 1,2,4,5"]
 G --> K["Key: previous does not necessarily mean verified healthy"]
 classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e40af,stroke-width:1.5px
 classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:1.5px
 classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px
 classDef purple fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px
 class A,B blue
 class Q amber
 class C,D,E,F,G green
 class K purple
```

**Accuracy note:** A rollback can reuse a ReplicaSet and retain already-matching Pods. The history transition is a reported observation, not a universal numbering pattern.

## 5B. Explicit rollback
**Mapped evidence:** Experiment 6, rollback portion

```mermaid
flowchart TB
 A["Situation: revision 5 active"] --> B["Select revision 2 with rollout undo --to-revision=2"]
 B --> Q{"Which template returns?"}
 Q --> C["nginx:1.27-alpine"]
 C --> D["Deployment reconciles ReplicaSets for selected template"]
 D --> E["Matching ReplicaSet reused:<br/>chefs-5469ffbc97"]
 E --> F["Result: new revision 6"]
 F --> G["History observed: 1,2,4,5 to 1,4,5,6"]
 G --> K["Key: rollback selects an old template<br/>but records a new revision"]
 classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e40af,stroke-width:1.5px
 classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:1.5px
 classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px
 classDef purple fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px
 class A,B blue
 class Q amber
 class C,D,E,F,G green
 class K purple
```

**Accuracy note:** An explicit target must still be present in revision history; rollout success and application health need verification.

## 6A. Cascading deletion
**Mapped evidence:** Experiment 7, normal deletion and recreation

```mermaid
flowchart TB
 A["Situation: Deployment owns ReplicaSet;<br/>ReplicaSet owns Pods"] --> B["Delete Deployment normally"]
 B --> Q{"What happens to dependents?"}
 Q --> C["Garbage collection removes dependent ReplicaSet and Pods"]
 C --> D["Reapply chefs.yaml"]
 D --> E["Same template hash suffix; new object identities"]
 E --> K["Key: deletion removes ownership tree;<br/>recreation is not old revision history"]
 classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e40af,stroke-width:1.5px
 classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:1.5px
 classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px
 classDef purple fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px
 class A,B blue
 class Q amber
 class C,D,E green
 class K purple
```

**Accuracy note:** Deletion is asynchronous; the diagram shows the eventual result, not an instantaneous strict deletion order.

## 6B. Orphan deletion
**Mapped evidence:** Experiment 7, orphaning and cleanup

```mermaid
flowchart TB
 A["Situation: Deployment owns ReplicaSet;<br/>ReplicaSet owns 3 Pods"] --> B["Delete Deployment with --cascade=orphan"]
 B --> Q{"Do ReplicaSet and Pods remain?"}
 Q --> C["ReplicaSet remains without Deployment owner; Pods remain"]
 C --> D["Delete one ReplicaSet-managed Pod"]
 D --> E["ReplicaSet controller creates replacement Pod"]
 E --> F["Delete orphan ReplicaSet normally"]
 F --> G["Dependent Pods removed; no chefs resources remain"]
 G --> K["Key: orphaning removes parent ownership,<br/>not ReplicaSet reconciliation"]
 classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e40af,stroke-width:1.5px
 classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:1.5px
 classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px
 classDef purple fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px
 class A,B blue
 class Q amber
 class C,D,E,F,G green
 class K purple
```

**Accuracy note:** Re-adoption by a new Deployment was not tested; do not claim it happened.

## Source references
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Garbage collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/)
- [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

## Repository integration
Proposed file: `flows/mission-03-workflows.md`. Keep existing `flows/README.md`, PNGs, mission notes, `chefs.yaml`, `progress.json` and `index.html` unchanged until separately reviewed. This file is a proposed replacement for the currently staged, uncommitted `flows/mission-03-workflows.md` only.

**Change manifest:** Updated: full `ReplicaSet`/`ReplicaSets` terminology, consistent controller labels, valid node styling declarations. Preserved: nine diagrams, experiment mappings, recorded revision history, ReplicaSet names, technical caveats, and official sources. Deferred: commit, push, PNG export and live-cluster verification.
