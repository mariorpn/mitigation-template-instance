# Política OPA Gatekeeper — Restrição de `TemplateInstance` para `cluster-admin`

## Para que serve

Esta política do OPA Gatekeeper bloqueia operações de criação (`CREATE`), edição (`UPDATE`) e exclusão (`DELETE`) de recursos `TemplateInstance` (`template.openshift.io/v1`) no OpenShift (OCP) para qualquer usuário, grupo ou `ServiceAccount` que não possua a ClusterRole `cluster-admin` — permitindo, opcionalmente, liberar identidades específicas por meio de uma lista de exceção (`exemptUsers`).

> **Nota sobre escopo:** O Gatekeeper atua exclusivamente em operações de escrita (`CREATE`, `UPDATE`, `DELETE`). Operações de leitura (`GET`/`LIST`) continuam sendo controladas pelo RBAC nativo do OpenShift.

---

## Como funciona

Como o `AdmissionReview` enviado ao webhook do Gatekeeper contém apenas `username` e `groups` (sem as roles de RBAC), a política usa **Referential Constraints**:

1. **Sincronização de RBAC (`Config`):** O Gatekeeper mantém em cache (`data.inventory`) todos os objetos `ClusterRoleBinding` do cluster.
2. **Validação (`ConstraintTemplate`):** Ao interceptar uma operação `CREATE`, `UPDATE` ou `DELETE` em um `TemplateInstance`, a regra em Rego permite a requisição apenas se:
   * O usuário pertencer ao grupo `system:masters` (ex.: `system:admin`); **ou**
   * O usuário, um de seus grupos ou sua `ServiceAccount` estiver listado em algum `ClusterRoleBinding` vinculado à `ClusterRole` `cluster-admin`; **ou**
   * O usuário (ou `ServiceAccount`) estiver explicitamente listado em `spec.parameters.exemptUsers` na `Constraint`; **ou**
   * A atualização for no subresource `/status`; **ou**
   * A requisição vier de uma `ServiceAccount` do `openshift-controller-manager` (necessário para reconciliação e remoção de `finalizers` pelo próprio OpenShift).
3. **Aplicação (`Constraint`):** Usa `enforcementAction: scoped` direcionado exclusivamente para `validation.gatekeeper.sh`, `audit.gatekeeper.sh` e `gator.gatekeeper.sh`. Isso evita erros de geração de `ValidatingAdmissionPolicyBinding` em clusters OCP sem a API de VAP habilitada e garante a execução dos testes locais com o `gator`.

> **Alerta de Compatibilidade (OPA Gatekeeper)**
> * **Versão mínima recomendada:** Gatekeeper **v3.6.0+** (Rego v0 puro + `templates.gatekeeper.sh/v1`).
> * **Gatekeeper v3.19+ / v3.21:** Totalmente compatível. O uso de `scopedEnforcementActions` na `Constraint` evita avisos de `ValidatingAdmissionPolicyBinding` no `gatekeeper-audit`.
> * **Nota sobre o `Config` com Gatekeeper Operator:** Em clusters gerenciados pelo Gatekeeper Operator, o objeto `Config` possui `ownerReferences` do Operator. Ao atualizar a sincronização, prefira `oc patch` (conforme instruído abaixo) para não sobrescrever `spec.match.excludedNamespaces`.

