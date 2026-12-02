# Restrição de `TemplateInstance` para `cluster-admin` (via Red Hat ACM)

## Para que serve

Esta política do **Red Hat Advanced Cluster Management (ACM)** distribui e garante, em escala, uma `ValidatingAdmissionPolicy` nativa em todos os clusters OpenShift gerenciados elegíveis, bloqueando `CREATE`, `UPDATE` e `DELETE` de recursos `TemplateInstance` (`template.openshift.io/v1`) para qualquer usuário, grupo ou `ServiceAccount` sem permissão de `cluster-admin` — sem exigir OPA Gatekeeper nos clusters gerenciados.

> **Nota sobre escopo:** A política atua exclusivamente em operações de escrita (`CREATE`, `UPDATE`, `DELETE`). Operações de leitura (`GET`/`LIST`) continuam controladas pelo RBAC nativo do OpenShift.

---

## ⚠️ ALERTA DE REQUISITO DE VERSÃO

> **Obrigatório OpenShift (OCP) 4.17 ou superior nos clusters gerenciados (Kubernetes 1.30+).**
>
> O recurso `ValidatingAdmissionPolicy` (`admissionregistration.k8s.io/v1`) só existe por padrão a partir do **OCP 4.17**. O manifesto `placement.yaml` já inclui um filtro pela label `openshiftVersion-major-minor` para evitar que o ACM tente aplicar esta política em clusters **OCP 4.16 ou anteriores** (o que geraria estado `NonCompliant` por API inexistente).
>
> Para clusters **OCP ≤ 4.16**, utilize uma política com webhook externo (ex.: OPA Gatekeeper).

---

## Como funciona

1. **Distribuição (`Placement` + `PlacementBinding`):** O ACM seleciona automaticamente os `ManagedClusters` do `ClusterSet` configurado cuja label `openshiftVersion-major-minor` seja `4.17` ou superior.
2. **Governança (`Policy` / `ConfigurationPolicy`):** O ACM garante continuamente (`complianceType: musthave`) a existência e integridade da `ValidatingAdmissionPolicy` e do `ValidatingAdmissionPolicyBinding` em cada cluster gerenciado.
3. **Execução nos clusters gerenciados (CEL):** O próprio API Server do cluster gerenciado valida cada `CREATE`, `UPDATE` e `DELETE` em `templateinstances` (excluindo `/status`), liberando apenas:
   * Identidades com permissão `*` em escopo de cluster via `authorizer.group('*').resource('*').check('*').allowed()` (`cluster-admin` via usuário, grupo, `ServiceAccount` ou `system:masters`);
   * `ServiceAccounts` do namespace `openshift-controller-manager` (para reconciliação e remoção de `finalizers`).

> **Estratégia de rollout sem impacto:** Mantenha `remediationAction: enforce` na `Policy` do ACM (para que os objetos sejam criados) e altere `validationActions` no `ValidatingAdmissionPolicyBinding` para `["Audit", "Warn"]`. Após validar os logs de auditoria nos clusters gerenciados, altere para `["Deny", "Audit"]`.

---

## Requisitos

* **Hub Cluster:** Red Hat Advanced Cluster Management (ACM) instalado e operacional.
* **Managed Clusters:** OpenShift **4.17 ou superior**.
* **Namespace de políticas no Hub:** Namespace `policies` existente e vinculado ao `ManagedClusterSet` (ex.: `default`) via `ManagedClusterSetBinding`.
* CLI `oc` autenticada no **Hub Cluster** (para instalação/remoção/governança) e no **Managed Cluster** (para testes de admissão e auditoria).

### Verificar pré-requisitos no Hub
```bash
# Confirma se o namespace e o binding do ClusterSet existem
oc get namespace policies
oc get managedclustersetbinding -n policies

# Confirma os clusters gerenciados elegíveis (OCP 4.17+)
oc get managedclusters -l 'vendor=OpenShift,openshiftVersion-major-minor,openshiftVersion-major-minor notin (4.10,4.11,4.12,4.13,4.14,4.15,4.16)'
```

---

## Estrutura de arquivos

```text
acm/
├── README.md
└── manifests/
    ├── policy.yaml            # Policy + ConfigurationPolicy com VAP e VAPB
    ├── placement.yaml         # Seleção de ManagedClusters OCP 4.17+
    └── placementbinding.yaml  # Vinculação da Policy ao Placement
```

---

## Como instalar (via CLI — no Hub ACM)

> **Atenção:** Antes de aplicar, revise o `namespace` (`policies`), o `clusterSets` (`default`) e a lista de versões em `manifests/placement.yaml` conforme o seu ambiente.

### 1. Criar o namespace (se ainda não existir)
```bash
oc create namespace policies --dry-run=client -o yaml | oc apply -f -
```

### 2. Aplicar os manifestos no Hub
```bash
oc apply -f manifests/placement.yaml
oc apply -f manifests/policy.yaml
oc apply -f manifests/placementbinding.yaml
```

