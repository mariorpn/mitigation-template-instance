# Restrição de `TemplateInstance` para `cluster-admin` (OpenShift Standalone — sem ACM)

## Para que serve

Esta política nativa do Kubernetes/OpenShift (`ValidatingAdmissionPolicy`) bloqueia operações de criação (`CREATE`), edição (`UPDATE`) e exclusão (`DELETE`) de recursos `TemplateInstance` (`template.openshift.io/v1`) para qualquer usuário, grupo ou `ServiceAccount` que não possua permissão de `cluster-admin` — sem necessidade de instalar OPA Gatekeeper ou webhooks externos.

> **Nota sobre escopo:** A política atua exclusivamente em operações de escrita (`CREATE`, `UPDATE`, `DELETE`). Operações de leitura (`GET`/`LIST`) continuam controladas pelo RBAC nativo do OpenShift.

---

## ⚠️ ALERTA DE REQUISITO DE VERSÃO

> **Obrigatório OpenShift (OCP) 4.17 ou superior (Kubernetes 1.30+).**
>
> O recurso `ValidatingAdmissionPolicy` (`admissionregistration.k8s.io/v1`) só está disponível por padrão a partir do **OCP 4.17**. Em clusters **OCP 4.16 ou anteriores**, esta abordagem **não funciona** — nesses casos, utilize uma solução baseada em webhook externo (como OPA Gatekeeper).

---

## Como funciona

A política roda nativamente dentro do API Server usando expressões **CEL** (*Common Expression Language*):

1. **Interceptação (`ValidatingAdmissionPolicy`):** Intercepta `CREATE`, `UPDATE` e `DELETE` em `templateinstances` (`template.openshift.io/v1`). Como o recurso é declarado sem `/*`, atualizações no subresource `/status` são ignoradas automaticamente.
2. **Validação em tempo real:** A requisição só é autorizada se atender a uma das duas condições:
   * A consulta interna ao RBAC (`authorizer.group('*').resource('*').check('*').allowed()`) confirmar permissão `*` em escopo de cluster (cobre automaticamente `system:masters`, usuários, grupos e `ServiceAccounts` com `cluster-admin`); **ou**
   * A requisição vier de uma `ServiceAccount` do namespace `openshift-controller-manager` (necessário para reconciliação e remoção de `finalizers` pelo próprio OpenShift).
3. **Ação (`ValidatingAdmissionPolicyBinding`):** Aplica `Deny` (bloqueio imediato) e `Audit` (registro explícito nos logs de auditoria do API Server). Para rollout sem impacto, pode-se iniciar com `["Audit", "Warn"]`.

---

## Requisitos

* **OpenShift Container Platform (OCP) 4.17+** (`admissionregistration.k8s.io/v1` com suporte a `ValidatingAdmissionPolicy`).
* CLI `oc` autenticada com permissão de `cluster-admin`.

Valide o suporte no cluster antes de aplicar:

```bash
oc api-resources --api-group=admissionregistration.k8s.io | grep validatingadmissionpolic
```
*Esperado:* Deve listar `validatingadmissionpolicies` e `validatingadmissionpolicybindings`.

---

## Estrutura de arquivos

```text
standalone-ocp/
├── README.md
└── manifests/
    ├── validatingadmissionpolicy.yaml         # Regra CEL de validação
    └── validatingadmissionpolicybinding.yaml  # Vinculação da política (Deny + Audit)
```

---

## Como instalar (via CLI)

### 1. Aplicar os manifestos
```bash
oc apply -f manifests/validatingadmissionpolicy.yaml
oc apply -f manifests/validatingadmissionpolicybinding.yaml
```

### 2. Confirmar que a política foi compilada sem erros
```bash
oc get validatingadmissionpolicy restrict-template-instance-to-cluster-admin -o yaml
oc get validatingadmissionpolicybinding restrict-template-instance-to-cluster-admin-binding
```
*Verificação:* Em `status.typeChecking` não deve haver `expressionWarnings`.

> **Rollout gradual (opcional):** Caso queira observar antes de bloquear, altere `validationActions` para `["Audit", "Warn"]` no arquivo `validatingadmissionpolicybinding.yaml` antes de aplicar.

---

## Como remover (via CLI)

Remova na ordem inversa (`Binding` primeiro, depois `Policy`):

```bash
oc delete -f manifests/validatingadmissionpolicybinding.yaml
oc delete -f manifests/validatingadmissionpolicy.yaml
```

---

## Como verificar se houve alguma violação (via CLI)

Diferente de webhooks externos (como o Gatekeeper), a `ValidatingAdmissionPolicy` nativa não cria objetos `Event` nos namespaces. As violações ficam registradas nos **logs de auditoria do API Server** com a anotação `validation.policy.admission.k8s.io/validation_failure` (habilitada pela ação `Audit`).

### Consultar violações nos logs de auditoria dos control planes
```bash
# Logs do openshift-apiserver (responsável pelo grupo template.openshift.io)
oc adm node-logs --role=master --path=openshift-apiserver/audit.log \
  | grep -E "restrict-template-instance-to-cluster-admin|validation_failure"

# Caso necessário, verifique também o kube-apiserver
oc adm node-logs --role=master --path=kube-apiserver/audit.log \
  | grep -E "restrict-template-instance-to-cluster-admin|validation_failure"
```

---

## Como testar no cluster em execução (via CLI)

Os testes abaixo assumem a existência de um usuário comum (`gtkeeper`) e um usuário com `cluster-admin` (`admin`).

### 1. Preparar projeto temporário
Dê a role `edit` ao usuário comum para que a requisição passe pelo RBAC do namespace e chegue até a `ValidatingAdmissionPolicy`:

```bash
oc new-project test-vap-ti
oc adm policy add-role-to-user edit gtkeeper -n test-vap-ti
```

### 2. Testar `CREATE` — Negativo (`gtkeeper` bloqueado)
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

### 3. Testar `CREATE` — Positivo (`admin` liberado)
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

*(Nota: `spec.requester.username: gtkeeper` é definido propositalmente para que o teste de `UPDATE` passe pela validação nativa de requester do OpenShift e chegue até a `ValidatingAdmissionPolicy`.)*

### 4. Testar `UPDATE` — Negativo (`gtkeeper`) e Positivo (`admin`)
```bash
# Negativo (deve bloquear com operação: UPDATE)
oc annotate templateinstance teste-allow-admin teste=bloqueado --as=gtkeeper -n test-vap-ti

# Positivo (deve permitir)
oc annotate templateinstance teste-allow-admin teste=liberado --as=admin -n test-vap-ti
```

### 5. Testar `DELETE` — Negativo (`gtkeeper`) e Positivo (`admin`)
```bash
# Negativo (deve bloquear com operação: DELETE)
oc delete templateinstance teste-allow-admin --as=gtkeeper -n test-vap-ti

# Positivo (deve permitir)
oc delete templateinstance teste-allow-admin --as=admin -n test-vap-ti
```

### 6. Limpar ambiente de teste
```bash
oc delete project test-vap-ti
```