> **ALERTA — Verbos interceptados pelo `ValidatingWebhook` (`CREATE`, `UPDATE` e `DELETE`)**
>
> Para que esta política bloqueie efetivamente todas as operações de escrita em `TemplateInstance`, o `ValidatingWebhookConfiguration` do Gatekeeper **precisa estar configurado para interceptar `CREATE`, `UPDATE` e `DELETE`**.
>
> Caso algum desses verbos não esteja habilitado no webhook (por exemplo, se o cluster interceptar apenas `CREATE` e `UPDATE`), qualquer requisição usando o verbo ausente **não será enviada ao Gatekeeper** e passará sem validação.
>
> **1. Verifique os verbos ativos atualmente:**
> ```bash
> oc get validatingwebhookconfiguration gatekeeper-validating-webhook-configuration \
>   -o jsonpath='{range .webhooks[*]}{.name}: {.rules[*].operations}{"\n"}{end}'
> ```
>
> **2. Aplique o patch na configuração do Gatekeeper (via Gatekeeper Operator):**
> Se algum dos verbos (`CREATE`, `UPDATE`, `DELETE`) estiver ausente, aplique o patch no recurso **`Gatekeeper`** (não edite o `ValidatingWebhookConfiguration` diretamente, pois o Operator reverte alterações manuais):
> ```bash
> oc patch gatekeeper gatekeeper --type='merge' -p '{
>   "spec": {
>     "webhook": {
>       "operations": [
>         "CREATE",
>         "UPDATE",
>         "DELETE"
>       ]
>     }
>   }
> }'
> ```
> *(Caso o seu cluster também utilize o verbo `CONNECT` em outras políticas, mantenha `"CONNECT"` na lista acima. Confira antes com `oc get gatekeeper gatekeeper -o jsonpath='{.spec.webhook.operations}'`.)*
>
> **3. Valide se o Operator atualizou o webhook:**
> ```bash
> oc get validatingwebhookconfiguration gatekeeper-validating-webhook-configuration \
>   -o jsonpath='{range .webhooks[*]}{.name}: {.rules[*].operations}{"\n"}{end}'
> ```
> *Resultado esperado:* `validation.gatekeeper.sh` exibindo `["CREATE","UPDATE","DELETE"]` (ou `["*"]`).

---

## Estrutura de arquivos

```text
.
├── policies
│   └── instance-template-allow-only-cluster-admin
│       ├── manifests
│       │   ├── config.yaml                  # Sincronização de ClusterRoleBinding no cache do Gatekeeper
│       │   ├── constrainttemplate.yaml      # Definição da política em Rego v0 (com parâmetro exemptUsers)
│       │   └── constraint.yaml              # Aplicação da política em modo deny (scoped) e lista de exceções
│       └── tests
│           ├── samples
│           │   ├── allow-create-admin-group.yaml    # Liberação CREATE para grupo cluster-admin
│           │   ├── allow-create-admin-sa.yaml       # Liberação CREATE para ServiceAccount cluster-admin
│           │   ├── allow-create-admin-user.yaml     # Liberação CREATE para usuário cluster-admin
│           │   ├── allow-create-exempt-user.yaml    # Liberação CREATE para usuário em exemptUsers
│           │   ├── allow-create-system-masters.yaml # Liberação CREATE para system:masters
│           │   ├── allow-delete-exempt-user.yaml    # Liberação DELETE para usuário em exemptUsers
│           │   ├── allow-update-exempt-user.yaml    # Liberação UPDATE para usuário em exemptUsers
│           │   ├── allow-update-ocp-controller.yaml # Liberação UPDATE para openshift-controller-manager
│           │   ├── allow-update-status.yaml         # Liberação UPDATE para subresource /status
│           │   ├── deny-create-gtkeeper.yaml        # Bloqueio CREATE para usuário comum
│           │   ├── deny-delete-gtkeeper.yaml        # Bloqueio DELETE para usuário comum
│           │   ├── deny-update-gtkeeper.yaml        # Bloqueio UPDATE para usuário comum
│           │   └── inventory-crb.yaml               # Mock de ClusterRoleBinding (cluster-admin)
│           └── suite.yaml                   # Suíte de testes unitários para o gator
└── README.md
```

---

## Como configurar exceções (`exemptUsers`)

Para liberar usuários específicos ou `ServiceAccounts` sem conceder `cluster-admin`, edite apenas o bloco `spec.parameters.exemptUsers` em `policies/instance-template-allow-only-cluster-admin/manifests/constraint.yaml`:

```yaml
  parameters:
    exemptUsers:
      - "usuario-excecao"
      - "system:serviceaccount:meu-namespace:minha-sa"
```

* A exceção libera as três operações (`CREATE`, `UPDATE` e `DELETE`) sem alterar a regra principal.
* Se nenhuma exceção for necessária, basta omitir `parameters` ou deixar `exemptUsers: []`.
* **Lembretes:** O usuário listado em `exemptUsers` ainda precisa ter permissão de **RBAC** no namespace (ex.: `edit` ou `admin`). No `UPDATE`, continua valendo a validação nativa do OpenShift (`spec.requester.username`): o usuário consegue editar `TemplateInstances` criados por ele mesmo, mas não os criados por terceiros.