### 3. Verificar se a política foi propagada aos clusters gerenciados
```bash
oc get placementdecision -n policies -l cluster.open-cluster-management.io/placement=placement-vap-restrict-template-instance -o yaml
oc get policy policy-vap-restrict-template-instance -n policies
```
*Esperado:* `COMPLIANCE STATE` exibindo `Compliant` para todos os clusters selecionados.

---

## Como remover (via CLI — no Hub ACM)

### 1. Remover os manifestos do ACM no Hub
```bash
oc delete -f manifests/placementbinding.yaml
oc delete -f manifests/policy.yaml
oc delete -f manifests/placement.yaml
```

### 2. Remover os recursos nos clusters gerenciados (quando desejado)
> **Importante:** Por design do ACM, deletar uma `Policy` com `complianceType: musthave` interrompe a governança, mas **não apaga automaticamente** a `ValidatingAdmissionPolicy` já criada nos clusters gerenciados.

Se quiser remover o bloqueio nos clusters gerenciados, execute em cada cluster alvo (ou altere temporariamente `complianceType` para `mustnothave` antes de deletar a `Policy`):

```bash
oc delete validatingadmissionpolicybinding restrict-template-instance-to-cluster-admin-binding
oc delete validatingadmissionpolicy restrict-template-instance-to-cluster-admin
```

---

## Como verificar se houve alguma violação (via CLI)

### 1. No Hub ACM — Conformidade de distribuição da política
Verifica se todos os clusters gerenciados estão com a `ValidatingAdmissionPolicy` aplicada e intacta:

```bash
oc describe policy policy-vap-restrict-template-instance -n policies
```

### 2. No Managed Cluster — Tentativas bloqueadas/auditadas de acesso
As tentativas de usuários comuns tentando manipular `TemplateInstance` ficam registradas nos **logs de auditoria do API Server** do cluster gerenciado (habilitadas pela ação `Audit` no binding):

```bash
# Logs do openshift-apiserver (grupo template.openshift.io)
oc adm node-logs --role=master --path=openshift-apiserver/audit.log \
  | grep -E "restrict-template-instance-to-cluster-admin|validation_failure"

# Caso necessário, verifique também o kube-apiserver
oc adm node-logs --role=master --path=kube-apiserver/audit.log \
  | grep -E "restrict-template-instance-to-cluster-admin|validation_failure"
```

---

## Como testar no cluster em execução (via CLI — no Managed Cluster)

Conectado via `oc` em um dos **clusters gerenciados (OCP 4.17+)** onde o ACM aplicou a política (assumindo um usuário comum `gtkeeper` e um `cluster-admin` `admin`):

### 1. Confirmar que o ACM entregou os objetos no cluster
```bash
oc get validatingadmissionpolicy restrict-template-instance-to-cluster-admin
oc get validatingadmissionpolicybinding restrict-template-instance-to-cluster-admin-binding
```

### 2. Preparar projeto temporário
```bash
oc new-project test-vap-ti
oc adm policy add-role-to-user edit gtkeeper -n test-vap-ti
```

### 3. Testar `CREATE` — Negativo (`gtkeeper` bloqueado)
```bash
cat <<'EOF' | oc create --as=gtkeeper -n test-vap-ti -f -
apiVersion: template.openshift.io/v1
kind: TemplateInstance
metadata:
  name: teste-deny-gtkeeper
spec:
  template:
    apiVersion: template.openshift.io/v1
    kind: Template
    metadata:
      name: dummy-template
    objects: []
EOF
```
*Esperado:* `ValidatingAdmissionPolicy 'restrict-template-instance-to-cluster-admin' with binding 'restrict-template-instance-to-cluster-admin-binding' denied request: Acesso negado: o usuário 'gtkeeper' não possui permissão de cluster-admin para manipular TemplateInstance (operação: CREATE).`

### 4. Testar `CREATE` — Positivo (`admin` liberado)
```bash
cat <<'EOF' | oc create --as=admin -n test-vap-ti -f -
apiVersion: template.openshift.io/v1
kind: TemplateInstance
metadata:
  name: teste-allow-admin
spec:
  requester:
    username: gtkeeper
  template:
    apiVersion: template.openshift.io/v1
    kind: Template
    metadata:
      name: dummy-template
    objects: []
EOF
```
*Esperado:* `templateinstance.template.openshift.io/teste-allow-admin created`

### 5. Testar `UPDATE` — Negativo (`gtkeeper`) e Positivo (`admin`)
```bash
# Negativo (deve bloquear com operação: UPDATE)
oc annotate templateinstance teste-allow-admin teste=bloqueado --as=gtkeeper -n test-vap-ti

# Positivo (deve permitir)
oc annotate templateinstance teste-allow-admin teste=liberado --as=admin -n test-vap-ti
```

### 6. Testar `DELETE` — Negativo (`gtkeeper`) e Positivo (`admin`)
```bash
# Negativo (deve bloquear com operação: DELETE)
oc delete templateinstance teste-allow-admin --as=gtkeeper -n test-vap-ti

# Positivo (deve permitir)
oc delete templateinstance teste-allow-admin --as=admin -n test-vap-ti
```

### 7. Limpar ambiente de teste
```bash
oc delete project test-vap-ti
```