---

## Como instalar (via CLI)

### 1. Habilitar o sync de `ClusterRoleBinding` no Gatekeeper

Se o recurso `Config` **já existir** (padrão do Gatekeeper Operator em `openshift-gatekeeper-system`), use `oc patch` para preservar as exclusões de namespaces do OpenShift:

```bash
oc patch config config -n openshift-gatekeeper-system --type='merge' -p '{
  "spec": {
    "sync": {
      "syncOnly": [
        {
          "group": "rbac.authorization.k8s.io",
          "version": "v1",
          "kind": "ClusterRoleBinding"
        }
      ]
    }
  }
}'
```

Caso o `Config` ainda não exista, aplique o manifesto diretamente:

```bash
oc apply -f policies/instance-template-allow-only-cluster-admin/manifests/config.yaml
```

### 2. Aplicar o `ConstraintTemplate`

```bash
oc apply -f policies/instance-template-allow-only-cluster-admin/manifests/constrainttemplate.yaml
```

Confirme que o template foi aceito e o CRD foi criado (`status.created: true` e sem `errors`):

```bash
oc get constrainttemplate ocprestricttemplateinstance -o yaml
```

### 3. Aplicar a `Constraint`

```bash
oc apply -f policies/instance-template-allow-only-cluster-admin/manifests/constraint.yaml
```

Confirme que ambos os pods (`gatekeeper-audit` e `gatekeeper-controller-manager`) reportam `enforced: true` sem erros:

```bash
oc get ocprestricttemplateinstance restrict-template-instance-to-cluster-admin -o yaml
```

---

## Como remover (via CLI)

Remova na ordem inversa (`Constraint` primeiro, depois `ConstraintTemplate`):

```bash
oc delete -f policies/instance-template-allow-only-cluster-admin/manifests/constraint.yaml
oc delete -f policies/instance-template-allow-only-cluster-admin/manifests/constrainttemplate.yaml
```

> **Opcional:** Se nenhuma outra política do Gatekeeper depender do cache de `ClusterRoleBinding`, remova o bloco `spec.sync` do objeto `Config` em `openshift-gatekeeper-system`. Não delete o `Config` inteiro se ele for gerenciado pelo Gatekeeper Operator.

---

## Como verificar se houve alguma violação (via CLI)

### 1. Eventos de bloqueio em tempo real no cluster
```bash
# Bloqueios efetivos (modo deny)
oc get events -A --field-selector reason=FailedAdmission

# Violações registradas em modo dryrun (caso esteja testando em dryrun)
oc get events -A --field-selector reason=DryrunViolation
```

### 2. Status de auditoria da `Constraint`
```bash
oc describe ocprestricttemplateinstance restrict-template-instance-to-cluster-admin
```

### 3. Logs do webhook do Gatekeeper
```bash
oc logs -n openshift-gatekeeper-system -l control-plane=controller-manager --tail=200 \
  | grep -i "restrict-template-instance-to-cluster-admin"
```

---

## Como instalar o binário do `gator`

Instale a versão do `gator` compatível com a versão do Gatekeeper do seu cluster (ex.: **v3.21.1**).

### Linux (amd64)
```bash
GATOR_VERSION="v3.21.1"
curl -LO "[https://github.com/open-policy-agent/gatekeeper/releases/download/$](https://github.com/open-policy-agent/gatekeeper/releases/download/$){GATOR_VERSION}/gator-${GATOR_VERSION}-linux-amd64.tar.gz"
tar -xzf "gator-${GATOR_VERSION}-linux-amd64.tar.gz"
sudo mv gator /usr/local/bin/
rm -f "gator-${GATOR_VERSION}-linux-amd64.tar.gz"
gator --version
```

### macOS (Homebrew)
```bash
brew install gator
gator --version
```

---

## Como executar os testes unitários (`gator`)

A partir da raiz do repositório, execute:

```bash
# Executa apenas esta política
gator verify -v policies/instance-template-allow-only-cluster-admin/tests/suite.yaml

# Ou executa recursivamente todas as políticas dentro de policies/
gator verify -v policies/...
```

**Resultado esperado:** Todos os **12 cenários** da suíte `restrict-template-instance-suite` retornando `PASS`.

---

## Detalhamento dos testes unitários

Todos os 12 testes compartilham o arquivo **`samples/inventory-crb.yaml`**, que simula o cache `data.inventory` do Gatekeeper com um `ClusterRoleBinding` concedendo a role `cluster-admin` a três identidades fictícias: o usuário `admin`, o grupo `ocp-admins` e a ServiceAccount `deployer` (do namespace `infra`).

Os casos foram divididos em quatro blocos para cobrir cada ramificação da regra em Rego:

### 1. Cenários de bloqueio (usuário comum)

Validam se a regra `is_restricted_operation` intercepta corretamente as três operações de escrita quando o usuário (`gtkeeper`, apenas no grupo `system:authenticated`) **não** tem `cluster-admin` nem está em `exemptUsers`.

| Caso de teste | O que simula | O que valida na política |
| :--- | :--- | :--- |
| **`deny-create-regular-user`** | `gtkeeper` tentando criar (`CREATE`) um `TemplateInstance`. | Garante que a criação é bloqueada e que a mensagem retorna `operação: CREATE`. |
| **`deny-update-regular-user`** | `gtkeeper` tentando editar (`UPDATE`) um `TemplateInstance`. | Garante que a edição direta no objeto é bloqueada e retorna `operação: UPDATE`. |
| **`deny-delete-regular-user`** | `gtkeeper` tentando excluir (`DELETE`) um `TemplateInstance` (enviando o recurso em `oldObject`, como faz o API Server no delete). | Garante que a exclusão é bloqueada e retorna `operação: DELETE`. |

### 2. Cenários de liberação (`cluster-admin`)

Validam as quatro formas distintas pelas quais uma requisição pode ser reconhecida como `cluster-admin` pela regra `is_cluster_admin`. Todos devem passar com `0` violações (`violations: no`).

| Caso de teste | O que simula | O que valida na política |
| :--- | :--- | :--- |
| **`allow-create-cluster-admin-user`** | Usuário `admin` criando um `TemplateInstance`. | Testa `subject.kind == "User"` (vínculo direto do usuário no `ClusterRoleBinding`). |
| **`allow-create-cluster-admin-group`** | Usuário `carlos` (que não está listado por nome, mas pertence ao grupo `ocp-admins`). | Testa `subject.kind == "Group"` (herança de `cluster-admin` via grupo). |
| **`allow-create-cluster-admin-sa`** | ServiceAccount `system:serviceaccount:infra:deployer`. | Testa `subject.kind == "ServiceAccount"` e a montagem do formato `system:serviceaccount:<namespace>:<name>`. |
| **`allow-create-system-masters`** | Usuário `system:admin` pertencente ao grupo `system:masters` (que **não** está no `inventory-crb.yaml`). | Testa a exceção nativa para `system:masters`, garantindo que o superusuário do OCP nunca fique trancado fora mesmo sem `ClusterRoleBinding` explícito. |

### 3. Cenários de salvaguarda do OpenShift

Validam as duas exceções criadas para evitar que o bloqueio de `UPDATE` quebre o funcionamento interno do OpenShift. Ambos devem retornar `violations: no`.

| Caso de teste | O que simula | O que valida na política |
| :--- | :--- | :--- |
| **`allow-update-openshift-controller`** | ServiceAccount `system:serviceaccount:openshift-controller-manager:template-instance-controller` fazendo `UPDATE`. | Testa `is_openshift_template_controller`, garantindo que os controladores internos do OCP consigam reconciliar o recurso e manipular `finalizers` na criação/exclusão. |
| **`allow-update-status-subresource`** | Usuário comum `gtkeeper` fazendo `UPDATE` com `subResource: status`. | Testa `is_status_subresource`, garantindo que atualizações restritas ao endpoint `/status` não disparem bloqueio indevido. |

### 4. Cenários de exceção (`exemptUsers`)

Validam que um usuário listado em `spec.parameters.exemptUsers` na `Constraint` (`usuario-excecao`, ausente do `inventory-crb.yaml`) consegue executar todas as operações de escrita sem possuir `cluster-admin`. Todos devem retornar `violations: no`.

| Caso de teste | O que simula | O que valida na política |
| :--- | :--- | :--- |
| **`allow-create-exempt-user`** | `usuario-excecao` criando (`CREATE`) um `TemplateInstance`. | Garante que `is_exempt_user` libera a criação. |
| **`allow-update-exempt-user`** | `usuario-excecao` editando (`UPDATE`) um `TemplateInstance`. | Garante que `is_exempt_user` libera a edição. |
| **`allow-delete-exempt-user`** | `usuario-excecao` excluindo (`DELETE`) um `TemplateInstance`. | Garante que `is_exempt_user` libera a exclusão. |

---

## Como testar no cluster em execução (via CLI)

Os testes abaixo assumem que existem no cluster um usuário comum (`gtkeeper`), um usuário com `cluster-admin` (`admin`) e, opcionalmente, um usuário listado em `exemptUsers` (`usuario-excecao`).

### 1. Preparar projeto temporário
```bash
oc new-project test-gk-ti
oc adm policy add-role-to-user edit gtkeeper -n test-gk-ti
oc adm policy add-role-to-user edit usuario-excecao -n test-gk-ti
```

### 2. Testar `CREATE` com usuário comum (deve bloquear)
```bash
cat <<'EOF' | oc create --as=gtkeeper -n test-gk-ti -f -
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
*Esperado:* `Error from server (Forbidden): admission webhook "validation.gatekeeper.sh" denied the request: [restrict-template-instance-to-cluster-admin] Acesso negado: o usuário 'gtkeeper' não possui a role 'cluster-admin' para manipular recursos TemplateInstance (operação: CREATE).`

### 3. Testar `CREATE` com `cluster-admin` (deve permitir)
```bash
cat <<'EOF' | oc create --as=admin -n test-gk-ti -f -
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

*(Nota: `spec.requester.username: gtkeeper` é definido propositalmente para que o teste de `UPDATE` passe pela validação nativa de requester do OpenShift e chegue ao webhook do Gatekeeper.)*

### 4. Testar `UPDATE` com usuário comum (deve bloquear) e com `cluster-admin` (deve permitir)
```bash
# Bloqueio (gtkeeper)
oc annotate templateinstance teste-allow-admin teste=bloqueado --as=gtkeeper -n test-gk-ti

# Liberação (admin)
oc annotate templateinstance teste-allow-admin teste=liberado --as=admin -n test-gk-ti
```
*Esperado:* `Forbidden` pelo Gatekeeper (`operação: UPDATE`) para `gtkeeper`; `annotated` para `admin`.

### 5. Testar `DELETE` com usuário comum (deve bloquear) e com `cluster-admin` (deve permitir)
```bash
# Bloqueio (gtkeeper)
oc delete templateinstance teste-allow-admin --as=gtkeeper -n test-gk-ti

# Liberação (admin)
oc delete templateinstance teste-allow-admin --as=admin -n test-gk-ti
```
*Esperado:* `Forbidden` pelo Gatekeeper (`operação: DELETE`) para `gtkeeper`; `deleted` para `admin`.

### 6. Testar usuário em `exemptUsers` (deve permitir `CREATE`, `UPDATE` e `DELETE`)
```bash
# CREATE
cat <<'EOF' | oc create --as=usuario-excecao -n test-gk-ti -f -
apiVersion: template.openshift.io/v1
kind: TemplateInstance
metadata:
  name: teste-excecao
spec:
  template:
    apiVersion: template.openshift.io/v1
    kind: Template
    metadata:
      name: dummy-template
    objects: []
EOF

# UPDATE
oc annotate templateinstance teste-excecao teste=liberado --as=usuario-excecao -n test-gk-ti

# DELETE
oc delete templateinstance teste-excecao --as=usuario-excecao -n test-gk-ti
```
*Esperado:* todas as três operações concluídas com sucesso (`created`, `annotated`, `deleted`).

### 7. Limpar ambiente de teste
```bash
oc delete project test-gk-ti
```
