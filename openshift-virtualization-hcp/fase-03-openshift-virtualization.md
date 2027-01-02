<a name="indice"></a>

# Fase 3 — OpenShift Virtualization

[↑ Voltar ao índice geral](README.md)

[← Fase anterior — Bare Metal e instalação do Management Cluster](fase-02-bare-metal.md)

## Objetivo

Adquirir o conhecimento conceitual e operacional necessário
para instalar, configurar, administrar e realizar troubleshooting
do OpenShift Virtualization como plataforma de execução dos
workers virtualizados de múltiplos Hosted Clusters.

O conteúdo prioriza os componentes, recursos e procedimentos
diretamente relacionados à arquitetura de Hosted Control Planes
sobre OpenShift Virtualization.

## Versões de referência

- OpenShift Container Platform 4.22
- Red Hat OpenShift Virtualization 4.22

## Índice

### Arquitetura e instalação

- [Aula 01 — Arquitetura do OpenShift Virtualization, KubeVirt e HCO](#aula-01)
- [Aula 02 — Instalação e configuração do OpenShift Virtualization](#aula-02)

### Máquinas virtuais e armazenamento

- [Aula 03 — Ciclo de vida e administração de máquinas virtuais](#aula-03)
- [Aula 04 — Arquitetura de armazenamento para OpenShift Virtualization e HCP](#aula-04)
- [Aula 05 — CDI, DataVolumes e provisionamento dos discos das VMs](#aula-05)

### Networking

- [Aula 06 — Arquitetura de rede das VMs, OVN-Kubernetes e Multus](#aula-06)
- [Aula 07 — NMState, bridges, VLANs e preparação das redes físicas](#aula-07)

### Administração e disponibilidade

- [Aula 08 — Scheduling, CPU, memória e distribuição das máquinas virtuais](#aula-08)
- [Aula 09 — Live Migration, eviction e manutenção dos servidores físicos](#aula-09)

### Troubleshooting e homologação

- [Aula 10 — Troubleshooting e homologação do OpenShift Virtualization para HCP](#aula-10)

---

[Próxima fase — HyperShift e provisionamento de Hosted Clusters](fase-04-hypershift.md)

---

Nesta fase, avançaremos da administração da infraestrutura física para a administração da camada de virtualização do Management Cluster.

Como seu objetivo é sustentar uma infraestrutura de múltiplos Hosted Clusters, organizei as aulas com maior profundidade nos componentes que influenciam diretamente o provisionamento, desempenho, disponibilidade e manutenção dos workers virtualizados.

---

<a name="aula-01"></a>

## Aula 01 — Arquitetura do OpenShift Virtualization, KubeVirt e HCO

[↑ Voltar ao índice](#indice)

**Fase 3 — OpenShift Virtualization**

**Versão de referência:** Red Hat OpenShift Virtualization 4.22.

---

### 1. Objetivos da aula

Nesta primeira aula, estudaremos a arquitetura completa do OpenShift Virtualization, identificando os componentes responsáveis por transformar um cluster OpenShift em uma plataforma de virtualização.

O foco será compreender como esses componentes se relacionam, quais recursos são reconciliados e como uma máquina virtual é representada e executada dentro do cluster.

Ao final desta aula, você deverá compreender:

- O que é o OpenShift Virtualization.
- Qual é a função do KubeVirt.
- Qual é a função do HyperConverged Operator.
- Como o OpenShift Virtualization utiliza os recursos físicos dos servidores.
- Como funciona a arquitetura de Operators.
- Qual é a relação entre OLM, HCO e os Operators especializados.
- Como funciona a reconciliação dos recursos de virtualização.
- Como uma VM é representada na API do Kubernetes.
- Como uma VM efetivamente executa dentro de um Pod.
- Como os componentes de armazenamento e rede se integram.
- Quais componentes pertencem ao gerenciamento da plataforma.
- Quais componentes participam da execução das VMs.
- Como essa arquitetura será utilizada pelo HyperShift.
- Quais são as diferenças fundamentais em relação ao VMware vSphere.

---

### 2. O que é o OpenShift Virtualization?

O OpenShift Virtualization é uma extensão da plataforma OpenShift Container Platform que permite executar e administrar máquinas virtuais juntamente com workloads baseados em containers.

Sua arquitetura combina componentes Kubernetes, Operators, recursos personalizados e tecnologias de virtualização.

Entre as principais tecnologias envolvidas estão:

| Tecnologia | Responsabilidade |
|---|---|
| OpenShift Container Platform | Plataforma de gerenciamento e orquestração |
| Kubernetes | API, reconciliação e scheduling |
| KubeVirt | Gerenciamento e execução de máquinas virtuais |
| KVM | Virtualização assistida por hardware |
| QEMU | Execução da máquina virtual e dispositivos virtuais |
| Libvirt | Gerenciamento da execução da virtualização |
| HyperConverged Operator | Gerenciamento integrado dos componentes |
| CDI | Importação e preparação de discos virtuais |
| Multus | Conectividade com redes adicionais |
| CSI | Integração com provedores de armazenamento |
| SSP | Templates e recursos auxiliares da plataforma |

O administrador utiliza os mesmos mecanismos de gerenciamento disponíveis no OpenShift para trabalhar com os recursos de virtualização.

Isso inclui:

- API Kubernetes.
- Custom Resource Definitions.
- Controllers.
- Operators.
- Namespaces.
- RBAC.
- Scheduling.
- PersistentVolumes.
- PersistentVolumeClaims.
- Monitoramento.
- Automação declarativa.

#### 2.1. Visão geral

```mermaid
flowchart TB

    ADMIN[Administrador]

    CONSOLE[OpenShift Web Console]

    CLI[oc e virtctl]

    GITOPS[GitOps e automação]

    API[Kubernetes API]

    subgraph OCP["OpenShift Container Platform"]

        subgraph VIRT["OpenShift Virtualization"]

            HCO[HyperConverged Operator]

            KV[KubeVirt]

            CDI[Containerized Data Importer]

            NET[Componentes de rede]

            SSP[Scheduling, Scale and Performance]

            HCO --> KV
            HCO --> CDI
            HCO --> NET
            HCO --> SSP

        end

        SCHED[Kubernetes Scheduler]

        STORAGE[CSI e armazenamento]

        NETWORK[OVN-Kubernetes e Multus]

    end

    subgraph HW["Workers físicos"]
        VM1[Máquina virtual 1]
        VM2[Máquina virtual 2]
        APP[Aplicação em container]
    end

    ADMIN --> CONSOLE
    ADMIN --> CLI
    ADMIN --> GITOPS

    CONSOLE --> API
    CLI --> API
    GITOPS --> API

    API --> HCO
    API --> KV

    KV --> SCHED

    SCHED --> VM1
    SCHED --> VM2
    SCHED --> APP

    VM1 --> STORAGE
    VM2 --> STORAGE

    VM1 --> NETWORK
    VM2 --> NETWORK
```

Esse diagrama apresenta as relações funcionais entre as tecnologias. As operações de reconciliação serão detalhadas ao longo da aula.

---

### 3. A principal mudança de arquitetura para quem vem do VMware

No VMware, normalmente temos uma plataforma de virtualização existente antes da instalação do OpenShift.

O OpenShift consome essa infraestrutura como uma plataforma de execução de máquinas virtuais.

#### 3.1. OpenShift tradicional no VMware

```mermaid
flowchart TB

    subgraph OCP["OpenShift Container Platform"]
        MASTER[Masters OpenShift]
        WORKER[Workers OpenShift]
        PODS[Pods e aplicações]
    end

    subgraph VS["VMware vSphere"]
        VC[vCenter]
        VM1[VM master]
        VM2[VM worker]
        ESXI[ESXi]
    end

    HW[Servidores físicos]

    MASTER --> VM1
    WORKER --> VM2

    PODS --> WORKER

    VC --> VM1
    VC --> VM2

    VM1 --> ESXI
    VM2 --> ESXI

    ESXI --> HW
```

A camada VMware administra os recursos físicos e disponibiliza as VMs que executam o OpenShift.

#### 3.2. OpenShift Virtualization sobre Bare Metal

```mermaid
flowchart TB

    subgraph GUEST["Hosted Cluster"]
        GW1[Worker virtual 1]
        GW2[Worker virtual 2]
        APPS[Aplicações]
    end

    subgraph MGMT["Management Cluster Bare Metal"]

        HCP[Hosted Control Plane]

        VIRT[OpenShift Virtualization]

        KV[KubeVirt]

        RHCOS[RHCOS e KVM]

        VIRT --> KV
        KV --> RHCOS

    end

    HW[Servidores físicos]

    GW1 --> VIRT
    GW2 --> VIRT

    APPS --> GW1
    APPS --> GW2

    HCP -. Gerenciamento .-> GW1
    HCP -. Gerenciamento .-> GW2

    RHCOS --> HW
```

No projeto que estamos construindo, o Management Cluster assumirá responsabilidades que anteriormente estavam concentradas na infraestrutura VMware.

A plataforma OpenShift administrará simultaneamente:

- Servidores físicos.
- Configuração do sistema operacional.
- Execução de containers.
- Execução de máquinas virtuais.
- Armazenamento persistente.
- Networking.
- Hosted Control Planes.
- Automação do ciclo de vida dos clusters hospedados.

---

### 4. Comparação entre VMware vSphere e OpenShift Virtualization

A tabela abaixo representa uma correspondência conceitual para facilitar a transição entre as plataformas.

Não existe equivalência direta de implementação entre todos os componentes.

| VMware vSphere | OpenShift Virtualization |
|---|---|
| vCenter | API do OpenShift, console, Operators e controllers |
| ESXi | RHCOS, kernel Linux, KVM e componentes KubeVirt |
| Host ESXi | Worker físico habilitado para virtualização |
| Máquina virtual | `VirtualMachine` |
| Instância ligada da VM | `VirtualMachineInstance` |
| Processo de execução da VM | QEMU no ambiente do `virt-launcher` |
| Datastore | Infraestrutura de armazenamento disponibilizada por CSI |
| VMDK | Disco utilizado pela VM, frequentemente fornecido por PVC |
| Template | Templates e Boot Sources |
| Configuração de hardware virtual | InstanceTypes e especificação da VM |
| Preferências de configuração | VirtualMachinePreferences |
| Port Group | Rede disponibilizada à VM por mecanismos de networking do OpenShift |
| vMotion | Live Migration |
| DRS | Scheduling, afinidade e políticas de distribuição |
| Maintenance Mode | Manutenção do Node, drain e eviction das VMs |
| HA | Estratégias de execução, recuperação e disponibilidade |
| PowerCLI | `oc`, `virtctl` e API Kubernetes |

A diferença mais importante está na distribuição das responsabilidades.

No OpenShift Virtualization, diferentes controllers e recursos da API participam da administração de uma VM.

Para diagnosticar corretamente um problema, precisaremos compreender cada uma dessas responsabilidades.

---

### 5. O que é o KubeVirt?

O KubeVirt é a tecnologia responsável por integrar a administração de máquinas virtuais ao modelo de recursos e reconciliação do Kubernetes.

Ele disponibiliza recursos específicos de virtualização e componentes que interpretam esses recursos para controlar a execução das VMs.

Em vez de encaminhar todas as operações de administração para um gerenciador externo de máquinas virtuais, o administrador descreve o estado desejado utilizando recursos da API Kubernetes.

#### 5.1. Recursos fundamentais

Entre os recursos que estudaremos estão:

| Recurso | Finalidade |
|---|---|
| `VirtualMachine` | Definição persistente de uma máquina virtual |
| `VirtualMachineInstance` | Instância de execução de uma VM |
| `VirtualMachineInstanceMigration` | Representação de uma operação de migração |
| `VirtualMachineInstancetype` | Definição reutilizável de características de hardware |
| `VirtualMachinePreference` | Preferências reutilizáveis de configuração |

Outras funcionalidades da plataforma utilizam recursos complementares como:

- `DataVolume`.
- `PersistentVolumeClaim`.
- `NetworkAttachmentDefinition`.
- `VolumeSnapshot`.
- `HyperConverged`.

Esses recursos pertencem a diferentes componentes e APIs.

#### 5.2. Modelo declarativo

Imagine que o administrador deseje uma VM com:

```text
Nome: vm-app-01
CPU: 4 vCPUs
Memória: 8 GiB
Disco: 100 GiB
Estado desejado: ligada
```

A configuração será representada por recursos Kubernetes.

Os componentes de virtualização observarão esses recursos e executarão as operações necessárias.

```mermaid
flowchart LR

    DESIRED[Estado desejado da VM]

    API[Kubernetes API]

    CTRL[Controllers KubeVirt]

    EXEC[Execução da VM]

    OBS[Estado observado]

    DESIRED --> API

    API --> CTRL

    CTRL --> EXEC

    EXEC --> OBS

    OBS --> API
```

Essa arquitetura segue o mesmo princípio de reconciliação que você já conhece nos Operators do OpenShift.

---

### 6. Diferença entre OpenShift Virtualization, KubeVirt e HCO

Esses três nomes aparecerão frequentemente durante o treinamento.

Precisamos estabelecer uma distinção clara entre eles.

| Componente | Responsabilidade |
|---|---|
| OpenShift Virtualization | Produto integrado de virtualização da Red Hat |
| KubeVirt | Tecnologia responsável pela administração e execução das VMs |
| HyperConverged Operator | Ponto central de configuração e gerenciamento da plataforma |
| OpenShift Virtualization Operator | `virt-operator`, responsável pelos componentes de virtualização do KubeVirt |

#### 6.1. Relação hierárquica

```mermaid
flowchart TB

    PRODUCT[OpenShift Virtualization]

    PRODUCT --> HCO[HyperConverged Operator]

    HCO --> KCR[KubeVirt CR]

    HCO --> CDI[CDI CR]

    HCO --> SSP[SSP CR]

    HCO --> NET[NetworkAddonsConfig CR]

    KCR --> VO[virt-operator]

    VO --> API[virt-api]

    VO --> CTRL[virt-controller]

    VO --> HANDLER[virt-handler]

    CTRL --> LAUNCHER[virt-launcher]

    LAUNCHER --> VM[Máquina virtual]
```

O diagrama simplifica as relações entre recursos e reconciliação.

O HCO mantém a configuração integrada, enquanto os Operators especializados implementam as funcionalidades correspondentes.

#### 6.2. Uma confusão importante

Quando acessarmos o OperatorHub e encontrarmos o produto OpenShift Virtualization, estaremos trabalhando com uma solução que inclui múltiplos Operators.

Dentro dessa solução, a documentação também utiliza o nome **OpenShift Virtualization Operator** para identificar especificamente o componente `virt-operator`.

Por isso, durante as próximas aulas, utilizaremos os nomes técnicos dos componentes para evitar ambiguidades.

---

### 7. Arquitetura de Operators do OpenShift Virtualization

A documentação oficial do OpenShift Virtualization 4.22 apresenta uma arquitetura composta por diversos Operators especializados.

#### 7.1. Principais Operators

| Área | Operator | Responsabilidade |
|---|---|---|
| Gerenciamento integrado | HyperConverged Operator | Configuração e ciclo de vida da plataforma |
| Computação | `virt-operator` | Componentes de execução de VMs |
| Armazenamento | `cdi-operator` | Importação e preparação de dados |
| Networking | `cluster-network-addons-operator` | Funcionalidades adicionais de rede |
| Templates e recursos auxiliares | `ssp-operator` | Templates, Boot Sources e validação |
| Storage local | `hostpath-provisioner-operator` | Gerenciamento do Hostpath Provisioner |

#### 7.2. Arquitetura completa de implantação

```mermaid
flowchart TB

    OLM[Operator Lifecycle Manager]

    subgraph NS["Namespace openshift-cnv"]

        HCO[HyperConverged Operator]

        VO[virt-operator]

        CDI[cdi-operator]

        CNAO[cluster-network-addons-operator]

        SSP[ssp-operator]

        HPP[hostpath-provisioner-operator]

        WEBHOOK[hco-webhook]

        CLI[hyperconverged-cluster-cli-download]

    end

    OLM --> HCO
    OLM --> VO
    OLM --> CDI
    OLM --> CNAO
    OLM --> SSP
    OLM --> HPP
    OLM --> WEBHOOK
    OLM --> CLI

    HC[HyperConverged CR]

    HC --> HCO

    HCO --> KCR[KubeVirt CR]
    HCO --> DCR[CDI CR]
    HCO --> NCR[NetworkAddonsConfig CR]
    HCO --> SCR[SSP CR]

    KCR --> VO
    DCR --> CDI
    NCR --> CNAO
    SCR --> SSP
```

Existem dois processos importantes nessa arquitetura:

1. A instalação dos Operators pelo OLM.
2. A criação e reconciliação dos recursos que ativam e configuram as funcionalidades.

O primeiro processo fornece os componentes de gerenciamento.

O segundo estabelece o estado desejado da plataforma de virtualização.

---

### 8. Qual é o papel do Operator Lifecycle Manager?

Você já possui experiência com OLM, portanto concentraremos a análise nas particularidades do OpenShift Virtualization.

De acordo com a arquitetura documentada para a versão 4.22, o OLM implanta os Pods dos Operators correspondentes aos componentes da plataforma.

Entre eles:

```text
hyperconverged-cluster-operator
virt-operator
cdi-operator
cluster-network-addons-operator
ssp-operator
hostpath-provisioner-operator
```

Também são disponibilizados componentes auxiliares.

#### 8.1. Fluxo conceitual da instalação

```mermaid
sequenceDiagram

    participant A as Administrador

    participant OLM as OLM

    participant OPS as Operators da plataforma

    participant API as Kubernetes API

    participant HCO as HyperConverged Operator

    A->>OLM: Criar Subscription

    OLM->>OPS: Disponibilizar Operators

    OPS->>API: Disponibilizar APIs e controllers

    A->>API: Criar HyperConverged

    API-->>HCO: Novo recurso disponível

    HCO->>API: Criar recursos especializados

    OPS->>API: Reconciliar recursos

    OPS->>API: Implantar componentes operacionais
```

#### 8.2. O namespace openshift-cnv

O namespace utilizado para instalação e gerenciamento do produto é:

```text
openshift-cnv
```

Nesse namespace, encontraremos componentes administrativos do OpenShift Virtualization.

Após a instalação, poderemos consultar:

```bash
oc get subscription -n openshift-cnv
```

```bash
oc get csv -n openshift-cnv
```

```bash
oc get deployments -n openshift-cnv
```

```bash
oc get daemonsets -n openshift-cnv
```

```bash
oc get pods -n openshift-cnv -o wide
```

As máquinas virtuais dos usuários poderão existir em outros namespaces.

Essa separação é importante para organização, delegação administrativa e troubleshooting.

---

### 9. HyperConverged Operator — HCO

O HCO é o principal ponto de configuração integrada do OpenShift Virtualization.

Sua responsabilidade é disponibilizar uma interface administrativa central para implantação, configuração e gerenciamento dos componentes da plataforma.

A documentação define o recurso `HyperConverged` como a fonte central de configuração do ambiente.

#### 9.1. Recurso HyperConverged

O manifesto básico apresentado na documentação 4.22 é:

```yaml
apiVersion: hco.kubevirt.io/v1
kind: HyperConverged

metadata:
  name: kubevirt-hyperconverged
  namespace: openshift-cnv

spec: {}
```

Esse é um dos recursos mais importantes de toda a arquitetura.

Vamos interpretar cada campo.

#### 9.2. API Group

```yaml
apiVersion: hco.kubevirt.io/v1
```

Identifica o grupo e a versão da API utilizada pelo HyperConverged Operator.

#### 9.3. Kind

```yaml
kind: HyperConverged
```

Define o tipo do recurso que representará a configuração integrada da plataforma.

#### 9.4. Nome

```yaml
name: kubevirt-hyperconverged
```

É o nome utilizado no procedimento documentado de instalação.

#### 9.5. Namespace

```yaml
namespace: openshift-cnv
```

Identifica o namespace administrativo do produto.

#### 9.6. Spec

```yaml
spec: {}
```

Permite iniciar a implantação utilizando os padrões disponibilizados pela plataforma.

Posteriormente, utilizaremos esse recurso para estudar configurações como:

- Distribuição dos componentes.
- Seleção dos nodes.
- Configurações de workloads.
- Políticas de migração.
- Configurações de atualização.
- Estratégias de eviction.
- Comportamento da plataforma.

Os campos específicos serão detalhados nas respectivas aulas.

> **Importante:** ainda não aplicaremos esse manifesto ao Management Cluster. O procedimento completo de instalação será realizado na Aula 03, após compreendermos os componentes de execução.

---

### 10. Como funciona a reconciliação do HCO?

O HyperConverged Operator observa o recurso `HyperConverged` e cria recursos correspondentes aos diferentes Operators especializados.

Esses recursos passam a ser reconciliados pelos respectivos controllers.

#### 10.1. Recursos criados e relacionados

A documentação do OpenShift Virtualization 4.22 identifica os seguintes recursos:

| Kind | Nome |
|---|---|
| `HyperConverged` | `kubevirt-hyperconverged` |
| `KubeVirt` | `kubevirt-kubevirt-hyperconverged` |
| `CDI` | `cdi-kubevirt-hyperconverged` |
| `SSP` | `ssp-kubevirt-hyperconverged` |
| `NetworkAddonsConfig` | `cluster` |

#### 10.2. Fluxo de reconciliação

```mermaid
flowchart TD

    ADMIN[Administrador]

    HC["HyperConverged<br/>kubevirt-hyperconverged"]

    HCO[HyperConverged Operator]

    ADMIN --> HC

    HC --> HCO

    HCO --> K["KubeVirt<br/>kubevirt-kubevirt-hyperconverged"]

    HCO --> C["CDI<br/>cdi-kubevirt-hyperconverged"]

    HCO --> S["SSP<br/>ssp-kubevirt-hyperconverged"]

    HCO --> N["NetworkAddonsConfig<br/>cluster"]

    K --> VO[virt-operator]

    C --> CO[cdi-operator]

    S --> SO[ssp-operator]

    N --> NO[cluster-network-addons-operator]

    VO --> COMPUTE[Componentes de computação]

    CO --> STORAGE[Componentes de armazenamento]

    SO --> TEMPLATES[Templates e Boot Sources]

    NO --> NETWORK[Componentes de rede]
```

#### 10.3. Reconciliação em múltiplos níveis

Considere uma alteração administrativa suportada realizada no recurso `HyperConverged`.

O fluxo conceitual será:

```mermaid
sequenceDiagram

    participant ADM as Administrador

    participant API as Kubernetes API

    participant HCO as HCO

    participant CR as KubeVirt CR

    participant VO as virt-operator

    participant RES as Recursos operacionais

    ADM->>API: Alterar HyperConverged.spec

    API-->>HCO: Notificar alteração

    HCO->>CR: Reconciliar configuração correspondente

    CR-->>VO: Estado desejado atualizado

    VO->>RES: Reconciliar recursos gerenciados

    RES-->>VO: Estado observado

    VO-->>CR: Atualizar status

    HCO->>CR: Verificar condições
```

Esse é um modelo conceitual. Os detalhes de implementação, a ordem exata dos eventos e os intervalos internos de reconciliação não foram especificados no conteúdo documental recuperado.

#### 10.4. Implicação para GitOps

Como você já utiliza Argo CD, essa arquitetura possui uma consequência operacional importante.

A configuração administrativa suportada deverá ser concentrada no recurso correspondente à fonte de configuração do produto, especialmente o `HyperConverged`.

Por exemplo, uma organização futura poderá possuir:

```text
openshift-virtualization/
├── namespace.yaml
├── operatorgroup.yaml
├── subscription.yaml
├── hyperconverged.yaml
├── storage/
├── networking/
└── virtualmachines/
```

Essa estrutura é uma proposta de organização GitOps.

Não é recomendável assumir que todas as alterações realizadas diretamente em Deployments e DaemonSets gerenciados permanecerão aplicadas.

Os respectivos Operators continuarão reconciliando seus recursos conforme o estado desejado.

---

### 11. HCO Webhook

O HCO disponibiliza um componente auxiliar chamado:

```text
hco-webhook
```

Sua responsabilidade documentada é validar o conteúdo do recurso `HyperConverged`.

#### 11.1. Fluxo de validação

```mermaid
sequenceDiagram

    participant ADM as Administrador

    participant API as Kubernetes API

    participant WH as hco-webhook

    participant HCO as HyperConverged Operator

    ADM->>API: Criar ou modificar HyperConverged

    API->>WH: Solicitar validação

    alt Configuração aceita
        WH-->>API: Permitido
        API-->>HCO: Recurso disponível para reconciliação
    else Configuração rejeitada
        WH-->>API: Rejeição
        API-->>ADM: Erro de validação
    end
```

#### 11.2. Aplicação prática no troubleshooting

Imagine que uma alteração no `HyperConverged` seja rejeitada antes de ser aplicada.

Nesse momento, precisamos investigar:

- Manifesto utilizado.
- Campos apresentados na configuração.
- Mensagem de validação.
- Disponibilidade do webhook.
- Compatibilidade da configuração com a versão instalada.

Uma rejeição durante a validação é diferente de uma alteração aceita que posteriormente falha durante a reconciliação.

---

### 12. HyperConverged Cluster CLI Download

Outro componente auxiliar implantado é:

```text
hyperconverged-cluster-cli-download
```

A documentação informa que sua função é disponibilizar os binários da ferramenta `virtctl` para download diretamente pelo cluster.

#### 12.1. Diferença entre oc e virtctl

| Ferramenta | Utilização |
|---|---|
| `oc` | Administração geral dos recursos OpenShift |
| `kubectl` | Administração dos recursos Kubernetes |
| `virtctl` | Operações específicas relacionadas às máquinas virtuais |

Exemplos de operações que estudaremos:

```bash
oc get vm
```

```bash
oc get vmi
```

```bash
virtctl start vm-app-01
```

```bash
virtctl stop vm-app-01
```

```bash
virtctl restart vm-app-01
```

O `virtctl` complementa os mecanismos administrativos existentes no OpenShift.

---

### 13. OpenShift Virtualization Operator — virt-operator

O `virt-operator` é responsável pela implantação, atualização e manutenção dos componentes de computação do OpenShift Virtualization.

Ele reconcilia o recurso `KubeVirt` criado pelo HCO.

#### 13.1. Arquitetura

```mermaid
flowchart TB

    HCO[HyperConverged Operator]

    KCR[KubeVirt CR]

    VO[virt-operator]

    HCO --> KCR

    KCR --> VO

    VO --> API[Deployment virt-api]

    VO --> CTRL[Deployment virt-controller]

    VO --> HANDLER[DaemonSet virt-handler]

    CTRL --> LAUNCHER[Pod virt-launcher]

    LAUNCHER --> VM[Máquina virtual]
```

#### 13.2. Componentes administrados

| Componente | Tipo de recurso | Responsabilidade |
|---|---|---|
| `virt-api` | Deployment | API de virtualização |
| `virt-controller` | Deployment | Controle e reconciliação das instâncias |
| `virt-handler` | DaemonSet | Gerenciamento local das VMs |
| `virt-launcher` | Pod | Ambiente de execução da VM |

O `virt-operator` também disponibiliza os tipos comuns de instância e as preferências comuns utilizados na configuração das máquinas virtuais.

#### 13.3. Diferença entre HCO e virt-operator

| Característica | HCO | virt-operator |
|---|---|---|
| Escopo | Plataforma integrada | Componentes de computação |
| Recurso principal | HyperConverged | KubeVirt |
| Gerenciamento de CDI | Coordenação via CR | Fora de seu escopo principal |
| Gerenciamento de rede adicional | Coordenação via CR | Fora de seu escopo principal |
| Implantação dos componentes KubeVirt | Indireta | Direta |
| Gerenciamento do `virt-handler` | Indireto | Direto |

Essa diferença será essencial quando investigarmos um ambiente em que o Operator esteja instalado, mas as VMs não consigam iniciar.

---

### 14. Visão geral dos componentes de execução do KubeVirt

Na Aula 02, estudaremos individualmente os quatro principais componentes de computação.

Nesta aula, precisamos compreender a responsabilidade de cada um dentro da arquitetura geral.

#### 14.1. virt-api

O `virt-api` é um servidor HTTP de API responsável por disponibilizar o ponto de entrada das operações de virtualização.

Sua função está relacionada aos fluxos administrativos específicos das máquinas virtuais.

```mermaid
flowchart LR

    USER[Administrador]

    CLI[virtctl]

    API[Kubernetes API]

    VAPI[virt-api]

    USER --> CLI
    CLI --> API
    API --> VAPI
```

Ele participa da disponibilização das operações específicas da plataforma de virtualização.

Não executa o sistema operacional convidado da VM.

#### 14.2. virt-controller

O `virt-controller` observa a criação de recursos de instância de máquina virtual.

Quando identifica uma nova instância, cria o Pod correspondente à sua execução.

Após o agendamento desse Pod em um Node, o controller atualiza as informações referentes ao servidor selecionado.

```mermaid
flowchart LR

    VMI[VirtualMachineInstance]

    CTRL[virt-controller]

    POD[Pod virt-launcher]

    SCHED[Kubernetes Scheduler]

    NODE[Worker físico]

    VMI --> CTRL

    CTRL --> POD

    POD --> SCHED

    SCHED --> NODE
```

Uma distinção importante é que o `virt-controller` participa da criação do Pod, enquanto o scheduler do Kubernetes realiza a seleção do Node considerando os requisitos aplicáveis.

#### 14.3. virt-handler

O `virt-handler` é um componente específico de Node.

Ele é disponibilizado por meio de um DaemonSet e acompanha as mudanças nas máquinas virtuais associadas ao respectivo servidor.

Sua função inclui instruir o `virt-launcher` a executar as operações necessárias.

```mermaid
flowchart TB

    subgraph W0["worker-0"]

        HANDLER[virt-handler]

        L1[virt-launcher VM A]

        L2[virt-launcher VM B]

        L3[virt-launcher VM C]

        HANDLER --> L1
        HANDLER --> L2
        HANDLER --> L3
    end
```

Cada servidor elegível para execução dos workloads de virtualização deverá possuir os componentes locais necessários.

O `virt-handler` constitui uma das principais referências para troubleshooting de problemas específicos de um Node.

#### 14.4. virt-launcher

O `virt-launcher` é o Pod que fornece o ambiente de execução da máquina virtual.

A documentação identifica esse componente como o ambiente que contém a VM implementada por meio de Libvirt e QEMU.

```mermaid
flowchart TB

    subgraph POD["Pod virt-launcher"]

        LIB[Libvirt]

        QEMU[QEMU]

        GUEST[Guest Operating System]

        LIB --> QEMU

        QEMU --> GUEST

    end

    KVM[KVM]

    CPU[Processador físico]

    QEMU --> KVM

    KVM --> CPU
```

Esse é o componente que nos permite compreender como uma máquina virtual pode ser administrada dentro do modelo operacional do Kubernetes.

---

### 15. Como uma máquina virtual executa dentro de um Pod?

Essa é uma das questões conceituais mais importantes para um administrador que vem do VMware.

Uma VM gerenciada pelo OpenShift Virtualization continua sendo uma máquina virtual completa, com seu sistema operacional convidado e seus dispositivos virtuais.

O Pod `virt-launcher` fornece o ambiente utilizado para executar os processos responsáveis pela virtualização.

#### 15.1. Container tradicional

```mermaid
flowchart TB

    subgraph POD["Pod de aplicação"]
        APP[Processo da aplicação]
    end

    KERNEL[Kernel do RHCOS]

    HW[Hardware físico]

    APP --> KERNEL

    KERNEL --> HW
```

#### 15.2. Máquina virtual

```mermaid
flowchart TB

    subgraph POD["Pod virt-launcher"]

        subgraph VM["Máquina virtual"]

            APP[Aplicações do sistema convidado]

            GUEST[Guest OS]

            GK[Kernel do sistema convidado]

            APP --> GUEST --> GK

        end

        QEMU[QEMU]

        LIB[Libvirt]

        GK --> QEMU
        LIB --> QEMU

    end

    KVM[KVM]

    HK[Kernel do RHCOS]

    HW[Hardware físico]

    QEMU --> KVM

    KVM --> HK

    HK --> HW
```

A VM pode executar seu próprio sistema operacional, incluindo seu próprio kernel.

#### 15.3. Comparação

| Característica | Container tradicional | VM no OpenShift Virtualization |
|---|---|---|
| Kernel próprio do workload | Não | Sim |
| Ambiente de execução | Runtime de containers | QEMU/KVM dentro do ambiente gerenciado |
| Representação operacional | Pod | VMI e Pod virt-launcher |
| Sistema operacional convidado | Não requerido | Presente |
| Dispositivos virtuais | Dependente do workload | CPU, memória, discos e NICs virtuais |
| Administração declarativa | Sim | Sim |
| Scheduling Kubernetes | Sim | Sim |

#### 15.4. Consequência para o troubleshooting

Quando uma aplicação dentro da VM apresenta problema, existem diferentes camadas a investigar.

```text
Aplicação do sistema convidado
        ↓
Sistema operacional convidado
        ↓
Máquina virtual
        ↓
VirtualMachineInstance
        ↓
Pod virt-launcher
        ↓
virt-handler
        ↓
Worker físico RHCOS
        ↓
Hardware
```

Um Pod `virt-launcher` em execução não comprova, isoladamente, que todos os serviços do sistema operacional convidado estejam funcionando corretamente.

---

### 16. VirtualMachine e VirtualMachineInstance

Esses serão dois dos recursos mais utilizados durante a administração da plataforma.

#### 16.1. VirtualMachine — VM

O recurso `VirtualMachine` representa a configuração persistente de uma máquina virtual.

Exemplo estrutural:

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine

metadata:
  name: vm-app-01
  namespace: projeto-a

spec:
  runStrategy: Manual

  template:
    metadata:
      labels:
        app: vm-app-01

    spec:
      domain:
        cpu:
          cores: 4

        resources:
          requests:
            memory: 8Gi
```

O fragmento apresenta somente a estrutura necessária para explicar a arquitetura. Ele não contém discos e demais configurações de uma VM completa destinada à execução.

#### 16.2. VirtualMachineInstance — VMI

A `VirtualMachineInstance` representa a instância ativa de uma máquina virtual.

A documentação do OpenShift Virtualization 4.22 distingue a configuração persistente da VM de sua instância ligada.

```mermaid
flowchart TB

    VM[VirtualMachine<br/>Configuração persistente]

    VMI[VirtualMachineInstance<br/>Instância ativa]

    POD[virt-launcher Pod]

    QEMU[Processo QEMU]

    VM --> VMI
    VMI --> POD
    POD --> QEMU
```

#### 16.3. Estados conceituais

| Situação | VirtualMachine | VirtualMachineInstance | virt-launcher |
|---|---|---|---|
| VM criada e desligada | Existe | Ausente | Ausente |
| VM iniciando | Existe | Presente ou sendo criada | Em criação |
| VM executando | Existe | Existe | Existe |
| VM desligada após conclusão da parada | Existe | Ausente | Ausente |
| VM removida | Removida | Removida no ciclo correspondente | Removido no ciclo correspondente |

Durante transições, os estados podem aparecer de maneira assíncrona.

A documentação também permite a existência de VMIs independentes, criadas sem uma VM proprietária. Essa possibilidade será estudada separadamente na Aula 05.

#### 16.4. Comparação com recursos que você já conhece

| Aplicações Kubernetes | Virtualização |
|---|---|
| Configuração persistente de workload | VirtualMachine |
| Instância em execução | VirtualMachineInstance |
| Pod de execução | virt-launcher |

A analogia facilita o entendimento inicial, embora o ciclo de vida de uma VM possua regras próprias.

---

### 17. Fluxo completo de inicialização de uma máquina virtual

Vamos juntar os componentes apresentados até agora.

Imagine que o administrador solicite a inicialização da VM:

```bash
virtctl start vm-app-01 -n projeto-a
```

O fluxo funcional será semelhante ao seguinte:

```mermaid
sequenceDiagram

    participant ADM as Administrador

    participant API as Kubernetes API

    participant VAPI as virt-api

    participant CTRL as Controllers KubeVirt

    participant SCHED as Scheduler

    participant HANDLER as virt-handler

    participant LAUNCHER as virt-launcher

    participant QEMU as QEMU/KVM

    ADM->>API: Solicitar start da VM

    API->>VAPI: Operação de virtualização

    VAPI->>API: Processar solicitação

    CTRL->>API: Reconciliar estado da VM

    CTRL->>API: Criar VMI

    CTRL->>API: Criar Pod virt-launcher

    SCHED->>API: Selecionar Node elegível

    HANDLER->>API: Observar instância atribuída ao Node

    HANDLER->>LAUNCHER: Solicitar inicialização

    LAUNCHER->>QEMU: Executar máquina virtual

    QEMU-->>LAUNCHER: Estado da execução

    HANDLER->>API: Atualizar informações observadas

    API-->>ADM: Estado da máquina virtual
```

Esse diagrama é uma síntese arquitetural para uma VM gerenciada, considerando os recursos já preparados.

Os fluxos internos de sub-recursos, eventos, dependências de storage, rede e transições específicas serão aprofundados nas próximas aulas.

O ponto principal é compreender que a inicialização da máquina virtual envolve diferentes controllers e recursos.

---

### 18. Containerized Data Importer — CDI

O CDI é responsável por funcionalidades relacionadas à importação e preparação de dados utilizados pelas máquinas virtuais.

Ele resolve um problema que precisaremos tratar frequentemente durante o provisionamento das VMs.

Como disponibilizar em um PVC o conteúdo de uma imagem de sistema operacional?

#### 18.1. Componentes principais

A documentação apresenta os seguintes componentes:

| Componente | Tipo | Responsabilidade |
|---|---|---|
| `cdi-operator` | Operator | Gerenciar o CDI e seus recursos |
| `cdi-apiserver` | Deployment | Autorizar uploads por meio de tokens |
| `cdi-uploadproxy` | Deployment | Direcionar uploads ao servidor correspondente |
| `cdi-importer` | Pod auxiliar | Importar uma imagem para um PVC |

#### 18.2. Arquitetura de importação

```mermaid
flowchart TB

    IMAGE[Imagem do sistema operacional]

    DV[DataVolume]

    CDI[Containerized Data Importer]

    IMPORTER[cdi-importer]

    PVC[PersistentVolumeClaim]

    STORAGE[Storage CSI]

    VM[Máquina virtual]

    DV --> CDI

    CDI --> IMPORTER

    IMAGE --> IMPORTER

    IMPORTER --> PVC

    PVC --> STORAGE

    VM --> PVC
```

O `DataVolume` representa uma solicitação relacionada à criação e preparação do volume de dados.

O CDI administra as operações necessárias para disponibilizar o conteúdo da imagem ao armazenamento.

#### 18.3. Fluxo de upload

```mermaid
sequenceDiagram

    participant ADM as Administrador

    participant API as CDI API Server

    participant PROXY as CDI Upload Proxy

    participant SERVER as Upload Server

    participant PVC as PVC

    ADM->>API: Solicitar autorização

    API-->>ADM: Token de upload

    ADM->>PROXY: Enviar dados autorizados

    PROXY->>SERVER: Direcionar upload

    SERVER->>PVC: Gravar conteúdo
```

#### 18.4. Diferença entre DataVolume e PVC

| Recurso | Responsabilidade |
|---|---|
| PVC | Solicitar capacidade persistente de armazenamento |
| DataVolume | Gerenciar a preparação ou obtenção do conteúdo do volume |
| StorageClass | Definir características do provisionamento |
| CSI | Integrar o OpenShift ao backend de armazenamento |

#### 18.5. Aplicação futura aos Hosted Clusters

Quando estudarmos o provisionamento dos workers KubeVirt, precisaremos compreender como as imagens do RHCOS são disponibilizadas às máquinas virtuais e quais recursos de armazenamento são utilizados durante esse processo.

Uma falha na preparação dos discos pode impedir a inicialização de uma VM mesmo quando os componentes de computação estão operacionais.

---

### 19. Cluster Network Addons Operator — CNAO

O Cluster Network Addons Operator é responsável por implantar e gerenciar componentes que estendem as funcionalidades de rede da plataforma de virtualização.

Seu nome técnico é:

```text
cluster-network-addons-operator
```

O recurso que orienta seu funcionamento é:

```text
NetworkAddonsConfig/cluster
```

#### 19.1. Componentes principais

A documentação do OpenShift Virtualization 4.22 apresenta:

| Componente | Responsabilidade |
|---|---|
| `kubemacpool-cert-manager` | Gerenciar certificados TLS dos webhooks do Kubemacpool |
| `kubemacpool-mac-controller-manager` | Disponibilizar gerenciamento de endereços MAC para interfaces das VMs |
| `bridge-marker` | Identificar bridges disponíveis nos nodes como recursos |
| `kube-cni-linux-bridge-plugin` | Instalar plugins CNI para conexão das VMs a bridges Linux |

#### 19.2. Arquitetura conceitual

```mermaid
flowchart TB

    HCO[HyperConverged Operator]

    NAC[NetworkAddonsConfig cluster]

    CNAO[Cluster Network Addons Operator]

    HCO --> NAC

    NAC --> CNAO

    CNAO --> MAC[Kubemacpool]

    CNAO --> BRIDGE[Bridge Marker]

    CNAO --> CNI[Linux Bridge CNI]

    VM[Máquina virtual]

    NAD[NetworkAttachmentDefinition]

    MULTUS[Multus]

    VM --> MULTUS

    MULTUS --> NAD

    NAD --> CNI

    CNI --> LN[Linux Bridge]

    LN --> NIC[Interface física]

    NIC --> VLAN[Rede externa]
```

O diagrama apresenta um cenário de conectividade secundária utilizando Linux Bridge.

Outros mecanismos de rede serão estudados posteriormente.

#### 19.3. Kubemacpool

O Kubemacpool disponibiliza uma funcionalidade de gerenciamento de endereços MAC para interfaces virtuais.

Isso é particularmente importante quando começamos a administrar uma quantidade elevada de VMs com interfaces conectadas às redes adicionais.

#### 19.4. Bridge Marker

O `bridge-marker` identifica bridges disponíveis nos servidores e as representa como recursos de Node.

Isso permite que a disponibilidade da infraestrutura de rede local participe das decisões relacionadas ao agendamento de determinadas configurações de VM.

Imagine:

| Worker | Bridge disponível |
|---|---|
| worker-0 | br-vlan20 |
| worker-1 | br-vlan20 |
| worker-2 | Ausente |

Uma VM que depende dessa bridge precisa ser executada em um servidor que disponibilize a conectividade necessária.

A relação entre essa identificação de recursos, as NetworkAttachmentDefinitions e o scheduling será aprofundada nas aulas de networking.

#### 19.5. Linux Bridge CNI

Esse componente disponibiliza os plugins necessários para conectar máquinas virtuais às bridges Linux por meio das configurações de rede adicionais.

No nosso projeto, precisaremos entender como esses mecanismos interagem com:

- Bonds físicos.
- VLANs.
- Bridges Linux.
- NMState.
- Multus.
- Interfaces das máquinas virtuais.
- Redes destinadas aos Hosted Clusters.

---

### 20. Scheduling, Scale, and Performance Operator — SSP

O SSP Operator é responsável por recursos auxiliares que facilitam o provisionamento e a utilização da plataforma.

Seu nome técnico é:

```text
ssp-operator
```

O HCO cria o recurso:

```text
SSP/ssp-kubevirt-hyperconverged
```

A documentação apresenta as seguintes responsabilidades:

- Implantação de templates comuns.
- Disponibilização das Boot Sources padrões relacionadas.
- Implantação de tarefas de pipelines.
- Disponibilização do componente de validação de templates.

#### 20.1. Arquitetura

```mermaid
flowchart TB

    HCO[HyperConverged Operator]

    SSPCR[SSP Custom Resource]

    SSP[SSP Operator]

    HCO --> SSPCR

    SSPCR --> SSP

    SSP --> TEMPLATES[Templates comuns]

    SSP --> BOOT[Boot Sources]

    SSP --> PIPE[Pipeline Tasks]

    SSP --> VALIDATOR[Template Validator]
```

#### 20.2. Por que ele é importante?

Imagine que o administrador deseje criar máquinas virtuais seguindo configurações padronizadas.

Uma plataforma de virtualização precisa fornecer mecanismos para reutilizar configurações e referências de sistemas operacionais.

O SSP participa desse ecossistema.

Na Aula 07, estudaremos a diferença entre:

- Templates.
- InstanceTypes.
- Preferences.
- Boot Sources.
- Imagens de sistema operacional.
- Configuração de inicialização das VMs.

Um detalhe relevante na versão 4.22 é que a documentação atribui ao `virt-operator` a implantação dos InstanceTypes e Preferences comuns, enquanto o SSP permanece responsável pelos templates e Boot Sources descritos anteriormente.

---

### 21. Hostpath Provisioner Operator — HPP

O Hostpath Provisioner disponibiliza mecanismos de provisionamento de armazenamento local utilizando diretórios presentes nos servidores.

Seu Operator é identificado como:

```text
hostpath-provisioner-operator
```

#### 21.1. Arquitetura conceitual

```mermaid
flowchart TB

    HPP[Hostpath Provisioner Operator]

    CR[HostPathProvisioner CR]

    DRIVER[HPP CSI Driver]

    subgraph W0["worker-0"]
        D0[Armazenamento local]
        P0[Volume local]
    end

    subgraph W1["worker-1"]
        D1[Armazenamento local]
        P1[Volume local]
    end

    CR --> HPP

    HPP --> DRIVER

    DRIVER --> P0
    DRIVER --> P1

    P0 --> D0
    P1 --> D1
```

#### 21.2. Componentes documentados

| Componente | Responsabilidade |
|---|---|
| `hostpath-provisioner-operator` | Gerenciamento do HPP |
| `hpp-pool-*` | Workers relacionados aos pools e armazenamento local |
| `hostpath-provisioner-csi` | Implementação da interface CSI |
| `hostpath-provisioner` | Implementação da interface legada |

A documentação informa que o OLM implanta o HPP Operator, mas ele somente se torna funcional após a criação do recurso correspondente de Hostpath Provisioner.

#### 21.3. Devemos utilizar HPP no Management Cluster?

Para nosso projeto, não adotaremos o HPP automaticamente como solução principal de armazenamento das máquinas virtuais.

Nosso planejamento inclui Live Migration e recuperação diante da indisponibilidade de servidores físicos.

A documentação de Live Migration 4.22 estabelece como requisito o armazenamento compartilhado RWX para o fluxo apresentado.

A utilização de armazenamento local precisa ser avaliada em função dessas dependências e das características específicas da solução.

O HPP será estudado como parte da arquitetura e das opções de armazenamento. A definição do backend principal de produção ocorrerá durante o bloco de storage.

---

### 22. Control plane e data plane da virtualização

Até agora, estudamos vários componentes. Vamos organizá-los funcionalmente.

#### 22.1. Componentes de gerenciamento

Podemos agrupar como plano de gerenciamento da virtualização os componentes que administram a configuração e o ciclo de vida da plataforma.

Entre eles:

- HyperConverged Operator.
- `virt-operator`.
- `virt-api`.
- `virt-controller`.
- `cdi-operator`.
- `ssp-operator`.
- Cluster Network Addons Operator.

#### 22.2. Componentes de execução

Os componentes que participam diretamente das operações locais e da execução das VMs incluem:

- `virt-handler`.
- `virt-launcher`.
- QEMU.
- Libvirt.
- KVM.
- Componentes de rede.
- Componentes de armazenamento.

#### 22.3. Visão consolidada

```mermaid
flowchart TB

    subgraph CONTROL["Gerenciamento da plataforma de virtualização"]

        HCO[HCO]

        VO[virt-operator]

        API[virt-api]

        CTRL[virt-controller]

        CDI[CDI Operator]

        NET[Network Addons Operator]

        SSP[SSP Operator]

        HCO --> VO
        HCO --> CDI
        HCO --> NET
        HCO --> SSP

        VO --> API
        VO --> CTRL

    end

    subgraph EXEC["Execução das máquinas virtuais"]

        subgraph W0["worker-0"]
            VH0[virt-handler]

            VL0[virt-launcher VM A]

            VL1[virt-launcher VM B]

            VH0 --> VL0
            VH0 --> VL1
        end

        subgraph W1["worker-1"]
            VH1[virt-handler]

            VL2[virt-launcher VM C]

            VL3[virt-launcher VM D]

            VH1 --> VL2
            VH1 --> VL3
        end

    end

    CTRL --> VL0
    CTRL --> VL1
    CTRL --> VL2
    CTRL --> VL3
```

Essa separação é funcional. Ela não determina, por si só, em quais servidores físicos cada componente será executado.

A configuração de placement dos componentes será estudada na Aula 04.

---

### 23. Quantos componentes são criados quando adicionamos VMs?

Considere seis servidores físicos destinados à virtualização.

Inicialmente, nenhuma VM foi criada.

Teremos uma estrutura conceitual semelhante a:

```mermaid
flowchart TB

    CTRL[virt-controller]

    W0[worker-0<br/>virt-handler]

    W1[worker-1<br/>virt-handler]

    W2[worker-2<br/>virt-handler]

    W3[worker-3<br/>virt-handler]

    W4[worker-4<br/>virt-handler]

    W5[worker-5<br/>virt-handler]

    CTRL --> W0
    CTRL --> W1
    CTRL --> W2
    CTRL --> W3
    CTRL --> W4
    CTRL --> W5
```

Agora, considere a criação de 30 máquinas virtuais em execução.

Em uma distribuição uniforme simplificada:

| Worker | virt-handler | VMs em execução | Pods virt-launcher |
|---|---:|---:|---:|
| worker-0 | 1 | 5 | 5 |
| worker-1 | 1 | 5 | 5 |
| worker-2 | 1 | 5 | 5 |
| worker-3 | 1 | 5 | 5 |
| worker-4 | 1 | 5 | 5 |
| worker-5 | 1 | 5 | 5 |
| **Total** | **6** | **30** | **30** |

Essa tabela representa o estado estável simplificado de VMs individuais em execução, sem operações adicionais de migração ou Pods auxiliares.

Durante migrações e outras operações, a quantidade observada poderá ser diferente.

#### 23.1. Implicação de escalabilidade

A quantidade de componentes locais do tipo DaemonSet está relacionada ao conjunto de nodes elegíveis.

A quantidade de Pods `virt-launcher` está relacionada às instâncias de VMs em execução.

Consequentemente, aumentar a quantidade de VMs também aumenta a quantidade de recursos e processos administrados pelo Management Cluster.

Esse comportamento ajuda a explicar o overhead de CPU e memória estudado na última aula da Fase 2.

---

### 24. Namespaces, recursos e organização administrativa

A separação entre o namespace de gerenciamento e os namespaces das VMs é fundamental para nossa futura arquitetura.

#### 24.1. Exemplo de organização

```text
Management Cluster
│
├── openshift-cnv
│   ├── HyperConverged
│   ├── Operators
│   ├── virt-api
│   ├── virt-controller
│   └── virt-handler
│
├── projeto-a
│   ├── VirtualMachine
│   ├── VirtualMachineInstance
│   ├── virt-launcher
│   ├── DataVolume
│   └── PVC
│
├── projeto-b
│   ├── VirtualMachine
│   ├── VirtualMachineInstance
│   ├── virt-launcher
│   └── PVC
│
└── openshift-machine-api
    ├── BareMetalHost
    ├── Machine
    ├── MachineSet
    └── Componentes Metal3
```

A estrutura representa uma organização conceitual dos recursos relevantes. Alguns recursos dos Operators possuem escopo de cluster e não aparecem necessariamente dentro de um namespace.

#### 24.2. Comandos de administração

Consultar VMs em todos os projetos:

```bash
oc get vm -A
```

Consultar instâncias:

```bash
oc get vmi -A
```

Consultar DataVolumes:

```bash
oc get dv -A
```

Consultar os volumes de um projeto:

```bash
oc get pvc -n projeto-a
```

Consultar os Pods do projeto:

```bash
oc get pods -n projeto-a -o wide
```

Esses comandos estarão disponíveis conforme a instalação dos recursos e CRDs correspondentes.

---

### 25. Como o OpenShift Virtualization se integra ao HyperShift?

Agora vamos relacionar a arquitetura desta aula ao objetivo principal do treinamento.

Já estudamos na Fase 1 que os workers de um Hosted Cluster baseado em KubeVirt executam como máquinas virtuais no Management Cluster.

O OpenShift Virtualization fornecerá a infraestrutura necessária para executar essas máquinas virtuais.

#### 25.1. Visão das camadas

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster Bare Metal"]

        subgraph MANAGEMENT["Gerenciamento dos Hosted Clusters"]

            HC[HostedCluster]

            HCP[HostedControlPlane]

            NP[NodePool]

            HC --> HCP
            HC --> NP

        end

        subgraph VIRTUALIZATION["OpenShift Virtualization"]

            HCO[HyperConverged Operator]

            KV[KubeVirt]

            VM[VirtualMachine]

            VMI[VirtualMachineInstance]

            VL[virt-launcher]

            HCO --> KV

            VM --> VMI
            VMI --> VL

            KV --> VL

        end

        NP -. Provisionamento pela integração KubeVirt .-> VM

        subgraph PHYSICAL["Worker físico"]

            KVM[KVM]

            CPU[CPU e memória físicas]

            KVM --> CPU

        end

        VL --> KVM

    end

    subgraph GUEST["Hosted Cluster"]

        NODE[Worker RHCOS virtualizado]

        APP[Aplicações]

        NODE --> APP

    end

    VL --> NODE

    HCP -. Gerenciamento Kubernetes .-> NODE
```

O diagrama relaciona as responsabilidades estudadas anteriormente na Fase 1 às camadas de virtualização desta aula. Os controllers intermediários de provisionamento estão abstraídos e serão retomados durante a Fase 4.

#### 25.2. O mesmo equipamento representado em diferentes camadas

Considere um worker virtual chamado:

```text
hcp-prod-01-worker-0
```

Ele poderá aparecer de maneiras distintas dependendo do cluster e do recurso consultado.

| Local | Representação |
|---|---|
| Management Cluster | Recurso de máquina virtual |
| Management Cluster | VirtualMachineInstance |
| Management Cluster | Pod virt-launcher |
| Management Cluster | PVC utilizado como disco |
| Worker físico | Processo responsável pela execução da VM |
| Hosted Cluster | Node Kubernetes |
| Sistema convidado | RHCOS e kubelet |

Esse é um dos principais conhecimentos necessários para troubleshooting da arquitetura final.

Um problema observado como `Node NotReady` dentro de um Hosted Cluster poderá possuir sua origem em uma camada de virtualização do Management Cluster.

---

### 26. As três camadas de gerenciamento da infraestrutura

Vamos consolidar o que estudamos até agora nas três fases.

#### 26.1. Camada física

```text
MachineSet
    ↓
Machine
    ↓
BareMetalHost
    ↓
Ironic
    ↓
BMC
    ↓
Servidor físico
```

Responsável pelo ciclo de vida da infraestrutura física.

#### 26.2. Camada de virtualização

```text
HyperConverged
    ↓
KubeVirt
    ↓
Controllers de virtualização
    ↓
VirtualMachine
    ↓
VirtualMachineInstance
    ↓
virt-launcher
    ↓
QEMU/KVM
```

Responsável pelo gerenciamento da plataforma e pela execução das VMs.

#### 26.3. Camada dos Hosted Clusters

```text
HostedCluster
    ↓
HostedControlPlane e NodePool
    ↓
Provisionamento dos workers
    ↓
Máquinas virtuais KubeVirt
    ↓
Nodes do Hosted Cluster
```

Responsável pela administração dos clusters hospedados e de sua capacidade computacional.

#### 26.4. Arquitetura consolidada

```mermaid
flowchart TB

    subgraph L1["Camada 1 — Administração física"]
        MS[MachineSet]
        M[Machine]
        BMH[BareMetalHost]
        BMO[BMO e Ironic]
        HW[Servidor físico]

        MS --> M
        M --> BMH
        BMO --> BMH
        BMO --> HW
    end

    subgraph L2["Camada 2 — Management Cluster"]
        NODE[Node RHCOS]
        KVM[KVM]
        HCO[HyperConverged Operator]
        KV[KubeVirt]

        NODE --> KVM
        HCO --> KV
    end

    subgraph L3["Camada 3 — Virtualização"]
        VM[VirtualMachine]
        VMI[VirtualMachineInstance]
        VL[virt-launcher]
        DISK[PVC]
        NET[Redes virtuais]

        VM --> VMI
        VMI --> VL
        VL --> DISK
        VL --> NET
    end

    subgraph L4["Camada 4 — Hosted Cluster"]
        HCP[Hosted Control Plane]
        NP[NodePool]
        GN[Worker virtualizado]
        PODS[Pods das aplicações]

        NP -. Provisionamento .-> VM

        HCP --> GN
        GN --> PODS
    end

    HW --> NODE

    KV --> VM

    VL --> KVM

    VL --> GN
```

Essa representação será utilizada como referência durante o restante do treinamento.

---

### 27. Como inspecionar a arquitetura após a instalação?

Quando concluirmos a Aula 03, poderemos executar uma sequência de consultas para identificar os componentes estudados.

#### 27.1. Verificar os recursos da API

```bash
oc api-resources \
  --api-group=kubevirt.io
```

```bash
oc api-resources \
  --api-group=hco.kubevirt.io
```

```bash
oc api-resources \
  --api-group=cdi.kubevirt.io
```

Essas consultas permitem identificar os tipos de recursos disponibilizados pelos componentes instalados.

#### 27.2. Consultar o HyperConverged

```bash
oc get hyperconverged \
  -n openshift-cnv
```

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o yaml
```

#### 27.3. Consultar as condições do HCO

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '.status.conditions'
```

O objetivo será verificar quais condições a instalação efetivamente apresenta e identificar mensagens de reconciliação.

#### 27.4. Consultar o recurso KubeVirt

```bash
oc get kubevirt \
  -n openshift-cnv
```

```bash
oc get kubevirt kubevirt-kubevirt-hyperconverged \
  -n openshift-cnv \
  -o yaml
```

#### 27.5. Consultar os Operators e componentes

```bash
oc get deployments -n openshift-cnv
```

```bash
oc get daemonsets -n openshift-cnv
```

```bash
oc get pods -n openshift-cnv -o wide
```

#### 27.6. Consultar os recursos auxiliares

```bash
oc get cdi
```

```bash
oc get ssp -n openshift-cnv
```

```bash
oc get networkaddonsconfig
```

#### 27.7. Consultar o schema dos recursos

Como já estamos trabalhando com um modelo baseado em APIs Kubernetes, podemos utilizar `oc explain` para investigar o schema instalado.

```bash
oc explain hyperconverged.spec
```

```bash
oc explain virtualmachine.spec
```

```bash
oc explain virtualmachine.spec.template.spec
```

```bash
oc explain virtualmachineinstance.spec
```

Esses comandos serão especialmente úteis para confrontar os manifests com os campos efetivamente disponibilizados pela versão instalada.

---

### 28. Introdução ao troubleshooting por camada

Nesta primeira aula, ainda não realizaremos uma investigação completa dos componentes.

Entretanto, já podemos organizar o raciocínio inicial.

#### 28.1. Cenário 1 — Operator instalado, mas os componentes de virtualização não aparecem

Considere:

```text
CSV: Succeeded
HyperConverged: ausente
virt-api: ausente
virt-controller: ausente
virt-handler: ausente
```

A arquitetura documentada estabelece que, após a implantação dos Operators, o recurso `HyperConverged` precisa ser criado.

A primeira investigação deverá verificar:

```bash
oc get csv -n openshift-cnv
```

```bash
oc get hyperconverged -n openshift-cnv
```

A existência de um CSV em `Succeeded` não comprova isoladamente que toda a plataforma foi instanciada.

---

#### 28.2. Cenário 2 — HyperConverged existe, mas virt-handler não está disponível em um servidor

```text
HyperConverged: existente
virt-api: operacional
virt-controller: operacional
virt-handler worker-0: operacional
virt-handler worker-1: operacional
virt-handler worker-2: ausente
```

Investigue:

- Estado do DaemonSet.
- Node placement.
- Labels do servidor.
- Taints e tolerations.
- Condições do Node.
- Disponibilidade dos componentes locais.

```bash
oc get daemonset virt-handler \
  -n openshift-cnv
```

```bash
oc describe daemonset virt-handler \
  -n openshift-cnv
```

```bash
oc get pods \
  -n openshift-cnv \
  -o wide
```

---

#### 28.3. Cenário 3 — VM existe, mas permanece desligada

```text
VirtualMachine: existente
VirtualMachineInstance: ausente
virt-launcher: ausente
```

Antes de investigar falhas de virtualização, verifique a estratégia de execução.

```bash
oc get vm vm-app-01 \
  -n projeto-a \
  -o jsonpath='{.spec.runStrategy}{"\n"}'
```

Uma VM configurada para permanecer desligada poderá apresentar exatamente esse comportamento.

---

#### 28.4. Cenário 4 — VMI criada, mas Pod permanece Pending

```text
VirtualMachine: existente
VirtualMachineInstance: existente
virt-launcher: Pending
```

Investigue inicialmente:

- Capacidade disponível.
- Scheduling.
- Afinidade.
- Taints.
- Recursos de armazenamento.
- Dependências da rede.
- Requisitos específicos da VM.

```bash
oc get pods -n projeto-a -o wide
```

```bash
oc describe pod <POD_VIRT_LAUNCHER> \
  -n projeto-a
```

```bash
oc get pvc -n projeto-a
```

```bash
oc get dv -n projeto-a
```

---

#### 28.5. Cenário 5 — VM aguardando preparação do disco

```text
VirtualMachine: existente
DataVolume: operação incompleta
PVC: pendente ou com conteúdo indisponível
```

A investigação deverá incluir o CDI.

```bash
oc get dv -n projeto-a
```

```bash
oc describe dv <DATAVOLUME> \
  -n projeto-a
```

```bash
oc get pvc -n projeto-a
```

A disponibilidade dos componentes de computação não resolve uma dependência de armazenamento ainda incompleta.

---

### 29. Matriz de componentes para troubleshooting

| Sintoma | Primeira camada de investigação |
|---|---|
| Subscription não instala | OLM e catálogo |
| CSV não conclui | OLM e Operators |
| HyperConverged rejeitado | Schema e hco-webhook |
| Recursos especializados ausentes | HCO |
| Componentes KubeVirt ausentes | KubeVirt CR e virt-operator |
| Operações específicas de VM falham | API e virt-api |
| Nova instância não gera Pod | Controllers KubeVirt |
| Componente local ausente | virt-handler e placement |
| Pod de execução apresenta erro | virt-launcher, QEMU e infraestrutura local |
| Pod permanece Pending | Scheduler, capacidade e dependências |
| Imagem não é importada | CDI e armazenamento |
| Upload de imagem falha | CDI API Server e Upload Proxy |
| Interface adicional não funciona | Multus, NAD, CNI e rede física |
| Bridge necessária não disponível | Configuração da bridge e bridge-marker |
| Templates indisponíveis | SSP |
| Boot Sources indisponíveis | SSP, CDI e StorageClass |
| Falha durante Live Migration | Recursos, storage, rede e compatibilidade de CPU |

Essa matriz será aprofundada conforme estudarmos os componentes individualmente.

---

### 30. Impacto arquitetural da indisponibilidade dos componentes

Uma das características mais importantes dessa plataforma é a separação entre os componentes de gerenciamento e os processos que executam as máquinas virtuais.

A tabela apresenta hipóteses de impacto derivadas das responsabilidades documentadas de cada componente. Ela não representa uma garantia de comportamento durante falhas ou uma matriz oficial de disponibilidade do produto.

| Componente indisponível | Impacto potencial |
|---|---|
| HCO | Reconciliação da configuração integrada prejudicada |
| virt-operator | Manutenção e reconciliação dos componentes KubeVirt prejudicadas |
| virt-api | Operações administrativas específicas das VMs prejudicadas |
| virt-controller | Criação e reconciliação de instâncias prejudicadas |
| virt-handler | Gerenciamento das VMs do respectivo Node prejudicado |
| virt-launcher | Execução da instância correspondente diretamente afetada |
| CDI | Importações, preparação e uploads de discos prejudicados |
| SSP | Templates e recursos auxiliares prejudicados |
| Componentes de rede | Conectividade ou criação de interfaces poderá ser afetada |
| Storage CSI | Provisionamento e acesso aos volumes poderão ser afetados |
| Worker físico | Todas as VMs e workloads locais poderão ser afetados |

Uma indisponibilidade do HCO, isoladamente, não permite concluir que todas as máquinas virtuais existentes serão encerradas.

Da mesma forma, a existência de um HCO saudável não comprova que todas as VMs estão operacionais.

Essa distinção será fundamental durante o estudo de disponibilidade e recuperação.

---

### 31. Resumo arquitetural da aula

Podemos consolidar toda a arquitetura do OpenShift Virtualization em quatro camadas principais.

| Camada | Componentes |
|---|---|
| Instalação e ciclo de vida dos Operators | OLM, Subscription e CSV |
| Configuração integrada | HCO e HyperConverged |
| Gerenciamento especializado | virt-operator, CDI, CNAO, SSP e HPP |
| Execução das VMs | virt-controller, virt-handler, virt-launcher, QEMU e KVM |

```mermaid
flowchart TB

    subgraph L1["1 — Instalação"]
        OLM[Operator Lifecycle Manager]
    end

    subgraph L2["2 — Configuração integrada"]
        HCO[HyperConverged Operator]
        HC[HyperConverged CR]
        HC --> HCO
    end

    subgraph L3["3 — Operators especializados"]

        VO[virt-operator]

        CDI[cdi-operator]

        CNAO[Network Addons Operator]

        SSP[SSP Operator]

        HPP[Hostpath Provisioner Operator]

    end

    subgraph L4["4 — Execução"]

        API[virt-api]

        CTRL[virt-controller]

        VH[virt-handler]

        VL[virt-launcher]

        QEMU[QEMU e Libvirt]

        KVM[KVM]

        VM[Guest OS]

        CTRL --> VL

        VH --> VL

        VL --> QEMU

        QEMU --> KVM

        QEMU --> VM

    end

    HW[Servidor físico]

    OLM --> HCO
    OLM --> VO
    OLM --> CDI
    OLM --> CNAO
    OLM --> SSP
    OLM --> HPP

    HCO -->|KubeVirt CR| VO

    HCO -->|CDI CR| CDI

    HCO -->|NetworkAddonsConfig| CNAO

    HCO -->|SSP CR| SSP

    VO --> API
    VO --> CTRL
    VO --> VH

    KVM --> HW
```

A principal característica da arquitetura é a utilização de múltiplos níveis de reconciliação para administrar uma infraestrutura de virtualização integrada à API do OpenShift.

---

### 32. Conhecimentos necessários antes de avançar

Antes de iniciar a Aula 02, é importante conseguir responder às seguintes perguntas.

#### Arquitetura da plataforma

- Qual é a diferença entre OpenShift Virtualization e KubeVirt?
- Qual é a função do HyperConverged Operator?
- Qual é a diferença entre HCO e `virt-operator`?
- Qual é a responsabilidade do OLM?
- Por que a instalação dos Operators e a criação do HyperConverged constituem etapas diferentes?
- Qual recurso representa a fonte central de configuração da plataforma?

#### Execução das máquinas virtuais

- Qual é a diferença entre VirtualMachine e VirtualMachineInstance?
- Qual componente cria o Pod correspondente à instância?
- Qual componente acompanha as VMs localmente em cada Node?
- Qual componente fornece o ambiente de execução da máquina virtual?
- Qual é a relação entre `virt-launcher`, Libvirt, QEMU e KVM?
- Qual é a diferença entre um container tradicional e uma VM executada pelo OpenShift Virtualization?

#### Recursos auxiliares

- Qual problema o CDI resolve?
- Qual é a diferença entre DataVolume e PVC?
- Qual é a função do Cluster Network Addons Operator?
- Para que serve o Bridge Marker?
- Qual é a responsabilidade do SSP?
- Quando o Hostpath Provisioner se torna funcional?

#### Integração com Hosted Control Planes

- Em qual cluster estão os recursos de virtualização?
- Como um worker virtual pode ser representado simultaneamente por uma VMI e por um Node Kubernetes?
- Qual é a diferença entre a Machine de um servidor físico e uma VirtualMachine utilizada pelo Hosted Cluster?
- Quais camadas devem ser investigadas quando um worker virtualizado apresenta problemas?

Na próxima aula, aprofundaremos a arquitetura interna do `virt-api`, `virt-controller`, `virt-handler` e `virt-launcher`, acompanhando como esses componentes interagem desde uma solicitação de inicialização até a execução efetiva da máquina virtual no servidor físico.

[↑ Voltar ao índice da Fase 3](#indice)

---

### Referências oficiais consultadas

**Red Hat OpenShift Virtualization 4.22**

#### Arquitetura da plataforma

- [OpenShift Virtualization architecture](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_platform_architecture)
- [HyperConverged Operator (HCO)](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_hco_operator)
- [OpenShift Virtualization Operator — virt-operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_virt_operator)

#### Armazenamento e recursos auxiliares

- [Containerized Data Importer (CDI) Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_cdi_operator)
- [Hostpath Provisioner (HPP) Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_hpp_operator)
- [Scheduling, Scale, and Performance (SSP) Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_ssp_operator)
- [Storage requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_storage_requirements)

#### Networking

- [Cluster Network Addons Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-shared_virt_about_cluster_network_addons_operator)

#### Instalação e gerenciamento

- [Installation of the OpenShift Virtualization Operator by using the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/install-virt_install_operator_cli)
- [Deploy the OpenShift Virtualization Operator with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/install-conditional_virt_deploying_operator_cli)
- [Apply node placement rules](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_applying_node_placement_rules)

#### Execução e ciclo de vida das máquinas virtuais

- [Virtual machine instances](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_vmis)
- [Run and eviction strategies](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_run_eviction_strategies)
- [Cluster CPU requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cpu_requirements)
- [Physical resource overhead requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cluster_resource_requirements)
- [Live migration requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_live_migration_requirements)

---

<a name="aula-02"></a>

## Aula 02 — Instalação e configuração inicial do OpenShift Virtualization

[↑ Voltar ao índice](#indice)

**Fase 3 — OpenShift Virtualization**

**Versões de referência:**

- Red Hat OpenShift Container Platform 4.22.
- Red Hat OpenShift Virtualization 4.22.

---

### 1. Objetivos da aula

Na aula anterior, estudamos a arquitetura do OpenShift Virtualization, o funcionamento do HyperConverged Operator (HCO), o KubeVirt e os demais componentes responsáveis pela administração das máquinas virtuais.

Nesta aula, realizaremos o planejamento e o procedimento de instalação da plataforma sobre o Management Cluster Bare Metal preparado durante a Fase 2.

Nosso objetivo será obter uma infraestrutura de virtualização operacional e organizada para receber futuramente os workers dos Hosted Clusters.

Ao final, você deverá conseguir:

- Validar os pré-requisitos da instalação.
- Instalar o OpenShift Virtualization pelo console web.
- Instalar o OpenShift Virtualization utilizando CLI e YAML.
- Compreender a diferença entre instalar o Operator e criar o recurso `HyperConverged`.
- Configurar a distribuição dos componentes de gerenciamento e execução.
- Direcionar os workloads de virtualização aos servidores físicos apropriados.
- Acompanhar a reconciliação do HCO.
- Validar os componentes instalados.
- Diagnosticar os principais problemas de instalação.

> **Escopo do laboratório:** utilizaremos um Management Cluster conectado aos registries externos, com OpenShift Container Platform 4.22 instalado via IPI Bare Metal. Os comandos e resultados são exemplos de implantação e validação que deverão ser adaptados ao inventário real.

---

### 2. Arquitetura que desejamos implementar

Continuaremos utilizando a infraestrutura planejada na Fase 2.

| Grupo | Quantidade | Responsabilidade |
|---|---:|---|
| Masters | 3 | Control plane do Management Cluster |
| Infra nodes | 3 | Serviços de infraestrutura e gerenciamento |
| Workers | 6 | Execução das máquinas virtuais |
| **Total** | **12** | Infraestrutura física |

#### 2.1. Distribuição física

| Node | Função planejada | Failure Domain |
|---|---|---|
| master-0 | Control plane | rack-a |
| master-1 | Control plane | rack-b |
| master-2 | Control plane | rack-c |
| infra-0 | Infraestrutura | rack-a |
| infra-1 | Infraestrutura | rack-b |
| infra-2 | Infraestrutura | rack-c |
| worker-0 | Virtualização | rack-a |
| worker-1 | Virtualização | rack-b |
| worker-2 | Virtualização | rack-c |
| worker-3 | Virtualização | rack-a |
| worker-4 | Virtualização | rack-b |
| worker-5 | Virtualização | rack-c |

#### 2.2. Distribuição lógica desejada

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster — OpenShift 4.22"]

        subgraph MASTER["Control Plane"]
            M0[master-0]
            M1[master-1]
            M2[master-2]
        end

        subgraph INFRA["Infraestrutura e gerenciamento"]

            I0[infra-0]
            I1[infra-1]
            I2[infra-2]

            HCO[HCO e Operators]

            API[virt-api]

            CTRL[virt-controller]

            CDI[Componentes CDI]

        end

        subgraph COMPUTE["Workers de virtualização"]

            W0[worker-0]
            W1[worker-1]
            W2[worker-2]
            W3[worker-3]
            W4[worker-4]
            W5[worker-5]

            VH[virt-handler]

            VL[virt-launcher]

            VM[Máquinas virtuais]

            VH --> VL --> VM

        end

        MASTER --> INFRA

        INFRA --> COMPUTE

    end

    style MASTER fill:#dbeafe
    style INFRA fill:#fff3cd
    style COMPUTE fill:#d8f3dc
```

Essa distribuição é uma decisão arquitetural do nosso laboratório.

A intenção é separar os componentes administrativos da virtualização dos servidores responsáveis pela execução das VMs.

Isso facilitará futuramente:

- Planejamento de capacidade.
- Manutenção dos workers.
- Distribuição dos workloads.
- Diagnóstico de falhas.
- Identificação do consumo dos componentes de gerenciamento.
- Integração com o HyperShift.

A utilização dos mesmos infra nodes para componentes do OpenShift Virtualization e futuros Hosted Control Planes deverá ser acompanhada de dimensionamento adequado.

---

### 3. Etapas da instalação

A instalação do OpenShift Virtualization possui duas etapas fundamentais.

#### Etapa 1 — Instalação dos Operators

O OLM disponibiliza os componentes responsáveis pelo gerenciamento da plataforma.

Recursos envolvidos:

```text
Namespace
OperatorGroup
Subscription
InstallPlan
ClusterServiceVersion
```

#### Etapa 2 — Implantação da plataforma

O administrador cria o recurso `HyperConverged`.

A partir desse momento, o HCO inicia a reconciliação dos componentes especializados.

```mermaid
flowchart TD

    A[Management Cluster operacional]

    B[Namespace openshift-cnv]

    C[OperatorGroup]

    D[Subscription]

    E[OLM e InstallPlan]

    F[ClusterServiceVersion]

    G[Operators instalados]

    H[HyperConverged CR]

    I[Reconciliação do HCO]

    J[KubeVirt]

    K[CDI]

    L[SSP]

    M[NetworkAddonsConfig]

    N[Plataforma de virtualização operacional]

    A --> B --> C --> D --> E --> F --> G

    G --> H --> I

    I --> J
    I --> K
    I --> L
    I --> M

    J --> N
    K --> N
    L --> N
    M --> N
```

Essa distinção será importante durante o troubleshooting.

É possível que o Operator esteja instalado corretamente, mas a plataforma de virtualização ainda não tenha sido efetivamente implantada.

---

### 4. Validação dos pré-requisitos

Na [Aula 11 da Fase 2](fase-02-bare-metal.md#aula-11), realizamos o planejamento detalhado das validações pós-instalação.

Neste momento, faremos uma verificação objetiva dos componentes necessários à instalação da virtualização.

#### 4.1. Confirmar o acesso ao Management Cluster

```bash
oc whoami
```

```bash
oc whoami --show-server
```

Resultado esperado:

```text
https://api.mgmt-01.example.com:6443
```

A documentação exige permissões administrativas de `cluster-admin` para o procedimento.

Essa verificação será especialmente importante quando começarmos a administrar múltiplos clusters com diferentes kubeconfigs.

#### 4.2. Verificar a versão do OpenShift

```bash
oc get clusterversion
```

Resultado ilustrativo:

```text
NAME      VERSION   AVAILABLE   PROGRESSING
version   4.22.z    True        False
```

O OpenShift Virtualization deve utilizar a versão correspondente do OpenShift Container Platform.

Para nosso ambiente:

| Componente | Versão |
|---|---|
| OpenShift Container Platform | 4.22 |
| OpenShift Virtualization | 4.22 |

O nível de atualização específico de cada produto deve ser confirmado nos respectivos canais de distribuição.

#### 4.3. Verificar a saúde da plataforma

```bash
oc get clusteroperators
```

```bash
oc get nodes -o wide
```

```bash
oc get machineconfigpools
```

Os critérios operacionais esperados são:

| Recurso | Condição |
|---|---|
| Cluster Operators | Disponíveis e estabilizados |
| Nodes | `Ready` |
| MachineConfigPools | Atualizados e sem degradação |
| Etcd | Operacional |
| Machine API | Operacional |
| Bare Metal Operator | Operacional |

#### 4.4. Verificar a topologia de alta disponibilidade

```bash
oc get infrastructure cluster \
  -o json | jq '{
    platform: .status.platformStatus.type,
    controlPlaneTopology: .status.controlPlaneTopology,
    infrastructureTopology: .status.infrastructureTopology
  }'
```

Resultado esperado:

```json
{
  "platform": "BareMetal",
  "controlPlaneTopology": "HighlyAvailable",
  "infrastructureTopology": "HighlyAvailable"
}
```

A documentação estabelece que os recursos de alta disponibilidade do OpenShift Virtualization exigem um cluster instalado com três control plane nodes e a topologia de control plane `HighlyAvailable`.

#### 4.5. Revisar os requisitos específicos de virtualização

| Requisito | Situação esperada |
|---|---|
| CPU suportada pelo RHEL 9 | Validada |
| Intel VT-x ou AMD-V | Habilitado |
| NX | Habilitado |
| Compatibilidade entre CPUs | Avaliada |
| Memória disponível | Dimensionada |
| OVN-Kubernetes | Operacional |
| StorageClass padrão | Disponível |
| Storage RWX | Planejado e validado para Live Migration |
| Multus | Operacional |
| Failure Domains | Configurados |
| Capacidade de contingência | Dimensionada |

Esses requisitos foram aprofundados na fase anterior.

---

### 5. Planejamento do placement antes da instalação

Antes de iniciar o procedimento, precisamos compreender uma particularidade importante do OpenShift Virtualization.

**Existem dois mecanismos distintos de configuração de node placement envolvidos na instalação.**

| Recurso | Responsabilidade |
|---|---|
| `Subscription` | Determinar onde o OLM poderá executar os Operators instalados |
| `HyperConverged` | Determinar o placement dos componentes e workloads gerenciados pela plataforma |

Essa distinção é especialmente relevante em ambientes que possuem infra nodes dedicados.

#### 5.1. Placement realizado pela Subscription

A documentação identifica os seguintes componentes entre aqueles afetados pelas regras de placement da `Subscription`:

- `aaq-operator`.
- `cdi-operator`.
- `cluster-network-addons-operator`.
- `hco-operator`.
- `hco-webhook`.
- `hostpath-provisioner-operator`.
- `hyperconverged-cluster-cli-download`.
- `kubevirt-migration-operator`.
- `ssp-operator`.
- `virt-operator`.

Esses componentes são instalados antes mesmo da criação do recurso `HyperConverged`.

#### 5.2. Placement realizado pelo HyperConverged

O HCO disponibiliza configurações para duas categorias:

- `infra`.
- `workload`.

A documentação apresenta componentes como:

- `virt-api`.
- `virt-controller`.
- `virt-exportproxy`.
- `virt-template-validator`.
- `cdi-apiserver`.
- `cdi-deployment`.
- `cdi-uploadproxy`.
- Componentes do Kubemacpool.
- Componentes auxiliares de virtualização.

Além disso, a configuração de workloads permite definir os nodes destinados à execução das cargas de virtualização.

#### 5.3. Visão arquitetural

```mermaid
flowchart TB

    SUB[Subscription]

    HC[HyperConverged]

    SUB --> OPERATORS[Placement dos Operators]

    HC --> INFRA[Placement de infraestrutura]

    HC --> WORKLOAD[Placement dos workloads]

    OPERATORS --> I0[Infra nodes]

    INFRA --> I0

    WORKLOAD --> W0[Workers de virtualização]

    I0 --> HCO[HCO e Operators]

    I0 --> CTRL[virt-api e virt-controller]

    W0 --> VH[virt-handler]

    W0 --> VL[virt-launcher e VMs]
```

Se configurarmos somente o placement do `HyperConverged`, não estaremos necessariamente controlando a localização de todos os Pods instalados inicialmente pelo OLM.

---

### 6. Preparando os labels dos servidores

Para nosso laboratório, utilizaremos os labels existentes dos infra nodes e um label adicional para identificar os workers de virtualização.

#### 6.1. Verificar os labels existentes

```bash
oc get nodes \
  -L node-role.kubernetes.io/infra \
  -L topology.kubernetes.io/zone \
  -L workload-profile
```

Também podemos consultar individualmente:

```bash
oc get node worker-0 --show-labels
```

Os nomes dos servidores estão abreviados nos exemplos. Utilize os nomes reais retornados pelo cluster.

#### 6.2. Identificar os workers destinados à virtualização

Adotaremos o seguinte label administrativo:

```yaml
workload-profile: virtualization
```

Aplicação:

```bash
oc label node \
  worker-0 \
  worker-1 \
  worker-2 \
  worker-3 \
  worker-4 \
  worker-5 \
  workload-profile=virtualization
```

Esse label é uma convenção escolhida para o laboratório.

Ele não representa um label obrigatório do OpenShift Virtualization.

#### 6.3. Validar os workers selecionados

```bash
oc get nodes \
  -l workload-profile=virtualization
```

Resultado esperado:

```text
NAME       STATUS   ROLES
worker-0   Ready    worker
worker-1   Ready    worker
worker-2   Ready    worker
worker-3   Ready    worker
worker-4   Ready    worker
worker-5   Ready    worker
```

#### 6.4. Verificar os infra nodes

```bash
oc get nodes \
  -l node-role.kubernetes.io/infra
```

Resultado esperado:

```text
NAME      STATUS   ROLES
infra-0   Ready    infra,worker
infra-1   Ready    infra,worker
infra-2   Ready    infra,worker
```

Para utilizar o seletor:

```yaml
node-role.kubernetes.io/infra: ""
```

confirme que o valor do label nesses nodes é efetivamente uma string vazia.

#### 6.5. Verificar os taints existentes

```bash
oc get nodes -o json | jq -r '
  .items[]
  | [
      .metadata.name,
      (
        (.spec.taints // [])
        | map(
            .key + "=" + (.value // "") + ":" + .effect
          )
        | join(",")
      )
    ]
  | @tsv
'
```

Exemplo ilustrativo:

```text
master-0   node-role.kubernetes.io/master=:NoSchedule
master-1   node-role.kubernetes.io/master=:NoSchedule
master-2   node-role.kubernetes.io/master=:NoSchedule
infra-0    node-role.kubernetes.io/infra=reserved:NoSchedule
infra-1    node-role.kubernetes.io/infra=reserved:NoSchedule
infra-2    node-role.kubernetes.io/infra=reserved:NoSchedule
worker-0
worker-1
worker-2
```

Se existirem taints nos infra nodes, as configurações de placement precisarão considerar as respectivas tolerations.

> **Atenção:** não aplique novos taints indiscriminadamente durante a instalação. Um taint poderá impedir o agendamento de outros componentes existentes ou das futuras VMs dos Hosted Clusters, dependendo das tolerations disponíveis.

---

### 7. Método 1 — Instalação pelo console web

O console permite realizar a instalação inicial sem elaborar manualmente todos os manifestos do OLM.

É um método interessante para conhecer o produto e validar o processo de instalação em laboratório.

#### 7.1. Acessar o catálogo de software

No console web do Management Cluster, utilize a perspectiva administrativa.

Acesse:

```text
Administrator
└── Ecosystem
    └── Software Catalog
```

No campo de pesquisa, informe:

```text
Virtualization
```

Selecione:

```text
OpenShift Virtualization
```

Confirme que o fornecedor apresentado é a Red Hat.

#### 7.2. Iniciar a instalação

Clique em:

```text
Install
```

Na tela de configuração, revise os seguintes parâmetros.

| Parâmetro | Configuração recomendada |
|---|---|
| Operator | OpenShift Virtualization |
| Source | Red Hat |
| Update Channel | `stable` |
| Installed Namespace | `openshift-cnv` |
| Approval Strategy | `Automatic` |

#### 7.3. Update Channel

Selecione:

```text
stable
```

A documentação da Red Hat informa que a utilização desse canal permite instalar a versão de OpenShift Virtualization compatível com a versão do OpenShift Container Platform.

Não precisamos selecionar arbitrariamente um canal baseado em uma versão anterior.

#### 7.4. Namespace obrigatório

Mantenha a opção de namespace recomendado pelo Operator:

```text
openshift-cnv
```

O namespace será criado automaticamente se ainda não existir.

> **Requisito oficial:** a documentação do OpenShift Virtualization 4.22 informa que a tentativa de instalação em um namespace diferente de `openshift-cnv` ocasiona falha na instalação.

Isso deverá ser considerado também em futuras implementações utilizando GitOps.

#### 7.5. Approval Strategy

A Red Hat recomenda fortemente:

```text
Automatic
```

A utilização de aprovação manual exige cuidado adicional, pois o OpenShift Virtualization precisa permanecer em uma versão correspondente à do OpenShift Container Platform.

A documentação alerta que deixar de aplicar determinadas atualizações pode colocar o ambiente em uma combinação sem suporte.

Esse comportamento deverá ser considerado futuramente durante o planejamento de upgrades do Management Cluster.

#### 7.6. Confirmar a instalação

Clique em:

```text
Install
```

Aguarde a conclusão da instalação do Operator.

Nesse momento, o OLM estará processando os recursos necessários à implantação dos componentes de gerenciamento.

#### 7.7. Criar o HyperConverged

Após a instalação bem-sucedida, selecione:

```text
Create HyperConverged
```

O console disponibiliza opções de configuração para:

```text
Infra node placement
Workloads node placement
```

Podemos manter os valores padrão em um ambiente sem requisitos específicos de distribuição ou configurar os seletores correspondentes aos grupos definidos anteriormente.

Para nosso laboratório:

| Categoria | Seleção desejada |
|---|---|
| Infra | Nodes identificados como `infra` |
| Workloads | Nodes com `workload-profile=virtualization` |

Após revisar a configuração, clique em:

```text
Create
```

O HCO iniciará a implantação dos componentes.

#### 7.8. Acompanhar os Pods

Acesse:

```text
Workloads
└── Pods
    └── Project: openshift-cnv
```

Acompanhe a criação dos componentes e investigue Pods que permaneçam em condições como:

- `Pending`.
- `CrashLoopBackOff`.
- `ImagePullBackOff`.
- `Error`.

#### 7.9. Limitação do método pelo console

Uma particularidade importante da documentação 4.22 é que **as regras de node placement da Subscription não podem ser configuradas pelo fluxo de instalação do console web**.

As opções de placement disponibilizadas durante a criação do `HyperConverged` não substituem essa configuração.

Portanto, para uma implantação que exija controle sobre a localização dos próprios Operators desde o início, recomendo o método via CLI e YAML apresentado a seguir.

---

### 8. Método 2 — Instalação via CLI e YAML

Para nosso Management Cluster de produção, esse será o método de referência.

Ele permite:

- Revisar configurações previamente.
- Controlar o placement dos Operators.
- Registrar os manifestos no Git.
- Reproduzir o ambiente.
- Automatizar futuras instalações.
- Integrar a implantação ao Argo CD.

Os dois métodos apresentados são alternativas de instalação. Se o Operator já foi instalado pelo console, não crie uma segunda Subscription para o mesmo produto.

#### 8.1. Organização sugerida

```text
openshift-virtualization/
│
├── 01-operator-install.yaml
└── 02-hyperconverged.yaml
```

A separação facilita controlar a dependência entre a instalação dos Operators e a criação do HyperConverged.

#### 8.2. Consultar o catálogo disponível

Antes de criar a Subscription, identifique o pacote disponibilizado pelo catálogo oficial.

```bash
oc get packagemanifest \
  --selector=catalog=redhat-operators \
  --field-selector metadata.name=kubevirt-hyperconverged \
  -n openshift-marketplace \
  -o yaml
```

Para visualizar apenas os canais e CSVs apresentados:

```bash
oc get packagemanifest \
  --selector=catalog=redhat-operators \
  --field-selector metadata.name=kubevirt-hyperconverged \
  -n openshift-marketplace \
  -o json | jq '
    .items[]
    | {
        package: .metadata.name,
        catalog: .status.catalogSource,
        channels: [
          .status.channels[]
          | {
              name: .name,
              currentCSV: .currentCSV
            }
        ]
      }
  '
```

Exemplo ilustrativo:

```json
{
  "package": "kubevirt-hyperconverged",
  "catalog": "redhat-operators",
  "channels": [
    {
      "name": "stable",
      "currentCSV": "kubevirt-hyperconverged-operator.v4.22.z"
    }
  ]
}
```

O filtro por catálogo é importante porque o OLM pode possuir múltiplas fontes de Operators.

A versão real deverá ser obtida do catálogo disponível no ambiente.

---

### 9. Criando Namespace, OperatorGroup e Subscription

O manifesto abaixo utiliza a estrutura documentada para o OpenShift Virtualization 4.22 e incorpora o placement de infraestrutura planejado para nosso laboratório.

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: openshift-cnv

  labels:
    openshift.io/cluster-monitoring: "true"

---

apiVersion: operators.coreos.com/v1
kind: OperatorGroup

metadata:
  name: kubevirt-hyperconverged-group
  namespace: openshift-cnv

spec:
  targetNamespaces:
    - openshift-cnv

---

apiVersion: operators.coreos.com/v1alpha1
kind: Subscription

metadata:
  name: hco-operatorhub
  namespace: openshift-cnv

spec:
  source: redhat-operators

  sourceNamespace: openshift-marketplace

  name: kubevirt-hyperconverged

  channel: stable

  installPlanApproval: Automatic

  config:
    nodeSelector:
      node-role.kubernetes.io/infra: ""
```

O exemplo pressupõe que os infra nodes estejam disponíveis para agendamento e que não possuam taints adicionais incompatíveis.

#### 9.1. Namespace

```yaml
metadata:
  name: openshift-cnv
```

Representa o namespace obrigatório de gerenciamento do OpenShift Virtualization.

#### 9.2. Integração com monitoramento

```yaml
labels:
  openshift.io/cluster-monitoring: "true"
```

Esse label integra a configuração do namespace ao mecanismo de monitoramento da plataforma e está presente no manifesto oficial de instalação.

#### 9.3. OperatorGroup

```yaml
spec:
  targetNamespaces:
    - openshift-cnv
```

Define o escopo utilizado pelo OLM para a instalação do Operator.

A documentação utiliza o namespace `openshift-cnv` como destino.

Isso não significa que todas as VMs precisarão ser criadas nesse namespace.

A instalação dos componentes administrativos e os namespaces utilizados pelos workloads de virtualização são responsabilidades diferentes.

#### 9.4. Subscription

```yaml
name: kubevirt-hyperconverged
```

Identifica o pacote que deverá ser instalado.

```yaml
source: redhat-operators
```

Identifica o catálogo do fornecedor.

```yaml
sourceNamespace: openshift-marketplace
```

Identifica o namespace do catálogo.

```yaml
channel: stable
```

Seleciona o canal recomendado para a plataforma.

```yaml
installPlanApproval: Automatic
```

Estabelece aprovação automática dos InstallPlans.

#### 9.5. O parâmetro startingCSV

O exemplo oficial da documentação 4.22 apresenta um CSV específico:

```yaml
startingCSV: kubevirt-hyperconverged-operator.v4.22.19
```

Esse valor representa a versão utilizada no exemplo documental consultado.

No manifesto do laboratório, optamos por não fixar `startingCSV`, permitindo que a seleção seja realizada pelo OLM conforme o canal e o catálogo disponível.

Não devemos presumir que o patch apresentado no exemplo oficial estará disponível em todos os ambientes.

Caso a organização exija iniciar a instalação com um CSV específico, esse requisito deverá ser integrado à política de aprovação e atualização do Operator.

#### 9.6. Placement da Subscription

```yaml
config:
  nodeSelector:
    node-role.kubernetes.io/infra: ""
```

Esse bloco orienta o OLM a executar os Operators do produto em nodes com o label correspondente.

De acordo com a documentação 4.22, o objeto `Subscription` suporta regras de placement utilizando `nodeSelector` e `tolerations`.

O objeto não suporta a regra de placement `affinity` nesse contexto.

---

### 10. Configurando tolerations para os Operators

Se os infra nodes estiverem protegidos por um taint como:

```text
node-role.kubernetes.io/infra=reserved:NoSchedule
```

Precisaremos adicionar uma toleration correspondente.

Exemplo do bloco da Subscription:

```yaml
spec:
  source: redhat-operators

  sourceNamespace: openshift-marketplace

  name: kubevirt-hyperconverged

  channel: stable

  installPlanApproval: Automatic

  config:
    nodeSelector:
      node-role.kubernetes.io/infra: ""

    tolerations:
      - key: node-role.kubernetes.io/infra
        operator: Equal
        value: reserved
        effect: NoSchedule
```

#### 10.1. Diferença entre seletor e toleration

| Configuração | Função |
|---|---|
| `nodeSelector` | Restringir os nodes elegíveis |
| `tolerations` | Permitir agendamento diante de taints correspondentes |
| `affinity` | Configurar critérios adicionais de preferência ou obrigatoriedade nos recursos que a suportam |

Uma toleration permite que o Pod seja considerado para um Node protegido pelo taint.

O seletor determina o conjunto de servidores que deverá ser utilizado.

#### 10.2. Exemplo de falha de placement

```mermaid
flowchart TB

    SUB[Subscription]

    SELECTOR[Selecionar infra nodes]

    SCHED[Scheduler]

    I0[infra-0<br/>NoSchedule]
    I1[infra-1<br/>NoSchedule]
    I2[infra-2<br/>NoSchedule]

    PENDING[Pod Pending]

    SUB --> SELECTOR --> SCHED

    SCHED -. Sem toleration .-> I0
    SCHED -. Sem toleration .-> I1
    SCHED -. Sem toleration .-> I2

    SCHED --> PENDING

    style PENDING fill:#ffb3b3,color:#000
```

Se todos os nodes selecionados possuírem taints incompatíveis, os Operators poderão permanecer em `Pending`.

Esse é um dos primeiros pontos a investigar quando a instalação não avança.

---

### 11. Aplicando o manifesto de instalação

Após revisar os labels e as tolerations, aplique o arquivo.

```bash
oc apply -f 01-operator-install.yaml
```

Resultado esperado para uma instalação nova:

```text
namespace/openshift-cnv created
operatorgroup.operators.coreos.com/kubevirt-hyperconverged-group created
subscription.operators.coreos.com/hco-operatorhub created
```

Se o namespace já existir, o resultado poderá indicar que ele foi configurado ou permaneceu inalterado.

#### 11.1. Verificar a Subscription

```bash
oc get subscription \
  -n openshift-cnv
```

Resultado ilustrativo:

```text
NAME              PACKAGE                   SOURCE             CHANNEL
hco-operatorhub   kubevirt-hyperconverged   redhat-operators   stable
```

#### 11.2. Verificar o InstallPlan

```bash
oc get installplan \
  -n openshift-cnv
```

Exemplo:

```text
NAME            APPROVAL    APPROVED
install-abc12   Automatic   true
```

#### 11.3. Acompanhar o CSV

```bash
watch oc get csv -n openshift-cnv
```

A documentação apresenta como condição de sucesso:

```text
PHASE: Succeeded
```

Exemplo baseado no patch apresentado na documentação:

```text
NAME                                         DISPLAY                   VERSION   PHASE
kubevirt-hyperconverged-operator.v4.22.19    OpenShift Virtualization  4.22.19   Succeeded
```

O valor do patch poderá ser diferente no ambiente real.

#### 11.4. Consultar os Pods implantados inicialmente

```bash
oc get pods \
  -n openshift-cnv \
  -o wide
```

Nesse momento, esperamos encontrar os componentes administrativos implantados pelo OLM.

Entre eles:

```text
hco-operator
hco-webhook
virt-operator
cdi-operator
ssp-operator
cluster-network-addons-operator
```

Os nomes completos dos Pods terão sufixos gerados pelos respectivos controllers.

#### 11.5. Verificar se a API HyperConverged está disponível

```bash
oc api-resources \
  --api-group=hco.kubevirt.io
```

Consulte o schema instalado:

```bash
oc explain hyperconverged.spec \
  --api-version=hco.kubevirt.io/v1
```

O objetivo é confirmar que o recurso pode ser reconhecido e que a API correspondente está disponível antes da próxima etapa.

---

### 12. Configuração inicial do HyperConverged Operator

Após a instalação bem-sucedida dos Operators, precisamos criar o recurso que representará a configuração integrada do OpenShift Virtualization.

#### 12.1. Configuração mínima oficial

O manifesto básico apresentado na documentação é:

```yaml
apiVersion: hco.kubevirt.io/v1
kind: HyperConverged

metadata:
  name: kubevirt-hyperconverged
  namespace: openshift-cnv

spec: {}
```

Essa configuração permite iniciar o deployment utilizando os padrões da plataforma.

Para nosso ambiente, desejamos controlar também a distribuição dos componentes.

#### 12.2. Configuração de node placement no OpenShift Virtualization 4.22

A documentação específica de placement apresenta a seguinte estrutura para a API `hco.kubevirt.io/v1`:

```yaml
spec:
  deployment:
    nodePlacements:
      infra:
        nodeSelector:
          ...
      workload:
        nodeSelector:
          ...
```

Observe os nomes dos campos:

```text
deployment
nodePlacements
infra
workload
```

Esses são os caminhos utilizados no exemplo da documentação 4.22 consultada.

> **Atenção à versão da API:** existem exemplos de outras versões do OpenShift Virtualization que utilizam estruturas diferentes no recurso HyperConverged. Antes de reutilizar configurações antigas, confirme o schema disponibilizado pela versão instalada.

Podemos realizar essa verificação com:

```bash
oc explain hyperconverged.spec.deployment \
  --api-version=hco.kubevirt.io/v1
```

```bash
oc explain hyperconverged.spec.deployment.nodePlacements \
  --api-version=hco.kubevirt.io/v1
```

---

### 13. Criando o HyperConverged com placement personalizado

Crie o arquivo:

```text
02-hyperconverged.yaml
```

Conteúdo adaptado ao nosso Management Cluster:

```yaml
apiVersion: hco.kubevirt.io/v1
kind: HyperConverged

metadata:
  name: kubevirt-hyperconverged
  namespace: openshift-cnv

spec:

  deployment:

    nodePlacements:

      infra:

        nodeSelector:
          node-role.kubernetes.io/infra: ""

      workload:

        nodeSelector:
          workload-profile: virtualization
```

Essa configuração separa duas responsabilidades.

#### 13.1. Infra

```yaml
infra:

  nodeSelector:
    node-role.kubernetes.io/infra: ""
```

Direciona os recursos de infraestrutura abrangidos pelo placement do HCO aos servidores identificados com o label de infra.

Em nosso exemplo:

```text
infra-0
infra-1
infra-2
```

#### 13.2. Workload

```yaml
workload:

  nodeSelector:
    workload-profile: virtualization
```

Define como elegíveis para os workloads abrangidos pela configuração os nodes destinados à virtualização.

Em nosso exemplo:

```text
worker-0
worker-1
worker-2
worker-3
worker-4
worker-5
```

#### 13.3. Resultado lógico esperado

```mermaid
flowchart TB

    HC[HyperConverged]

    HC --> INFRA[infra.nodeSelector]

    HC --> WORKLOAD[workload.nodeSelector]

    subgraph I["Servidores de infraestrutura"]

        I0[infra-0]
        I1[infra-1]
        I2[infra-2]

    end

    subgraph W["Servidores de virtualização"]

        W0[worker-0]
        W1[worker-1]
        W2[worker-2]
        W3[worker-3]
        W4[worker-4]
        W5[worker-5]

    end

    INFRA --> I

    WORKLOAD --> W

    I --> C[Componentes de gerenciamento]

    W --> V[Workloads de virtualização]
```

O seletor restringe o conjunto de nodes elegíveis.

A distribuição equilibrada entre os servidores e os racks exige a consideração das demais regras de scheduling e disponibilidade de recursos.

---

### 14. HyperConverged com tolerations

Caso os infra nodes possuam o taint:

```text
node-role.kubernetes.io/infra=reserved:NoSchedule
```

O manifesto poderá incorporar a toleration correspondente.

```yaml
apiVersion: hco.kubevirt.io/v1
kind: HyperConverged

metadata:
  name: kubevirt-hyperconverged
  namespace: openshift-cnv

spec:

  deployment:

    nodePlacements:

      infra:

        nodeSelector:
          node-role.kubernetes.io/infra: ""

        tolerations:
          - key: node-role.kubernetes.io/infra
            operator: Equal
            value: reserved
            effect: NoSchedule

      workload:

        nodeSelector:
          workload-profile: virtualization
```

Essa configuração complementa o placement da `Subscription`.

#### 14.1. Por que precisamos configurar os dois recursos?

Imagine que apenas a Subscription possua a toleration.

```mermaid
flowchart TB

    SUB[Subscription com toleration]

    OP[Operators agendados]

    HCO[HyperConverged sem toleration]

    COMP[Componentes de infraestrutura]

    INFRA[Infra nodes com taint]

    SUB --> OP

    OP -->|Permitido| INFRA

    HCO --> COMP

    COMP -. Agendamento bloqueado .-> INFRA

    style COMP fill:#ffb3b3,color:#000
```

Nesse cenário, os Operators podem ser instalados corretamente, enquanto determinados componentes criados durante a reconciliação do HCO podem enfrentar problemas de scheduling.

A configuração precisa ser consistente nas duas etapas.

---

### 15. Aplicando o HyperConverged e acompanhando a reconciliação

Antes de aplicar o manifesto, podemos solicitar uma validação pelo servidor da API.

```bash
oc apply \
  --dry-run=server \
  -f 02-hyperconverged.yaml
```

Esse é um teste operacional complementar para verificar a aceitação do manifesto pela API disponível.

Ele não garante que existam recursos computacionais, tolerations e condições suficientes para a reconciliação completa.

Após a validação:

```bash
oc apply -f 02-hyperconverged.yaml
```

Resultado esperado:

```text
hyperconverged.hco.kubevirt.io/kubevirt-hyperconverged created
```

#### 15.1. O que acontece internamente?

```mermaid
sequenceDiagram

    participant ADM as Administrador

    participant API as Kubernetes API

    participant WH as HCO Webhook

    participant HCO as HyperConverged Operator

    participant OPS as Operators especializados

    participant SCHED as Scheduler

    participant NODE as Nodes físicos

    ADM->>API: Criar HyperConverged

    API->>WH: Validar configuração

    WH-->>API: Configuração aceita

    API-->>HCO: Novo recurso disponível

    HCO->>API: Criar recursos especializados

    API-->>OPS: Recursos disponíveis para reconciliação

    OPS->>API: Criar Deployments e DaemonSets

    API-->>SCHED: Pods aguardando agendamento

    SCHED->>NODE: Selecionar nodes elegíveis

    NODE-->>API: Informar estado dos componentes

    HCO->>API: Atualizar condições da plataforma
```

Essa representação resume os principais participantes do processo de instalação.

#### 15.2. Recursos especializados

O HCO passa a criar e manter recursos como:

| Recurso | Nome documentado |
|---|---|
| KubeVirt | `kubevirt-kubevirt-hyperconverged` |
| CDI | `cdi-kubevirt-hyperconverged` |
| SSP | `ssp-kubevirt-hyperconverged` |
| NetworkAddonsConfig | `cluster` |

Esses recursos serão observados pelos Operators especializados, que criarão os componentes correspondentes.

---

### 16. Validando a reconciliação do HyperConverged

Essa é uma das verificações mais importantes da instalação.

#### 16.1. Consultar o recurso

```bash
oc get hyperconverged \
  -n openshift-cnv
```

Posteriormente:

```bash
oc describe hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv
```

#### 16.2. Verificar a versão

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '.status.versions'
```

O objetivo é confirmar que a versão reconciliada corresponde à linha 4.22 instalada.

#### 16.3. Verificar as condições

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq -r '
    .status.conditions[]
    | [.type, .status, (.reason // "")]
    | @tsv
  '
```

O conjunto de condições apresentado na documentação para uma implantação bem-sucedida inclui:

```text
ReconcileComplete   True
Available           True
Progressing         False
Degraded            False
Upgradeable         True
```

#### 16.4. Interpretando as condições

| Condição | Estado esperado | Interpretação |
|---|---|---|
| `ReconcileComplete` | `True` | Reconciliação concluída |
| `Available` | `True` | Plataforma disponível |
| `Progressing` | `False` | Nenhuma reconciliação de implantação em andamento |
| `Degraded` | `False` | Nenhuma degradação indicada |
| `Upgradeable` | `True` | Condições permitem atualização conforme o estado informado |

A presença temporária de `Progressing=True` durante a implantação é compatível com uma instalação ainda em andamento.

Quando o progresso deixa de avançar, investigue as demais condições e suas mensagens.

#### 16.5. Consultar mensagens detalhadas

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '
    .status.conditions[]
    | {
        type,
        status,
        reason,
        message,
        lastTransitionTime
      }
  '
```

Essa consulta costuma ser mais útil durante uma investigação do que apenas observar a existência do recurso.

#### 16.6. Particularidade das versões da API

Os exemplos de instalação e placement consultados utilizam:

```yaml
apiVersion: hco.kubevirt.io/v1
```

Entretanto, a página oficial de verificação da Subscription também apresenta consultas ao recurso através da versão `v1beta1`.

Nesta aula, utilizamos o nome do recurso sem fixar a versão nas consultas de status e mantivemos a API `v1` nos manifestos, conforme os exemplos específicos de implantação e placement da documentação 4.22.

---

### 17. Validando os componentes instalados

Um HCO saudável é uma evidência importante, mas precisamos verificar também os componentes reconciliados.

#### 17.1. Consultar os Deployments

```bash
oc get deployments \
  -n openshift-cnv
```

Procure identificar componentes como:

| Deployment ou componente | Responsabilidade |
|---|---|
| HCO | Gerenciamento integrado |
| `hco-webhook` | Validação da configuração |
| `virt-operator` | Gerenciamento do KubeVirt |
| `virt-api` | API de virtualização |
| `virt-controller` | Reconciliação das instâncias |
| `cdi-operator` | Gerenciamento do CDI |
| `cdi-apiserver` | Operações da API do CDI |
| `cdi-uploadproxy` | Upload de imagens |
| `ssp-operator` | Recursos auxiliares |
| `cluster-network-addons-operator` | Componentes adicionais de rede |

A relação exata de componentes poderá variar conforme a configuração e os recursos habilitados.

#### 17.2. Consultar os DaemonSets

```bash
oc get daemonsets \
  -n openshift-cnv
```

Entre os componentes relevantes estará:

```text
virt-handler
```

Para nosso laboratório, esse é um dos principais indicadores de preparação dos workers físicos.

#### 17.3. Consultar o virt-handler

```bash
oc get daemonset virt-handler \
  -n openshift-cnv
```

Exemplo ilustrativo para seis workers elegíveis:

```text
NAME           DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE
virt-handler   6         6         6       6            6
```

O valor real deve corresponder aos nodes elegíveis definidos pela configuração efetivamente reconciliada.

#### 17.4. Interpretando o resultado

| Campo | Significado |
|---|---|
| `DESIRED` | Quantidade de nodes onde o DaemonSet deve executar |
| `CURRENT` | Quantidade atual de Pods correspondentes |
| `READY` | Pods prontos |
| `UP-TO-DATE` | Pods utilizando a configuração atual |
| `AVAILABLE` | Pods considerados disponíveis |

Se tivermos seis servidores planejados, mas o DaemonSet apresentar apenas quatro instâncias desejadas, precisamos investigar o conjunto de nodes elegíveis e os seletores aplicados.

Se apresentar seis instâncias desejadas e somente quatro prontas, a investigação será direcionada ao funcionamento dos Pods nos servidores afetados.

---

### 18. Validando a distribuição física dos componentes

A consulta a seguir será particularmente útil para nosso ambiente:

```bash
oc get pods \
  -n openshift-cnv \
  -o wide
```

Para organizar o resultado:

```bash
oc get pods \
  -n openshift-cnv \
  -o custom-columns='POD:.metadata.name,NODE:.spec.nodeName,PHASE:.status.phase'
```

Exemplo simplificado de distribuição desejada:

```text
POD                           NODE       PHASE
hco-operator-xxxxx            infra-0    Running
virt-operator-xxxxx           infra-1    Running
virt-api-xxxxx                infra-0    Running
virt-api-yyyyy                infra-2    Running
virt-controller-xxxxx         infra-1    Running
virt-controller-yyyyy         infra-2    Running
cdi-apiserver-xxxxx           infra-1    Running
cdi-uploadproxy-xxxxx         infra-2    Running
virt-handler-aaaaa            worker-0   Running
virt-handler-bbbbb            worker-1   Running
virt-handler-ccccc            worker-2   Running
virt-handler-ddddd            worker-3   Running
virt-handler-eeeee            worker-4   Running
virt-handler-fffff            worker-5   Running
```

O exemplo apresenta uma possível distribuição. Os nomes e as quantidades de réplicas não constituem valores fixos exigidos pela documentação.

#### 18.1. Consultar somente os virt-handlers

```bash
oc get pods \
  -n openshift-cnv \
  -o json | jq -r '
    .items[]
    | select(.metadata.name | startswith("virt-handler-"))
    | [
        .metadata.name,
        .spec.nodeName,
        .status.phase
      ]
    | @tsv
  '
```

#### 18.2. Comparar com o inventário de virtualização

```bash
oc get nodes \
  -l workload-profile=virtualization \
  -L topology.kubernetes.io/zone
```

Verifique se os servidores físicos desejados possuem os componentes locais necessários.

#### 18.3. O que não devemos esperar nesse momento?

Antes de criar uma máquina virtual, a ausência dos respectivos Pods `virt-launcher` é esperada.

```mermaid
flowchart LR

    A[Plataforma instalada]

    B[virt-handler operacional]

    C[Nenhuma VM iniciada]

    D[Nenhum virt-launcher de VM]

    A --> B --> C --> D
```

O `virt-handler` é um componente associado ao Node.

O `virt-launcher` é criado no contexto de execução das instâncias de máquinas virtuais.

---

### 19. Validando os recursos especializados do HCO

#### 19.1. KubeVirt

```bash
oc get kubevirt \
  -n openshift-cnv
```

```bash
oc get kubevirt kubevirt-kubevirt-hyperconverged \
  -n openshift-cnv \
  -o yaml
```

Esse recurso representa a configuração observada pelo `virt-operator`.

#### 19.2. CDI

```bash
oc get cdi
```

Para consultar a configuração:

```bash
oc get cdi cdi-kubevirt-hyperconverged \
  -o yaml
```

O CDI será especialmente importante nas aulas de armazenamento e provisionamento dos discos das VMs.

#### 19.3. SSP

```bash
oc get ssp \
  -n openshift-cnv
```

O SSP administra os recursos auxiliares estudados na aula anterior.

#### 19.4. NetworkAddonsConfig

```bash
oc get networkaddonsconfig
```

```bash
oc get networkaddonsconfig cluster \
  -o yaml
```

Esse recurso está relacionado às funcionalidades adicionais de rede da plataforma.

#### 19.5. CRDs disponibilizadas

```bash
oc api-resources \
  --api-group=kubevirt.io
```

```bash
oc api-resources \
  --api-group=cdi.kubevirt.io
```

```bash
oc api-resources \
  --api-group=hco.kubevirt.io
```

Devemos conseguir identificar os recursos necessários para as próximas aulas, incluindo:

```text
virtualmachines
virtualmachineinstances
datavolumes
hyperconvergeds
```

---

### 20. Validação inicial da camada de armazenamento

Ainda não criaremos uma VM completa nesta aula.

Entretanto, precisamos confirmar que a infraestrutura de armazenamento não possui uma pendência que impedirá imediatamente o provisionamento dos discos.

#### 20.1. Consultar StorageClasses

```bash
oc get storageclass
```

#### 20.2. Identificar a classe padrão do OpenShift

```bash
oc get sc -o json | jq -r '
  .items[]
  | select(
      .metadata.annotations[
        "storageclass.kubernetes.io/is-default-class"
      ] == "true"
    )
  | .metadata.name
'
```

#### 20.3. Identificar a classe padrão de virtualização

```bash
oc get sc -o json | jq -r '
  .items[]
  | select(
      .metadata.annotations[
        "storageclass.kubevirt.io/is-default-virt-class"
      ] == "true"
    )
  | .metadata.name
'
```

A documentação do OpenShift Virtualization 4.22 estabelece a necessidade de uma StorageClass padrão aplicável à plataforma.

Quando ambas existem, a classe `virt-default` possui precedência para criação dos discos das VMs que utilizam a seleção padrão.

#### 20.4. Verificar os DataVolumes existentes

```bash
oc get dv -A
```

Verifique se existem operações de importação já iniciadas ou pendentes.

Dependendo das configurações do ambiente e da disponibilização de Boot Sources, poderão existir recursos adicionais mesmo antes da criação manual da primeira VM.

Uma ausência de configuração padrão de armazenamento pode impedir o avanço das importações relacionadas às fontes de inicialização.

Esse assunto será aprofundado nas Aulas 04 e 05.

---

### 21. Troubleshooting dos problemas mais comuns de instalação

#### 21.1. Cenário 1 — Subscription criada, mas CSV não aparece

**Sintomas:**

```text
Subscription: existe
InstallPlan: ausente
CSV: ausente
```

Investigue:

```bash
oc describe subscription hco-operatorhub \
  -n openshift-cnv
```

```bash
oc get operatorgroup \
  -n openshift-cnv
```

```bash
oc get catalogsource \
  -n openshift-marketplace
```

```bash
oc get events \
  -n openshift-cnv \
  --sort-by='.lastTimestamp'
```

Pontos prioritários:

- Disponibilidade do catálogo `redhat-operators`.
- Nome do pacote.
- Canal selecionado.
- Namespace.
- OperatorGroup.
- Resolução das dependências do OLM.

Nesse momento, ainda estamos investigando a camada de instalação dos Operators.

---

#### 21.2. Cenário 2 — CSV permanece em Installing

**Sintomas:**

```text
CSV: Installing
Operator Pods: Pending
```

Consulte:

```bash
oc get pods \
  -n openshift-cnv \
  -o wide
```

Identifique o Pod pendente:

```bash
oc describe pod <POD_DO_OPERATOR> \
  -n openshift-cnv
```

Se o evento apresentar problemas de scheduling, revise:

```bash
oc get subscription hco-operatorhub \
  -n openshift-cnv \
  -o json | jq '.spec.config'
```

```bash
oc get nodes \
  -l node-role.kubernetes.io/infra
```

Possíveis causas:

- Nenhum Node corresponde ao seletor.
- Taints incompatíveis.
- Recursos insuficientes.
- Problemas de obtenção de imagens.
- Restrição de agendamento.

---

#### 21.3. Cenário 3 — CSV Succeeded, mas o OpenShift Virtualization não está disponível

**Sintomas:**

```text
CSV: Succeeded
HyperConverged: ausente
virt-api: ausente
virt-controller: ausente
```

Consulte:

```bash
oc get hyperconverged \
  -n openshift-cnv
```

Se ainda não existir um recurso HyperConverged, a segunda etapa de implantação permanece pendente.

Aplique o manifesto planejado após confirmar a situação:

```bash
oc apply -f 02-hyperconverged.yaml
```

Esse é um exemplo de problema que pode ser imediatamente identificado quando compreendemos a separação entre OLM e HCO.

---

#### 21.4. Cenário 4 — HyperConverged permanece em Progressing

Consulte as condições detalhadas:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '
    .status.conditions[]
    | {
        type,
        status,
        reason,
        message
      }
  '
```

Consulte os componentes:

```bash
oc get deployments,daemonsets,pods \
  -n openshift-cnv
```

Investigue qual parte da reconciliação ainda não foi concluída.

```mermaid
flowchart TD

    HCO[HyperConverged Progressing]

    HCO --> K[KubeVirt]
    HCO --> C[CDI]
    HCO --> S[SSP]
    HCO --> N[Network Addons]

    K --> VK[Verificar virt-operator e componentes]

    C --> VC[Verificar componentes CDI]

    S --> VS[Verificar SSP]

    N --> VN[Verificar componentes de rede]
```

O objetivo é identificar o recurso especializado que está impedindo a conclusão da implantação.

---

#### 21.5. Cenário 5 — virt-handler ausente em determinados workers

Exemplo:

```text
Workers planejados: 6

virt-handler:
DESIRED: 4
CURRENT: 4
READY:   4
```

Comece verificando:

```bash
oc get nodes \
  -l workload-profile=virtualization
```

Consulte a configuração do HCO:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '.spec.deployment.nodePlacements'
```

Consulte os seletores e tolerations efetivamente reconciliados no DaemonSet:

```bash
oc get daemonset virt-handler \
  -n openshift-cnv \
  -o json | jq '{
    nodeSelector: .spec.template.spec.nodeSelector,
    affinity: .spec.template.spec.affinity,
    tolerations: .spec.template.spec.tolerations
  }'
```

Compare a configuração aplicada com os labels e taints dos servidores físicos.

Se o DaemonSet apresentar:

```text
DESIRED: 6
CURRENT: 6
READY:   4
```

A investigação deverá concentrar-se nos dois Pods que não atingiram a condição de prontidão.

---

#### 21.6. Cenário 6 — Componentes executando no grupo de servidores errado

Considere que os Operators estejam sendo executados nos workers de virtualização, embora o HCO possua o seguinte seletor:

```yaml
infra:
  nodeSelector:
    node-role.kubernetes.io/infra: ""
```

Nesse caso, precisamos verificar se o recurso responsável pelo placement dos Pods instalados pelo OLM também foi configurado.

```bash
oc get subscription hco-operatorhub \
  -n openshift-cnv \
  -o yaml
```

A causa pode estar na ausência de:

```yaml
spec:
  config:
    nodeSelector:
      node-role.kubernetes.io/infra: ""
```

Essa separação entre placement de `Subscription` e de `HyperConverged` é uma das principais particularidades da administração dessa plataforma.

---

### 22. Consultando os logs dos Operators

Quando as condições e eventos não forem suficientes, avance para os logs do componente responsável.

#### 22.1. Identificar os Pods

```bash
oc get pods \
  -n openshift-cnv
```

#### 22.2. Consultar os logs do HCO

Após identificar o nome do Pod:

```bash
oc logs <POD_HCO> \
  -n openshift-cnv \
  --all-containers=true \
  --since=30m
```

#### 22.3. Consultar o virt-operator

```bash
oc logs deployment/virt-operator \
  -n openshift-cnv \
  --all-containers=true \
  --since=30m
```

#### 22.4. Consultar o CDI Operator

```bash
oc logs deployment/cdi-operator \
  -n openshift-cnv \
  --all-containers=true \
  --since=30m
```

#### 22.5. Consultar um virt-handler específico

```bash
oc logs <POD_VIRT_HANDLER> \
  -n openshift-cnv \
  --all-containers=true \
  --since=30m
```

Esses comandos representam consultas administrativas construídas sobre os componentes documentados.

Confirme os nomes reais dos recursos presentes no cluster antes da execução.

#### 22.6. Ordem recomendada de investigação

| Problema | Primeira fonte de evidência |
|---|---|
| Operator não instalado | Subscription, InstallPlan e CSV |
| Erro na criação do HyperConverged | Mensagem da API e webhook |
| Plataforma não estabiliza | Condições do HyperConverged |
| KubeVirt não operacional | KubeVirt CR e virt-operator |
| Componente de um Node indisponível | DaemonSet, Pod e virt-handler |
| Problema de armazenamento | CDI, DataVolume e PVC |
| Componente de rede indisponível | NetworkAddonsConfig e Operator correspondente |

---

### 23. Instalação preparada para GitOps

Como utilizaremos futuramente mecanismos de automação e gerenciamento de múltiplos clusters, vale considerar desde agora como organizar a implantação declarativa.

Uma possível estrutura seria:

```text
management-cluster/
│
├── infrastructure/
│   ├── networking/
│   └── storage/
│
├── openshift-virtualization/
│   │
│   ├── operator/
│   │   ├── namespace.yaml
│   │   ├── operatorgroup.yaml
│   │   └── subscription.yaml
│   │
│   └── configuration/
│       └── hyperconverged.yaml
│
└── hosted-control-planes/
    ├── operators/
    ├── configuration/
    └── clusters/
```

Essa organização é uma proposta para o nosso projeto.

#### 23.1. Dependências de implantação

```mermaid
flowchart TD

    A[Infraestrutura disponível]

    B[Labels e taints planejados]

    C[Namespace e OperatorGroup]

    D[Subscription]

    E[CSV Succeeded e CRDs disponíveis]

    F[HyperConverged]

    G[Reconciliação da plataforma]

    H[Validação dos componentes]

    I[Homologação com VMs]

    J[Preparação para HyperShift]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I --> J
```

No Argo CD, nossa implementação futura deverá respeitar essa sequência de dependências.

A aplicação indiscriminada de todos os manifestos no mesmo momento poderá ocasionar tentativas de criação do `HyperConverged` antes da disponibilização de sua API.

#### 23.2. Quais recursos administrar diretamente?

| Recurso | Estratégia recomendada para o projeto |
|---|---|
| Namespace | GitOps |
| OperatorGroup | GitOps |
| Subscription | GitOps |
| HyperConverged | GitOps |
| Políticas de rede | GitOps |
| StorageClasses | GitOps conforme solução utilizada |
| KubeVirt CR gerado pelo HCO | Reconciliado pelo HCO |
| CDI CR gerado pelo HCO | Reconciliado pelo HCO |
| Deployments internos de virtualização | Reconciliados pelos Operators |
| DaemonSets internos | Reconciliados pelos Operators |
| Pods virt-launcher | Gerenciados pelo KubeVirt |

A definição central da configuração deve respeitar a hierarquia de reconciliação da plataforma.

Isso evitará que o GitOps e os Operators especializados tentem administrar simultaneamente os mesmos campos de recursos gerados.

---

### 24. Checklist de aceite da instalação

Ao finalizar o procedimento, utilize a seguinte lista de validação.

#### 24.1. Instalação dos Operators

- [ ] OpenShift Container Platform 4.22 confirmado.
- [ ] Namespace `openshift-cnv` existente.
- [ ] Namespace configurado para monitoramento.
- [ ] OperatorGroup configurado.
- [ ] Subscription existente.
- [ ] Catálogo `redhat-operators` confirmado.
- [ ] Canal `stable` configurado.
- [ ] Estratégia de aprovação revisada.
- [ ] InstallPlan processado.
- [ ] CSV em `Succeeded`.

#### 24.2. Configuração do HyperConverged

- [ ] Recurso `kubevirt-hyperconverged` criado.
- [ ] API correspondente à versão instalada validada.
- [ ] `ReconcileComplete=True`.
- [ ] `Available=True`.
- [ ] `Progressing=False`.
- [ ] `Degraded=False`.
- [ ] Condição `Upgradeable` verificada.
- [ ] Versão reconciliada confirmada.

#### 24.3. Placement

- [ ] Infra nodes identificados.
- [ ] Workers de virtualização identificados.
- [ ] Labels corretos.
- [ ] Taints conhecidos.
- [ ] Tolerations necessárias configuradas.
- [ ] Placement da Subscription revisado.
- [ ] Placement de infraestrutura do HCO revisado.
- [ ] Placement de workloads do HCO revisado.
- [ ] Distribuição real dos Pods conferida.

#### 24.4. Componentes da plataforma

- [ ] HCO operacional.
- [ ] `virt-operator` operacional.
- [ ] `virt-api` operacional.
- [ ] `virt-controller` operacional.
- [ ] `virt-handler` operacional nos nodes elegíveis.
- [ ] CDI operacional.
- [ ] SSP operacional.
- [ ] Componentes adicionais de rede verificados.
- [ ] APIs de VirtualMachine e VirtualMachineInstance disponíveis.
- [ ] API de DataVolume disponível.
- [ ] Ausência de erros persistentes de reconciliação.

#### 24.5. Preparação para as primeiras VMs

- [ ] StorageClass padrão disponível.
- [ ] Capacidade de CPU e memória revisada.
- [ ] Rede principal operacional.
- [ ] Workers físicos disponíveis.
- [ ] Monitoramento operacional.
- [ ] Infraestrutura preparada para testes de provisionamento.

---

### 25. O que efetivamente concluímos nesta etapa?

Ao concluir a instalação descrita nesta aula, teremos a seguinte arquitetura:

```mermaid
flowchart TB

    subgraph MANAGEMENT["Management Cluster — OCP 4.22"]

        subgraph INFRA["Infra nodes"]

            HCO[HyperConverged Operator]

            OP[Operators especializados]

            API[virt-api]

            CTRL[virt-controller]

            CDI[CDI]

            HCO --> OP

            OP --> API
            OP --> CTRL
            OP --> CDI

        end

        subgraph WORKERS["Workers de virtualização"]

            W0[worker-0<br/>virt-handler]
            W1[worker-1<br/>virt-handler]
            W2[worker-2<br/>virt-handler]
            W3[worker-3<br/>virt-handler]
            W4[worker-4<br/>virt-handler]
            W5[worker-5<br/>virt-handler]

        end

        INFRA --> WORKERS

        STORAGE[Storage CSI]

        NET[OVN-Kubernetes e Multus]

        WORKERS --> STORAGE
        WORKERS --> NET

    end

    FUTURE[Próxima etapa<br/>Criação e execução das VMs]

    WORKERS -. Preparados para validação .-> FUTURE

    style INFRA fill:#fff3cd
    style WORKERS fill:#d8f3dc
    style FUTURE fill:#dbeafe
```

A infraestrutura estará preparada para iniciar os testes funcionais de virtualização, desde que os critérios apresentados tenham sido atendidos.

Ainda precisaremos comprovar:

| Funcionalidade | Situação após esta aula |
|---|---|
| Instalação do Operator | Validável |
| Reconciliação do HCO | Validável |
| Disponibilidade dos componentes | Validável |
| Placement dos componentes administrativos | Validável |
| Criação de uma VM | Próxima aula |
| Execução efetiva de uma VM com KVM | Próxima aula |
| Importação de discos | Aulas 04 e 05 |
| Conectividade das VMs | Aulas 06 e 07 |
| Scheduling e capacidade | Aula 08 |
| Live Migration | Aula 09 |
| Homologação para HCP | Aula 10 |

A instalação bem-sucedida representa a disponibilização da plataforma. Sua homologação operacional dependerá dos testes que realizaremos ao longo das próximas aulas.

---

### 26. Conhecimentos necessários antes de avançar

Ao finalizar esta aula, você deverá conseguir responder às seguintes perguntas:

- Por que a instalação do OpenShift Virtualization possui duas etapas?
- Qual é a diferença entre o CSV do Operator e o recurso HyperConverged?
- Por que o namespace `openshift-cnv` é obrigatório?
- Qual é a finalidade do canal `stable`?
- Por que a Red Hat recomenda aprovação automática?
- Qual é a diferença entre o placement da Subscription e o placement do HCO?
- Como direcionar os componentes administrativos aos infra nodes?
- Como selecionar os workers que executarão as VMs?
- Como verificar se uma toleration está faltando?
- Como identificar uma reconciliação incompleta?
- Quais condições indicam que o HyperConverged está operacional?
- Como confirmar que o `virt-handler` está disponível nos servidores esperados?
- Por que os Pods `virt-launcher` ainda podem estar ausentes?

Na próxima aula, acompanharemos o ciclo de vida completo de uma máquina virtual, desde a criação do recurso `VirtualMachine` até sua execução pelo `virt-launcher`, incluindo a participação dos controllers KubeVirt e os procedimentos administrativos com `oc` e `virtctl`.

[↑ Voltar ao índice da Fase 3](#indice)

---

### Referências oficiais consultadas

**Red Hat OpenShift Virtualization 4.22**

#### Instalação

- [Install the OpenShift Virtualization Operator in the web console](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/install-conditional_virt_installing_virt_operator)
- [Installation of the OpenShift Virtualization Operator by using the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/install-virt_install_operator_cli)
- [Subscribe to the OpenShift Virtualization catalog with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/install-conditional_virt_subscribing_cli)
- [Deploy the OpenShift Virtualization Operator with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/install-conditional_virt_deploying_operator_cli)

#### Node placement

- [Subscription object node placement rule examples](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_subscription_object_node_placement_rules)
- [HyperConverged object node placement rule example](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_hyperconverged_object_node_placement_rules)
- [Apply node placement rules](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_applying_node_placement_rules)

#### Arquitetura e componentes

- [OpenShift Virtualization architecture](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_platform_architecture)
- [HyperConverged Operator — HCO](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_hco_operator)
- [OpenShift Virtualization Operator — virt-operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_virt_operator)
- [Containerized Data Importer Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_cdi_operator)
- [Cluster Network Addons Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-shared_virt_about_cluster_network_addons_operator)
- [Scheduling, Scale, and Performance Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_ssp_operator)

#### Armazenamento e requisitos

- [Storage requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_storage_requirements)
- [Configure the default and virt-default storage classes](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_configuring_default_and_virt_default_storage_class)
- [Cluster CPU requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cpu_requirements)
- [Live migration requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_live_migration_requirements)

**Red Hat OpenShift Container Platform 4.22**

- [Install from the software catalog by using the CLI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/extend-olm_installing_from_software_catalog_using_cli_admin)
- [High availability requirements for OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_ha_prepare_to_install_on_bare_metal)
- [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)

---

<a name="aula-03"></a>

## Aula 03 — Ciclo de vida e administração de máquinas virtuais

[↑ Voltar ao índice](#indice)

**Fase 3 — OpenShift Virtualization**  
**Versão de referência — OpenShift Virtualization 4.22 / OpenShift Container Platform 4.22**

---

## 1. Objetivo da aula

Na aula anterior, instalamos o OpenShift Virtualization e estudamos a configuração inicial do HyperConverged Operator (HCO).

Agora precisamos compreender o que acontece quando uma máquina virtual é criada, iniciada, interrompida ou reiniciada dentro do OpenShift.

Esse conhecimento será particularmente importante quando começarmos a trabalhar com Hosted Control Planes, pois os workers dos nossos Hosted Clusters serão máquinas virtuais executadas no Management Cluster.

Ao final desta aula, você deverá ser capaz de:

- Diferenciar `VirtualMachine` de `VirtualMachineInstance`.
- Compreender como uma VM é executada dentro de um Pod.
- Identificar os componentes responsáveis pelo ciclo de vida de uma VM.
- Administrar máquinas virtuais utilizando `oc` e `virtctl`.
- Compreender as estratégias de execução.
- Identificar em qual etapa do provisionamento uma VM apresenta problemas.
- Relacionar os recursos de virtualização aos futuros workers dos Hosted Clusters.

Não aprofundaremos ainda as configurações de storage, networking, scheduling e Live Migration. Esses assuntos serão tratados nas próximas aulas.

---

## 2. Mudança de paradigma em relação ao VMware

Como você já possui experiência com OpenShift instalado sobre VMware vSphere, vale começar estabelecendo algumas correspondências conceituais.

| VMware vSphere | OpenShift Virtualization |
|---|---|
| vCenter | API do OpenShift e componentes de gerenciamento do KubeVirt |
| ESXi Host | Node físico do OpenShift habilitado para virtualização |
| Configuração da VM | `VirtualMachine` |
| Instância da VM ligada | `VirtualMachineInstance` |
| Processo de execução da VM | QEMU/KVM no contexto do `virt-launcher` |
| Datastore | Infraestrutura de armazenamento disponibilizada por StorageClasses |
| Disco virtual | Volume associado à VM, frequentemente provisionado por PVC |
| VM Hardware Configuration | `spec.template.spec.domain` |
| Power On / Power Off | `virtctl start` / `virtctl stop` |
| VM Console | `virtctl console` ou console gráfico |
| vMotion | Live Migration |

Essas correspondências são didáticas. Os mecanismos internos e as garantias operacionais são diferentes entre as plataformas.

A principal mudança é que, no OpenShift Virtualization, a administração de máquinas virtuais segue o modelo declarativo do Kubernetes.

Você possui:

- Recursos que representam a configuração desejada.
- Controllers que reconciliam essa configuração.
- Recursos que representam a execução atual.
- Pods responsáveis por hospedar a execução das VMs.
- Eventos, condições e métricas que permitem acompanhar o processo.

Isso significa que boa parte da experiência que você já possui com troubleshooting de Kubernetes será aproveitada diretamente na administração da virtualização.

---

## 3. Os três principais recursos do ciclo de vida

Para administrar OpenShift Virtualization, é fundamental compreender a relação entre três elementos.

| Recurso | Abreviação | Responsabilidade |
|---|---|---|
| VirtualMachine | VM | Armazenar a configuração e controlar o estado desejado da máquina virtual |
| VirtualMachineInstance | VMI | Representar uma instância de execução da máquina virtual |
| virt-launcher | Pod | Hospedar o ambiente de execução da máquina virtual |

A relação pode ser representada da seguinte maneira.

```mermaid
flowchart TD
    VM["VirtualMachine<br/>Configuração e estado desejado"]
    VMI["VirtualMachineInstance<br/>Instância de execução"]
    POD["Pod virt-launcher<br/>Ambiente de execução"]
    LIBVIRT["libvirt"]
    QEMU["QEMU"]
    KVM["KVM / Kernel Linux"]
    HW["Servidor físico Bare Metal"]

    VM --> VMI
    VMI --> POD
    POD --> LIBVIRT
    LIBVIRT --> QEMU
    QEMU --> KVM
    KVM --> HW
```

Essa hierarquia será uma das principais referências durante o troubleshooting.

Quando uma máquina virtual apresentar problemas, precisamos identificar se a falha está:

1. Na configuração da VM.
2. Na criação ou execução da VMI.
3. No agendamento ou inicialização do `virt-launcher`.
4. No ambiente de virtualização do servidor físico.
5. No sistema operacional executado dentro da VM.

---

## 4. VirtualMachine — VM

A `VirtualMachine` é o recurso que representa a definição persistente de uma máquina virtual no OpenShift.

Ela pertence ao seguinte API Group.

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
```

Nesse recurso são definidas características como:

- Nome e namespace.
- Estratégia de execução.
- CPU e memória.
- Discos e volumes.
- Interfaces de rede.
- Configurações de hardware virtual.
- Preferências de sistema operacional.
- Restrições de scheduling.

Uma VM pode existir mesmo estando desligada.

Essa característica é fundamental para compreender a diferença entre VM e VMI.

### 4.1. Estrutura de uma VirtualMachine

Considere o seguinte exemplo baseado no procedimento oficial de criação de uma VM RHEL 9 utilizando um ContainerDisk.

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm-rhel-9
  namespace: virt-lab
spec:
  instancetype:
    name: u1.small

  preference:
    name: rhel.9

  runStrategy: Always

  template:
    spec:
      domain:
        devices: {}
        resources: {}

      terminationGracePeriodSeconds: 180

      volumes:
        - name: vm-rhel-9-containerdisk-0
          containerDisk:
            image: registry.redhat.io/rhel9/rhel-guest-image:9.5
```

O exemplo foi adaptado para o namespace do nosso laboratório.

### 4.2. Entendendo os principais campos

#### `metadata.name`

```yaml
metadata:
  name: vm-rhel-9
```

Identifica a máquina virtual dentro do namespace.

#### `spec.instancetype`

```yaml
instancetype:
  name: u1.small
```

Define um perfil de dimensionamento da máquina virtual.

Os InstanceTypes permitem padronizar características de hardware virtual, evitando que seja necessário declarar individualmente todos os recursos em cada VM.

Podemos consultar os perfis disponíveis no cluster.

```bash
oc get virtualmachineclusterinstancetypes
```

Para consultar um perfil específico:

```bash
oc get virtualmachineclusterinstancetype u1.small -o yaml
```

Isso permite verificar quais recursos estão associados ao perfil antes de utilizá-lo.

#### `spec.preference`

```yaml
preference:
  name: rhel.9
```

Define preferências relacionadas ao sistema operacional convidado.

O OpenShift Virtualization disponibiliza preferências comuns para diferentes sistemas operacionais.

Para consultá-las:

```bash
oc get virtualmachineclusterpreferences
```

Para examinar a preferência utilizada no exemplo:

```bash
oc get virtualmachineclusterpreference rhel.9 -o yaml
```

Neste momento, é suficiente entender a separação entre os dois recursos.

| Recurso | Finalidade |
|---|---|
| InstanceType | Dimensionamento dos recursos da VM |
| Preference | Preferências de configuração do sistema operacional convidado |

Não precisamos estudar agora a criação de perfis personalizados para cada família de sistema operacional.

#### `spec.runStrategy`

```yaml
runStrategy: Always
```

Determina como o OpenShift Virtualization deve administrar o estado de execução da VM.

Estudaremos esse campo em detalhes na seção 8.

#### `spec.template`

```yaml
template:
  spec:
```

Contém a configuração utilizada para criar a instância de execução da máquina virtual.

Compare com a estrutura de um Deployment que você já conhece.

| Deployment | VirtualMachine |
|---|---|
| `spec.template` | `spec.template` |
| Template utilizado para criar Pods | Template utilizado para criar VMIs |
| Pod | VirtualMachineInstance |

A analogia ajuda a compreender o processo de reconciliação, embora os controllers e o ciclo de vida sejam diferentes.

#### `spec.template.spec.domain`

```yaml
domain:
  devices: {}
  resources: {}
```

Representa configurações do domínio de virtualização, incluindo recursos computacionais e dispositivos virtuais.

Neste exemplo, parte dessas configurações será determinada pelo InstanceType e pela Preference.

#### `spec.template.spec.volumes`

```yaml
volumes:
  - name: vm-rhel-9-containerdisk-0
    containerDisk:
      image: registry.redhat.io/rhel9/rhel-guest-image:9.5
```

Determina a origem do disco utilizado pela máquina virtual.

O procedimento oficial utiliza uma imagem de disco disponibilizada em um registry de containers.

> **Importante para o laboratório:** utilizaremos esse método para estudar o ciclo de vida da VM sem introduzir ainda toda a complexidade do provisionamento de discos persistentes. Esse exemplo não representa o modelo de armazenamento que adotaremos para os workers dos Hosted Clusters.

---

## 5. VirtualMachineInstance — VMI

A `VirtualMachineInstance` representa uma instância de execução de uma máquina virtual.

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachineInstance
```

Enquanto a VM representa a configuração armazenada, a VMI representa a instância que está sendo inicializada ou executada.

Uma mesma VM pode possuir diferentes VMIs ao longo de sua existência.

### 5.1. Relação entre VM e VMI

Considere uma máquina virtual chamada `vm-app-01`.

Quando ela está desligada, temos a seguinte situação.

```mermaid
flowchart TD
    VM["VirtualMachine<br/>vm-app-01<br/>Stopped"]

    VM -.-> VMI["VMI inexistente"]
    VMI -.-> POD["virt-launcher inexistente"]

    style VM fill:#dbeafe,stroke:#2563eb,color:#000
    style VMI fill:#eeeeee,stroke:#999999,color:#555
    style POD fill:#eeeeee,stroke:#999999,color:#555
```

Quando solicitamos sua inicialização, uma VMI é criada e o ambiente de execução é provisionado.

```mermaid
flowchart TD
    VM["VirtualMachine<br/>vm-app-01"]
    VMI["VirtualMachineInstance<br/>vm-app-01"]
    POD["Pod<br/>virt-launcher-vm-app-01-xxxxx"]

    VM --> VMI
    VMI --> POD

    style VM fill:#dbeafe,stroke:#2563eb,color:#000
    style VMI fill:#dcfce7,stroke:#16a34a,color:#000
    style POD fill:#dcfce7,stroke:#16a34a,color:#000
```

Quando a máquina virtual é desligada e permanece nesse estado, a configuração da VM continua existindo, enquanto a instância de execução e seu Pod são encerrados.

### 5.2. Comparação entre VM e VMI

| Característica | VirtualMachine | VirtualMachineInstance |
|---|---|---|
| Representa a configuração da VM | Sim | Representa a configuração da instância |
| Pode existir com a VM desligada | Sim | Normalmente não |
| Possui estratégia de execução | Sim | Não controla a estratégia da VM |
| Representa uma execução específica | Não | Sim |
| Permite identificar o servidor de execução | Indiretamente | Sim |
| Possui informações da execução atual | Resumidas | Detalhadas |
| É normalmente administrada pelo usuário | Sim | Normalmente pelos controllers |

### 5.3. Consultando as VMIs

Para listar todas as instâncias existentes no cluster:

```bash
oc get vmi -A
```

Para consultar um namespace específico:

```bash
oc get vmi -n virt-lab
```

Para visualizar informações adicionais:

```bash
oc get vmi -n virt-lab -o wide
```

Exemplo ilustrativo de saída:

```text
NAME        AGE   PHASE     IP            NODENAME   READY
vm-rhel-9   12m   Running   10.128.4.25   worker-2   True
```

Essa consulta responde rapidamente a perguntas importantes.

- A instância foi criada?
- Está em execução?
- Em qual servidor físico foi agendada?
- Possui endereço IP?
- Está pronta segundo as condições de virtualização?

Para uma análise mais detalhada:

```bash
oc describe vmi vm-rhel-9 -n virt-lab
```

Ou:

```bash
oc get vmi vm-rhel-9 -n virt-lab -o yaml
```

Os campos que normalmente merecem atenção são:

```yaml
metadata:
  uid:
  ownerReferences:

spec:
  domain:
  networks:
  volumes:

status:
  phase:
  nodeName:
  interfaces:
  conditions:
```

### 5.4. Uma VMI pode existir sem uma VM?

Sim.

A documentação do OpenShift Virtualization 4.22 permite a criação de VMIs independentes, chamadas de **Standalone VMIs**.

Nesse cenário, a VMI é criada diretamente, sem uma `VirtualMachine` controlando seu ciclo de vida.

```mermaid
flowchart LR
    subgraph A["Modelo administrado"]
        VM1["VirtualMachine"] --> VMI1["VMI"]
        VMI1 --> POD1["virt-launcher"]
    end

    subgraph B["Modelo independente"]
        VMI2["Standalone VMI"] --> POD2["virt-launcher"]
    end
```

Esse recurso pode ser utilizado por automações ou ambientes específicos.

Para nossa arquitetura, concentraremos os estudos no modelo administrado por `VirtualMachine`.

> **Atenção:** antes de remover uma VMI manualmente, verifique quem é responsável pelo seu gerenciamento. Uma VMI administrada por uma VM pode ser recriada conforme a estratégia de execução configurada.

---

## 6. virt-launcher — Onde a máquina virtual realmente executa

O `virt-launcher` é um dos componentes mais importantes para compreender a arquitetura do OpenShift Virtualization.

Quando uma VMI é criada, o `virt-controller` cria um Pod correspondente.

Esse Pod hospeda o ambiente responsável pela execução da máquina virtual.

### 6.1. Arquitetura de execução

```mermaid
flowchart TB
    subgraph NODE["Servidor físico — worker-2"]
        subgraph RHCOS["Red Hat Enterprise Linux CoreOS"]
            KERNEL["Kernel Linux"]
            KVM["KVM"]

            subgraph POD["Pod virt-launcher-vm-rhel-9-xxxxx"]
                LIBVIRT["libvirt"]
                QEMU["QEMU"]

                subgraph GUEST["Máquina virtual"]
                    OS["RHEL 9"]
                    APP["Aplicações"]
                end
            end

            HANDLER["virt-handler"]
        end

        CPU["CPU física com virtualização"]
        RAM["Memória física"]
    end

    HANDLER --> LIBVIRT
    LIBVIRT --> QEMU
    QEMU --> OS
    OS --> APP
    QEMU --> KVM
    KVM --> KERNEL
    KERNEL --> CPU
    KERNEL --> RAM
```

O Pod permite integrar o ambiente de execução da VM aos mecanismos de administração do Kubernetes.

A máquina virtual possui seu próprio sistema operacional convidado, enquanto o ambiente de execução utiliza os recursos de virtualização do servidor físico.

### 6.2. Responsabilidade dos componentes

| Componente | Responsabilidade |
|---|---|
| `virt-launcher` | Hospedar o ambiente de execução da VM |
| libvirt | Administrar o domínio de virtualização |
| QEMU | Executar a máquina virtual e fornecer dispositivos virtuais |
| KVM | Disponibilizar os mecanismos de virtualização do kernel Linux |
| `virt-handler` | Coordenar as operações da VM no node físico |

### 6.3. Localizando os Pods virt-launcher

Para localizar todas as VMs em execução no cluster:

```bash
oc get pods -A -l kubevirt.io=virt-launcher -o wide
```

Exemplo ilustrativo:

```text
NAMESPACE   NAME                             READY   STATUS    NODE
virt-lab    virt-launcher-vm-rhel-9-r8x7m    1/1     Running   worker-2
projeto-a   virt-launcher-vm-app-01-k2msd    1/1     Running   worker-0
projeto-b   virt-launcher-vm-db-01-j9n7p     1/1     Running   worker-4
```

A quantidade de containers pode variar conforme a configuração da VM.

Para localizar os Pods de uma VM específica no laboratório:

```bash
oc get pods -n virt-lab -o wide
```

Para examinar o Pod:

```bash
oc describe pod virt-launcher-vm-rhel-9-r8x7m \
  -n virt-lab
```

Substitua o nome pelo Pod existente no seu ambiente.

### 6.4. Por que isso é importante para troubleshooting?

Porque uma VM pode deixar de iniciar devido a problemas que você já conhece na administração de OpenShift.

Por exemplo:

- Falta de CPU ou memória disponível.
- Restrições de scheduling.
- Taints sem tolerations correspondentes.
- Problemas de montagem de volumes.
- Falhas ao acessar o registry.
- Problemas na criação das interfaces de rede.
- Indisponibilidade do servidor físico.

Nessas situações, os eventos do Pod `virt-launcher` são uma fonte importante de diagnóstico.

> **Regra operacional:** evite utilizar a exclusão direta do Pod `virt-launcher` como procedimento rotineiro de reinicialização de uma VM. Utilize as operações de gerenciamento da máquina virtual e investigue primeiro quem controla seu ciclo de vida.

---

## 7. Fluxo completo de inicialização de uma máquina virtual

Agora podemos relacionar os componentes estudados na Aula 01 com os recursos apresentados nesta aula.

### 7.1. Componentes envolvidos

| Componente | Local de execução | Função no processo |
|---|---|---|
| `virt-api` | Management Cluster | Disponibilizar as operações da API de virtualização |
| `virt-controller` | Management Cluster | Reconciliar recursos de virtualização e criar os Pods de execução |
| `kube-scheduler` | Control Plane do Management Cluster | Selecionar o node para o Pod |
| `kubelet` | Node físico | Administrar a execução do Pod |
| `virt-handler` | Node físico | Coordenar as operações locais de virtualização |
| `virt-launcher` | Node selecionado | Hospedar a execução da VM |
| QEMU/KVM | Node selecionado | Executar a máquina virtual |

### 7.2. Diagrama de sequência

O diagrama abaixo apresenta o fluxo lógico simplificado, omitindo detalhes internos das APIs e das reconciliações intermediárias.

```mermaid
sequenceDiagram
    participant ADM as Administrador
    participant API as API OpenShift / virt-api
    participant CTRL as virt-controller
    participant SCH as kube-scheduler
    participant KUB as kubelet
    participant VH as virt-handler
    participant VL as virt-launcher
    participant GUEST as Sistema operacional

    ADM->>API: Cria ou inicia a VM
    API->>CTRL: Estado desejado disponível

    CTRL->>API: Cria a VMI
    CTRL->>API: Cria o Pod virt-launcher

    SCH->>API: Seleciona o node físico

    API->>KUB: Pod atribuído ao node
    KUB->>VL: Inicializa o Pod

    VH->>VL: Solicita operações de virtualização
    VL->>GUEST: Inicializa a máquina virtual

    VH->>API: Atualiza informações da VMI
    CTRL->>API: Reconcilia status da VM

    ADM->>API: Consulta VM e VMI
```

### 7.3. Etapa 1 — Criação da VM

O administrador cria uma `VirtualMachine`.

```bash
oc create -f vm-rhel-9.yaml
```

A API recebe e armazena a definição do recurso.

Nesse momento, a existência do objeto VM ainda não garante que o sistema operacional esteja executando.

### 7.4. Etapa 2 — Criação da VMI

O controller avalia a estratégia de execução da VM.

Caso a VM deva estar ligada, uma VMI é criada utilizando a configuração definida no template.

Podemos acompanhar essa etapa com:

```bash
oc get vmi -n virt-lab -w
```

### 7.5. Etapa 3 — Criação do virt-launcher

O `virt-controller` observa a existência da VMI e cria o Pod correspondente.

```bash
oc get pods -n virt-lab -w
```

Nesse momento passam a ser relevantes as dependências de infraestrutura, como CPU, memória, volumes, dispositivos e rede.

### 7.6. Etapa 4 — Scheduling

O scheduler do Management Cluster seleciona um node elegível para executar o Pod.

No nosso laboratório, configuramos na aula anterior os seguintes servidores para workloads de virtualização.

| Node | Zona física | Label |
|---|---|---|
| worker-0 | rack-a | `workload-profile=virtualization` |
| worker-1 | rack-a | `workload-profile=virtualization` |
| worker-2 | rack-b | `workload-profile=virtualization` |
| worker-3 | rack-b | `workload-profile=virtualization` |
| worker-4 | rack-c | `workload-profile=virtualization` |
| worker-5 | rack-c | `workload-profile=virtualization` |

Podemos verificar os candidatos configurados.

```bash
oc get nodes \
  -l workload-profile=virtualization \
  -L topology.kubernetes.io/zone
```

O fato de um node pertencer a esse conjunto não garante que ele tenha capacidade disponível para executar determinada VM.

Estudaremos os critérios de scheduling na Aula 08.

### 7.7. Etapa 5 — Inicialização da VM

Após a criação do ambiente de execução, o `virt-handler` coordena as operações necessárias com o `virt-launcher`.

O domínio de virtualização é inicializado e o sistema operacional convidado inicia seu processo de boot.

### 7.8. Etapa 6 — Atualização do estado

Os componentes atualizam os estados da VMI e da VM.

Podemos acompanhar o resultado utilizando:

```bash
oc get vm -n virt-lab
```

```bash
oc get vmi -n virt-lab -o wide
```

```bash
oc get pods -n virt-lab -o wide
```

É importante compreender que essas três consultas representam perspectivas diferentes sobre a mesma máquina virtual.

---

## 8. RunStrategy — Estratégias de execução

O campo `spec.runStrategy` determina como o OpenShift Virtualization deve administrar o estado operacional de uma VM.

Esse é um dos assuntos mais importantes desta aula, especialmente para entender o comportamento de uma máquina virtual após desligamentos e falhas.

A documentação do OpenShift Virtualization 4.22 apresenta as seguintes estratégias.

| Estratégia | Comportamento |
|---|---|
| `Always` | Mantém uma VMI em execução e recria a instância quando ela é encerrada |
| `RerunOnFailure` | Recria a instância quando a execução anterior termina em falha |
| `Manual` | Permite controlar manualmente o estado da instância |
| `Halted` | Mantém a máquina virtual desligada |

Quando nenhuma estratégia é configurada, a documentação indica `Halted` como padrão.

### 8.1. Always

```yaml
spec:
  runStrategy: Always
```

Indica que a máquina virtual deve permanecer em execução.

Caso a instância seja encerrada, uma nova VMI será criada para recuperar o estado desejado.

```mermaid
flowchart LR
    VM["VM<br/>Always"]
    VMI1["VMI 1<br/>Running"]
    FAIL["Encerramento"]
    VMI2["VMI 2<br/>Running"]

    VM --> VMI1
    VMI1 --> FAIL
    FAIL --> VMI2
    VM -.-> VMI2

    style FAIL fill:#fee2e2,stroke:#dc2626,color:#000
    style VMI2 fill:#dcfce7,stroke:#16a34a,color:#000
```

Considere que um administrador acessou o sistema operacional convidado e executou:

```bash
shutdown -h now
```

Com `Always`, o encerramento da instância não altera, por si só, o estado desejado definido na VM.

Por isso, a máquina poderá voltar a iniciar.

Essa é uma diferença importante para quem está habituado a administrar VMs diretamente pelo sistema operacional convidado.

> **Cuidado:** a recriação de uma VMI depende da disponibilidade de recursos, storage, rede e da capacidade de reconciliação do cluster. `Always` não fornece uma garantia de recuperação instantânea.

### 8.2. RerunOnFailure

```yaml
spec:
  runStrategy: RerunOnFailure
```

Essa estratégia diferencia um encerramento bem-sucedido de uma falha.

| Evento | Comportamento esperado |
|---|---|
| Falha da instância | Uma nova VMI é criada |
| Desligamento bem-sucedido do sistema operacional | A instância permanece desligada |
| Solicitação explícita de inicialização | A VM pode ser iniciada novamente |

É útil para situações em que se deseja recuperação após falhas sem impedir desligamentos intencionais do sistema operacional.

A documentação também alerta que configurar `RerunOnFailure` representa uma solicitação explícita de inicialização.

### 8.3. Manual

```yaml
spec:
  runStrategy: Manual
```

O administrador controla o estado da VM utilizando operações explícitas.

```bash
virtctl start vm-rhel-9 -n virt-lab
```

```bash
virtctl stop vm-rhel-9 -n virt-lab
```

```bash
virtctl restart vm-rhel-9 -n virt-lab
```

A VM não é reiniciada automaticamente após o encerramento da instância.

Essa será a estratégia mais interessante para nossos primeiros exercícios de laboratório, porque permite observar individualmente cada transição.

### 8.4. Halted

```yaml
spec:
  runStrategy: Halted
```

Determina que a VM deve permanecer desligada.

O recurso `VirtualMachine` continua existindo, mas não existe uma instância de execução ativa.

### 8.5. Como o virtctl altera a estratégia de execução

Esse comportamento merece atenção especial.

Os comandos `virtctl start`, `virtctl stop` e `virtctl restart` podem alterar o valor de `runStrategy`.

A tabela abaixo reproduz o comportamento documentado para a versão 4.22.

| Estratégia inicial | `virtctl start` | `virtctl stop` | `virtctl restart` |
|---|---|---|---|
| `Always` | — | `Halted` | `Always` |
| `RerunOnFailure` | `RerunOnFailure` | `RerunOnFailure` | `RerunOnFailure` |
| `Manual` | `Manual` | `Manual` | `Manual` |
| `Halted` | `Always` | — | — |

O traço representa as operações sem transição indicada na tabela oficial.

Observe especialmente esta sequência.

```mermaid
flowchart LR
    A["runStrategy: Always<br/>VM ligada"]
    B["runStrategy: Halted<br/>VM desligada"]

    A -->|"virtctl stop"| B
    B -->|"virtctl start"| A
```

Isso explica por que uma VM configurada originalmente com `Always` pode permanecer desligada após uma operação administrativa de `virtctl stop`.

O comando modifica o estado desejado da VM.

### 8.6. Impacto em ambientes GitOps

Considere uma VM administrada pelo Argo CD cujo manifesto armazenado no Git contém:

```yaml
spec:
  runStrategy: Always
```

Um administrador executa:

```bash
virtctl stop vm-app-01 -n projeto-a
```

O recurso passa a possuir:

```yaml
spec:
  runStrategy: Halted
```

Se a aplicação GitOps estiver configurada para corrigir automaticamente essa divergência, o valor `Always` poderá ser restaurado e a VM poderá iniciar novamente.

Esse é um exemplo de interação entre dois mecanismos de reconciliação.

```mermaid
flowchart TD
    GIT["Git<br/>runStrategy: Always"]
    ARGO["Argo CD"]
    VM["VirtualMachine"]
    ADM["Administrador<br/>virtctl stop"]
    H["runStrategy: Halted"]

    GIT --> ARGO
    ARGO -->|"Sincronização"| VM
    ADM --> H
    H --> VM
    VM -.->|"Divergência detectada"| ARGO
```

> **Recomendação operacional:** antes de alterar o estado de uma VM, identifique se ela é administrada por GitOps, por algum Operator ou por outro mecanismo de automação. Essa preocupação será ainda mais relevante quando trabalharmos com VMs provisionadas pelo HyperShift.

---

## 9. Administração utilizando oc e virtctl

O OpenShift Virtualization disponibiliza duas ferramentas que utilizaremos frequentemente.

### 9.1. oc

O `oc` é utilizado para administrar e consultar os recursos da API do OpenShift.

Entre as operações mais relevantes estão:

- Listagem de VMs e VMIs.
- Consulta de manifests.
- Inspeção de condições.
- Consulta de eventos.
- Inspeção de Pods.
- Criação e alteração de recursos.
- Consulta de logs.

### 9.2. virtctl

O `virtctl` é a ferramenta de linha de comando especializada nas operações de virtualização.

Entre suas funções estão:

- Iniciar uma VM.
- Desligar uma VM.
- Reiniciar uma VM.
- Acessar o console serial.
- Acessar o console gráfico.
- Gerar manifests de máquinas virtuais.

### 9.3. Comparação operacional

| Operação | Ferramenta | Comando |
|---|---|---|
| Listar VMs | `oc` | `oc get vm` |
| Listar instâncias | `oc` | `oc get vmi` |
| Consultar configuração | `oc` | `oc get vm <nome> -o yaml` |
| Consultar eventos da VM | `oc` | `oc describe vm <nome>` |
| Identificar o servidor físico | `oc` | `oc get vmi -o wide` |
| Iniciar VM | `virtctl` | `virtctl start <nome>` |
| Desligar VM | `virtctl` | `virtctl stop <nome>` |
| Reiniciar VM | `virtctl` | `virtctl restart <nome>` |
| Console serial | `virtctl` | `virtctl console <nome>` |
| Console gráfico | `virtctl` | `virtctl vnc <nome>` |
| Gerar definição de VM | `virtctl` | `virtctl create vm` |
| Excluir VM | `oc` | `oc delete vm <nome>` |

### 9.4. Verificando as ferramentas

Antes dos exercícios, valide o acesso ao Management Cluster.

```bash
oc whoami
```

```bash
oc whoami --show-server
```

No contexto do nosso laboratório, esperamos estar conectados à API do Management Cluster.

```text
https://api.mgmt-01.example.com:6443
```

Verifique também a disponibilidade dos clientes.

```bash
oc version
```

```bash
virtctl version
```

Para consultar as operações disponíveis:

```bash
virtctl help
```

Para consultar os parâmetros de um comando específico:

```bash
virtctl create vm --help
```

```bash
virtctl start --help
```

```bash
virtctl stop --help
```

---

## 10. Laboratório prático — Criando a primeira máquina virtual

Vamos criar uma VM de laboratório para acompanhar seu ciclo de vida completo.

Utilizaremos o procedimento oficial de criação de uma máquina virtual RHEL 9 a partir de um ContainerDisk.

### 10.1. Características do laboratório

| Parâmetro | Valor |
|---|---|
| Management Cluster | `mgmt-01.example.com` |
| Namespace | `virt-lab` |
| Nome da VM | `vm-rhel-9` |
| Sistema operacional | RHEL 9 |
| InstanceType | `u1.small` |
| Preference | `rhel.9` |
| Estratégia de execução | `Manual` |
| Origem do disco | ContainerDisk |
| Registry | `registry.redhat.io` |

A versão da imagem RHEL utilizada acompanha o exemplo da documentação oficial. Ela é independente da versão 4.22 do OpenShift Virtualization.

### 10.2. Pré-requisitos

Antes de iniciar:

- OpenShift Virtualization instalado e operacional.
- Nodes físicos habilitados para virtualização.
- Clientes `oc` e `virtctl` disponíveis.
- Permissões para criação de máquinas virtuais.
- Credenciais válidas para acessar o registry da imagem.
- Recursos computacionais disponíveis.

Os resultados apresentados a seguir são ilustrativos. Os comandos não foram executados em um cluster real.

### 10.3. Criar o projeto

```bash
oc new-project virt-lab
```

Verifique o projeto atual.

```bash
oc project
```

Resultado esperado:

```text
Using project "virt-lab" on server
"https://api.mgmt-01.example.com:6443".
```

### 10.4. Gerar o manifesto da VM

Execute:

```bash
virtctl create vm \
  --name vm-rhel-9 \
  --instancetype u1.small \
  --preference rhel.9 \
  --volume-containerdisk \
  src:registry.redhat.io/rhel9/rhel-guest-image:9.5 \
  > vm-rhel-9.yaml
```

Esse comando gera a definição YAML da VM.

A criação do recurso no cluster será realizada posteriormente pelo `oc`.

Examine o arquivo:

```bash
cat vm-rhel-9.yaml
```

Localize o campo:

```yaml
runStrategy: Always
```

Para este exercício, altere-o para:

```yaml
runStrategy: Manual
```

Essa é uma adaptação intencional do exemplo oficial para permitir que acompanhemos a criação da VM antes da inicialização da VMI.

### 10.5. Criar a VirtualMachine

```bash
oc create -f vm-rhel-9.yaml -n virt-lab
```

Resultado esperado:

```text
virtualmachine.kubevirt.io/vm-rhel-9 created
```

Consulte o recurso.

```bash
oc get vm -n virt-lab
```

Saída esperada:

```text
NAME        AGE   STATUS    READY
vm-rhel-9   15s   Stopped   False
```

Agora consulte as instâncias.

```bash
oc get vmi -n virt-lab
```

Resultado esperado:

```text
No resources found in virt-lab namespace.
```

Consulte também os Pods.

```bash
oc get pods -n virt-lab
```

Nesse momento, não esperamos um `virt-launcher` associado à VM.

Temos a primeira confirmação prática de que uma `VirtualMachine` pode existir sem uma instância de execução.

---

## 11. Laboratório prático — Iniciando e acompanhando a VM

A melhor forma de compreender o processo de reconciliação é acompanhar os recursos simultaneamente.

Abra quatro terminais.

### Terminal 1 — VirtualMachine

```bash
oc get vm -n virt-lab -w
```

### Terminal 2 — VirtualMachineInstance

```bash
oc get vmi -n virt-lab -w
```

### Terminal 3 — Pods

```bash
oc get pods -n virt-lab -w
```

### Terminal 4 — Eventos

```bash
oc get events -n virt-lab -w
```

Em outro terminal, solicite a inicialização.

```bash
virtctl start vm-rhel-9 -n virt-lab
```

### 11.1. O que devemos observar

O fluxo esperado é semelhante ao seguinte.

| Momento | VM | VMI | virt-launcher |
|---|---|---|---|
| Antes da inicialização | Stopped | Inexistente | Inexistente |
| Solicitação de inicialização | Starting | Em criação | Em criação |
| Agendamento | Starting | Scheduling | Pending |
| Inicialização | Starting | Em inicialização | Running |
| Execução estabelecida | Running | Running | Running |

A tabela apresenta uma sequência didática. Algumas transições podem ocorrer rapidamente, e os estados exibidos podem variar conforme as dependências da VM.

### 11.2. Validar a execução

```bash
oc get vm -n virt-lab
```

Exemplo esperado:

```text
NAME        AGE   STATUS    READY
vm-rhel-9   5m    Running   True
```

```bash
oc get vmi -n virt-lab -o wide
```

Exemplo esperado:

```text
NAME        AGE   PHASE     IP            NODENAME   READY
vm-rhel-9   2m    Running   10.128.4.25   worker-2   True
```

```bash
oc get pods -n virt-lab -o wide
```

Exemplo esperado:

```text
NAME                            READY   STATUS    NODE
virt-launcher-vm-rhel-9-r8x7m   1/1     Running   worker-2
```

Podemos representar o resultado da seguinte forma.

```mermaid
flowchart TD
    subgraph MGMT["Management Cluster"]
        subgraph NS["Namespace virt-lab"]
            VM["VirtualMachine<br/>vm-rhel-9"]
            VMI["VirtualMachineInstance<br/>vm-rhel-9"]
        end

        subgraph NODE["worker-2 — rack-b"]
            POD["virt-launcher-vm-rhel-9-r8x7m"]
            QEMU["QEMU / KVM"]
            RHEL["RHEL 9"]
        end

        VM --> VMI
        VMI --> POD
        POD --> QEMU
        QEMU --> RHEL
    end
```

---

## 12. Acessando o console da máquina virtual

### 12.1. Console serial

Execute:

```bash
virtctl console vm-rhel-9 -n virt-lab
```

A documentação apresenta uma conexão bem-sucedida semelhante à seguinte.

```text
Successfully connected to vm-rhel-9 console.
The escape sequence is ^]
```

Para sair da sessão, utilize:

```text
Ctrl + ]
```

O console serial é particularmente útil quando a VM apresenta:

- Problemas durante o boot.
- Falhas de configuração de rede.
- Problemas que impedem acesso remoto.
- Erros de inicialização do sistema operacional.
- Falhas durante o primeiro boot.

A conexão ao console não garante que existam credenciais configuradas para autenticação dentro do sistema operacional. O exemplo utilizado nesta aula não configura um usuário e uma senha por meio de cloud-init.

### 12.2. Console gráfico

Também é possível solicitar acesso gráfico.

```bash
virtctl vnc vm-rhel-9 -n virt-lab
```

O acesso gráfico depende da disponibilidade do cliente apropriado, como o `virt-viewer`, e de uma sessão gráfica funcional.

Se a operação for executada remotamente via SSH, a documentação orienta considerar o encaminhamento da sessão gráfica com `ssh -X` ou `ssh -Y`.

### 12.3. Diferença entre console e logs do Pod

É fundamental distinguir essas duas operações.

```bash
virtctl console vm-rhel-9 -n virt-lab
```

Acessa o console serial da máquina virtual.

Já o comando:

```bash
oc logs virt-launcher-vm-rhel-9-r8x7m \
  -n virt-lab \
  -c compute
```

Consulta os logs do container de execução da virtualização.

Antes de escolher o container, você pode verificar os nomes disponíveis.

```bash
oc get pod virt-launcher-vm-rhel-9-r8x7m \
  -n virt-lab \
  -o jsonpath='{.spec.containers[*].name}{"\n"}'
```

| Ferramenta | Perspectiva de diagnóstico |
|---|---|
| `oc describe vm` | Configuração e eventos da máquina virtual |
| `oc describe vmi` | Estado da instância de execução |
| `oc describe pod` | Scheduling, volumes e inicialização do Pod |
| `oc logs` | Ambiente de execução da virtualização |
| `virtctl console` | Sistema operacional convidado |
| `virtctl vnc` | Console gráfico da máquina virtual |

Essa separação será muito útil quando estivermos diagnosticando workers RHCOS de Hosted Clusters.

---

## 13. Identificando a localização física de uma VM

Em uma infraestrutura com múltiplos Hosted Clusters, frequentemente precisaremos responder a perguntas como:

- Quais VMs estão executando no `worker-2`?
- Quais Hosted Clusters podem ser afetados pela manutenção desse servidor?
- Existem várias VMs críticas concentradas no mesmo rack?
- Qual servidor físico está hospedando determinado worker virtual?

### 13.1. Identificar o node de uma VM

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o jsonpath='{.status.nodeName}{"\n"}'
```

Resultado ilustrativo:

```text
worker-2
```

### 13.2. Identificar a zona física

```bash
oc get node worker-2 \
  -L topology.kubernetes.io/zone
```

Resultado ilustrativo:

```text
NAME       STATUS   ROLES    ZONE
worker-2   Ready    worker   rack-b
```

### 13.3. Criar um inventário das VMIs

```bash
oc get vmi -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,VM:.metadata.name,NODE:.status.nodeName,PHASE:.status.phase,IP:.status.interfaces[0].ipAddress'
```

Exemplo ilustrativo:

```text
NAMESPACE   VM           NODE       PHASE     IP
virt-lab    vm-rhel-9    worker-2   Running   10.128.4.25
projeto-a   vm-app-01    worker-0   Running   10.128.0.18
projeto-b   vm-db-01     worker-4   Running   10.128.8.36
projeto-c   vm-app-02    worker-2   Running   10.128.4.27
```

O comando apresenta apenas o endereço da primeira interface da VMI. Uma VM com múltiplas interfaces exige uma consulta mais detalhada.

### 13.4. Identificar todas as VMIs de um servidor físico

Se o cliente administrativo possuir `jq`, podemos filtrar diretamente o JSON retornado pela API.

```bash
oc get vmi -A -o json | jq -r '
  .items[]
  | select(.status.nodeName == "worker-2")
  | [
      .metadata.namespace,
      .metadata.name,
      .status.phase
    ]
  | @tsv
'
```

Resultado ilustrativo:

```text
virt-lab    vm-rhel-9    Running
projeto-c   vm-app-02    Running
```

Esse inventário será parte importante do planejamento de manutenção dos servidores físicos.

---

## 14. Desligamento e reinicialização de máquinas virtuais

### 14.1. Desligar a VM

```bash
virtctl stop vm-rhel-9 -n virt-lab
```

Acompanhe a operação.

```bash
oc get vm -n virt-lab -w
```

```bash
oc get vmi -n virt-lab -w
```

```bash
oc get pods -n virt-lab -w
```

Após a conclusão do desligamento, esperamos o seguinte estado.

| Recurso | Situação |
|---|---|
| VirtualMachine | Existente |
| VirtualMachineInstance | Removida |
| Pod virt-launcher | Encerrado |
| Configuração da VM | Preservada |
| Estratégia de execução | Manual |

### 14.2. Iniciar novamente

```bash
virtctl start vm-rhel-9 -n virt-lab
```

Uma nova instância de execução será criada.

Embora o nome da VMI possa ser o mesmo, sua identidade Kubernetes pode ser diferente.

Podemos verificar isso utilizando o UID.

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o jsonpath='{.metadata.uid}{"\n"}'
```

Exemplo:

```text
a918c7f8-17a2-4c62-b621-72435ad7a310
```

Registre esse valor, desligue e inicie novamente a VM.

Depois consulte o UID outra vez.

Essa comparação permite identificar a substituição da instância de execução.

### 14.3. Reiniciar a VM

```bash
virtctl restart vm-rhel-9 -n virt-lab
```

Observe os recursos durante a operação.

```bash
oc get vmi -n virt-lab -w
```

```bash
oc get pods -n virt-lab -w
```

Acompanhe especialmente:

- UID da VMI.
- Nome do Pod `virt-launcher`.
- Node selecionado.
- Estado da VM.
- Eventos de inicialização.

### 14.4. Diferenças entre operações administrativas

| Operação | Configuração da VM | Instância de execução |
|---|---|---|
| `virtctl start` | Preservada | Criada quando necessário |
| `virtctl stop` | Preservada | Encerrada |
| `virtctl restart` | Preservada | Reiniciada |
| `oc delete vm` | Removida | Removida juntamente com a VM |
| Exclusão direta da VMI | Preservada | Removida, sujeita à reconciliação |

> **Atenção:** a preservação da configuração da VM e a persistência dos dados armazenados nos seus discos são assuntos distintos. O comportamento dos dados precisa ser avaliado conforme o tipo e o gerenciamento dos volumes utilizados.

---

## 15. Alterando a configuração de uma VM existente

Assim como outros recursos Kubernetes, uma `VirtualMachine` pode ser alterada por meio da API.

Por exemplo, consulte sua configuração atual.

```bash
oc get vm vm-rhel-9 -n virt-lab -o yaml
```

Para editar:

```bash
oc edit vm vm-rhel-9 -n virt-lab
```

Também podemos utilizar `oc patch`.

### 15.1. Alterando a estratégia de execução

No laboratório, podemos alterar a estratégia de `Manual` para `Always`.

```bash
oc patch vm vm-rhel-9 \
  -n virt-lab \
  --type=merge \
  -p '{"spec":{"runStrategy":"Always"}}'
```

Verifique o resultado.

```bash
oc get vm vm-rhel-9 \
  -n virt-lab \
  -o jsonpath='{.spec.runStrategy}{"\n"}'
```

Resultado esperado:

```text
Always
```

Se a VM estiver desligada, essa modificação poderá provocar sua inicialização.

### 15.2. Alterações que exigem reinicialização

Nem todas as modificações realizadas em uma VM podem ser aplicadas imediatamente à VMI existente.

A documentação oficial explica que determinadas configurações podem ser aplicadas dinamicamente, enquanto outras geram a condição:

```text
RestartRequired
```

Para consultar as condições da VM:

```bash
oc get vm vm-rhel-9 \
  -n virt-lab \
  -o jsonpath='{range .status.conditions[*]}{.type}{" = "}{.status}{"\n"}{end}'
```

Exemplo ilustrativo:

```text
Ready = True
RestartRequired = True
```

Isso indica que existe uma alteração pendente que precisa de reinicialização para ser efetivada.

Após uma reinicialização apropriada, a condição deve ser removida quando a nova configuração estiver aplicada.

```bash
virtctl restart vm-rhel-9 -n virt-lab
```

> **Em produção:** antes de reiniciar uma VM, identifique os serviços hospedados, as dependências da aplicação, a capacidade de recuperação e a existência de outros controllers responsáveis pelo recurso.

---

## 16. Identificando a relação entre VM, VMI e Pod

Essa é uma das técnicas de troubleshooting que mais utilizaremos durante a administração de Hosted Clusters.

O Kubernetes disponibiliza o campo `metadata.ownerReferences`, que permite identificar relações de propriedade entre objetos.

### 16.1. Consultar a propriedade da VMI

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o jsonpath='{.metadata.ownerReferences}{"\n"}'
```

Exemplo ilustrativo simplificado:

```json
[
  {
    "apiVersion": "kubevirt.io/v1",
    "kind": "VirtualMachine",
    "name": "vm-rhel-9",
    "controller": true
  }
]
```

Isso permite verificar se a instância é administrada por uma VM.

### 16.2. Consultar a propriedade do virt-launcher

Primeiro, identifique o Pod.

```bash
oc get pods -n virt-lab
```

Depois consulte suas referências.

```bash
oc get pod virt-launcher-vm-rhel-9-r8x7m \
  -n virt-lab \
  -o jsonpath='{.metadata.ownerReferences}{"\n"}'
```

Exemplo ilustrativo simplificado:

```json
[
  {
    "apiVersion": "kubevirt.io/v1",
    "kind": "VirtualMachineInstance",
    "name": "vm-rhel-9"
  }
]
```

Temos então a relação que procurávamos.

```mermaid
flowchart BT
    POD["Pod virt-launcher"]
    VMI["VirtualMachineInstance"]
    VM["VirtualMachine"]

    POD -->|"ownerReferences"| VMI
    VMI -->|"ownerReferences"| VM
```

### 16.3. Por que essa consulta será importante para o HyperShift?

Quando o provisionamento das VMs for realizado por componentes de gerenciamento de infraestrutura, precisaremos identificar também quem administra a própria `VirtualMachine`.

O primeiro passo será inspecionar suas referências, labels e annotations.

```bash
oc get vm vm-rhel-9 \
  -n virt-lab \
  -o yaml
```

Ou, utilizando `jq`:

```bash
oc get vm vm-rhel-9 \
  -n virt-lab \
  -o json | jq '{
    ownerReferences: .metadata.ownerReferences,
    labels: .metadata.labels,
    annotations: .metadata.annotations
  }'
```

Isso ajuda a determinar se uma alteração manual poderá ser posteriormente reconciliada por outro componente.

A ausência de `ownerReferences`, isoladamente, não descarta a existência de gerenciamento externo por GitOps ou outras automações.

---

## 17. Troubleshooting do ciclo de vida de uma VM

Neste momento, nosso objetivo é desenvolver uma metodologia de diagnóstico inicial.

O troubleshooting aprofundado da camada de virtualização será abordado na Aula 10.

### 17.1. Fluxo recomendado de investigação

```mermaid
flowchart TD
    START["VM não está funcionando"]
    VM{"VirtualMachine existe?"}
    STRATEGY{"Deveria estar ligada?"}
    VMI{"VMI existe?"}
    POD{"virt-launcher existe?"}
    RUN{"Pod está Running?"}
    READY{"VMI está Running e Ready?"}
    OS{"Sistema operacional iniciou?"}

    A["Investigar criação e controller responsável"]
    B["Verificar runStrategy"]
    C["Verificar condições da VM e eventos"]
    D["Investigar reconciliação e dependências"]
    E["Investigar scheduling, storage, imagem e rede"]
    F["Investigar virtualização e logs"]
    G["Acessar console e investigar o guest"]
    OK["Investigar serviços e conectividade"]

    START --> VM
    VM -->|Não| A
    VM -->|Sim| STRATEGY
    STRATEGY -->|Não| B
    STRATEGY -->|Sim| VMI
    VMI -->|Não| C
    VMI -->|Sim| POD
    POD -->|Não| D
    POD -->|Sim| RUN
    RUN -->|Não| E
    RUN -->|Sim| READY
    READY -->|Não| F
    READY -->|Sim| OS
    OS -->|Não| G
    OS -->|Sim| OK
```

### 17.2. Cenário 1 — VM existe, mas não existe VMI

```bash
oc get vm -n virt-lab
```

```text
NAME        AGE   STATUS    READY
vm-rhel-9   10m   Stopped   False
```

```bash
oc get vmi -n virt-lab
```

```text
No resources found in virt-lab namespace.
```

Primeiro verifique:

```bash
oc get vm vm-rhel-9 \
  -n virt-lab \
  -o jsonpath='{.spec.runStrategy}{"\n"}'
```

Se o resultado for:

```text
Halted
```

O comportamento é esperado.

Se a estratégia for `Manual`, verifique se houve uma solicitação de inicialização.

Se a estratégia for `Always`, examine as condições e os eventos.

```bash
oc describe vm vm-rhel-9 -n virt-lab
```

```bash
oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

A ausência de VMI precisa ser interpretada de acordo com o estado desejado da VM.

### 17.3. Cenário 2 — VMI criada e virt-launcher Pending

```bash
oc get pods -n virt-lab
```

```text
NAME                            READY   STATUS    AGE
virt-launcher-vm-rhel-9-r8x7m   0/1     Pending   8m
```

Consulte:

```bash
oc describe pod virt-launcher-vm-rhel-9-r8x7m \
  -n virt-lab
```

Exemplo ilustrativo de evento:

```text
Warning  FailedScheduling

0/6 nodes are available:
3 Insufficient memory,
2 node(s) didn't match Pod's node affinity/selector,
1 node(s) had untolerated taint.
```

Nesse cenário, os primeiros itens que devem ser investigados são:

- Capacidade computacional disponível.
- Requests de CPU e memória.
- Node selectors.
- Affinity e anti-affinity.
- Taints e tolerations.
- Disponibilidade dos volumes.

Ainda não existe motivo para iniciar uma investigação dentro do RHEL convidado, pois o ambiente de execução sequer foi agendado.

### 17.4. Cenário 3 — Falha ao acessar a imagem

No exemplo do ContainerDisk, um problema de acesso ao registry pode resultar em estados como:

```text
ErrImagePull
```

ou:

```text
ImagePullBackOff
```

Consulte os eventos do Pod.

```bash
oc describe pod virt-launcher-vm-rhel-9-r8x7m \
  -n virt-lab
```

Investigue:

- Autenticação no registry.
- Pull secrets.
- Resolução DNS.
- Conectividade externa.
- Proxy.
- Certificados de confiança.
- Existência da imagem e da tag configuradas.

Esse é um exemplo de como uma falha de infraestrutura de containers pode impedir a inicialização de uma máquina virtual.

### 17.5. Cenário 4 — virt-launcher Running, mas VMI com problemas

Consulte a instância.

```bash
oc describe vmi vm-rhel-9 -n virt-lab
```

Identifique o node físico.

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o jsonpath='{.status.nodeName}{"\n"}'
```

Localize o `virt-handler` do servidor correspondente.

```bash
oc get pods -n openshift-cnv -o wide | grep virt-handler
```

Examine também os logs do ambiente de execução.

```bash
oc logs virt-launcher-vm-rhel-9-r8x7m \
  -n virt-lab \
  -c compute \
  --tail=100
```

A investigação passa a se concentrar na comunicação entre os componentes de virtualização e na inicialização do domínio da VM.

### 17.6. Cenário 5 — VM Running, mas o sistema operacional está inacessível

Suponha a seguinte situação.

```text
VM             Running
VMI            Running
virt-launcher  Running
SSH            Indisponível
```

O próximo passo será acessar o console.

```bash
virtctl console vm-rhel-9 -n virt-lab
```

Entre as hipóteses de investigação estão:

- Sistema operacional ainda inicializando.
- Falha de boot.
- Problema de configuração de rede.
- Endereço IP incorreto.
- Serviço SSH indisponível.
- Firewall do sistema operacional convidado.
- Falha na configuração inicial do guest.

O estado `Running` da virtualização, isoladamente, não comprova a disponibilidade dos serviços executados dentro da VM.

Essa distinção será essencial para trabalhar com Hosted Clusters.

---

## 18. Aplicação prática na arquitetura de Hosted Control Planes

Até aqui trabalhamos com uma máquina virtual criada manualmente.

Na arquitetura que pretendemos implementar, a criação das VMs dos workers será conduzida pela camada de gerenciamento de infraestrutura dos Hosted Clusters.

O modelo conceitual será o seguinte.

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster — Bare Metal"]

        subgraph HCP["Gerenciamento do Hosted Cluster"]
            HC["HostedCluster"]
            NP["NodePool"]
            INFRA["Controllers de provisionamento<br/>de infraestrutura KubeVirt"]

            HC --> NP
            NP --> INFRA
        end

        subgraph VIRT["OpenShift Virtualization"]
            VM["VirtualMachine"]
            VMI["VirtualMachineInstance"]
            POD["virt-launcher"]

            VM --> VMI
            VMI --> POD
        end

        INFRA --> VM

        subgraph PHYSICAL["Servidor físico worker-2"]
            QEMU["QEMU / KVM"]
            RHCOS["VM com RHCOS"]
            KUBELET["kubelet do Hosted Cluster"]

            QEMU --> RHCOS
            RHCOS --> KUBELET
        end

        POD --> QEMU
    end

    subgraph GUEST["Hosted Cluster"]
        API["Kubernetes API"]
        NODE["Node worker virtual"]
        APPS["Pods das aplicações"]

        API --> NODE
        NODE --> APPS
    end

    KUBELET -->|"Registro e comunicação"| API
```

O diagrama representa as dependências lógicas. Os recursos intermediários específicos do provisionamento do HyperShift serão retomados na Fase 4.

### 18.1. Dois níveis de prontidão

Considere o futuro worker `hc-prod-01-worker-0`.

No Management Cluster, podemos encontrar:

```text
VirtualMachine          Running
VirtualMachineInstance  Running
virt-launcher           Running
```

Entretanto, no Hosted Cluster, o mesmo worker pode apresentar:

```text
NAME                  STATUS
hc-prod-01-worker-0   NotReady
```

Essas informações não são contraditórias.

A primeira representa a execução da infraestrutura virtual.

A segunda representa o estado do node perante a API do Hosted Cluster.

### 18.2. Camadas de validação

| Camada | Recurso | O que precisamos verificar |
|---|---|---|
| Infraestrutura física | Node do Management Cluster | Servidor disponível e operacional |
| Virtualização | VirtualMachine | Configuração e estado desejado |
| Virtualização | VMI | Instância em execução |
| Virtualização | virt-launcher | Ambiente de execução operacional |
| Sistema operacional | RHCOS | Boot e configuração concluídos |
| Hosted Cluster | Node | Registro e condição Ready |
| Aplicação | Pods | Workloads disponíveis |

Uma camada operacional não garante automaticamente a saúde das camadas superiores.

### 18.3. Cenário de produção

Imagine que o Management Cluster hospede três Hosted Clusters.

| Hosted Cluster | Workers virtuais |
|---|---:|
| hc-prod-01 | 6 |
| hc-prod-02 | 6 |
| hc-dev-01 | 3 |
| **Total** | **15** |

Durante uma investigação, você identifica que três workers virtuais indisponíveis estão associados ao servidor físico `worker-2`.

```mermaid
flowchart TB
    HOST["Servidor físico worker-2"]

    VM1["VM worker<br/>hc-prod-01"]
    VM2["VM worker<br/>hc-prod-02"]
    VM3["VM worker<br/>hc-dev-01"]

    HOST --> VM1
    HOST --> VM2
    HOST --> VM3

    VM1 --> HC1["Hosted Cluster Produção 01"]
    VM2 --> HC2["Hosted Cluster Produção 02"]
    VM3 --> HC3["Hosted Cluster Desenvolvimento 01"]

    style HOST fill:#fee2e2,stroke:#dc2626,color:#000
```

Nesse cenário, a correlação entre VMI e servidor físico ajuda a identificar uma possível causa compartilhada entre diferentes Hosted Clusters.

Essa é uma das razões pelas quais precisamos dominar comandos como:

```bash
oc get vmi -A -o wide
```

```bash
oc get pods -A -l kubevirt.io=virt-launcher -o wide
```

```bash
oc get nodes -L topology.kubernetes.io/zone
```

O diagnóstico passa a considerar simultaneamente a infraestrutura física, a virtualização e os clusters consumidores.

### 18.4. Cuidados com VMs administradas pelo HyperShift

Quando começarmos a operar os Hosted Clusters, precisaremos respeitar a cadeia de gerenciamento dos recursos.

| Operação | VM independente | VM pertencente a um Hosted Cluster |
|---|---|---|
| Inspecionar VM e VMI | Sim | Sim |
| Consultar eventos | Sim | Sim |
| Consultar logs do virt-launcher | Sim | Sim |
| Acessar console para diagnóstico | Conforme permissões | Conforme permissões e procedimento operacional |
| Alterar CPU e memória diretamente | Conforme gerenciamento da VM | Avaliar configuração do NodePool e controllers |
| Excluir VM manualmente | Conforme procedimento administrativo | Avaliar primeiro o ciclo de vida gerenciado |
| Alterar quantidade de VMs | Administração individual ou automação | Administração pelo recurso de gerenciamento correspondente |
| Alterar `runStrategy` | Conforme necessidade | Verificar antes o gerenciamento pelo provisionador |

> **Recomendação para produção:** utilize os recursos do OpenShift Virtualization para observar e diagnosticar os workers virtuais. Antes de executar intervenções que alterem seu ciclo de vida, identifique qual componente é responsável pela configuração desejada.

---

## 19. Exercícios de fixação

Recomendo executar os seguintes exercícios antes de avançar para storage.

### Exercício 1 — Identidade da VM e da VMI

1. Crie uma VM com `runStrategy: Manual`.
2. Consulte o UID da VM.
3. Inicie a VM.
4. Consulte o UID da VMI.
5. Desligue a VM.
6. Inicie-a novamente.
7. Compare os identificadores.

**Objetivo:** compreender quais recursos representam a configuração e quais representam uma execução específica.

### Exercício 2 — Estratégias de execução

1. Configure uma VM de laboratório com `Always`.
2. Confirme que está em execução.
3. Execute `virtctl stop`.
4. Consulte o valor de `spec.runStrategy`.
5. Execute `virtctl start`.
6. Consulte novamente o valor.

**Objetivo:** compreender como as operações administrativas podem alterar o estado desejado.

### Exercício 3 — Mapeamento físico

1. Identifique uma VMI.
2. Localize seu Pod `virt-launcher`.
3. Identifique o servidor físico de execução.
4. Identifique o rack correspondente.
5. Liste as demais VMIs executadas no mesmo servidor.

**Objetivo:** desenvolver a capacidade de correlacionar indisponibilidades entre a camada física e a virtual.

### Exercício 4 — Diagnóstico por camadas

Utilizando uma VM de laboratório, consulte:

```bash
oc describe vm vm-rhel-9 -n virt-lab
```

```bash
oc describe vmi vm-rhel-9 -n virt-lab
```

```bash
oc get pods -n virt-lab -o wide
```

```bash
oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

```bash
virtctl console vm-rhel-9 -n virt-lab
```

Identifique quais informações estão disponíveis em cada camada e quais hipóteses de falha cada consulta permite investigar.

---

## 20. Limpeza do laboratório

Caso não deseje manter a VM criada durante os exercícios, desligue-a.

```bash
virtctl stop vm-rhel-9 -n virt-lab
```

Confirme o estado.

```bash
oc get vm,vmi -n virt-lab
```

Depois remova a VM de laboratório.

```bash
oc delete vm vm-rhel-9 -n virt-lab
```

Verifique os recursos restantes.

```bash
oc get vm,vmi,pods,pvc -n virt-lab
```

A documentação estabelece que, quando uma VM é excluída, sua VMI associada também é excluída.

> **Atenção:** em VMs com discos persistentes, investigue separadamente a propriedade e o ciclo de vida dos PVCs e DataVolumes antes de executar uma exclusão. Esse será um dos assuntos das próximas aulas.

---

## 21. Comandos essenciais para consulta rápida

### Inventário

```bash
oc get vm -A

oc get vmi -A -o wide

oc get pods -A -l kubevirt.io=virt-launcher -o wide
```

### Administração

```bash
virtctl start vm-rhel-9 -n virt-lab

virtctl stop vm-rhel-9 -n virt-lab

virtctl restart vm-rhel-9 -n virt-lab
```

### Acesso

```bash
virtctl console vm-rhel-9 -n virt-lab

virtctl vnc vm-rhel-9 -n virt-lab
```

### Troubleshooting

```bash
oc describe vm vm-rhel-9 -n virt-lab

oc describe vmi vm-rhel-9 -n virt-lab

oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

### Identificação do servidor físico

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o jsonpath='{.status.nodeName}{"\n"}'
```

### Estratégia de execução

```bash
oc get vm vm-rhel-9 \
  -n virt-lab \
  -o jsonpath='{.spec.runStrategy}{"\n"}'
```

---

## 22. O que precisamos dominar antes de avançar

Ao concluir esta aula, considero importante que você consiga responder às seguintes perguntas.

- [ ] Qual é a diferença entre uma VM e uma VMI?
- [ ] Uma máquina virtual desligada continua existindo na API do OpenShift?
- [ ] Qual componente cria o Pod `virt-launcher`?
- [ ] Qual é a responsabilidade do `virt-handler`?
- [ ] Onde o QEMU executa nessa arquitetura?
- [ ] Como identificar o servidor físico que hospeda uma VM?
- [ ] Qual é a diferença entre `Always`, `Manual`, `Halted` e `RerunOnFailure`?
- [ ] Por que `virtctl stop` pode alterar a estratégia de execução?
- [ ] Como identificar uma alteração que exige reinicialização?
- [ ] Como distinguir uma falha de scheduling de uma falha de boot?
- [ ] Por que uma VMI em estado Running não garante que um worker do Hosted Cluster esteja Ready?
- [ ] Por que precisamos identificar o controller responsável pela VM antes de realizar alterações manuais?

Com esses conhecimentos, teremos uma base suficiente para administrar o ciclo de vida das VMs e iniciar o diagnóstico de problemas sem precisar aprofundar, neste momento, os detalhes internos do libvirt ou do QEMU.

---

## 23. Próxima aula

Na **Aula 04 — Arquitetura de armazenamento para OpenShift Virtualization e HCP**, começaremos a estudar uma das decisões de infraestrutura mais importantes para nosso ambiente.

Precisaremos compreender como os discos das máquinas virtuais serão disponibilizados e quais características do storage influenciam a disponibilidade, a mobilidade e a manutenção dos workers virtuais.

A próxima aula deverá concentrar-se em:

- StorageClasses e StorageProfiles.
- PVC e PV no contexto da virtualização.
- `Filesystem` e `Block`.
- `ReadWriteOnce` e `ReadWriteMany`.
- Storage compartilhado.
- Requisitos de armazenamento para Live Migration.
- StorageClass padrão de virtualização.
- Requisitos específicos para Hosted Control Planes sobre KubeVirt.
- Diferenças entre o armazenamento das VMs e o armazenamento consumido pelas aplicações dos Hosted Clusters.

**Pergunta sugerida para continuidade:**

> Vamos continuar a Fase 3, Aula 04. Explique a arquitetura de armazenamento do OpenShift Virtualization 4.22 para hospedar múltiplos Hosted Clusters, incluindo StorageClasses, StorageProfiles, PVCs, volumeMode Block e Filesystem, RWO, RWX, requisitos de Live Migration e os requisitos específicos de storage para HCP sobre KubeVirt. Utilize exclusivamente o MCP da Red Hat.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

**Red Hat OpenShift Virtualization 4.22**

1. [OpenShift Virtualization Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_virt_operator)  
   Arquitetura e responsabilidades de `virt-api`, `virt-controller`, `virt-handler` e `virt-launcher`.

2. [Virtual machine instances](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_vmis)  
   Relação entre VM e VMI, instâncias independentes, exclusão de recursos e condição `RestartRequired`.

3. [Run and eviction strategies](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_run_eviction_strategies)  
   Estratégias de execução e comportamento dos comandos `virtctl start`, `virtctl stop` e `virtctl restart`.

4. [Create a VM from a container disk with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_creating_vm_container_disk_cli)  
   Criação de máquinas virtuais utilizando `virtctl`, ContainerDisk, InstanceTypes, Preferences e validação do provisionamento.

5. [Connect to the serial console with virtctl](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_connecting_serial_console_virtctl)  
   Acesso ao console serial e requisitos para operações de console.

---

<a name="aula-04"></a>

## Aula 04 — Arquitetura de armazenamento para OpenShift Virtualization e HCP

[↑ Voltar ao índice](#indice)

**Fase 3 — OpenShift Virtualization**  
**Versões de referência — OpenShift Virtualization 4.22 e OpenShift Container Platform 4.22**

---

## 1. Objetivo da aula

O armazenamento é uma das decisões de arquitetura mais importantes para a implantação de uma infraestrutura de Hosted Control Planes sobre OpenShift Virtualization.

Uma escolha inadequada da solução de storage pode comprometer:

- Provisionamento dos workers virtuais.
- Desempenho das máquinas virtuais.
- Disponibilidade dos Hosted Clusters.
- Persistência dos dados das aplicações.
- Live Migration.
- Manutenção dos servidores físicos.
- Atualizações do Management Cluster.
- Escalabilidade da infraestrutura.

Como você já possui experiência com CSI, PersistentVolumes, PersistentVolumeClaims e StorageClasses, concentraremos nossos estudos nas particularidades introduzidas pelo OpenShift Virtualization e pelo HyperShift.

Ao final desta aula, você deverá conseguir avaliar se uma solução de armazenamento é adequada para hospedar múltiplos Hosted Clusters.

> **Principal recomendação da documentação 4.22:** para obter os melhores resultados com discos de máquinas virtuais, utilize armazenamento com `volumeMode: Block` e `accessModes: ReadWriteMany` (RWX).

Entenderemos os motivos técnicos dessa recomendação ao longo da aula.

---

## 2. Os três consumidores de storage na arquitetura HCP

Em um ambiente OpenShift tradicional instalado sobre VMware, você provavelmente está habituado a trabalhar principalmente com dois tipos de armazenamento:

- Datastores responsáveis pelos discos das VMs do OpenShift.
- Storage disponibilizado pelo CSI para as aplicações executadas no cluster.

Em uma arquitetura de Hosted Control Planes sobre OpenShift Virtualization, precisamos distinguir três consumidores principais de armazenamento.

| Consumidor | Finalidade | Local de gerenciamento |
|---|---|---|
| Hosted Control Plane | Persistência dos dados do etcd | Management Cluster |
| Workers virtuais | Discos de sistema operacional das VMs | Management Cluster |
| Aplicações | Persistência dos dados das aplicações | Hosted Cluster, com integração à infraestrutura de storage |

A documentação oficial estabelece que, quando nenhuma configuração avançada de armazenamento é fornecida, a StorageClass padrão é utilizada para as imagens das VMs KubeVirt, o mapeamento do KubeVirt CSI e os volumes do etcd.

Essa informação é especialmente importante durante o planejamento do Management Cluster.

### 2.1. Arquitetura geral

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster — Bare Metal"]

        subgraph HCP["Hosted Control Plane"]
            API["kube-apiserver"]
            ETCD["etcd"]
            PVCETCD["PVCs do etcd"]

            API --> ETCD
            ETCD --> PVCETCD
        end

        subgraph VIRT["OpenShift Virtualization"]

            VM1["Worker VM 01"]
            VM2["Worker VM 02"]
            VM3["Worker VM 03"]

            PVC1["PVC Root Disk 01"]
            PVC2["PVC Root Disk 02"]
            PVC3["PVC Root Disk 03"]

            VM1 --> PVC1
            VM2 --> PVC2
            VM3 --> PVC3
        end

        KCSI["KubeVirt CSI"]
        PVCAPP["Volumes de infraestrutura<br/>das aplicações"]

        KCSI --> PVCAPP

        SC1["StorageClass etcd"]
        SC2["StorageClass VMs"]
        SC3["StorageClass aplicações"]

        PVCETCD --> SC1

        PVC1 --> SC2
        PVC2 --> SC2
        PVC3 --> SC2

        PVCAPP --> SC3

        CSI["CSI da infraestrutura"]

        SC1 --> CSI
        SC2 --> CSI
        SC3 --> CSI
    end

    subgraph HOSTED["Hosted Cluster"]
        APP["Aplicações"]
        GUESTPVC["PVCs das aplicações"]
        GUESTSC["StorageClass do Hosted Cluster"]

        APP --> GUESTPVC
        GUESTPVC --> GUESTSC
    end

    GUESTSC --> KCSI

    CSI --> STORAGE["Infraestrutura de armazenamento"]

    style STORAGE fill:#dbeafe,stroke:#2563eb,color:#000
    style KCSI fill:#fef3c7,stroke:#d97706,color:#000
```

O diagrama representa a separação lógica dos consumidores de armazenamento. As três StorageClasses podem utilizar o mesmo backend físico ou soluções diferentes, dependendo do projeto.

### 2.2. Por que separar esses consumidores?

Porque possuem características operacionais diferentes.

| Característica | etcd | Root disk das VMs | Aplicações |
|---|---|---|---|
| Sensibilidade à latência | Muito alta | Alta | Depende da aplicação |
| Necessidade de persistência | Sim | Sim | Conforme o workload |
| Participa da Live Migration da VM | Não diretamente | Sim | Sim, quando o volume está associado à VM |
| Necessidade de RWX para migração da VM | Não se aplica diretamente | Sim | Sim, na infraestrutura correspondente |
| Crescimento de capacidade | Por Hosted Cluster | Por worker virtual | Por aplicação |
| Impacto de uma falha | Control plane | Worker virtual | Serviço consumidor |

Essa separação será utilizada como referência para as demais decisões da aula.

---

## 3. Comparação com o modelo de armazenamento VMware

Antes de aprofundarmos o funcionamento dos recursos, vamos estabelecer uma comparação com a arquitetura que você já conhece.

### 3.1. OpenShift instalado sobre VMware

```mermaid
flowchart TB
    subgraph VMWARE["VMware vSphere"]
        subgraph ESXI["ESXi"]
            VM["VM OpenShift Worker"]
            VMDK["Disco VMDK"]

            VM --> VMDK
        end

        DS["Datastore"]
        VMDK --> DS
    end

    DS --> SAN["Storage SAN / NAS"]
```

Nesse modelo, o VMware administra os discos virtuais das máquinas que compõem o cluster.

O OpenShift executado dentro dessas VMs pode utilizar o vSphere CSI para disponibilizar volumes às aplicações.

### 3.2. OpenShift Virtualization

```mermaid
flowchart TB
    subgraph OCP["Management Cluster"]
        VM["VirtualMachine"]
        VMI["VirtualMachineInstance"]
        POD["virt-launcher"]

        PVC["PersistentVolumeClaim"]
        PV["PersistentVolume"]
        SC["StorageClass"]
        CSI["CSI Driver"]

        VM --> VMI
        VMI --> POD
        POD --> PVC
        PVC --> PV
        PVC -.-> SC
        SC --> CSI
    end

    PV --> STORAGE["Backend de armazenamento"]
    CSI --> STORAGE
```

Nesse cenário, o próprio OpenShift administra os recursos utilizados para disponibilizar os discos das máquinas virtuais.

### 3.3. Correspondência conceitual

| VMware | OpenShift Virtualization |
|---|---|
| Datastore | Backend disponibilizado por uma StorageClass |
| Disco virtual VMDK | Volume utilizado pela VM |
| Storage Policy | StorageClass e políticas do provisionador |
| Configuração de disco da VM | `spec.template.spec.volumes` |
| Provisionamento de disco | PVC, CSI e, quando aplicável, DataVolume |
| Disco compartilhado entre hosts para vMotion | Storage compartilhado compatível com RWX para Live Migration |
| Detalhes do disco virtual | PVC, PV, DataVolume e configuração da VM |

Uma diferença operacional importante é que agora você possui acesso direto, pela API do OpenShift, aos objetos responsáveis pelo armazenamento da máquina virtual.

Isso permite investigar o provisionamento e o ciclo de vida dos discos utilizando as mesmas ferramentas que já utiliza para administrar aplicações.

---

## 4. StorageClass no OpenShift Virtualization

Uma StorageClass continua representando a forma como o armazenamento persistente é provisionado.

Entretanto, agora precisamos avaliar características adicionais para atender aos workloads de virtualização.

### 4.1. Características que precisam ser avaliadas

| Característica | Importância para virtualização |
|---|---|
| Provisioner CSI | Determina a integração com o backend |
| Suporte a Block | Permite apresentar volumes em formato de bloco |
| Suporte a Filesystem | Permite apresentar volumes com sistema de arquivos |
| Suporte a RWO | Permite acesso de escrita por um node |
| Suporte a RWX | Permite compartilhamento entre nodes e viabiliza Live Migration |
| Suporte a snapshots | Utilização de snapshots de discos, quando configurados |
| Suporte a cloning | Possibilita estratégias de provisionamento por clonagem |
| Expansão de volumes | Permite avaliar o crescimento dos discos |
| VolumeBindingMode | Influencia o momento e as restrições de provisionamento |
| ReclaimPolicy | Determina o tratamento do PV após a liberação do PVC |
| Latência e IOPS | Influenciam o desempenho das VMs |
| Topologia | Pode restringir a movimentação das VMs entre servidores |

Uma StorageClass capaz de atender aplicações tradicionais pode apresentar limitações quando utilizada para virtualização.

### 4.2. Consultando as StorageClasses

```bash
oc get storageclass
```

Ou:

```bash
oc get sc
```

Exemplo ilustrativo de um ambiente utilizando OpenShift Data Foundation (ODF).

```text
NAME                          PROVISIONER
ocs-storagecluster-ceph-rbd   openshift-storage.rbd.csi.ceph.com
ocs-storagecluster-cephfs     openshift-storage.cephfs.csi.ceph.com
```

Utilizaremos ODF como referência didática porque a documentação oficial apresenta explicitamente a comparação entre Ceph RBD e CephFS.

Isso não significa que o nosso projeto esteja obrigado a utilizar ODF. A solução definitiva dependerá do CSI e das capacidades efetivamente suportadas pela infraestrutura disponível.

Para examinar uma StorageClass:

```bash
oc get sc ocs-storagecluster-ceph-rbd -o yaml
```

Exemplo simplificado:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ocs-storagecluster-ceph-rbd

provisioner: openshift-storage.rbd.csi.ceph.com

reclaimPolicy: Delete

allowVolumeExpansion: true

volumeBindingMode: Immediate
```

Os parâmetros específicos do backend foram omitidos.

> **Atenção:** a existência de uma StorageClass não comprova automaticamente que todas as combinações de `accessModes` e `volumeMode` sejam suportadas. Precisamos avaliar o provisionador, o StorageProfile e o provisionamento efetivo dos volumes.

---

## 5. StorageClass padrão e virt-default

O OpenShift Virtualization introduz uma particularidade importante em relação à seleção da StorageClass padrão.

Podemos ter dois padrões distintos.

| Tipo | Finalidade |
|---|---|
| Cluster Default StorageClass | Armazenamento padrão do OpenShift |
| Virtualization Default StorageClass | Armazenamento padrão específico para workloads de virtualização |

### 5.1. StorageClass padrão do OpenShift

É identificada pela annotation:

```yaml
metadata:
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
```

Ela é utilizada pelo mecanismo padrão de seleção de armazenamento do Kubernetes.

### 5.2. StorageClass padrão do OpenShift Virtualization

É identificada pela annotation:

```yaml
metadata:
  annotations:
    storageclass.kubevirt.io/is-default-virt-class: "true"
```

Também é chamada de `virt-default`.

Quando os dois padrões existem, a StorageClass específica de virtualização possui precedência na criação dos discos de VMs que utilizam essa seleção automática.

```mermaid
flowchart TD
    START["Criação de um disco de VM"]

    EXPLICIT{"StorageClass definida<br/>explicitamente?"}

    VIRT{"Existe uma<br/>virt-default?"}

    DEFAULT{"Existe uma StorageClass<br/>padrão do cluster?"}

    A["Utilizar classe especificada"]
    B["Utilizar virt-default"]
    C["Utilizar padrão do cluster"]
    D["Configuração de storage necessária"]

    START --> EXPLICIT

    EXPLICIT -->|Sim| A
    EXPLICIT -->|Não| VIRT

    VIRT -->|Sim| B
    VIRT -->|Não| DEFAULT

    DEFAULT -->|Sim| C
    DEFAULT -->|Não| D

    style B fill:#dcfce7,stroke:#16a34a,color:#000
    style D fill:#fee2e2,stroke:#dc2626,color:#000
```

### 5.3. Exemplo de arquitetura

Imagine que possuímos as seguintes StorageClasses.

| StorageClass | Finalidade | Cluster Default | Virt-default |
|---|---|---|---|
| `storage-general` | Workloads convencionais | Sim | Não |
| `storage-virt` | Discos das VMs | Não | Sim |
| `storage-etcd` | Volumes do etcd | Não | Não |

Nesse modelo, podemos manter a configuração padrão das aplicações existentes e utilizar outra solução otimizada para máquinas virtuais.

### 5.4. Identificando os padrões configurados

Para localizar a StorageClass padrão do cluster:

```bash
oc get sc -o json | jq -r '
  .items[]
  | select(
      .metadata.annotations[
        "storageclass.kubernetes.io/is-default-class"
      ] == "true"
    )
  | .metadata.name
'
```

Para localizar a StorageClass padrão de virtualização:

```bash
oc get sc -o json | jq -r '
  .items[]
  | select(
      .metadata.annotations[
        "storageclass.kubevirt.io/is-default-virt-class"
      ] == "true"
    )
  | .metadata.name
'
```

### 5.5. Configurando uma virt-default

Considere que a StorageClass `storage-virt` já existe e foi homologada para a virtualização.

```bash
oc patch storageclass storage-virt \
  --type=merge \
  -p '{
    "metadata": {
      "annotations": {
        "storageclass.kubevirt.io/is-default-virt-class": "true"
      }
    }
  }'
```

Se já existir outra StorageClass marcada como `virt-default`, remova essa marcação antes de definir a nova.

```bash
oc patch storageclass storage-virt-antiga \
  --type=merge \
  -p '{
    "metadata": {
      "annotations": {
        "storageclass.kubevirt.io/is-default-virt-class": "false"
      }
    }
  }'
```

A documentação recomenda manter somente uma StorageClass padrão para cada finalidade.

> **Cuidado em produção:** alterações na StorageClass padrão podem afetar o gerenciamento das boot sources do OpenShift Virtualization. A documentação informa que as boot sources existentes são atualizadas automaticamente quando o padrão é alterado.

Para ambientes HCP, recomendo especificar explicitamente as classes dos discos dos workers, do etcd e dos mapeamentos CSI durante o provisionamento. Isso reduz a dependência de padrões implícitos do Management Cluster.

---

## 6. StorageProfile — O conhecimento que o CDI possui sobre o storage

O `StorageProfile` é um recurso particularmente importante no OpenShift Virtualization.

Ele pertence ao API Group do Containerized Data Importer (CDI).

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: StorageProfile
```

Seu objetivo é permitir que o CDI conheça os parâmetros recomendados para provisionar volumes utilizando determinada StorageClass.

### 6.1. Por que precisamos de um StorageProfile?

Considere uma solicitação de criação de um disco de 120 GiB para uma VM.

Essa solicitação pode informar a StorageClass e a capacidade desejada, mas omitir determinadas características.

Por exemplo:

- O volume deve ser `Block` ou `Filesystem`?
- Deve utilizar `ReadWriteOnce` ou `ReadWriteMany`?
- Qual configuração é apropriada para o provisionador?

O StorageProfile permite preencher parâmetros padrão quando eles não estão explicitamente definidos no DataVolume.

```mermaid
flowchart TD
    DV["DataVolume<br/>120 GiB"]
    SC["StorageClass<br/>storage-virt"]
    PROFILE["StorageProfile<br/>storage-virt"]

    CDI["Containerized Data Importer"]

    PVC["PersistentVolumeClaim<br/>120 GiB<br/>RWX + Block"]

    CSI["CSI Driver"]
    PV["PersistentVolume"]

    DV --> CDI
    SC --> CDI
    PROFILE --> CDI

    CDI --> PVC
    PVC --> CSI
    CSI --> PV
```

### 6.2. StorageClass versus StorageProfile

| Característica | StorageClass | StorageProfile |
|---|---|---|
| API Group | `storage.k8s.io` | `cdi.kubevirt.io` |
| Componente associado | Kubernetes e CSI | CDI |
| Define o provisionador | Sim | Não |
| Define parâmetros do backend | Sim | Não substitui os parâmetros do CSI |
| Define preferências de volume para o CDI | Indiretamente | Sim |
| Pode informar modos de acesso recomendados | Não diretamente como padrão de PVC do CDI | Sim |
| Pode definir estratégia padrão de clonagem | Não diretamente para o CDI | Sim |

### 6.3. Consultando os StorageProfiles

```bash
oc get storageprofile
```

Ou:

```bash
oc get storageprofiles
```

Para consultar um perfil específico:

```bash
oc get storageprofile storage-virt -o yaml
```

Exemplo ilustrativo simplificado:

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: StorageProfile
metadata:
  name: storage-virt

spec: {}

status:
  storageClass: storage-virt
  provisioner: exemplo.csi.storage.com

  claimPropertySets:
    - accessModes:
        - ReadWriteMany
      volumeMode: Block

    - accessModes:
        - ReadWriteOnce
      volumeMode: Filesystem
```

Nesse exemplo, o perfil apresenta combinações conhecidas para a classe de armazenamento.

Os campos mais relevantes são:

| Campo | Significado |
|---|---|
| `metadata.name` | StorageClass correspondente |
| `spec.claimPropertySets` | Configurações personalizadas pelo administrador |
| `status.claimPropertySets` | Combinações identificadas e disponibilizadas pelo CDI |
| `status.provisioner` | Provisionador associado |
| `status.storageClass` | StorageClass correspondente |

### 6.4. Obtendo um inventário dos perfis

```bash
oc get storageprofile -o json | jq -r '
  .items[] |
  .metadata.name as $sc |
  (.status.claimPropertySets // [])[] |
  [
    $sc,
    (.accessModes | join(",")),
    .volumeMode
  ] | @tsv
'
```

Exemplo ilustrativo:

```text
storage-virt       ReadWriteMany   Block
storage-virt       ReadWriteOnce   Filesystem
storage-general    ReadWriteOnce   Filesystem
storage-shared     ReadWriteMany   Filesystem
```

Esse comando é uma boa forma de iniciar a avaliação da infraestrutura disponível para virtualização.

### 6.5. Quando o CDI não reconhece o provisionador

A documentação informa que uma seção `status` vazia em um StorageProfile pode indicar que o CDI não reconhece o provisionador.

Exemplo:

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: StorageProfile
metadata:
  name: storage-externo

spec: {}

status: {}
```

Nesse cenário, pode ser necessário configurar explicitamente os parâmetros do perfil.

Isso é particularmente relevante em ambientes que utilizam soluções corporativas de storage com drivers CSI de terceiros.

### 6.6. Personalizando um StorageProfile

Primeiro, é necessário confirmar que o backend e o driver CSI realmente suportam a combinação desejada.

Depois, podemos editar o recurso:

```bash
oc edit storageprofile storage-virt
```

Exemplo de configuração personalizada para uma classe previamente validada com RWX Block:

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: StorageProfile
metadata:
  name: storage-virt

spec:
  claimPropertySets:
    - accessModes:
        - ReadWriteMany
      volumeMode: Block
```

> **Atenção:** configurar `ReadWriteMany` e `Block` no StorageProfile não adiciona essas capacidades ao backend. Uma configuração incompatível pode causar falhas de provisionamento.

A documentação também alerta que, quando um DataVolume omite atributos necessários e esses atributos não estão disponíveis no StorageProfile, o PVC correspondente pode não ser criado.

Esse comportamento será importante na próxima aula, quando estudaremos o CDI e os DataVolumes.

---

## 7. PersistentVolumeClaim — Representação do disco da VM

No OpenShift Virtualization, um disco persistente pode ser disponibilizado para uma máquina virtual utilizando um PVC.

Considere o seguinte exemplo didático.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: vm-rhel-9-rootdisk
  namespace: virt-lab

spec:
  storageClassName: storage-virt

  accessModes:
    - ReadWriteMany

  volumeMode: Block

  resources:
    requests:
      storage: 120Gi
```

### 7.1. Entendendo a configuração

| Campo | Valor | Finalidade |
|---|---|---|
| `storageClassName` | `storage-virt` | Seleciona a classe de armazenamento |
| `accessModes` | `ReadWriteMany` | Solicita acesso compartilhado entre nodes |
| `volumeMode` | `Block` | Solicita um dispositivo de bloco |
| `storage` | `120Gi` | Solicita a capacidade do volume |

Esse PVC representa uma solicitação de armazenamento.

A simples criação desse recurso não instala um sistema operacional no disco.

Para transformar esse armazenamento em um disco inicializável, precisamos de um processo de preparação, importação ou clonagem da imagem.

É justamente nesse ponto que entra o CDI, assunto da Aula 05.

### 7.2. Associação do PVC à VM

O trecho abaixo representa parte da configuração de uma VM utilizando um PVC existente.

```yaml
spec:
  template:
    spec:
      domain:
        devices:
          disks:
            - name: rootdisk
              disk:
                bus: virtio

      volumes:
        - name: rootdisk
          persistentVolumeClaim:
            claimName: vm-rhel-9-rootdisk
```

Observe a ligação entre os dois campos.

```yaml
disks:
  - name: rootdisk
```

```yaml
volumes:
  - name: rootdisk
```

O primeiro descreve o dispositivo apresentado à máquina virtual.

O segundo informa a origem do armazenamento associado ao dispositivo.

```mermaid
flowchart LR
    subgraph VM["VirtualMachine"]
        DISK["Disco virtual<br/>rootdisk"]
        VOL["Volume<br/>rootdisk"]

        DISK --> VOL
    end

    VOL --> PVC["PVC<br/>vm-rhel-9-rootdisk"]
    PVC --> PV["PersistentVolume"]
    PV --> BACKEND["Storage Backend"]
```

### 7.3. Consultando os discos persistentes

```bash
oc get pvc -n virt-lab
```

Exemplo:

```text
NAME                 STATUS   CAPACITY   ACCESS MODES   STORAGECLASS
vm-rhel-9-rootdisk   Bound    120Gi      RWX            storage-virt
```

Uma consulta mais completa:

```bash
oc get pvc -n virt-lab \
  -o custom-columns='NAME:.metadata.name,STATUS:.status.phase,CLASS:.spec.storageClassName,ACCESS:.spec.accessModes,MODE:.spec.volumeMode,SIZE:.status.capacity.storage'
```

Exemplo:

```text
NAME                 STATUS   CLASS          ACCESS           MODE    SIZE
vm-rhel-9-rootdisk   Bound    storage-virt   [ReadWriteMany]  Block   120Gi
```

Para consultar o PV associado:

```bash
oc get pvc vm-rhel-9-rootdisk \
  -n virt-lab \
  -o jsonpath='{.spec.volumeName}{"\n"}'
```

Depois:

```bash
oc describe pv <nome-do-pv>
```

Essa sequência permite acompanhar a relação completa entre a VM e o armazenamento provisionado.

---

## 8. VolumeMode — Block versus Filesystem

Chegamos a uma das diferenças mais importantes para quem já administra PVCs em ambientes OpenShift tradicionais.

O campo `volumeMode` determina como o armazenamento será apresentado ao consumidor.

Os dois modos que precisamos compreender são:

- `Filesystem`
- `Block`

### 8.1. Filesystem

```yaml
volumeMode: Filesystem
```

Nesse modo, o armazenamento é disponibilizado como um sistema de arquivos.

Quando utilizado para armazenar discos de uma VM, existem camadas adicionais entre o sistema operacional convidado e o backend.

```mermaid
flowchart TB
    A["Aplicação dentro da VM"]
    B["Filesystem do sistema operacional convidado"]
    C["Disco virtual"]
    D["QEMU"]
    E["Arquivo de imagem do disco"]
    F["Filesystem do volume de infraestrutura"]
    G["Storage Backend"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G

    style E fill:#fef3c7,stroke:#d97706,color:#000
    style F fill:#fef3c7,stroke:#d97706,color:#000
```

O disco virtual pode ser armazenado como um arquivo dentro do sistema de arquivos disponibilizado pelo volume.

Isso introduz camadas adicionais de armazenamento e uma necessidade de considerar a sobrecarga do sistema de arquivos.

### 8.2. Block

```yaml
volumeMode: Block
```

Nesse modo, o volume é disponibilizado como um dispositivo de bloco bruto.

A máquina virtual utiliza o dispositivo por meio de sua camada de virtualização.

```mermaid
flowchart TB
    A["Aplicação dentro da VM"]
    B["Filesystem do sistema operacional convidado"]
    C["Disco virtual"]
    D["QEMU"]
    E["Dispositivo de bloco"]
    F["Storage Backend"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    style E fill:#dcfce7,stroke:#16a34a,color:#000
```

A documentação do OpenShift Virtualization 4.22 recomenda o modo Block porque ele apresenta desempenho significativamente melhor para discos de máquinas virtuais.

O motivo está relacionado à eliminação de camadas adicionais, como o sistema de arquivos intermediário e o arquivo de imagem do disco.

### 8.3. Comparação

| Característica | Filesystem | Block |
|---|---|---|
| Apresentação ao consumidor | Sistema de arquivos | Dispositivo de bloco |
| Armazenamento do disco virtual | Arquivo de imagem | Dispositivo de bloco |
| Camadas intermediárias | Mais | Menos |
| Overhead de filesystem na infraestrutura | Presente | Evitado nessa camada |
| Recomendação para discos de VMs | Alternativa conforme backend | Preferencial |
| Pode suportar RWX | Depende do CSI | Depende do CSI |
| Pode suportar Live Migration | Sim, com requisitos atendidos | Sim, com requisitos atendidos |

### 8.4. Block significa que o RHCOS não terá filesystem?

Não.

Essa é uma distinção fundamental.

O `volumeMode: Block` refere-se à forma como o armazenamento é apresentado pela infraestrutura à camada de virtualização.

Dentro da VM, o sistema operacional continua administrando suas partições e sistemas de arquivos.

```mermaid
flowchart TB
    subgraph GUEST["Worker virtual RHCOS"]
        FS["Filesystem do RHCOS"]
        PART["Partições"]
        DISK["Disco virtual"]

        FS --> PART
        PART --> DISK
    end

    DISK --> QEMU["QEMU"]

    subgraph MGMT["Management Cluster"]
        PVC["PVC — volumeMode: Block"]
        PV["PersistentVolume"]

        PVC --> PV
    end

    QEMU --> PVC
    PV --> STORAGE["Storage físico"]
```

Portanto, é perfeitamente possível possuir um PVC Block no Management Cluster e um sistema de arquivos convencional dentro da VM.

---

## 9. AccessModes — RWO versus RWX

O campo `accessModes` representa outra dimensão da configuração de armazenamento.

Enquanto `volumeMode` determina como o volume é apresentado, `accessModes` determina as possibilidades de acesso ao volume.

### 9.1. ReadWriteOnce — RWO

```yaml
accessModes:
  - ReadWriteOnce
```

Permite que o volume seja utilizado em modo de leitura e escrita por um único node de cada vez.

```mermaid
flowchart TB
    N1["worker-0"]
    N2["worker-1"]
    N3["worker-2"]

    PVC["PVC RWO"]

    N1 -->|"Leitura e escrita"| PVC
    N2 -.->|"Sem acesso simultâneo"| PVC
    N3 -.->|"Sem acesso simultâneo"| PVC

    style N1 fill:#dcfce7,stroke:#16a34a,color:#000
    style N2 fill:#eeeeee,stroke:#999999,color:#555
    style N3 fill:#eeeeee,stroke:#999999,color:#555
```

É importante lembrar que `ReadWriteOnce` se refere ao node, e não necessariamente a um único Pod.

Uma VM pode executar normalmente com um volume RWO.

A limitação relevante surge quando precisamos realizar Live Migration entre diferentes servidores físicos.

### 9.2. ReadWriteMany — RWX

```yaml
accessModes:
  - ReadWriteMany
```

Permite que o volume seja disponibilizado para leitura e escrita por múltiplos nodes.

```mermaid
flowchart TB
    N1["worker-0"]
    N2["worker-1"]
    N3["worker-2"]

    PVC["PVC RWX"]

    N1 -->|"Acesso compartilhado"| PVC
    N2 -->|"Acesso compartilhado"| PVC
    N3 -->|"Acesso compartilhado"| PVC

    style PVC fill:#dcfce7,stroke:#16a34a,color:#000
```

Essa capacidade permite que os servidores de origem e destino tenham acesso ao armazenamento necessário durante uma Live Migration.

### 9.3. Comparação operacional

| Característica | RWO | RWX |
|---|---|---|
| Escrita simultânea por múltiplos nodes | Não | Sim |
| Execução convencional de VM | Sim | Sim |
| Live Migration de VM com esse PVC | Não | Sim, atendidos os demais requisitos |
| Utilização como root disk de worker HCP migrável | Inadequado | Recomendado |
| Mapeamento de infraestrutura pelo KubeVirt CSI 4.22 | Não atende ao requisito documentado | Atende ao requisito de acesso |

### 9.4. RWX significa que duas VMs podem utilizar livremente o mesmo disco?

Não devemos interpretar a capacidade RWX dessa forma.

Ela permite o acesso compartilhado disponibilizado pelo backend.

A consistência dos dados depende também de como os consumidores coordenam as operações de escrita.

No caso de uma Live Migration, o mecanismo de virtualização coordena a transição da execução entre origem e destino.

Isso não equivale a autorizar dois sistemas operacionais independentes a escreverem simultaneamente no mesmo disco de sistema operacional.

> **Cuidado:** não utilize a capacidade RWX como justificativa para associar indiscriminadamente o mesmo disco de boot a máquinas virtuais diferentes.

---

## 10. Combinando Block, Filesystem, RWO e RWX

Um erro comum durante o planejamento é tratar `Block` como sinônimo de RWO e `Filesystem` como sinônimo de RWX.

São características independentes.

Dependendo do backend e do provisionador CSI, podemos encontrar diferentes combinações.

| AccessMode | VolumeMode | Execução de VM | Live Migration pelo critério de storage | Avaliação para HCP |
|---|---|---|---|---|
| RWO | Filesystem | Sim | Não | Inadequado para workers migráveis |
| RWO | Block | Sim | Não | Bom potencial de desempenho, com restrição de mobilidade |
| RWX | Filesystem | Sim | Sim | Possível, com overhead adicional |
| **RWX** | **Block** | **Sim** | **Sim** | **Combinação preferencial** |

Todas as combinações dependem do suporte efetivo do driver CSI e do backend.

### 10.1. Matriz de decisão

```mermaid
flowchart TD
    START["Avaliação da StorageClass"]

    RWX{"Suporta RWX?"}
    BLOCK{"Suporta Block com RWX?"}

    A["Sem suporte à Live Migration<br/>para VMs com esse PVC"]
    B["RWX + Filesystem<br/>Avaliar desempenho e overhead"]
    C["RWX + Block<br/>Combinação preferencial"]

    START --> RWX

    RWX -->|Não| A
    RWX -->|Sim| BLOCK

    BLOCK -->|Não| B
    BLOCK -->|Sim| C

    style A fill:#fee2e2,stroke:#dc2626,color:#000
    style B fill:#fef3c7,stroke:#d97706,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
```

Para a arquitetura que estamos estudando, a pergunta que precisamos fazer ao fabricante da solução de storage é bastante específica.

> O driver CSI suporta provisionamento dinâmico de PVCs com `accessModes: ReadWriteMany` e `volumeMode: Block` simultaneamente, em uma configuração suportada para OpenShift Virtualization 4.22?

Essa pergunta é mais relevante do que simplesmente perguntar se a solução oferece storage compartilhado.

---

## 11. Exemplo com OpenShift Data Foundation — Ceph RBD versus CephFS

A documentação oficial de virtualização utiliza o OpenShift Data Foundation como exemplo e recomenda volumes Ceph RBD em preferência a CephFS para armazenamento de discos de VMs.

### 11.1. Ceph RBD

O Ceph RBD fornece armazenamento orientado a dispositivos de bloco.

Em uma configuração compatível, permite utilizar a combinação desejada para os discos das VMs.

```yaml
accessModes:
  - ReadWriteMany

volumeMode: Block
```

### 11.2. CephFS

O CephFS disponibiliza um sistema de arquivos compartilhado.

Uma configuração típica pode utilizar:

```yaml
accessModes:
  - ReadWriteMany

volumeMode: Filesystem
```

### 11.3. Comparação para virtualização

| Característica | Ceph RBD | CephFS |
|---|---|---|
| Natureza do armazenamento | Bloco | Sistema de arquivos |
| Modo preferencial para o exemplo | Block | Filesystem |
| RWX para virtualização | Conforme suporte do CSI em Block | Conforme suporte do CSI em Filesystem |
| Arquivo intermediário de disco em modo Filesystem | Evitado no modo Block | Presente |
| Recomendação para discos de VMs | Preferencial | Alternativa |

Um ponto importante é que possuir uma solução de armazenamento distribuído não significa que todos os formatos de consumo terão o mesmo desempenho.

A escolha do modo de volume continua sendo relevante mesmo quando as StorageClasses utilizam uma infraestrutura física comum.

---

## 12. Storage compartilhado e Live Migration

A Live Migration permite transferir a execução de uma VM entre servidores físicos durante operações planejadas de manutenção.

Esse será um recurso fundamental para atualizar e administrar nosso Management Cluster sem provocar indisponibilidade desnecessária dos workers dos Hosted Clusters.

### 12.1. Estado inicial

Considere um worker virtual executando no servidor físico `worker-0`.

```mermaid
flowchart TB
    subgraph A["worker-0 — rack-a"]
        VM["Worker VM<br/>hc-prod-01"]
        POD["virt-launcher origem"]

        VM --> POD
    end

    subgraph B["worker-2 — rack-b"]
        FREE["Capacidade disponível"]
    end

    PVC["PVC RWX + Block<br/>Root Disk"]
    STORAGE["Storage compartilhado"]

    POD --> PVC
    PVC --> STORAGE
```

### 12.2. Durante a Live Migration

O destino precisa acessar o mesmo armazenamento utilizado pela VM de origem.

```mermaid
flowchart TB
    subgraph A["worker-0 — Origem"]
        SOURCE["virt-launcher origem"]
    end

    subgraph B["worker-2 — Destino"]
        TARGET["virt-launcher destino"]
    end

    SOURCE -->|"Transferência de memória<br/>e estado de execução"| TARGET

    SOURCE --> ROOT["PVC RWX<br/>Root Disk"]
    TARGET --> ROOT

    SOURCE --> DATA["PVC RWX<br/>Disco adicional"]
    TARGET --> DATA

    ROOT --> STORAGE["Storage compartilhado"]
    DATA --> STORAGE

    style SOURCE fill:#fef3c7,stroke:#d97706,color:#000
    style TARGET fill:#dcfce7,stroke:#16a34a,color:#000
```

Na arquitetura com armazenamento compartilhado, a origem e o destino podem acessar os mesmos discos durante a transição.

Isso permite que o processo de migração se concentre na transferência do estado de execução da máquina virtual.

### 12.3. Após a Live Migration

```mermaid
flowchart TB
    subgraph A["worker-0 — Origem"]
        FREE["Servidor liberado<br/>para manutenção"]
    end

    subgraph B["worker-2 — Destino"]
        VM["Worker VM<br/>hc-prod-01"]
        POD["virt-launcher destino"]

        VM --> POD
    end

    POD --> ROOT["PVC RWX<br/>Root Disk"]
    POD --> DATA["PVC RWX<br/>Disco adicional"]

    ROOT --> STORAGE["Storage compartilhado"]
    DATA --> STORAGE
```

Os discos persistentes continuam disponíveis no backend compartilhado.

### 12.4. Por que RWO impede essa operação?

Com RWO, o volume não atende ao requisito de acesso simultâneo pelos nodes de origem e destino.

```mermaid
flowchart TB
    SOURCE["worker-0<br/>virt-launcher origem"]
    TARGET["worker-2<br/>virt-launcher destino"]

    PVC["PVC RWO"]

    SOURCE -->|"Volume em utilização"| PVC
    TARGET -.->|"Acesso simultâneo indisponível"| PVC

    FAIL["Live Migration inviável"]

    TARGET --> FAIL

    style FAIL fill:#fee2e2,stroke:#dc2626,color:#000
```

A documentação oficial estabelece que VMs com volumes RWO não podem realizar Live Migration.

### 12.5. Todos os discos precisam ser compartilhados

Considere uma VM com três discos.

| Disco | AccessMode | VolumeMode |
|---|---|---|
| Root disk | RWX | Block |
| Disco de dados 01 | RWX | Block |
| Disco de dados 02 | RWO | Block |

Essa VM não atende aos requisitos de armazenamento para Live Migration.

O disco adicional RWO é suficiente para impedir a operação.

Esse detalhe terá consequências importantes na arquitetura HCP, porque uma aplicação executada dentro de um Hosted Cluster pode ocasionar a associação de novos volumes ao worker virtual.

### 12.6. RWX é suficiente para garantir Live Migration?

Não.

A documentação do OpenShift Virtualization 4.22 também estabelece outros requisitos.

| Requisito | Motivo |
|---|---|
| Storage compartilhado RWX | Acesso aos discos pela origem e pelo destino |
| CPU compatível | Execução da mesma VM no servidor de destino |
| Memória disponível | Capacidade para acomodar a VM migrada |
| Banda de rede suficiente | Transferência do estado de execução |
| Ausência de dispositivos incompatíveis | Evitar impedimentos de mobilidade, como determinados dispositivos passthrough |
| Scheduling compatível | Existência de um destino elegível |

Portanto, a homologação do storage representa uma parte da validação de Live Migration.

Estudaremos a operação completa na Aula 09.

---

## 13. Arquitetura específica de storage para Hosted Control Planes

Agora vamos aplicar os conceitos anteriores à arquitetura que será efetivamente utilizada no projeto.

O HyperShift permite configurar separadamente o armazenamento de três finalidades.

| Finalidade | Parâmetro do `hcp` |
|---|---|
| Discos de sistema operacional dos workers | `--root-volume-storage-class` |
| Persistência do etcd | `--etcd-storage-class` |
| Mapeamento das StorageClasses para aplicações | `--infra-storage-class-mapping` |

Esses parâmetros permitem controlar explicitamente quais classes serão utilizadas durante a criação de um Hosted Cluster.

### 13.1. Root volume dos workers

Cada worker virtual precisa de um disco que hospede seu sistema operacional.

Para selecionar a StorageClass correspondente:

```bash
--root-volume-storage-class=storage-virt
```

Em nosso projeto, a classe escolhida deverá atender preferencialmente à seguinte combinação:

```yaml
accessModes:
  - ReadWriteMany

volumeMode: Block
```

Arquitetura simplificada:

```mermaid
flowchart TB
    NP["NodePool<br/>3 replicas"]

    VM1["Worker VM 01"]
    VM2["Worker VM 02"]
    VM3["Worker VM 03"]

    PVC1["Root PVC 01"]
    PVC2["Root PVC 02"]
    PVC3["Root PVC 03"]

    SC["StorageClass<br/>storage-virt"]

    NP --> VM1
    NP --> VM2
    NP --> VM3

    VM1 --> PVC1
    VM2 --> PVC2
    VM3 --> PVC3

    PVC1 --> SC
    PVC2 --> SC
    PVC3 --> SC

    SC --> BACKEND["Storage RWX + Block"]
```

Nesse cenário, cada VM possui seu próprio disco de sistema operacional.

O acesso RWX existe para permitir a mobilidade de cada VM entre os nodes físicos.

### 13.2. Storage do etcd

O etcd dos Hosted Clusters possui uma finalidade diferente dos discos dos workers.

Seus volumes atendem aos componentes do control plane hospedados no Management Cluster.

O parâmetro correspondente é:

```bash
--etcd-storage-class=storage-etcd
```

```mermaid
flowchart TB
    subgraph HCP["Hosted Control Plane"]
        E1["etcd-0"]
        E2["etcd-1"]
        E3["etcd-2"]

        P1["PVC etcd-0"]
        P2["PVC etcd-1"]
        P3["PVC etcd-2"]

        E1 --> P1
        E2 --> P2
        E3 --> P3
    end

    SC["StorageClass storage-etcd"]

    P1 --> SC
    P2 --> SC
    P3 --> SC

    SC --> STORAGE["Backend de armazenamento"]
```

O requisito de RWX utilizado para a Live Migration dos workers virtuais não deve ser automaticamente aplicado aos PVCs do etcd.

São consumidores diferentes, com requisitos distintos.

Para o etcd, precisamos priorizar principalmente:

- Baixa latência.
- Estabilidade de escrita.
- Disponibilidade.
- Persistência.
- Distribuição adequada dos componentes e do armazenamento.
- Capacidade de recuperação.

A documentação consultada para esta aula confirma a possibilidade de selecionar uma StorageClass específica para o etcd, mas não estabelece, nesse procedimento, um valor único de latência ou dimensionamento aplicável a todos os projetos.

### 13.3. Separação recomendada

Uma proposta inicial de organização seria:

| StorageClass | Consumidor | Característica desejada |
|---|---|---|
| `storage-virt` | Root disks das VMs | RWX Block |
| `storage-etcd` | etcd dos Hosted Clusters | Baixa latência e alta disponibilidade |
| `storage-hcp-apps` | Volumes mapeados pelo KubeVirt CSI | Preferencialmente RWX Block |
| `storage-general` | Workloads convencionais do Management Cluster | Conforme necessidade |

Essa separação é uma recomendação de projeto. Não existe uma obrigatoriedade de possuir quatro backends ou quatro StorageClasses diferentes.

Também é importante observar que StorageClasses distintas utilizando o mesmo backend físico podem compartilhar o mesmo domínio de falha e disputar os mesmos recursos de desempenho.

---

## 14. KubeVirt CSI — Storage para as aplicações dos Hosted Clusters

Este é provavelmente o conceito mais importante desta aula para nossa arquitetura HCP.

Até aqui estudamos como o Management Cluster disponibiliza armazenamento para as máquinas virtuais.

Agora precisamos compreender como uma aplicação executada dentro de um Hosted Cluster obtém um volume persistente.

### 14.1. O problema arquitetural

Considere um Hosted Cluster chamado `hc-prod-01`.

Dentro dele, uma aplicação PostgreSQL solicita um PVC de 100 GiB.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
  namespace: banco-dados

spec:
  storageClassName: storage-prod

  accessModes:
    - ReadWriteOnce

  volumeMode: Filesystem

  resources:
    requests:
      storage: 100Gi
```

A aplicação conhece a API do Hosted Cluster.

O backend de armazenamento está integrado ao Management Cluster.

Precisamos de um mecanismo que permita relacionar essas duas camadas.

Essa é uma das funções do **KubeVirt CSI**.

### 14.2. Arquitetura do KubeVirt CSI

```mermaid
flowchart TB
    subgraph GUEST["Hosted Cluster — hc-prod-01"]

        APP["Pod PostgreSQL"]

        GPVC["PVC postgres-data<br/>100 GiB<br/>RWO Filesystem"]

        GSC["StorageClass storage-prod"]

        GCSI["KubeVirt CSI"]

        APP --> GPVC
        GPVC --> GSC
        GSC --> GCSI

    end

    subgraph MGMT["Management Cluster"]

        MAP["Mapeamento de StorageClasses"]

        ISC["StorageClass storage-hcp-apps"]

        IPVC["Volume de infraestrutura<br/>RWX Block"]

        ICSI["CSI da infraestrutura"]

        VM["Worker virtual"]

        MAP --> ISC
        ISC --> IPVC
        IPVC --> ICSI

        IPVC -->|"Disco disponibilizado"| VM

    end

    GCSI --> MAP

    ICSI --> BACKEND["Storage compartilhado"]

    VM -.->|"Executa"| APP

    style GPVC fill:#dbeafe,stroke:#2563eb,color:#000
    style IPVC fill:#dcfce7,stroke:#16a34a,color:#000
```

O diagrama representa o fluxo lógico de provisionamento, abstraindo os recursos intermediários da implementação CSI.

### 14.3. Mapeamento de StorageClasses

A documentação oficial permite mapear uma StorageClass da infraestrutura para uma StorageClass disponibilizada dentro do Hosted Cluster.

Por exemplo:

```bash
--infra-storage-class-mapping=storage-hcp-apps/storage-prod
```

A interpretação é:

| Elemento | Valor |
|---|---|
| StorageClass do Management Cluster | `storage-hcp-apps` |
| StorageClass exposta ao Hosted Cluster | `storage-prod` |

Também é possível utilizar esse argumento múltiplas vezes durante a criação do Hosted Cluster.

Exemplo conceitual de parâmetros que utilizaremos futuramente:

```bash
--root-volume-storage-class=storage-virt \
--etcd-storage-class=storage-etcd \
--infra-storage-class-mapping=storage-hcp-apps/storage-prod \
--infra-storage-class-mapping=storage-premium/storage-premium
```

Esse trecho representa somente os parâmetros relacionados ao armazenamento. O comando completo de criação do Hosted Cluster será estudado na Fase 4.

---

## 15. Por que uma aplicação RWO precisa de RWX na infraestrutura?

Essa é uma dúvida natural e merece uma explicação detalhada.

Considere a seguinte configuração.

### Dentro do Hosted Cluster

```yaml
accessModes:
  - ReadWriteOnce

volumeMode: Filesystem
```

### Na infraestrutura do Management Cluster

```yaml
accessModes:
  - ReadWriteMany

volumeMode: Block
```

À primeira vista, pode parecer contraditório.

Entretanto, estamos tratando de dois níveis diferentes de armazenamento.

### 15.1. Perspectiva do Hosted Cluster

A aplicação precisa que o volume seja utilizado por um worker virtual de cada vez.

O Hosted Cluster oferece a semântica RWO solicitada pela aplicação.

### 15.2. Perspectiva do Management Cluster

O worker virtual pode precisar migrar entre dois servidores físicos.

Durante a Live Migration, ambos os servidores precisam acessar o armazenamento relacionado à VM.

Portanto, na camada de infraestrutura, o volume precisa atender aos requisitos de compartilhamento necessários para a mobilidade da máquina virtual.

```mermaid
flowchart TB
    subgraph HC["Hosted Cluster"]
        APP["PostgreSQL"]
        PVC["PVC da aplicação<br/>RWO + Filesystem"]

        APP --> PVC
    end

    subgraph MGMT["Management Cluster"]

        subgraph N1["worker-0 físico"]
            VM1["Worker virtual<br/>Origem"]
        end

        subgraph N2["worker-2 físico"]
            VM2["Worker virtual<br/>Destino da migração"]
        end

        SHARED["Volume da infraestrutura<br/>RWX + Block"]

        VM1 --> SHARED
        VM2 --> SHARED

        VM1 -->|"Live Migration"| VM2

    end

    PVC -.->|"KubeVirt CSI"| SHARED

    SHARED --> STORAGE["Backend compartilhado"]
```

> **Conclusão operacional:** uma aplicação pode solicitar RWO dentro do Hosted Cluster e, ao mesmo tempo, depender de RWX na infraestrutura do Management Cluster para preservar a capacidade de Live Migration do worker virtual.

Essa é uma das principais diferenças em relação à administração de storage em um cluster OpenShift convencional.

---

## 16. Capacidades e limitações do KubeVirt CSI no OpenShift 4.22

A documentação oficial do OpenShift 4.22 estabelece que o KubeVirt CSI suporta o mapeamento de StorageClasses de infraestrutura capazes de oferecer acesso RWX.

Também apresenta as capacidades resultantes dentro do Hosted Cluster.

### 16.1. Matriz de compatibilidade

| Infraestrutura | Capacidade no Hosted Cluster | Live Migration |
|---|---|---|
| RWX Block | RWO Block | Suportada pelo critério de storage |
| RWX Block | RWO Filesystem | Suportada pelo critério de storage |
| RWX Block | RWX Block | Suportada pelo critério de storage |
| RWX Filesystem | RWO Block ou Filesystem | Suportada, com consideração de desempenho |
| RWX Filesystem | RWX Block | Suportada, com consideração de desempenho |
| RWO Block | Cenários RWO descritos na matriz oficial | Não suportada |
| RWO Filesystem | Cenários RWO descritos na matriz oficial | Não suportada |

Embora a tabela oficial descreva o comportamento de infraestrutura RWO, a mesma documentação restringe o mapeamento suportado pelo KubeVirt CSI a classes com capacidade RWX. Portanto, não devemos projetar novos mapeamentos HCP utilizando uma classe exclusivamente RWO.

### 16.2. Limitação importante — RWX Filesystem dentro do Hosted Cluster

A solução básica com KubeVirt CSI disponibiliza as seguintes capacidades documentadas:

- RWO Block.
- RWO Filesystem.
- RWX Block.
- Snapshots, conforme configuração.
- Clonagem CSI.

Observe que RWX Block e RWX Filesystem são necessidades distintas.

A capacidade de fornecer RWX Block não significa que a aplicação terá um sistema de arquivos compartilhado do tipo RWX Filesystem.

Considere as seguintes aplicações.

| Aplicação | Necessidade | KubeVirt CSI básico |
|---|---|---|
| PostgreSQL com volume RWO | RWO Filesystem | Atende ao modelo documentado |
| Aplicação que consome dispositivo de bloco | RWO Block | Atende |
| Aplicação especializada em bloco compartilhado | RWX Block | Atende ao modelo documentado |
| Aplicação com filesystem compartilhado entre réplicas | RWX Filesystem | Exige avaliação de solução adicional |

A documentação apresenta o OpenShift Data Foundation como uma opção para cenários que necessitam de capacidades ampliadas, incluindo RWX File.

### 16.3. Alternativas arquiteturais documentadas

| Arquitetura | Características |
|---|---|
| KubeVirt CSI | Integra o storage da infraestrutura ao Hosted Cluster e atende aos requisitos básicos documentados |
| ODF em modo externo | Utiliza um Red Hat Ceph Storage independente e possui menor footprint no cluster consumidor |
| ODF em modo interno | Possui maior footprint e oferece um ambiente autocontido com capacidades ampliadas |

Essa decisão deve considerar os requisitos reais das aplicações que serão hospedadas.

Não precisamos aprofundar a instalação do ODF neste momento, mas precisamos identificar antecipadamente se algum Hosted Cluster exigirá capacidades que ultrapassam as disponibilizadas pelo KubeVirt CSI básico.

---

## 17. Validando a capacidade de Live Migration dos workers HCP

O OpenShift 4.22 disponibiliza uma condição específica no recurso `NodePool` que permite identificar se os workers KubeVirt atendem aos requisitos de Live Migration.

A condição é:

```text
KubeVirtNodesLiveMigratable
```

Essa será uma das verificações mais importantes após o provisionamento dos Hosted Clusters.

### 17.1. Consultando o NodePool

Após a criação de um Hosted Cluster, poderemos consultar:

```bash
oc get nodepool -A
```

Exemplo ilustrativo:

```text
NAMESPACE   NAME                CLUSTER       DESIRED NODES
clusters    hc-prod-01-workers  hc-prod-01    3
```

Para visualizar a condição de migração:

```bash
oc get nodepool hc-prod-01-workers \
  -n clusters \
  -o json | jq '
    .status.conditions[]
    | select(
        .type == "KubeVirtNodesLiveMigratable"
      )
  '
```

### 17.2. Resultado saudável

Exemplo baseado na condição apresentada pela documentação oficial:

```yaml
type: KubeVirtNodesLiveMigratable
status: "True"
reason: AsExpected
message: All is well
```

Isso indica que os workers avaliados atendem aos requisitos de migrabilidade verificados pelo NodePool.

### 17.3. Resultado com problema de armazenamento

```yaml
type: KubeVirtNodesLiveMigratable
status: "False"
reason: DisksNotLiveMigratable
message: |
  3 of 3 machines are not live migratable
```

A documentação apresenta como causa um PVC que não possui armazenamento compartilhado.

Nesse cenário, devemos identificar as VMIs e os respectivos discos.

```bash
oc get vmi -A -o wide
```

```bash
oc get pvc -A \
  -o custom-columns='NS:.metadata.namespace,PVC:.metadata.name,CLASS:.spec.storageClassName,ACCESS:.spec.accessModes,MODE:.spec.volumeMode'
```

Posteriormente, devemos relacionar os volumes encontrados com a configuração de cada máquina virtual.

### 17.4. Impacto durante um upgrade do Management Cluster

Considere o seguinte cenário.

```mermaid
flowchart TD
    UPDATE["Upgrade do Management Cluster"]
    DRAIN["Manutenção de um node físico"]

    CHECK{"Workers virtuais<br/>são migráveis?"}

    MIG["Live Migration para outros nodes"]
    PROBLEM["Necessidade de tratar VMs<br/>não migráveis"]

    OK["Manutenção com menor impacto"]
    IMPACT["Risco de interrupção<br/>dos workers virtuais"]

    UPDATE --> DRAIN
    DRAIN --> CHECK

    CHECK -->|Sim| MIG
    CHECK -->|Não| PROBLEM

    MIG --> OK
    PROBLEM --> IMPACT

    style OK fill:#dcfce7,stroke:#16a34a,color:#000
    style IMPACT fill:#fee2e2,stroke:#dc2626,color:#000
```

A documentação destaca que a ausência de Live Migration afeta a capacidade de atualizar a infraestrutura que hospeda as VMs KubeVirt.

Por isso, a condição `KubeVirtNodesLiveMigratable` deverá fazer parte do checklist operacional antes de manutenções.

> **Importante:** Live Migration protege principalmente as operações planejadas. Uma falha abrupta de um servidor físico pode resultar em reinicialização das VMs anteriormente hospedadas nele. Storage RWX não elimina essa possibilidade.

---

## 18. Laboratório prático — Homologando uma StorageClass para virtualização

Antes de provisionar nosso primeiro Hosted Cluster, devemos realizar uma validação inicial da infraestrutura de armazenamento.

Como ainda não definimos o backend definitivo do laboratório, utilizaremos o nome fictício `storage-virt`.

Substitua esse nome pela StorageClass existente em seu ambiente. Os resultados apresentados são ilustrativos.

### 18.1. Etapa 1 — Inventariar as StorageClasses

```bash
oc get sc
```

Para obter uma visão resumida:

```bash
oc get sc \
  -o custom-columns='NAME:.metadata.name,PROVISIONER:.provisioner,BINDING:.volumeBindingMode,RECLAIM:.reclaimPolicy,EXPANSION:.allowVolumeExpansion'
```

Identifique:

- Provisionador.
- Classe padrão.
- Política de liberação.
- Modo de binding.
- Suporte à expansão.

### 18.2. Etapa 2 — Consultar o StorageProfile

```bash
oc get storageprofile storage-virt -o yaml
```

Filtre as propriedades relevantes.

```bash
oc get storageprofile storage-virt \
  -o json | jq '{
    provisioner: .status.provisioner,
    configured: .spec.claimPropertySets,
    detected: .status.claimPropertySets
  }'
```

Procure uma combinação contendo:

```yaml
accessModes:
  - ReadWriteMany

volumeMode: Block
```

Se ela não estiver presente, investigue o suporte oficial do provisionador antes de personalizar o StorageProfile.

### 18.3. Etapa 3 — Criar um PVC de teste

Utilizaremos o namespace `virt-lab` da aula anterior.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: teste-rwx-block
  namespace: virt-lab
spec:
  storageClassName: storage-virt

  accessModes:
    - ReadWriteMany

  volumeMode: Block

  resources:
    requests:
      storage: 10Gi
```

Salve o exemplo como `teste-rwx-block.yaml` no seu ambiente de laboratório.

Aplique:

```bash
oc apply -f teste-rwx-block.yaml
```

Acompanhe:

```bash
oc get pvc teste-rwx-block \
  -n virt-lab -w
```

Para uma StorageClass com provisionamento imediato, o resultado esperado é semelhante ao seguinte.

```text
NAME              STATUS   CAPACITY   ACCESS MODES   STORAGECLASS
teste-rwx-block   Bound    10Gi       RWX            storage-virt
```

### 18.4. Atenção ao WaitForFirstConsumer

Se a StorageClass utilizar:

```yaml
volumeBindingMode: WaitForFirstConsumer
```

Um PVC pode permanecer em `Pending` enquanto aguarda um consumidor que permita determinar a localização adequada para o volume.

Portanto, consulte a configuração antes de considerar o estado `Pending` uma falha.

```bash
oc get sc storage-virt \
  -o jsonpath='{.volumeBindingMode}{"\n"}'
```

Depois examine os eventos:

```bash
oc describe pvc teste-rwx-block -n virt-lab
```

### 18.5. Etapa 4 — Validar o PV provisionado

```bash
PV_NAME=$(oc get pvc teste-rwx-block \
  -n virt-lab \
  -o jsonpath='{.spec.volumeName}')
```

```bash
oc get pv "$PV_NAME" -o json | jq '{
  storageClass: .spec.storageClassName,
  accessModes: .spec.accessModes,
  volumeMode: .spec.volumeMode,
  capacity: .spec.capacity,
  driver: .spec.csi.driver,
  reclaimPolicy: .spec.persistentVolumeReclaimPolicy
}'
```

Exemplo esperado:

```json
{
  "storageClass": "storage-virt",
  "accessModes": [
    "ReadWriteMany"
  ],
  "volumeMode": "Block",
  "capacity": {
    "storage": "10Gi"
  },
  "driver": "exemplo.csi.storage.com",
  "reclaimPolicy": "Delete"
}
```

### 18.6. Etapa 5 — Interpretar o resultado

| Validação | O que comprova |
|---|---|
| StorageClass existente | Classe cadastrada no cluster |
| StorageProfile preenchido | CDI possui informações sobre o provisionador |
| PVC RWX Block criado | Solicitação aceita pela API |
| PVC Bound | Volume associado a um PV |
| PV RWX Block | Modos solicitados refletidos no volume provisionado |
| VM inicializada pelo disco | Integração funcional com a virtualização |
| Live Migration concluída | Validação prática da mobilidade da VM |

> **Atenção:** um PVC em estado `Bound` não representa a homologação completa de Live Migration. Ainda precisamos executar uma VM utilizando o armazenamento e realizar uma migração real entre servidores físicos.

### 18.7. Limpeza do teste

Depois de verificar que o PVC pertence exclusivamente ao laboratório e não possui dados necessários:

```bash
oc delete pvc teste-rwx-block -n virt-lab
```

Confira a política de recuperação do PV antes de executar a exclusão em qualquer cenário que contenha dados relevantes.

---

## 19. Planejamento inicial de capacidade para múltiplos Hosted Clusters

Precisamos incluir os discos das máquinas virtuais no dimensionamento de storage da infraestrutura.

Considere o seguinte exemplo de planejamento.

| Hosted Cluster | Workers | Disco por worker | Capacidade lógica |
|---|---:|---:|---:|
| hc-prod-01 | 6 | 120 GiB | 720 GiB |
| hc-prod-02 | 6 | 120 GiB | 720 GiB |
| hc-hml-01 | 3 | 120 GiB | 360 GiB |
| hc-dev-01 | 3 | 120 GiB | 360 GiB |
| **Total** | **18** | | **2.160 GiB** |

Somente para os discos dos workers, temos aproximadamente **2,11 TiB de capacidade lógica solicitada**.

O valor de 120 GiB é uma premissa didática de dimensionamento, não um requisito mínimo oficial apresentado nesta aula.

Agora considere os demais consumidores.

| Consumidor | Capacidade lógica estimada |
|---|---:|
| Discos dos workers | 2.160 GiB |
| PVCs dos componentes etcd | 120 GiB |
| Aplicações dos Hosted Clusters | 4.096 GiB |
| Imagens, boot sources e volumes auxiliares | 300 GiB |
| **Total** | **6.676 GiB** |

Isso representa aproximadamente **6,52 TiB de capacidade lógica**.

Ainda precisaríamos considerar:

- Crescimento dos NodePools.
- Adição de novos Hosted Clusters.
- Snapshots.
- Clonagem de discos.
- Imagens em cache.
- Overhead do backend.
- Replicação ou mecanismo de proteção dos dados.
- Capacidade reservada para manutenção e recuperação.
- Política de thin provisioning.

A capacidade bruta necessária dependerá da arquitetura do storage selecionado.

### 19.1. Capacidade não é o único requisito

Imagine uma infraestrutura capaz de fornecer 100 TiB, mas que apresenta latência elevada quando diversas VMs iniciam simultaneamente.

Apesar da capacidade disponível, poderão ocorrer problemas durante:

- Criação simultânea de Hosted Clusters.
- Expansão de NodePools.
- Reinicialização de servidores físicos.
- Recuperação de múltiplas VMs.
- Atualizações.
- Operações intensivas de importação e clonagem.

Por isso, o dimensionamento deve considerar separadamente:

| Métrica | O que precisamos avaliar |
|---|---|
| Capacidade | Quantidade de dados armazenáveis |
| IOPS | Quantidade de operações de entrada e saída |
| Throughput | Volume de dados transferido |
| Latência | Tempo de resposta das operações |
| Concorrência | Quantidade de operações simultâneas |
| Disponibilidade | Capacidade de continuar operando durante falhas |

---

## 20. Troubleshooting inicial de armazenamento

### 20.1. Cenário 1 — DataVolume existe, mas o PVC não é criado

Esse cenário pode ocorrer quando o CDI não consegue determinar parâmetros necessários para provisionar o volume.

Investigue:

```bash
oc get dv -n virt-lab
```

```bash
oc describe dv <nome-do-datavolume> -n virt-lab
```

```bash
oc get storageprofile storage-virt -o yaml
```

Verifique:

- Existência do StorageProfile.
- Seção `status`.
- `claimPropertySets`.
- Parâmetros definidos no DataVolume.
- Compatibilidade do provisionador.

Aprofundaremos esse cenário na próxima aula.

### 20.2. Cenário 2 — PVC permanece Pending

```bash
oc describe pvc <nome-do-pvc> -n virt-lab
```

```bash
oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

```bash
oc get sc storage-virt -o yaml
```

Hipóteses iniciais:

- `WaitForFirstConsumer`.
- StorageClass inexistente.
- Provisionador indisponível.
- Capacidade insuficiente.
- Combinação de acesso e volume incompatível.
- Restrições de topologia.

### 20.3. Cenário 3 — VM executa normalmente, mas não pode migrar

Consulte os volumes da VM.

```bash
oc get vm vm-rhel-9 \
  -n virt-lab \
  -o json | jq '.spec.template.spec.volumes'
```

Consulte os PVCs.

```bash
oc get pvc -n virt-lab \
  -o custom-columns='PVC:.metadata.name,ACCESS:.spec.accessModes,MODE:.spec.volumeMode'
```

Exemplo:

```text
PVC                   ACCESS           MODE
vm-rhel-9-rootdisk    [ReadWriteMany]  Block
vm-rhel-9-data        [ReadWriteOnce]  Block
```

Nesse cenário, o segundo disco impede o atendimento ao requisito de armazenamento compartilhado.

### 20.4. Cenário 4 — NodePool não migrável após implantação de aplicações

Considere um Hosted Cluster que inicialmente possuía todos os workers migráveis.

Depois da implantação de aplicações com armazenamento persistente, uma condição do NodePool passa a indicar:

```text
KubeVirtNodesLiveMigratable=False
```

A investigação deve considerar:

1. Discos de sistema operacional dos workers.
2. Volumes adicionais associados às VMs.
3. StorageClasses mapeadas pelo KubeVirt CSI.
4. AccessModes dos volumes de infraestrutura.
5. Mensagem detalhada da condição do NodePool.

Não devemos concluir imediatamente que o root disk está incorreto. O impedimento pode estar associado a um volume adicional.

### 20.5. Fluxo resumido de diagnóstico

```mermaid
flowchart TD
    START["Problema de armazenamento na VM"]

    PVC{"PVC existe?"}
    BOUND{"PVC está Bound?"}
    POD{"virt-launcher iniciou?"}
    VM{"VM está Running?"}
    MIG{"VM é migrável?"}

    A["Investigar DataVolume<br/>CDI e StorageProfile"]
    B["Investigar StorageClass<br/>CSI, capacidade e binding"]
    C["Investigar attach, mount<br/>e eventos do Pod"]
    D["Investigar disco e boot<br/>do sistema operacional"]
    E["Verificar todos os PVCs<br/>RWX e demais requisitos"]
    OK["Validação inicial concluída"]

    START --> PVC
    PVC -->|Não| A
    PVC -->|Sim| BOUND

    BOUND -->|Não| B
    BOUND -->|Sim| POD

    POD -->|Não| C
    POD -->|Sim| VM

    VM -->|Não| D
    VM -->|Sim| MIG

    MIG -->|Não| E
    MIG -->|Sim| OK
```

---

## 21. Checklist de homologação do storage para HCP

Antes de considerar a infraestrutura de armazenamento preparada para receber Hosted Clusters, recomendo utilizar o seguinte checklist.

### 21.1. Infraestrutura de armazenamento

- [ ] Driver CSI suportado pelo OpenShift Container Platform 4.22.
- [ ] Solução validada para os workloads de virtualização pretendidos.
- [ ] Provisionamento dinâmico funcional.
- [ ] Suporte a RWX confirmado.
- [ ] Suporte a Block confirmado.
- [ ] Suporte simultâneo a RWX e Block confirmado.
- [ ] Capacidade e desempenho dimensionados.
- [ ] Domínios de falha avaliados.
- [ ] Política de recuperação dos volumes conhecida.

### 21.2. OpenShift Virtualization

- [ ] StorageClass padrão configurada.
- [ ] Virt-default definida quando necessária.
- [ ] StorageProfiles verificados.
- [ ] Provisionadores desconhecidos pelo CDI identificados.
- [ ] PVC RWX Block provisionado com sucesso.
- [ ] VolumeSnapshotClass associada quando o provisionador suporta snapshots.
- [ ] Criação de discos persistentes validada.
- [ ] Inicialização de VM com disco persistente validada.

### 21.3. Hosted Control Planes

- [ ] StorageClass dos root volumes definida.
- [ ] StorageClass do etcd definida.
- [ ] StorageClasses para mapeamento pelo KubeVirt CSI identificadas.
- [ ] Requisitos de RWX Filesystem das aplicações identificados.
- [ ] Mapeamentos de StorageClasses homologados.
- [ ] PVCs das aplicações testados dentro do Hosted Cluster.
- [ ] Condição `KubeVirtNodesLiveMigratable=True` validada.
- [ ] Live Migration testada com volumes adicionais associados.

Os últimos itens serão executados nas próximas fases, quando tivermos Hosted Clusters provisionados.

---

## 22. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

- [ ] Quais são os três principais consumidores de storage em uma arquitetura HCP?
- [ ] Qual é a diferença entre uma StorageClass e um StorageProfile?
- [ ] Qual é a finalidade da StorageClass `virt-default`?
- [ ] O que acontece quando o CDI não reconhece um provisionador?
- [ ] Qual é a diferença entre `Block` e `Filesystem`?
- [ ] Por que Block é recomendado para discos de máquinas virtuais?
- [ ] Qual é a diferença entre RWO e RWX?
- [ ] Por que uma VM com um único disco RWO pode deixar de ser migrável?
- [ ] Por que RWX Block é a combinação preferencial para os workers HCP?
- [ ] Como o KubeVirt CSI disponibiliza armazenamento para os Hosted Clusters?
- [ ] Por que uma aplicação RWO pode depender de armazenamento RWX na infraestrutura?
- [ ] Qual é a diferença entre RWX Block e RWX Filesystem para as aplicações?
- [ ] Como verificar se um NodePool possui workers migráveis?
- [ ] Por que um PVC Bound não representa uma homologação completa da virtualização?

Se esses conceitos estiverem consolidados, teremos uma base suficiente para estudar como os discos das VMs são efetivamente provisionados, populados e administrados.

---

## 23. Próxima aula

Na **Aula 05 — CDI, DataVolumes e provisionamento dos discos das VMs**, estudaremos o processo que transforma uma solicitação de armazenamento em um disco inicializável.

O foco será compreender:

- Arquitetura do Containerized Data Importer.
- Diferença entre DataVolume e PVC.
- Importação de imagens.
- Clonagem de volumes.
- Integração com StorageProfiles.
- Boot sources.
- Provisionamento de discos RHCOS.
- Relação com a criação dos workers pelo HyperShift.
- Troubleshooting de importação e provisionamento.

**Pergunta sugerida para continuidade:**

> Vamos continuar a Fase 3, Aula 05. Explique o funcionamento do CDI e dos DataVolumes no OpenShift Virtualization 4.22, incluindo o provisionamento de discos de VMs, importação, clonagem, boot sources, integração com StorageProfiles e a relação com a criação dos workers RHCOS dos Hosted Clusters. Utilize exclusivamente o MCP da Red Hat.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Virtualization 4.22

1. [Storage requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_storage_requirements)  
   Requisitos de armazenamento, StorageClass padrão, snapshots e configurações necessárias para virtualização.

2. [Volume and access modes for VM disks](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_about_storage_volumes_for_vm_disks)  
   Recomendação de RWX Block, diferenças de desempenho entre Block e Filesystem, Ceph RBD, CephFS e limitações de migração.

3. [Configure the default and virt-default storage classes](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_configuring_default_and_virt_default_storage_class)  
   Configuração de StorageClasses padrão, annotations, precedência e impacto sobre boot sources.

4. [Customize the storage profile](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_customizing_storage_profile)  
   Personalização de StorageProfiles, `claimPropertySets`, provisionadores desconhecidos e integração com DataVolumes.

5. [Live migration requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_live_migration_requirements)  
   Requisitos de armazenamento compartilhado, CPU, memória e rede para Live Migration.

### Red Hat OpenShift Container Platform 4.22

6. [Persistent volumes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/storage-storage_persistent_storage_pv)  
   PersistentVolumes, modos de acesso, políticas de recuperação e ciclo de vida dos volumes.

7. [Storage for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2)  
   Arquitetura de armazenamento HCP, volumes de workers, etcd, capacidades do KubeVirt CSI e alternativas com OpenShift Data Foundation.

8. [Mapping KubeVirt CSI storage classes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_virt_map_storage)  
   Mapeamento de StorageClasses entre Management Cluster e Hosted Cluster, modos de acesso e compatibilidade com Live Migration.

9. [Live migration for compute nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_live_migration)  
   Requisitos de RWX para discos dos workers e StorageClasses mapeadas, condição `KubeVirtNodesLiveMigratable` e impacto das manutenções da infraestrutura.

---

<a name="aula-05"></a>

## Aula 05 — CDI, DataVolumes e provisionamento dos discos das VMs

[↑ Voltar ao índice](#indice)

**Fase 3 — OpenShift Virtualization**  
**Versões de referência — OpenShift Virtualization 4.22 e OpenShift Container Platform 4.22**

---

## 1. Objetivo da aula

Na aula anterior, estudamos como o armazenamento é disponibilizado para as máquinas virtuais por meio de StorageClasses, StorageProfiles, PersistentVolumes e PersistentVolumeClaims.

Também entendemos por que a combinação de RWX e Block é particularmente importante para a arquitetura de Hosted Control Planes sobre OpenShift Virtualization.

Entretanto, ainda existe uma questão fundamental.

**Como um volume de armazenamento vazio se transforma em um disco inicializável contendo um sistema operacional?**

Essa é uma das principais responsabilidades do **Containerized Data Importer (CDI)**.

Ao final desta aula, você deverá compreender:

- A arquitetura e as responsabilidades do CDI.
- A diferença entre um DataVolume e um PVC.
- Como imagens de sistemas operacionais são importadas.
- Como funciona a clonagem de discos.
- A integração entre CDI e StorageProfiles.
- O funcionamento das boot sources.
- Como o HyperShift pode otimizar o provisionamento dos discos dos workers RHCOS.
- Como diagnosticar falhas de importação e clonagem.

Nosso objetivo será adquirir conhecimento suficiente para administrar e sustentar o provisionamento das VMs utilizadas pelos Hosted Clusters.

---

## 2. Qual problema o CDI resolve?

Considere que precisamos criar uma VM executando RHEL 9 com um disco de 120 GiB.

Na aula anterior, aprendemos a solicitar esse armazenamento utilizando um PVC.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: vm-rhel-9-rootdisk
  namespace: virt-lab
spec:
  storageClassName: storage-virt
  accessModes:
    - ReadWriteMany
  volumeMode: Block
  resources:
    requests:
      storage: 120Gi
```

Depois do provisionamento, teremos um volume disponível.

```text
NAME                 STATUS   CAPACITY   ACCESS MODES
vm-rhel-9-rootdisk   Bound    120Gi      RWX
```

Entretanto, esse volume ainda não contém necessariamente:

- Sistema operacional.
- Tabela de partições.
- Bootloader.
- Kernel.
- Sistema de arquivos do sistema operacional convidado.
- Arquivos necessários para inicialização.

Ainda precisamos preparar o conteúdo desse disco.

```mermaid
flowchart LR
    PVC["PVC provisionado<br/>120 GiB"]
    EMPTY["Volume vazio"]
    CDI["CDI"]
    IMAGE["Imagem RHEL 9"]
    DISK["Disco inicializável"]
    VM["VirtualMachine"]

    PVC --> EMPTY
    EMPTY --> CDI
    IMAGE --> CDI
    CDI --> DISK
    DISK --> VM

    style EMPTY fill:#fef3c7,stroke:#d97706,color:#000
    style DISK fill:#dcfce7,stroke:#16a34a,color:#000
```

O CDI automatiza o preenchimento de volumes com imagens ou dados provenientes de diferentes origens.

Entre as operações que estudaremos estão:

- Importação de imagens disponíveis em servidores HTTP ou HTTPS.
- Importação de imagens disponibilizadas em registries.
- Upload de imagens locais.
- Clonagem de PVCs existentes.
- Preparação de discos utilizando snapshots.
- Gerenciamento de imagens utilizadas como fontes de inicialização.

---

## 3. Comparação com o VMware vSphere

Para compreender o papel do CDI, considere um processo tradicional de provisionamento de VMs no VMware.

Você possui um template contendo RHEL ou RHCOS e utiliza esse template para criar diversas máquinas virtuais.

Durante o provisionamento, o VMware administra a criação ou clonagem dos discos virtuais correspondentes.

No OpenShift Virtualization, essas responsabilidades são distribuídas entre diferentes recursos e componentes.

| VMware vSphere | OpenShift Virtualization |
|---|---|
| Biblioteca de imagens ou templates | Boot sources e DataSources |
| Disco de uma imagem de referência | PVC ou snapshot de origem |
| Clonagem de VMDK | Clonagem de volumes pelo CDI e CSI |
| Novo disco virtual | PVC de destino |
| Solicitação de preparação do disco | DataVolume |
| Provisionamento físico do armazenamento | CSI |
| Gerenciamento da importação de imagens | CDI |
| Configuração da máquina virtual | VirtualMachine |

A correspondência é conceitual. No OpenShift Virtualization, a configuração de hardware da VM e a preparação do conteúdo do disco são responsabilidades separadas.

```mermaid
flowchart TB
    subgraph VMWARE["VMware"]
        TEMPLATE["VM Template"]
        CLONE["Clone VM"]
        VMDK["Novo VMDK"]
        VM1["Nova VM"]

        TEMPLATE --> CLONE
        CLONE --> VMDK
        VMDK --> VM1
    end

    subgraph OCP["OpenShift Virtualization"]
        SOURCE["Imagem / PVC / Snapshot"]
        DV["DataVolume"]
        CDI["CDI"]
        PVC["Novo PVC"]
        VM2["VirtualMachine"]

        SOURCE --> DV
        DV --> CDI
        CDI --> PVC
        PVC --> VM2
    end
```

Essa separação permite identificar com maior precisão em qual etapa ocorre uma falha de provisionamento.

---

## 4. Arquitetura do Containerized Data Importer

O CDI é um componente do ecossistema de virtualização responsável pela preparação dos dados armazenados nos volumes utilizados pelas máquinas virtuais.

Sua instalação e gerenciamento fazem parte da arquitetura administrada pelo HyperConverged Operator.

### 4.1. Componentes principais

```mermaid
flowchart TB
    HCO["HyperConverged Operator"]
    CDIOP["CDI Operator"]

    HCO --> CDIOP

    subgraph CDI["Containerized Data Importer"]
        CTRL["CDI Controller"]
        API["cdi-apiserver"]
        PROXY["cdi-uploadproxy"]
    end

    CDIOP --> CTRL
    CDIOP --> API
    CDIOP --> PROXY

    DV["DataVolume"]
    PROFILE["StorageProfile"]

    DV --> CTRL
    PROFILE --> CTRL

    CTRL --> IMPORTER["Importer Pod"]
    CTRL --> CLONE["Operação de clonagem"]

    IMPORTER --> PVC["PVC de destino"]
    CLONE --> PVC

    PROXY --> UPLOAD["Upload Server Pod"]
    UPLOAD --> PVC

    PVC --> CSI["CSI Driver"]
    CSI --> STORAGE["Storage Backend"]
```

O diagrama apresenta os fluxos lógicos principais. Os Pods auxiliares necessários variam conforme o método de preparação do disco.

### 4.2. Responsabilidade de cada componente

| Componente | Responsabilidade |
|---|---|
| `cdi-operator` | Gerenciar a instalação e os recursos do CDI |
| CDI Controller | Reconciliar os recursos e coordenar a preparação dos volumes |
| `cdi-apiserver` | Emitir tokens de autorização para upload de discos |
| `cdi-uploadproxy` | Direcionar uploads externos ao servidor de upload correspondente |
| Importer Pod | Importar uma imagem para o volume de destino |
| Upload Server Pod | Receber os dados enviados para um determinado PVC |
| DataVolume | Declarar como um volume deve ser preparado |
| StorageProfile | Informar ao CDI características e estratégias de armazenamento |
| DataSource | Representar uma fonte reutilizável para provisionamento |
| DataImportCron | Administrar importações periódicas de imagens |

### 4.3. Localizando os componentes do CDI

No Management Cluster:

```bash
oc get pods -n openshift-cnv | grep cdi
```

Exemplo ilustrativo:

```text
cdi-apiserver-xxxxxxxxxx-xxxxx     1/1   Running
cdi-deployment-xxxxxxxxxx-xxxxx    1/1   Running
cdi-operator-xxxxxxxxxx-xxxxx      1/1   Running
cdi-uploadproxy-xxxxxxxxxx-xxxxx   1/1   Running
```

Também podemos consultar os Deployments:

```bash
oc get deployments -n openshift-cnv | grep cdi
```

E os recursos disponibilizados pelo API Group do CDI:

```bash
oc api-resources --api-group=cdi.kubevirt.io
```

Entre os recursos relevantes para nosso estudo estão:

```text
datavolumes
datasources
dataimportcrons
storageprofiles
cdis
cdiconfigs
```

### 4.4. CDI versus CSI

Essa distinção é particularmente importante para troubleshooting.

| Característica | CDI | CSI |
|---|---|---|
| Nome | Containerized Data Importer | Container Storage Interface |
| Finalidade principal | Preparar o conteúdo dos volumes | Providenciar acesso ao armazenamento |
| Importa imagens de sistemas operacionais | Sim | Não diretamente |
| Coordena clonagem de discos de VMs | Sim | Pode executar operações de clonagem do backend |
| Provisiona recursos físicos no storage | Por meio da integração com PVC e CSI | Sim, conforme o driver |
| Gerencia DataVolumes | Sim | Não |
| Gerencia StorageProfiles | Sim | Não |
| Integra diretamente com o backend | Por meio dos mecanismos de storage | Sim |

Podemos resumir o fluxo da seguinte maneira.

```mermaid
flowchart LR
    A["DataVolume"]
    B["CDI<br/>Preparação dos dados"]
    C["PVC"]
    D["CSI<br/>Provisionamento do volume"]
    E["Storage"]

    A --> B
    B --> C
    C --> D
    D --> E
```

Um ambiente pode possuir um CSI perfeitamente funcional e, mesmo assim, apresentar falhas na importação de imagens pelo CDI.

Da mesma forma, o CDI pode estar saudável enquanto um problema no backend impede a criação dos PVCs necessários.

---

## 5. DataVolume — DV

O `DataVolume` é o recurso declarativo utilizado para solicitar a preparação de um volume contendo determinados dados.

Pertence ao seguinte API Group:

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
```

Um DataVolume permite declarar conjuntamente:

- Origem dos dados.
- StorageClass de destino.
- Capacidade solicitada.
- Modo de acesso.
- Modo de volume.

### 5.1. Diferença entre PVC e DataVolume

| Característica | PVC | DataVolume |
|---|---|---|
| Solicita capacidade de armazenamento | Sim | Sim, por meio do PVC associado |
| Define StorageClass | Sim | Pode definir |
| Define AccessMode | Sim | Pode definir |
| Define VolumeMode | Sim | Pode definir |
| Define uma URL para importação | Não diretamente | Sim |
| Permite solicitar clonagem de outro PVC pelo CDI | Não diretamente | Sim |
| Acompanha o progresso da importação | Não | Sim |
| Indica se o conteúdo foi preparado | Não | Sim |
| Pode impedir a inicialização prematura da VM | Não possui essa função isoladamente | Sim |

### 5.2. Exemplo de DataVolume

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: rhel9-rootdisk
  namespace: virt-lab

spec:
  source:
    http:
      url: https://images.example.com/rhel9.qcow2

  storage:
    storageClassName: storage-virt

    accessModes:
      - ReadWriteMany

    volumeMode: Block

    resources:
      requests:
        storage: 30Gi
```

O exemplo foi adaptado para o nosso laboratório. A URL representa um servidor hipotético de imagens e precisa ser substituída por uma origem válida e autorizada.

### 5.3. Entendendo os campos

#### `spec.source`

```yaml
source:
  http:
    url: https://images.example.com/rhel9.qcow2
```

Define a origem dos dados que serão importados.

Neste caso, estamos solicitando uma imagem disponível por HTTPS.

#### `spec.storage`

```yaml
storage:
  storageClassName: storage-virt
```

Determina o armazenamento de destino.

#### `spec.storage.accessModes`

```yaml
accessModes:
  - ReadWriteMany
```

Solicita um volume compartilhado compatível com os requisitos de mobilidade estudados na aula anterior.

#### `spec.storage.volumeMode`

```yaml
volumeMode: Block
```

Solicita que o volume seja disponibilizado em formato de bloco.

#### `spec.storage.resources.requests.storage`

```yaml
resources:
  requests:
    storage: 30Gi
```

Determina a capacidade solicitada para o disco de destino.

A capacidade deve comportar a imagem preparada, considerando seu tamanho de disco virtual. O tamanho do arquivo transferido pode ser diferente da capacidade necessária após a preparação.

---

## 6. Ciclo de vida de um DataVolume

Vamos acompanhar o que acontece após a criação de um DataVolume cuja origem é uma imagem HTTP ou HTTPS.

### 6.1. Fluxo de provisionamento

```mermaid
sequenceDiagram
    participant ADM as Administrador
    participant API as OpenShift API
    participant CDI as CDI Controller
    participant SP as StorageProfile
    participant CSI as CSI Driver
    participant IMP as Importer Pod
    participant IMG as Servidor de imagens
    participant PVC as PVC de destino

    ADM->>API: Cria DataVolume
    API->>CDI: DataVolume disponível

    CDI->>SP: Consulta parâmetros de armazenamento
    CDI->>API: Solicita PVC

    API->>CSI: Provisiona armazenamento
    CSI-->>API: Volume disponível

    CDI->>IMP: Inicia importação
    IMP->>IMG: Solicita imagem
    IMG-->>IMP: Transfere conteúdo

    IMP->>PVC: Prepara e grava o disco

    IMP-->>CDI: Importação concluída
    CDI->>API: Atualiza DataVolume

    API-->>ADM: Succeeded / Ready
```

Esse é o fluxo lógico de uma importação convencional. O mecanismo de provisionamento e os recursos intermediários podem variar conforme a StorageClass e o método utilizado.

### 6.2. Etapa 1 — Criação do DataVolume

```bash
oc apply -f rhel9-rootdisk.yaml
```

O objeto é armazenado na API do OpenShift.

O CDI identifica a solicitação e inicia sua reconciliação.

### 6.3. Etapa 2 — Determinação das características de armazenamento

O CDI avalia as configurações explícitas do DataVolume e os parâmetros disponíveis no StorageProfile.

Ele precisa determinar características como:

- StorageClass.
- AccessModes.
- VolumeMode.
- Capacidade de armazenamento.

### 6.4. Etapa 3 — Provisionamento do PVC

O armazenamento é solicitado por meio dos mecanismos de provisionamento do OpenShift.

```bash
oc get pvc -n virt-lab
```

Exemplo:

```text
NAME             STATUS   CAPACITY   ACCESS MODES
rhel9-rootdisk   Bound    30Gi       RWX
```

Nesse ponto, o volume já pode estar provisionado, enquanto sua imagem ainda está sendo importada.

### 6.5. Etapa 4 — Importação

O CDI coordena a execução de um Pod auxiliar responsável por recuperar a imagem e preparar o volume.

Podemos acompanhar os Pods:

```bash
oc get pods -n virt-lab -w
```

Exemplo ilustrativo:

```text
NAME                       READY   STATUS
importer-rhel9-rootdisk    1/1     Running
```

A existência desse Pod depende do método de importação e da etapa em andamento.

### 6.6. Etapa 5 — Conclusão

Após o processamento bem-sucedido dos dados, o DataVolume alcança a fase `Succeeded`.

```bash
oc get dv -n virt-lab
```

Exemplo:

```text
NAME             PHASE       PROGRESS
rhel9-rootdisk   Succeeded   100.0%
```

A partir desse momento, o disco está preparado para ser utilizado pela VM, desde que o conteúdo importado seja apropriado para inicialização.

---

## 7. Estados e condições de um DataVolume

Um dos principais benefícios do DataVolume é permitir acompanhar o processo de preparação do disco.

### 7.1. Fases observadas durante uma importação

Uma sequência típica pode apresentar estados semelhantes aos seguintes.

| Fase | Interpretação operacional |
|---|---|
| `Pending` | Aguardando o início ou algum pré-requisito |
| `PVCBound` | PVC associado ao armazenamento |
| `ImportScheduled` | Importação agendada ou aguardando execução |
| `ImportInProgress` | Importação em andamento |
| `Succeeded` | Preparação concluída |
| `Failed` | Falha no processamento |

Essa tabela representa uma seleção de fases relevantes para o diagnóstico. Outros métodos de provisionamento, como clonagem e upload, podem apresentar fases diferentes.

### 7.2. Condições principais

A documentação oficial destaca três condições fundamentais para o diagnóstico.

| Condição | Significado quando `True` |
|---|---|
| `Bound` | PVC criado e associado a um PV |
| `Running` | Operação de importação em execução |
| `Ready` | DataVolume preparado para utilização |

Para consultar essas condições:

```bash
oc describe dv rhel9-rootdisk -n virt-lab
```

Ou:

```bash
oc get dv rhel9-rootdisk \
  -n virt-lab \
  -o json | jq '.status.conditions'
```

Exemplo ilustrativo de uma importação em andamento:

```yaml
conditions:
  - type: Bound
    status: "True"

  - type: Running
    status: "True"

  - type: Ready
    status: "False"
```

Após a conclusão, podemos encontrar:

```yaml
conditions:
  - type: Bound
    status: "True"

  - type: Running
    status: "False"

  - type: Ready
    status: "True"
```

Observe que `Running=False` não representa necessariamente uma falha. A operação pode simplesmente ter sido concluída.

### 7.3. PVC Bound versus DataVolume Ready

Essa distinção precisa ficar bem consolidada.

| PVC | DataVolume | Interpretação |
|---|---|---|
| Pending | Não preparado | Aguardando armazenamento ou consumidor |
| Bound | ImportInProgress | Armazenamento disponível, imagem em preparação |
| Bound | Succeeded | Conteúdo preparado |
| Bound | Failed | Volume disponível, mas preparação malsucedida |

```mermaid
flowchart LR
    A["PVC Bound"]
    B["Importação da imagem"]
    C["DataVolume Ready"]
    D["VM inicializável"]

    A --> B
    B --> C
    C --> D

    style A fill:#fef3c7,stroke:#d97706,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
```

> **Regra de troubleshooting:** quando uma VM estiver aguardando a preparação do disco, consulte simultaneamente o PVC e o DataVolume. O estado `Bound` do PVC comprova a associação ao armazenamento, mas não comprova que a imagem foi importada com sucesso.

---

## 8. Integração entre DataVolume e VirtualMachine

Existem duas formas importantes de relacionar uma VM com um DataVolume.

### 8.1. DataVolume criado separadamente

Nesse modelo, criamos primeiro o DataVolume.

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: rhel9-rootdisk
  namespace: virt-lab
spec:
  source:
    http:
      url: https://images.example.com/rhel9.qcow2
  storage:
    storageClassName: storage-virt
    accessModes:
      - ReadWriteMany
    volumeMode: Block
    resources:
      requests:
        storage: 30Gi
```

Depois, a VM referencia esse DataVolume.

Trecho simplificado da configuração:

```yaml
spec:
  template:
    spec:
      domain:
        devices:
          disks:
            - name: rootdisk
              disk:
                bus: virtio

      volumes:
        - name: rootdisk
          dataVolume:
            name: rhel9-rootdisk
```

Arquitetura:

```mermaid
flowchart TB
    VM["VirtualMachine"]
    DV["DataVolume<br/>rhel9-rootdisk"]
    PVC["PVC<br/>rhel9-rootdisk"]
    PV["PersistentVolume"]

    VM -->|"Referencia"| DV
    DV -->|"Prepara"| PVC
    PVC --> PV
```

A documentação explica que os DataVolumes impedem a inicialização da VM antes que o PVC esteja preparado.

Isso permite solicitar a criação de uma VM enquanto o disco ainda está sendo importado ou clonado.

### 8.2. DataVolumeTemplate definido dentro da VM

Também podemos declarar a preparação do disco dentro da própria definição da máquina virtual por meio de `spec.dataVolumeTemplates`.

Exemplo didático:

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm-rhel9-dv
  namespace: virt-lab

spec:
  runStrategy: Manual

  instancetype:
    name: u1.small

  preference:
    name: rhel.9

  dataVolumeTemplates:
    - metadata:
        name: vm-rhel9-dv-rootdisk
      spec:
        source:
          http:
            url: https://images.example.com/rhel9.qcow2

        storage:
          storageClassName: storage-virt

          accessModes:
            - ReadWriteMany

          volumeMode: Block

          resources:
            requests:
              storage: 30Gi

  template:
    spec:
      domain:
        devices:
          disks:
            - name: rootdisk
              disk:
                bus: virtio

      volumes:
        - name: rootdisk
          dataVolume:
            name: vm-rhel9-dv-rootdisk
```

O campo:

```yaml
dataVolumeTemplates:
```

contém a solicitação de criação e preparação do disco associado à VM.

O campo:

```yaml
volumes:
  - name: rootdisk
    dataVolume:
      name: vm-rhel9-dv-rootdisk
```

associa o resultado ao hardware virtual.

### 8.3. Comparação entre os modelos

| Característica | DataVolume independente | DataVolumeTemplate |
|---|---|---|
| Definição do disco | Recurso separado | Dentro da VM |
| Preparação antecipada | Conveniente | Vinculada ao provisionamento da VM |
| Gerenciamento declarativo | Sim | Sim |
| Associação entre VM e disco | Referência a recurso existente | Declaração integrada |
| Análise do ciclo de vida | Verificar propriedade do DV | Verificar relação de propriedade com a VM |

> **Cuidado em produção:** antes de excluir uma VM, examine quem administra os DataVolumes e os PVCs associados. A independência ou dependência do ciclo de vida desses recursos influencia o que será removido.

---

## 9. Integração entre CDI e StorageProfiles

Na aula anterior, estudamos que o StorageProfile representa o conhecimento que o CDI possui sobre determinada StorageClass.

Agora podemos entender melhor como isso influencia o provisionamento do disco.

### 9.1. DataVolume com todos os parâmetros definidos

```yaml
spec:
  storage:
    storageClassName: storage-virt

    accessModes:
      - ReadWriteMany

    volumeMode: Block

    resources:
      requests:
        storage: 30Gi
```

Nesse caso, os modos de acesso e volume são especificados diretamente na solicitação.

### 9.2. DataVolume utilizando parâmetros do StorageProfile

```yaml
spec:
  storage:
    storageClassName: storage-virt

    resources:
      requests:
        storage: 30Gi
```

Observe que os campos `accessModes` e `volumeMode` foram omitidos.

Considere que o StorageProfile correspondente possua:

```yaml
spec:
  claimPropertySets:
    - accessModes:
        - ReadWriteMany
      volumeMode: Block
```

O CDI pode utilizar esses parâmetros padrão para completar a solicitação.

```mermaid
flowchart TD
    DV["DataVolume<br/>storage-virt<br/>30 GiB"]

    Q{"Modos de acesso e volume<br/>foram especificados?"}

    PROFILE["Consultar StorageProfile"]

    P{"Existem parâmetros<br/>compatíveis?"}

    PVC["Criar PVC"]
    FAIL["Provisionamento impedido"]

    DV --> Q

    Q -->|Sim| PVC
    Q -->|Não| PROFILE

    PROFILE --> P

    P -->|Sim| PVC
    P -->|Não| FAIL

    style PVC fill:#dcfce7,stroke:#16a34a,color:#000
    style FAIL fill:#fee2e2,stroke:#dc2626,color:#000
```

### 9.3. Impacto em ambientes com CSI de terceiros

Imagine que a empresa adquiriu uma solução de storage corporativo e instalou seu CSI no Management Cluster.

As seguintes operações funcionam:

```bash
oc get sc
```

```bash
oc get pvc -A
```

Os PVCs das aplicações convencionais são provisionados normalmente.

Entretanto, ao tentar criar uma VM, o DataVolume permanece aguardando a preparação do disco.

Uma das primeiras verificações deve ser:

```bash
oc get storageprofile storage-virt -o yaml
```

Se os parâmetros necessários estiverem ausentes, o CDI poderá não conseguir determinar como provisionar o PVC.

A documentação alerta explicitamente que a omissão desses parâmetros tanto no DataVolume quanto no StorageProfile pode impedir a criação do volume.

Esse é um exemplo de problema específico da camada de virtualização que pode existir mesmo em um ambiente CSI operacional.

---

## 10. Clonagem de discos

A importação individual de uma imagem para cada nova VM pode se tornar uma operação custosa em ambientes com muitos workers.

Considere que queremos provisionar 30 máquinas virtuais utilizando a mesma imagem de sistema operacional.

Uma possibilidade seria realizar 30 importações independentes.

Outra possibilidade seria importar a imagem uma única vez e utilizar o armazenamento para criar clones dos discos.

Essa segunda abordagem pode reduzir significativamente o tempo de provisionamento e o consumo de recursos.

### 10.1. Provisionamento por importações independentes

```mermaid
flowchart TB
    IMG["Servidor de imagens"]

    IMG --> I1["Importação 01"]
    IMG --> I2["Importação 02"]
    IMG --> I3["Importação 03"]
    IMG --> I4["Importação 04"]

    I1 --> P1["PVC 01"]
    I2 --> P2["PVC 02"]
    I3 --> P3["PVC 03"]
    I4 --> P4["PVC 04"]

    P1 --> V1["VM 01"]
    P2 --> V2["VM 02"]
    P3 --> V3["VM 03"]
    P4 --> V4["VM 04"]
```

### 10.2. Provisionamento por clonagem

```mermaid
flowchart TB
    IMG["Servidor de imagens"]

    IMG --> IMPORT["Importação inicial"]

    IMPORT --> BASE["PVC de referência"]

    BASE --> C1["Clone 01"]
    BASE --> C2["Clone 02"]
    BASE --> C3["Clone 03"]
    BASE --> C4["Clone 04"]

    C1 --> V1["VM 01"]
    C2 --> V2["VM 02"]
    C3 --> V3["VM 03"]
    C4 --> V4["VM 04"]

    style BASE fill:#dbeafe,stroke:#2563eb,color:#000
```

Cada VM recebe seu próprio volume de destino.

O método utilizado para produzir esse volume depende das capacidades do storage e da estratégia configurada no CDI.

---

## 11. Estratégias de clonagem do CDI

A documentação do OpenShift Virtualization 4.22 apresenta três estratégias principais configuráveis por meio do StorageProfile.

| Estratégia | Valor de `cloneStrategy` | Mecanismo |
|---|---|---|
| Host-assisted cloning | `copy` | Cópia de dados utilizando Pods auxiliares |
| Smart cloning por snapshot | `snapshot` | Criação de snapshot temporário e provisionamento do destino |
| CSI volume cloning | `csi-clone` | API de clonagem do driver CSI |

### 11.1. Host-assisted cloning

```yaml
spec:
  cloneStrategy: copy
```

Nesse modelo, o CDI utiliza Pods auxiliares para copiar os dados entre o volume de origem e o volume de destino.

```mermaid
flowchart LR
    PVC1["PVC origem"]
    POD1["Source Pod"]
    POD2["Target Pod"]
    PVC2["PVC destino"]

    PVC1 --> POD1
    POD1 -->|"Transferência dos dados"| POD2
    POD2 --> PVC2
```

Características:

- Utiliza recursos computacionais do cluster.
- Pode gerar tráfego de rede entre origem e destino.
- Realiza operações de leitura e escrita dos dados.
- Apresenta menor eficiência entre as estratégias documentadas.
- Permite determinados cenários de clonagem entre volume modes diferentes.

A documentação permite clonagem host-assisted entre Block e Filesystem quando os volumes utilizam o tipo de conteúdo `kubevirt`.

É uma alternativa relevante quando o backend não oferece mecanismos mais eficientes de clonagem.

### 11.2. Smart cloning utilizando snapshots

```yaml
spec:
  cloneStrategy: snapshot
```

Nesse modelo, o CDI utiliza um snapshot temporário do volume de origem para provisionar o novo volume.

```mermaid
flowchart LR
    PVC1["PVC origem"]
    SNAP["VolumeSnapshot temporário"]
    PVC2["PVC destino"]

    PVC1 --> SNAP
    SNAP --> PVC2

    style SNAP fill:#dbeafe,stroke:#2563eb,color:#000
```

A operação utiliza os mecanismos de snapshot disponibilizados pelo backend e pelo driver CSI.

A documentação estabelece os seguintes pré-requisitos para esse método:

- O provedor de armazenamento deve suportar snapshots.
- Os PVCs de origem e destino devem utilizar o mesmo provedor de armazenamento.
- Origem e destino devem utilizar o mesmo volume mode.
- O driver da `VolumeSnapshotClass` deve corresponder ao provisioner da `StorageClass`.

A clonagem entre diferentes modos de volume não é suportada por esse método de smart cloning.

### 11.3. CSI volume cloning

```yaml
spec:
  cloneStrategy: csi-clone
```

Essa estratégia utiliza diretamente a API de clonagem disponibilizada pelo CSI.

```mermaid
flowchart LR
    PVC1["PVC origem"]
    DRIVER["CSI Driver<br/>Clone API"]
    PVC2["PVC destino"]

    PVC1 --> DRIVER
    DRIVER --> PVC2
```

A clonagem acontece sem a necessidade de criar um snapshot intermediário pelo fluxo de snapshot do CDI.

A documentação informa que essa estratégia precisa ser selecionada explicitamente no StorageProfile.

### 11.4. Comparação das estratégias

| Característica | `copy` | `snapshot` | `csi-clone` |
|---|---|---|---|
| Utiliza Pods auxiliares para copiar o conteúdo | Sim | Não depende dessa cópia | Não depende dessa cópia |
| Utiliza snapshot temporário | Não | Sim | Não |
| Depende da API CSI de clonagem nativa | Não | Não diretamente | Sim |
| Suporta diferentes volume modes | Em cenários documentados | Não | Depende da capacidade suportada |
| Eficiência | Menor | Alta | Alta |
| Seleção automática pelo CDI | Pode ser utilizada | Padrão quando snapshots estão configurados e são reconhecidos | Exige configuração explícita |

A documentação informa que a estratégia `snapshot` é utilizada por padrão quando os snapshots estão configurados e o CDI reconhece o provedor com suporte a CSI snapshots.

O ganho real de tempo e capacidade dependerá da implementação do backend.

---

## 12. Validando o suporte à clonagem

Antes de habilitar estratégias de clonagem avançadas, precisamos validar os recursos existentes.

### 12.1. Consultando as VolumeSnapshotClasses

```bash
oc get volumesnapshotclass
```

Exemplo ilustrativo com OpenShift Data Foundation:

```text
NAME                                    DRIVER
ocs-storagecluster-rbdplugin-snapclass  openshift-storage.rbd.csi.ceph.com
```

Consulte a StorageClass:

```bash
oc get sc ocs-storagecluster-ceph-rbd \
  -o jsonpath='{.provisioner}{"\n"}'
```

Resultado esperado no exemplo:

```text
openshift-storage.rbd.csi.ceph.com
```

Agora consulte a VolumeSnapshotClass:

```bash
oc get volumesnapshotclass \
  ocs-storagecluster-rbdplugin-snapclass \
  -o jsonpath='{.driver}{"\n"}'
```

Resultado:

```text
openshift-storage.rbd.csi.ceph.com
```

Observe que os dois valores correspondem.

| Recurso | Campo |
|---|---|
| StorageClass | `provisioner` |
| VolumeSnapshotClass | `driver` |

Essa correspondência é um dos pré-requisitos documentados para smart cloning por snapshot.

### 12.2. Consultando a estratégia do StorageProfile

```bash
oc get storageprofile storage-virt \
  -o json | jq '{
    configuredCloneStrategy: .spec.cloneStrategy,
    detectedCloneStrategy: .status.cloneStrategy,
    claimPropertySets: .status.claimPropertySets
  }'
```

A ausência de uma estratégia explicitamente configurada em `spec` não significa automaticamente que a clonagem está desabilitada.

O CDI pode aplicar sua estratégia padrão conforme o provedor reconhecido e suas capacidades.

### 12.3. Configurando uma estratégia de clonagem

Exemplo para um backend previamente homologado com suporte a snapshots:

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: StorageProfile
metadata:
  name: storage-virt

spec:
  cloneStrategy: snapshot
```

A configuração pode ser aplicada sem substituir os `claimPropertySets` já existentes.

```bash
oc patch storageprofile storage-virt \
  --type=merge \
  -p '{"spec":{"cloneStrategy":"snapshot"}}'
```

> **Atenção:** esse comando altera uma configuração compartilhada pelo CDI para a StorageClass. Avalie o impacto sobre outros workloads antes de executá-lo em produção. No laboratório, primeiro confirme a compatibilidade do backend.

Uma customização desnecessária pode substituir uma estratégia automática que já funciona adequadamente.

---

## 13. Laboratório prático — Importando e clonando uma imagem

Neste laboratório, vamos utilizar o namespace `virt-lab` criado nas aulas anteriores.

O objetivo é observar a diferença entre:

1. Provisionar um PVC.
2. Importar uma imagem para esse PVC.
3. Criar outro volume utilizando o disco preparado.

Os exemplos utilizam uma StorageClass hipotética chamada `storage-virt` e uma imagem QCOW2 disponível em um servidor interno.

### 13.1. Pré-requisitos

- OpenShift Virtualization instalado.
- CDI operacional.
- StorageClass previamente validada.
- Acesso à imagem de sistema operacional.
- Capacidade suficiente para os volumes.
- Certificados e credenciais apropriados, quando necessários.

### 13.2. Criar o DataVolume de referência

Exemplo de manifesto:

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: rhel9-base
  namespace: virt-lab

spec:
  source:
    http:
      url: https://images.example.com/rhel9.qcow2

  storage:
    storageClassName: storage-virt

    accessModes:
      - ReadWriteMany

    volumeMode: Block

    resources:
      requests:
        storage: 30Gi
```

Após substituir a URL pela origem adequada do laboratório, aplique o manifesto:

```bash
oc apply -f rhel9-base.yaml
```

### 13.3. Importação utilizando autenticação e CA privada

Se o servidor de imagens exigir autenticação HTTP Basic e utilizar uma autoridade certificadora privada, a configuração pode incluir:

```yaml
spec:
  source:
    http:
      url: https://images.example.com/rhel9.qcow2
      secretRef: image-server-credentials
      certConfigMap: image-server-ca
```

O `secretRef` referencia um Secret contendo as chaves:

```text
username
password
```

O `certConfigMap` referencia o ConfigMap contendo o certificado da CA necessária para estabelecer a conexão HTTPS.

Esses recursos precisam estar disponíveis para a operação de importação.

### 13.4. Acompanhar a importação

Em um terminal:

```bash
oc get dv -n virt-lab -w
```

Em outro:

```bash
oc get pvc -n virt-lab -w
```

Em um terceiro:

```bash
oc get pods -n virt-lab -w
```

Exemplo ilustrativo da evolução do DataVolume:

```text
NAME         PHASE               PROGRESS
rhel9-base   Pending             N/A
rhel9-base   ImportScheduled     N/A
rhel9-base   ImportInProgress    12.5%
rhel9-base   ImportInProgress    68.4%
rhel9-base   Succeeded           100.0%
```

Confirme o resultado:

```bash
oc describe dv rhel9-base -n virt-lab
```

```bash
oc get pvc rhel9-base -n virt-lab
```

A expectativa é encontrar o DataVolume em `Succeeded` e o PVC correspondente em `Bound`.

### 13.5. Clonar o volume de referência

Criaremos agora um novo DataVolume cuja origem é o PVC preparado anteriormente.

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: vm-rhel9-01-rootdisk
  namespace: virt-lab

spec:
  source:
    pvc:
      namespace: virt-lab
      name: rhel9-base

  storage:
    storageClassName: storage-virt

    accessModes:
      - ReadWriteMany

    volumeMode: Block

    resources:
      requests:
        storage: 30Gi
```

A origem deixou de ser um servidor HTTP.

Agora utilizamos:

```yaml
source:
  pvc:
    namespace: virt-lab
    name: rhel9-base
```

Aplique:

```bash
oc apply -f vm-rhel9-01-rootdisk.yaml
```

Acompanhe:

```bash
oc get dv -n virt-lab -w
```

```bash
oc get pvc -n virt-lab
```

Resultado esperado:

```text
NAME                     STATUS   CAPACITY   ACCESS MODES
rhel9-base               Bound    30Gi       RWX
vm-rhel9-01-rootdisk     Bound    30Gi       RWX
```

Temos agora dois volumes distintos.

```mermaid
flowchart TD
    IMG["Imagem RHEL 9"]
    DV1["DataVolume rhel9-base"]
    PVC1["PVC rhel9-base"]

    DV2["DataVolume vm-rhel9-01-rootdisk"]
    PVC2["PVC vm-rhel9-01-rootdisk"]

    VM["VM vm-rhel9-01"]

    IMG --> DV1
    DV1 --> PVC1

    PVC1 -->|"Origem da clonagem"| DV2

    DV2 --> PVC2
    PVC2 --> VM

    style PVC1 fill:#dbeafe,stroke:#2563eb,color:#000
    style PVC2 fill:#dcfce7,stroke:#16a34a,color:#000
```

### 13.6. Cuidados ao clonar discos existentes

O procedimento oficial de clonagem de um PVC de uma VM existente exige que a VM de origem esteja desligada.

Se a clonagem ocorrer entre namespaces, também serão necessárias permissões adequadas para criar os recursos de destino.

No nosso exercício, utilizamos diretamente um PVC de referência que ainda não foi associado a uma VM em execução.

A documentação também estabelece que o novo DataVolume criado pelo procedimento de clonagem possui ciclo de vida independente da VM original.

### 13.7. Identificando o método utilizado

Durante a operação de clonagem, consulte:

```bash
oc describe dv vm-rhel9-01-rootdisk \
  -n virt-lab
```

```bash
oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

```bash
oc get pods -n virt-lab
```

```bash
oc get volumesnapshot -n virt-lab
```

Procure evidências de:

- Criação de Pods auxiliares para cópia.
- Utilização de snapshots temporários.
- Mensagens relacionadas ao provisionador CSI.
- Estratégia selecionada para o volume.

Snapshots temporários e Pods auxiliares podem já ter sido removidos quando a consulta for realizada. Por isso, é interessante acompanhar a operação em tempo real.

---

## 14. Boot sources — Imagens de referência para criação de VMs

Até aqui importamos uma imagem manualmente e criamos um PVC de referência.

Imagine agora que precisemos disponibilizar imagens padronizadas para diferentes equipes.

Por exemplo:

- RHEL 9.
- RHEL 10.
- CentOS Stream.
- Imagens corporativas personalizadas.

Seria pouco eficiente exigir que cada administrador configurasse uma URL de importação e gerenciasse manualmente as atualizações dessas imagens.

As boot sources permitem organizar esse processo.

### 14.1. O que é uma boot source?

Uma boot source representa uma fonte de imagem de sistema operacional utilizada para a criação de novas máquinas virtuais.

Ela pode ser disponibilizada utilizando recursos de armazenamento, como PVCs e VolumeSnapshots, e referenciada pelos mecanismos de provisionamento da virtualização.

Uma boot source permite reutilizar uma imagem de referência em diversas solicitações de criação de VMs.

### 14.2. Recursos relacionados

| Recurso | Responsabilidade |
|---|---|
| `DataImportCron` | Coordenar verificações e importações periódicas de imagens |
| `DataSource` | Referenciar a fonte de dados utilizada pelo provisionamento |
| `DataVolume` | Coordenar a preparação de um determinado volume |
| `PVC` | Armazenar o conteúdo do disco |
| `VolumeSnapshot` | Representar uma imagem reproduzível do volume, quando habilitado |
| `HyperConverged` | Administrar configurações das boot sources e suas atualizações |

### 14.3. Fluxo de atualização de uma boot source

```mermaid
flowchart TB
    HCO["HyperConverged Operator"]
    CRON["DataImportCron"]
    REG["Registry de imagens"]

    DV["DataVolume de importação"]
    BASE["PVC ou Snapshot de referência"]

    DS["DataSource"]

    VM1["Nova VM 01"]
    VM2["Nova VM 02"]
    VM3["Nova VM 03"]

    HCO --> CRON

    CRON -->|"Verifica a origem"| REG
    REG --> DV
    DV --> BASE
    BASE --> DS

    DS --> VM1
    DS --> VM2
    DS --> VM3

    style DS fill:#dbeafe,stroke:#2563eb,color:#000
```

O DataSource permite que o processo de provisionamento utilize uma referência conhecida para uma imagem que pode ser atualizada ao longo do tempo.

### 14.4. Consultando as boot sources

Comece identificando os recursos disponíveis:

```bash
oc get datasource -A
```

Depois consulte as importações periódicas:

```bash
oc get dataimportcron -A
```

Exemplo ilustrativo:

```text
NAMESPACE                            NAME
openshift-virtualization-os-images   centos-9-image-cron
openshift-virtualization-os-images   rhel9-image-cron
```

Os nomes e as imagens disponíveis dependem da configuração do ambiente.

Para investigar determinado recurso:

```bash
oc get dataimportcron <nome> \
  -n <namespace> \
  -o yaml
```

Para consultar um DataSource:

```bash
oc get datasource <nome> \
  -n <namespace> \
  -o yaml
```

Observe principalmente:

- Nome da fonte.
- Origem da imagem.
- Referência ao PVC ou snapshot.
- Estado da atualização.
- Condições reportadas.

### 14.5. Exemplo de configuração observada no HyperConverged

A documentação apresenta uma estrutura semelhante à seguinte para as definições de importação.

```yaml
status:
  dataImportCronTemplates:
    - metadata:
        name: centos-9-image-cron

      spec:
        garbageCollect: Outdated

        managedDataSource: centos-stream9

        schedule: "55 8/12 * * *"

        template:
          spec:
            source:
              registry:
                url: docker://quay.io/containerdisks/centos-stream:9

            storage:
              resources:
                requests:
                  storage: 30Gi

      status:
        commonTemplate: true
```

Essa estrutura representa um exemplo de status observado, e não um manifesto para aplicação direta.

Campos importantes:

| Campo | Finalidade |
|---|---|
| `managedDataSource` | DataSource administrado pela importação |
| `schedule` | Periodicidade de execução |
| `source.registry.url` | Origem da imagem |
| `storage` | Solicitação de armazenamento |
| `commonTemplate` | Identificação de uma definição comum do sistema |

Para analisar o ambiente:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '.status.dataImportCronTemplates'
```

---

## 15. Atualizações automáticas das boot sources

Por padrão, o OpenShift Virtualization administra automaticamente as atualizações das boot sources definidas pelo sistema.

As boot sources personalizadas precisam de configuração específica para receber atualizações automáticas.

A documentação permite administrar:

- Atualizações de todas as boot sources do sistema.
- Atualizações de uma boot source específica.
- Atualizações de boot sources personalizadas.
- StorageClass utilizada pelas imagens.
- Utilização de snapshots como fontes.
- Retenção de versões anteriores.

### 15.1. Impacto sobre o armazenamento

Considere que tenhamos quatro imagens de referência de 30 GiB cada.

| Imagem | Capacidade lógica |
|---|---:|
| RHEL 9 | 30 GiB |
| RHEL 10 | 30 GiB |
| CentOS Stream | 30 GiB |
| Imagem corporativa | 30 GiB |
| **Total** | **120 GiB** |

Dependendo da política de retenção, do método utilizado para atualização e das características do backend, versões anteriores e recursos temporários podem aumentar a capacidade necessária.

Esses volumes devem ser considerados no planejamento de storage.

### 15.2. Ambientes disconnected

Esse assunto é particularmente relevante para ambientes corporativos bare metal.

A documentação explica que desabilitar as importações e atualizações automáticas pode:

- Reduzir o consumo de recursos.
- Evitar tentativas recorrentes de atualização em ambientes desconectados.
- Evitar alertas `CDIDataImportCronOutdated` decorrentes desse cenário.

O parâmetro associado é:

```yaml
enableCommonBootImageImport: false
```

A documentação também informa que a desativação das atualizações automáticas remove os objetos `DataImportCron` associados às boot sources comuns.

As boot sources personalizadas não são afetadas por essa configuração global.

> **Recomendação para o projeto:** se o Management Cluster for dedicado principalmente a HCP, avalie quais imagens comuns realmente precisam permanecer atualizadas. A decisão deve considerar também a eventual utilização do ambiente para VMs convencionais.

### 15.3. Atualizar a boot source atualiza as VMs existentes?

Para nosso planejamento, é importante separar o gerenciamento das imagens de referência do ciclo de vida das máquinas virtuais já provisionadas.

A atualização de uma fonte utilizada na criação de novos discos não deve ser tratada como mecanismo de atualização do sistema operacional de VMs existentes.

Da mesma forma, a atualização dos workers RHCOS de um Hosted Cluster deve seguir o ciclo de vida administrado pelo HyperShift e pelos NodePools, que estudaremos posteriormente.

---

## 16. Aplicação do CDI e da clonagem aos workers RHCOS de HCP

Chegamos à parte mais importante desta aula para nossa arquitetura.

Quando criarmos um Hosted Cluster sobre OpenShift Virtualization, o HyperShift precisará provisionar máquinas virtuais que executarão o Red Hat Enterprise Linux CoreOS.

Cada worker precisa receber um disco de sistema operacional apropriado para a versão do OpenShift utilizada pelo Hosted Cluster.

A infraestrutura de virtualização precisa disponibilizar esse conteúdo e os respectivos volumes.

### 16.1. Fluxo lógico de provisionamento

```mermaid
flowchart TB
    HC["HostedCluster"]
    NP["NodePool<br/>3 replicas"]

    CONTROLLERS["Controllers de provisionamento<br/>da infraestrutura KubeVirt"]

    IMAGE["Imagem RHCOS"]

    STORAGE["Preparação dos discos<br/>Importação ou clonagem"]

    PVC1["PVC Root Disk 01"]
    PVC2["PVC Root Disk 02"]
    PVC3["PVC Root Disk 03"]

    VM1["Worker VM 01"]
    VM2["Worker VM 02"]
    VM3["Worker VM 03"]

    NODE1["Node 01"]
    NODE2["Node 02"]
    NODE3["Node 03"]

    HC --> NP
    NP --> CONTROLLERS

    CONTROLLERS --> STORAGE
    IMAGE --> STORAGE

    STORAGE --> PVC1
    STORAGE --> PVC2
    STORAGE --> PVC3

    PVC1 --> VM1
    PVC2 --> VM2
    PVC3 --> VM3

    VM1 --> NODE1
    VM2 --> NODE2
    VM3 --> NODE3
```

O fluxo apresenta as dependências lógicas do provisionamento. A documentação específica de cache do HCP 4.22 descreve a importação e clonagem dos PVCs, mas não detalha, nesse procedimento, toda a sequência interna de criação dos DataVolumes pelos controllers do HyperShift.

Por isso, não devemos presumir uma relação fixa de um DataVolume visível para cada recurso intermediário sem verificar os objetos efetivamente criados no ambiente.

### 16.2. Boot source convencional versus imagem do worker HCP

Precisamos separar os dois mecanismos.

| Característica | Boot source convencional | Imagem dos workers HCP |
|---|---|---|
| Finalidade | Criação de VMs convencionais | Provisionamento de workers OpenShift |
| Sistema operacional | RHEL, CentOS e outros | RHCOS |
| Gerenciamento principal | OpenShift Virtualization e CDI | HyperShift e infraestrutura de provisionamento |
| Seleção da imagem | Fonte escolhida para a VM | Associada ao ciclo de provisionamento do Hosted Cluster |
| Atualizações | Gerenciamento de boot sources | Ciclo de vida do Hosted Cluster e NodePool |
| Otimização por clonagem | Disponível conforme configuração | Disponível por meio do cache de imagens KubeVirt |

O HyperShift possui um mecanismo específico de cache para otimizar o provisionamento das imagens de seus workers.

Não precisamos transformar manualmente uma boot source convencional de RHEL ou CentOS em imagem de worker OpenShift.

---

## 17. KubeVirt VM Image Caching no HyperShift

O OpenShift Container Platform 4.22 disponibiliza um mecanismo de cache de imagens de VMs KubeVirt para Hosted Clusters.

Esse recurso possui dois objetivos principais:

- Reduzir o tempo de inicialização e provisionamento dos workers.
- Otimizar o consumo de armazenamento quando o backend oferece recursos adequados de clonagem.

A configuração é realizada durante a criação do Hosted Cluster utilizando:

```bash
--root-volume-cache-strategy=PVC
```

### 17.1. Funcionamento do cache

A documentação oficial descreve o seguinte processo:

1. A imagem da máquina virtual é importada para um PVC associado ao Hosted Cluster.
2. Para cada nova VM adicionada como worker, um clone individual desse PVC é criado.
3. Cada worker utiliza seu próprio disco de sistema operacional.
4. A imagem de referência pode ser reutilizada durante o provisionamento.

```mermaid
flowchart TB
    IMG["Imagem RHCOS"]

    IMPORT["Importação inicial"]

    CACHE["PVC de cache<br/>Associado ao Hosted Cluster"]

    CLONE1["Clone do root disk 01"]
    CLONE2["Clone do root disk 02"]
    CLONE3["Clone do root disk 03"]
    CLONE4["Clone do root disk 04"]

    VM1["Worker VM 01"]
    VM2["Worker VM 02"]
    VM3["Worker VM 03"]
    VM4["Worker VM 04"]

    IMG --> IMPORT
    IMPORT --> CACHE

    CACHE --> CLONE1
    CACHE --> CLONE2
    CACHE --> CLONE3
    CACHE --> CLONE4

    CLONE1 --> VM1
    CLONE2 --> VM2
    CLONE3 --> VM3
    CLONE4 --> VM4

    style CACHE fill:#dbeafe,stroke:#2563eb,color:#000
```

Observe que os workers recebem clones individuais.

Eles não executam utilizando simultaneamente o mesmo disco de sistema operacional.

### 17.2. Pré-requisitos de armazenamento

A documentação do HCP 4.22 estabelece que a utilização do cache de imagens requer uma StorageClass capaz de oferecer:

- Smart cloning.
- Acesso `ReadWriteMany` (RWX).

Para nossa arquitetura, combinaremos esses requisitos com as recomendações de desempenho estudadas anteriormente.

| Capacidade | Finalidade |
|---|---|
| RWX | Mobilidade dos workers |
| Block | Desempenho dos discos virtuais |
| Smart cloning | Cache e clonagem eficiente das imagens |
| Snapshots compatíveis | Atendimento à estratégia de smart cloning por snapshot |
| Copy-on-write | Possível economia adicional de capacidade física |

A recomendação de Block vem dos requisitos gerais de armazenamento para virtualização. O procedimento específico de cache destaca smart cloning e RWX.

### 17.3. Configuração durante a criação do Hosted Cluster

A documentação apresenta um comando semelhante ao seguinte.

```bash
hcp create cluster kubevirt \
  --name hc-prod-01 \
  --node-pool-replicas 3 \
  --pull-secret /caminho/pull-secret.json \
  --memory 8Gi \
  --cores 2 \
  --root-volume-cache-strategy=PVC
```

Podemos relacioná-lo aos parâmetros de armazenamento estudados na aula anterior.

```bash
hcp create cluster kubevirt \
  --name hc-prod-01 \
  --node-pool-replicas 3 \
  --pull-secret /caminho/pull-secret.json \
  --memory 8Gi \
  --cores 2 \
  --root-volume-storage-class=storage-virt \
  --root-volume-cache-strategy=PVC \
  --etcd-storage-class=storage-etcd \
  --infra-storage-class-mapping=storage-hcp-apps/storage-prod
```

O segundo exemplo combina os parâmetros documentados de armazenamento para fins didáticos. Os nomes das classes são fictícios, e os valores de CPU e memória não representam o dimensionamento recomendado para produção.

O procedimento completo de criação e os demais pré-requisitos do Hosted Cluster serão estudados na Fase 4.

### 17.4. Benefício durante a expansão de um NodePool

Considere o seguinte cenário.

Inicialmente, o Hosted Cluster possui três workers.

```text
NodePool hc-prod-01-workers

Replicas: 3
```

Posteriormente, precisamos expandi-lo para oito workers.

```text
NodePool hc-prod-01-workers

Replicas: 8
```

Com o cache disponível e adequado à imagem necessária, os novos discos podem ser produzidos a partir do PVC de referência.

```mermaid
flowchart TB
    CACHE["PVC de cache RHCOS"]

    subgraph INITIAL["Workers existentes"]
        W1["Worker 01"]
        W2["Worker 02"]
        W3["Worker 03"]
    end

    subgraph NEW["Expansão do NodePool"]
        W4["Worker 04"]
        W5["Worker 05"]
        W6["Worker 06"]
        W7["Worker 07"]
        W8["Worker 08"]
    end

    CACHE --> W1
    CACHE --> W2
    CACHE --> W3

    CACHE -->|"Novos clones"| W4
    CACHE --> W5
    CACHE --> W6
    CACHE --> W7
    CACHE --> W8

    style CACHE fill:#dbeafe,stroke:#2563eb,color:#000
    style NEW fill:#dcfce7,stroke:#16a34a,color:#000
```

O benefício se torna especialmente relevante em ambientes com:

- Expansões frequentes de NodePools.
- Provisionamento simultâneo de diversos Hosted Clusters.
- Substituição de workers.
- Necessidade de reduzir o tempo de criação de VMs.
- Limitação de banda para transferência das imagens.

A documentação descreve o PVC de cache como associado ao Hosted Cluster. Não devemos assumir a existência de um cache global compartilhado automaticamente entre todos os Hosted Clusters.

---

## 18. Copy-on-write e impacto no dimensionamento

A documentação informa que o cache pode reduzir ainda mais o consumo físico de armazenamento quando a StorageClass suporta clonagem copy-on-write.

### 18.1. Clonagem com cópia integral

Considere uma imagem de referência contendo 8 GiB de dados.

Se criarmos dez cópias integrais desse conteúdo, teremos aproximadamente 80 GiB de dados copiados, além da imagem de referência e das demais sobrecargas do backend.

```mermaid
flowchart TB
    BASE["Imagem base<br/>8 GiB"]

    BASE --> C1["Clone 01<br/>8 GiB"]
    BASE --> C2["Clone 02<br/>8 GiB"]
    BASE --> C3["Clone 03<br/>8 GiB"]
    BASE --> C4["Clone 04<br/>8 GiB"]
```

### 18.2. Clonagem copy-on-write

Em uma implementação copy-on-write, os clones podem compartilhar inicialmente os dados de referência e consumir armazenamento adicional conforme seus conteúdos são modificados.

```mermaid
flowchart TB
    BASE["Dados compartilhados<br/>da imagem de referência"]

    C1["Worker 01"]
    C2["Worker 02"]
    C3["Worker 03"]

    D1["Alterações individuais 01"]
    D2["Alterações individuais 02"]
    D3["Alterações individuais 03"]

    C1 --> BASE
    C2 --> BASE
    C3 --> BASE

    C1 --> D1
    C2 --> D2
    C3 --> D3

    style BASE fill:#dbeafe,stroke:#2563eb,color:#000
```

O ganho de capacidade depende da implementação do backend, das políticas de proteção dos dados e do volume de alterações realizadas nos clones.

### 18.3. Capacidade lógica versus utilização física

Considere que cada worker solicite um disco de 120 GiB.

| Quantidade de workers | Capacidade lógica solicitada |
|---|---:|
| 3 | 360 GiB |
| 5 | 600 GiB |
| 10 | 1.200 GiB |
| 20 | 2.400 GiB |
| 50 | 6.000 GiB |

Mesmo utilizando copy-on-write, a capacidade lógica solicitada pelos PVCs continua sendo um elemento importante do planejamento.

A economia física inicial não garante que todos os volumes permanecerão pequenos ao longo do tempo.

> **Recomendação para produção:** considere o crescimento potencial dos discos individuais e monitore separadamente capacidade lógica provisionada, capacidade física consumida e espaço disponível no backend.

---

## 19. Troubleshooting de importação e clonagem

Agora temos elementos suficientes para construir uma metodologia de diagnóstico.

### 19.1. Comandos iniciais

No namespace onde o provisionamento está ocorrendo:

```bash
oc get dv,pvc,pods -n virt-lab
```

```bash
oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

Para um determinado DataVolume:

```bash
oc describe dv rhel9-base -n virt-lab
```

```bash
oc get dv rhel9-base -n virt-lab -o yaml
```

Para filtrar os eventos relacionados ao recurso:

```bash
oc get events -n virt-lab \
  --field-selector involvedObject.name=rhel9-base
```

Para examinar as condições:

```bash
oc get dv rhel9-base \
  -n virt-lab \
  -o json | jq -r '
    .status.conditions[]
    | [
        .type,
        .status,
        .reason,
        .message
      ]
    | @tsv
  '
```

### 19.2. Cenário 1 — DataVolume existe, mas o PVC não foi criado

```text
DataVolume: existente
PVC: inexistente
```

Investigue inicialmente:

```bash
oc describe dv rhel9-base -n virt-lab
```

```bash
oc get storageprofile storage-virt -o yaml
```

```bash
oc get sc storage-virt -o yaml
```

Verifique:

- Existência da StorageClass.
- Parâmetros informados no DataVolume.
- Reconhecimento do provisionador pelo CDI.
- `claimPropertySets` do StorageProfile.
- Eventos relacionados à solicitação.

Uma causa documentada é a ausência simultânea dos parâmetros necessários no DataVolume e no StorageProfile.

### 19.3. Cenário 2 — ImportScheduled por tempo excessivo

```text
NAME         PHASE             PROGRESS
rhel9-base   ImportScheduled   N/A
```

A documentação indica como possível causa a indisponibilidade de um volume persistente correspondente à solicitação.

Consulte:

```bash
oc get pvc -n virt-lab
```

```bash
oc describe pvc rhel9-base -n virt-lab
```

```bash
oc get sc storage-virt -o yaml
```

Avalie também o `volumeBindingMode` da classe e os eventos dos consumidores.

### 19.4. Cenário 3 — Erros HTTP 401 ou 403

Exemplo ilustrativo:

```text
HTTP 401 Unauthorized
```

ou:

```text
HTTP 403 Forbidden
```

Nesse caso, investigue a autenticação configurada para a origem.

```bash
oc get dv rhel9-base \
  -n virt-lab \
  -o jsonpath='{.spec.source.http.secretRef}{"\n"}'
```

Verifique a existência do Secret:

```bash
oc get secret image-server-credentials \
  -n virt-lab
```

Confirme que as chaves necessárias existem, sem exibir seus valores:

```bash
oc get secret image-server-credentials \
  -n virt-lab \
  -o json | jq '.data | keys'
```

Resultado esperado:

```json
[
  "password",
  "username"
]
```

### 19.5. Cenário 4 — Erros de certificado TLS

Uma importação HTTPS pode falhar quando o CDI não possui a autoridade certificadora necessária para confiar no servidor.

Exemplo ilustrativo:

```text
x509: certificate signed by unknown authority
```

Verifique a referência à CA:

```bash
oc get dv rhel9-base \
  -n virt-lab \
  -o jsonpath='{.spec.source.http.certConfigMap}{"\n"}'
```

Depois consulte o ConfigMap:

```bash
oc get configmap image-server-ca \
  -n virt-lab
```

O procedimento documentado consiste em disponibilizar o certificado da CA por meio de um ConfigMap e referenciá-lo no campo `certConfigMap`.

### 19.6. Cenário 5 — Importer Pod em CrashLoopBackOff

```bash
oc get pods -n virt-lab
```

Exemplo:

```text
NAME                    READY   STATUS
importer-rhel9-base     0/1     CrashLoopBackOff
```

Consulte os logs:

```bash
oc logs importer-rhel9-base \
  -n virt-lab \
  --tail=100
```

Para examinar a execução anterior do container, quando disponível:

```bash
oc logs importer-rhel9-base \
  -n virt-lab \
  --previous
```

A documentação relaciona esse cenário a possíveis problemas de formato ou corrupção da imagem.

Verifique:

- Integridade da imagem.
- Formato disponibilizado.
- Origem correta dos dados.
- Mensagens do processo de conversão.

### 19.7. Cenário 6 — Scratch space required

Durante determinadas operações de importação ou conversão, o CDI pode precisar de armazenamento temporário adicional.

Esse armazenamento é chamado de **scratch space**.

```mermaid
flowchart LR
    SOURCE["Imagem de origem"]
    IMPORTER["Importer Pod"]
    SCRATCH["Volume temporário<br/>Scratch space"]
    TARGET["PVC de destino"]

    SOURCE --> IMPORTER
    IMPORTER <--> SCRATCH
    IMPORTER --> TARGET
```

Caso a operação apresente uma mensagem semelhante a:

```text
Scratch space required
```

Verifique:

```bash
oc get pvc -n virt-lab
```

```bash
oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

```bash
oc get cdi -o yaml
```

A documentação orienta verificar a disponibilidade de storage temporário e a configuração da StorageClass utilizada para scratch space.

Esse detalhe é importante porque uma operação pode exigir capacidade adicional além daquela solicitada para o disco definitivo.

### 19.8. Cenário 7 — Clonagem mais lenta que o esperado

Considere que uma imagem de referência esteja disponível, mas a criação de novos discos ainda demore vários minutos e gere tráfego elevado.

Verifique:

```bash
oc get storageprofile storage-virt -o yaml
```

```bash
oc get volumesnapshotclass
```

```bash
oc get pods -n virt-lab
```

```bash
oc describe dv vm-rhel9-01-rootdisk \
  -n virt-lab
```

Investigue se:

- A estratégia selecionada é `copy`.
- A classe oferece snapshots compatíveis.
- Os volume modes de origem e destino são iguais.
- O CSI suporta o método desejado.
- O provisionador foi reconhecido pelo CDI.

A clonagem host-assisted pode estar funcionando corretamente e, mesmo assim, apresentar um custo operacional superior ao de uma clonagem realizada diretamente pelo storage.

---

## 20. Troubleshooting aplicado ao provisionamento de workers HCP

Considere um Hosted Cluster com a seguinte situação.

```text
HostedCluster: disponível
Control Plane: disponível
NodePool desejado: 3 workers
Workers disponíveis: 0
```

Ao investigar o Management Cluster, você encontra solicitações de provisionamento de máquinas virtuais, mas os discos ainda não estão preparados.

O diagnóstico deve seguir a cadeia de dependências.

```mermaid
flowchart TD
    NP["NodePool não provisiona workers"]

    VM{"Recursos de VM<br/>foram criados?"}

    DISK{"Discos foram<br/>provisionados?"}

    DV{"Preparação dos dados<br/>foi concluída?"}

    VMI{"VMI está Running?"}

    BOOT{"RHCOS iniciou?"}

    READY{"Node está Ready?"}

    A["Investigar controllers<br/>do HyperShift"]
    B["Investigar PVC, StorageClass<br/>StorageProfile e CSI"]
    C["Investigar CDI, importação<br/>cache e clonagem"]
    D["Investigar scheduling<br/>e virt-launcher"]
    E["Investigar console da VM<br/>e boot do RHCOS"]
    F["Investigar Ignition, API<br/>rede e kubelet"]
    OK["Worker operacional"]

    NP --> VM

    VM -->|Não| A
    VM -->|Sim| DISK

    DISK -->|Não| B
    DISK -->|Sim| DV

    DV -->|Não| C
    DV -->|Sim| VMI

    VMI -->|Não| D
    VMI -->|Sim| BOOT

    BOOT -->|Não| E
    BOOT -->|Sim| READY

    READY -->|Não| F
    READY -->|Sim| OK
```

### 20.1. Inventário inicial no Management Cluster

```bash
oc get hostedcluster -A
```

```bash
oc get nodepool -A
```

```bash
oc get vm -A
```

```bash
oc get vmi -A -o wide
```

```bash
oc get dv -A
```

```bash
oc get pvc -A
```

Depois de identificar o namespace correspondente às VMs do Hosted Cluster:

```bash
oc get vm,vmi,dv,pvc,pods -n <namespace>
```

### 20.2. Identificando o domínio da falha

| Sintoma | Camada prioritária de investigação |
|---|---|
| NodePool sem recursos de infraestrutura | HyperShift e controllers de provisionamento |
| Solicitação de disco sem PVC | CDI e StorageProfile |
| PVC Pending | CSI, StorageClass e capacidade |
| PVC Bound com importação incompleta | CDI e origem da imagem |
| Falha ao preparar o cache | Importação e armazenamento da imagem de referência |
| Falha nos clones | Estratégia de clonagem, CSI e snapshots |
| Disco preparado e Pod Pending | Scheduling e recursos físicos |
| VMI Running e sistema operacional não inicializa | Disco de boot e console |
| RHCOS inicializado e node não registrado | Ignition, API, rede e kubelet |

### 20.3. Falhas compartilhadas entre múltiplos workers

Quando diversos workers apresentam falhas semelhantes durante o provisionamento, devemos procurar primeiro dependências compartilhadas.

Por exemplo:

- StorageClass comum.
- StorageProfile incorreto.
- CSI indisponível.
- Falha de acesso à imagem de referência.
- Certificado expirado.
- Cache de imagem não preparado.
- VolumeSnapshotClass incompatível.
- Capacidade insuficiente no backend.

Em um Hosted Cluster com cache habilitado, uma falha na preparação da imagem de referência pode comprometer a criação de diversos novos workers.

Essa hipótese merece investigação antes de executar intervenções individuais nas VMs.

> **Recomendação operacional:** durante o troubleshooting de workers gerenciados pelo HyperShift, preserve os recursos de cache, DataVolumes e PVCs até identificar claramente sua propriedade e finalidade. A exclusão manual de um recurso compartilhado pode ampliar o impacto da falha.

---

## 21. Comandos essenciais para consulta rápida

### Componentes do CDI

```bash
oc get pods -n openshift-cnv | grep cdi

oc get deployments -n openshift-cnv | grep cdi

oc api-resources --api-group=cdi.kubevirt.io
```

### DataVolumes

```bash
oc get dv -A

oc get dv -n virt-lab -w

oc describe dv <nome> -n virt-lab
```

### Condições de um DataVolume

```bash
oc get dv <nome> \
  -n virt-lab \
  -o json | jq '.status.conditions'
```

### StorageProfiles

```bash
oc get storageprofile

oc get storageprofile <storageclass> -o yaml
```

### Estratégias de clonagem

```bash
oc get storageprofile -o json | jq -r '
  .items[]
  | [
      .metadata.name,
      (.spec.cloneStrategy // "automatico"),
      (.status.cloneStrategy // "nao-informado")
    ]
  | @tsv
'
```

### Snapshots

```bash
oc get volumesnapshotclass

oc get volumesnapshot -A
```

### Boot sources

```bash
oc get datasource -A

oc get dataimportcron -A

oc get dv -n openshift-virtualization-os-images

oc get pvc -n openshift-virtualization-os-images
```

### Eventos de provisionamento

```bash
oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

Os comandos são exemplos administrativos para o laboratório. Nenhuma operação foi executada em um cluster real durante esta aula.

---

## 22. O que precisamos dominar antes de avançar

Ao concluir esta aula, considere os seguintes critérios de aprendizado.

- [ ] Compreender a diferença entre CDI e CSI.
- [ ] Explicar por que um PVC `Bound` ainda pode não estar pronto para inicializar uma VM.
- [ ] Identificar a responsabilidade de um DataVolume.
- [ ] Interpretar as condições `Bound`, `Running` e `Ready`.
- [ ] Compreender como o StorageProfile influencia a preparação dos discos.
- [ ] Diferenciar importação de clonagem.
- [ ] Diferenciar as estratégias `copy`, `snapshot` e `csi-clone`.
- [ ] Verificar se uma StorageClass possui VolumeSnapshotClass compatível.
- [ ] Compreender as funções de DataSource e DataImportCron.
- [ ] Diferenciar as boot sources convencionais das imagens gerenciadas para workers HCP.
- [ ] Explicar o funcionamento de `--root-volume-cache-strategy=PVC`.
- [ ] Compreender os benefícios e as limitações do copy-on-write.
- [ ] Diagnosticar falhas iniciais de importação e clonagem.
- [ ] Identificar quando uma falha na criação de workers pertence à camada de armazenamento.

Não considero necessário, neste momento, aprofundar a implementação interna dos controllers do CDI, todas as modalidades de upload, personalizações avançadas de boot sources ou estratégias específicas de clonagem entre diferentes fabricantes de storage.

Esses assuntos podem ser estudados conforme as necessidades do ambiente escolhido.

Para nosso objetivo de implantação e sustentação de HCP, o conhecimento desenvolvido nas Aulas 04 e 05 fornece a base para avaliar o armazenamento e acompanhar o provisionamento dos discos virtuais.

---

## 23. Próxima aula

Na **Aula 06 — Arquitetura de rede das VMs, OVN-Kubernetes e Multus**, iniciaremos o estudo da camada de networking do OpenShift Virtualization.

Precisaremos compreender especialmente:

- Como uma VM se conecta à rede do OpenShift.
- Relação entre as interfaces da VM e as interfaces do `virt-launcher`.
- Pod Network.
- Network binding.
- Masquerade e bridge.
- Redes secundárias.
- Multus.
- NetworkAttachmentDefinition.
- Comunicação entre VMs e recursos externos.
- Implicações para os workers KubeVirt dos Hosted Clusters.

O objetivo será compreender a conectividade das máquinas virtuais antes de avançarmos para a preparação das interfaces físicas, VLANs e bridges na Aula 07.

**Pergunta sugerida para continuidade:**

> Vamos continuar a Fase 3, Aula 06. Explique a arquitetura de rede das máquinas virtuais no OpenShift Virtualization 4.22, incluindo OVN-Kubernetes, Pod Network, virt-launcher, masquerade, bridge, Multus, NetworkAttachmentDefinition e as implicações para os workers KubeVirt dos Hosted Clusters. Utilize exclusivamente o MCP da Red Hat.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Virtualization 4.22

1. [Containerized Data Importer (CDI) Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_cdi_operator)  
   Arquitetura do CDI Operator, API de upload, proxy e Pods auxiliares de importação.

2. [Import a VM image from an HTTP or HTTPS source](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-proc_importing_vm_image_from_http_source)  
   Criação de DataVolumes, importação de imagens, autenticação, certificados e validação dos PVCs.

3. [Troubleshoot data volume imports](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-ref_troubleshooting_datavolume_imports)  
   Condições dos DataVolumes, comandos de diagnóstico, falhas de importação, certificados, autenticação e scratch space.

4. [Customize the storage profile](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_customizing_storage_profile)  
   Integração entre StorageProfiles, DataVolumes e parâmetros utilizados no provisionamento de PVCs.

5. [Set a default cloning strategy with a storage profile](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_customizing_storage_profile_default_cloning_strategy)  
   Estratégias de clonagem `snapshot`, `copy` e `csi-clone`.

6. [Clone a PVC to a data volume](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-conditional_virt_cloning_pvc_to_dv_cli)  
   Clonagem de PVCs, pré-requisitos para smart cloning, compatibilidade entre modos de volume e independência do disco clonado.

7. [Automatic boot source updates](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_automatic_bootsource_updates_intro)  
   Gerenciamento de imagens de referência, snapshots, atualizações automáticas e retenção de versões.

8. [Manage automatic updates for all system-defined boot sources](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_managing_auto_update_all_system_boot_sources)  
   Gerenciamento das importações automáticas, consumo de recursos e considerações para ambientes desconectados.

9. [Verify the status of a boot source](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_verify_status_bootsource_update)  
   Verificação de boot sources comuns e personalizadas por meio do recurso HyperConverged.

### Red Hat OpenShift Container Platform 4.22

10. [Storage for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2)  
    Configuração de armazenamento para imagens das VMs, root volumes, KubeVirt CSI e etcd dos Hosted Clusters.

11. [Enabling KubeVirt VM image caching](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_image_caching_2)  
    Funcionamento do cache de imagens dos workers HCP, clonagem individual dos PVCs, requisitos de smart cloning e RWX, copy-on-write e configuração de `--root-volume-cache-strategy=PVC`.

---

<a name="aula-06"></a>

## Aula 06 — Arquitetura de rede das VMs, OVN-Kubernetes e Multus

[↑ Voltar ao índice](#indice)

**Fase 3 — OpenShift Virtualization**  
**Versões de referência — OpenShift Virtualization 4.22 e OpenShift Container Platform 4.22**

---

## 1. Objetivo da aula

Nas aulas anteriores, estudamos como uma máquina virtual é criada, executada e recebe seus discos de armazenamento persistente.

Agora precisamos compreender como essa máquina virtual se comunica com:

- Outras máquinas virtuais.
- Pods do Management Cluster.
- Serviços internos do OpenShift.
- Redes físicas externas.
- Hosted Control Planes.
- Outros workers do mesmo Hosted Cluster.

A arquitetura de rede merece atenção especial porque, no nosso cenário, teremos um cluster OpenShift executando dentro de uma infraestrutura de virtualização que também é um cluster OpenShift.

Isso significa que teremos diferentes camadas de networking, cada uma com seus próprios recursos, endereços IP, interfaces e mecanismos de encaminhamento de tráfego.

Ao final desta aula, você deverá compreender:

- Como uma VM utiliza a rede do Pod `virt-launcher`.
- O papel do OVN-Kubernetes na conectividade das VMs.
- As diferenças entre os modos `masquerade` e `bridge`.
- Como Multus e NetworkAttachmentDefinition permitem conectar VMs a redes adicionais.
- Como os workers KubeVirt dos Hosted Clusters recebem suas interfaces.
- Quais são as implicações dessas escolhas para Live Migration e troubleshooting.

A preparação das interfaces físicas, bonds, VLANs e bridges utilizando NMState será abordada na Aula 07.

---

## 2. Mudança de paradigma em relação ao VMware

No VMware vSphere, você provavelmente está acostumado com uma arquitetura semelhante à seguinte.

```mermaid
flowchart TB
    subgraph ESXI["Servidor ESXi"]
        subgraph VM["Virtual Machine"]
            OS["Sistema operacional"]
            VNIC["Virtual NIC"]
            OS --> VNIC
        end

        PG["Port Group<br/>VLAN 120"]
        VSW["vSwitch / vDS"]
        PNIC["Interface física"]

        VNIC --> PG
        PG --> VSW
        VSW --> PNIC
    end

    PNIC --> SW["Switch físico"]
    SW --> NET["Rede corporativa"]
```

Para conectar uma VM a determinada rede, normalmente você seleciona um Port Group associado a um vSwitch ou Distributed Virtual Switch.

No OpenShift Virtualization, existem mecanismos diferentes para realizar essa conexão.

Podemos utilizar a rede padrão do cluster ou conectar a VM a redes adicionais.

| VMware vSphere | OpenShift Virtualization |
|---|---|
| ESXi Host | Node físico do Management Cluster |
| Virtual NIC | Interface definida na VirtualMachine |
| Port Group | Conceitualmente, uma rede definida por NAD ou outro recurso de rede |
| vSwitch | Linux bridge ou infraestrutura OVN/OVS, conforme a arquitetura |
| Distributed Virtual Switch | Não possui uma equivalência direta |
| Uplink | Interface física ou bond do servidor |
| VLAN associada ao Port Group | Configuração da rede secundária e infraestrutura física |
| Adição de uma segunda vNIC | Adição de uma interface e uma rede na VM |

A principal diferença é que uma máquina virtual pode utilizar diretamente a infraestrutura de networking do Kubernetes por intermédio de seu Pod `virt-launcher`.

Isso permite que uma VM participe da rede interna do OpenShift sem exigir, necessariamente, um endereço IP da rede física corporativa.

---

## 3. As camadas de rede da nossa arquitetura

Antes de estudar os recursos individualmente, precisamos visualizar a arquitetura completa.

```mermaid
flowchart TB
    subgraph PHYSICAL["Infraestrutura física"]
        SW["Switches físicos"]
        VLAN["VLANs e redes corporativas"]
        NIC["Interfaces físicas / bond"]

        SW --- VLAN
        VLAN --- NIC
    end

    subgraph MGMT["Management Cluster — Bare Metal"]
        OVN1["OVN-Kubernetes<br/>Management Cluster"]
        MULTUS1["Multus<br/>Management Cluster"]

        subgraph LAUNCHER["Pod virt-launcher"]
            PODNET["Interface da rede de Pods"]
            SECONDARY["Interface de rede adicional"]
            QEMU["QEMU / KVM"]
        end

        OVN1 --- PODNET
        MULTUS1 --- SECONDARY

        PODNET --- QEMU
        SECONDARY --- QEMU
    end

    subgraph WORKER["Worker virtual — RHCOS"]
        VNIC1["Interface virtual principal"]
        VNIC2["Interface virtual adicional"]
        OVN2["OVN-Kubernetes<br/>Hosted Cluster"]

        VNIC1 --- OVN2
        VNIC2 --- RHCOS["Sistema operacional"]
    end

    subgraph HOSTED["Workloads do Hosted Cluster"]
        APP1["Pod aplicação A"]
        APP2["Pod aplicação B"]
    end

    NIC --- OVN1
    NIC --- MULTUS1

    QEMU --- VNIC1
    QEMU --- VNIC2

    OVN2 --- APP1
    OVN2 --- APP2
```

O diagrama é conceitual e representa uma VM com duas interfaces, sendo a segunda opcional.

Observe que podemos encontrar duas instâncias distintas de OVN-Kubernetes nessa arquitetura.

| Camada | Responsabilidade |
|---|---|
| Rede física | Conectividade entre servidores, switches, gateways e redes externas |
| OVN-Kubernetes do Management Cluster | Rede de Pods e Services do cluster que hospeda a virtualização |
| Rede da VM | Conectividade do sistema operacional convidado |
| OVN-Kubernetes do Hosted Cluster | Rede de Pods e Services do cluster consumidor |
| Redes adicionais | Conectividade específica por interfaces secundárias |

Essa separação será fundamental quando precisarmos diagnosticar uma falha de comunicação.

---

## 4. OVN-Kubernetes no OpenShift Virtualization

O OVN-Kubernetes é o provedor de rede padrão do OpenShift Container Platform 4.22.

Ele implementa a infraestrutura virtualizada responsável pela conectividade e aplicação de políticas de rede entre os nodes do cluster.

Como você já possui experiência com OVN-Kubernetes em ambientes tradicionais, vamos nos concentrar em sua relação com as máquinas virtuais.

### 4.1. Componentes relevantes

| Componente | Responsabilidade |
|---|---|
| OVN | Representar e administrar a topologia lógica da rede |
| Open vSwitch — OVS | Executar o encaminhamento de tráfego nos nodes |
| OVN Northbound Database | Armazenar a configuração lógica desejada |
| `ovn-northd` | Traduzir a configuração lógica para o modelo de encaminhamento do OVN |
| OVN Southbound Database | Armazenar o estado utilizado pelos componentes de execução |
| `ovn-controller` | Programar o encaminhamento local no OVS |
| OVN-Kubernetes | Integrar os recursos Kubernetes à arquitetura OVN |

Fluxo simplificado:

```mermaid
flowchart TB
    API["OpenShift API"]
    OVNK["OVN-Kubernetes"]
    NB["OVN Northbound DB"]
    NORTHD["ovn-northd"]
    SB["OVN Southbound DB"]

    API --> OVNK
    OVNK --> NB
    NB --> NORTHD
    NORTHD --> SB

    subgraph NODE1["worker-0"]
        C1["ovn-controller"]
        OVS1["Open vSwitch"]
        P1["Pod virt-launcher"]

        C1 --> OVS1
        OVS1 --- P1
    end

    subgraph NODE2["worker-2"]
        C2["ovn-controller"]
        OVS2["Open vSwitch"]
        P2["Pod virt-launcher"]

        C2 --> OVS2
        OVS2 --- P2
    end

    SB --> C1
    SB --> C2

    OVS1 <-->|"Overlay Geneve"| OVS2
```

O diagrama representa as responsabilidades funcionais e simplifica a distribuição interna dos componentes do OVN.

### 4.2. O que muda quando o Pod executa uma VM?

Para a rede padrão do Management Cluster, o `virt-launcher` continua sendo um Pod conectado à infraestrutura de networking do OpenShift.

A diferença aparece dentro do ambiente de execução desse Pod.

Em vez de uma aplicação consumindo diretamente a conectividade do container, temos uma máquina virtual com sua própria interface de rede e seu próprio sistema operacional.

É necessário estabelecer uma conexão entre:

- A interface disponibilizada ao Pod.
- O ambiente de virtualização.
- A interface virtual apresentada ao sistema operacional convidado.

Essa função está relacionada ao conceito de **network binding**.

---

## 5. O papel do virt-launcher na conectividade da VM

Na Aula 03, estudamos que o `virt-launcher` hospeda o ambiente de execução da máquina virtual.

Agora vamos observar sua responsabilidade sob a perspectiva de rede.

### 5.1. Aplicação convencional em um Pod

```mermaid
flowchart TB
    subgraph NODE["Node físico"]
        subgraph POD["Pod convencional"]
            APP["Aplicação"]
            ETH["Interface eth0"]

            APP --> ETH
        end

        OVS["Open vSwitch"]

        ETH --> OVS
    end

    OVS --> NETWORK["Rede do OpenShift"]
```

A aplicação utiliza a pilha de rede disponível no ambiente do Pod.

### 5.2. Máquina virtual executada em um Pod

```mermaid
flowchart TB
    subgraph NODE["Node físico"]

        subgraph POD["Pod virt-launcher"]

            subgraph VM["Máquina virtual"]
                APP["Aplicação"]
                OS["Kernel do sistema operacional convidado"]
                VNIC["Interface virtual"]

                APP --> OS
                OS --> VNIC
            end

            QEMU["QEMU"]
            BIND["Network binding"]
            ETH["Interface de rede do Pod"]

            VNIC --> QEMU
            QEMU --> BIND
            BIND --> ETH

        end

        OVS["Open vSwitch"]
        ETH --> OVS
    end

    OVS --> NETWORK["Rede do Management Cluster"]
```

A VM possui uma pilha de rede independente dentro do sistema operacional convidado.

Isso introduz pontos adicionais de configuração e diagnóstico.

Uma falha pode ocorrer:

1. Na rede do Management Cluster.
2. Na criação da interface do Pod.
3. No mecanismo de binding.
4. Na interface virtual da VM.
5. Na configuração IP do sistema operacional convidado.
6. Nas rotas utilizadas pelo guest.

Portanto, o fato de o Pod `virt-launcher` estar em estado `Running` não comprova que o sistema operacional convidado tenha conectividade funcional.

---

## 6. Networks e Interfaces na definição da VirtualMachine

Na configuração de uma VM, existem dois campos fundamentais para networking.

```yaml
spec.template.spec.networks
```

```yaml
spec.template.spec.domain.devices.interfaces
```

Apesar de relacionados, eles possuem responsabilidades diferentes.

### 6.1. Networks

O campo `networks` identifica as redes que serão disponibilizadas à máquina virtual.

Exemplo utilizando a rede padrão de Pods:

```yaml
networks:
  - name: default
    pod: {}
```

Exemplo utilizando uma rede adicional:

```yaml
networks:
  - name: rede-corporativa
    multus:
      networkName: vlan120
```

### 6.2. Interfaces

O campo `interfaces` determina como essas redes serão apresentadas à máquina virtual.

Exemplo:

```yaml
domain:
  devices:
    interfaces:
      - name: default
        masquerade: {}

      - name: rede-corporativa
        bridge: {}
```

### 6.3. Associação pelo campo name

Considere a configuração combinada.

```yaml
spec:
  template:
    spec:
      domain:
        devices:
          interfaces:
            - name: default
              masquerade: {}

            - name: rede-corporativa
              bridge: {}

      networks:
        - name: default
          pod: {}

        - name: rede-corporativa
          multus:
            networkName: vlan120
```

A associação entre as interfaces e as redes é realizada pelo campo `name`.

```mermaid
flowchart LR
    subgraph INTERFACES["domain.devices.interfaces"]
        I1["default<br/>masquerade"]
        I2["rede-corporativa<br/>bridge"]
    end

    subgraph NETWORKS["networks"]
        N1["default<br/>pod"]
        N2["rede-corporativa<br/>multus"]
    end

    I1 --> N1
    I2 --> N2

    N1 --> OVN["Pod Network"]
    N2 --> NAD["NAD vlan120"]
```

| Interface | Binding | Origem da rede |
|---|---|---|
| `default` | Masquerade | Rede padrão de Pods |
| `rede-corporativa` | Bridge | Rede adicional definida pela NAD `vlan120` |

Essa configuração será reutilizada conceitualmente durante toda a administração de VMs com múltiplas interfaces.

---

## 7. Masquerade — Conectando a VM à rede padrão de Pods

O modo `masquerade` é o mecanismo documentado para conectar uma VM à rede interna padrão de Pods do OpenShift Virtualization.

Ele utiliza Network Address Translation (NAT) e uma Linux bridge para conectar a interface da VM à rede do Pod.

Quando o recurso `autoattachPodInterface` está habilitado e nenhum binding é explicitamente definido, o binding padrão é `masquerade`.

### 7.1. Arquitetura do masquerade

Considere o seguinte ambiente ilustrativo.

| Elemento | Endereço IP |
|---|---|
| Node físico `worker-2` | `192.168.10.33` |
| Pod virt-launcher | `10.128.4.25` |
| Interface interna da VM | `10.0.2.2` |
| Servidor de destino | `192.168.50.20` |

O endereço interno da VM apresentado é apenas um exemplo didático. Ele não deve ser assumido como valor fixo para todas as VMs.

```mermaid
flowchart TB
    subgraph NODE["worker-2 — 192.168.10.33"]

        subgraph POD["virt-launcher — 10.128.4.25"]

            subgraph VM["Máquina virtual"]
                GUEST["RHEL / RHCOS"]
                NIC["Interface virtual<br/>10.0.2.2"]

                GUEST --> NIC
            end

            BR["Linux bridge interna"]
            NAT["NAT / Masquerade"]
            ETH["Interface da Pod Network<br/>10.128.4.25"]

            NIC --> BR
            BR --> NAT
            NAT --> ETH
        end

        OVS["Open vSwitch"]
        ETH --> OVS
    end

    OVS --> OVN["OVN-Kubernetes"]
    OVN --> DEST["Destino"]
```

### 7.2. Fluxo de saída

Imagine que uma aplicação dentro da VM precise acessar um serviço disponível na rede do Management Cluster.

O fluxo lógico será:

1. A aplicação envia o pacote pela interface do sistema operacional convidado.
2. O pacote chega ao mecanismo de conexão da interface virtual.
3. O ambiente de virtualização realiza a tradução de endereço.
4. O tráfego sai utilizando a conectividade do Pod `virt-launcher`.
5. O OVN-Kubernetes encaminha o pacote.
6. A resposta percorre o caminho correspondente de retorno.

O tráfego de saída da VM fica oculto atrás do endereço IP do Pod.

Se o destino estiver fora do cluster, poderão existir traduções adicionais relacionadas à política de saída do Management Cluster.

### 7.3. O IP da VM é igual ao IP do virt-launcher?

No modo masquerade, devemos distinguir os endereços de cada camada.

| Endereço | Pertence a |
|---|---|
| IP físico do node | Servidor bare metal |
| IP do Pod | Rede Kubernetes do Management Cluster |
| IP interno do guest | Interface virtual do sistema operacional |
| IP de um Service | Endpoint lógico de serviço |

A diferença entre esses endereços precisa ser considerada durante a análise de conectividade.

Não devemos assumir que o endereço apresentado por uma consulta à VMI seja sempre uma representação completa de todos os endereços configurados dentro do sistema operacional.

### 7.4. Configuração de uma VM com masquerade

Trecho de uma VirtualMachine:

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm-rhel-9
  namespace: virt-lab

spec:
  template:
    spec:
      domain:
        devices:
          interfaces:
            - name: default
              masquerade: {}

      networks:
        - name: default
          pod: {}
```

Os demais campos da VM foram omitidos para concentrar o exemplo na configuração de rede.

O campo:

```yaml
pod: {}
```

seleciona a rede de Pods.

O campo:

```yaml
masquerade: {}
```

determina como a interface virtual será conectada a essa rede.

A documentação estabelece que a VM deve estar configurada para utilizar DHCP na obtenção do endereço IPv4 nesse modo.

### 7.5. Restringindo portas de entrada

A configuração pode incluir as portas que devem aceitar tráfego de entrada.

```yaml
interfaces:
  - name: default
    masquerade: {}
    ports:
      - port: 80
      - port: 443
```

Quando o array `ports` não é configurado, o mecanismo de masquerade permite tráfego de entrada nas portas válidas, sujeito aos demais controles de rede.

A documentação reserva as portas `49152` e `49153` para utilização pela plataforma libvirt.

> **Atenção:** configurar portas na interface da VM não cria automaticamente um Service, uma Route ou um Load Balancer. A exposição da aplicação exige a configuração dos mecanismos correspondentes.

### 7.6. Restrição relacionada às User-Defined Networks

A documentação do OpenShift Virtualization 4.22 alerta que o binding masquerade não é apropriado quando o namespace utiliza uma User-Defined Network (UDN) como rede primária.

Nesse cenário, o binding deve ser definido explicitamente de acordo com a topologia da UDN.

Portanto, a existência de uma rede padrão diferente da Pod Network convencional precisa ser considerada antes de reutilizar os exemplos desta seção.

---

## 8. Expondo uma VM por meio de um Kubernetes Service

Uma vantagem da integração com a rede de Pods é a possibilidade de utilizar os mecanismos convencionais de exposição de serviços do OpenShift.

Podemos disponibilizar uma aplicação executada dentro de uma VM utilizando:

- ClusterIP.
- NodePort.
- LoadBalancer.

### 8.1. Arquitetura

```mermaid
flowchart LR
    CLIENT["Cliente"]
    SVC["Kubernetes Service"]
    POD["virt-launcher"]
    NAT["Masquerade"]
    VM["Servidor HTTP<br/>dentro da VM"]

    CLIENT --> SVC
    SVC --> POD
    POD --> NAT
    NAT --> VM
```

### 8.2. Exemplo de Service

Considere uma VM de laboratório contendo um servidor HTTP.

Primeiramente, precisamos de uma label disponível no template da instância.

Trecho da VM:

```yaml
spec:
  template:
    metadata:
      labels:
        app: vm-web-01
```

Depois podemos criar um Service que selecione o Pod correspondente.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: vm-web-01
  namespace: virt-lab

spec:
  type: ClusterIP

  selector:
    app: vm-web-01

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
```

O Service disponibiliza um endpoint estável dentro da rede do Management Cluster para acessar a aplicação.

### 8.3. Validação

```bash
oc get svc vm-web-01 -n virt-lab
```

```bash
oc get pods -n virt-lab \
  -l app=vm-web-01 \
  -o wide
```

```bash
oc get endpointslice -n virt-lab \
  -l kubernetes.io/service-name=vm-web-01
```

Verifique se:

- A label identifica o `virt-launcher` correto.
- O Service possui endpoints disponíveis.
- A aplicação está escutando na porta esperada.
- A interface masquerade permite a porta.
- Os controles de rede permitem a comunicação.

Esse mecanismo será importante para compreender, posteriormente, a integração entre serviços dos Hosted Clusters e a infraestrutura do Management Cluster.

---

## 9. Bridge — Conectando a VM a uma rede de camada 2

Agora considere um requisito diferente.

Uma VM precisa receber diretamente um endereço da rede corporativa.

Exemplo:

```text
Rede:       192.168.120.0/24
VLAN:       120
Gateway:    192.168.120.1
VM:         192.168.120.50
```

Nesse cenário, queremos disponibilizar à VM uma conexão de camada 2 com a rede física.

Uma das opções documentadas pelo OpenShift Virtualization é utilizar uma Linux bridge associada a uma rede secundária.

### 9.1. Arquitetura da Linux bridge

```mermaid
flowchart TB
    subgraph NODE["Servidor físico — worker-2"]

        subgraph POD["Pod virt-launcher"]

            subgraph VM["Máquina virtual"]
                OS["RHEL / RHCOS"]
                VNIC["Interface virtual<br/>192.168.120.50"]

                OS --> VNIC
            end

            BIND["Bridge binding"]
            VNIC --> BIND
        end

        BR["Linux bridge br1"]
        BOND["Interface física ou bond dedicado"]

        BIND --> BR
        BR --> BOND
    end

    BOND --> SW["Switch físico<br/>VLAN 120"]
    SW --> GW["Gateway<br/>192.168.120.1"]
    SW --> LAN["Rede corporativa"]
```

A VM pode participar da rede física como um equipamento conectado àquela rede de camada 2.

No modelo apresentado, o acesso à rede secundária não depende do NAT do masquerade.

### 9.2. Diferença entre Linux bridge e bridge binding

Esse detalhe costuma gerar confusão.

Existem dois elementos relacionados que precisamos distinguir.

| Elemento | Função |
|---|---|
| Linux bridge no servidor físico | Disponibilizar uma infraestrutura de conectividade de camada 2 |
| `bridge: {}` na interface da VM | Definir o mecanismo de binding utilizado pela interface virtual |

O bridge binding, isoladamente, não cria automaticamente toda a infraestrutura de rede necessária no servidor físico.

Para conectar a VM a uma rede física utilizando o procedimento documentado, precisamos:

1. Preparar a Linux bridge nos nodes.
2. Criar a definição da rede secundária.
3. Associar essa rede à VM.

Os dois primeiros passos envolvem os conceitos de NMState, NNCP, Multus e NAD.

---

## 10. Masquerade versus Bridge

| Característica | Masquerade | Bridge com rede secundária |
|---|---|---|
| Rede utilizada no exemplo | Pod Network | Rede adicional de camada 2 |
| Tradução NAT do binding | Sim | Não no modelo apresentado |
| IP visível na rede de Pods | IP do virt-launcher | Depende da interface utilizada |
| Acesso direto à VLAN corporativa | Não pelo binding padrão | Sim, conforme infraestrutura |
| DHCP IPv4 na VM | Necessário no procedimento documentado | Pode utilizar DHCP da rede conectada |
| IP estático no guest | Não é o modelo padrão documentado para masquerade IPv4 | Possível conforme configuração da rede secundária |
| Necessidade de NAD | Não para a Pod Network padrão | Sim no procedimento apresentado |
| Preparação de bridge física | Não | Sim |
| Complexidade operacional | Menor | Maior |
| Caso de uso | Integração com a rede interna do OpenShift | Integração direta com redes externas |

Uma VM também pode possuir simultaneamente uma interface masquerade e uma interface bridge.

Essa combinação é útil quando precisamos manter a conectividade com a infraestrutura interna do OpenShift e disponibilizar acesso a uma rede específica.

---

## 11. Multus — Múltiplas interfaces de rede

O Multus é um CNI meta-plugin disponibilizado por padrão no OpenShift Container Platform.

Sua função é permitir que um Pod seja conectado a múltiplas redes.

O Multus coordena a utilização dos plugins responsáveis por criar essas conexões.

### 11.1. Pod com uma única rede

```mermaid
flowchart TB
    POD["Pod virt-launcher"]
    ETH["Interface da Pod Network"]
    OVN["OVN-Kubernetes"]

    POD --> ETH
    ETH --> OVN
```

### 11.2. Pod com múltiplas redes

```mermaid
flowchart TB
    POD["Pod virt-launcher"]

    MULTUS["Multus CNI"]

    DEFAULT["Rede padrão"]
    ADD1["Rede adicional 01"]
    ADD2["Rede adicional 02"]

    OVN["OVN-Kubernetes"]
    BR1["Linux bridge br1"]
    BR2["Linux bridge br2"]

    POD --> MULTUS

    MULTUS --> DEFAULT
    MULTUS --> ADD1
    MULTUS --> ADD2

    DEFAULT --> OVN
    ADD1 --> BR1
    ADD2 --> BR2
```

O diagrama representa a coordenação da configuração das interfaces. O Multus não funciona como um roteador pelo qual todos os pacotes dessas redes precisam passar durante a execução normal.

### 11.3. Principais responsabilidades

| Componente | Responsabilidade |
|---|---|
| Multus | Coordenar a conexão a múltiplas redes |
| OVN-Kubernetes | Implementar a rede padrão e topologias OVN adicionais compatíveis |
| Bridge CNI | Implementar a conexão à Linux bridge |
| NAD | Declarar a configuração da rede adicional |
| NMState | Administrar configurações de rede nos servidores |
| KubeVirt | Apresentar as interfaces virtuais ao sistema operacional convidado |

Uma característica importante é que a criação de uma rede adicional permite separar finalidades de tráfego.

Exemplos de projeto:

- Rede de administração.
- Rede de aplicações.
- Rede de backup.
- Rede de armazenamento.
- Rede específica de acesso a sistemas corporativos.

Esses exemplos não representam uma exigência de criar uma interface para cada finalidade. A necessidade deve ser determinada pelos requisitos do ambiente.

---

## 12. NetworkAttachmentDefinition — NAD

O `NetworkAttachmentDefinition` é o recurso utilizado para declarar uma rede adicional que pode ser consumida por Pods e máquinas virtuais.

Pertence ao seguinte API Group:

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
```

O recurso contém informações utilizadas pelo Multus e pelo plugin CNI responsável pela conexão.

### 12.1. Exemplo de uma NAD utilizando Linux bridge

Considere que o servidor físico possui uma Linux bridge chamada `br1` e que a VLAN 120 está disponível na infraestrutura de rede.

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition

metadata:
  name: vlan120
  namespace: virt-lab

  annotations:
    k8s.v1.cni.cncf.io/resourceName: bridge.network.kubevirt.io/br1

spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "name": "vlan120",
      "type": "bridge",
      "bridge": "br1",
      "macspoofchk": true,
      "vlan": 120,
      "disableContainerInterface": true,
      "preserveDefaultVlan": false
    }
```

Esse manifesto é uma adaptação do exemplo oficial para nosso laboratório.

A configuração física da bridge será realizada na próxima aula. Não aplique esse exemplo presumindo que a `br1` já exista nos servidores.

### 12.2. Entendendo os parâmetros

| Campo | Finalidade |
|---|---|
| `metadata.name` | Nome utilizado para referenciar a rede |
| `metadata.namespace` | Namespace em que a NAD está disponível |
| `resourceName` | Permite relacionar o scheduling à disponibilidade da bridge |
| `cniVersion` | Versão da especificação CNI utilizada na configuração |
| `type` | Plugin CNI utilizado |
| `bridge` | Nome da Linux bridge existente no node |
| `vlan` | Identificador da VLAN |
| `macspoofchk` | Habilita verificação contra alteração indevida do endereço MAC |
| `disableContainerInterface` | Evita a criação da interface veth convencional do container pelo Bridge CNI nesse fluxo |
| `preserveDefaultVlan` | Controla a preservação da VLAN padrão |

### 12.3. A importância da annotation resourceName

```yaml
annotations:
  k8s.v1.cni.cncf.io/resourceName: bridge.network.kubevirt.io/br1
```

Essa annotation permite restringir a execução da VMI aos nodes nos quais a bridge correspondente está disponível.

Considere a seguinte distribuição.

| Node | Bridge `br1` | VLAN 120 |
|---|---|---|
| worker-0 | Sim | Disponível |
| worker-1 | Sim | Disponível |
| worker-2 | Sim | Disponível |
| worker-3 | Sim | Disponível |
| worker-4 | Não | Indisponível |
| worker-5 | Não | Indisponível |

Uma VM que depende dessa rede precisa ser executada em um node compatível.

A annotation ajuda a evitar que ela seja agendada em um servidor que não possui a bridge necessária.

É importante observar que a presença da bridge, isoladamente, também não comprova que o switch físico esteja liberando corretamente a VLAN.

### 12.4. A NAD cria a Linux bridge?

Não.

A documentação estabelece uma sequência de preparação da infraestrutura.

```mermaid
flowchart TD
    NNCP["NodeNetworkConfigurationPolicy"]
    BR["Linux bridge configurada no node"]

    NAD["NetworkAttachmentDefinition"]
    MULTUS["Multus / Bridge CNI"]

    VM["VirtualMachine"]
    VMI["VirtualMachineInstance"]
    POD["virt-launcher"]

    NNCP --> BR

    NAD --> MULTUS
    MULTUS --> BR

    VM --> VMI
    VMI --> POD
    POD --> MULTUS
```

Se a NAD fizer referência a uma bridge inexistente, a infraestrutura necessária para estabelecer a conexão estará incompleta.

### 12.5. Restrição de IPAM para Linux bridge NAD

A documentação do OpenShift Virtualization 4.22 apresenta uma restrição importante.

> **A configuração de IP Address Management (IPAM) dentro de uma NetworkAttachmentDefinition de Linux bridge para VMs não é suportada.**

Portanto, não devemos simplesmente reutilizar uma NAD de Pods que contenha uma configuração IPAM e presumir que ela seja apropriada para VMs.

Nesse modelo, o endereçamento da interface do sistema operacional convidado deve ser tratado conforme a arquitetura da rede conectada, por exemplo, utilizando o serviço DHCP disponível naquela VLAN ou uma configuração apropriada dentro do guest.

### 12.6. Namespace da NAD

No procedimento documentado para Linux bridge, a VM e a NAD devem estar no mesmo namespace.

Exemplo:

```text
Namespace: virt-lab

VirtualMachine:
  vm-rhel-9

NetworkAttachmentDefinition:
  vlan120
```

Quando utilizarmos NodePools do HyperShift, a referência às redes adicionais será feita por meio dos mecanismos específicos do HCP, utilizando o formato `namespace/nome`.

Esse detalhe deve ser considerado durante a preparação dos namespaces de infraestrutura.

---

## 13. VM com duas interfaces de rede

Vamos consolidar os conceitos utilizando uma VM com duas interfaces.

### 13.1. Cenário

| Interface | Rede | Finalidade |
|---|---|---|
| Interface 1 | Pod Network | Comunicação interna com o OpenShift |
| Interface 2 | VLAN 120 | Comunicação com sistemas corporativos |

### 13.2. Arquitetura

```mermaid
flowchart TB
    subgraph NODE["Servidor físico worker-2"]

        subgraph POD["Pod virt-launcher"]

            subgraph VM["VirtualMachine vm-rhel-9"]
                OS["RHEL 9"]

                NIC1["Interface 01<br/>Masquerade"]
                NIC2["Interface 02<br/>Bridge"]

                OS --> NIC1
                OS --> NIC2
            end

            NAT["NAT"]
            BIND["Bridge binding"]

            NIC1 --> NAT
            NIC2 --> BIND
        end

        OVS["Open vSwitch"]
        BR["Linux bridge br1"]

        NAT --> OVS
        BIND --> BR
    end

    OVS --> OVN["Pod Network"]
    BR --> VLAN["VLAN 120"]

    OVN --> SVC["Services internos"]
    VLAN --> LAN["Sistemas corporativos"]
```

### 13.3. Configuração da VM

O trecho abaixo pode ser integrado à definição de uma VM convencional de laboratório, preservando suas configurações de CPU, memória e discos.

```yaml
spec:
  template:
    spec:

      domain:
        devices:
          interfaces:
            - name: default
              masquerade: {}

            - name: corporativa
              bridge: {}

      networks:
        - name: default
          pod: {}

        - name: corporativa
          multus:
            networkName: vlan120
```

Observe os relacionamentos.

| Nome | Binding | Rede |
|---|---|---|
| `default` | `masquerade` | `pod` |
| `corporativa` | `bridge` | `multus.networkName: vlan120` |

O nome `corporativa` é o identificador utilizado dentro da definição da VM.

O nome `vlan120` identifica a NetworkAttachmentDefinition que disponibiliza a rede.

### 13.4. Resultado esperado dentro da VM

Depois que a infraestrutura física e o endereçamento estiverem configurados, poderíamos encontrar uma situação semelhante à seguinte.

```text
Interface    Endereço IP         Finalidade
enp1s0       10.0.2.2/24         Rede interna
enp2s0       192.168.120.50/24   Rede corporativa
```

Os nomes das interfaces e os IPs são ilustrativos.

Dentro da VM, podemos investigar a configuração utilizando:

```bash
ip -br address
```

```bash
ip route
```

```bash
ip link show
```

### 13.5. Cuidado com múltiplos gateways

Imagine que as duas interfaces recebam uma rota default por DHCP.

Poderíamos encontrar uma situação semelhante a:

```text
default via 10.0.2.1 dev enp1s0 metric 100
default via 192.168.120.1 dev enp2s0 metric 50
```

Nesse exemplo, uma alteração na preferência das rotas pode modificar o caminho utilizado pelo tráfego da VM.

Durante o planejamento, precisamos definir:

- Qual interface deve fornecer a rota default.
- Quais redes devem possuir rotas específicas.
- Quais servidores DNS devem ser utilizados.
- Se o caminho de retorno é compatível com o caminho de saída.

Esse cuidado é especialmente importante para workers HCP, pois uma rota incorreta pode comprometer a comunicação com os endpoints do Hosted Control Plane.

---

## 14. Adição de interfaces em VMs em execução

O OpenShift Virtualization 4.22 permite realizar hot plug de interfaces secundárias em VMs que já estão em execução.

No procedimento documentado para uma interface bridge:

1. A NAD deve existir no mesmo namespace da VM.
2. A VM deve estar em execução.
3. Uma interface adicional é incluída no manifesto.
4. A rede correspondente é adicionada.
5. A configuração é aplicada.

Um detalhe importante é que o procedimento documentado utiliza uma **Live Migration automática** para efetivar a associação da nova interface.

```mermaid
flowchart LR
    VM["VM em execução"]
    EDIT["Alteração do manifesto"]
    MIG["Live Migration automática"]
    NEW["VM com interface adicional"]

    VM --> EDIT
    EDIT --> MIG
    MIG --> NEW
```

Podemos acompanhar a migração com:

```bash
oc get virtualmachineinstancemigration \
  -n virt-lab -w
```

Essa é uma conexão direta com o conteúdo estudado na Aula 04.

Uma operação aparentemente simples de networking pode depender de:

- Storage compartilhado.
- Capacidade de memória disponível.
- Compatibilidade entre CPUs.
- Disponibilidade da rede no node de destino.
- Possibilidade de migrar a VM.

Portanto, a capacidade de Live Migration também influencia determinadas operações administrativas de rede.

> **Para workers gerenciados pelo HyperShift:** não utilize diretamente esse procedimento como método padrão de alteração das interfaces dos workers. A configuração desejada deve respeitar o gerenciamento realizado pelos recursos do NodePool e pelos respectivos controllers.

---

## 15. Redes adicionais utilizando OVN-Kubernetes Localnet

Até agora utilizamos uma Linux bridge como exemplo de conectividade externa.

O OpenShift também oferece a possibilidade de utilizar uma topologia `localnet` do OVN-Kubernetes para conectar workloads a redes físicas.

Essa alternativa merece atenção porque faz parte das opções documentadas para redes adicionais dos workers KubeVirt de Hosted Clusters.

### 15.1. Arquitetura conceitual

```mermaid
flowchart TB
    subgraph NODE["Servidor físico"]

        VM["Máquina virtual"]
        POD["virt-launcher"]

        MULTUS["Multus"]
        OVN["OVN-Kubernetes"]
        LOCALNET["Topologia localnet"]
        OVS["Open vSwitch"]

        VM --> POD
        POD --> MULTUS
        MULTUS --> OVN
        OVN --> LOCALNET
        LOCALNET --> OVS
    end

    OVS --> NIC["Uplink físico"]
    NIC --> SW["Switch e VLAN"]
```

A topologia localnet permite relacionar a infraestrutura de rede lógica do OVN com uma rede física.

### 15.2. Linux bridge versus OVN localnet

| Característica | Linux bridge | OVN-Kubernetes localnet |
|---|---|---|
| Infraestrutura de switching | Linux bridge | OVN e Open vSwitch |
| Conectividade com rede física | Sim | Sim |
| Associação a VLAN | Disponível | Disponível |
| Preparação da infraestrutura física | Necessária | Necessária |
| Redes adicionais para workers HCP | Documentada | Documentada |
| Configuração operacional | Bridge e NAD | Topologia OVN e mapeamento físico |

Não precisamos escolher definitivamente entre essas alternativas nesta aula.

Na próxima aula, estudaremos a preparação física utilizando NMState e os cuidados necessários para disponibilizar redes de camada 2 em múltiplos servidores.

---

## 16. Arquitetura de rede dos workers KubeVirt de HCP

Chegamos ao assunto mais importante desta aula para nosso projeto.

A documentação do OpenShift Container Platform 4.22 estabelece que, por padrão, os nodes gerados por um NodePool KubeVirt são conectados à rede de Pods.

É possível adicionar outras redes utilizando NetworkAttachmentDefinitions.

Também é possível desabilitar a conexão à rede padrão e utilizar uma rede adicional como principal.

Isso oferece diferentes possibilidades de arquitetura.

### 16.1. Cenário A — Workers utilizando somente a Pod Network

Essa é a configuração inicial mais simples e será a minha recomendação para o primeiro laboratório HCP.

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        subgraph HCP["Hosted Control Plane"]
            API["kube-apiserver"]
            IGN["Ignition"]
            KON["Konnectivity"]
        end

        OVN["OVN-Kubernetes<br/>Management Cluster"]

        subgraph N1["Servidor físico worker-0"]
            P1["virt-launcher"]
            V1["Worker RHCOS 01"]

            P1 --- V1
        end

        subgraph N2["Servidor físico worker-2"]
            P2["virt-launcher"]
            V2["Worker RHCOS 02"]

            P2 --- V2
        end

        subgraph N3["Servidor físico worker-4"]
            P3["virt-launcher"]
            V3["Worker RHCOS 03"]

            P3 --- V3
        end

        OVN --- P1
        OVN --- P2
        OVN --- P3

        OVN --- API
        OVN --- IGN
        OVN --- KON
    end
```

As conexões com os componentes do control plane representam caminhos lógicos por meio dos respectivos endpoints e Services.

Nesse modelo:

- Cada worker é uma VM KubeVirt.
- A conectividade primária utiliza a infraestrutura de Pods do Management Cluster.
- Não precisamos criar uma VLAN física exclusiva para conectar cada worker.
- O tráfego utiliza os mecanismos de networking disponibilizados pela plataforma.

Esse cenário reduz a quantidade de dependências físicas que precisamos configurar inicialmente.

A exposição de API, Ingress e demais serviços continua exigindo o planejamento apropriado dos mecanismos de publicação.

### 16.2. Cenário B — Pod Network e uma rede adicional

Agora considere que os workers precisam acessar diretamente uma rede corporativa específica.

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        HCP["Hosted Control Plane"]
        OVN["Pod Network"]

        subgraph VM["Worker KubeVirt — RHCOS"]
            NIC1["Interface principal"]
            NIC2["Interface adicional"]
        end

        BR["Linux bridge / Localnet"]

        HCP --- OVN
        OVN --- NIC1
        NIC2 --- BR
    end

    BR --- VLAN["VLAN 120"]
    VLAN --- INFRA["Serviços corporativos"]
```

O HyperShift permite solicitar redes adicionais durante a criação do Hosted Cluster utilizando o argumento:

```bash
--additional-network
```

Exemplo adaptado do procedimento oficial:

```bash
hcp create cluster kubevirt \
  --name hc-prod-01 \
  --node-pool-replicas 3 \
  --pull-secret /caminho/pull-secret.json \
  --memory 8Gi \
  --cores 2 \
  --additional-network name:infra-hcp/vlan120
```

O argumento:

```bash
--additional-network name:infra-hcp/vlan120
```

identifica:

| Elemento | Valor |
|---|---|
| Namespace da NAD | `infra-hcp` |
| Nome da NAD | `vlan120` |

O nome e o namespace são ilustrativos. Eles devem corresponder à infraestrutura efetivamente preparada para os workers.

A documentação permite informar múltiplas redes adicionais.

```bash
--additional-network name:infra-hcp/vlan120 \
--additional-network name:infra-hcp/vlan130
```

Esse exemplo ainda não representa o procedimento completo de implantação de um Hosted Cluster.

### 16.3. Cenário C — Rede adicional utilizada como rede principal

Também podemos desabilitar a rede padrão de Pods para os workers e utilizar uma rede adicional como principal.

A documentação apresenta os argumentos:

```bash
--attach-default-network false
```

e:

```bash
--additional-network name:infra-hcp/vlan120
```

Exemplo:

```bash
hcp create cluster kubevirt \
  --name hc-prod-01 \
  --node-pool-replicas 3 \
  --pull-secret /caminho/pull-secret.json \
  --memory 8Gi \
  --cores 2 \
  --attach-default-network false \
  --additional-network name:infra-hcp/vlan120
```

Arquitetura conceitual:

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        HCP["Hosted Control Plane"]
        ENDPOINTS["Endpoints publicados"]

        HCP --- ENDPOINTS

        subgraph VM["Worker RHCOS"]
            NIC["Interface principal<br/>Rede adicional"]
        end

        BR["Linux bridge / Localnet"]
        NIC --- BR
    end

    BR --- LAN["Rede física"]
    LAN --- GW["Roteamento / Load Balancing"]
    GW --- ENDPOINTS
```

Essa abordagem aumenta a importância da preparação da infraestrutura externa.

Antes de adotá-la, devemos garantir que os workers consigam alcançar todos os serviços necessários ao seu provisionamento e funcionamento.

Entre os elementos que precisam ser validados estão:

- Endereçamento IP.
- DNS.
- Gateway.
- Rotas.
- Endpoint da API.
- Endpoint de Ignition.
- Conectividade necessária ao Konnectivity.
- Registries de imagens.
- Serviços de infraestrutura utilizados pelo RHCOS.

Os fluxos específicos de publicação e comunicação serão retomados na Fase 5.

### 16.4. Limitação de suporte para redes adicionais de HCP

A documentação do OpenShift Container Platform 4.22 estabelece uma restrição importante para os compute nodes KubeVirt.

São documentadas conexões a múltiplas redes utilizando:

- Linux bridge.
- User-Defined Networks com topologia `localnet`.

A Red Hat não oferece suporte à conexão desses compute nodes a múltiplas UDNs utilizando topologias overlay de camada 2 ou camada 3.

Portanto, a existência de determinada funcionalidade de rede no OpenShift Virtualization não significa automaticamente que todas as suas combinações sejam suportadas para workers HCP.

---

## 17. A existência de duas redes OVN-Kubernetes

Este é um dos principais conceitos que você precisa dominar antes de iniciar a implantação dos Hosted Clusters.

Considere um Management Cluster utilizando OVN-Kubernetes e um Hosted Cluster também utilizando OVN-Kubernetes.

Teremos duas infraestruturas lógicas de networking administradas por clusters diferentes.

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        OVNM["OVN-Kubernetes<br/>Management Cluster"]

        subgraph NODE1["Servidor físico worker-0"]

            subgraph VMA["Worker virtual A"]
                OVNA["OVN do Hosted Cluster"]
                APP1["Pod aplicação A"]

                APP1 --> OVNA
            end

            L1["virt-launcher A"]

            OVNA --> L1
        end

        subgraph NODE2["Servidor físico worker-2"]

            subgraph VMB["Worker virtual B"]
                OVNB["OVN do Hosted Cluster"]
                APP2["Pod aplicação B"]

                APP2 --> OVNB
            end

            L2["virt-launcher B"]

            OVNB --> L2
        end

        L1 --- OVNM
        L2 --- OVNM
    end
```

### 17.1. Exemplo de endereçamento

Para facilitar a compreensão visual, considere os seguintes intervalos hipotéticos.

| Rede | Management Cluster | Hosted Cluster |
|---|---|---|
| Rede física do Management Cluster | `192.168.10.0/24` | — |
| Cluster Network | `10.128.0.0/14` | `10.132.0.0/14` |
| Service Network | `172.30.0.0/16` | `172.31.0.0/16` |
| Rede física adicional opcional | VLAN 120 | Conforme interfaces dos workers |

Os intervalos diferentes foram escolhidos para facilitar a leitura do exemplo. A definição definitiva dos CIDRs e os requisitos de sobreposição precisam ser validados no procedimento específico de criação do Hosted Cluster.

### 17.2. Comunicação entre aplicações de workers diferentes

Considere:

```text
Pod A → Worker virtual A
Pod B → Worker virtual B
```

Os workers virtuais estão executando em servidores físicos distintos.

O fluxo lógico de comunicação passa pelas seguintes camadas.

```mermaid
flowchart TD
    A["Pod A — Hosted Cluster"]

    O1["OVN-Kubernetes do Hosted Cluster"]

    VM1["Interface do worker virtual A"]

    P1["virt-launcher A"]

    MGMT["Rede do Management Cluster"]

    PHY["Infraestrutura física"]

    P2["virt-launcher B"]

    VM2["Interface do worker virtual B"]

    O2["OVN-Kubernetes do Hosted Cluster"]

    B["Pod B — Hosted Cluster"]

    A --> O1
    O1 --> VM1
    VM1 --> P1
    P1 --> MGMT
    MGMT --> PHY
    PHY --> P2
    P2 --> VM2
    VM2 --> O2
    O2 --> B
```

Esse caminho mostra por que uma falha de rede no Management Cluster pode afetar simultaneamente aplicações executadas em diferentes Hosted Clusters.

Também demonstra que a comunicação entre duas aplicações dentro de um Hosted Cluster pode depender de uma infraestrutura de transporte virtualizada adicional.

---

## 18. MTU e encapsulamento em ambientes virtualizados

O OVN-Kubernetes utiliza uma infraestrutura de overlay com encapsulamento Geneve.

Em um cluster convencional, já precisamos considerar a diferença entre o MTU da infraestrutura física e o MTU disponível na rede virtualizada.

Em uma arquitetura com workers virtualizados e redes overlay sobrepostas, essa análise merece atenção adicional.

### 18.1. Representação conceitual

```mermaid
flowchart TB
    PHY["Rede física<br/>MTU 1500"]

    OUTER["Overlay OVN<br/>Management Cluster"]

    VM["Interface do worker virtual"]

    INNER["Overlay OVN<br/>Hosted Cluster"]

    APP["Pacote da aplicação"]

    PHY --> OUTER
    OUTER --> VM
    VM --> INNER
    INNER --> APP
```

Cada camada de encapsulamento utiliza parte da capacidade disponível para transportar seus próprios cabeçalhos.

No cenário de overlays sobrepostos, precisamos considerar o MTU efetivamente disponível em todas as camadas do caminho.

Não adotaremos um valor fixo de MTU para os Hosted Clusters nesta aula. A documentação consultada não fornece um valor universal aplicável a todas as combinações de rede KubeVirt, interfaces adicionais e topologias físicas.

### 18.2. Sintomas que justificam investigar MTU

Durante o troubleshooting, considere essa hipótese quando encontrar comportamentos como:

- Pacotes pequenos funcionando e transferências maiores falhando.
- Conexões estabelecidas com interrupções durante a transferência de dados.
- Problemas de comunicação entre workers localizados em servidores físicos diferentes.
- Diferenças de comportamento entre tráfego local e tráfego entre nodes.

Esses sintomas são indicativos para investigação e não comprovam isoladamente uma falha de MTU.

### 18.3. Consultando o MTU do Management Cluster

```bash
oc get network.config.openshift.io cluster -o yaml
```

Para obter a configuração reportada:

```bash
oc get network.config.openshift.io cluster \
  -o json | jq '{
    networkType: .status.networkType,
    clusterNetwork: .status.clusterNetwork,
    serviceNetwork: .status.serviceNetwork,
    clusterNetworkMTU: .status.clusterNetworkMTU
  }'
```

Para consultar o MTU das interfaces físicas de um node, utilizando o mecanismo de debug:

```bash
oc debug node/worker-2
```

Dentro da sessão:

```bash
chroot /host
```

```bash
ip -br link
```

```bash
ip link show bond0
```

Dentro da VM:

```bash
ip link show
```

Após a implantação do Hosted Cluster, precisaremos repetir a consulta da configuração de rede utilizando seu próprio kubeconfig.

> **Recomendação para o projeto:** documente o MTU físico, o MTU da Pod Network do Management Cluster, o MTU observado nas VMs e o MTU da rede de Pods do Hosted Cluster. Isso facilitará substancialmente o diagnóstico futuro.

---

## 19. Networking e Live Migration

Na Aula 04, estudamos os requisitos de armazenamento para a Live Migration.

Agora precisamos relacionar essa operação à infraestrutura de rede.

### 19.1. VM utilizando a rede padrão de Pods

A documentação do OpenShift Virtualization 4.22 apresenta uma observação importante.

**O tráfego que utiliza interfaces conectadas à rede padrão de Pods sofre interrupção durante a Live Migration.**

Isso precisa ser considerado na avaliação das expectativas de disponibilidade da aplicação.

Uma Live Migration bem-sucedida preserva a execução da máquina virtual durante a transferência, mas não deve ser interpretada como garantia de continuidade de todas as conexões de rede.

### 19.2. VM utilizando uma rede secundária física

Considere uma VM conectada à VLAN 120 por meio da bridge `br1`.

Para que ela possa ser transferida entre dois servidores físicos, ambos precisam oferecer a infraestrutura necessária à rede.

```mermaid
flowchart TB
    subgraph A["worker-0 — Origem"]
        VM1["VM"]
        BR1["br1"]

        VM1 --> BR1
    end

    subgraph B["worker-2 — Destino"]
        VM2["VM migrada"]
        BR2["br1"]

        VM2 --> BR2
    end

    VM1 -->|"Live Migration"| VM2

    BR1 --> VLAN["VLAN 120"]
    BR2 --> VLAN
```

Imagine agora que o switch conectado ao `worker-2` não permita a VLAN 120.

A bridge pode existir no sistema operacional, mas a conectividade externa da VM estará comprometida naquele destino.

### 19.3. Homologação dos servidores físicos

Uma matriz de validação para o nosso laboratório poderia incluir:

| Node | Bridge | VLAN 120 | VLAN 130 | MTU validado | Teste externo |
|---|---|---|---|---|---|
| worker-0 | OK | OK | OK | OK | OK |
| worker-1 | OK | OK | OK | OK | OK |
| worker-2 | OK | OK | OK | OK | OK |
| worker-3 | OK | OK | OK | OK | OK |
| worker-4 | OK | OK | OK | OK | OK |
| worker-5 | OK | OK | OK | OK | OK |

Essa tabela representa uma meta de homologação, não resultados obtidos no ambiente.

Para considerar a infraestrutura preparada, precisamos validar a conectividade nos diferentes destinos possíveis de uma migração.

---

## 20. Laboratório prático — Inspecionando a rede de uma VM

Nesta aula, podemos realizar uma série de verificações sem modificar a configuração física dos servidores.

Utilizaremos como referência a VM `vm-rhel-9`, criada anteriormente no namespace `virt-lab`.

Caso a VM tenha sido removida após o laboratório anterior, utilize uma VM convencional equivalente.

Os resultados apresentados são ilustrativos.

### 20.1. Identificar o provedor de rede

```bash
oc get network.config.openshift.io cluster \
  -o jsonpath='{.status.networkType}{"\n"}'
```

Resultado esperado em nosso ambiente:

```text
OVNKubernetes
```

### 20.2. Localizar a VMI e o servidor físico

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o wide
```

Exemplo:

```text
NAME        PHASE     IP            NODENAME   READY
vm-rhel-9   Running   10.128.4.25   worker-2   True
```

### 20.3. Consultar as interfaces definidas na VM

```bash
oc get vm vm-rhel-9 \
  -n virt-lab \
  -o json | jq '
    .spec.template.spec.domain.devices.interfaces
  '
```

Verifique os bindings explicitamente configurados.

### 20.4. Consultar as redes declaradas

```bash
oc get vm vm-rhel-9 \
  -n virt-lab \
  -o json | jq '
    .spec.template.spec.networks
  '
```

Se os campos não estiverem explicitamente definidos na VM, examine também a configuração efetiva da VMI.

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o json | jq '{
    interfaces: .spec.domain.devices.interfaces,
    networks: .spec.networks
  }'
```

Isso ajuda a identificar configurações resultantes dos mecanismos padrão de criação da instância.

### 20.5. Consultar o status das interfaces da VMI

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o json | jq '.status.interfaces'
```

Dependendo das informações disponíveis na instância, você poderá encontrar dados como:

- Nome da rede.
- Endereço MAC.
- Endereços IP.
- Nome da interface no sistema operacional.
- Origem das informações reportadas.

Utilize esses dados como ponto de partida para correlacionar a configuração da VM com o que é observado no guest.

### 20.6. Identificar o Pod virt-launcher

```bash
oc get pods -n virt-lab \
  -l kubevirt.io=virt-launcher \
  -o wide
```

Exemplo:

```text
NAME                            IP            NODE
virt-launcher-vm-rhel-9-r8x7m   10.128.4.25   worker-2
```

### 20.7. Consultar informações de rede do Multus

Utilizando o nome real do Pod:

```bash
oc get pod virt-launcher-vm-rhel-9-r8x7m \
  -n virt-lab \
  -o json | jq -r '
    .metadata.annotations[
      "k8s.v1.cni.cncf.io/network-status"
    ] // "Annotation não encontrada"
  '
```

Essa consulta permite inspecionar as informações de rede registradas pelo mecanismo de conexão do Pod, quando disponíveis.

Procure identificar:

- Redes associadas.
- Nomes das interfaces.
- Endereços MAC.
- Endereços IP reportados.
- Rede principal e redes adicionais.

Nem todas as informações do sistema operacional convidado estarão necessariamente disponíveis nessa annotation.

### 20.8. Consultar as NADs existentes

```bash
oc get networkattachmentdefinitions -A
```

Ou:

```bash
oc get net-attach-def -A
```

Para examinar uma NAD:

```bash
oc get networkattachmentdefinition vlan120 \
  -n virt-lab \
  -o yaml
```

Para visualizar somente a configuração CNI em formato JSON:

```bash
oc get networkattachmentdefinition vlan120 \
  -n virt-lab \
  -o json | jq -r '.spec.config' | jq
```

### 20.9. Validar a rede dentro do guest

Acesse a VM:

```bash
virtctl console vm-rhel-9 -n virt-lab
```

Após autenticar-se no sistema operacional convidado, execute:

```bash
ip -br address
```

```bash
ip route
```

```bash
cat /etc/resolv.conf
```

Para identificar o caminho utilizado para um destino específico:

```bash
ip route get 192.168.120.1
```

Essas consultas ajudam a determinar se o guest está utilizando a interface e o gateway esperados.

---

## 21. Troubleshooting inicial de networking

### 21.1. Fluxo recomendado de diagnóstico

```mermaid
flowchart TD
    START["VM sem conectividade"]

    RUN{"VMI está Running?"}
    POD{"virt-launcher operacional?"}
    INT{"Interfaces foram associadas?"}
    IP{"Guest possui endereço IP?"}
    ROUTE{"Rotas estão corretas?"}
    DNS{"Resolução DNS funciona?"}
    DEST{"Destino está acessível?"}

    A["Investigar provisionamento da VM"]
    B["Investigar Pod e eventos CNI"]
    C["Investigar NAD, Multus e binding"]
    D["Investigar DHCP ou IP estático"]
    E["Investigar gateway e roteamento"]
    F["Investigar DNS"]
    G["Investigar OVN, VLAN, MTU e políticas"]
    OK["Conectividade validada"]

    START --> RUN

    RUN -->|Não| A
    RUN -->|Sim| POD

    POD -->|Não| B
    POD -->|Sim| INT

    INT -->|Não| C
    INT -->|Sim| IP

    IP -->|Não| D
    IP -->|Sim| ROUTE

    ROUTE -->|Não| E
    ROUTE -->|Sim| DNS

    DNS -->|Não| F
    DNS -->|Sim| DEST

    DEST -->|Não| G
    DEST -->|Sim| OK
```

### 21.2. Cenário 1 — VM possui rede padrão, mas não acessa um serviço

Investigue inicialmente:

```bash
oc get vmi -n virt-lab -o wide
```

```bash
oc get pods -n virt-lab -o wide
```

```bash
oc describe vmi vm-rhel-9 -n virt-lab
```

Verifique:

- Configuração de masquerade.
- DHCP no sistema operacional.
- Rotas do guest.
- DNS.
- Endereço e disponibilidade do serviço.
- NetworkPolicies aplicáveis.
- Conectividade do Management Cluster com o destino.

Se outras VMs no mesmo node também apresentam o problema, amplie a investigação para a infraestrutura física e o OVN daquele servidor.

### 21.3. Cenário 2 — VM não inicia após adicionar uma rede secundária

Consulte:

```bash
oc describe vmi vm-rhel-9 -n virt-lab
```

```bash
oc get pods -n virt-lab
```

```bash
oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

```bash
oc get networkattachmentdefinition vlan120 \
  -n virt-lab \
  -o yaml
```

Verifique:

- Existência da NAD.
- Namespace correto.
- Correspondência entre os nomes de `interfaces` e `networks`.
- Nome da bridge.
- Disponibilidade da bridge nos nodes.
- Configuração do plugin CNI.
- Restrições de scheduling.

Erros durante a criação da rede do Pod justificam uma investigação do Multus e do plugin responsável pela conexão.

### 21.4. Cenário 3 — Interface secundária existe, mas não recebe IP

Se a interface foi apresentada ao sistema operacional, mas permanece sem endereço, investigue:

- Configuração da interface dentro da VM.
- Disponibilidade do DHCP na VLAN.
- Configuração de IP estático, quando utilizada.
- VLAN configurada na NAD.
- VLAN permitida no switch.
- Bridge configurada no servidor.
- Caminho entre o servidor físico e o DHCP.

Lembre-se da restrição de IPAM na NAD de Linux bridge para VMs.

### 21.5. Cenário 4 — VM perde conectividade após Live Migration

Considere que a VM funcionava corretamente no `worker-0`, mas perdeu conectividade após migrar para o `worker-4`.

A primeira ação será confirmar a nova localização.

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o wide
```

Depois compare os dois servidores.

```bash
oc debug node/worker-0 -- chroot /host ip -br link
```

```bash
oc debug node/worker-4 -- chroot /host ip -br link
```

Para ambientes com Linux bridge, também podemos consultar:

```bash
oc debug node/worker-4 -- chroot /host bridge vlan show
```

Avalie:

- Existência da bridge nos dois nodes.
- Estado das interfaces físicas.
- VLANs disponíveis.
- MTU.
- Configuração dos switches.
- Conectividade após a conclusão da migração.

É importante distinguir uma interrupção transitória documentada durante a migração de uma falha persistente após sua conclusão.

### 21.6. Cenário 5 — Worker HCP Running, mas Node NotReady

Nesse cenário, já sabemos que a máquina virtual pode estar operacional enquanto o node do Hosted Cluster apresenta problemas.

Uma sequência inicial de investigação seria:

| Verificação | Camada |
|---|---|
| VM e VMI em execução | OpenShift Virtualization |
| `virt-launcher` operacional | Management Cluster |
| Interfaces corretamente associadas | Multus e KubeVirt |
| Endereço IP do RHCOS | Sistema operacional convidado |
| Rotas e DNS | Rede do worker |
| Acesso à API do Hosted Cluster | Publicação do control plane |
| Comunicação do kubelet | RHCOS e Hosted Cluster |
| OVN-Kubernetes do Hosted Cluster | Rede do cluster consumidor |

Essa metodologia evita que todas as falhas de conectividade sejam atribuídas imediatamente ao HyperShift.

---

## 22. Qual arquitetura de rede recomendo para nosso projeto?

Considerando nosso objetivo de implantar e sustentar múltiplos Hosted Clusters, recomendo evoluir em três etapas.

### Etapa 1 — Pod Network como rede principal

```mermaid
flowchart LR
    VM["Worker KubeVirt"]
    POD["virt-launcher"]
    OVN["OVN-Kubernetes"]
    HCP["Hosted Control Plane"]

    VM --> POD
    POD --> OVN
    OVN --> HCP
```

Utilizar inicialmente a configuração padrão dos workers KubeVirt.

Objetivos:

- Validar o provisionamento do Hosted Cluster.
- Compreender os fluxos de comunicação.
- Validar a exposição dos endpoints.
- Validar o armazenamento.
- Verificar o registro dos workers.
- Realizar os primeiros testes de Live Migration.

### Etapa 2 — Adicionar uma rede secundária

```mermaid
flowchart LR
    VM["Worker KubeVirt"]

    VM --> OVN["Pod Network"]
    VM --> VLAN["Rede adicional VLAN 120"]

    OVN --> HCP["Hosted Control Plane"]
    VLAN --> LAN["Rede corporativa"]
```

Objetivos:

- Validar a configuração física.
- Compreender o comportamento do Multus.
- Validar a conectividade por NAD.
- Testar roteamento.
- Validar migração entre diferentes servidores e racks.

### Etapa 3 — Avaliar a utilização de rede física como principal

Somente após homologar as etapas anteriores, avaliar a necessidade de utilizar uma rede adicional como rede principal dos workers.

Essa arquitetura pode ser adequada quando existem requisitos específicos de:

- Endereçamento corporativo.
- Integração com redes físicas existentes.
- Segmentação por VLAN.
- Políticas externas de roteamento e segurança.
- Acesso direto a determinados serviços.

A escolha deve ser orientada pelos requisitos técnicos reais do ambiente.

### 22.1. Comparação das alternativas

| Critério | Pod Network | Pod Network + rede adicional | Rede adicional principal |
|---|---|---|---|
| Complexidade inicial | Baixa | Intermediária | Alta |
| Dependência de VLANs adicionais | Baixa | Sim | Sim |
| Dependência de infraestrutura externa | Menor | Intermediária | Maior |
| Flexibilidade de integração física | Menor | Alta | Alta |
| Necessidade de preparação dos nodes | Configuração padrão | Adicional | Adicional |
| Adequação ao primeiro laboratório | Alta | Segunda etapa | Após homologação |

Essa classificação é uma recomendação de implantação progressiva para nosso projeto, e não uma classificação oficial de suporte da Red Hat.

---

## 23. Comandos essenciais para consulta rápida

### Rede do Management Cluster

```bash
oc get network.config.openshift.io cluster -o yaml

oc get network.operator.openshift.io cluster -o yaml

oc get pods -n openshift-ovn-kubernetes -o wide
```

### Multus e redes adicionais

```bash
oc get pods -n openshift-multus -o wide

oc get networkattachmentdefinition -A

oc get net-attach-def -A
```

### Redes das máquinas virtuais

```bash
oc get vmi -A -o wide

oc get pods -A -l kubevirt.io=virt-launcher -o wide
```

```bash
oc get vmi <vm> -n <namespace> \
  -o json | jq '.status.interfaces'
```

```bash
oc get vm <vm> -n <namespace> \
  -o json | jq '.spec.template.spec.networks'
```

```bash
oc get vm <vm> -n <namespace> \
  -o json | jq '.spec.template.spec.domain.devices.interfaces'
```

### Configuração de uma NAD

```bash
oc get networkattachmentdefinition <nome> \
  -n <namespace> \
  -o json | jq -r '.spec.config' | jq
```

### Interfaces do sistema operacional convidado

```bash
virtctl console <vm> -n <namespace>
```

Dentro da VM:

```bash
ip -br address

ip route

ip link show

cat /etc/resolv.conf
```

---

## 24. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

- [ ] Qual é o papel do OVN-Kubernetes na conectividade de uma VM?
- [ ] Como a interface da VM se relaciona com o Pod virt-launcher?
- [ ] Qual é a diferença entre `networks` e `interfaces`?
- [ ] Como funciona o binding masquerade?
- [ ] Por que o IP interno da VM pode ser diferente do IP do Pod?
- [ ] Como disponibilizar uma aplicação de uma VM por meio de um Service?
- [ ] Qual é a diferença entre bridge binding e Linux bridge?
- [ ] Qual é a responsabilidade do Multus?
- [ ] Qual é a finalidade de uma NetworkAttachmentDefinition?
- [ ] Por que a criação de uma NAD não é suficiente para preparar a rede física?
- [ ] Qual é a restrição de IPAM em NADs de Linux bridge para VMs?
- [ ] Como conectar uma VM simultaneamente à Pod Network e a uma VLAN?
- [ ] Qual é a rede padrão utilizada pelos workers KubeVirt de HCP?
- [ ] Como adicionar redes utilizando `--additional-network`?
- [ ] Qual é a finalidade de `--attach-default-network false`?
- [ ] Quais topologias de redes adicionais são suportadas para os compute nodes KubeVirt?
- [ ] Por que precisamos considerar o MTU de diferentes camadas?
- [ ] Como uma Live Migration pode afetar a conectividade da VM?
- [ ] Como identificar se uma falha pertence à rede física, à virtualização ou ao Hosted Cluster?

Neste momento, não considero necessário aprofundar os bancos de dados internos do OVN, programação de fluxos OpenFlow, desenvolvimento de plugins CNI, SR-IOV ou todas as possibilidades de User-Defined Networks.

Esses assuntos poderão ser estudados conforme surgirem requisitos específicos ou situações de troubleshooting mais avançadas.

---

## 25. Próxima aula

Na **Aula 07 — NMState, bridges, VLANs e preparação das redes físicas**, transformaremos os conceitos desta aula em uma configuração de infraestrutura bare metal.

Utilizaremos como referência nosso Management Cluster com seis workers físicos distribuídos em três racks.

Estudaremos:

- Kubernetes NMState Operator.
- NodeNetworkState — NNS.
- NodeNetworkConfigurationPolicy — NNCP.
- NodeNetworkConfigurationEnactment — NNCE.
- Interfaces físicas dedicadas.
- Bonds e Linux bridges.
- Transporte de VLANs.
- Criação das NetworkAttachmentDefinitions.
- Validação de conectividade.
- Distribuição das redes entre os servidores físicos.
- Cuidados para evitar perda de conectividade do Management Cluster.
- Preparação para Live Migration.

**Pergunta sugerida para continuidade:**

> Vamos continuar a Fase 3, Aula 07. Explique como preparar a rede física dos servidores bare metal para OpenShift Virtualization 4.22 utilizando NMState Operator, NNS, NNCP, NNCE, bonds, Linux bridges, VLANs e NetworkAttachmentDefinitions. Inclua um exemplo prático para disponibilizar redes adicionais aos workers KubeVirt de HCP, considerando alta disponibilidade, Live Migration e os cuidados para preservar a conectividade do Management Cluster. Utilize exclusivamente o MCP da Red Hat.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Virtualization 4.22

1. [Connect a VM to the default pod network](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-conditional_virt_connect_vm_to_default_pod_network)  
   Conectividade das VMs com a rede padrão de Pods, masquerade, suporte a jumbo frames e comportamento durante Live Migration.

2. [Configure masquerade mode with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_configuring_masquerade_mode_cli)  
   Funcionamento do NAT, DHCP, configuração de interfaces, portas de entrada e restrições relacionadas às User-Defined Networks.

3. [Connect a VM to the physical network with a Linux bridge](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_connect_vms_to_linux_bridge_network)  
   Preparação de Linux bridges, integração com NNCP, redes secundárias e associação de interfaces às VMs.

4. [Create a Linux bridge NAD with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_creating_linux_bridge_nad_cli)  
   Configuração de NetworkAttachmentDefinitions, VLAN, resourceName, proteção contra MAC spoofing e restrições de IPAM.

5. [Hot plug a secondary network interface with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_hot_plugging_bridge_network_interface_cli)  
   Adição de interfaces bridge em VMs em execução, associação entre networks e interfaces e Live Migration automática.

6. [Expose a VM as a Kubernetes service](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-conditional_virt_configure_vm_as_a_service)  
   Exposição de aplicações executadas em máquinas virtuais utilizando Services Kubernetes.

### Red Hat OpenShift Container Platform 4.22

7. [Understand the OVN-Kubernetes network plugin](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-understand_ovn_kubernetes_network_plugin_con)  
   Arquitetura de overlay, rede virtualizada de Pods e Services e responsabilidades do OVN-Kubernetes.

8. [Introduction to OVN-Kubernetes architecture](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-ovn_kubernetes_architecture_con)  
   Componentes internos do OVN, Northbound Database, Southbound Database, `ovn-northd` e Open vSwitch.

9. [Install Multus-related networking components](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-install_multus_related_networking_components_con)  
   Multus CNI, múltiplas redes e utilização de NetworkAttachmentDefinitions.

10. [Use an OVN-Kubernetes localnet topology to map VLANs to a secondary interface](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-nw_multus_edit_network_additional_vlans)  
    Integração entre topologia localnet, VLANs físicas e interfaces adicionais.

11. [Deploying hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)  
    Arquitetura de implantação dos Hosted Clusters, requisitos de infraestrutura e opções de networking para NodePools.

12. [Additional networks, guaranteed CPUs, and VM scheduling for node pools](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_addl_config)  
    Configurações adicionais dos workers KubeVirt e utilização padrão da Pod Network.

13. [Adding multiple networks to a node pool](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_add_networks)  
    Configuração de redes adicionais pelo argumento `--additional-network`, suporte a Linux bridge e localnet e restrições de múltiplas UDNs overlay.

14. [Using an additional network as default](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-hcp_virt_addl_network_deploying_hosted_control_planes_on_openshift_virtualization)  
    Utilização de uma rede adicional como rede principal dos workers e configuração de `--attach-default-network false`.

15. [Creating a hosted cluster by using the console](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_create_hc_console)  
    Configuração de múltiplas redes de NodePools por meio do console e seleção da rede padrão dos workers.

---

<a name="aula-07"></a>

## Aula 07 — NMState, bridges, VLANs e preparação das redes físicas

[↑ Voltar ao índice](#indice)

**Fase 3 — OpenShift Virtualization**  
**Versões de referência — OpenShift Virtualization 4.22 e OpenShift Container Platform 4.22**

---

## 1. Objetivo da aula

Na aula anterior, estudamos como uma máquina virtual se conecta à rede padrão de Pods do OpenShift e como podemos disponibilizar interfaces adicionais utilizando Multus e NetworkAttachmentDefinitions (NADs).

Entretanto, para disponibilizar uma rede física às máquinas virtuais, precisamos preparar os servidores bare metal que executarão essas VMs.

Nesta aula, vamos estudar como realizar essa configuração de maneira declarativa, utilizando o Kubernetes NMState Operator.

Ao final, você deverá ser capaz de:

- Instalar e validar o Kubernetes NMState Operator.
- Compreender as responsabilidades de NNS, NNCP e NNCE.
- Consultar a configuração de rede dos servidores físicos.
- Criar bonds adicionais para virtualização.
- Configurar Linux bridges.
- Disponibilizar VLANs para máquinas virtuais.
- Criar NetworkAttachmentDefinitions.
- Preparar os servidores para receber workers KubeVirt de Hosted Clusters.
- Validar a infraestrutura para Live Migration.
- Diagnosticar e reverter configurações incorretas de rede.

Nosso laboratório utilizará interfaces físicas dedicadas à virtualização, preservando a infraestrutura de gerenciamento configurada durante a instalação IPI Bare Metal da Fase 2.

> **Atenção:** alterações de rede em servidores físicos podem provocar perda de comunicação com a API do Management Cluster e indisponibilidade simultânea de diversos Hosted Clusters. Os procedimentos devem ser executados inicialmente em um servidor piloto.

---

## 2. Arquitetura física do nosso laboratório

Vamos recuperar a infraestrutura planejada nas fases anteriores.

### 2.1. Management Cluster

| Função | Quantidade | Identificação |
|---|---:|---|
| Control Plane | 3 | master-0 a master-2 |
| Infraestrutura | 3 | infra-0 a infra-2 |
| Virtualização | 6 | worker-0 a worker-5 |

Os seis servidores destinados à virtualização estão distribuídos entre três racks.

| Servidor | Rack | IP de gerenciamento |
|---|---|---|
| worker-0 | rack-a | 192.168.10.31 |
| worker-1 | rack-a | 192.168.10.32 |
| worker-2 | rack-b | 192.168.10.33 |
| worker-3 | rack-b | 192.168.10.34 |
| worker-4 | rack-c | 192.168.10.35 |
| worker-5 | rack-c | 192.168.10.36 |

### 2.2. Interfaces físicas

Para esta aula, acrescentaremos como premissa de laboratório duas interfaces físicas dedicadas às redes adicionais das VMs.

| Interface | Finalidade | Associação |
|---|---|---|
| `eno1` | Rede de gerenciamento | bond0 |
| `eno2` | Rede de gerenciamento | bond0 |
| `eno3` | Rede de virtualização | bond1 |
| `eno4` | Rede de virtualização | bond1 |
| `bond0` | Conectividade principal do OpenShift | Configurado durante a instalação |
| `bond1` | Transporte das VLANs das VMs | Configurado pelo NMState |
| `br1` | Linux bridge para virtualização | Associada ao bond1 |

Os nomes das interfaces devem ser substituídos pelos nomes efetivamente encontrados nos servidores.

### 2.3. VLANs utilizadas

| VLAN | Rede | Finalidade |
|---|---|---|
| 10 | 192.168.10.0/24 | Management Cluster |
| 100 | 192.168.100.0/24 | BMC e iDRAC |
| 120 | 192.168.120.0/24 | Rede corporativa adicional |
| 130 | 192.168.130.0/24 | Rede adicional de serviços |

As VLANs 120 e 130 são exemplos de redes que poderão ser disponibilizadas às máquinas virtuais.

Não existe uma exigência de criar essas VLANs para utilizar Hosted Control Planes. Conforme estudamos na aula anterior, os workers KubeVirt podem utilizar inicialmente apenas a Pod Network.

---

## 3. Arquitetura de rede que implementaremos

O objetivo será disponibilizar uma infraestrutura de camada 2 compartilhada pelos servidores de virtualização.

```mermaid
flowchart TB
    subgraph SWITCHES["Infraestrutura física"]
        SWA["Switch A"]
        SWB["Switch B"]
    end

    subgraph NODE["Servidor físico worker-0"]

        E1["eno1"]
        E2["eno2"]
        E3["eno3"]
        E4["eno4"]

        B0["bond0<br/>Gerenciamento"]
        B1["bond1<br/>Virtualização"]

        BR["Linux bridge br1"]

        OVS["OVN / OVS<br/>Management Cluster"]

        E1 --- B0
        E2 --- B0

        E3 --- B1
        E4 --- B1

        B0 --- OVS
        B1 --- BR

        subgraph VM["Worker virtual KubeVirt"]
            NIC1["Interface principal"]
            NIC2["Interface adicional"]
        end

        OVS --- NIC1
        BR --- NIC2
    end

    SWA --- E1
    SWB --- E2
    SWA --- E3
    SWB --- E4

    style B0 fill:#dbeafe,stroke:#2563eb,color:#000
    style B1 fill:#dcfce7,stroke:#16a34a,color:#000
    style BR fill:#dcfce7,stroke:#16a34a,color:#000
```

A arquitetura possui dois caminhos principais de comunicação.

### Caminho 1 — Rede principal do Management Cluster

```text
eno1 + eno2
     │
   bond0
     │
  OVN / OVS
     │
 Pod Network
```

Essa infraestrutura já existe e será preservada.

### Caminho 2 — Redes adicionais das máquinas virtuais

```text
eno3 + eno4
     │
   bond1
     │
    br1
     │
 Multus / Bridge CNI
     │
 Interface adicional da VM
```

A separação física proposta reduz o risco de uma alteração nas redes secundárias interromper a comunicação principal do Management Cluster.

Essa é uma decisão de arquitetura para nosso laboratório, e não uma exigência universal do OpenShift Virtualization.

---

## 4. Kubernetes NMState Operator

O Kubernetes NMState Operator disponibiliza uma API declarativa para administrar a configuração de rede dos nodes do OpenShift.

Entre as configurações que podem ser administradas estão:

- Interfaces Ethernet.
- Endereçamento IP.
- Bonds.
- Linux bridges.
- VLANs.
- MTU.
- Rotas estáticas.
- Configurações DNS.
- Estado administrativo das interfaces.

O operador permite aplicar uma configuração desejada a um conjunto de servidores selecionados por labels.

### 4.1. Diferença em relação à configuração durante a instalação

Durante a Fase 2, utilizamos configurações de rede associadas ao processo de instalação do OpenShift Bare Metal.

Agora estamos trabalhando com um cluster já instalado.

| Momento | Mecanismo |
|---|---|
| Instalação IPI Bare Metal | Configuração de rede fornecida ao instalador |
| Provisionamento inicial dos servidores | Configurações utilizadas durante o deployment |
| Alterações pós-instalação | Kubernetes NMState Operator |
| Consulta do estado atual | NodeNetworkState |
| Aplicação de novos estados | NodeNetworkConfigurationPolicy |
| Verificação do resultado | NodeNetworkConfigurationEnactment |

### 4.2. Arquitetura do NMState

```mermaid
flowchart TB
    ADM["Administrador / GitOps"]

    API["OpenShift API"]

    NNCP["NodeNetworkConfigurationPolicy"]

    OP["Kubernetes NMState Operator"]

    DS["NMState State Controller<br/>DaemonSet"]

    ADM --> NNCP
    NNCP --> API

    OP --> DS
    API --> DS

    subgraph N1["worker-0"]
        H1["NMState Handler"]
        NET1["Configuração de rede local"]
        H1 --> NET1
    end

    subgraph N2["worker-1"]
        H2["NMState Handler"]
        NET2["Configuração de rede local"]
        H2 --> NET2
    end

    DS --> H1
    DS --> H2

    H1 --> NNS1["NodeNetworkState"]
    H2 --> NNS2["NodeNetworkState"]

    H1 --> NNCE1["NNCE worker-0"]
    H2 --> NNCE2["NNCE worker-1"]

    NNS1 --> API
    NNS2 --> API
    NNCE1 --> API
    NNCE2 --> API
```

O DaemonSet permite que a configuração e o estado de rede sejam administrados individualmente em cada servidor.

O administrador interage com a API do OpenShift, enquanto os componentes locais executam as operações necessárias nos nodes.

---

## 5. NNS, NNCP e NNCE

Esses são os três recursos fundamentais para administrar a rede física utilizando NMState.

| Recurso | Abreviação | Responsabilidade |
|---|---|---|
| NodeNetworkState | NNS | Informar a configuração atual do node |
| NodeNetworkConfigurationPolicy | NNCP | Declarar a configuração desejada |
| NodeNetworkConfigurationEnactment | NNCE | Informar o resultado da aplicação da política em cada node |

Uma forma simples de memorizar é:

| Pergunta | Recurso |
|---|---|
| Como está a rede atualmente? | NNS |
| Como quero que a rede fique? | NNCP |
| A configuração foi aplicada corretamente? | NNCE |

### 5.1. Relação entre os recursos

```mermaid
flowchart LR
    NNS1["NNS<br/>Estado atual"]

    NNCP["NNCP<br/>Estado desejado"]

    APPLY["Aplicação da configuração"]

    NNCE["NNCE<br/>Resultado por servidor"]

    NNS2["NNS<br/>Novo estado observado"]

    NNS1 --> APPLY
    NNCP --> APPLY
    APPLY --> NNCE
    APPLY --> NNS2

    style NNCP fill:#dbeafe,stroke:#2563eb,color:#000
    style NNCE fill:#fef3c7,stroke:#d97706,color:#000
    style NNS2 fill:#dcfce7,stroke:#16a34a,color:#000
```

### 5.2. Escopo dos recursos

| Característica | NNS | NNCP | NNCE |
|---|---|---|---|
| Escopo de cluster | Sim | Sim | Sim |
| Criado diretamente pelo administrador | Não | Sim | Não |
| Representa configuração desejada | Não | Sim | Não |
| Representa estado observado | Sim | Indiretamente | Resultado da execução |
| Pode ser utilizado para troubleshooting | Sim | Sim | Sim |
| Deve ser editado para alterar a rede | Não | Sim | Não |

O NNCE é um recurso de leitura que contém o resultado da execução da política para determinado servidor.

Isso permite identificar uma falha restrita a um node mesmo quando utilizamos uma única política para vários servidores.

---

## 6. Instalação do Kubernetes NMState Operator

O OpenShift Virtualization exige que o Kubernetes NMState Operator esteja instalado para utilizar o procedimento documentado de configuração de Linux bridges por NNCP.

Primeiro verifique se ele já está presente.

```bash
oc get csv -A | grep nmstate
```

```bash
oc get nmstate
```

Caso esteja instalado e operacional, não é necessário repetir a instalação.

### 6.1. Instalação pelo console

No console do Management Cluster:

1. Acesse **Ecosystem → Software Catalog**.
2. Pesquise por `nmstate`.
3. Selecione **Kubernetes NMState Operator**.
4. Clique em **Install**.
5. Aguarde a conclusão da instalação.
6. Acesse **View Operator**.
7. Em **Provided APIs**, selecione **Create Instance**.
8. Utilize o nome `nmstate`.
9. Aceite as configurações padrão.
10. Clique em **Create**.

A documentação informa que a instância deve utilizar o nome `nmstate` e que existe uma única instância para todo o cluster.

### 6.2. Instalação pela CLI

Como você já possui experiência com OLM, concentraremos o procedimento nos recursos necessários.

#### Criar o namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-nmstate
```

#### Criar o OperatorGroup

```yaml
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: openshift-nmstate
  namespace: openshift-nmstate
spec:
  targetNamespaces:
    - openshift-nmstate
```

#### Criar a Subscription

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: kubernetes-nmstate-operator
  namespace: openshift-nmstate

spec:
  channel: stable
  installPlanApproval: Automatic
  name: kubernetes-nmstate-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
```

Os recursos podem ser armazenados em um único manifesto, separados por `---`.

```bash
oc apply -f nmstate-operator.yaml
```

Valide a instalação:

```bash
oc get csv -n openshift-nmstate \
  -o custom-columns=NAME:.metadata.name,PHASE:.status.phase
```

Resultado esperado:

```text
NAME                                  PHASE
kubernetes-nmstate-operator.vX.Y.Z     Succeeded
```

#### Criar a instância NMState

```yaml
apiVersion: nmstate.io/v1
kind: NMState
metadata:
  name: nmstate
```

```bash
oc apply -f nmstate-instance.yaml
```

Aguarde a condição de disponibilidade:

```bash
oc wait \
  --for=condition=Available \
  nmstate/nmstate \
  --timeout=600s
```

### 6.3. Validação pós-instalação

```bash
oc get nmstate
```

```bash
oc get pods -n openshift-nmstate -o wide
```

```bash
oc get daemonset -n openshift-nmstate
```

```bash
oc get nns
```

O resultado esperado é encontrar os componentes operacionais e um recurso NodeNetworkState correspondente a cada node.

Em um ambiente disconnected, também deve ser considerada a configuração das verificações de conectividade DNS do NMState. A documentação 4.22 permite personalizar o hostname utilizado nessas verificações por meio do recurso `NMState`.

---

## 7. NodeNetworkState — Consultando a rede física

Antes de realizar qualquer alteração, precisamos identificar exatamente como os servidores estão configurados.

### 7.1. Listando os estados de rede

```bash
oc get nns
```

Exemplo ilustrativo:

```text
NAME
master-0
master-1
master-2
infra-0
infra-1
infra-2
worker-0
worker-1
worker-2
worker-3
worker-4
worker-5
```

Cada objeto representa o estado de rede observado em um servidor.

### 7.2. Consultando um servidor específico

```bash
oc get nns worker-0 -o yaml
```

Os campos mais relevantes estão em:

```yaml
status:
  currentState:
    interfaces:
    routes:
    dns-resolver:
```

O `currentState` é atualizado periodicamente e permite verificar a configuração efetiva do node.

### 7.3. Criando um inventário das interfaces

```bash
oc get nns worker-0 -o json | jq -r '
  .status.currentState.interfaces[]
  | [
      .name,
      .type,
      .state,
      (.mtu // "-"),
      (.["mac-address"] // "-")
    ]
  | @tsv
'
```

Exemplo ilustrativo:

```text
eno1     ethernet      up       1500   AA:BB:CC:00:00:01
eno2     ethernet      up       1500   AA:BB:CC:00:00:02
eno3     ethernet      down     1500   AA:BB:CC:00:00:03
eno4     ethernet      down     1500   AA:BB:CC:00:00:04
bond0    bond          up       1500   AA:BB:CC:00:00:01
br-ex    ovs-interface up       1500   AA:BB:CC:00:00:01
```

A saída real depende da configuração aplicada durante a instalação.

### 7.4. Examinando o bond existente

```bash
oc get nns worker-0 -o json | jq '
  .status.currentState.interfaces[]
  | select(.name == "bond0")
'
```

Procure pela configuração de agregação.

```yaml
name: bond0
type: bond
state: up

link-aggregation:
  mode: active-backup
  port:
    - eno1
    - eno2
```

### 7.5. Verificando as rotas existentes

```bash
oc get nns worker-0 -o json | jq '
  .status.currentState.routes
'
```

Antes de criar qualquer política, identifique:

- Qual interface possui a rota default.
- Quais interfaces pertencem ao bond de gerenciamento.
- Quais interfaces estão associadas ao OVS.
- Quais interfaces estão realmente disponíveis.
- Qual MTU está configurado.
- Quais interfaces possuem endereços IP.
- Se existem VLANs ou bridges previamente configuradas.

Uma interface em estado `down` não deve ser automaticamente considerada livre. Ela pode pertencer a outra configuração ou estar reservada para determinada finalidade.

---

## 8. Planejamento dos bonds

No nosso laboratório, utilizaremos um segundo bond chamado `bond1`.

Ele será composto pelas interfaces `eno3` e `eno4`.

```mermaid
flowchart TB
    SWA["Switch A"]
    SWB["Switch B"]

    E3["eno3"]
    E4["eno4"]

    BOND["bond1<br/>active-backup"]

    BR["Linux bridge br1"]

    SWA --- E3
    SWB --- E4

    E3 --- BOND
    E4 --- BOND

    BOND --- BR
```

### 8.1. Modos de bonding suportados

A documentação do OpenShift Virtualization 4.22 estabelece suporte aos seguintes modos.

| Modo | Identificação Linux | Característica |
|---|---:|---|
| `active-backup` | 1 | Uma interface ativa e outra de contingência |
| `balance-xor` | 2 | Distribuição de tráfego baseada em política de hash |
| `802.3ad` | 4 | Agregação dinâmica de links utilizando LACP |

Os demais modos não são suportados para OpenShift Virtualization conforme a documentação específica de NNCP.

### 8.2. Comparação operacional

| Característica | Active-backup | Balance-XOR | 802.3ad |
|---|---|---|---|
| Redundância física | Sim | Sim | Sim |
| Utilização simultânea dos links | Não | Sim | Sim |
| Agregação configurada no switch | Não exigida pelo modo | Necessária | Necessária |
| Complexidade | Menor | Maior | Maior |
| Indicação para nosso primeiro laboratório | Sim | Não inicialmente | Avaliar posteriormente |

Para este laboratório, utilizaremos `active-backup` pela menor complexidade de implantação.

Isso não elimina a necessidade de configurar corretamente as VLANs permitidas nas duas portas dos switches.

### 8.3. Configuração esperada nos switches

Para as interfaces de virtualização:

| Parâmetro | Configuração de laboratório |
|---|---|
| Porta conectada à eno3 | Trunk com VLANs 120 e 130 |
| Porta conectada à eno4 | Trunk com VLANs 120 e 130 |
| MTU | 1500 |
| Bond | Active-backup |
| Agregação LACP | Não utilizada |
| Conectividade de camada 2 | Disponível nos diferentes racks |

A configuração específica dos switches depende do fabricante e da arquitetura física utilizada. Não utilizaremos comandos de configuração de switches nesta aula.

---

## 9. NodeNetworkConfigurationPolicy — Criando bond e bridge

O recurso `NodeNetworkConfigurationPolicy` representa a configuração desejada para os nodes selecionados.

```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
```

Os campos mais importantes são:

| Campo | Finalidade |
|---|---|
| `metadata.name` | Identificação da política |
| `spec.nodeSelector` | Seleção dos servidores |
| `spec.maxUnavailable` | Limite de paralelismo da aplicação |
| `spec.desiredState` | Estado desejado da rede |
| `spec.desiredState.interfaces` | Interfaces que serão configuradas |

### 9.1. Por que criar bond e bridge na mesma política?

A documentação permite configurar múltiplas interfaces em uma única NNCP, inclusive quando uma depende de outra.

Isso é particularmente importante no nosso cenário.

```text
eno3 + eno4 → bond1 → br1
```

A criação da bridge depende da disponibilidade do bond.

A documentação alerta que, durante a reinicialização de um node, o NMState Operator não controla necessariamente a ordem de aplicação de políticas independentes.

Por esse motivo, utilizaremos uma única NNCP para criar o bond e a bridge relacionados.

> **Recomendação:** mantenha interfaces interdependentes na mesma política sempre que possível. Isso reduz o risco de uma bridge ser configurada quando sua interface de suporte ainda não está disponível.

### 9.2. Selecionando um servidor piloto

Antes de aplicar a política aos seis servidores, utilizaremos apenas o `worker-0`.

Adicionaremos uma label específica para controlar a implantação.

```bash
oc label node worker-0 \
  virt-network=enabled
```

Confirme:

```bash
oc get nodes \
  -l virt-network=enabled \
  -L topology.kubernetes.io/zone
```

Resultado esperado:

```text
NAME       STATUS   ROLES    ZONE
worker-0   Ready    worker   rack-a
```

Essa label é uma convenção do nosso laboratório.

A principal vantagem é permitir ampliar o conjunto de nodes gradativamente sem alterar o conteúdo da política.

---

## 10. Criando a NNCP para virtualização

O manifesto abaixo combina os exemplos oficiais de bond e Linux bridge, adaptados à arquitetura proposta.

Ele pressupõe que `eno3` e `eno4` estejam disponíveis e que as VLANs sejam entregues pelas portas físicas em modo trunk.

```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy

metadata:
  name: virt-bond1-br1

spec:
  nodeSelector:
    virt-network: enabled

  maxUnavailable: 1

  desiredState:
    interfaces:

      - name: bond1
        description: Bond dedicado às redes de virtualização
        type: bond
        state: up
        mtu: 1500

        ipv4:
          enabled: false

        ipv6:
          enabled: false

        link-aggregation:
          mode: active-backup

          options:
            miimon: "140"

          port:
            - eno3
            - eno4

      - name: br1
        description: Linux bridge para redes adicionais das VMs
        type: linux-bridge
        state: up
        mtu: 1500

        ipv4:
          enabled: false

        ipv6:
          enabled: false

        bridge:
          options:
            stp:
              enabled: false

          port:
            - name: bond1
```

### 10.1. Entendendo o nodeSelector

```yaml
nodeSelector:
  virt-network: enabled
```

Somente os nodes que possuem essa label serão selecionados.

> **Cuidado:** quando `nodeSelector` é omitido, a política é aplicada por padrão a todos os nodes do cluster.

Isso poderia incluir control planes e infraestrutura, dependendo da configuração apresentada.

### 10.2. Entendendo o maxUnavailable

```yaml
maxUnavailable: 1
```

Determina que essa política será aplicada a um node por vez.

A documentação informa que, por padrão, a configuração pode atingir até 50% dos nodes simultaneamente.

Em nosso laboratório com seis workers, isso poderia representar três servidores sendo configurados em paralelo.

Para alterações de infraestrutura de rede, prefiro iniciar com:

```yaml
maxUnavailable: 1
```

Também é importante entender que o controle de paralelismo é independente entre diferentes NNCPs.

Duas políticas simultâneas podem atingir conjuntos diferentes de servidores e aumentar o impacto total da alteração.

### 10.3. Entendendo o bond1

```yaml
link-aggregation:
  mode: active-backup

  options:
    miimon: "140"

  port:
    - eno3
    - eno4
```

O campo `mode` define o algoritmo de bonding.

O parâmetro `miimon` determina o intervalo de monitoramento do estado dos links, em milissegundos.

O valor de 140 ms acompanha o exemplo da documentação oficial. Não representa um requisito obrigatório ou um valor universal de produção.

### 10.4. Por que desabilitar IPv4 e IPv6?

```yaml
ipv4:
  enabled: false

ipv6:
  enabled: false
```

Nesse desenho, o `bond1` e a `br1` possuem finalidade de transporte de camada 2.

O servidor físico não precisa receber um endereço na VLAN 120 ou 130 para disponibilizar essas redes às máquinas virtuais.

Os endereços IP serão utilizados pelas interfaces dos sistemas operacionais convidados.

Essa escolha também evita introduzir desnecessariamente novos endereços e rotas no servidor de gerenciamento.

### 10.5. Entendendo a Linux bridge

```yaml
bridge:
  options:
    stp:
      enabled: false

  port:
    - name: bond1
```

O `bond1` passa a ser uma porta da Linux bridge `br1`.

A desativação do STP acompanha o exemplo oficial de configuração de uma Linux bridge. Em produção, a decisão deve estar alinhada à topologia física e às medidas de prevenção de loops da infraestrutura.

A documentação também apresenta nomes reservados que não podem ser utilizados nas configurações NMState, incluindo `br0`, `br-int` e outros nomes utilizados pela infraestrutura do OpenShift.

Por esse motivo, adotamos o nome `br1`.

---

## 11. Aplicando e acompanhando a política

### 11.1. Validação preliminar do manifesto

Antes da aplicação efetiva, podemos solicitar a validação do servidor de API.

```bash
oc apply \
  --dry-run=server \
  -f virt-bond1-br1.yaml
```

Essa operação ajuda a identificar erros de estrutura e validação da API.

Ela não comprova que as interfaces existem fisicamente ou que a conectividade será preservada.

### 11.2. Aplicação

```bash
oc apply -f virt-bond1-br1.yaml
```

Resultado esperado:

```text
nodenetworkconfigurationpolicy.nmstate.io/virt-bond1-br1 created
```

### 11.3. Acompanhando o estado geral

```bash
oc get nncp -w
```

Exemplo ilustrativo:

```text
NAME              STATUS
virt-bond1-br1    Progressing
virt-bond1-br1    Available
```

Para consultar os detalhes:

```bash
oc get nncp virt-bond1-br1 -o yaml
```

Ou:

```bash
oc describe nncp virt-bond1-br1
```

### 11.4. Acompanhando os resultados individuais

```bash
oc get nnce
```

Para localizar o resultado do servidor piloto:

```bash
oc get nnce worker-0.virt-bond1-br1 -o yaml
```

O padrão de identificação utilizado é:

```text
<nome-do-node>.<nome-da-politica>
```

O resultado individual deve ser examinado antes de ampliar a aplicação para os demais servidores.

---

## 12. NodeNetworkConfigurationEnactment — NNCE

O NNCE é particularmente útil quando a mesma política é aplicada em diversos servidores.

Considere a seguinte situação hipotética.

```bash
oc get nncp
```

```text
NAME              STATUS
virt-bond1-br1    FailedToConfigure
```

A consulta da NNCP indica que existe um problema, mas ainda não sabemos quantos nodes foram afetados.

Agora consultamos os NNCEs.

```bash
oc get nnce
```

Exemplo ilustrativo:

```text
NAME                            STATUS
worker-0.virt-bond1-br1         Available
worker-1.virt-bond1-br1         Available
worker-2.virt-bond1-br1         FailedToConfigure
worker-3.virt-bond1-br1         Available
worker-4.virt-bond1-br1         Available
worker-5.virt-bond1-br1         Available
```

A investigação passa a ser direcionada ao `worker-2`.

```bash
oc get nnce worker-2.virt-bond1-br1 -o yaml
```

Para consultar as condições:

```bash
oc get nnce worker-2.virt-bond1-br1 \
  -o json | jq '.status.conditions'
```

A documentação informa que o NNCE pode apresentar um traceback quando ocorre uma falha na aplicação da configuração.

### 12.1. Interpretação operacional

| Resultado | Hipótese inicial |
|---|---|
| Todos os servidores falham | Erro comum no manifesto |
| Apenas um servidor falha | Diferença de hardware ou configuração local |
| Apenas um rack apresenta problemas | Investigar infraestrutura comum ao rack |
| Política aplicada, mas VM sem conectividade | Investigar bridge, Multus, VLAN e rede física |
| Política permanece em progresso | Investigar aplicação local e dependências |

Um dos primeiros passos será comparar o NNS do servidor com falha com o NNS de um servidor saudável.

```bash
oc get nns worker-0 -o yaml
```

```bash
oc get nns worker-2 -o yaml
```

Uma diferença simples no nome da interface pode explicar o problema.

Por exemplo:

| Servidor | Interface 1 | Interface 2 |
|---|---|---|
| worker-0 | eno3 | eno4 |
| worker-2 | ens3f0 | ens3f1 |

Nesse caso, a mesma NNCP não pode ser aplicada indiscriminadamente aos dois modelos de hardware utilizando nomes fixos.

A solução de projeto pode envolver políticas diferentes e labels que identifiquem grupos de servidores com configurações físicas equivalentes.

---

## 13. Validando o bond e a bridge no servidor físico

Após a aplicação da política, precisamos confirmar a configuração efetiva.

### 13.1. Verificação utilizando NNS

```bash
oc get nns worker-0 -o json | jq '
  .status.currentState.interfaces[]
  | select(
      .name == "bond1"
      or .name == "br1"
      or .name == "eno3"
      or .name == "eno4"
    )
'
```

Procure confirmar:

- Existência do `bond1`.
- Existência da `br1`.
- Estado administrativo `up`.
- Associação das interfaces físicas ao bond.
- Associação do bond à bridge.
- MTU configurado.
- Ausência de endereços IP inesperados.

### 13.2. Verificação diretamente no servidor

Utilizando o mecanismo de debug:

```bash
oc debug node/worker-0
```

Dentro da sessão:

```bash
chroot /host
```

Consulte as interfaces:

```bash
ip -br link
```

Exemplo ilustrativo:

```text
eno1       UP
eno2       UP
eno3       UP
eno4       UP
bond0      UP
bond1      UP
br1        UP
```

### 13.3. Inspecionando o bonding

```bash
cat /proc/net/bonding/bond1
```

Resultado ilustrativo simplificado:

```text
Bonding Mode: fault-tolerance (active-backup)
Currently Active Slave: eno3
MII Status: up
MII Polling Interval (ms): 140

Slave Interface: eno3
MII Status: up

Slave Interface: eno4
MII Status: up
```

Verifique especialmente:

| Campo | Resultado esperado |
|---|---|
| Bonding Mode | active-backup |
| Currently Active Slave | eno3 ou eno4 |
| MII Status do bond | up |
| MII Status de eno3 | up |
| MII Status de eno4 | up |

Uma interface ativa não comprova que a redundância está funcionando. O link de contingência também precisa estar disponível e corretamente configurado.

### 13.4. Inspecionando a bridge

```bash
ip -d link show br1
```

```bash
bridge link show
```

```bash
bridge vlan show
```

Essas consultas permitem investigar:

- Configuração da bridge.
- Interfaces associadas.
- Participação das portas nas VLANs.
- Estado dos links.

As configurações relacionadas às portas das VMs também dependem das interfaces que estiverem efetivamente conectadas naquele momento.

---

## 14. VLANs — Duas formas de estruturar a conectividade

Neste momento, já temos uma infraestrutura física semelhante à seguinte.

```text
eno3 ─┐
      ├── bond1 ── br1
eno4 ─┘
```

Precisamos agora disponibilizar as VLANs às máquinas virtuais.

Existem duas estruturas conceituais que vale a pena distinguir.

### 14.1. Modelo A — Bridge compartilhada e VLAN definida na NAD

```mermaid
flowchart TB
    BOND["bond1<br/>Trunk VLAN 120 e 130"]

    BR["Linux bridge br1"]

    NAD1["NAD vlan120"]
    NAD2["NAD vlan130"]

    VM1["VM A<br/>Rede 192.168.120.0/24"]
    VM2["VM B<br/>Rede 192.168.130.0/24"]

    BOND --- BR

    BR --- NAD1
    BR --- NAD2

    NAD1 --- VM1
    NAD2 --- VM2
```

Nesse modelo, a Linux bridge é compartilhada e o identificador de VLAN é informado na definição da rede adicional.

A documentação de criação de Linux bridge NAD estabelece que, quando o campo `vlan` é utilizado, não é necessária configuração adicional dessa VLAN na NNCP.

Esse será o modelo adotado no laboratório.

### 14.2. Modelo B — Interface VLAN definida no servidor

O NMState também permite criar interfaces VLAN sobre uma interface física ou bond.

Exemplo conceitual:

```yaml
- name: bond1.120
  type: vlan
  state: up

  vlan:
    base-iface: bond1
    id: 120
```

A arquitetura poderia utilizar interfaces VLAN distintas associadas às respectivas estruturas de rede.

```mermaid
flowchart TB
    BOND["bond1"]

    V120["bond1.120"]
    V130["bond1.130"]

    B120["Bridge dedicada à VLAN 120"]
    B130["Bridge dedicada à VLAN 130"]

    BOND --> V120
    BOND --> V130

    V120 --> B120
    V130 --> B130
```

Esse trecho demonstra a criação de uma interface VLAN. Ele não representa uma configuração completa alternativa para aplicação simultânea ao nosso laboratório.

> **Cuidado:** não combine automaticamente uma interface VLAN como `bond1.120` com uma NAD que também adiciona a tag VLAN 120. Defina claramente em qual camada a marcação será realizada.

### 14.3. Por que utilizaremos o modelo A?

Para nosso objetivo inicial, ele oferece uma configuração mais simples de administrar.

- Uma estrutura de bond e bridge por servidor.
- Diferentes VLANs declaradas pelas NADs.
- Menor quantidade de interfaces lógicas no sistema operacional do node.
- Possibilidade de disponibilizar novas redes declarativamente.

A equipe de rede continuará responsável por garantir que as VLANs estejam disponíveis nas portas físicas correspondentes.

---

## 15. Criando as NetworkAttachmentDefinitions

Após preparar os servidores físicos, precisamos disponibilizar as redes para as VMs.

O Kubernetes NMState Operator configura as interfaces nos servidores.

O Multus utiliza as NADs para solicitar a associação das interfaces adicionais aos workloads.

### 15.1. NAD para VLAN 120

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition

metadata:
  name: vlan120
  namespace: virt-lab

  annotations:
    k8s.v1.cni.cncf.io/resourceName: bridge.network.kubevirt.io/br1

spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "name": "vlan120",
      "type": "bridge",
      "bridge": "br1",
      "macspoofchk": true,
      "vlan": 120,
      "disableContainerInterface": true,
      "preserveDefaultVlan": false
    }
```

### 15.2. NAD para VLAN 130

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition

metadata:
  name: vlan130
  namespace: virt-lab

  annotations:
    k8s.v1.cni.cncf.io/resourceName: bridge.network.kubevirt.io/br1

spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "name": "vlan130",
      "type": "bridge",
      "bridge": "br1",
      "macspoofchk": true,
      "vlan": 130,
      "disableContainerInterface": true,
      "preserveDefaultVlan": false
    }
```

As duas NADs utilizam a mesma Linux bridge.

O que diferencia as redes é o identificador da VLAN.

### 15.3. Aplicando os recursos

```bash
oc apply -f nad-vlan120.yaml
```

```bash
oc apply -f nad-vlan130.yaml
```

Verifique:

```bash
oc get net-attach-def -n virt-lab
```

Exemplo esperado:

```text
NAME      AGE
vlan120   30s
vlan130   20s
```

### 15.4. Validando a configuração CNI

```bash
oc get net-attach-def vlan120 \
  -n virt-lab \
  -o json | jq -r '.spec.config' | jq
```

Resultado:

```json
{
  "cniVersion": "0.3.1",
  "name": "vlan120",
  "type": "bridge",
  "bridge": "br1",
  "macspoofchk": true,
  "vlan": 120,
  "disableContainerInterface": true,
  "preserveDefaultVlan": false
}
```

### 15.5. Pontos importantes da configuração

#### ResourceName

```yaml
k8s.v1.cni.cncf.io/resourceName: bridge.network.kubevirt.io/br1
```

Permite relacionar o scheduling das VMs à disponibilidade da bridge indicada.

#### VLAN

```json
"vlan": 120
```

Identifica a VLAN associada à conexão.

#### MAC spoof checking

```json
"macspoofchk": true
```

Habilita a verificação de endereço MAC.

Essa configuração foi escolhida para o laboratório. A documentação informa que, quando habilitada, limita a saída ao endereço MAC permitido. Avalie a compatibilidade antes de utilizá-la com workloads que necessitem apresentar outros endereços MAC.

#### IPAM

Observe que não configuramos:

```json
"ipam": {}
```

A documentação do OpenShift Virtualization 4.22 informa que configurar IPAM na NAD de Linux bridge para VMs não é suportado.

O endereçamento deverá ser fornecido pela infraestrutura correspondente ou configurado no sistema operacional convidado.

---

## 16. Laboratório prático — Conectando uma VM à VLAN 120

Antes de utilizar a rede em um Hosted Cluster, recomendo homologá-la com uma VM convencional.

Isso facilita a identificação de problemas porque ainda não introduzimos as dependências do HyperShift.

### 16.1. Arquitetura esperada

```mermaid
flowchart TB
    subgraph NODE["worker-0"]
        subgraph VM["VM RHEL 9"]

            NIC1["Interface padrão"]
            NIC2["Interface corporativa"]

        end

        MASQ["Masquerade"]
        BR["Linux bridge br1"]
        BOND["bond1"]

        NIC1 --> MASQ
        NIC2 --> BR
        BR --> BOND
    end

    MASQ --> PODNET["Pod Network"]
    BOND --> VLAN["VLAN 120"]
    VLAN --> GW["192.168.120.1"]
```

### 16.2. Configurando a VM

O exemplo abaixo representa um trecho da configuração de uma VM existente.

```yaml
spec:
  template:
    spec:

      domain:
        devices:
          interfaces:
            - name: default
              masquerade: {}

            - name: corporativa
              bridge: {}

      networks:
        - name: default
          pod: {}

        - name: corporativa
          multus:
            networkName: vlan120
```

Para o primeiro teste, utilize uma VM desligada, com a NAD e a VM no mesmo namespace, evitando introduzir dependências adicionais de hot plug e Live Migration.

Depois de atualizar o manifesto completo da VM:

```bash
oc apply -f vm-rhel-9.yaml
```

Inicie a máquina:

```bash
virtctl start vm-rhel-9 -n virt-lab
```

### 16.3. Validando a localização da VM

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o wide
```

Como inicialmente apenas o `worker-0` foi preparado para a rede, confirme que a VM foi agendada em um node compatível.

Se permanecer em `Pending`, investigue os eventos do `virt-launcher` e a disponibilidade do recurso associado à bridge.

### 16.4. Consultando as interfaces da VMI

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o json | jq '.status.interfaces'
```

Consulte também o Pod:

```bash
oc get pods -n virt-lab \
  -l kubevirt.io=virt-launcher \
  -o wide
```

Depois examine os dados reportados pelo Multus:

```bash
oc get pod <virt-launcher> \
  -n virt-lab \
  -o json | jq -r '
    .metadata.annotations[
      "k8s.v1.cni.cncf.io/network-status"
    ]
  '
```

### 16.5. Validação dentro do sistema operacional

Acesse o console serial:

```bash
virtctl console vm-rhel-9 -n virt-lab
```

Dentro da VM:

```bash
ip -br address
```

Exemplo ilustrativo:

```text
lo        UNKNOWN    127.0.0.1/8
enp1s0    UP         10.0.2.2/24
enp2s0    UP         192.168.120.50/24
```

Consulte as rotas:

```bash
ip route
```

Verifique qual interface será utilizada para alcançar o gateway da VLAN.

```bash
ip route get 192.168.120.1
```

Teste a conectividade, considerando que o gateway permita ICMP:

```bash
ping -c 4 192.168.120.1
```

Além do gateway, teste um serviço real disponível na rede corporativa.

```bash
curl -I https://servico.example.com
```

O serviço utilizado deve existir e ser acessível pela infraestrutura do laboratório.

### 16.6. O que precisa ser comprovado

| Verificação | Resultado esperado |
|---|---|
| VM inicia | Sim |
| VMI executa no servidor preparado | Sim |
| Interface principal existe | Sim |
| Interface adicional existe | Sim |
| Endereço da VLAN recebido ou configurado | Sim |
| Gateway acessível | Conforme política de rede |
| Serviço corporativo acessível | Sim |
| Rota principal da VM preservada | Conforme projeto |
| Rede de gerenciamento do servidor preservada | Sim |

---

## 17. Expandindo a configuração para os demais servidores

Depois de homologar o servidor piloto, podemos ampliar o conjunto de nodes selecionados pela NNCP.

Nossa arquitetura possui três racks. Recomendo validar inicialmente um servidor de cada rack.

### 17.1. Primeira expansão

```bash
oc label node worker-2 virt-network=enabled
```

Acompanhe:

```bash
oc get nncp
```

```bash
oc get nnce worker-2.virt-bond1-br1 -o yaml
```

Depois de validar o `worker-2`, prossiga para o terceiro rack.

```bash
oc label node worker-4 virt-network=enabled
```

Teremos inicialmente:

| Rack | Servidor homologado |
|---|---|
| rack-a | worker-0 |
| rack-b | worker-2 |
| rack-c | worker-4 |

Realize os testes de conectividade em cada localização antes de expandir para os demais servidores.

### 17.2. Segunda expansão

Após a validação dos três racks:

```bash
oc label node worker-1 virt-network=enabled
```

```bash
oc label node worker-3 virt-network=enabled
```

```bash
oc label node worker-5 virt-network=enabled
```

Execute as inclusões sucessivamente, verificando o resultado de cada uma.

### 17.3. Validação consolidada

```bash
oc get nodes \
  -l virt-network=enabled \
  -L topology.kubernetes.io/zone
```

```bash
oc get nncp virt-bond1-br1
```

```bash
oc get nnce | grep virt-bond1-br1
```

Também podemos criar um inventário das interfaces por servidor.

```bash
for NODE in worker-0 worker-1 worker-2 worker-3 worker-4 worker-5
do
  echo "===== ${NODE} ====="

  oc get nns "${NODE}" -o json | jq -r '
    .status.currentState.interfaces[]
    | select(
        .name == "bond1"
        or .name == "br1"
      )
    | [
        .name,
        .type,
        .state,
        .mtu
      ]
    | @tsv
  '
done
```

Exemplo esperado:

```text
===== worker-0 =====
bond1   bond           up   1500
br1     linux-bridge   up   1500

===== worker-1 =====
bond1   bond           up   1500
br1     linux-bridge   up   1500
```

Repita a análise para os demais servidores.

> **Importante:** `NNCP Available` e interfaces em estado `up` representam validações da configuração local. A homologação também exige testes de tráfego através da infraestrutura física.

---

## 18. Disponibilizando as redes para os workers KubeVirt de HCP

Depois de homologar a infraestrutura com VMs convencionais, podemos planejá-la para utilização pelos Hosted Clusters.

A documentação do OpenShift 4.22 permite conectar os workers de um NodePool a redes adicionais utilizando NADs.

### 18.1. Arquitetura final

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        HC["HostedCluster hc-prod-01"]
        NP["NodePool workers"]

        HC --> NP

        subgraph N1["worker-0 — rack-a"]
            VM1["Worker KubeVirt 01"]
            BR1["br1"]
            B1["bond1"]

            VM1 --- BR1
            BR1 --- B1
        end

        subgraph N2["worker-2 — rack-b"]
            VM2["Worker KubeVirt 02"]
            BR2["br1"]
            B2["bond1"]

            VM2 --- BR2
            BR2 --- B2
        end

        subgraph N3["worker-4 — rack-c"]
            VM3["Worker KubeVirt 03"]
            BR3["br1"]
            B3["bond1"]

            VM3 --- BR3
            BR3 --- B3
        end

        NP --> VM1
        NP --> VM2
        NP --> VM3

        OVN["Pod Network do Management Cluster"]

        OVN --- VM1
        OVN --- VM2
        OVN --- VM3
    end

    B1 --- VLAN["VLAN 120"]
    B2 --- VLAN
    B3 --- VLAN

    VLAN --- LAN["Rede corporativa"]
```

Nesse modelo, cada worker possui:

- Uma interface principal conectada à Pod Network.
- Uma interface adicional conectada à VLAN 120.

### 18.2. Preparação das NADs para HCP

As NADs criadas anteriormente pertencem ao namespace de laboratório `virt-lab`.

Para utilizar a infraestrutura em HCP, será necessário disponibilizar as definições nos namespaces apropriados para os workers e referenciá-las conforme o procedimento de criação do Hosted Cluster.

O parâmetro utilizado é:

```bash
--additional-network name:<namespace>/<nad>
```

Exemplo conceitual:

```bash
--additional-network name:infra-hcp/vlan120
```

O namespace `infra-hcp` é ilustrativo e precisa ser compatibilizado com a implantação efetiva dos recursos de infraestrutura.

### 18.3. Criação de um Hosted Cluster com rede adicional

```bash
hcp create cluster kubevirt \
  --name hc-prod-01 \
  --node-pool-replicas 3 \
  --pull-secret /caminho/pull-secret.json \
  --memory 8Gi \
  --cores 2 \
  --additional-network name:infra-hcp/vlan120
```

Para solicitar duas redes adicionais:

```bash
--additional-network name:infra-hcp/vlan120 \
--additional-network name:infra-hcp/vlan130
```

Esses exemplos demonstram os parâmetros de networking e não representam o procedimento completo de implantação.

### 18.4. A interface adicional do worker pode ser utilizada automaticamente pelos Pods?

Precisamos distinguir dois níveis de configuração.

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]
        NAD1["NAD da infraestrutura"]
        BR["Linux bridge física"]
        VM["Worker KubeVirt"]

        NAD1 --> BR
        BR --> VM
    end

    subgraph GUEST["Hosted Cluster"]
        NODE["Node RHCOS"]
        NETWORK["Configuração de rede do Hosted Cluster"]
        APP["Pod da aplicação"]

        NODE --> NETWORK
        NETWORK --> APP
    end

    VM --> NODE
```

A associação de uma interface adicional ao worker disponibiliza conectividade ao sistema operacional virtualizado.

A disponibilização dessa rede para os Pods das aplicações envolve configurações adicionais dentro do Hosted Cluster.

O procedimento de conexão de redes adicionais ao NodePool, por si só, não descreve a configuração completa dessas redes para os workloads consumidores.

Portanto, não devemos considerar que uma NAD criada no Management Cluster estará automaticamente disponível na API do Hosted Cluster.

Esse assunto será retomado na Fase 5.

---

## 19. Impactos sobre Live Migration e alta disponibilidade

Nas aulas anteriores, estudamos os requisitos de storage e as características das interfaces de rede.

Agora podemos relacionar essas dependências à distribuição física dos servidores.

### 19.1. Cenário saudável

```mermaid
flowchart LR
    subgraph A["Rack A"]
        VM1["VM em execução"]
        BR1["br1"]
        B1["bond1"]

        VM1 --> BR1
        BR1 --> B1
    end

    subgraph B["Rack B"]
        VM2["Destino da VM"]
        BR2["br1"]
        B2["bond1"]

        VM2 --> BR2
        BR2 --> B2
    end

    VM1 -->|"Live Migration"| VM2

    B1 --> VLAN["VLAN 120"]
    B2 --> VLAN

    VM1 --> STORAGE["Storage RWX"]
    VM2 --> STORAGE
```

Nesse cenário, o servidor de destino possui os recursos necessários para manter a VM conectada.

### 19.2. Cenário de falha parcial

Considere a seguinte situação.

| Servidor | bond1 | br1 | VLAN 120 liberada no switch |
|---|---|---|---|
| worker-0 | UP | UP | Sim |
| worker-1 | UP | UP | Sim |
| worker-2 | UP | UP | Não |
| worker-3 | UP | UP | Sim |

O NMState pode ter concluído a configuração local do `worker-2` com sucesso.

Entretanto, a conectividade da VM com a VLAN 120 poderá falhar quando ela executar nesse servidor.

Esse tipo de problema demonstra por que precisamos validar a infraestrutura de rede de ponta a ponta.

### 19.3. Bonding e Live Migration resolvem problemas diferentes

| Evento | Mecanismo de proteção |
|---|---|
| Falha de uma interface física | Bonding |
| Falha de um cabo | Bonding |
| Falha de um switch, com caminho redundante funcional | Bonding e arquitetura física |
| Manutenção planejada de um servidor | Live Migration |
| Falha abrupta de um servidor | Mecanismos de recuperação das VMs e workloads |
| Falha de uma VLAN em todos os racks | Recuperação da infraestrutura de rede |
| Falha do backend de storage | Mecanismos de disponibilidade do armazenamento |

A redundância de interfaces também não substitui a distribuição das VMs entre servidores e racks diferentes.

Esses mecanismos são complementares.

---

## 20. Troubleshooting de NMState e redes físicas

### 20.1. Fluxo recomendado

```mermaid
flowchart TD
    START["VM sem conectividade na rede adicional"]

    NNCP{"NNCP aplicada?"}
    NNCE{"NNCE saudável no node?"}
    BOND{"Bond operacional?"}
    BR{"Bridge disponível?"}
    NAD{"NAD correta?"}
    VMI{"Interface associada à VM?"}
    IP{"Guest possui endereço IP?"}
    VLAN{"VLAN disponível no switch?"}

    A["Investigar seletor e manifesto"]
    B["Examinar traceback e NNS"]
    C["Investigar NICs, cabos e switches"]
    D["Investigar configuração da bridge"]
    E["Verificar configuração CNI"]
    F["Investigar Multus e virt-launcher"]
    G["Verificar DHCP e configuração do guest"]
    H["Investigar trunk e infraestrutura física"]
    OK["Investigar rotas, MTU e serviços"]

    START --> NNCP

    NNCP -->|Não| A
    NNCP -->|Sim| NNCE

    NNCE -->|Não| B
    NNCE -->|Sim| BOND

    BOND -->|Não| C
    BOND -->|Sim| BR

    BR -->|Não| D
    BR -->|Sim| NAD

    NAD -->|Não| E
    NAD -->|Sim| VMI

    VMI -->|Não| F
    VMI -->|Sim| IP

    IP -->|Não| G
    IP -->|Sim| VLAN

    VLAN -->|Não| H
    VLAN -->|Sim| OK
```

### 20.2. Cenário 1 — NNCP em FailedToConfigure

```bash
oc get nncp
```

```bash
oc get nnce
```

```bash
oc get nnce worker-2.virt-bond1-br1 -o yaml
```

Verifique se os nomes das interfaces utilizados na política correspondem ao inventário físico.

```bash
oc get nns worker-2 -o json | jq -r '
  .status.currentState.interfaces[].name
'
```

A própria documentação oficial apresenta como exemplo de troubleshooting uma política que referencia uma interface inexistente.

### 20.3. Cenário 2 — Bond operacional com perda de redundância

```bash
oc debug node/worker-2 -- \
  chroot /host cat /proc/net/bonding/bond1
```

Exemplo ilustrativo:

```text
Currently Active Slave: eno3

Slave Interface: eno3
MII Status: up

Slave Interface: eno4
MII Status: down
```

Nesse cenário, as VMs ainda podem estar acessíveis.

Entretanto, existe uma degradação da capacidade de recuperação diante da próxima falha de link.

Investigue:

- Cabo.
- Transceiver.
- Interface física.
- Porta do switch.
- Estado administrativo da porta.
- Configuração de velocidade e negociação.

### 20.4. Cenário 3 — Bridge existe, mas a VM não recebe DHCP

Verifique:

```bash
oc get net-attach-def vlan120 \
  -n virt-lab \
  -o yaml
```

```bash
oc debug node/worker-2 -- \
  chroot /host bridge vlan show
```

```bash
oc describe vmi vm-rhel-9 -n virt-lab
```

```bash
oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

Correlacione os resultados com:

- VLAN definida na NAD.
- VLAN permitida no trunk.
- Disponibilidade do servidor DHCP.
- Configuração da interface dentro da VM.
- Funcionamento do caminho físico ativo do bond.

### 20.5. Cenário 4 — Comunicação funciona somente em um rack

Considere o resultado dos testes:

| Rack | VLAN 120 | VLAN 130 |
|---|---|---|
| rack-a | OK | OK |
| rack-b | OK | OK |
| rack-c | Falha | OK |

Esse padrão sugere uma dependência compartilhada pelas portas ou switches do rack-c.

Antes de alterar as NADs de todo o ambiente, compare:

- Configuração das portas físicas.
- VLANs permitidas nos trunks.
- Distribuição das VLANs entre switches.
- Estado das interfaces do bond.
- Configurações efetivas apresentadas pelos NNS.

Essa abordagem ajuda a evitar alterações globais para solucionar um problema restrito a determinada localização física.

---

## 21. Como reverter uma configuração NMState

Este é um dos pontos mais importantes da aula para administração em produção.

### 21.1. Excluir uma NNCP não desfaz a configuração

Considere o comando:

```bash
oc delete nncp virt-bond1-br1
```

A documentação estabelece explicitamente que excluir a política não remove automaticamente as interfaces que foram criadas.

O bond e a bridge podem continuar presentes nos servidores físicos.

Da mesma forma, remover manualmente uma interface administrada por uma política ativa pode resultar em sua recriação posterior.

Portanto, precisamos declarar explicitamente o estado desejado para a remoção.

### 21.2. Utilizando state: absent

O NMState permite solicitar a remoção de uma interface utilizando:

```yaml
state: absent
```

Exemplo conceitual para remover a bridge e o bond adicionais do nosso laboratório:

```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy

metadata:
  name: virt-bond1-br1

spec:
  nodeSelector:
    virt-network: enabled

  maxUnavailable: 1

  desiredState:
    interfaces:

      - name: br1
        type: linux-bridge
        state: absent

      - name: bond1
        type: bond
        state: absent
```

Esse exemplo expressa a intenção de remover as duas interfaces virtuais que criamos.

**Ele não representa uma restauração completa da configuração anterior das interfaces físicas.**

A documentação alerta que as interfaces anteriormente subordinadas a bonds e bridges podem permanecer em estado `down` após a remoção.

Caso elas precisem continuar operacionais, é necessário declarar também sua configuração final apropriada na política.

### 21.3. Procedimento recomendado de reversão

Antes de executar essa operação:

1. Identifique todas as VMs que utilizam a bridge.
2. Retire os consumidores da rede de maneira planejada.
3. Confirme a configuração original das interfaces físicas.
4. Prepare o manifesto que representa o estado final desejado.
5. Preserve o acesso à rede de gerenciamento e ao BMC.
6. Aplique a alteração inicialmente em um servidor piloto, com uma política cujo escopo esteja devidamente isolado.
7. Valide NNCP, NNCE e NNS.
8. Confirme a conectividade física e lógica.
9. Prossiga gradativamente para os demais servidores.

Somente depois de confirmar que o estado desejado de remoção foi aplicado deve-se avaliar a exclusão da política.

> **Atenção:** remover a label de seleção de um node também não deve ser utilizado como mecanismo de rollback. A remoção da seleção não equivale à declaração explícita de restauração da configuração física.

---

## 22. Cuidados para preservar a conectividade do Management Cluster

Durante a administração de redes físicas, algumas decisões possuem impacto muito maior do que a configuração de uma VM individual.

### 22.1. Evitar alterações desnecessárias na rede principal

No nosso projeto, a infraestrutura de gerenciamento está associada a:

```text
eno1
eno2
bond0
br-ex
```

As alterações desta aula foram intencionalmente concentradas em:

```text
eno3
eno4
bond1
br1
```

Evite incorporar a interface principal do cluster a uma nova Linux bridge sem um projeto específico e um procedimento compatível com a topologia existente.

### 22.2. Preservar o acesso fora de banda

Antes de alterações em produção, confirme o funcionamento do:

- iDRAC.
- Console remoto.
- BMC.
- Acesso à rede de gerenciamento físico.

Se a conectividade do sistema operacional for perdida, o acesso fora de banda pode ser necessário para identificar e recuperar a configuração.

### 22.3. Não depender exclusivamente do resultado da NNCP

O estado `Available` precisa ser combinado com outros testes.

| Camada | Validação |
|---|---|
| NMState | NNCP e NNCE |
| Sistema operacional | NNS e interfaces |
| Bond | Estado dos dois links |
| Linux bridge | Associação das portas |
| Multus | Associação das redes adicionais |
| Infraestrutura física | VLANs e switches |
| VM | Endereçamento e rotas |
| Aplicação | Comunicação com o serviço de destino |

### 22.4. Manter configurações versionadas

Como você já trabalha com GitOps, considero especialmente interessante manter os seguintes manifests sob controle de versão:

- Instalação do Kubernetes NMState Operator.
- Instância NMState.
- NNCPs por perfil de hardware.
- NetworkAttachmentDefinitions.
- Configurações de redes adicionais dos NodePools.
- Manifestos de reversão previamente revisados.

O processo de sincronização das políticas deve respeitar a expansão controlada entre servidores e racks.

Uma sincronização automática mal planejada pode propagar uma configuração incorreta para diversos servidores simultaneamente.

---

## 23. Checklist de homologação da rede física

Antes de considerar a infraestrutura preparada para os Hosted Clusters, recomendo validar os seguintes itens.

### 23.1. NMState

- [ ] Kubernetes NMState Operator instalado.
- [ ] Instância `nmstate` disponível.
- [ ] Componentes operacionais em todos os nodes.
- [ ] NNS disponível para cada servidor.
- [ ] NNCP aplicada somente aos servidores desejados.
- [ ] NNCE sem falhas nos servidores selecionados.
- [ ] Configuração de reversão planejada.

### 23.2. Infraestrutura física

- [ ] Interfaces de gerenciamento identificadas e preservadas.
- [ ] Interfaces adicionais inventariadas.
- [ ] Bonds configurados.
- [ ] Links físicos redundantes operacionais.
- [ ] VLANs liberadas em ambos os caminhos.
- [ ] MTU consistente.
- [ ] Configuração validada em todos os racks.
- [ ] Acesso ao BMC disponível.

### 23.3. OpenShift Virtualization

- [ ] Linux bridges configuradas.
- [ ] NADs criadas.
- [ ] VMs de laboratório conectadas às redes adicionais.
- [ ] Endereçamento IP funcional.
- [ ] Rotas validadas.
- [ ] Comunicação com serviços externos validada.
- [ ] Conectividade testada em diferentes servidores físicos.

### 23.4. Preparação para HCP

- [ ] Definição da rede principal dos workers.
- [ ] Necessidade de redes secundárias identificada.
- [ ] Topologias compatíveis com o suporte do HyperShift.
- [ ] Namespaces das NADs planejados.
- [ ] Conectividade necessária aos endpoints do Hosted Control Plane prevista.
- [ ] Disponibilidade das redes nos destinos de Live Migration.
- [ ] Testes de migração e manutenção previstos para a Aula 09.

Os exemplos desta aula são destinados ao planejamento e ao laboratório. Não foram executados em uma infraestrutura real. O manifesto combinado de `bond1` e `br1` foi elaborado a partir dos exemplos oficiais e precisa ser validado contra o inventário físico e a configuração dos switches do ambiente.

---

## 24. Comandos essenciais para consulta rápida

### Estado do NMState

```bash
oc get nmstate

oc get pods -n openshift-nmstate -o wide

oc get daemonset -n openshift-nmstate
```

### Estado atual da rede

```bash
oc get nns

oc get nns worker-0 -o yaml
```

### Políticas

```bash
oc get nncp

oc describe nncp virt-bond1-br1

oc get nncp virt-bond1-br1 -o yaml
```

### Resultados individuais

```bash
oc get nnce

oc get nnce worker-0.virt-bond1-br1 -o yaml
```

### Bridges e bonds

```bash
oc debug node/worker-0 -- \
  chroot /host ip -br link
```

```bash
oc debug node/worker-0 -- \
  chroot /host cat /proc/net/bonding/bond1
```

```bash
oc debug node/worker-0 -- \
  chroot /host bridge link show
```

```bash
oc debug node/worker-0 -- \
  chroot /host bridge vlan show
```

### Redes adicionais

```bash
oc get net-attach-def -A

oc get net-attach-def vlan120 -n virt-lab -o yaml
```

### Máquinas virtuais

```bash
oc get vmi -A -o wide

oc get pods -A -l kubevirt.io=virt-launcher -o wide
```

---

## 25. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

- [ ] Qual é a responsabilidade do Kubernetes NMState Operator?
- [ ] Qual é a diferença entre NNS, NNCP e NNCE?
- [ ] Como identificar as interfaces físicas disponíveis em um servidor?
- [ ] Como restringir a aplicação de uma NNCP a determinados nodes?
- [ ] Qual é o impacto do parâmetro `maxUnavailable`?
- [ ] Quais modos de bonding são suportados pelo OpenShift Virtualization?
- [ ] Por que devemos evitar políticas independentes para interfaces interdependentes?
- [ ] Como criar um bond e uma Linux bridge utilizando uma única NNCP?
- [ ] Por que a bridge de virtualização pode operar sem endereço IP?
- [ ] Qual é a diferença entre definir uma VLAN na NNCP e defini-la na NAD?
- [ ] Como disponibilizar múltiplas VLANs utilizando uma bridge compartilhada?
- [ ] Como identificar uma falha restrita a um servidor?
- [ ] Por que uma NNCP aplicada com sucesso não comprova a comunicação externa?
- [ ] Por que excluir uma NNCP não restaura a rede anterior?
- [ ] Como preparar as redes adicionais para os workers KubeVirt?
- [ ] Como validar a disponibilidade da rede em potenciais destinos de Live Migration?

Para o nosso objetivo, não considero necessário aprofundar neste momento configurações avançadas de roteamento baseado em políticas, VRFs, SR-IOV ou administração interna dos componentes do NMState.

O conhecimento desenvolvido nas Aulas 06 e 07 fornece a base necessária para preparar e administrar a conectividade convencional das VMs e iniciar a integração com os Hosted Clusters.

---

## 26. Próxima aula

Na **Aula 08 — Scheduling, CPU, memória e distribuição das máquinas virtuais**, estudaremos como o Management Cluster seleciona os servidores físicos que executarão os workers virtuais.

Esse assunto será especialmente importante porque planejamos hospedar múltiplos Hosted Clusters utilizando os mesmos servidores bare metal.

Precisaremos compreender:

- Como CPU e memória são solicitadas pelas VMs.
- Relação entre recursos da VM e requests do `virt-launcher`.
- Overcommit.
- Recursos computacionais reservados para virtualização.
- CPU dedicada e compartilhada.
- Node selectors, affinity e anti-affinity.
- TopologySpreadConstraints.
- Distribuição entre servidores e racks.
- Capacidade necessária para manutenção e Live Migration.
- Scheduling dos workers KubeVirt administrados por NodePools.

**Pergunta sugerida para continuidade:**

> Vamos continuar a Fase 3, Aula 08. Explique o scheduling e o dimensionamento de CPU e memória das VMs no OpenShift Virtualization 4.22 para hospedar múltiplos Hosted Clusters, incluindo requests do virt-launcher, overhead, overcommit, CPU dedicada, nodeSelector, affinity, anti-affinity, topologySpreadConstraints e distribuição dos workers KubeVirt entre servidores físicos e racks. Utilize exclusivamente o MCP da Red Hat.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Container Platform 4.22 — Kubernetes NMState

1. [NMState Operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-telco_core_nmstate_operator)  
   Responsabilidades do operador e gerenciamento declarativo das configurações de rede dos nodes.

2. [Install the Kubernetes NMState Operator by using the web console](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-k8s_nmstate_installing_the_kubernetes_nmstate_operator)  
   Instalação pelo console e criação da instância singleton NMState.

3. [Install the Kubernetes NMState Operator by using the CLI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-k8s_nmstate_deploying_nmstate_cli)  
   Namespace, OperatorGroup, Subscription, instância NMState e validação da instalação.

4. [View the network state of a node by using the CLI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_viewing_network_state_of_node)  
   Consulta dos recursos NodeNetworkState e configuração atual das interfaces.

5. [About the NodeNetworkConfigurationPolicy manifest file](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-node_network_configuration_policy_file)  
   Estrutura das políticas, nomes reservados, ordenação e comportamento durante exclusão.

6. [Create an interface on nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_creating_interface_on_nodes)  
   Utilização de nodeSelector, aplicação de políticas e controle de paralelismo com maxUnavailable.

7. [Confirm node network policy updates on nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_confirming_policy_updates_on_nodes)  
   Validação de NNCPs, resultados individuais de NNCEs e diagnóstico de falhas.

8. [Example policy configurations for different interfaces](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_nmstate_example_policy_configurations)  
   Considerações sobre dependência entre políticas e aplicação de configurações relacionadas.

9. [Example: Bond interface node network configuration policy](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_example_bond_nncp)  
   Configuração de bonds, modos suportados e requisitos de integração com switches.

10. [Example: Multiple interfaces in the same node network configuration policy](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_example_nmstate_multiple_interfaces)  
    Configuração de interfaces interdependentes, agregação de links e interfaces VLAN.

11. [Troubleshoot an incorrect node network configuration policy configuration](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_troubleshooting_incorrect_policy_config)  
    Investigação de políticas incorretas, interfaces inexistentes e falhas individuais de aplicação.

12. [Remove an interface from nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_removing_interface_from_nodes)  
    Remoção de interfaces utilizando `state: absent` e cuidados com a restauração da conectividade.

### Red Hat OpenShift Virtualization 4.22

13. [Connect a VM to the physical network with a Linux bridge](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_connect_vms_to_linux_bridge_network)  
    Integração entre configuração física dos nodes, Linux bridges, NADs e máquinas virtuais.

14. [Create a Linux bridge node network configuration policy](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_creating_linux_bridge_nncp_2)  
    Criação de Linux bridge por NNCP, associação de portas e configuração de endereçamento.

15. [Create a Linux bridge NAD with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_creating_linux_bridge_nad_cli)  
    Configuração de VLANs, resourceName, MAC spoof checking, seleção de nodes e restrições de IPAM.

16. [Hot plug a secondary network interface with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_hot_plugging_bridge_network_interface_cli)  
    Associação de interfaces adicionais a máquinas virtuais e relação com Live Migration.

### Red Hat OpenShift Container Platform 4.22 — Hosted Control Planes

17. [Adding multiple networks to a node pool](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_add_networks)  
    Disponibilização de NADs para workers KubeVirt, argumento `--additional-network` e topologias de rede suportadas.

18. [Using an additional network as default](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-hcp_virt_addl_network_deploying_hosted_control_planes_on_openshift_virtualization)  
    Configuração de uma rede adicional como rede principal dos workers dos Hosted Clusters.

---

<a name="aula-08"></a>

## Aula 08 — Scheduling, CPU, memória e distribuição das máquinas virtuais

[↑ Voltar ao índice](#indice)

**Fase 3 — OpenShift Virtualization**  
**Versões de referência — OpenShift Virtualization 4.22 e OpenShift Container Platform 4.22**

---

## 1. Objetivo da aula

Até este momento, estudamos os principais componentes responsáveis pela execução das máquinas virtuais, pelo provisionamento dos discos e pela conectividade de rede.

Agora precisamos responder a algumas perguntas fundamentais para o dimensionamento e a sustentação da infraestrutura:

- Quantas máquinas virtuais podemos executar em cada servidor físico?
- Uma VM com 8 vCPUs consome necessariamente 8 CPUs físicas?
- Quanto de memória o `virt-launcher` necessita além da memória configurada para a VM?
- Como funciona o overcommit de CPU e memória?
- Como evitar que todos os workers de um Hosted Cluster sejam executados no mesmo servidor?
- Como distribuir os workers entre diferentes racks?
- Quanto de capacidade precisamos manter disponível para manutenção e recuperação de falhas?

Essas decisões influenciam diretamente a disponibilidade, o desempenho e a eficiência econômica de uma infraestrutura que hospeda múltiplos Hosted Clusters.

Ao final desta aula, você deverá conseguir planejar uma distribuição inicial das VMs, identificar limitações de capacidade e diagnosticar problemas de scheduling.

---

## 2. O principal desafio — Dois níveis de scheduling

Em uma arquitetura OpenShift tradicional instalada sobre VMware, você já possui dois níveis de administração de recursos computacionais.

O VMware administra os recursos físicos das máquinas virtuais, enquanto o OpenShift administra os recursos disponibilizados pelos seus nodes.

Na arquitetura de Hosted Control Planes sobre OpenShift Virtualization, continuaremos tendo dois níveis de scheduling, mas ambos estarão fundamentados nos mecanismos do Kubernetes.

### 2.1. Arquitetura

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        SCH1["Kubernetes Scheduler<br/>Management Cluster"]

        subgraph PHYSICAL["Servidor físico worker-0"]

            subgraph POD1["Pod virt-launcher"]
                VM1["Worker virtual — hc-prod-01<br/>8 vCPU / 32 GiB"]
            end

            subgraph POD2["Pod virt-launcher"]
                VM2["Worker virtual — hc-prod-02<br/>8 vCPU / 32 GiB"]
            end

        end

        SCH1 --> POD1
        SCH1 --> POD2
    end

    subgraph HC1["Hosted Cluster hc-prod-01"]
        SCH2["Kubernetes Scheduler"]
        APP1["Pods das aplicações"]
        SCH2 --> APP1
    end

    subgraph HC2["Hosted Cluster hc-prod-02"]
        SCH3["Kubernetes Scheduler"]
        APP2["Pods das aplicações"]
        SCH3 --> APP2
    end

    APP1 -.->|"Executam em"| VM1
    APP2 -.->|"Executam em"| VM2
```

O primeiro nível decide em qual servidor físico o worker virtual será executado.

O segundo nível decide em qual worker virtual os Pods das aplicações serão executados.

| Característica | Management Cluster | Hosted Cluster |
|---|---|---|
| Unidade administrada pelo scheduler | Pod virt-launcher e demais Pods | Pods das aplicações e componentes locais |
| Recursos disponíveis | CPU e memória dos servidores físicos | CPU e memória disponibilizadas pelas VMs |
| Objeto que representa o servidor | Node bare metal | Node virtual RHCOS |
| Responsabilidade | Distribuir a infraestrutura virtual | Distribuir os workloads do Hosted Cluster |
| Domínio de falha | Servidor físico, rack e infraestrutura | Worker virtual e suas dependências |

### 2.2. Consequência operacional

Imagine que três réplicas de uma aplicação estejam distribuídas entre três workers virtuais diferentes.

```mermaid
flowchart TB
    subgraph HOST["Servidor físico worker-0"]

        subgraph VM1["Worker virtual 01"]
            P1["Aplicação — Réplica 1"]
        end

        subgraph VM2["Worker virtual 02"]
            P2["Aplicação — Réplica 2"]
        end

        subgraph VM3["Worker virtual 03"]
            P3["Aplicação — Réplica 3"]
        end

    end

    style HOST fill:#fee2e2,stroke:#dc2626,color:#000
```

Do ponto de vista do Hosted Cluster, as réplicas estão distribuídas entre três nodes.

Entretanto, uma única falha física pode interromper as três réplicas simultaneamente.

Esse é um dos principais motivos pelos quais precisamos administrar a distribuição das VMs no Management Cluster.

> **Princípio de arquitetura:** a alta disponibilidade configurada dentro do Hosted Cluster depende também da distribuição física dos seus workers virtuais.

---

## 3. Como ocorre o scheduling de uma máquina virtual

Na Aula 03, estudamos o relacionamento entre VM, VMI e `virt-launcher`.

O ponto mais importante para esta aula é que a execução da máquina virtual depende do agendamento do Pod que hospeda seu ambiente de virtualização.

```mermaid
sequenceDiagram
    participant NP as NodePool
    participant CTRL as Controllers de infraestrutura
    participant VM as VirtualMachine
    participant VMI as VirtualMachineInstance
    participant VC as virt-controller
    participant SCH as kube-scheduler
    participant NODE as Node físico

    NP->>CTRL: Solicita novos workers
    CTRL->>VM: Cria configuração da VM
    VM->>VMI: Solicita instância
    VMI->>VC: Instância disponível
    VC->>SCH: Pod virt-launcher pendente

    SCH->>SCH: Avalia capacidade e restrições
    SCH->>NODE: Atribui Pod ao servidor

    NODE->>NODE: Inicializa ambiente de virtualização
```

Durante a seleção do servidor físico, diferentes requisitos precisam ser atendidos simultaneamente.

| Critério | Exemplo |
|---|---|
| CPU disponível | Request de CPU do virt-launcher |
| Memória disponível | Memória solicitada pela VM e overhead |
| Node selector | Node destinado à virtualização |
| Afinidade | Preferência ou exigência de determinados servidores |
| Anti-afinidade | Evitar concentração de VMs relacionadas |
| Taints e tolerations | Permitir execução em servidores reservados |
| Storage | Volume acessível pelo servidor |
| Networking | Existência da bridge ou recurso necessário |
| Hardware | CPU compatível ou dispositivos específicos |
| Topologia | Distribuição entre hosts ou zonas |

Uma VM pode permanecer em `Pending` mesmo quando o cluster possui grande quantidade de CPU e memória livres.

Isso acontece porque os recursos necessários precisam estar disponíveis **em um mesmo servidor elegível**.

---

## 4. Entendendo CPU física, CPU lógica e vCPU

Antes de calcularmos o overcommit, devemos distinguir três conceitos.

| Conceito | Significado |
|---|---|
| Core físico | Núcleo físico do processador |
| CPU lógica | Unidade de processamento apresentada pelo sistema operacional do servidor |
| vCPU | Unidade de processamento apresentada ao sistema operacional convidado |

Considere um servidor hipotético.

| Característica | Quantidade |
|---|---:|
| Processadores físicos | 2 |
| Cores por processador | 24 |
| Total de cores físicos | 48 |
| Threads por core | 2 |
| CPUs lógicas | 96 |
| Memória RAM | 512 GiB |

Essa configuração será utilizada como referência didática para nossos cálculos.

### 4.1. Consultando a capacidade reconhecida pelo OpenShift

```bash
oc get node worker-0 -o json | jq '{
  capacity: .status.capacity,
  allocatable: .status.allocatable
}'
```

Para uma visão resumida:

```bash
oc get nodes \
  -o custom-columns='NODE:.metadata.name,CPU:.status.capacity.cpu,CPU-ALLOCATABLE:.status.allocatable.cpu,MEMORY:.status.capacity.memory,MEMORY-ALLOCATABLE:.status.allocatable.memory'
```

A diferença entre `capacity` e `allocatable` deve ser considerada durante o planejamento.

- `capacity` representa a capacidade reportada pelo servidor.
- `allocatable` representa os recursos disponibilizados para o agendamento de workloads após as reservas aplicáveis.

### 4.2. Identificando a topologia física

```bash
oc debug node/worker-0 -- chroot /host lscpu
```

Exemplo ilustrativo:

```text
CPU(s):                  96
Thread(s) per core:      2
Core(s) per socket:      24
Socket(s):               2
NUMA node(s):            2
```

Essas informações serão especialmente importantes quando avaliarmos workloads com CPU dedicada.

> **Atenção:** 96 CPUs lógicas não equivalem automaticamente ao desempenho de 96 cores físicos independentes. No dimensionamento, diferencie a capacidade contabilizada pelo scheduler da capacidade efetiva de processamento do hardware.

---

## 5. CPU configurada na VM versus CPU solicitada pelo virt-launcher

Uma máquina virtual pode ser configurada com determinada quantidade de vCPUs.

Exemplo simplificado:

```yaml
spec:
  template:
    spec:
      domain:
        cpu:
          sockets: 1
          cores: 8
          threads: 1

        memory:
          guest: 32Gi
```

Nesse exemplo, o sistema operacional convidado recebe uma topologia com oito vCPUs.

```text
1 socket × 8 cores × 1 thread = 8 vCPUs
```

Entretanto, precisamos distinguir:

1. A quantidade de CPUs virtuais apresentada ao sistema operacional.
2. A quantidade de CPU solicitada ao scheduler do Management Cluster.
3. A quantidade de CPU efetivamente consumida em determinado momento.

```mermaid
flowchart TB
    VM["VirtualMachine<br/>8 vCPUs"]

    RATIO["Política de alocação de CPU"]

    POD["virt-launcher<br/>CPU request"]

    SCHED["Scheduler do Management Cluster"]

    HOST["Recursos do servidor físico"]

    VM --> RATIO
    RATIO --> POD
    POD --> SCHED
    SCHED --> HOST
```

Essa separação é o fundamento do overcommit de CPU no OpenShift Virtualization.

---

## 6. Overcommit de CPU

O OpenShift Virtualization 4.22 permite controlar a quantidade de vCPUs mapeadas para os recursos de CPU do servidor por meio de uma configuração do HyperConverged Operator.

O parâmetro documentado é:

```yaml
spec:
  resourceRequirements:
    vmiCPUAllocationRatio: 10
```

Esse parâmetro define a proporção utilizada no cálculo do CPU request do Pod da VM quando aplicável.

Quanto maior a proporção, menor será a quantidade de CPU solicitada pelo Pod para determinada quantidade de vCPUs.

### 6.1. Fórmula oficial

A documentação estabelece a seguinte relação:

\[
CPU_{request} =
\frac{Quantidade\ de\ vCPUs}{vmiCPUAllocationRatio}
\]

Considere uma VM com oito vCPUs.

| Allocation Ratio | vCPUs da VM | CPU request calculado |
|---|---:|---:|
| 1:1 | 8 | 8 CPUs |
| 2:1 | 8 | 4 CPUs |
| 4:1 | 8 | 2 CPUs |
| 5:1 | 8 | 1,6 CPU |
| 10:1 | 8 | 0,8 CPU |
| 20:1 | 8 | 0,4 CPU |

Em unidades Kubernetes:

| Allocation Ratio | CPU request |
|---|---:|
| 1:1 | 8000m |
| 2:1 | 4000m |
| 4:1 | 2000m |
| 5:1 | 1600m |
| 10:1 | 800m |
| 20:1 | 400m |

Esses valores representam o cálculo referente às vCPUs, sem incorporar eventuais necessidades adicionais ou configurações específicas do Pod.

A documentação apresenta a proporção 10:1 como exemplo de funcionamento. O conteúdo consultado não confirma esse valor como padrão universal da versão 4.22.

### 6.2. Exemplo visual de overcommit

Considere quatro VMs com quatro vCPUs cada e uma proporção de 4:1.

```mermaid
flowchart TB
    VM1["VM 01<br/>4 vCPUs"]
    VM2["VM 02<br/>4 vCPUs"]
    VM3["VM 03<br/>4 vCPUs"]
    VM4["VM 04<br/>4 vCPUs"]

    R1["Request 1 CPU"]
    R2["Request 1 CPU"]
    R3["Request 1 CPU"]
    R4["Request 1 CPU"]

    VM1 --> R1
    VM2 --> R2
    VM3 --> R3
    VM4 --> R4

    R1 --> HOST["Servidor físico<br/>4 CPUs solicitadas"]
    R2 --> HOST
    R3 --> HOST
    R4 --> HOST

    style HOST fill:#dbeafe,stroke:#2563eb,color:#000
```

O conjunto possui:

- 16 vCPUs apresentadas aos sistemas operacionais.
- 4 CPUs calculadas como requests das VMs.
- Uma demanda real de processamento que dependerá da utilização de cada máquina.

### 6.3. O que acontece quando todas as VMs precisam de CPU?

O compartilhamento permite aumentar a densidade de máquinas virtuais quando os workloads não utilizam simultaneamente toda a capacidade disponibilizada.

Entretanto, se várias VMs apresentarem alta demanda de CPU ao mesmo tempo, haverá competição pelos recursos de processamento físico.

Em uma infraestrutura HCP, isso pode afetar simultaneamente workers de vários Hosted Clusters.

Entre os sintomas que justificam uma investigação de contenção de CPU estão:

- Aumento de latência das aplicações.
- Lentidão no processamento dos workers.
- Maior tempo de inicialização das VMs.
- Degradação durante picos simultâneos.
- Diferenças de desempenho entre workers com configurações virtuais idênticas.

O overcommit aumenta a eficiência de utilização, mas não aumenta a capacidade física de processamento disponível.

### 6.4. Consultando a configuração atual do HCO

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '.spec.resourceRequirements'
```

Para consultar especificamente a proporção:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o jsonpath='{.spec.resourceRequirements.vmiCPUAllocationRatio}{"\n"}'
```

Se o campo estiver ausente, não conclua automaticamente que a proporção é 1:1.

A ausência de configuração explícita exige verificar os valores efetivamente aplicados às VMs e aos respectivos Pods.

### 6.5. Alterando a proporção de CPU

O procedimento oficial utiliza a edição do recurso HyperConverged.

```bash
oc edit hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv
```

Exemplo de configuração 1:1:

```yaml
spec:
  resourceRequirements:
    vmiCPUAllocationRatio: 1
```

Nesse caso, o request calculado corresponde à quantidade total de vCPUs.

Exemplo hipotético de configuração 4:1:

```yaml
spec:
  resourceRequirements:
    vmiCPUAllocationRatio: 4
```

> **Cuidado em produção:** essa configuração pertence ao HCO e possui abrangência de plataforma. Antes de alterá-la, avalie o impacto sobre as diferentes classes de workloads, os Hosted Clusters existentes e as futuras solicitações de scheduling.

Para o primeiro laboratório, recomendo manter a configuração existente e medir os requests efetivos antes de iniciar qualquer ajuste global.

---

## 7. CPU compartilhada, CPU garantida e CPU dedicada

Esses conceitos frequentemente são confundidos.

### 7.1. CPU compartilhada

No modelo convencional, as VMs podem compartilhar recursos de CPU com outras VMs e workloads do mesmo servidor.

```mermaid
flowchart TB
    V1["VM 01"]
    V2["VM 02"]
    V3["VM 03"]

    POOL["Conjunto compartilhado de CPUs"]

    C1["CPU 0"]
    C2["CPU 1"]
    C3["CPU 2"]
    C4["CPU 3"]

    V1 --> POOL
    V2 --> POOL
    V3 --> POOL

    POOL --> C1
    POOL --> C2
    POOL --> C3
    POOL --> C4
```

Esse modelo favorece a consolidação de workloads.

É uma alternativa inicial interessante para ambientes de desenvolvimento, homologação e aplicações sem requisitos rígidos de latência.

### 7.2. CPU garantida para workers HCP

O OpenShift Container Platform 4.22 permite solicitar recursos garantidos de CPU para as VMs KubeVirt provisionadas pelo HyperShift.

O parâmetro documentado é:

```bash
--qos-class Guaranteed
```

Exemplo:

```bash
hcp create cluster kubevirt \
  --name hc-prod-01 \
  --node-pool-replicas 3 \
  --pull-secret /caminho/pull-secret.json \
  --memory 32Gi \
  --cores 8 \
  --qos-class Guaranteed
```

O argumento determina que a quantidade especificada de recursos de CPU seja garantida às VMs.

Os valores de CPU, memória e réplicas são exemplos para o laboratório.

Ao utilizar esse modelo, devemos planejar a capacidade considerando a garantia solicitada, em vez de aplicar diretamente a fórmula de compartilhamento apresentada anteriormente.

### 7.3. CPU dedicada

O OpenShift Virtualization também permite configurar VMs com acesso exclusivo a CPUs físicas.

Esse modelo é relevante para workloads sensíveis à latência ou que necessitam reduzir a competição por CPU.

```mermaid
flowchart LR
    VM1["VM 01<br/>CPU dedicada"]
    VM2["VM 02<br/>CPU dedicada"]

    C1["CPU 0"]
    C2["CPU 1"]
    C3["CPU 2"]
    C4["CPU 3"]

    VM1 --> C1
    VM1 --> C2

    VM2 --> C3
    VM2 --> C4
```

A documentação de virtualização estabelece que o CPU Manager deve estar configurado no servidor.

Também orienta verificar a existência da label:

```text
cpumanager=true
```

Podemos consultar:

```bash
oc get nodes -L cpumanager
```

Ou filtrar os nodes identificados:

```bash
oc get nodes -l cpumanager=true
```

Para VMs convencionais, a configuração de recursos dedicados é disponibilizada pelo console em:

```text
Virtualization
  └── VirtualMachines
       └── Configuration
            └── Scheduling
                 └── Dedicated Resources
```

A VM deve estar desligada para executar o procedimento documentado de alteração.

### 7.4. Comparação conceitual

| Característica | Compartilhada | Guaranteed | CPU dedicada |
|---|---|---|---|
| Compartilhamento de processamento | Sim | Depende da configuração de execução | Acesso exclusivo aos recursos atribuídos |
| Garantia de recursos solicitados | Conforme requests | Sim | Sim |
| CPU Manager para exclusividade | Não exigido para compartilhamento | Verificar configuração efetiva | Necessário |
| Potencial de consolidação | Maior | Menor | Menor |
| Previsibilidade de desempenho | Variável | Maior garantia de recursos | Maior isolamento de CPU |
| Consumo de capacidade reservada | Conforme configuração | Correspondente à garantia | Relação direta com CPUs dedicadas |

**Importante:** configurar `vmiCPUAllocationRatio: 1` não equivale automaticamente a habilitar CPU pinning.

Da mesma forma, a documentação específica do argumento `--qos-class Guaranteed` confirma a garantia de recursos, mas o procedimento consultado não detalha sozinho todas as condições necessárias para afirmar exclusividade de cores físicos em qualquer configuração.

Quando essa exclusividade for um requisito, será necessário validar também CPU Manager, configuração da VMI e recursos efetivamente atribuídos no servidor.

### 7.5. NUMA e Huge Pages

Servidores com múltiplos sockets podem possuir diferentes domínios NUMA.

Em workloads sensíveis à latência, a localização da CPU e da memória pode influenciar o desempenho.

O OpenShift Virtualization também disponibiliza recursos dedicados e Huge Pages para cenários que necessitam otimizações específicas.

Para nossa arquitetura inicial, considero suficiente compreender que esses mecanismos existem.

Não recomendo introduzir NUMA tuning, CPU pinning e Huge Pages antes de identificar uma necessidade concreta de desempenho ou isolamento.

---

## 8. Memória das máquinas virtuais

A memória possui características operacionais diferentes das características de compartilhamento de CPU.

Ao criar uma VM com 32 GiB de RAM, precisamos considerar também a memória utilizada pelos componentes que permitem sua execução.

```mermaid
flowchart TB
    subgraph POD["Pod virt-launcher"]
        GUEST["Memória do sistema operacional convidado<br/>32 GiB"]
        QEMU["Overhead de virtualização"]
        PROCESS["Processos auxiliares"]
        DEV["Dispositivos virtuais"]
    end

    POD --> HOST["Memória do servidor físico"]
```

O consumo planejado para a VM deve considerar:

- Memória disponibilizada ao guest.
- Processos do `virt-launcher`.
- Estruturas associadas às vCPUs.
- Dispositivos gráficos.
- Dispositivos adicionais.
- Outras funcionalidades habilitadas para virtualização.

A documentação do OpenShift Virtualization 4.22 fornece uma fórmula para estimar esse overhead.

---

## 9. Overhead de memória por máquina virtual

A fórmula apresentada pela Red Hat é aproximadamente:

\[
Overhead =
0{,}002 \times MemóriaSolicitada
+ 218\ MiB
+ 8\ MiB \times vCPUs
+ 16\ MiB \times DispositivosGráficos
+ Adicionais
\]

Para realizar os cálculos, utilizaremos MiB como unidade de referência.

### 9.1. Componentes do overhead

| Componente | Memória adicional estimada |
|---|---:|
| Parcela proporcional à memória solicitada | 0,2% |
| Processos do virt-launcher | 218 MiB |
| Cada vCPU | 8 MiB |
| Cada dispositivo gráfico | 16 MiB |
| Cada dispositivo SR-IOV | 1 GiB |
| Cada GPU | 1 GiB |
| SEV habilitado | 256 MiB |
| TPM habilitado | 53 MiB |

Esses valores são estimativas baseadas na metodologia de testes da Red Hat. O consumo real pode variar conforme a configuração e a carga do ambiente.

### 9.2. Exemplo — Worker HCP com 8 vCPUs e 32 GiB

Considere uma VM com:

| Recurso | Quantidade |
|---|---:|
| vCPUs | 8 |
| Memória | 32 GiB |
| Dispositivos gráficos | 1 |
| SR-IOV | 0 |
| GPU | 0 |
| SEV | Desabilitado |
| TPM | Desabilitado |

Conversão da memória:

```text
32 GiB = 32.768 MiB
```

Cálculo:

```text
Parcela proporcional = 32.768 × 0,002 = 65,536 MiB
Processos da VM                       = 218 MiB
8 vCPUs × 8 MiB                       = 64 MiB
1 dispositivo gráfico × 16 MiB        = 16 MiB
-------------------------------------------------
Overhead estimado                     = 363,536 MiB
```

Arredondando:

```text
Overhead ≈ 364 MiB
```

Logo, a capacidade estimada para essa VM, sem overcommit de memória, será:

```text
32.768 MiB + 363,536 MiB
= 33.131,536 MiB
≈ 32,36 GiB
```

### 9.3. Comparação entre diferentes perfis de worker

Considerando um dispositivo gráfico por VM e ausência dos recursos adicionais:

| Perfil | vCPUs | Memória guest | Overhead estimado | Total estimado |
|---|---:|---:|---:|---:|
| Pequeno | 4 | 16 GiB | 299 MiB | 16,29 GiB |
| Médio | 8 | 32 GiB | 364 MiB | 32,36 GiB |
| Grande | 16 | 64 GiB | 493 MiB | 64,48 GiB |
| Extra grande | 32 | 128 GiB | 752 MiB | 128,73 GiB |

Esses perfis são exemplos de dimensionamento para comparação. Não representam tamanhos mínimos ou recomendados oficialmente para NodePools HCP.

### 9.4. Impacto em múltiplos Hosted Clusters

Se utilizarmos o perfil médio de 8 vCPUs e 32 GiB:

| Quantidade de VMs | Memória guest | Overhead aproximado | Total estimado |
|---|---:|---:|---:|
| 10 | 320 GiB | 3,55 GiB | 323,55 GiB |
| 30 | 960 GiB | 10,65 GiB | 970,65 GiB |
| 50 | 1.600 GiB | 17,75 GiB | 1.617,75 GiB |
| 100 | 3.200 GiB | 35,50 GiB | 3.235,50 GiB |

O overhead por VM pode parecer pequeno, mas precisa ser incorporado ao planejamento de uma plataforma com grande quantidade de workers virtuais.

---

## 10. Overhead da própria plataforma de virtualização

Além do overhead individual das máquinas virtuais, o OpenShift Virtualization possui componentes que consomem recursos do Management Cluster.

A documentação 4.22 apresenta as seguintes estimativas adicionais.

### 10.1. Overhead de memória do cluster

| Componente | Overhead estimado |
|---|---:|
| Por node de infraestrutura | 150 MiB |
| Por worker físico | 360 MiB |
| Recursos adicionais distribuídos entre os nodes de infraestrutura | 2.179 MiB no total |

Para nosso laboratório:

```text
3 nodes de infraestrutura × 150 MiB =   450 MiB
6 workers físicos × 360 MiB         = 2.160 MiB
Recursos adicionais                 = 2.179 MiB
------------------------------------------------
Total                               = 4.789 MiB
```

Aproximadamente:

```text
4,68 GiB
```

Esse valor representa a estimativa adicional de memória da plataforma de virtualização, antes do overhead individual das VMs.

### 10.2. Overhead de CPU do cluster

| Componente | Capacidade adicional estimada |
|---|---:|
| Nodes de infraestrutura | 4 cores distribuídos entre eles |
| Cada worker que executa VMs | 2 cores adicionais |
| VMs com CPU dedicada | Impacto de CPU na proporção 1:1 |

Para seis workers físicos:

```text
6 × 2 cores = 12 cores
```

Somando a referência para infraestrutura:

```text
12 + 4 = 16 cores
```

Essa capacidade é adicional aos requisitos convencionais do OpenShift e aos recursos necessários para executar os workloads virtuais.

### 10.3. Outros consumidores de recursos

Em nossa arquitetura, também precisamos contabilizar:

- Componentes do Management Cluster.
- Logging e monitoramento.
- Ingress Controllers.
- Storage distribuído, quando utilizado.
- HyperShift Operator.
- Multicluster Engine.
- Control planes dos Hosted Clusters.
- Componentes de rede.
- Pods temporários de importação e clonagem.
- Capacidade necessária para manutenção.

> **Cuidado com dupla contabilização:** durante o dimensionamento teórico, utilize as estimativas documentadas. Durante uma análise de um ambiente já instalado, considere que parte desse overhead já pode estar refletida nos requests dos Pods existentes.

---

## 11. Overcommit de memória

O OpenShift Virtualization 4.22 também possui mecanismos para aumentar a densidade das VMs por meio de overcommit de memória.

A documentação apresenta o parâmetro:

```text
memoryOvercommitPercentage
```

E o componente:

```text
wasp-agent
```

O `wasp-agent` permite atribuir recursos de swap a workloads de máquinas virtuais nos workers físicos.

### 11.1. Arquitetura conceitual

```mermaid
flowchart TB
    subgraph HOST["Servidor físico"]
        V1["VM 01"]
        V2["VM 02"]
        V3["VM 03"]

        RAM["Memória RAM"]
        SWAP["Recursos de swap"]

        WASP["wasp-agent"]

        V1 --> RAM
        V2 --> RAM
        V3 --> RAM

        WASP --> SWAP

        V1 -.-> SWAP
        V2 -.-> SWAP
    end
```

### 11.2. Restrições documentadas

A documentação estabelece algumas condições importantes:

- O `wasp-agent` pode ser implantado automaticamente quando `memoryOvercommitPercentage` é configurado acima de 100 durante a criação inicial do recurso HyperConverged.
- Recursos de swap podem ser atribuídos somente aos Pods de VMs com QoS `Burstable`.
- Pods de VMs com QoS `Guaranteed` não podem utilizar esse mecanismo de swap.
- Pods convencionais que não pertencem a VMs também não podem utilizar esses recursos de swap pelo mecanismo descrito.
- A utilização explícita de `spec.domain.resources.requests.memory` na configuração de domínio da VM desabilita a configuração de overcommit de memória.
- O campo `domain.memory.guest` deve ser utilizado no modelo documentado de overcommit.

Também existem requisitos específicos de preparação do servidor físico, incluindo MachineConfig e configuração de swap.

### 11.3. CPU overcommit versus memory overcommit

| Característica | CPU | Memória |
|---|---|---|
| Mecanismo principal | Compartilhamento de tempo de processamento | Redução da reserva física e utilização de recursos adicionais de memória |
| Parâmetro documentado | `vmiCPUAllocationRatio` | `memoryOvercommitPercentage` |
| Recurso adicional específico | Política de alocação | wasp-agent e swap no modelo documentado |
| Impacto potencial | Contenção e aumento de latência | Pressão de memória e operações adicionais de I/O |
| Compatibilidade com Guaranteed | Avaliar garantia solicitada | Swap não permitido pelo mecanismo descrito |

### 11.4. Recomendação para nossa arquitetura

Para o primeiro ambiente de produção HCP, recomendo:

- Não habilitar inicialmente overcommit de memória.
- Planejar a memória dos workers considerando a memória guest completa e o overhead.
- Reservar capacidade para migrações.
- Avaliar CPU overcommit separadamente conforme o perfil das aplicações.
- Introduzir ajustes de densidade somente após obter métricas representativas.

Essa é uma recomendação conservadora de projeto, motivada pelo fato de que cada VM hospeda um node Kubernetes que, por sua vez, administra diversos workloads.

Uma pressão de memória no servidor físico pode afetar vários Hosted Clusters simultaneamente.

---

## 12. Inspecionando os recursos efetivamente solicitados pelo virt-launcher

Os cálculos teóricos são úteis para planejamento, mas a validação operacional deve considerar os recursos efetivamente configurados nos Pods.

### 12.1. Identificando a VM

```bash
oc get vmi -A -o wide
```

Exemplo ilustrativo:

```text
NAMESPACE   NAME          PHASE     NODENAME
virt-lab    vm-rhel-9     Running   worker-2
```

Localize o `virt-launcher`.

```bash
oc get pods -n virt-lab \
  -l kubevirt.io=virt-launcher \
  -o wide
```

### 12.2. Consultando requests e limits

```bash
oc get pod <virt-launcher> \
  -n virt-lab \
  -o json | jq '
    .spec.containers[]
    | {
        name: .name,
        requests: .resources.requests,
        limits: .resources.limits
      }
  '
```

Exemplo ilustrativo simplificado:

```json
{
  "name": "compute",
  "requests": {
    "cpu": "2",
    "memory": "33132Mi"
  },
  "limits": null
}
```

Esse resultado é apenas uma simulação compatível com o exemplo de cálculo anterior e uma proporção hipotética de CPU de 4:1.

O Pod real pode possuir outros recursos, containers auxiliares e configurações adicionais.

### 12.3. Consultando a classe de QoS

```bash
oc get pod <virt-launcher> \
  -n virt-lab \
  -o jsonpath='{.status.qosClass}{"\n"}'
```

Exemplo:

```text
Burstable
```

Ou:

```text
Guaranteed
```

### 12.4. Comparando configuração da VM e execução da VMI

```bash
oc get vm vm-rhel-9 \
  -n virt-lab \
  -o json | jq '{
    cpu: .spec.template.spec.domain.cpu,
    memory: .spec.template.spec.domain.memory,
    resources: .spec.template.spec.domain.resources,
    instancetype: .spec.instancetype
  }'
```

Depois consulte a configuração efetiva da instância.

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o json | jq '{
    cpu: .spec.domain.cpu,
    memory: .spec.domain.memory,
    resources: .spec.domain.resources
  }'
```

Essa comparação é especialmente útil quando a VM utiliza InstanceTypes ou recebe configurações padrão durante sua criação.

### 12.5. Comparando solicitação e consumo

```bash
oc adm top pods -n virt-lab
```

```bash
oc adm top nodes
```

Para consultar os recursos solicitados no servidor:

```bash
oc describe node worker-2
```

Procure pela seção:

```text
Allocated resources:
```

Devemos distinguir três perspectivas.

| Informação | Utilidade |
|---|---|
| Requests | Capacidade considerada para scheduling |
| Limits | Restrições de utilização configuradas |
| Consumo observado | Utilização atual reportada pelas métricas |

Um servidor pode apresentar utilização instantânea baixa e, mesmo assim, não possuir capacidade de requests suficiente para receber uma nova VM.

---

## 13. NodeSelector — Selecionando os servidores de virtualização

Na Aula 02, configuramos um grupo de servidores destinado à execução dos workloads de virtualização.

Utilizamos a label:

```text
workload-profile=virtualization
```

Vamos recuperar essa informação.

```bash
oc get nodes \
  -l workload-profile=virtualization \
  -L topology.kubernetes.io/zone
```

Resultado esperado:

```text
NAME       STATUS   ROLES    ZONE
worker-0   Ready    worker   rack-a
worker-1   Ready    worker   rack-a
worker-2   Ready    worker   rack-b
worker-3   Ready    worker   rack-b
worker-4   Ready    worker   rack-c
worker-5   Ready    worker   rack-c
```

### 13.1. NodeSelector em uma VM convencional

```yaml
spec:
  template:
    spec:
      nodeSelector:
        workload-profile: virtualization
```

A VM somente poderá executar em nodes que possuam a label correspondente, desde que as demais condições de scheduling também sejam atendidas.

### 13.2. NodeSelector para workers HCP

O HyperShift disponibiliza um parâmetro específico para selecionar os servidores físicos utilizados pelas VMs de um NodePool.

```bash
--vm-node-selector
```

Exemplo:

```bash
hcp create cluster kubevirt \
  --name hc-prod-01 \
  --node-pool-replicas 3 \
  --pull-secret /caminho/pull-secret.json \
  --memory 32Gi \
  --cores 8 \
  --vm-node-selector workload-profile=virtualization
```

Também podemos selecionar mais de uma característica.

```bash
--vm-node-selector workload-profile=virtualization,virt-network=enabled
```

Nesse exemplo, a VM precisa corresponder simultaneamente às duas labels.

| Label | Finalidade |
|---|---|
| `workload-profile=virtualization` | Servidor autorizado a executar workloads de virtualização |
| `virt-network=enabled` | Servidor previamente preparado para redes adicionais |

A segunda label foi criada por nós na Aula 07 como convenção de administração.

Ela não substitui a validação efetiva das bridges e VLANs.

### 13.3. Separação de grupos de servidores

Imagine uma infraestrutura com servidores específicos para produção e desenvolvimento.

```mermaid
flowchart TB
    NP1["NodePool hc-prod-01"]
    NP2["NodePool hc-dev-01"]

    subgraph PROD["environment=production"]
        W1["worker-0"]
        W2["worker-2"]
        W3["worker-4"]
    end

    subgraph DEV["environment=development"]
        W4["worker-1"]
        W5["worker-3"]
        W6["worker-5"]
    end

    NP1 --> W1
    NP1 --> W2
    NP1 --> W3

    NP2 --> W4
    NP2 --> W5
    NP2 --> W6
```

Esse modelo pode ser implementado por meio de labels específicas de infraestrutura.

Entretanto, ele reduz o conjunto de destinos possíveis para scheduling e Live Migration.

Quanto mais restritiva for a seleção, maior deverá ser o cuidado com a capacidade de contingência de cada grupo.

---

## 14. Node Affinity — Afinidade com servidores físicos

O Node Affinity permite estabelecer critérios mais flexíveis do que o nodeSelector.

A documentação de virtualização apresenta dois tipos principais de regras.

| Regra | Comportamento |
|---|---|
| `requiredDuringSchedulingIgnoredDuringExecution` | Restrição obrigatória durante o scheduling |
| `preferredDuringSchedulingIgnoredDuringExecution` | Preferência que pode ser ignorada se necessário |

### 14.1. Exemplo de afinidade obrigatória

Considere uma VM que somente pode executar em servidores dos racks A e B.

```yaml
spec:
  template:
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: topology.kubernetes.io/zone
                    operator: In
                    values:
                      - rack-a
                      - rack-b
```

A configuração permite:

```text
worker-0
worker-1
worker-2
worker-3
```

E exclui:

```text
worker-4
worker-5
```

Se nenhum servidor elegível possuir capacidade, a VM permanecerá sem agendamento.

### 14.2. Exemplo de afinidade preferencial

```yaml
spec:
  template:
    spec:
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              preference:
                matchExpressions:
                  - key: topology.kubernetes.io/zone
                    operator: In
                    values:
                      - rack-a
```

Nesse cenário, o scheduler deve favorecer o rack-a sempre que possível.

Caso nenhum servidor desse rack possa executar a máquina virtual, outros servidores elegíveis poderão ser utilizados.

### 14.3. Quando utilizar cada tipo?

| Requisito | Estratégia |
|---|---|
| VM exige determinada configuração física | Obrigatória |
| VM necessita de hardware específico | Obrigatória |
| Preferência por um rack com melhor conectividade | Preferencial |
| Desejo de evitar concentração sem impedir recuperação | Preferencial |
| Restrição contratual de localização | Obrigatória, após validar o projeto |

Uma regra obrigatória deve representar uma condição que realmente impede a execução segura ou suportada da VM em outros servidores.

---

## 15. Pod Affinity e Pod Anti-Affinity

O Node Affinity considera as características dos servidores.

Pod Affinity e Pod Anti-Affinity consideram também a localização de outros Pods.

Como as máquinas virtuais são executadas através de Pods `virt-launcher`, podemos utilizar essas relações para influenciar a distribuição das VMs.

### 15.1. Pod Affinity

Permite favorecer ou exigir que uma VM seja executada próxima a determinados Pods.

O significado de proximidade depende da `topologyKey`.

| TopologyKey | Domínio considerado |
|---|---|
| `kubernetes.io/hostname` | Mesmo servidor físico |
| `topology.kubernetes.io/zone` | Mesma zona ou rack, conforme o mapeamento adotado |

### 15.2. Pod Anti-Affinity

Permite evitar que determinados workloads sejam concentrados no mesmo domínio.

Considere três VMs convencionais pertencentes ao grupo:

```yaml
labels:
  vm-group: aplicacao-critica
```

Podemos configurar uma preferência para evitar que sejam colocadas no mesmo servidor.

```yaml
spec:
  template:
    metadata:
      labels:
        vm-group: aplicacao-critica

    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    vm-group: aplicacao-critica

                topologyKey: kubernetes.io/hostname
```

O exemplo representa VMs convencionais do mesmo namespace.

A intenção é produzir uma distribuição semelhante à seguinte.

```mermaid
flowchart TB
    subgraph N1["Servidor físico worker-0"]
        VM1["VM 01"]
    end

    subgraph N2["Servidor físico worker-2"]
        VM2["VM 02"]
    end

    subgraph N3["Servidor físico worker-4"]
        VM3["VM 03"]
    end

    GROUP["vm-group=aplicacao-critica"]

    GROUP --> VM1
    GROUP --> VM2
    GROUP --> VM3
```

### 15.3. Anti-afinidade obrigatória versus preferencial

Imagine três VMs com uma regra obrigatória que proíba duas delas de compartilhar o mesmo servidor.

Se existirem apenas dois servidores elegíveis, a terceira VM não poderá ser agendada.

| Situação | Anti-afinidade obrigatória | Anti-afinidade preferencial |
|---|---|---|
| Três VMs e três servidores disponíveis | Distribuição possível | Distribuição favorecida |
| Três VMs e dois servidores disponíveis | Uma VM pode permanecer Pending | Compartilhamento pode ser permitido |
| Manutenção de um servidor | Pode impedir a realocação | Maior flexibilidade |
| Isolamento físico estrito | Mais apropriada | Não garante |

Para uma plataforma HCP, precisamos equilibrar a distribuição física e a capacidade de recuperação após falhas.

> **Importante para o HyperShift:** os exemplos de afinidade apresentados nesta seção utilizam o recurso VirtualMachine convencional. Para workers gerenciados pelo HyperShift, utilize os mecanismos suportados pelo NodePool. Evite editar diretamente as VMs geradas pelos controllers.

---

## 16. TopologySpreadConstraints — Distribuição entre servidores e racks

Enquanto a anti-afinidade permite estabelecer relações de proximidade ou separação, as TopologySpreadConstraints permitem controlar o equilíbrio da distribuição de workloads entre diferentes domínios.

Esse mecanismo é particularmente interessante para nosso cenário.

### 16.1. Distribuição inadequada

Considere um Hosted Cluster com seis workers virtuais.

| Servidor | Rack | Workers virtuais |
|---|---|---:|
| worker-0 | rack-a | 4 |
| worker-1 | rack-a | 1 |
| worker-2 | rack-b | 1 |
| worker-3 | rack-b | 0 |
| worker-4 | rack-c | 0 |
| worker-5 | rack-c | 0 |

Distribuição por rack:

```text
rack-a   █████  5
rack-b   █      1
rack-c          0
```

Uma falha do rack-a poderia interromper cinco dos seis workers virtuais.

### 16.2. Distribuição desejada

| Servidor | Rack | Workers virtuais |
|---|---|---:|
| worker-0 | rack-a | 1 |
| worker-1 | rack-a | 1 |
| worker-2 | rack-b | 1 |
| worker-3 | rack-b | 1 |
| worker-4 | rack-c | 1 |
| worker-5 | rack-c | 1 |

```text
rack-a   ██  2
rack-b   ██  2
rack-c   ██  2
```

Uma falha de servidor afetaria inicialmente um worker virtual.

Uma falha de rack afetaria inicialmente dois workers virtuais.

### 16.3. Principais parâmetros

Exemplo didático de uma restrição de distribuição no nível de um Pod Kubernetes:

```yaml
spec:
  topologySpreadConstraints:
    - maxSkew: 1

      topologyKey: topology.kubernetes.io/zone

      whenUnsatisfiable: DoNotSchedule

      labelSelector:
        matchLabels:
          workload-group: hc-prod-01
```

| Campo | Responsabilidade |
|---|---|
| `maxSkew` | Limita o desequilíbrio permitido entre domínios para a regra obrigatória |
| `topologyKey` | Identifica a label que representa o domínio |
| `whenUnsatisfiable` | Define o comportamento quando a restrição não puder ser atendida |
| `labelSelector` | Identifica o conjunto de workloads considerado no cálculo |

O valor de `maxSkew` deve ser maior que zero.

### 16.4. Entendendo o maxSkew

Considerando três domínios elegíveis e `maxSkew: 1`:

| Rack A | Rack B | Rack C | Diferença | Distribuição equilibrada |
|---:|---:|---:|---:|---|
| 1 | 1 | 1 | 0 | Sim |
| 2 | 1 | 1 | 1 | Sim |
| 2 | 2 | 1 | 1 | Sim |
| 3 | 1 | 1 | 2 | Não |
| 4 | 2 | 0 | 4 | Não |

Essa tabela ilustra o equilíbrio desejado entre domínios disponíveis. A avaliação real também depende dos critérios de elegibilidade e dos demais parâmetros da restrição.

### 16.5. DoNotSchedule versus ScheduleAnyway

| Opção | Comportamento |
|---|---|
| `DoNotSchedule` | Impede o novo agendamento quando a restrição obrigatória não pode ser satisfeita |
| `ScheduleAnyway` | Favorece uma distribuição mais equilibrada, permitindo o agendamento mesmo quando o objetivo ideal não pode ser atendido |

A escolha interfere diretamente na capacidade de recuperação diante de uma falha física.

---

## 17. Distribuição dos workers KubeVirt de Hosted Clusters

O OpenShift Container Platform 4.22 possui uma documentação específica para distribuição das VMs de NodePools por meio de topology spread constraints.

Segundo essa documentação:

- As VMs KubeVirt de um NodePool são agendadas em servidores que possuam capacidade disponível.
- Existe uma configuração de distribuição para favorecer múltiplos servidores.
- Ainda assim, podem ocorrer situações em que várias VMs de um NodePool estejam concentradas no mesmo servidor.
- O descheduler pode ser utilizado para manter continuamente o objetivo de distribuição.

Essa última característica é particularmente importante.

### 17.1. Scheduling inicial versus redistribuição contínua

Imagine que temos a seguinte distribuição.

```text
worker-0   VM1  VM2  VM3
worker-1   VM4
worker-2   VM5
worker-3   VM6
worker-4
worker-5
```

Essa situação pode aparecer, por exemplo, após uma sequência de manutenções, migrações ou alterações de disponibilidade dos servidores.

Quando novos recursos ficam disponíveis, precisamos de um mecanismo que avalie a distribuição dos workloads já existentes.

Esse é um dos papéis do **Kube Descheduler Operator**.

```mermaid
flowchart LR
    CURRENT["Distribuição atual"]
    DES["Descheduler"]
    RULES["Avaliação das políticas"]
    MOVE["Eviction / Migração"]
    NEW["Nova distribuição"]

    CURRENT --> DES
    DES --> RULES
    RULES --> MOVE
    MOVE --> NEW
```

### 17.2. Perfis documentados para HCP

A documentação de HCP sobre OpenShift Virtualization 4.22 apresenta dois perfis combinados.

| Perfil | Finalidade |
|---|---|
| `SoftTopologyAndDuplicates` | Atuar sobre restrições flexíveis de distribuição e duplicação |
| `KubeVirtRelieveAndMigrate` | Balancear utilização de recursos e utilizar estratégias apropriadas aos workloads KubeVirt |

Exemplo baseado na configuração oficial:

```yaml
apiVersion: operator.openshift.io/v1
kind: KubeDescheduler

metadata:
  name: cluster
  namespace: openshift-kube-descheduler-operator

spec:
  mode: Automatic

  managementState: Managed

  deschedulingIntervalSeconds: 30

  profiles:
    - SoftTopologyAndDuplicates
    - KubeVirtRelieveAndMigrate

  profileCustomizations:
    devDeviationThresholds: AsymmetricLow
    devActualUtilizationProfile: PrometheusCPUCombined
```

O parâmetro:

```yaml
deschedulingIntervalSeconds: 30
```

estabelece o intervalo entre os ciclos de execução do descheduler no exemplo documentado.

A documentação de virtualização informa que o descheduler não está disponível por padrão. É necessário instalar o Kube Descheduler Operator.

Também informa que, após a instalação, as VMs migráveis podem ser elegíveis para eviction.

> **Cuidado em produção:** não aplique automaticamente essa configuração em uma infraestrutura compartilhada. O modo `Automatic` pode resultar em movimentações de VMs e precisa ser avaliado juntamente com as condições de Live Migration, capacidade disponível e impacto sobre outros workloads.

### 17.3. Limitação importante sobre distribuição por rack

A documentação HCP consultada confirma o mecanismo de distribuição de VMs entre nodes e apresenta o uso do descheduler para manter as restrições.

Entretanto, o procedimento específico não fornece um exemplo de configuração arbitrária de `topologySpreadConstraints` no recurso NodePool utilizando `topology.kubernetes.io/zone` para distribuir diretamente os workers entre racks.

Portanto, não devemos presumir que a distribuição padrão do NodePool garante automaticamente equilíbrio entre racks.

Precisamos validar as restrições efetivamente geradas nos Pods e utilizar os mecanismos suportados de localização dos NodePools para implementar nosso projeto de disponibilidade.

---

## 18. Estratégia recomendada — NodePools distribuídos por rack

Como o HyperShift disponibiliza o parâmetro `--vm-node-selector`, podemos utilizar grupos de servidores identificados por labels para estabelecer uma distribuição física planejada.

Considere nosso ambiente com três racks.

| Rack | Servidores |
|---|---|
| rack-a | worker-0, worker-1 |
| rack-b | worker-2, worker-3 |
| rack-c | worker-4, worker-5 |

Uma estratégia possível consiste em utilizar três NodePools para um Hosted Cluster.

| NodePool | Servidores elegíveis | Réplicas |
|---|---|---:|
| `prod-rack-a` | rack-a | 2 |
| `prod-rack-b` | rack-b | 2 |
| `prod-rack-c` | rack-c | 2 |

```mermaid
flowchart TB
    HC["Hosted Cluster hc-prod-01<br/>6 workers"]

    NP1["NodePool prod-rack-a<br/>2 replicas"]
    NP2["NodePool prod-rack-b<br/>2 replicas"]
    NP3["NodePool prod-rack-c<br/>2 replicas"]

    HC --> NP1
    HC --> NP2
    HC --> NP3

    subgraph A["Rack A"]
        W0["worker-0"]
        W1["worker-1"]
    end

    subgraph B["Rack B"]
        W2["worker-2"]
        W3["worker-3"]
    end

    subgraph C["Rack C"]
        W4["worker-4"]
        W5["worker-5"]
    end

    NP1 --> W0
    NP1 --> W1

    NP2 --> W2
    NP2 --> W3

    NP3 --> W4
    NP3 --> W5
```

A representação mostra os servidores elegíveis de cada grupo. A existência de dois servidores por rack não garante que os dois workers virtuais serão automaticamente separados entre eles.

### 18.1. Seletores planejados

Para o primeiro grupo:

```bash
--vm-node-selector workload-profile=virtualization,topology.kubernetes.io/zone=rack-a
```

Para o segundo:

```bash
--vm-node-selector workload-profile=virtualization,topology.kubernetes.io/zone=rack-b
```

Para o terceiro:

```bash
--vm-node-selector workload-profile=virtualization,topology.kubernetes.io/zone=rack-c
```

Esses trechos demonstram o princípio de seleção documentado para as VMs KubeVirt.

A criação efetiva de múltiplos NodePools e seus manifests será abordada na Fase 4.

### 18.2. Vantagens

- Distribuição explícita da capacidade entre racks.
- Facilidade para identificar o impacto de uma falha física.
- Possibilidade de administrar a quantidade de workers por domínio.
- Maior previsibilidade da localização das VMs.

### 18.3. Desvantagens

- Maior quantidade de NodePools para administrar.
- Redução do conjunto de destinos de cada VM.
- Necessidade de capacidade de contingência dentro de cada rack.
- Menor flexibilidade para recuperação entre racks.
- Maior complexidade durante expansão e manutenção.

### 18.4. O problema das restrições excessivas

Considere que o rack-a fique completamente indisponível.

```mermaid
flowchart TB
    NP1["NodePool prod-rack-a"]

    A["Rack A<br/>Indisponível"]
    B["Rack B<br/>Capacidade disponível"]
    C["Rack C<br/>Capacidade disponível"]

    NP1 -->|"Único domínio permitido"| A

    NP1 -.->|"Restrição de scheduling"| B
    NP1 -.->|"Restrição de scheduling"| C

    style A fill:#fee2e2,stroke:#dc2626,color:#000
```

Mesmo existindo capacidade livre nos racks B e C, os workers sujeitos ao seletor obrigatório do rack-a não poderão ser agendados fora dele enquanto essa configuração permanecer vigente.

Esse é o principal compromisso de uma estratégia de distribuição baseada em seletores rígidos.

### 18.5. Comparação de alternativas

| Estratégia | Distribuição física | Flexibilidade de recuperação | Complexidade |
|---|---|---|---|
| NodePool único sem restrição adicional de rack | Depende do scheduling efetivo | Alta | Baixa |
| NodePool único com grupo de servidores e descheduler | Favorece distribuição entre nodes | Alta | Média |
| NodePools separados por rack | Explícita por domínio | Menor | Maior |

Para nosso primeiro laboratório, recomendo começar com um único NodePool utilizando os seis servidores de virtualização e observar a distribuição real.

Posteriormente, podemos comparar esse modelo com NodePools separados por rack e avaliar qual atende melhor aos requisitos de disponibilidade.

---

## 19. Dimensionamento prático do Management Cluster

Vamos consolidar os conceitos anteriores em um exercício de planejamento.

### 19.1. Capacidade física

Considere seis servidores idênticos.

| Recurso | Por servidor | Total |
|---|---:|---:|
| Cores físicos | 48 | 288 |
| CPUs lógicas | 96 | 576 |
| Memória física | 512 GiB | 3.072 GiB |

Para simplificar o exercício, adotaremos uma capacidade de planejamento por servidor já descontando reservas para o sistema operacional, OpenShift, virtualização e outros consumidores.

| Recurso | Capacidade disponível para VMs por servidor |
|---|---:|
| Orçamento de CPU para planejamento | 40 CPUs |
| Memória | 460 GiB |

Esses valores são premissas conservadoras do exercício. Não representam uma fórmula oficial de reserva da Red Hat.

### 19.2. Perfil dos workers virtuais

Cada worker terá:

| Recurso | Valor |
|---|---:|
| vCPU | 8 |
| Memória guest | 32 GiB |
| Overhead estimado | 364 MiB |
| Memória total estimada | 32,36 GiB |
| Root disk | 120 GiB |

### 19.3. Capacidade considerando somente CPU

#### Cenário A — Proporção 1:1

```text
40 CPUs disponíveis ÷ 8 CPUs solicitadas
= 5 VMs por servidor
```

#### Cenário B — Proporção 2:1

```text
8 vCPUs ÷ 2 = 4 CPUs solicitadas por VM

40 CPUs disponíveis ÷ 4
= 10 VMs por servidor
```

#### Cenário C — Proporção 4:1

```text
8 vCPUs ÷ 4 = 2 CPUs solicitadas por VM

40 CPUs disponíveis ÷ 2
= 20 VMs por servidor
```

### 19.4. Capacidade considerando memória

Sem overcommit de memória:

```text
460 GiB ÷ 32,36 GiB
≈ 14,21
```

Podemos acomodar teoricamente 14 VMs por servidor considerando exclusivamente esse orçamento de memória.

### 19.5. Combinando os limitadores

| CPU Ratio | Limite por CPU | Limite por memória | Capacidade teórica por servidor |
|---|---:|---:|---:|
| 1:1 | 5 | 14 | 5 |
| 2:1 | 10 | 14 | 10 |
| 4:1 | 20 | 14 | 14 |
| 10:1 | 50 | 14 | 14 |

Observe o resultado.

A partir de determinado nível de compartilhamento de CPU, aumentar a proporção deixa de aumentar a quantidade de VMs que o servidor consegue acomodar.

A memória passa a ser o recurso limitante.

### 19.6. Capacidade teórica dos seis servidores

| CPU Ratio | VMs por servidor | VMs nos seis servidores |
|---|---:|---:|
| 1:1 | 5 | 30 |
| 2:1 | 10 | 60 |
| 4:1 | 14 | 84 |
| 10:1 | 14 | 84 |

Esses números representam limites matemáticos simplificados do exercício.

Ainda não consideramos:

- Capacidade de contingência.
- Distribuição real dos requests.
- Fragmentação de recursos entre servidores.
- Capacidade de IOPS e throughput.
- Restrições de dispositivos.
- Memória temporária durante migração.
- Necessidades adicionais de processamento.
- Desempenho mínimo exigido pelas aplicações.

**A capacidade de scheduling calculada não representa automaticamente a capacidade segura de produção.**

---

## 20. Planejamento N+1 e perda de rack

Uma infraestrutura destinada a Hospedar Control Planes precisa continuar operacional durante manutenção e determinados cenários de falha.

Vamos utilizar o cenário hipotético de CPU 2:1, que permite acomodar matematicamente dez VMs por servidor.

### 20.1. Capacidade sem contingência

```text
6 servidores × 10 VMs = 60 VMs
```

Se utilizarmos completamente essa capacidade, não teremos espaço planejado para retirar um servidor de operação.

### 20.2. Capacidade N+1

```text
5 servidores × 10 VMs = 50 VMs
```

Mantendo no máximo 50 VMs na infraestrutura, existirão recursos agregados equivalentes à capacidade de um servidor.

### 20.3. Capacidade para perda de um rack

Cada rack possui dois servidores.

```text
4 servidores × 10 VMs = 40 VMs
```

Para que os quatro servidores remanescentes consigam acomodar a carga total, o ambiente precisaria operar com até 40 VMs nesse modelo simplificado.

| Cenário | Servidores disponíveis | Capacidade teórica |
|---|---:|---:|
| Operação completa | 6 | 60 VMs |
| Um servidor indisponível | 5 | 50 VMs |
| Um rack indisponível | 4 | 40 VMs |

```text
Capacidade total        ██████████████████████████████ 60
Capacidade N+1          █████████████████████████      50
Perda de um rack        ████████████████████           40
```

Essa conta assume que todas as VMs podem ser realocadas nos servidores remanescentes e que as demais dependências continuam disponíveis.

Seletores rígidos, incompatibilidade de CPU, redes indisponíveis ou problemas de armazenamento podem impedir a recuperação mesmo quando existe capacidade agregada suficiente.

---

## 21. Reserva de memória para Live Migration

A documentação oficial apresenta uma orientação específica para estimar a memória adicional necessária durante operações de drain.

A fórmula aproximada é:

\[
MemóriaReserva =
NodesEmDrainSimultâneo
\times
MaiorSomaDeRequestsDeMemóriaDeVMsPorNode
\]

### 21.1. Exemplo

Considere a seguinte utilização.

| Servidor | Requests de memória das VMs |
|---|---:|
| worker-0 | 310 GiB |
| worker-1 | 290 GiB |
| worker-2 | 330 GiB |
| worker-3 | 300 GiB |
| worker-4 | 280 GiB |
| worker-5 | 320 GiB |

O maior valor é:

```text
330 GiB
```

Para realizar o drain de um servidor por vez:

```text
1 × 330 GiB = 330 GiB de reserva aproximada
```

Para dois servidores simultaneamente:

```text
2 × 330 GiB = 660 GiB de reserva aproximada
```

A documentação também informa que o número padrão de migrações simultâneas no cluster é cinco.

Isso não significa que cinco servidores físicos completos possam ser drenados simultaneamente com segurança.

São controles diferentes.

### 21.2. Capacidade agregada versus capacidade utilizável

Imagine que uma VM necessite de 64 GiB de memória.

| Servidor | Memória disponível |
|---|---:|
| worker-0 | 20 GiB |
| worker-1 | 20 GiB |
| worker-2 | 20 GiB |
| worker-3 | 20 GiB |
| worker-4 | 20 GiB |
| worker-5 | 20 GiB |
| **Total** | **120 GiB** |

Apesar de existirem 120 GiB disponíveis no conjunto, nenhum servidor possui capacidade individual para receber a VM de 64 GiB.

Esse é um exemplo de fragmentação de capacidade.

Durante o planejamento da Live Migration, precisamos verificar simultaneamente:

- Capacidade agregada.
- Capacidade individual de cada destino.
- Compatibilidade de CPU.
- Storage compartilhado.
- Redes necessárias.
- Restrições de scheduling.

---

## 22. Laboratório prático — Analisando a distribuição dos workers

Quando nossos Hosted Clusters estiverem provisionados, poderemos utilizar os seguintes comandos para avaliar sua distribuição física.

### 22.1. Inventário de servidores e racks

```bash
oc get nodes \
  -L topology.kubernetes.io/zone \
  -L workload-profile
```

### 22.2. Inventário de VMs

```bash
oc get vmi -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,VM:.metadata.name,NODE:.status.nodeName,PHASE:.status.phase'
```

### 22.3. Quantidade de VMIs por servidor

```bash
oc get vmi -A -o json | jq -r '
  [
    .items[]
    | select(.status.nodeName != null)
  ]
  | group_by(.status.nodeName)[]
  | [
      .[0].status.nodeName,
      length
    ]
  | @tsv
'
```

Exemplo ilustrativo:

```text
worker-0    7
worker-1    6
worker-2    7
worker-3    7
worker-4    6
worker-5    7
```

### 22.4. Relacionando VM, servidor e rack

O exemplo abaixo consulta os nodes e as VMIs do Management Cluster e relaciona os dois conjuntos de informações.

```bash
jq -r -n \
  --slurpfile nodes <(oc get nodes -o json) \
  --slurpfile vmis <(oc get vmi -A -o json) '
    (
      $nodes[0].items
      | map({
          key: .metadata.name,
          value: (
            .metadata.labels["topology.kubernetes.io/zone"]
            // "sem-zona"
          )
        })
      | from_entries
    ) as $zones

    | $vmis[0].items[]

    | select(.status.nodeName != null)

    | [
        .metadata.namespace,
        .metadata.name,
        .status.nodeName,
        $zones[.status.nodeName]
      ]

    | @tsv
  '
```

Esse comando utiliza `jq` e substituição de processos, disponível em shells como Bash e Zsh.

Exemplo de saída:

```text
hc-prod-01   worker-vm-01   worker-0   rack-a
hc-prod-01   worker-vm-02   worker-2   rack-b
hc-prod-01   worker-vm-03   worker-4   rack-c
hc-prod-02   worker-vm-01   worker-1   rack-a
hc-prod-02   worker-vm-02   worker-3   rack-b
hc-prod-02   worker-vm-03   worker-5   rack-c
```

Os nomes são ilustrativos e não representam uma convenção obrigatória de namespaces criada pelo HyperShift.

Esse inventário será particularmente útil antes de realizar procedimentos de manutenção física.

### 22.5. Inspecionando as regras de scheduling efetivamente aplicadas

Localize um Pod virt-launcher e consulte:

```bash
oc get pod <virt-launcher> \
  -n <namespace> \
  -o json | jq '{
    node: .spec.nodeName,
    nodeSelector: .spec.nodeSelector,
    affinity: .spec.affinity,
    tolerations: .spec.tolerations,
    topologySpreadConstraints: .spec.topologySpreadConstraints
  }'
```

Esse é um dos comandos mais úteis para validar o resultado real do provisionamento de workers HCP.

Ele permite verificar quais requisitos chegaram efetivamente ao Pod que será avaliado pelo scheduler.

---

## 23. Troubleshooting de scheduling

### 23.1. Cenário 1 — VM não encontra servidor com memória suficiente

```bash
oc get vmi -A
```

```bash
oc get pods -n <namespace>
```

Examine o Pod pendente:

```bash
oc describe pod <virt-launcher> \
  -n <namespace>
```

Exemplo ilustrativo:

```text
Warning  FailedScheduling

0/6 nodes are available:
4 Insufficient memory,
2 node(s) didn't match Pod's node affinity/selector.
```

Mesmo existindo seis servidores, apenas quatro atendem aos critérios de localização e nenhum deles possui a memória necessária.

Investigue:

```bash
oc describe node worker-0
```

```bash
oc adm top nodes
```

Compare os requests das VMs existentes com a capacidade allocatable.

### 23.2. Cenário 2 — CPU disponível, mas worker Guaranteed não inicia

Uma VM configurada com recursos garantidos pode exigir uma quantidade de CPU superior à capacidade disponível para scheduling.

Verifique:

```bash
oc get pod <virt-launcher> \
  -n <namespace> \
  -o json | jq '{
    qos: .status.qosClass,
    containers: [
      .spec.containers[]
      | {
          name: .name,
          resources: .resources
        }
    ]
  }'
```

Quando houver requisitos de CPU dedicada, verifique adicionalmente:

```bash
oc get nodes -L cpumanager
```

Investigue:

- Quantidade de CPU solicitada.
- Limits configurados.
- Capacidade allocatable.
- Configuração de CPU Manager.
- Restrições adicionais da VMI.
- Disponibilidade de servidores compatíveis.

### 23.3. Cenário 3 — VMs concentradas em um único servidor

Consulte:

```bash
oc get vmi -A -o wide
```

Depois examine as restrições dos respectivos Pods:

```bash
oc get pod <virt-launcher> \
  -n <namespace> \
  -o json | jq '.spec.topologySpreadConstraints'
```

Verifique também:

```bash
oc get nodes -L topology.kubernetes.io/zone
```

Quando o descheduler estiver instalado:

```bash
oc get kubedescheduler cluster \
  -n openshift-kube-descheduler-operator \
  -o yaml
```

Investigue:

- Quais restrições são obrigatórias e quais são preferenciais.
- Se todos os servidores possuem as labels esperadas.
- Se os nodes alternativos possuem capacidade suficiente.
- Se as VMs são migráveis.
- Se o descheduler está configurado para os perfis apropriados.

### 23.4. Cenário 4 — VM não encontra destino durante a manutenção

Considere que o Management Cluster possui memória agregada suficiente, mas uma VM não consegue migrar.

A investigação deve considerar a interseção dos requisitos.

```mermaid
flowchart TD
    START["VM precisa de novo destino"]

    CPU{"CPU compatível e disponível?"}
    MEM{"Memória suficiente no mesmo node?"}
    LABEL{"Seletores e afinidade atendidos?"}
    NET{"Redes adicionais disponíveis?"}
    STORAGE{"Storage compartilhado acessível?"}

    OK["Destino potencialmente elegível"]
    FAIL["Servidor inelegível"]

    START --> CPU

    CPU -->|Sim| MEM
    CPU -->|Não| FAIL

    MEM -->|Sim| LABEL
    MEM -->|Não| FAIL

    LABEL -->|Sim| NET
    LABEL -->|Não| FAIL

    NET -->|Sim| STORAGE
    NET -->|Não| FAIL

    STORAGE -->|Sim| OK
    STORAGE -->|Não| FAIL
```

Essa análise conecta praticamente todos os assuntos estudados na Fase 3 até agora.

---

## 24. Recomendações para nossa arquitetura de produção

Considerando a infraestrutura com seis servidores físicos distribuídos em três racks e múltiplos Hosted Clusters, adotaria inicialmente as seguintes diretrizes.

| Decisão | Recomendação inicial |
|---|---|
| CPU compartilhada | Utilizar quando compatível com os requisitos dos workloads |
| CPU garantida | Avaliar para clusters e aplicações sensíveis à contenção |
| CPU dedicada | Reservar para necessidades comprovadas de isolamento e desempenho |
| CPU overcommit | Medir o comportamento existente antes de ajustar |
| Memory overcommit | Não habilitar inicialmente |
| Overhead das VMs | Incorporar ao dimensionamento |
| Servidores elegíveis | Selecionar explicitamente por labels |
| Distribuição física | Verificar por servidor e rack |
| Capacidade de manutenção | Planejar pelo menos a indisponibilidade de um servidor |
| Perda de rack | Dimensionar conforme o requisito de continuidade do serviço |
| Descheduler | Homologar antes de habilitar movimentações automáticas |
| NUMA e Huge Pages | Aprofundar sob demanda |

Não existe uma proporção universal de overcommit adequada para todos os ambientes.

A escolha deve considerar:

- Utilização média e de pico.
- Simultaneidade dos picos entre Hosted Clusters.
- Sensibilidade à latência.
- Criticidade das aplicações.
- Tempo de recuperação esperado.
- Capacidade disponível durante manutenções.
- Comportamento observado após a perda de servidores.

Os comandos, saídas e cálculos de laboratório apresentados nesta aula são ilustrativos e não foram executados em um ambiente real. As fórmulas oficiais foram utilizadas como referência para construir os exemplos de planejamento.

---

## 25. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

- [ ] Por que existem dois níveis de scheduling na arquitetura HCP?
- [ ] Qual é a diferença entre core físico, CPU lógica e vCPU?
- [ ] Qual é a diferença entre vCPUs da VM e CPU request do virt-launcher?
- [ ] Como calcular o CPU request utilizando `vmiCPUAllocationRatio`?
- [ ] Qual é a diferença entre CPU compartilhada, garantida e dedicada?
- [ ] Qual é o papel do CPU Manager?
- [ ] Como calcular o overhead de memória de uma VM?
- [ ] Quanto de memória adicional deve ser considerado para a plataforma de virtualização?
- [ ] Quais são os riscos de utilizar overcommit de memória nos workers HCP?
- [ ] Como limitar os servidores elegíveis de um NodePool?
- [ ] Qual é a diferença entre afinidade obrigatória e preferencial?
- [ ] Como a anti-afinidade pode influenciar a disponibilidade?
- [ ] Qual é a finalidade de TopologySpreadConstraints?
- [ ] Qual é a responsabilidade do descheduler?
- [ ] Como distribuir workers entre racks utilizando grupos de servidores?
- [ ] Por que capacidade agregada suficiente não garante scheduling?
- [ ] Como estimar a reserva de memória necessária para Live Migration?
- [ ] Como identificar quantos Hosted Clusters serão afetados pela indisponibilidade de um servidor?

Com esses conhecimentos, estamos preparados para estudar a movimentação das VMs durante as operações de manutenção do Management Cluster.

---

## 26. Próxima aula

Na **Aula 09 — Live Migration, eviction e manutenção dos servidores físicos**, reuniremos os conhecimentos de storage, networking, scheduling e capacidade computacional desenvolvidos nas aulas anteriores.

Estudaremos:

- Funcionamento interno da Live Migration.
- VirtualMachineInstanceMigration.
- Migração da memória e do estado de execução.
- EvictionStrategy.
- Comportamento durante `cordon` e `drain`.
- Manutenção planejada dos servidores físicos.
- Limites de migrações simultâneas.
- Migração dos workers KubeVirt dos Hosted Clusters.
- Diferenças entre manutenção planejada e falha abrupta.
- Troubleshooting de migrações.
- Impactos sobre aplicações durante upgrades do Management Cluster.

**Pergunta sugerida para continuidade:**

> Vamos continuar a Fase 3, Aula 09. Explique em profundidade a Live Migration, VirtualMachineInstanceMigration, EvictionStrategy, cordon, drain e manutenção dos servidores físicos no OpenShift Virtualization 4.22. Inclua o comportamento dos workers KubeVirt de HCP, requisitos de CPU, memória, storage e rede, diferenças entre manutenção planejada e falha abrupta e procedimentos de troubleshooting. Utilize exclusivamente o MCP da Red Hat.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Virtualization 4.22

1. [Physical resource overhead requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cluster_resource_requirements)  
   Fórmulas oficiais de overhead de memória por VM, consumo adicional dos componentes da plataforma, CPU e dispositivos especiais.

2. [Overcommit CPUs to raise VM density](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_setting_cpu_allocation_ratio)  
   Configuração do `vmiCPUAllocationRatio`, fórmula de cálculo dos requests de CPU e compartilhamento de recursos.

3. [Enable dedicated resources and huge pages](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/optimize-virt_enable_dedicated_resources_and_huge_pages)  
   CPU dedicada, requisitos de CPU Manager, exclusividade de processamento e Huge Pages.

4. [Optimize VM workload density](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/optimize-virt_optimize_vm_workload_density)  
   Overcommit de memória, classes de QoS, wasp-agent e mecanismos de aumento de densidade de VMs.

5. [Use wasp-agent to increase VM workload density](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/optimize-virt_using_wasp_agent_to_configure_higher_vm_workload_density)  
   Requisitos de preparação dos workers, configuração de swap e utilização do wasp-agent.

6. [VM node placement with node affinity](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_example_vm_node_placement_node_affinity)  
   Configuração de afinidade obrigatória e preferencial para máquinas virtuais.

7. [VM node placement with pod affinity and pod anti-affinity](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_example_vm_node_placement_pod_affinity)  
   Regras de proximidade e separação entre VMs e outros Pods.

8. [Live migration requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/migrate-conditional_virt_live_migration_requirements_2)  
   Compatibilidade de CPU, capacidade de memória, requisitos de rede e cálculo da reserva necessária durante operações de drain.

### Red Hat OpenShift Container Platform 4.22

9. [Example configurations for pod topology spread constraints](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-nodes_scheduler_pod_topology_spread_constraints_examples)  
   Distribuição entre domínios de topologia, maxSkew e critérios de scheduling.

10. [Requesting guaranteed CPU resources](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_virt_guaranteed_cpus_2)  
    Solicitação de recursos garantidos de CPU para workers KubeVirt utilizando `--qos-class Guaranteed`.

11. [Scheduling KubeVirt VMs on a set of nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-hcp_virt_sched_vms_deploying_hosted_control_planes_on_openshift_virtualization)  
    Seleção de servidores físicos para VMs dos NodePools utilizando `--vm-node-selector`.

12. [Spreading node pool VMs by using topologySpreadConstraint](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_topology_spread_constraint)  
    Distribuição de workers KubeVirt, manutenção contínua das restrições de topologia e configuração dos perfis do Kube Descheduler Operator.

---

<a name="aula-09"></a>

## Aula 09 — Live Migration, eviction e manutenção dos servidores físicos

[↑ Voltar ao índice](#indice)

**Fase 3 — OpenShift Virtualization**  
**Versões de referência — OpenShift Virtualization 4.22 e OpenShift Container Platform 4.22**

---

## 1. Objetivo da aula

Nas aulas anteriores, estudamos os requisitos de armazenamento, networking, CPU, memória e scheduling das máquinas virtuais.

Agora vamos reunir esses conhecimentos em uma das operações mais importantes para a sustentação da nossa arquitetura.

**Como realizar a manutenção de um servidor físico que hospeda workers virtuais de múltiplos Hosted Clusters sem comprometer a disponibilidade das aplicações?**

Esse cenário será recorrente durante:

- Atualizações do Management Cluster.
- Atualizações do OpenShift Virtualization.
- Atualizações de firmware e BIOS.
- Substituição de componentes físicos.
- Manutenção de interfaces de rede.
- Expansão de memória RAM.
- Redistribuição de workloads.
- Manutenção preventiva dos servidores.

Ao final desta aula, você deverá compreender:

- Como funciona internamente uma Live Migration.
- A finalidade do recurso `VirtualMachineInstanceMigration`.
- As estratégias de eviction das máquinas virtuais.
- O comportamento de `cordon`, `drain` e `uncordon`.
- A utilização do Node Maintenance Operator.
- O tratamento específico das VMs que representam workers de Hosted Clusters.
- A diferença entre manutenção planejada e falha abrupta.
- Como diagnosticar migrações bloqueadas ou malsucedidas.

Esta é uma das aulas mais importantes da Fase 3 para a administração de ambientes de produção.

---

## 2. Comparação com o VMware vSphere

Como você já possui experiência com VMware, podemos iniciar estabelecendo algumas correspondências operacionais.

| VMware vSphere | OpenShift Virtualization |
|---|---|
| vMotion | Live Migration |
| Maintenance Mode | NodeMaintenance ou cordon e drain |
| Escolha do destino da VM | Scheduling realizado pelo Kubernetes e KubeVirt |
| Shared Datastore | Armazenamento compartilhado compatível com RWX |
| Compatibilidade de CPU | Compatibilidade do modelo de CPU da VM entre nodes |
| DRS | Scheduler e mecanismos de redistribuição, como o descheduler |
| HA após falha de host | Recuperação das VMs e workloads pelos respectivos mecanismos de gerenciamento |
| Storage vMotion | Migração de armazenamento, operação distinta da Live Migration convencional |

Essas correspondências são conceituais. As garantias e os mecanismos de execução precisam ser avaliados individualmente em cada plataforma.

No VMware, você pode colocar um host ESXi em manutenção e transferir suas VMs para outros servidores disponíveis.

No OpenShift Virtualization, precisamos considerar também que o servidor físico é um node Kubernetes.

Isso significa que a manutenção poderá envolver simultaneamente:

- Pods convencionais.
- Pods dos Operators.
- Componentes de infraestrutura.
- Pods `virt-launcher`.
- Máquinas virtuais.
- Workers de diferentes Hosted Clusters.
- Aplicações executadas dentro dessas VMs.

---

## 3. Cenário de referência do laboratório

Vamos utilizar a mesma infraestrutura das aulas anteriores.

### 3.1. Servidores físicos

| Node | Rack | CPU física | Memória |
|---|---|---:|---:|
| worker-0 | rack-a | 48 cores | 512 GiB |
| worker-1 | rack-a | 48 cores | 512 GiB |
| worker-2 | rack-b | 48 cores | 512 GiB |
| worker-3 | rack-b | 48 cores | 512 GiB |
| worker-4 | rack-c | 48 cores | 512 GiB |
| worker-5 | rack-c | 48 cores | 512 GiB |

As capacidades são as premissas didáticas utilizadas na Aula 08.

### 3.2. Hosted Clusters

| Hosted Cluster | Workers virtuais |
|---|---:|
| hc-prod-01 | 6 |
| hc-prod-02 | 6 |
| hc-hml-01 | 3 |
| hc-dev-01 | 3 |
| **Total** | **18** |

Imagine que precisamos atualizar o firmware do servidor físico `worker-0`.

Nesse servidor estão executando três máquinas virtuais pertencentes a Hosted Clusters diferentes.

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        subgraph W0["worker-0 — Manutenção necessária"]
            VM1["VM worker<br/>hc-prod-01"]
            VM2["VM worker<br/>hc-prod-02"]
            VM3["VM worker<br/>hc-dev-01"]
        end

        W1["worker-1"]
        W2["worker-2"]
        W3["worker-3"]
        W4["worker-4"]
        W5["worker-5"]

    end

    VM1 --> HC1["Hosted Cluster Produção 01"]
    VM2 --> HC2["Hosted Cluster Produção 02"]
    VM3 --> HC3["Hosted Cluster Desenvolvimento 01"]

    style W0 fill:#fee2e2,stroke:#dc2626,color:#000
```

Um desligamento direto desse servidor poderia interromper simultaneamente três workers virtuais.

A Live Migration permite transferir a execução dessas máquinas para outros servidores antes da manutenção.

---

## 4. O que é Live Migration?

A Live Migration permite mover uma máquina virtual em execução de um node físico para outro dentro do mesmo cluster.

O objetivo é preservar o estado de execução do sistema operacional e dos processos existentes durante essa movimentação.

A documentação do OpenShift Virtualization indica a utilização desse mecanismo principalmente para manutenção dos nodes e atualizações do cluster.

### 4.1. Antes da migração

```mermaid
flowchart TB
    subgraph SRC["worker-0 — Origem"]

        subgraph POD["virt-launcher origem"]
            VM["Worker virtual RHCOS"]
            MEM["Memória em utilização"]
            CPU["Estado das vCPUs"]

            VM --- MEM
            VM --- CPU
        end
    end

    subgraph DST["worker-2 — Destino"]
        FREE["Recursos disponíveis"]
    end

    PVC["PVC compartilhado<br/>RWX + Block"]

    POD --- PVC
```

### 4.2. Durante a migração

```mermaid
flowchart TB
    subgraph SRC["worker-0 — Origem"]
        POD1["virt-launcher origem"]
        VM1["VM em execução"]
        VM1 --- POD1
    end

    subgraph DST["worker-2 — Destino"]
        POD2["virt-launcher destino"]
        VM2["Ambiente de destino"]
        VM2 --- POD2
    end

    POD1 -->|"Transferência da memória<br/>e estado de execução"| POD2

    PVC["PVC compartilhado<br/>RWX + Block"]

    POD1 --- PVC
    POD2 --- PVC

    style POD1 fill:#fef3c7,stroke:#d97706,color:#000
    style POD2 fill:#dcfce7,stroke:#16a34a,color:#000
```

### 4.3. Após a migração

```mermaid
flowchart TB
    subgraph SRC["worker-0 — Origem"]
        FREE["Servidor liberado<br/>para manutenção"]
    end

    subgraph DST["worker-2 — Destino"]
        POD["virt-launcher destino"]
        VM["Worker virtual RHCOS"]
        MEM["Estado de memória preservado"]

        VM --- POD
        VM --- MEM
    end

    PVC["PVC compartilhado<br/>RWX + Block"]

    POD --- PVC

    style SRC fill:#dcfce7,stroke:#16a34a,color:#000
```

Na arquitetura convencional com armazenamento compartilhado, os discos persistentes permanecem disponíveis no backend.

O processo de migração transfere principalmente o estado de execução da máquina virtual entre os servidores.

A documentação também informa que o tráfego de Live Migration é protegido por TLS por padrão.

---

## 5. Funcionamento interno da Live Migration

### 5.1. Componentes envolvidos

| Componente | Responsabilidade durante a migração |
|---|---|
| VirtualMachineInstance | Representa a instância que está sendo movimentada |
| VirtualMachineInstanceMigration | Representa a solicitação de migração |
| virt-controller | Coordena a reconciliação dos recursos de virtualização |
| kube-scheduler | Seleciona um servidor de destino elegível |
| virt-handler de origem | Participa da coordenação local da VM de origem |
| virt-handler de destino | Participa da preparação do ambiente de destino |
| virt-launcher de origem | Hospeda a execução original da VM |
| virt-launcher de destino | Hospeda o ambiente que receberá a execução |
| QEMU e libvirt | Executam os mecanismos de virtualização e transferência de estado |
| CSI e storage | Disponibilizam os volumes necessários |
| Infraestrutura de rede | Transporta os dados de migração |

### 5.2. Diagrama de sequência

O diagrama apresenta o fluxo funcional simplificado da operação, abstraindo chamadas internas e reconciliações intermediárias.

```mermaid
sequenceDiagram
    participant ADM as Administrador ou eviction
    participant API as OpenShift API
    participant CTRL as Controllers KubeVirt
    participant SCH as kube-scheduler
    participant SRC as Node origem
    participant DST as Node destino
    participant STG as Storage compartilhado

    ADM->>API: Solicita migração
    API->>CTRL: VirtualMachineInstanceMigration

    CTRL->>CTRL: Avalia possibilidade de migração
    CTRL->>API: Prepara Pod de destino

    SCH->>DST: Seleciona node elegível

    DST->>STG: Disponibiliza volumes da VM
    DST->>DST: Prepara ambiente de virtualização

    SRC->>DST: Transfere memória e estado da VM

    SRC->>DST: Conclui transferência da execução

    DST->>API: Atualiza estado da VMI
    CTRL->>API: Registra resultado da migração

    SRC->>SRC: Libera recursos de origem
```

Durante a migração, podem existir temporariamente dois Pods `virt-launcher` associados à operação.

Um representa o ambiente de origem e o outro representa o ambiente de destino.

Isso explica parte da necessidade de capacidade adicional no Management Cluster.

### 5.3. O que permanece e o que muda?

| Elemento | Comportamento esperado em uma Live Migration bem-sucedida |
|---|---|
| VirtualMachine | Preservada |
| VirtualMachineInstance | Mantém a continuidade da instância |
| Sistema operacional convidado | Continua executando |
| Processos dentro da VM | Estado preservado |
| Memória da VM | Transferida |
| Servidor físico | Alterado |
| Pod virt-launcher | Substituído pelo ambiente de destino |
| PVCs compartilhados | Permanecem associados à VM |
| Endereço do Pod | Pode mudar |
| Conectividade de rede | Depende da arquitetura utilizada |
| Worker do Hosted Cluster | Espera-se continuidade operacional em condições normais |

> **Atenção:** a documentação de networking do OpenShift Virtualization 4.22 informa que o tráfego pelas interfaces conectadas à rede padrão de Pods sofre interrupção durante a Live Migration. Não devemos assumir perda zero de pacotes ou continuidade garantida de todas as sessões TCP.

---

## 6. Pre-copy e Post-copy

Para compreender por que determinadas migrações demoram mais ou não conseguem terminar, precisamos conhecer dois mecanismos de transferência de memória.

### 6.1. Pre-copy

Durante o processo de pre-copy, a memória da VM é transferida enquanto o sistema operacional continua executando na origem.

Entretanto, a VM continua realizando operações de escrita em memória.

As páginas de memória modificadas durante esse processo precisam ser transferidas novamente.

Essas páginas são conhecidas como **dirty pages**.

```mermaid
flowchart LR
    subgraph SRC["Origem"]
        RAM1["Memória da VM"]
        WRITE["Aplicações modificando memória"]
        WRITE --> RAM1
    end

    subgraph DST["Destino"]
        RAM2["Memória recebida"]
    end

    RAM1 -->|"Primeira transferência"| RAM2
    RAM1 -->|"Páginas modificadas"| RAM2
    RAM1 -->|"Novas alterações"| RAM2
```

Em condições favoráveis, a quantidade de memória restante diminui progressivamente até que seja possível concluir a transferência da execução.

### 6.2. O problema da convergência

Considere uma VM executando uma aplicação com grande quantidade de alterações em memória, como um banco de dados sob carga intensa.

Se a memória continuar sendo modificada em uma taxa muito elevada, a migração poderá ter dificuldade para convergir.

A documentação utiliza justamente esse cenário para explicar as configurações de migração de workloads pesados.

| Cenário ilustrativo | Tendência |
|---|---|
| Poucas alterações de memória e rede rápida | Migração mais simples |
| Muitas alterações e rede rápida | Maior tempo de transferência |
| Muitas alterações e rede congestionada | Risco de não convergência |
| Ausência de progresso na cópia | Possibilidade de cancelamento por timeout |

Isso significa que duas máquinas virtuais com exatamente 64 GiB de memória podem apresentar tempos de migração significativamente diferentes.

### 6.3. Post-copy

O OpenShift Virtualization permite habilitar o modo post-copy para auxiliar a conclusão de migrações quando a fase de pre-copy não consegue convergir.

Nesse modelo, a execução passa para o destino enquanto ainda existem dados de memória a serem transferidos da origem.

```mermaid
flowchart LR
    SRC["Servidor de origem<br/>Memória restante"]

    DST["Servidor de destino<br/>VM em execução"]

    SRC -->|"Páginas ainda necessárias"| DST
    DST -.->|"Solicitação de memória"| SRC
```

O parâmetro utilizado é:

```yaml
spec:
  liveMigrationConfig:
    allowPostCopy: true
```

Por padrão, `allowPostCopy` está desabilitado.

### 6.4. Riscos do post-copy

A documentação apresenta uma advertência importante.

O post-copy pode afetar o desempenho durante a transferência e não deve ser utilizado para dados críticos ou em redes instáveis.

Durante parte da operação, a conclusão da migração ainda depende da comunicação com o servidor de origem.

Para nossa arquitetura inicial de produção, recomendo manter o post-copy desabilitado e investigar primeiro:

- Saturação da rede de migração.
- Quantidade de migrações simultâneas.
- Taxa de alterações de memória.
- Capacidade dos servidores.
- Timeouts configurados.

---

## 7. Pré-requisitos para Live Migration

Os requisitos desta seção foram introduzidos nas aulas anteriores. Agora podemos consolidá-los em uma única matriz operacional.

| Requisito | Motivo |
|---|---|
| Storage compartilhado RWX | Disponibilizar os discos para origem e destino |
| Capacidade de CPU | Executar a VM no servidor de destino |
| CPU compatível | Preservar a capacidade de execução do guest |
| Memória disponível | Acomodar a VM durante a transferência |
| Banda de rede suficiente | Transferir memória e estado |
| Redes adicionais disponíveis | Preservar a conectividade da VM |
| Scheduling compatível | Permitir a seleção do destino |
| Dispositivos migráveis | Evitar dependências físicas incompatíveis |
| Servidor de origem operacional | Permitir a transferência do estado existente |

### 7.1. Storage

Uma VM com os seguintes discos não atende aos requisitos documentados de migração compartilhada.

| Disco | AccessMode |
|---|---|
| Root disk | RWX |
| Dados 01 | RWX |
| Dados 02 | RWO |

O terceiro disco é suficiente para impedir a operação.

Nos Hosted Clusters, devemos incluir nessa análise os volumes disponibilizados por intermédio do KubeVirt CSI.

### 7.2. CPU

Quando uma VM utiliza o modelo de CPU do host, o servidor de destino precisa suportar o modelo utilizado pela VM.

Essa condição merece atenção em ambientes com diferentes gerações de processadores.

| Servidor | Geração de CPU |
|---|---|
| worker-0 | Geração A |
| worker-1 | Geração A |
| worker-2 | Geração A |
| worker-3 | Geração B |
| worker-4 | Geração B |
| worker-5 | Geração B |

A existência de capacidade disponível em um servidor mais antigo não garante que ele possa receber uma VM originada em um servidor mais novo.

Essa compatibilidade precisa ser homologada antes de considerar todos os servidores parte do mesmo conjunto de destinos.

### 7.3. Memória

A documentação apresenta a fórmula aproximada estudada na Aula 08.

\[
MemóriaReserva =
NodesEmDrainSimultâneo
\times
MaiorTotalDeRequestsDeMemóriaDeVMsPorNode
\]

Se o servidor mais ocupado possui 350 GiB de requests de memória de VMs e pretendemos realizar manutenção de um node por vez:

```text
1 × 350 GiB = 350 GiB de reserva aproximada
```

Para dois nodes simultaneamente:

```text
2 × 350 GiB = 700 GiB de reserva aproximada
```

Além da capacidade agregada, precisamos confirmar que existem destinos individuais compatíveis com o tamanho das VMs.

### 7.4. Dispositivos físicos

A documentação apresenta dispositivos passthrough, como GPUs, entre os exemplos de configurações que podem impedir Live Migration.

Isso precisa ser considerado antes de criar NodePools destinados a workloads com acesso direto a hardware.

Workers com esses requisitos podem necessitar de uma estratégia de manutenção diferente.

---

## 8. Rede dedicada para Live Migration

A documentação do OpenShift Virtualization recomenda fortemente a utilização de uma rede Multus dedicada para Live Migration.

O principal benefício é reduzir o impacto da transferência de memória sobre as redes utilizadas pelos workloads.

### 8.1. Migração utilizando infraestrutura compartilhada

```mermaid
flowchart LR
    N1["worker-0"]
    N2["worker-2"]

    NET["Rede compartilhada"]

    N1 -->|"Tráfego das aplicações"| NET
    N1 -->|"Migração de 64 GiB"| NET
    N1 -->|"Tráfego de infraestrutura"| NET

    NET --> N2

    style NET fill:#fef3c7,stroke:#d97706,color:#000
```

Nesse cenário, diversas categorias de tráfego disputam a capacidade da mesma infraestrutura.

### 8.2. Migração utilizando uma rede dedicada

```mermaid
flowchart TB
    subgraph NODE1["worker-0"]
        A["Rede principal"]
        B["Rede de migração"]
    end

    subgraph NODE2["worker-2"]
        C["Rede principal"]
        D["Rede de migração"]
    end

    A <-->|"Workloads e infraestrutura"| C
    B <-->|"Transferência da memória da VM"| D

    style B fill:#dcfce7,stroke:#16a34a,color:#000
    style D fill:#dcfce7,stroke:#16a34a,color:#000
```

### 8.3. Aplicação à arquitetura da Aula 07

Na aula anterior, utilizamos:

| Interface | Finalidade |
|---|---|
| bond0 | Gerenciamento e infraestrutura principal |
| bond1 | Redes adicionais de virtualização |
| br1 | Disponibilização de redes de camada 2 |

Em um projeto de produção, poderíamos avaliar uma rede adicional específica para Live Migration.

| VLAN | Finalidade |
|---|---|
| 10 | Management Cluster |
| 120 | Rede corporativa das VMs |
| 130 | Rede adicional de serviços |
| 140 | Live Migration |

A VLAN 140 é uma proposta de planejamento para nosso laboratório.

É importante diferenciar separação lógica de separação física.

Criar uma VLAN exclusiva sobre o mesmo bond utilizado por outras redes separa os domínios de tráfego, mas não cria automaticamente capacidade física adicional.

Se o objetivo for evitar competição de banda, será necessário avaliar também as interfaces físicas, uplinks e switches utilizados.

A rede de migração é uma configuração da infraestrutura de virtualização. Não precisamos adicionar uma interface de migração ao sistema operacional de cada worker RHCOS.

---

## 9. VirtualMachineInstanceMigration — VMIM

O recurso utilizado para representar uma solicitação de Live Migration é o `VirtualMachineInstanceMigration`.

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachineInstanceMigration
```

Sua abreviação é:

```text
vmim
```

### 9.1. Relação com VM e VMI

```mermaid
flowchart TB
    VM["VirtualMachine"]
    VMI["VirtualMachineInstance"]

    VMIM["VirtualMachineInstanceMigration"]

    SRC["virt-launcher origem"]
    DST["virt-launcher destino"]

    VM --> VMI

    VMIM -->|"Solicita migração"| VMI

    VMI --> SRC
    VMI --> DST

    SRC -->|"Transferência de estado"| DST

    style VMIM fill:#dbeafe,stroke:#2563eb,color:#000
```

O VMIM representa uma solicitação específica de migração de uma instância existente.

Ele permite acompanhar a operação e identificar seu resultado.

### 9.2. Permissões necessárias

A documentação informa que, a partir do OpenShift Virtualization 4.19, as operações de Live Migration são restritas aos usuários que receberam explicitamente a função:

```text
kubevirt.io:migrate
```

Administradores do cluster também podem executar essas operações.

Para verificar sua autorização no namespace de laboratório:

```bash
oc auth can-i create virtualmachineinstancemigrations.kubevirt.io \
  -n virt-lab
```

Resultado esperado para um usuário autorizado:

```text
yes
```

---

## 10. Laboratório prático — Executando uma Live Migration manual

Antes de realizar a manutenção de um servidor que hospeda workers HCP, recomendo testar esse procedimento com uma VM convencional de laboratório.

Utilizaremos uma VM chamada `vm-rhel-9`, preparada com um disco persistente compartilhado RWX.

A VM criada originalmente com ContainerDisk na Aula 03 não deve ser utilizada como comprovação de homologação do storage persistente. Para este exercício, considere o provisionamento estudado nas Aulas 04 e 05.

### 10.1. Identificar a localização atual

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o wide
```

Exemplo:

```text
NAME        PHASE     NODENAME   READY
vm-rhel-9   Running   worker-0   True
```

### 10.2. Verificar a condição LiveMigratable

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o json | jq '
    .status.conditions[]
    | select(.type == "LiveMigratable")
  '
```

Resultado saudável ilustrativo:

```json
{
  "type": "LiveMigratable",
  "status": "True"
}
```

Se a condição estiver como `False`, examine os campos `reason` e `message` antes de iniciar a operação.

A condição positiva também não garante que exista naquele momento um servidor de destino com capacidade suficiente.

### 10.3. Acompanhar os Pods

Em outro terminal:

```bash
oc get pods -n virt-lab \
  -l kubevirt.io=virt-launcher \
  -o wide -w
```

### 10.4. Criar o recurso de migração

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachineInstanceMigration

metadata:
  name: migrate-vm-rhel-9
  namespace: virt-lab

spec:
  vmiName: vm-rhel-9
```

O campo:

```yaml
vmiName: vm-rhel-9
```

identifica a instância que deverá ser migrada.

Crie o recurso:

```bash
oc create -f migrate-vm-rhel-9.yaml
```

A criação do VMIM inicia a solicitação de migração.

### 10.5. Acompanhar a execução

```bash
oc get vmim -n virt-lab -w
```

Para consultar os detalhes:

```bash
oc describe vmim migrate-vm-rhel-9 \
  -n virt-lab
```

Também podemos acompanhar a instância:

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab -w
```

### 10.6. Consultar o resultado

A documentação orienta examinar o status da VMI.

```bash
oc describe vmi vm-rhel-9 -n virt-lab
```

Ou:

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab \
  -o json | jq '.status.migrationState'
```

Exemplo ilustrativo:

```json
{
  "sourceNode": "worker-0",
  "targetNode": "worker-2",
  "completed": true,
  "failed": false,
  "startTimestamp": "2026-12-01T10:00:00Z",
  "endTimestamp": "2026-12-01T10:00:45Z"
}
```

Confirme a nova localização:

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab -o wide
```

Resultado esperado:

```text
NAME        PHASE     NODENAME   READY
vm-rhel-9   Running   worker-2   True
```

### 10.7. Validar a continuidade da execução

Antes e depois da migração, dentro do sistema operacional convidado, consulte:

```bash
uptime
```

```bash
cat /proc/sys/kernel/random/boot_id
```

O objetivo é verificar se houve reinicialização do sistema operacional.

Também recomendo acompanhar durante a operação:

- Conectividade com o gateway.
- Disponibilidade de uma aplicação HTTP.
- Sessões existentes.
- Operações de leitura e escrita em disco.

A homologação deve verificar a experiência real dos serviços consumidores, incluindo eventuais interrupções transitórias.

### 10.8. Cancelando uma migração

A documentação permite cancelar uma Live Migration em andamento removendo o objeto VMIM correspondente.

```bash
oc delete vmim migrate-vm-rhel-9 \
  -n virt-lab
```

Depois, confirme o estado da instância:

```bash
oc get vmi vm-rhel-9 \
  -n virt-lab -o wide
```

```bash
oc describe vmi vm-rhel-9 -n virt-lab
```

O cancelamento deve ser utilizado de maneira controlada, após identificar por que a migração precisa ser interrompida.

---

## 11. Configurações globais de Live Migration

O HyperConverged Operator permite controlar determinados limites e timeouts das migrações.

Consulte a configuração atual:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '.spec.liveMigrationConfig'
```

Os campos não configurados explicitamente podem utilizar valores padrão da plataforma.

### 11.1. Exemplo de configuração documentada

```yaml
spec:
  liveMigrationConfig:
    bandwidthPerMigration: 2048Mi
    completionTimeoutPerGiB: 800
    parallelMigrationsPerCluster: 5
    parallelOutboundMigrationsPerNode: 2
    progressTimeout: 150
    allowPostCopy: false
```

A configuração acima acompanha um exemplo apresentado na documentação oficial. Nem todos os valores representam necessariamente os padrões da plataforma.

### 11.2. Entendendo os parâmetros

| Parâmetro | Finalidade | Padrão confirmado na documentação consultada |
|---|---|---|
| `bandwidthPerMigration` | Limite de banda por migração | 0, sem limite configurado |
| `completionTimeoutPerGiB` | Timeout de conclusão por GiB de memória | Exemplo documentado de 800 segundos |
| `parallelMigrationsPerCluster` | Migrações simultâneas no cluster | 5 |
| `parallelOutboundMigrationsPerNode` | Migrações simultâneas saindo de cada servidor | 2 |
| `progressTimeout` | Tempo tolerado sem progresso na cópia | 150 segundos |
| `allowPostCopy` | Permite utilizar post-copy | false |

### 11.3. Migrações simultâneas

Imagine um servidor com oito VMs que precisam ser migradas.

Com:

```yaml
parallelMigrationsPerCluster: 5
parallelOutboundMigrationsPerNode: 2
```

O servidor de origem poderá realizar até duas migrações de saída simultaneamente, respeitando também o limite global.

```text
Primeiro grupo     VM01  VM02
Segundo grupo      VM03  VM04
Terceiro grupo     VM05  VM06
Quarto grupo       VM07  VM08
```

A sequência é ilustrativa. As próximas operações poderão começar conforme as migrações anteriores forem concluídas e os limites ficarem disponíveis.

### 11.4. Planejamento de banda

Considere uma VM com 32 GiB de memória e uma transferência efetiva de 1 GiB/s.

O limite matemático simplificado para transferir essa quantidade de dados uma única vez seria:

```text
32 GiB ÷ 1 GiB/s = 32 segundos
```

O tempo real poderá ser maior devido a:

- Alterações de memória durante a transferência.
- Utilização concorrente da rede.
- Preparação do destino.
- Processamento dos dados.
- Limitações de CPU.
- Sobrecarga dos protocolos.
- Outras migrações simultâneas.

Esse cálculo não deve ser utilizado como previsão exata da duração de uma manutenção.

### 11.5. Progress timeout versus completion timeout

Considere:

```yaml
progressTimeout: 150
```

Esse parâmetro controla o tempo tolerado sem progresso na cópia de memória.

Já:

```yaml
completionTimeoutPerGiB: 800
```

controla o tempo de conclusão em função do tamanho da memória.

Com o valor de exemplo e uma VM de 6 GiB:

```text
6 × 800 = 4.800 segundos
```

Equivalente a 80 minutos.

Trata-se de um limite de controle da operação, e não do tempo esperado para a migração de uma VM desse tamanho.

No método `BlockMigration`, a documentação informa que os discos transferidos também participam do cálculo.

### 11.6. Configuração para workloads pesados

Para workloads com elevada taxa de alteração de memória, a documentação apresenta uma configuração alternativa que inclui:

```yaml
spec:
  liveMigrationConfig:
    bandwidthPerMigration: 0Mi
    completionTimeoutPerGiB: 150
    parallelMigrationsPerCluster: 5
    parallelOutboundMigrationsPerNode: 1
    progressTimeout: 150
    allowPostCopy: true
```

A redução para uma migração de saída por servidor pode ajudar a diminuir a competição por recursos.

Esse exemplo inclui post-copy e deve ser avaliado com especial cuidado devido às restrições mencionadas anteriormente.

---

## 12. EvictionStrategy — O que acontece quando um servidor precisa ser evacuado

Na Aula 03, estudamos o `runStrategy`.

Agora precisamos introduzir uma segunda configuração que controla o comportamento da VM em operações de manutenção.

```yaml
spec:
  template:
    spec:
      evictionStrategy: LiveMigrate
```

### 12.1. RunStrategy versus EvictionStrategy

| Característica | RunStrategy | EvictionStrategy |
|---|---|---|
| Controla o estado desejado de execução | Sim | Não diretamente |
| Define reinicialização após determinados encerramentos | Sim | Participa do tratamento da interrupção |
| Controla o comportamento durante eviction | Não diretamente | Sim |
| Exemplo | `Always` | `LiveMigrate` |
| Exemplo | `Manual` | `LiveMigrateIfPossible` |

Uma mesma VM pode possuir:

```yaml
spec:
  runStrategy: Always

  template:
    spec:
      evictionStrategy: LiveMigrate
```

Essa configuração representa uma VM que deve permanecer ligada e utilizar Live Migration durante operações de eviction, quando os requisitos forem atendidos.

---

## 13. Estratégias de eviction disponíveis

A documentação de OpenShift Virtualization 4.22 apresenta três estratégias principais para as VMs convencionais.

| Estratégia | Comportamento | Pode interromper a VM? | Pode bloquear upgrade por falta de migrabilidade? |
|---|---|---|---|
| `LiveMigrate` | Solicita Live Migration | Não em condições normais de migração | Sim |
| `LiveMigrateIfPossible` | Tenta migrar e permite interrupção quando a VM não é migrável | Sim | Não por essa condição |
| `None` | Permite encerramento da instância sem migração | Sim | Não por essa condição |

A estratégia padrão documentada é `LiveMigrate`.

Existe também uma configuração específica de coordenação externa utilizada no cenário de Hosted Control Planes, denominada `External`, que estudaremos na seção 16.

### 13.1. LiveMigrate

```yaml
evictionStrategy: LiveMigrate
```

Quando um node precisa ser evacuado, a plataforma tenta transferir a execução da VM para outro servidor.

```mermaid
flowchart TD
    DRAIN["Solicitação de eviction"]
    CHECK{"VM pode ser migrada?"}

    MIG["Live Migration"]
    BLOCK["Eviction bloqueada"]

    DRAIN --> CHECK

    CHECK -->|Sim| MIG
    CHECK -->|Não| BLOCK

    style MIG fill:#dcfce7,stroke:#16a34a,color:#000
    style BLOCK fill:#fee2e2,stroke:#dc2626,color:#000
```

Uma VM não migrável com essa estratégia pode impedir a conclusão de um drain ou bloquear uma atualização da infraestrutura.

Isso pode acontecer, por exemplo, quando a VM possui armazenamento RWO.

### 13.2. LiveMigrateIfPossible

```yaml
evictionStrategy: LiveMigrateIfPossible
```

Nesse caso, a plataforma tenta migrar a VM quando ela possui capacidade de migração.

Quando a VM não é migrável, a estratégia permite encerrar a instância e reiniciá-la em outro servidor conforme o gerenciamento do seu ciclo de vida.

```mermaid
flowchart TD
    DRAIN["Solicitação de eviction"]
    CHECK{"VM é migrável?"}

    MIG["Live Migration"]
    STOP["Encerramento da VMI"]
    RESTART["Nova execução em outro servidor"]

    DRAIN --> CHECK

    CHECK -->|Sim| MIG
    CHECK -->|Não| STOP

    STOP --> RESTART

    style MIG fill:#dcfce7,stroke:#16a34a,color:#000
    style STOP fill:#fef3c7,stroke:#d97706,color:#000
```

Essa estratégia permite a perda de memória, processos e sessões em execução quando a VM precisa ser encerrada.

Ela também não garante que qualquer falha transitória de uma migração já iniciada resulte imediatamente em fallback para reinicialização.

### 13.3. None

```yaml
evictionStrategy: None
```

Permite que a instância seja encerrada sem realizar Live Migration.

É uma opção documentada para VMs que não devem ou não podem ser migradas.

Nesse cenário, devemos considerar:

- Perda do estado da memória.
- Interrupção dos processos.
- Encerramento das sessões.
- Necessidade de boot do sistema operacional.
- Tempo necessário para recuperação das aplicações.

### 13.4. Alterando a estratégia de uma VM convencional

```bash
oc edit vm vm-rhel-9 -n virt-lab
```

Exemplo:

```yaml
spec:
  template:
    spec:
      evictionStrategy: LiveMigrateIfPossible
```

A documentação orienta reiniciar a VM para aplicar essa alteração.

```bash
virtctl restart vm-rhel-9 -n virt-lab
```

> **Importante para HCP:** não utilize essa alteração individual como procedimento padrão para os workers gerenciados pelo HyperShift. Existe um mecanismo específico para coordenar a interrupção dessas VMs com a drenagem dos workloads do Hosted Cluster.

---

## 14. Cordon, drain e uncordon

Vamos agora relacionar as estratégias de eviction às operações administrativas do Management Cluster.

### 14.1. Cordon

```bash
oc adm cordon worker-0
```

Marca o node como não agendável para novos workloads convencionais.

Verifique:

```bash
oc get node worker-0
```

Resultado esperado:

```text
NAME       STATUS                     ROLES
worker-0   Ready,SchedulingDisabled    worker
```

O `cordon` não remove as VMs existentes.

```mermaid
flowchart TB
    SCH["Scheduler"]

    subgraph NODE["worker-0 — SchedulingDisabled"]
        VM1["VM existente 01"]
        VM2["VM existente 02"]
        VM3["VM existente 03"]
    end

    NEW["Nova VM"]

    SCH -.->|"Novo agendamento impedido"| NODE
    SCH --> NEW

    style NODE fill:#fef3c7,stroke:#d97706,color:#000
```

Essa operação impede a entrada de novos workloads durante a preparação da manutenção.

### 14.2. Drain

```bash
oc adm drain worker-0 \
  --ignore-daemonsets
```

O drain solicita a evacuação dos Pods elegíveis do servidor.

Em uma infraestrutura de virtualização, o resultado para as máquinas virtuais dependerá de suas estratégias de eviction e da capacidade de migração.

```mermaid
flowchart TD
    DRAIN["oc adm drain worker-0"]

    POD["Pod convencional"]
    VM["Pod virt-launcher"]
    DS["Pod de DaemonSet"]

    DRAIN --> POD
    DRAIN --> VM
    DRAIN --> DS

    POD --> RECREATE["Eviction e recriação<br/>pelo controller"]

    VM --> EVICT["Avaliação da EvictionStrategy"]

    EVICT --> MIG["Live Migration"]
    EVICT --> STOP["Interrupção controlada"]
    EVICT --> BLOCK["Possível bloqueio"]

    DS --> IGNORE["Permanece no node<br/>com --ignore-daemonsets"]
```

### 14.3. Uncordon

Depois de concluir a manutenção e validar a integridade do servidor:

```bash
oc adm uncordon worker-0
```

Verifique:

```bash
oc get node worker-0
```

Resultado esperado:

```text
NAME       STATUS   ROLES
worker-0   Ready    worker
```

O servidor volta a ser elegível para novos agendamentos.

Isso não significa que as VMs anteriormente migradas retornarão automaticamente ao servidor original.

A redistribuição posterior dependerá das políticas de scheduling, do descheduler e das operações administrativas realizadas.

---

## 15. PodDisruptionBudget — PDB

O PodDisruptionBudget é particularmente importante durante operações de manutenção.

Você já conhece seu funcionamento em clusters OpenShift convencionais. Nosso interesse agora está na existência de dois níveis de proteção.

### 15.1. PDBs no Management Cluster

Protegem os workloads administrados nessa camada, incluindo componentes de infraestrutura e recursos envolvidos na execução das VMs.

```bash
oc get pdb -A
```

### 15.2. PDBs no Hosted Cluster

Protegem os workloads executados pelos workers virtuais.

```bash
oc --kubeconfig=hc-prod-01.kubeconfig get pdb -A
```

### 15.3. Dois níveis de proteção

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        PHYSICAL["Servidor físico"]

        PDB1["PDBs da infraestrutura"]

        VM["Worker KubeVirt"]

        PHYSICAL --> VM
        PDB1 -.-> VM
    end

    subgraph HC["Hosted Cluster"]

        NODE["Node RHCOS"]
        PDB2["PDB das aplicações"]

        APP1["Aplicação A"]
        APP2["Aplicação B"]

        NODE --> APP1
        NODE --> APP2

        PDB2 -.-> APP1
        PDB2 -.-> APP2
    end

    VM --> NODE
```

Se o worker puder ser migrado mantendo sua execução, normalmente não é necessário realizar o drain individual dos Pods das aplicações dentro do Hosted Cluster para aquela movimentação.

Quando o worker precisa ser desligado, a proteção das aplicações passa a depender também da coordenação da drenagem dentro do Hosted Cluster.

### 15.4. Exemplo de bloqueio de drain

Uma operação de drain pode apresentar uma mensagem semelhante a:

```text
Cannot evict pod as it would violate
the pod's disruption budget.
```

Verifique:

```bash
oc get pdb -A
```

```bash
oc describe pdb <nome-do-pdb> -n <namespace>
```

Analise:

- Quantidade de réplicas disponíveis.
- `minAvailable`.
- `maxUnavailable`.
- `disruptionsAllowed`.
- Pods que ainda não estão Ready.

> **Cuidado:** um PDB bloqueando uma manutenção pode estar protegendo a última réplica disponível de um serviço. A ação inicial deve ser recuperar a capacidade ou identificar a causa da indisponibilidade das demais réplicas.

---

## 16. Tratamento específico dos workers KubeVirt de HCP

Esta é uma das particularidades mais importantes da arquitetura.

Quando um worker virtual pertence a um Hosted Cluster, desligar sua VM representa desligar um node Kubernetes que pode estar executando aplicações.

Precisamos coordenar a manutenção entre as duas camadas.

### 16.1. Worker migrável

O OpenShift Container Platform 4.22 informa que a Live Migration dos workers KubeVirt está habilitada por padrão quando os requisitos de armazenamento RWX são atendidos para:

- Root volume das VMs.
- StorageClasses mapeadas para o provedor KubeVirt CSI.

Os demais requisitos gerais de migração continuam aplicáveis.

Fluxo esperado:

```mermaid
sequenceDiagram
    participant ADM as Administrador
    participant MGMT as Management Cluster
    participant KV as OpenShift Virtualization
    participant VM as Worker virtual
    participant HC as Hosted Cluster

    ADM->>MGMT: Drain do servidor físico
    MGMT->>KV: Solicita eviction da VM

    KV->>KV: Avalia migrabilidade
    KV->>VM: Executa Live Migration

    VM-->>HC: Mantém execução do worker
    KV-->>MGMT: Libera servidor de origem
```

O objetivo é preservar o funcionamento do worker virtual durante a manutenção do servidor físico.

### 16.2. Worker não migrável

Agora considere um worker com GPU passthrough ou outro impedimento para Live Migration.

O procedimento exige maior cuidado.

Se a VM for desligada diretamente, os Pods das aplicações poderão ser interrompidos sem que o Hosted Cluster tenha realizado uma evacuação planejada.

A documentação estabelece que, por padrão, os controllers de Hosted Control Planes tentam drenar os workloads dos nodes KubeVirt não migráveis antes de interromper as VMs.

Isso permite que os PDBs existentes no Hosted Cluster participem da proteção das aplicações.

```mermaid
sequenceDiagram
    participant MGMT as Management Cluster
    participant HCP as Controllers HCP
    participant HC as Hosted Cluster API
    participant NODE as Worker virtual
    participant APPS as Aplicações

    MGMT->>HCP: Solicita interrupção coordenada
    HCP->>HC: Solicita drain do worker virtual

    HC->>APPS: Avalia PDBs e evacua workloads
    APPS-->>HC: Workloads realocados

    HC-->>HCP: Drain concluído
    HCP->>NODE: Permite interrupção da VM

    NODE->>NODE: Reinicialização quando aplicável
    NODE-->>HC: Retorna à operação
```

A sequência representa a coordenação lógica esperada.

Se os workloads não puderem ser drenados ou se não houver capacidade para sua realocação, a operação poderá encontrar impedimentos.

---

## 17. EvictionStrategy External para Hosted Control Planes

A documentação específica de HCP apresenta uma configuração para sincronizar a interrupção das VMs não migráveis com a drenagem dos workloads dos Hosted Clusters.

Essa configuração é especialmente relevante quando existem dispositivos incompatíveis com Live Migration ou durante determinadas atualizações do OpenShift Virtualization Operator.

O valor utilizado é:

```yaml
evictionStrategy: External
```

### 17.1. Por que utilizar External?

Considere uma VM que representa um worker virtual de produção.

Ela está executando:

- Uma réplica de banco de dados.
- Pods de aplicações.
- Componentes de infraestrutura do Hosted Cluster.

A camada de virtualização precisa permitir que o gerenciamento externo coordene a retirada desses workloads antes do desligamento da VM.

O procedimento documentado combina:

```yaml
evictionStrategy: External
```

com:

```yaml
workloadUpdateStrategy:
  workloadUpdateMethods:
    - LiveMigrate
    - Evict
```

A intenção é permitir a migração das VMs elegíveis e coordenar a eviction daquelas que não podem migrar.

### 17.2. Consultando a configuração atual

Antes de qualquer alteração:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '{
    evictionStrategy: .spec.evictionStrategy,
    workloadUpdateStrategy: .spec.workloadUpdateStrategy
  }'
```

A documentação também orienta consultar os valores permitidos pela API:

```bash
oc explain \
  --api-version=hco.kubevirt.io/v1beta1 \
  hyperconverged.spec.evictionStrategy
```

A versão `v1beta1` corresponde à API utilizada pelo procedimento oficial específico de HCP consultado.

### 17.3. Configuração documentada

O primeiro patch configura a estratégia de eviction.

```bash
oc patch -n openshift-cnv \
  hyperconvergeds.v1beta1.hco.kubevirt.io \
  kubevirt-hyperconverged \
  --type=merge \
  -p '{
    "spec": {
      "evictionStrategy": "External"
    }
  }'
```

O segundo configura os métodos de atualização dos workloads.

```bash
oc patch -n openshift-cnv \
  hyperconvergeds.v1beta1.hco.kubevirt.io \
  kubevirt-hyperconverged \
  --type=merge \
  -p '{
    "spec": {
      "workloadUpdateStrategy": {
        "workloadUpdateMethods": [
          "LiveMigrate",
          "Evict"
        ]
      }
    }
  }'
```

Validação:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o jsonpath='{.spec.evictionStrategy}{"\n"}'
```

Resultado esperado:

```text
External
```

Consulte também os métodos configurados:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o jsonpath='{.spec.workloadUpdateStrategy.workloadUpdateMethods}{"\n"}'
```

### 17.4. Cuidados com essa configuração

> **Atenção:** esses comandos alteram o HyperConverged do Management Cluster e possuem abrangência de plataforma.

Antes de aplicá-los em produção, avalie:

- Existência de VMs convencionais no mesmo Management Cluster.
- Presença de workers HCP não migráveis.
- Configuração atual de eviction.
- Estratégia de atualização dos workloads.
- Disponibilidade dos Hosted Clusters.
- Capacidade dos workers restantes para receber as aplicações.

O procedimento oficial documenta essa configuração para a coordenação de VMs KubeVirt não migráveis.

Para nosso primeiro laboratório, composto por workers convencionais com RWX e sem dispositivos passthrough, começaria validando o comportamento padrão antes de introduzir essa alteração global.

---

## 18. Validando a migrabilidade dos NodePools

Na Aula 04, introduzimos a condição:

```text
KubeVirtNodesLiveMigratable
```

Agora ela passa a fazer parte do procedimento operacional de manutenção.

### 18.1. Consultar os NodePools

```bash
oc get nodepool -A
```

Para consultar um NodePool específico:

```bash
oc get nodepool hc-prod-01-workers \
  -n clusters \
  -o json | jq '
    .status.conditions[]
    | select(.type == "KubeVirtNodesLiveMigratable")
  '
```

Exemplo saudável:

```yaml
type: KubeVirtNodesLiveMigratable
status: "True"
reason: AsExpected
message: All is well
```

Exemplo de problema:

```yaml
type: KubeVirtNodesLiveMigratable
status: "False"
reason: DisksNotLiveMigratable
message: |
  3 of 3 machines are not live migratable
```

### 18.2. Criando um inventário consolidado

O comando abaixo permite consultar todos os NodePools da plataforma KubeVirt.

```bash
oc get nodepool -A -o json | jq -r '
  .items[]
  | select(.spec.platform.type == "KubeVirt")
  | . as $np
  | (
      [
        .status.conditions[]?
        | select(
            .type == "KubeVirtNodesLiveMigratable"
          )
      ][0]
    ) as $condition
  | [
      $np.metadata.namespace,
      $np.metadata.name,
      ($condition.status // "Unknown"),
      ($condition.reason // "-")
    ]
  | @tsv
'
```

Exemplo ilustrativo:

```text
clusters   hc-prod-01-workers   True    AsExpected
clusters   hc-prod-02-workers   True    AsExpected
clusters   hc-hml-01-workers    True    AsExpected
clusters   hc-dev-01-workers    False   DisksNotLiveMigratable
```

Uma condição ausente ou desconhecida também precisa ser investigada.

Não devemos interpretar `Unknown` como confirmação de que a manutenção ocorrerá normalmente.

### 18.3. Migrabilidade do NodePool versus disponibilidade de destino

A condição positiva do NodePool indica o atendimento aos critérios de migrabilidade verificados pelo gerenciamento HCP.

Ainda precisamos avaliar:

- Capacidade disponível nos servidores de destino.
- Restrições de scheduling.
- Compatibilidade física de CPU.
- Disponibilidade das redes adicionais.
- Saúde dos componentes de virtualização.
- Condições atuais do storage.

Essa avaliação deve acontecer imediatamente antes da manutenção.

---

## 19. Node Maintenance Operator — NMO

Além dos comandos tradicionais de `cordon` e `drain`, o OpenShift Virtualization documenta a utilização do Node Maintenance Operator para administrar o modo de manutenção dos servidores.

O NMO é um Operator independente, disponibilizado por meio do Software Catalog.

Sua função consiste em observar recursos do tipo:

```text
NodeMaintenance
```

Quando um recurso de manutenção é criado, o Operator coordena a retirada do servidor do conjunto de nodes disponíveis para novos workloads e solicita a evacuação dos Pods elegíveis.

Quando o recurso é removido, o servidor volta a ficar disponível para novos agendamentos.

### 19.1. Arquitetura

```mermaid
flowchart TB
    ADM["Administrador"]
    CR["NodeMaintenance CR"]
    NMO["Node Maintenance Operator"]
    NODE["Servidor físico"]

    ADM --> CR
    CR --> NMO

    NMO --> CORDON["Impede novos agendamentos"]
    NMO --> DRAIN["Solicita evacuação"]

    CORDON --> NODE
    DRAIN --> NODE

    DRAIN --> MIG["Migração ou eviction dos workloads"]
```

### 19.2. Comparação operacional

| Característica | Cordon e drain | Node Maintenance Operator |
|---|---|---|
| Modelo de operação | Comandos administrativos | Recurso declarativo |
| Habilita manutenção de nodes | Sim | Sim |
| Necessita Operator adicional | Não | Sim |
| Integração com automações declarativas | Exige automação dos comandos | Facilitada pelo CR |
| Retorno ao scheduling | `oc adm uncordon` | Remoção do NodeMaintenance |
| Dependência de recursos disponíveis | Sim | Sim |

O NMO não elimina a necessidade de storage compartilhado, servidores compatíveis e capacidade computacional adequada.

Para esta etapa do aprendizado, considero suficiente conhecer seu funcionamento e dominar o procedimento administrativo com `oc adm cordon` e `oc adm drain`.

Isso evita introduzir um Operator adicional antes de consolidarmos o comportamento da manutenção em si.

---

## 20. Runbook prático — Manutenção de um servidor físico

Vamos construir agora o procedimento que utilizaria como referência inicial para realizar a manutenção planejada do `worker-0` do Management Cluster.

O exemplo assume:

- Servidor destinado à virtualização.
- Múltiplos Hosted Clusters.
- Storage compartilhado.
- Infraestrutura de rede previamente homologada.
- Operação de manutenção de um servidor por vez.

Os comandos devem ser executados no contexto do Management Cluster, exceto quando um kubeconfig de Hosted Cluster for explicitamente utilizado.

---

### Etapa 1 — Confirmar o contexto administrativo

```bash
oc whoami
```

```bash
oc whoami --show-server
```

Resultado esperado:

```text
https://api.mgmt-01.example.com:6443
```

Defina o servidor de manutenção:

```bash
NODE=worker-0
```

Essa confirmação é importante porque estaremos administrando dois níveis de clusters.

Executar um drain no contexto errado pode afetar um worker virtual quando o objetivo era realizar manutenção no servidor físico.

---

### Etapa 2 — Verificar a saúde do Management Cluster

```bash
oc get nodes
```

```bash
oc get clusteroperators
```

```bash
oc get mcp
```

```bash
oc get hyperconverged -n openshift-cnv
```

```bash
oc get pods -n openshift-cnv
```

Avalie se existem:

- Nodes já indisponíveis.
- MachineConfigPools em atualização ou degradados.
- ClusterOperators degradados.
- Componentes de virtualização indisponíveis.
- Problemas de storage ou networking.

Evite iniciar uma manutenção planejada sem compreender as degradações já existentes.

---

### Etapa 3 — Inventariar as VMs do servidor

```bash
oc get vmi -A -o json | jq -r \
  --arg node "$NODE" '
    .items[]
    | select(.status.nodeName == $node)
    | [
        .metadata.namespace,
        .metadata.name,
        .status.phase
      ]
    | @tsv
  '
```

Exemplo:

```text
hc-prod-01   worker-vm-01   Running
hc-prod-02   worker-vm-03   Running
hc-dev-01    worker-vm-02   Running
```

Os nomes são ilustrativos.

Liste também todos os Pods do servidor:

```bash
oc get pods -A \
  --field-selector spec.nodeName="$NODE" \
  -o wide
```

Isso permite identificar workloads adicionais que poderão participar do drain.

---

### Etapa 4 — Verificar a migrabilidade individual

```bash
oc get vmi -A -o json | jq -r \
  --arg node "$NODE" '
    .items[]
    | select(.status.nodeName == $node)
    | . as $vmi
    | (
        [
          .status.conditions[]?
          | select(.type == "LiveMigratable")
        ][0]
      ) as $condition
    | [
        $vmi.metadata.namespace,
        $vmi.metadata.name,
        ($condition.status // "Unknown"),
        ($condition.reason // "-"),
        ($condition.message // "-")
      ]
    | @tsv
  '
```

Exemplo saudável:

```text
hc-prod-01   worker-vm-01   True   -   -
hc-prod-02   worker-vm-03   True   -   -
hc-dev-01    worker-vm-02   True   -   -
```

Se encontrar uma VM não migrável, interrompa o fluxo normal de manutenção e determine como sua interrupção será coordenada.

Não assuma que a VM será automaticamente reiniciada de forma segura.

---

### Etapa 5 — Verificar os Hosted Clusters afetados

No Management Cluster:

```bash
oc get hostedcluster -A
```

```bash
oc get nodepool -A
```

Para os Hosted Clusters que possuem workers no servidor de manutenção:

```bash
oc --kubeconfig=hc-prod-01.kubeconfig get nodes
```

```bash
oc --kubeconfig=hc-prod-01.kubeconfig get co
```

```bash
oc --kubeconfig=hc-prod-01.kubeconfig get pdb -A
```

Repita para os demais clusters afetados.

Confirme que eles possuem capacidade operacional e que não estão passando simultaneamente por outras intervenções críticas.

---

### Etapa 6 — Verificar capacidade para migração

```bash
oc adm top nodes
```

```bash
oc get nodes \
  -L topology.kubernetes.io/zone \
  -L workload-profile
```

```bash
oc get vmim -A
```

Verifique também os requests já alocados nos possíveis destinos:

```bash
oc describe node worker-1
```

```bash
oc describe node worker-2
```

Identifique se cada VM possui pelo menos um destino capaz de acomodá-la.

Quando houver storage distribuído integrado aos mesmos servidores físicos, inclua os procedimentos próprios de manutenção dessa solução antes de retirar o host de operação.

---

### Etapa 7 — Executar o cordon

```bash
oc adm cordon "$NODE"
```

Confirme:

```bash
oc get node "$NODE"
```

Resultado:

```text
NAME       STATUS                     ROLES
worker-0   Ready,SchedulingDisabled    worker
```

---

### Etapa 8 — Avaliar o drain antes da execução

A documentação permite realizar uma simulação administrativa utilizando `--dry-run`.

```bash
oc adm drain "$NODE" \
  --ignore-daemonsets \
  --dry-run=true
```

Essa consulta ajuda a identificar recursos que participariam da evacuação.

Ela não comprova que todas as migrações conseguirão terminar nem substitui a validação das condições das VMs e dos PDBs.

---

### Etapa 9 — Iniciar o acompanhamento das migrações

Abra terminais separados.

#### Terminal 1 — Migrações

```bash
oc get vmim -A -w
```

#### Terminal 2 — Instâncias virtuais

```bash
oc get vmi -A -o wide -w
```

#### Terminal 3 — Pods de virtualização

```bash
oc get pods -A \
  -l kubevirt.io=virt-launcher \
  -o wide -w
```

#### Terminal 4 — Eventos

```bash
oc get events -A -w
```

Durante a operação, acompanhe também a disponibilidade das aplicações críticas nos Hosted Clusters afetados.

---

### Etapa 10 — Executar o drain

Como abordagem inicial conservadora:

```bash
oc adm drain "$NODE" \
  --ignore-daemonsets \
  --timeout=45m
```

O valor de 45 minutos é uma escolha operacional ilustrativa para o laboratório. Ele não representa um timeout oficial recomendado pela Red Hat para todos os ambientes virtualizados.

Se o drain identificar recursos que impeçam a continuação, investigue-os antes de acrescentar parâmetros mais permissivos.

#### Entendendo os principais argumentos

| Argumento | Comportamento |
|---|---|
| `--ignore-daemonsets` | Permite continuar ignorando os Pods gerenciados por DaemonSets |
| `--timeout` | Limita o tempo de espera do comando |
| `--grace-period` | Configura o período de encerramento gracioso |
| `--delete-emptydir-data` | Permite remover Pods com dados locais em emptyDir |
| `--force` | Permite continuar mesmo com determinados Pods sem controller responsável |
| `--pod-selector` | Seleciona um subconjunto de Pods |
| `--dry-run` | Simula a operação |

A documentação geral de reinicialização graciosa do OpenShift apresenta também uma combinação com `--delete-emptydir-data` e `--force`.

Esses parâmetros precisam ser avaliados conforme os workloads encontrados.

> **Cuidado:** `--delete-emptydir-data` permite descartar dados locais. `--force` permite remover determinados Pods sem gerenciamento por controller. Nenhum desses argumentos transforma uma VM não migrável em uma VM migrável.

---

### Etapa 11 — Confirmar a evacuação

Confira se ainda existem VMIs executando no servidor.

```bash
oc get vmi -A -o json | jq -r \
  --arg node "$NODE" '
    .items[]
    | select(.status.nodeName == $node)
    | [
        .metadata.namespace,
        .metadata.name
      ]
    | @tsv
  '
```

O resultado esperado é uma lista vazia.

Verifique os Pods restantes:

```bash
oc get pods -A \
  --field-selector spec.nodeName="$NODE"
```

Pods de DaemonSets poderão permanecer devido ao argumento `--ignore-daemonsets`.

Consulte também:

```bash
oc get vmim -A
```

Confirme que as operações relevantes foram concluídas e que os workers virtuais estão funcionando nos servidores de destino.

**Somente considere o servidor liberado para desligamento após confirmar a conclusão do drain, a retirada dos workloads necessários e a saúde dos serviços afetados.**

---

### Etapa 12 — Executar a manutenção física

Nesse momento, o servidor poderá ser submetido à operação planejada, conforme o procedimento apropriado para o equipamento.

Exemplos:

- Atualização de BIOS.
- Atualização de firmware.
- Substituição de memória.
- Substituição de fontes.
- Manutenção de placas de rede.
- Limpeza preventiva.
- Reinicialização planejada.

Durante a intervenção, mantenha o acesso ao BMC disponível.

---

### Etapa 13 — Validar o retorno do servidor

Depois que o servidor voltar:

```bash
oc get node "$NODE"
```

O estado esperado antes do uncordon é:

```text
Ready,SchedulingDisabled
```

Confirme as condições:

```bash
oc get node "$NODE" \
  -o json | jq '.status.conditions'
```

Valide a infraestrutura de virtualização:

```bash
oc get pods -n openshift-cnv -o wide | grep "$NODE"
```

Verifique também as interfaces físicas utilizando o NMState:

```bash
oc get nns "$NODE" -o json | jq '
  .status.currentState.interfaces[]
  | select(
      .name == "bond0"
      or .name == "bond1"
      or .name == "br1"
    )
'
```

Quando houver intervenção em CPU, memória ou interfaces de rede, confirme também que os recursos e as características esperadas continuam disponíveis.

---

### Etapa 14 — Executar o uncordon

```bash
oc adm uncordon "$NODE"
```

Confirme:

```bash
oc get node "$NODE"
```

Resultado:

```text
NAME       STATUS   ROLES
worker-0   Ready    worker
```

Finalize com:

```bash
oc get nodes
```

```bash
oc get co
```

```bash
oc get vmi -A -o wide
```

```bash
oc get hostedcluster -A
```

```bash
oc get nodepool -A
```

Antes de iniciar a manutenção de outro servidor, confirme a estabilidade da infraestrutura e dos Hosted Clusters.

---

## 21. Manutenção planejada versus falha abrupta

Essa distinção é fundamental para avaliar corretamente a disponibilidade da arquitetura.

### 21.1. Manutenção planejada

O servidor de origem está funcionando.

```mermaid
flowchart LR
    A["Servidor operacional"]
    B["Cordon"]
    C["Drain"]
    D["Live Migration"]
    E["Servidor liberado"]
    F["Manutenção"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

O estado de memória pode ser transferido porque o servidor permanece acessível durante a operação.

### 21.2. Falha abrupta

Imagine uma falha de placa-mãe ou perda completa de alimentação elétrica.

```mermaid
flowchart TB
    FAIL["Falha abrupta do servidor"]

    LOST["Estado de execução da VM perdido"]

    DETECT["Detecção da indisponibilidade"]

    RECOVER["Recuperação da VM<br/>conforme mecanismos aplicáveis"]

    BOOT["Novo boot do RHCOS"]

    READY["Retorno do worker"]

    FAIL --> LOST
    LOST --> DETECT
    DETECT --> RECOVER
    RECOVER --> BOOT
    BOOT --> READY

    style FAIL fill:#fee2e2,stroke:#dc2626,color:#000
```

A documentação específica de Hosted Control Planes esclarece que, para uma Live Migration bem-sucedida, o servidor de origem precisa estar funcionando corretamente.

Uma falha abrupta do node de infraestrutura pode resultar em reinicialização forçada das VMs anteriormente hospedadas naquele servidor.

### 21.3. Comparação

| Característica | Manutenção planejada | Falha abrupta |
|---|---|---|
| Servidor de origem operacional | Sim | Não necessariamente |
| Transferência da memória | Possível | Não disponível após perda completa da origem |
| Live Migration | Possível | Inviável após perda da execução original |
| Preservação de processos | Esperada durante migração bem-sucedida | Não |
| Drain prévio das aplicações | Possível quando necessário | Geralmente inviável |
| Proteção por PDB contra a interrupção inicial | Aplicável às interrupções voluntárias | Não evita a falha física |
| Reinicialização das VMs | Pode ser evitada | Pode ser necessária |
| Tempo de recuperação | Dependente da migração | Dependente da recuperação e do boot |

O armazenamento compartilhado preserva a possibilidade de acesso aos discos em outros servidores, mas não recupera o conteúdo da memória RAM perdida com a falha física.

Os procedimentos específicos de detecção, fencing, recuperação de nodes e prevenção de execução concorrente serão aprofundados na Fase 6.

---

## 22. Troubleshooting de Live Migration

### 22.1. Fluxo inicial de diagnóstico

```mermaid
flowchart TD
    START["Live Migration não conclui"]

    MIG{"VMI LiveMigratable?"}
    VMIM{"VMIM criado?"}
    TARGET{"Destino selecionado?"}
    POD{"virt-launcher destino iniciou?"}
    PROGRESS{"Transferência progride?"}
    FINISH{"Migração concluiu?"}

    A["Investigar storage e dispositivos"]
    B["Investigar solicitação, RBAC e controllers"]
    C["Investigar scheduling e capacidade"]
    D["Investigar volumes, rede e runtime"]
    E["Investigar banda, dirty pages e timeouts"]
    F["Investigar eventos e falhas da migração"]
    OK["Validar guest e aplicações"]

    START --> MIG

    MIG -->|Não| A
    MIG -->|Sim| VMIM

    VMIM -->|Não| B
    VMIM -->|Sim| TARGET

    TARGET -->|Não| C
    TARGET -->|Sim| POD

    POD -->|Não| D
    POD -->|Sim| PROGRESS

    PROGRESS -->|Não| E
    PROGRESS -->|Sim| FINISH

    FINISH -->|Não| F
    FINISH -->|Sim| OK
```

### 22.2. Cenário 1 — Migração pendente por storage

```bash
oc describe vmi <vm> -n <namespace>
```

Procure por:

```text
LiveMigratable: False
```

Consulte os volumes:

```bash
oc get pvc -n <namespace> \
  -o custom-columns='PVC:.metadata.name,MODE:.spec.volumeMode,ACCESS:.spec.accessModes,CLASS:.spec.storageClassName'
```

Verifique todos os discos, incluindo os volumes adicionais associados ao worker.

Em HCP, examine também o NodePool:

```bash
oc get nodepool <nodepool> \
  -n <namespace> \
  -o json | jq '
    .status.conditions[]
    | select(.type == "KubeVirtNodesLiveMigratable")
  '
```

---

### 22.3. Cenário 2 — Destino sem capacidade

```bash
oc get vmim -A
```

```bash
oc describe vmim <migration> -n <namespace>
```

Localize os Pods pendentes:

```bash
oc get pods -n <namespace> -o wide
```

Depois:

```bash
oc describe pod <virt-launcher-destino> \
  -n <namespace>
```

Procure por mensagens como:

```text
Insufficient memory
```

```text
Insufficient cpu
```

```text
node(s) didn't match Pod's node affinity/selector
```

```text
node(s) had untolerated taint
```

Nesse cenário, aumentar o timeout da migração provavelmente não resolverá o problema de scheduling.

Precisamos disponibilizar um destino compatível.

---

### 22.4. Cenário 3 — Migração em execução por tempo excessivo

Consulte:

```bash
oc get vmi <vm> \
  -n <namespace> \
  -o json | jq '.status.migrationState'
```

Verifique a configuração global:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '.spec.liveMigrationConfig'
```

Investigue:

- Migrações simultâneas.
- Saturação da rede.
- Taxa elevada de alteração de memória.
- Carga de CPU na origem e no destino.
- Timeouts.
- Erros reportados pelos componentes de virtualização.

Uma VM executando workloads intensivos em memória pode exigir uma estratégia diferente daquela utilizada para VMs pouco ocupadas.

---

### 22.5. Cenário 4 — Drain bloqueado por PDB

```bash
oc get pdb -A
```

Identifique o namespace e o objeto associado ao bloqueio.

```bash
oc describe pdb <pdb> -n <namespace>
```

Quando o problema envolver um worker HCP não migrável, investigue também os PDBs do Hosted Cluster.

```bash
oc --kubeconfig=hc-prod-01.kubeconfig \
  get pdb -A
```

Não confunda o bloqueio de uma eviction na infraestrutura com o bloqueio da drenagem das aplicações dentro do worker virtual.

---

### 22.6. Cenário 5 — Live Migration concluída, mas a VM perdeu conectividade

Consulte o novo servidor de execução:

```bash
oc get vmi <vm> -n <namespace> -o wide
```

Valide:

```bash
oc get nns <node-destino> -o yaml
```

```bash
oc get nnce
```

```bash
oc get net-attach-def -n <namespace>
```

Compare entre origem e destino:

- Linux bridges.
- Bonds.
- VLANs permitidas.
- MTU.
- Estado das interfaces físicas.
- Configuração de rede do guest.

Uma interrupção transitória da Pod Network durante a migração é documentada.

Uma interrupção persistente após a conclusão exige investigação adicional.

---

### 22.7. Cenário 6 — Coleta de logs dos componentes

Identifique os componentes envolvidos:

```bash
oc get pods -n openshift-cnv -o wide | \
  grep -E 'virt-controller|virt-handler'
```

Consulte os logs do handler do servidor de origem:

```bash
oc logs <virt-handler-origem> \
  -n openshift-cnv \
  --since=30m
```

Consulte o handler de destino:

```bash
oc logs <virt-handler-destino> \
  -n openshift-cnv \
  --since=30m
```

Consulte o `virt-launcher`:

```bash
oc logs <virt-launcher> \
  -n <namespace> \
  -c compute \
  --since=30m
```

Correlacione os eventos utilizando:

- Nome da VM.
- Nome da VMI.
- UID da migração.
- Node de origem.
- Node de destino.
- Horário de início da operação.

A correlação temporal é especialmente importante quando existem várias migrações simultâneas no Management Cluster.

---

## 23. Checklist operacional de manutenção

Este checklist poderá ser reutilizado futuramente durante as operações de sustentação e atualização da infraestrutura.

### Antes da manutenção

- [ ] Confirmar o contexto do Management Cluster.
- [ ] Confirmar a saúde dos ClusterOperators.
- [ ] Verificar a disponibilidade dos nodes físicos.
- [ ] Confirmar que não existem atualizações conflitantes.
- [ ] Inventariar as VMs do servidor.
- [ ] Identificar os Hosted Clusters afetados.
- [ ] Validar as condições `LiveMigratable`.
- [ ] Validar `KubeVirtNodesLiveMigratable` nos NodePools.
- [ ] Verificar a capacidade de CPU dos destinos.
- [ ] Verificar a capacidade de memória dos destinos.
- [ ] Confirmar disponibilidade do storage compartilhado.
- [ ] Confirmar redes adicionais e compatibilidade dos destinos.
- [ ] Investigar VMs não migráveis.
- [ ] Avaliar PDBs relevantes nas duas camadas.
- [ ] Confirmar acesso ao BMC.
- [ ] Verificar os requisitos adicionais da solução de armazenamento.

### Durante a manutenção

- [ ] Executar cordon.
- [ ] Avaliar o drain em modo de simulação.
- [ ] Iniciar o acompanhamento das migrações.
- [ ] Executar drain.
- [ ] Monitorar VMIMs e VMIs.
- [ ] Monitorar os Hosted Clusters afetados.
- [ ] Confirmar a continuidade das aplicações.
- [ ] Confirmar a retirada dos workloads necessários.
- [ ] Liberar o servidor para manutenção física.

### Após a manutenção

- [ ] Confirmar retorno do node em Ready.
- [ ] Validar CPU e memória detectadas.
- [ ] Validar interfaces, bonds e bridges.
- [ ] Confirmar a disponibilidade do virt-handler.
- [ ] Confirmar a integridade da infraestrutura de storage.
- [ ] Executar uncordon.
- [ ] Verificar o estado das VMs.
- [ ] Verificar os NodePools.
- [ ] Validar a saúde dos Hosted Clusters.
- [ ] Avaliar a distribuição física resultante.
- [ ] Confirmar a estabilidade antes de iniciar o próximo servidor.

Os comandos e resultados desta aula representam um procedimento de referência elaborado para o laboratório. Não foram executados em um ambiente real e devem ser homologados conforme a arquitetura física, os workloads e os mecanismos de armazenamento efetivamente utilizados.

---

## 24. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

- [ ] Qual é a diferença entre Live Migration e reinicialização de uma VM?
- [ ] Qual é a responsabilidade do recurso VirtualMachineInstanceMigration?
- [ ] Por que podem existir dois Pods virt-launcher durante a migração?
- [ ] Como funcionam pre-copy e post-copy?
- [ ] Por que uma VM com elevada taxa de alteração de memória pode não concluir uma migração?
- [ ] Quais são os requisitos de CPU, memória, storage e networking?
- [ ] Qual é a finalidade de uma rede dedicada para Live Migration?
- [ ] Como verificar se uma VMI é migrável?
- [ ] Qual é a diferença entre RunStrategy e EvictionStrategy?
- [ ] Quando utilizar LiveMigrate, LiveMigrateIfPossible e None?
- [ ] Qual é a finalidade da estratégia External no cenário HCP?
- [ ] Qual é a diferença entre cordon, drain e uncordon?
- [ ] Como os PDBs interferem nas operações de manutenção?
- [ ] Qual é a responsabilidade do Node Maintenance Operator?
- [ ] Como verificar a migrabilidade dos workers de um NodePool?
- [ ] Por que uma falha abrupta não permite a transferência normal da memória da VM?
- [ ] Como realizar a manutenção planejada de um servidor que hospeda múltiplos Hosted Clusters?

Com esses conhecimentos, estamos preparados para consolidar a capacidade de diagnóstico da camada de virtualização antes de iniciar efetivamente o provisionamento dos Hosted Clusters.

---

## 25. Próxima aula — Encerramento da Fase 3

Na **Aula 10 — Troubleshooting e homologação do OpenShift Virtualization para HCP**, concluiremos a Fase 3.

O objetivo será consolidar os conhecimentos adquiridos nas nove aulas em uma metodologia operacional de diagnóstico e em um procedimento de validação da infraestrutura.

A aula deverá contemplar:

- Saúde do HCO e dos componentes do OpenShift Virtualization.
- Diagnóstico de VMs e VMIs.
- Falhas de provisionamento de discos.
- Problemas de CDI e DataVolumes.
- Falhas de scheduling.
- Problemas de rede, Multus e NMState.
- Falhas de Live Migration.
- Correlação de problemas entre servidores físicos e VMs.
- Coleta de evidências para suporte.
- Checklist final de homologação para receber o HyperShift.

Após essa etapa, poderemos avançar para a Fase 4, dedicada ao HyperShift, MCE e provisionamento dos Hosted Clusters.

**Pergunta sugerida para continuidade:**

> Vamos concluir a Fase 3, Aula 10. Explique como realizar o troubleshooting e a homologação do OpenShift Virtualization 4.22 para hospedar múltiplos Hosted Clusters, incluindo HCO, KubeVirt, VMs, VMIs, virt-launcher, CDI, storage, networking, scheduling e Live Migration. Apresente uma metodologia de diagnóstico por camadas, comandos de investigação, coleta de evidências e um checklist final de preparação do Management Cluster para receber o HyperShift. Utilize exclusivamente o MCP da Red Hat.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Virtualization 4.22

1. [Migrate virtual machines](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/migrate-virt_migrate_vms)  
   Arquitetura geral de migração, permissões, proteção TLS, políticas e movimentação de máquinas virtuais.

2. [Live migration requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/migrate-conditional_virt_live_migration_requirements_2)  
   Requisitos de armazenamento compartilhado, compatibilidade de CPU, reserva de memória e rede dedicada Multus.

3. [Start live migration with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/migrate-virt_initiating_vm_migration_cli)  
   Criação de VirtualMachineInstanceMigration, permissões RBAC e validação do estado da migração.

4. [Cancel live migration with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/migrate-virt_canceling_vm_migration_cli)  
   Cancelamento de uma migração por meio da remoção do recurso VMIM.

5. [Configure live migration limits and timeouts](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/migrate-virt_configuring_live_migration_limits)  
   Limites de banda, paralelismo, progress timeout, completion timeout e configurações do HyperConverged.

6. [Configure live migration for heavy workloads](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/migrate-virt_configuring_live_migration_heavy)  
   Dirty pages, dificuldades de convergência, post-copy e recomendações para workloads pesados.

7. [Run and eviction strategies](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_run_eviction_strategies)  
   Comportamento das estratégias LiveMigrate, LiveMigrateIfPossible e None, configuração por VM e impacto sobre upgrades.

8. [Node maintenance mode](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-conditional_virt_about_node_maintenance)  
   Funcionamento do Node Maintenance Operator e utilização do recurso NodeMaintenance.

9. [Connect a VM to the default pod network](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-conditional_virt_connect_vm_to_default_pod_network)  
   Comportamento da conectividade das interfaces da Pod Network durante Live Migration.

10. [Volume and access modes for VM disks](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_about_storage_volumes_for_vm_disks)  
    Requisitos de armazenamento RWX e limitações de migração com volumes RWO ou dispositivos passthrough.

### Red Hat OpenShift Container Platform 4.22 — Administração de nodes

11. [Evacuate pods on nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-nodes_nodes_working_evacuating)  
    Procedimentos de cordon, drain, uncordon, parâmetros de evacuação e simulação administrativa.

12. [Rebooting a node gracefully](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-nodes_nodes_rebooting_gracefully_nodes)  
    Reinicialização planejada de servidores, evacuação de workloads e tratamento de bloqueios relacionados a PDBs.

13. [OpenShift CLI administrator commands](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/reference-oc_adm_by_example_content)  
    Referência dos comandos administrativos `oc adm cordon` e `oc adm drain`.

### Red Hat OpenShift Container Platform 4.22 — Hosted Control Planes

14. [Live migration for compute nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_live_migration)  
    Live Migration de workers KubeVirt, requisitos de RWX, condição KubeVirtNodesLiveMigratable, drenagem de workloads e falhas abruptas.

15. [Evicting KubeVirt virtual machines](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_evict_vms_2)  
    Coordenação da interrupção de workers não migráveis, estratégia External e configuração de workloadUpdateMethods.

16. [Manage hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_manage_virt_con_2)  
    Administração dos Hosted Clusters sobre KubeVirt, storage, eviction, distribuição e manutenção das VMs dos NodePools.

---

<a name="aula-10"></a>

## Aula 10 — Troubleshooting e homologação do OpenShift Virtualization para HCP

[↑ Voltar ao índice](#indice)

**Fase 3 — OpenShift Virtualization**  
**Versões de referência — OpenShift Virtualization 4.22 e OpenShift Container Platform 4.22**

---

## 1. Objetivo da aula

Chegamos à última aula da Fase 3.

Até este momento, estudamos a arquitetura do OpenShift Virtualization, sua instalação, o ciclo de vida das máquinas virtuais, armazenamento, networking, scheduling, Live Migration e manutenção dos servidores físicos.

Agora precisamos consolidar esses conhecimentos em uma metodologia operacional que permita responder a três perguntas fundamentais:

1. **Quando uma VM apresenta problemas, como identificar a camada responsável pela falha?**
2. **Como coletar evidências suficientes para diagnosticar o problema ou abrir um chamado com a Red Hat?**
3. **Como determinar se o Management Cluster está preparado para hospedar múltiplos Hosted Clusters?**

O objetivo desta aula é construir um procedimento de diagnóstico e homologação que possa ser utilizado tanto durante a implantação quanto na sustentação do ambiente em produção.

Ao final, teremos uma referência para decidir se a infraestrutura está tecnicamente preparada para iniciar a Fase 4.

---

## 2. Metodologia de troubleshooting por camadas

Uma das principais diferenças entre nossa arquitetura e um OpenShift convencional instalado sobre VMware é a quantidade de componentes que administramos diretamente.

Em um ambiente VMware, uma falha de infraestrutura virtual frequentemente exige a participação da equipe responsável pelo vSphere, storage ou networking.

Em nossa arquitetura, conseguimos investigar grande parte dessas dependências pela própria API do Management Cluster.

### 2.1. Visão completa das camadas

```mermaid
flowchart TB
    subgraph L8["Camada 8 — Aplicações"]
        APP["Pods, Deployments e Services"]
    end

    subgraph L7["Camada 7 — Hosted Cluster"]
        HC["Nodes RHCOS, kubelet e OVN-Kubernetes"]
    end

    subgraph L6["Camada 6 — HyperShift"]
        HCP["HostedCluster, HostedControlPlane e NodePool"]
    end

    subgraph L5["Camada 5 — Máquina virtual"]
        VM["VirtualMachine e VirtualMachineInstance"]
    end

    subgraph L4["Camada 4 — Execução da virtualização"]
        KVM["virt-launcher, virt-handler, QEMU e KVM"]
    end

    subgraph L3["Camada 3 — Recursos de infraestrutura"]
        STORAGE["CSI, PVC, CDI e DataVolume"]
        NETWORK["OVN, Multus, NAD e NMState"]
        SCHED["Scheduling, CPU e memória"]
    end

    subgraph L2["Camada 2 — Management Cluster"]
        MGMT["API, Operators, Nodes e MachineConfig"]
    end

    subgraph L1["Camada 1 — Infraestrutura física"]
        BM["Servidores, interfaces, switches e storage"]
    end

    APP --> HC
    HC --> HCP
    HCP --> VM
    VM --> KVM

    KVM --> STORAGE
    KVM --> NETWORK
    KVM --> SCHED

    STORAGE --> MGMT
    NETWORK --> MGMT
    SCHED --> MGMT

    MGMT --> BM
```

O diagrama representa as dependências operacionais entre as camadas e simplifica os fluxos internos de controle.

Nesta aula, concentraremos a investigação nas camadas 1 a 5.

As camadas relacionadas diretamente ao HyperShift e aos Hosted Clusters serão aprofundadas nas próximas fases.

### 2.2. Estratégia de investigação

Não precisamos começar toda investigação examinando o hardware ou coletando logs de todos os componentes.

Primeiro, devemos determinar a abrangência do problema.

| Sintoma | Hipótese inicial de investigação |
|---|---|
| Uma única VM apresenta problemas | Configuração, disco, rede ou execução da VM |
| Todas as VMs de um servidor falham | Node físico, virt-handler ou infraestrutura local |
| Todas as VMs de um rack apresentam problemas | Rede física, alimentação ou infraestrutura compartilhada |
| Todas as novas VMs falham na criação | CDI, storage, scheduling ou controllers |
| VMs existentes funcionam, mas novas instâncias não iniciam | Capacidade ou provisionamento |
| VMs não conseguem migrar | Storage, compatibilidade de CPU, rede ou scheduling |
| Vários Hosted Clusters apresentam problemas simultaneamente | Dependências compartilhadas do Management Cluster |
| VMs estão Running, mas os workers estão NotReady | Guest RHCOS, conectividade ou componentes do Hosted Cluster |

Essa abordagem reduz o número de componentes que precisam ser investigados inicialmente.

---

## 3. Primeira etapa — Determinar a abrangência da falha

Antes de qualquer intervenção, procure responder às seguintes perguntas:

- Quando o problema começou?
- Houve alguma alteração imediatamente antes da falha?
- Quantas VMs estão afetadas?
- As VMs pertencem ao mesmo namespace?
- Estão executando no mesmo servidor físico?
- Utilizam a mesma StorageClass?
- Utilizam a mesma NAD?
- Estão distribuídas no mesmo rack?
- Houve atualização de Operator, firmware ou configuração de rede?
- O problema ocorre apenas durante provisionamento ou também durante execução?

### 3.1. Inventário inicial

```bash
oc whoami --show-server

oc get nodes -o wide

oc get co

oc get mcp

oc get vm -A

oc get vmi -A -o wide

oc get dv -A

oc get vmim -A
```

Esses comandos permitem obter rapidamente uma visão inicial do ambiente.

### 3.2. Inventário consolidado das VMIs

```bash
oc get vmi -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,VM:.metadata.name,PHASE:.status.phase,NODE:.status.nodeName,IP:.status.interfaces[0].ipAddress'
```

Exemplo ilustrativo:

```text
NAMESPACE    VM              PHASE       NODE       IP
hc-prod-01   worker-vm-01    Running     worker-0   10.128.0.21
hc-prod-01   worker-vm-02    Running     worker-2   10.128.4.17
hc-prod-02   worker-vm-01    Running     worker-4   10.128.8.23
hc-prod-02   worker-vm-02    Scheduling  <none>     <none>
virt-lab     vm-rhel-9       Running     worker-1   10.128.2.19
```

Nesse exemplo, a investigação inicial deve se concentrar na VMI que está aguardando scheduling.

### 3.3. Consultando eventos recentes

```bash
oc get events -A \
  --sort-by=.metadata.creationTimestamp
```

Para restringir a investigação:

```bash
oc get events -n virt-lab \
  --sort-by=.metadata.creationTimestamp
```

Ou consultar apenas eventos de advertência:

```bash
oc get events -A \
  --field-selector type=Warning \
  --sort-by=.metadata.creationTimestamp
```

Eventos são particularmente úteis para identificar:

- Falhas de scheduling.
- Erros de provisionamento.
- Problemas de montagem de volumes.
- Falhas de criação das interfaces de rede.
- Problemas de acesso aos registries.
- Falhas de inicialização dos containers.

> **Boa prática operacional:** registre o estado atual e os eventos antes de reiniciar componentes ou excluir recursos. Uma intervenção prematura pode eliminar evidências importantes.

---

## 4. Camada 1 e 2 — Saúde do Management Cluster e dos servidores físicos

Antes de investigar o KubeVirt, precisamos confirmar se o cluster que sustenta a virtualização está operacional.

### 4.1. ClusterOperators

```bash
oc get clusteroperators
```

Em um ambiente estável, esperamos encontrar:

| Condição | Valor esperado |
|---|---|
| Available | True |
| Progressing | False |
| Degraded | False |

Preste atenção especial aos Operators relacionados a:

- Network.
- Storage.
- Machine Config.
- Kube API Server.
- Kube Controller Manager.
- Kube Scheduler.
- Authentication.
- DNS.
- Ingress.
- Monitoring.

Uma degradação na infraestrutura principal pode se manifestar como uma falha aparente de virtualização.

### 4.2. MachineConfigPools

```bash
oc get mcp
```

Exemplo saudável:

```text
NAME     UPDATED   UPDATING   DEGRADED
master   True      False      False
worker   True      False      False
```

Verifique se não existem atualizações de sistema operacional concorrentes com a manutenção ou a homologação das VMs.

### 4.3. Condições dos servidores físicos

```bash
oc get nodes \
  -L topology.kubernetes.io/zone \
  -L workload-profile
```

Para investigar um servidor:

```bash
oc describe node worker-0
```

Ou obter somente suas condições:

```bash
oc get node worker-0 -o json | jq -r '
  .status.conditions[]
  | [
      .type,
      .status,
      .reason
    ]
  | @tsv
'
```

Resultado esperado durante operação normal:

```text
MemoryPressure    False
DiskPressure      False
PIDPressure       False
Ready             True
```

### 4.4. Capacidade computacional

```bash
oc adm top nodes
```

```bash
oc get node worker-0 -o json | jq '{
  capacity: .status.capacity,
  allocatable: .status.allocatable
}'
```

Durante uma investigação, compare também os recursos solicitados pelos Pods na seção `Allocated resources` do comando:

```bash
oc describe node worker-0
```

Lembre-se da distinção estudada na Aula 08 entre recursos solicitados e utilização instantânea.

Um node aparentemente ocioso pode não possuir capacidade de scheduling suficiente para receber uma nova VM.

---

## 5. Camada de gerenciamento — HyperConverged Operator

O HyperConverged Operator é o principal ponto de entrada para avaliar a saúde operacional do OpenShift Virtualization.

### 5.1. Validando a instalação pelo OLM

```bash
oc get subscription -n openshift-cnv
```

```bash
oc get csv -n openshift-cnv
```

O ClusterServiceVersion correspondente ao OpenShift Virtualization deve estar em:

```text
Succeeded
```

Entretanto, um CSV em `Succeeded` confirma a instalação do Operator e ainda exige a validação dos componentes administrados por ele.

### 5.2. Consultando o HyperConverged

```bash
oc get hyperconverged -n openshift-cnv
```

Verifique as versões reportadas:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '.status.versions'
```

Exemplo ilustrativo:

```json
[
  {
    "name": "operator",
    "version": "4.22.19"
  }
]
```

A versão de manutenção instalada pode ser diferente da utilizada no exemplo da documentação.

### 5.3. Validando as condições do HCO

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq -r '
    .status.conditions[]
    | [
        .type,
        .status,
        (.reason // "-")
      ]
    | @tsv
  '
```

A documentação oficial apresenta as seguintes condições esperadas após uma instalação saudável.

| Condição | Valor esperado | Interpretação |
|---|---|---|
| `ReconcileComplete` | True | Reconciliação concluída |
| `Available` | True | Plataforma disponível |
| `Progressing` | False | Não há reconciliação em andamento naquele momento |
| `Degraded` | False | Não foi reportada degradação |
| `Upgradeable` | True | Condições de atualização atendidas |

Exemplo resumido:

```text
ReconcileComplete   True
Available           True
Progressing         False
Degraded            False
Upgradeable         True
```

### 5.4. O que fazer quando o HCO está degradado?

Comece pelo próprio recurso:

```bash
oc describe hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv
```

Depois examine os recursos subordinados:

```bash
oc get kubevirt -A

oc get cdi

oc get deployments -n openshift-cnv

oc get daemonsets -n openshift-cnv

oc get pods -n openshift-cnv -o wide
```

Por fim:

```bash
oc get events -n openshift-cnv \
  --sort-by=.metadata.creationTimestamp
```

O objetivo é identificar qual componente está impedindo a conclusão da reconciliação.

```mermaid
flowchart TD
    HCO["HyperConverged<br/>Degraded=True"]

    KV["KubeVirt"]
    CDI["CDI"]
    NET["Componentes de rede"]
    OTHER["Outros componentes"]

    HCO --> KV
    HCO --> CDI
    HCO --> NET
    HCO --> OTHER

    KV --> KVP["Pods virt-*"]
    CDI --> CDIP["Pods cdi-*"]
    NET --> NETP["Pods e Operators de rede"]
```

---

## 6. Camada de execução — KubeVirt

Depois de validar o HCO, precisamos identificar se os componentes responsáveis pela execução das VMs estão disponíveis.

### 6.1. Verificando os componentes principais

```bash
oc get pods -n openshift-cnv -o wide | \
  grep -E 'virt-api|virt-controller|virt-handler|virt-operator'
```

Exemplo ilustrativo:

```text
virt-api-xxxxx          1/1   Running   infra-0
virt-api-yyyyy          1/1   Running   infra-1
virt-controller-xxxxx   1/1   Running   infra-0
virt-controller-yyyyy   1/1   Running   infra-2
virt-handler-aaaaa      1/1   Running   worker-0
virt-handler-bbbbb      1/1   Running   worker-1
virt-handler-ccccc      1/1   Running   worker-2
```

### 6.2. Interpretando as falhas

| Componente | Sintomas que justificam investigação |
|---|---|
| `virt-api` | Falhas em operações da API de virtualização ou comandos especializados |
| `virt-controller` | VMIs sem Pod correspondente ou problemas de reconciliação |
| `virt-handler` | Problemas de execução concentrados em determinado node |
| `virt-launcher` | Problemas de inicialização ou execução de uma VM específica |
| `virt-operator` | Falhas na instalação, atualização ou gerenciamento do KubeVirt |
| CDI | Problemas na preparação, importação ou clonagem de discos |

Essa tabela orienta a seleção inicial dos componentes. Os sintomas precisam ser confirmados pelas condições, eventos e logs.

### 6.3. Validando o virt-handler em todos os servidores elegíveis

```bash
oc get daemonset virt-handler \
  -n openshift-cnv
```

Exemplo:

```text
NAME           DESIRED   CURRENT   READY   AVAILABLE
virt-handler   6         6         6       6
```

O número esperado depende dos nodes selecionados pela configuração de placement do ambiente.

Para uma análise individual:

```bash
oc get pods -n openshift-cnv \
  --field-selector spec.nodeName=worker-2 \
  -o wide
```

Se apenas as VMs do `worker-2` apresentarem problemas, o `virt-handler` desse servidor será uma das primeiras fontes de investigação.

---

## 7. Troubleshooting do ciclo de vida de uma VM

A análise de uma VM específica deve acompanhar a cadeia de recursos estudada na Aula 03.

```mermaid
flowchart TD
    VM["VirtualMachine"]
    VMI["VirtualMachineInstance"]
    POD["virt-launcher"]
    QEMU["QEMU / KVM"]
    GUEST["Sistema operacional"]
    APP["Serviços do guest"]

    VM --> VMI
    VMI --> POD
    POD --> QEMU
    QEMU --> GUEST
    GUEST --> APP
```

Para padronizar os exemplos, utilizaremos:

```bash
NS=virt-lab
VM=vm-rhel-9
```

### 7.1. Verificar a configuração da VM

```bash
oc get vm "$VM" -n "$NS" -o yaml
```

```bash
oc describe vm "$VM" -n "$NS"
```

Examine:

- `spec.runStrategy`.
- `spec.template.spec`.
- Recursos computacionais.
- Referências aos discos.
- Configuração das interfaces.
- Placement.
- Condições.
- Eventos.

### 7.2. Verificar a existência da VMI

```bash
oc get vmi "$VM" -n "$NS" -o wide
```

Se a VM existe, mas a VMI não existe, verifique inicialmente a estratégia de execução.

```bash
oc get vm "$VM" \
  -n "$NS" \
  -o jsonpath='{.spec.runStrategy}{"\n"}'
```

| RunStrategy | Interpretação |
|---|---|
| `Halted` | Ausência de VMI pode ser esperada |
| `Manual` | Verificar se houve solicitação de inicialização |
| `Always` | Investigar reconciliação e dependências se a ausência persistir |
| `RerunOnFailure` | Investigar o motivo do encerramento anterior |

### 7.3. Consultar as condições da VMI

```bash
oc get vmi "$VM" \
  -n "$NS" \
  -o json | jq -r '
    .status.conditions[]?
    | [
        .type,
        .status,
        (.reason // "-"),
        (.message // "-")
      ]
    | @tsv
  '
```

Exemplo saudável:

```text
Ready            True
LiveMigratable   True
```

### 7.4. Verificar o virt-launcher

```bash
oc get pods -n "$NS" \
  -l kubevirt.io=virt-launcher \
  -o wide
```

Depois de identificar o Pod correspondente:

```bash
oc describe pod <virt-launcher> -n "$NS"
```

### 7.5. Acessar o console do guest

```bash
virtctl console "$VM" -n "$NS"
```

O console será particularmente útil quando a infraestrutura da VM apresentar estados saudáveis, mas o sistema operacional estiver inacessível.

### 7.6. Matriz de interpretação

| VM | VMI | virt-launcher | Investigação prioritária |
|---|---|---|---|
| Inexistente | Inexistente | Inexistente | Criação do recurso ou controller responsável |
| Stopped | Inexistente | Inexistente | RunStrategy ou ação administrativa |
| Starting | Inexistente | Inexistente | Reconciliação e preparação dos discos |
| Starting | Scheduling | Pending | Scheduling e capacidade |
| Starting | Existente | ContainerCreating | Storage, imagens ou networking |
| Running | Running | Running | Guest, conectividade e serviços |
| Running | Running | Running, com migração bloqueada | Requisitos de Live Migration |

Essa é uma matriz operacional simplificada. Nem todas as combinações possíveis aparecem na tabela.

---

## 8. Troubleshooting de storage e CDI

O armazenamento possui dois processos diferentes que precisam ser diagnosticados separadamente.

1. Provisionamento do volume.
2. Preparação dos dados armazenados nesse volume.

### 8.1. Fluxo de investigação

```mermaid
flowchart TD
    DV["DataVolume solicitado"]

    PVC{"PVC criado?"}

    BOUND{"PVC Bound?"}

    IMPORT{"Importação ou clonagem concluída?"}

    READY{"DataVolume Ready?"}

    DISK["Disco preparado para utilização"]

    A["Investigar CDI e StorageProfile"]
    B["Investigar CSI e StorageClass"]
    C["Investigar importer, imagem e snapshots"]
    D["Investigar condições e eventos do DV"]

    DV --> PVC

    PVC -->|Não| A
    PVC -->|Sim| BOUND

    BOUND -->|Não| B
    BOUND -->|Sim| IMPORT

    IMPORT -->|Não| C
    IMPORT -->|Sim| READY

    READY -->|Não| D
    READY -->|Sim| DISK
```

### 8.2. Comandos iniciais

```bash
oc get dv,pvc,pods -n "$NS"
```

```bash
oc get sc
```

```bash
oc get storageprofile
```

```bash
oc get volumesnapshotclass
```

### 8.3. Consultando as condições dos DataVolumes

```bash
oc get dv -n "$NS" -o json | jq -r '
  .items[]
  | .metadata.name as $name
  | .status.conditions[]?
  | [
      $name,
      .type,
      .status,
      (.reason // "-")
    ]
  | @tsv
'
```

Condições principais:

| Condição | O que verificar |
|---|---|
| `Bound` | Volume associado ao armazenamento |
| `Running` | Operação atualmente em execução |
| `Ready` | Dados preparados para utilização |

### 8.4. Diagnóstico de problemas comuns

| Sintoma | Investigação |
|---|---|
| DataVolume sem PVC | StorageProfile e parâmetros ausentes |
| PVC Pending | CSI, disponibilidade, capacidade ou binding |
| ImportScheduled por tempo excessivo | Recursos de armazenamento disponíveis |
| Importer em ImagePullBackOff | Registry e autenticação |
| Importer em CrashLoopBackOff | Imagem inválida ou corrompida |
| Erro HTTP 401/403 | Secret e autorização |
| Erro TLS | Certificados e ConfigMap de CA |
| Scratch space required | Storage temporário para preparação dos dados |
| Clonagem lenta | Estratégia de cloning e capacidade do backend |
| Disco funcional, mas VM não migrável | AccessMode e compartilhamento do volume |

### 8.5. Validando a combinação RWX Block

```bash
oc get pvc -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,PVC:.metadata.name,CLASS:.spec.storageClassName,ACCESS:.spec.accessModes,MODE:.spec.volumeMode,STATUS:.status.phase'
```

Para os discos de workers HCP que devem ser migráveis, a combinação preferencial será:

```yaml
accessModes:
  - ReadWriteMany

volumeMode: Block
```

Um PVC `Bound` utilizando RWO pode permitir a execução normal de uma VM e ainda comprometer uma manutenção futura.

Por esse motivo, a homologação deve incluir uma migração real.

### 8.6. Validação específica para cache de imagens RHCOS

Caso pretendamos utilizar:

```bash
--root-volume-cache-strategy=PVC
```

Também precisamos homologar:

- Smart cloning.
- Compatibilidade do driver CSI.
- Snapshots, quando utilizados pela estratégia de clonagem.
- Correspondência entre StorageClass e VolumeSnapshotClass.
- Clonagem entre PVCs RWX.
- Tempo de preparação dos novos volumes.

Esse teste pode ser realizado inicialmente com imagens de laboratório antes do provisionamento dos workers RHCOS.

---

## 9. Troubleshooting de scheduling, CPU e memória

### 9.1. Cenário típico

```text
VirtualMachine          Starting
VirtualMachineInstance  Scheduling
virt-launcher           Pending
```

Nesse cenário, o servidor de execução ainda não foi definido.

O primeiro recurso a ser examinado é o Pod `virt-launcher`.

```bash
oc describe pod <virt-launcher> -n "$NS"
```

Exemplo ilustrativo:

```text
Warning  FailedScheduling

0/6 nodes are available:
2 Insufficient memory,
2 Insufficient cpu,
2 node(s) didn't match Pod's node affinity/selector.
```

O evento indica que nenhum servidor atende simultaneamente aos requisitos necessários.

### 9.2. Verificando as restrições efetivas

```bash
oc get pod <virt-launcher> \
  -n "$NS" \
  -o json | jq '{
    nodeSelector: .spec.nodeSelector,
    affinity: .spec.affinity,
    tolerations: .spec.tolerations,
    topologySpreadConstraints: .spec.topologySpreadConstraints
  }'
```

### 9.3. Verificando os recursos solicitados

```bash
oc get pod <virt-launcher> \
  -n "$NS" \
  -o json | jq '
    .spec.containers[]
    | {
        name: .name,
        requests: .resources.requests,
        limits: .resources.limits
      }
  '
```

### 9.4. Possíveis causas de scheduling bloqueado

| Mensagem ou condição | Investigação |
|---|---|
| Insufficient memory | Memória solicitada e overhead da VM |
| Insufficient cpu | CPU requests, proporção de alocação e QoS |
| Node affinity/selector | Labels e seleção dos servidores |
| Untolerated taint | Taints e tolerations |
| Volume node affinity conflict | Restrições de topologia do storage |
| Recurso de bridge indisponível | Infraestrutura de rede e NAD |
| CPU dedicada indisponível | CPU Manager e recursos compatíveis |
| Nenhum destino para migração | Interseção de capacidade, topologia e dispositivos |

### 9.5. Verificando capacidade para contingência

Para fins de homologação, precisamos comprovar que o Management Cluster consegue executar sua carga principal mesmo durante a retirada planejada de um servidor.

Utilize o cálculo estudado anteriormente.

```text
Reserva aproximada de memória =
Quantidade máxima de nodes em drain simultâneo
×
Maior soma de requests de memória de VMs por node
```

Além da memória agregada, confirme que pelo menos um destino consegue acomodar individualmente cada VM que precisará ser migrada.

---

## 10. Troubleshooting de networking

A investigação de rede deve separar os componentes envolvidos em cada caminho de comunicação.

```mermaid
flowchart LR
    GUEST["Sistema operacional convidado"]
    NIC["Interface virtual"]
    BIND["Masquerade ou Bridge"]
    POD["virt-launcher"]
    CNI["OVN ou Multus"]
    HOST["Rede do servidor físico"]
    EXT["Rede externa"]

    GUEST --> NIC
    NIC --> BIND
    BIND --> POD
    POD --> CNI
    CNI --> HOST
    HOST --> EXT
```

### 10.1. Verificar a configuração de rede do Management Cluster

```bash
oc get network.config.openshift.io cluster -o json | jq '{
  networkType: .status.networkType,
  clusterNetwork: .status.clusterNetwork,
  serviceNetwork: .status.serviceNetwork,
  clusterNetworkMTU: .status.clusterNetworkMTU
}'
```

Para nosso projeto HCP, a documentação exige `OVNKubernetes` como CNI padrão do Management Cluster.

```bash
oc get pods -n openshift-ovn-kubernetes -o wide
```

```bash
oc get pods -n openshift-multus -o wide
```

### 10.2. Verificar as interfaces da VM

```bash
oc get vmi "$VM" \
  -n "$NS" \
  -o json | jq '{
    networks: .spec.networks,
    interfaces: .spec.domain.devices.interfaces,
    statusInterfaces: .status.interfaces
  }'
```

### 10.3. Verificar redes adicionais

```bash
oc get net-attach-def -A
```

```bash
oc get net-attach-def vlan120 \
  -n "$NS" \
  -o json | jq -r '.spec.config' | jq
```

### 10.4. Validar a configuração física

```bash
oc get nns

oc get nncp

oc get nnce
```

Para um servidor específico:

```bash
oc get nns worker-2 -o json | jq '
  .status.currentState.interfaces[]
  | select(
      .name == "bond0"
      or .name == "bond1"
      or .name == "br1"
    )
'
```

Se necessário:

```bash
oc debug node/worker-2 -- \
  chroot /host cat /proc/net/bonding/bond1
```

```bash
oc debug node/worker-2 -- \
  chroot /host bridge vlan show
```

### 10.5. Validar o sistema operacional convidado

```bash
virtctl console "$VM" -n "$NS"
```

Dentro da VM:

```bash
ip -br address

ip route

ip link show

cat /etc/resolv.conf
```

### 10.6. Matriz de diagnóstico de rede

| Sintoma | Camada prioritária |
|---|---|
| Interface adicional não aparece | NAD, Multus, configuração da VM |
| Interface aparece sem endereço IP | DHCP ou configuração interna do guest |
| Uma VLAN falha em determinado servidor | Bridge, bond ou switch físico |
| Comunicação funciona somente em um rack | Infraestrutura de rede daquele rack |
| Pod Network funciona, mas VLAN adicional não | Rede secundária |
| Conectividade falha após Live Migration | Configuração do servidor de destino |
| Transferências grandes apresentam falhas | MTU, caminho de rede e encapsulamento |
| Worker RHCOS não alcança API | Publicação dos endpoints, firewall, DNS e rotas |

---

## 11. Revisão importante do planejamento de MTU para HCP

Durante a preparação desta aula, a documentação específica dos pré-requisitos de Hosted Control Planes sobre OpenShift Virtualization 4.22 apresentou uma orientação que merece revisão no nosso projeto.

Nas aulas anteriores, utilizamos MTU 1500 como premissa didática para a rede física.

Entretanto, a documentação de HCP estabelece as seguintes orientações.

| Configuração | Orientação oficial |
|---|---|
| MTU de 9000 ou superior | Recomendado para obter desempenho ideal |
| MTU inferior a 9000 | Pode afetar a latência e o throughput dos Pods hospedados |
| Multiqueue nos NodePools | Habilitar somente com MTU de 9000 ou superior |

A documentação específica também alerta que o MTU do cluster não pode ser alterado como tarefa de pós-instalação no cenário descrito.

### 11.1. Impacto sobre nossa arquitetura

Temos uma infraestrutura com diferentes camadas de encapsulamento.

```mermaid
flowchart TB
    PHYSICAL["Infraestrutura física"]
    MGMT["Overlay do Management Cluster"]
    VM["Interface do worker KubeVirt"]
    HOSTED["Overlay do Hosted Cluster"]
    POD["Pod da aplicação"]

    PHYSICAL --> MGMT
    MGMT --> VM
    VM --> HOSTED
    HOSTED --> POD
```

A utilização de uma infraestrutura preparada para jumbo frames permite acomodar melhor as necessidades dessas camadas.

### 11.2. Decisão de arquitetura para o projeto

Minha recomendação é revisar a premissa de MTU 1500 antes de consolidar o projeto físico definitivo para produção.

A revisão deve envolver:

- Interfaces físicas.
- Bonds.
- Switches de acesso.
- Uplinks entre switches e racks.
- Caminhos utilizados pela infraestrutura de virtualização.
- Configuração de rede adotada na instalação do OpenShift.
- MTU efetivamente disponível nas redes sobrepostas.

Não devemos simplesmente configurar o mesmo valor de 9000 em todas as interfaces virtuais e overlays. Os valores efetivos precisam considerar os mecanismos de encapsulamento.

> **Ponto de atenção para o material das fases anteriores:** MTU 1500 permanece como exemplo funcional de planejamento, mas não corresponde à recomendação de desempenho ideal apresentada pela documentação HCP 4.22. A documentação consultada não classifica todo ambiente com MTU inferior a 9000 como automaticamente não suportado.

Se o Management Cluster já estiver instalado com MTU 1500, registre essa condição como uma decisão de arquitetura pendente de avaliação. Não execute alterações diretas no MTU das interfaces principais utilizando uma NNCP como tentativa de corrigir o desenho do cluster.

---

## 12. Troubleshooting de Live Migration

A Live Migration é uma das melhores formas de testar conjuntamente a infraestrutura de virtualização.

Uma única operação exige que diferentes componentes funcionem corretamente.

```mermaid
flowchart TD
    MIG["Live Migration"]

    MIG --> CPU["Compatibilidade de CPU"]
    MIG --> MEM["Memória disponível"]
    MIG --> STG["Storage compartilhado"]
    MIG --> NET["Rede de migração"]
    MIG --> SCH["Scheduling"]
    MIG --> VM["KubeVirt operacional"]
    MIG --> NAD["Redes adicionais no destino"]
```

### 12.1. Verificar a migrabilidade das VMIs

```bash
oc get vmi -A -o json | jq -r '
  .items[]
  | . as $vmi
  | (
      [
        .status.conditions[]?
        | select(.type == "LiveMigratable")
      ][0]
    ) as $condition
  | [
      $vmi.metadata.namespace,
      $vmi.metadata.name,
      ($vmi.status.nodeName // "-"),
      ($condition.status // "Unknown"),
      ($condition.reason // "-")
    ]
  | @tsv
'
```

Exemplo ilustrativo:

```text
virt-lab   vm-rhel-9     worker-0   True    -
projeto-a  vm-app-01     worker-2   True    -
projeto-b  vm-db-01      worker-4   False   DisksNotLiveMigratable
```

### 12.2. Consultar operações de migração

```bash
oc get vmim -A
```

```bash
oc describe vmim <migration> -n <namespace>
```

```bash
oc get vmi "$VM" \
  -n "$NS" \
  -o json | jq '.status.migrationState'
```

### 12.3. Interpretando o estágio da falha

| Situação | Investigação |
|---|---|
| VM não migrável | AccessModes, dispositivos ou restrições da VM |
| Migração não inicia | Permissões, VMIM e controllers |
| Destino permanece em Scheduling | Capacidade, labels e afinidade |
| Pod de destino não inicializa | Storage, rede e componentes locais |
| Transferência sem progresso | Banda, dirty pages e progressTimeout |
| Migração excede o tempo de conclusão | Carga da VM e completionTimeoutPerGiB |
| Migração concluída com perda persistente de rede | Bridge, VLAN, MTU e servidor de destino |

### 12.4. Critério de homologação

Uma migração deve ser considerada operacionalmente bem-sucedida quando:

- O VMIM apresenta conclusão bem-sucedida.
- A VMI executa no servidor de destino.
- O sistema operacional convidado continua executando.
- Os discos permanecem acessíveis.
- As interfaces adicionais continuam funcionais.
- A aplicação volta a responder dentro do limite de interrupção aceito pelo projeto.
- Os componentes de virtualização permanecem saudáveis.

A documentação alerta sobre interrupção de tráfego na Pod Network durante a migração. Por isso, registre o impacto observado sobre as aplicações.

---

## 13. Coleta de logs dos componentes de virtualização

Uma das principais fontes de diagnóstico são os logs dos Pods responsáveis pela operação da plataforma.

### 13.1. Quais logs consultar?

| Problema | Logs prioritários |
|---|---|
| HCO degradado | HyperConverged Operator |
| Falha de instalação do KubeVirt | virt-operator |
| Problema ao criar VMI ou virt-launcher | virt-controller |
| Problema de execução em determinado servidor | virt-handler |
| Falha de inicialização de uma VM | virt-launcher |
| Importação de imagem | Importer Pod |
| Falha de preparação de volumes | CDI Controller |
| Problema na associação de redes | Multus e componentes relacionados |
| Política de rede física com falha | NMState e NNCE |
| Migração malsucedida | virt-handler de origem e destino, virt-launcher e VMIM |

### 13.2. Logs do virt-controller

Primeiro, identifique os Pods.

```bash
oc get pods -n openshift-cnv | grep virt-controller
```

Depois:

```bash
oc logs <virt-controller-pod> \
  -n openshift-cnv \
  --since=30m \
  --timestamps
```

### 13.3. Logs do virt-handler

Identifique o componente que executa no servidor afetado.

```bash
oc get pods -n openshift-cnv \
  --field-selector spec.nodeName=worker-2 \
  -o wide
```

Consulte os logs:

```bash
oc logs <virt-handler-pod> \
  -n openshift-cnv \
  --since=30m \
  --timestamps
```

### 13.4. Logs do virt-launcher

```bash
oc logs <virt-launcher-pod> \
  -n "$NS" \
  -c compute \
  --since=30m \
  --timestamps
```

Quando houver reinicialização do container:

```bash
oc logs <virt-launcher-pod> \
  -n "$NS" \
  -c compute \
  --previous \
  --timestamps
```

### 13.5. Logs de todos os containers

Para um Pod com múltiplos containers:

```bash
oc logs <nome-do-pod> \
  -n <namespace> \
  --all-containers=true \
  --since=30m \
  --timestamps
```

### 13.6. Retenção dos logs

A documentação do OpenShift Virtualization 4.22 apresenta uma limitação importante.

Os logs locais do Pod existem enquanto o próprio Pod existe.

Se um container reiniciar dentro do mesmo Pod, ainda pode ser possível recuperar os logs anteriores utilizando `--previous`.

Entretanto, quando o Pod é substituído, esses logs locais deixam de estar disponíveis pelo mesmo mecanismo.

Isso é particularmente relevante durante:

- Live Migration.
- Reinicialização de VMs.
- Substituição de Pods.
- Atualizações de Operators.
- Recuperação de falhas físicas.

> **Recomendação para produção:** utilize uma infraestrutura de logs agregados com retenção adequada. Ela será essencial para correlacionar incidentes envolvendo diversos servidores físicos, migrações e Hosted Clusters.

---

## 14. Coleta de evidências com must-gather

O `must-gather` é uma das ferramentas fundamentais para investigação de problemas complexos e abertura de chamados de suporte com a Red Hat.

O OpenShift Virtualization possui uma imagem específica de coleta.

### 14.1. Must-gather convencional do OpenShift

```bash
oc adm must-gather
```

Essa coleta utiliza a imagem padrão do OpenShift e reúne informações do cluster, incluindo definições de recursos e logs dos serviços.

Por padrão, o resultado é gravado em um diretório local com nome iniciado por:

```text
must-gather.local
```

### 14.2. Must-gather específico do OpenShift Virtualization 4.22

A documentação específica do OpenShift Virtualization 4.22 apresenta o seguinte comando.

```bash
oc adm must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.22.19 \
  -- /usr/bin/gather
```

A coleta padrão dessa imagem inclui informações relacionadas a:

- Namespaces dos Operators de virtualização.
- Objetos subordinados aos componentes da plataforma.
- CRDs do OpenShift Virtualization.
- Namespaces contendo máquinas virtuais.
- Definições básicas das VMs.

A tag `v4.22.19` corresponde ao exemplo disponível na documentação específica consultada. A documentação geral do OpenShift 4.22 apresenta também um exemplo com uma revisão anterior, `v4.22.9`.

Em ambiente real, confirme a revisão aplicável à instalação e a disponibilidade da imagem no registry ou mirror utilizado.

### 14.3. Coleta detalhada de uma VM específica

Considere um incidente relacionado à VM:

```text
Namespace: virt-lab
VM: vm-rhel-9
```

A documentação disponibiliza uma opção para coleta detalhada.

```bash
oc adm must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.22.19 \
  -- NS=virt-lab VM=vm-rhel-9 \
  /usr/bin/gather --vms_details
```

| Parâmetro | Finalidade |
|---|---|
| `NS` | Namespace da VM |
| `VM` | Nome da máquina virtual |
| `--vms_details` | Informações detalhadas sobre a VM |

O namespace é obrigatório quando a variável `VM` é utilizada.

Esse procedimento é particularmente interessante quando uma VM apresenta problemas e precisamos obter informações mais detalhadas sobre sua configuração.

### 14.4. Coleta para problemas de imagens

```bash
oc adm must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.22.19 \
  -- /usr/bin/gather --images
```

Essa opção inclui informações sobre imagens, ImageStreams e ImageStreamTags.

Pode ser útil durante a investigação de problemas relacionados às imagens disponibilizadas para criação de VMs.

### 14.5. Coleta de InstanceTypes

```bash
oc adm must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.22.19 \
  -- /usr/bin/gather --instancetypes
```

### 14.6. Coleta combinada do OpenShift e da virtualização

A documentação geral do OpenShift Container Platform permite combinar a coleta padrão do cluster com imagens específicas de produtos.

Exemplo utilizando a revisão apresentada na documentação específica de virtualização:

```bash
oc adm must-gather \
  --image-stream=openshift/must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.22.19
```

Essa combinação é interessante quando a investigação envolve simultaneamente a virtualização e a infraestrutura do Management Cluster.

### 14.7. Coleta abrangente dos Operators

A documentação também apresenta:

```bash
oc adm must-gather --all-images
```

Essa opção solicita a coleta utilizando as imagens disponibilizadas pelos Operators e produtos do cluster.

Em ambientes extensos, avalie previamente o impacto da coleta e a quantidade de dados produzidos.

A documentação da imagem específica do OpenShift Virtualization informa que o número padrão de processos paralelos de coleta é cinco e desaconselha aumentar esse valor devido ao consumo adicional de recursos.

### 14.8. Qual coleta utilizar?

| Cenário | Coleta recomendada inicialmente |
|---|---|
| Falha geral do OpenShift | Must-gather padrão |
| HCO degradado | Must-gather de virtualização |
| VM específica não inicializa | Coleta detalhada da VM |
| Problema de importação | Virtualização e informações de imagens |
| Problema de Live Migration | Virtualização e infraestrutura do cluster |
| Problema envolvendo vários Operators | Coleta combinada ou abrangente conforme necessidade |
| Incidente envolvendo HCP e virtualização | Evidências do Management Cluster e da camada HCP correspondente |

A coleta específica dos componentes do HyperShift será estudada nas fases dedicadas à operação dos Hosted Clusters.

---

## 15. Construindo um pacote de evidências para suporte

Além do must-gather, é muito útil apresentar uma descrição objetiva do incidente.

### 15.1. Informações mínimas

| Informação | Exemplo ilustrativo |
|---|---|
| Management Cluster | mgmt-01 |
| OpenShift | 4.22.z |
| OpenShift Virtualization | 4.22.z |
| Hosted Cluster afetado | hc-prod-01 |
| NodePool | hc-prod-01-workers |
| VM afetada | worker-vm-02 |
| Namespace | Namespace efetivo da VM |
| Node físico | worker-2 |
| Rack | rack-b |
| StorageClass | storage-virt |
| AccessMode | RWX |
| VolumeMode | Block |
| Horário da ocorrência | Data e horário com timezone |
| Última alteração | Atualização de firmware |
| Sintoma | Live Migration não conclui |
| Impacto | Manutenção do servidor bloqueada |

### 15.2. Exemplo de coleta complementar

Os comandos abaixo representam um procedimento administrativo de exemplo para registrar as evidências de uma VM específica no terminal de administração.

```bash
NS=virt-lab
VM=vm-rhel-9

DIR="evidencias-${VM}-$(date -u +%Y%m%dT%H%M%SZ)"

mkdir -p "$DIR"
```

Registrar a versão:

```bash
oc version > "$DIR/oc-version.txt"

oc get clusterversion -o yaml \
  > "$DIR/clusterversion.yaml"
```

Registrar a saúde do cluster:

```bash
oc get co -o wide \
  > "$DIR/clusteroperators.txt"

oc get nodes -o wide \
  > "$DIR/nodes.txt"

oc get mcp \
  > "$DIR/machineconfigpools.txt"
```

Registrar os recursos de virtualização:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv -o yaml \
  > "$DIR/hyperconverged.yaml"

oc get pods -n openshift-cnv -o wide \
  > "$DIR/virtualization-pods.txt"
```

Registrar a VM e sua instância:

```bash
oc get vm "$VM" -n "$NS" -o yaml \
  > "$DIR/vm.yaml"

oc get vmi "$VM" -n "$NS" -o yaml \
  > "$DIR/vmi.yaml"

oc describe vmi "$VM" -n "$NS" \
  > "$DIR/vmi-describe.txt"
```

Registrar as dependências:

```bash
oc get dv,pvc,pods -n "$NS" -o wide \
  > "$DIR/resources.txt"

oc get vmim -n "$NS" -o yaml \
  > "$DIR/migrations.yaml"

oc get events -n "$NS" \
  --sort-by=.metadata.creationTimestamp \
  > "$DIR/events.txt"
```

Essa coleta complementar facilita a análise inicial, mas não substitui o must-gather solicitado pelo suporte.

> **Segurança das evidências:** manifests e logs podem conter informações internas, endereços IP, identificadores e dados sensíveis, inclusive configurações de inicialização de VMs. Revise o conteúdo antes de compartilhá-lo e preserve as evidências em armazenamento de acesso controlado. Não inclua pull secrets, kubeconfigs ou credenciais em repositórios públicos de documentação.

---

## 16. Cenários integrados de troubleshooting

Vamos consolidar os conhecimentos adquiridos na Fase 3 utilizando situações semelhantes às que poderemos encontrar em produção.

### 16.1. Cenário A — Nenhuma nova máquina virtual inicia

Sintomas:

```text
VMs existentes                     Running
Novas VMs                          Starting
Novos DataVolumes                  Pending
PVCs de novas VMs                  Inexistentes
```

#### Investigação

```bash
oc get dv -A

oc get storageprofile

oc get sc

oc get pods -n openshift-cnv | grep cdi
```

Verifique os eventos de um DataVolume afetado.

```bash
oc describe dv <datavolume> -n <namespace>
```

#### Hipótese inicial

Problema compartilhado relacionado ao CDI ou à determinação das características de armazenamento.

O funcionamento das VMs existentes sugere que o problema pode estar concentrado no processo de provisionamento.

---

### 16.2. Cenário B — Todas as VMs de um servidor apresentam problemas

Sintomas:

```text
worker-0   VMs operacionais
worker-1   VMs operacionais
worker-2   VMs com problemas
worker-3   VMs operacionais
worker-4   VMs operacionais
worker-5   VMs operacionais
```

#### Investigação

```bash
oc describe node worker-2
```

```bash
oc get pods -n openshift-cnv \
  --field-selector spec.nodeName=worker-2
```

```bash
oc get nns worker-2 -o yaml
```

```bash
oc adm top node worker-2
```

Analise:

- Estado do virt-handler.
- Condições do servidor.
- Configuração física de rede.
- Acesso ao backend de armazenamento.
- Consumo de CPU e memória.
- Eventos associados aos Pods do servidor.
- Saúde do hardware pelo BMC.

#### Hipótese inicial

Dependência compartilhada do servidor físico.

Antes de reiniciar individualmente as VMs, precisamos investigar o componente comum a todas elas.

---

### 16.3. Cenário C — As VMs funcionam, mas o upgrade do Management Cluster não avança

Sintomas:

```text
MachineConfigPool worker     Updating
Servidor físico              SchedulingDisabled
Live Migration               Pending
VM                           Running
```

#### Investigação

```bash
oc get mcp

oc get vmim -A

oc get vmi -A -o wide

oc get pdb -A
```

Consulte a condição de migrabilidade de cada VM envolvida.

```bash
oc get vmi <vm> \
  -n <namespace> \
  -o json | jq '
    .status.conditions[]
    | select(.type == "LiveMigratable")
  '
```

#### Possíveis causas

- PVC RWO.
- VM com dispositivo passthrough.
- EvictionStrategy incompatível com a capacidade de migração.
- Memória insuficiente nos destinos.
- Restrições de afinidade.
- PDB impedindo a retirada de outro workload.
- Rede adicional indisponível no destino.

O fato de a VM estar executando normalmente pode coexistir com a incapacidade de realizar sua manutenção.

---

### 16.4. Cenário D — Worker virtual está Running, mas o Hosted Cluster apresenta NotReady

Sintomas no Management Cluster:

```text
VirtualMachine          Running
VirtualMachineInstance  Running
virt-launcher           Running
```

Sintomas no Hosted Cluster:

```text
Node RHCOS              NotReady
```

#### Investigação

Primeiro, examine a infraestrutura virtual:

```bash
oc get vmi <vm> -n <namespace> -o yaml
```

```bash
oc describe pod <virt-launcher> -n <namespace>
```

Depois, acesse o console:

```bash
virtctl console <vm> -n <namespace>
```

As próximas verificações deverão considerar:

- Boot do sistema operacional.
- Configuração de rede do RHCOS.
- Endereçamento IP.
- Resolução de nomes.
- Acesso ao endpoint da API.
- Ignition.
- Kubelet.
- Comunicação com o Hosted Control Plane.

Esse cenário demonstra o limite entre o diagnóstico da plataforma de virtualização e o diagnóstico do Hosted Cluster.

Durante a Fase 4, aprofundaremos o acompanhamento do processo de criação e registro desses workers.

---

## 17. Homologação prática da infraestrutura de virtualização

Uma instalação saudável do OpenShift Virtualization não é suficiente, isoladamente, para homologar o ambiente para HCP.

Precisamos comprovar que as operações necessárias à sustentação dos Hosted Clusters funcionam de ponta a ponta.

Recomendo estruturar a homologação em oito testes.

### Teste 01 — Saúde da plataforma

**Objetivo:** confirmar que os componentes estão instalados e reconciliados.

Execução:

```bash
oc get co

oc get mcp

oc get csv -n openshift-cnv

oc get hyperconverged -n openshift-cnv

oc get pods -n openshift-cnv -o wide
```

Critérios de aprovação:

- HCO disponível e reconciliado.
- Ausência de degradações relevantes.
- Componentes nos servidores previstos.
- Virt-handler operacional em todos os servidores elegíveis.

---

### Teste 02 — Provisionamento de disco persistente

**Objetivo:** validar a integração entre CDI, StorageProfile, PVC e CSI.

Utilize um DataVolume de laboratório com imagem autorizada e a StorageClass planejada para virtualização.

Critérios de aprovação:

- PVC criado.
- Volume provisionado.
- DataVolume em `Succeeded`.
- Disco preparado corretamente.
- Combinação RWX Block atendida quando prevista pelo projeto.

---

### Teste 03 — Clonagem de disco

**Objetivo:** validar a capacidade necessária para acelerar o provisionamento de workers virtuais.

Utilize um PVC de referência desligado e preparado conforme o procedimento da Aula 05.

Critérios de aprovação:

- Clone criado com sucesso.
- Volume de destino independente.
- Inicialização da VM a partir do clone.
- Estratégia de clonagem identificada.
- Tempo de provisionamento registrado.
- Compatibilidade com smart cloning confirmada quando o cache HCP estiver previsto.

---

### Teste 04 — Ciclo de vida da VM

**Objetivo:** validar as operações administrativas básicas.

```bash
virtctl start vm-rhel-9 -n virt-lab

virtctl console vm-rhel-9 -n virt-lab

virtctl stop vm-rhel-9 -n virt-lab

virtctl start vm-rhel-9 -n virt-lab

virtctl restart vm-rhel-9 -n virt-lab
```

Execute os comandos individualmente, aguardando a conclusão de cada operação.

Critérios de aprovação:

- Inicialização bem-sucedida.
- Acesso ao console.
- Encerramento controlado.
- Reinicialização.
- Persistência dos dados de teste no disco.
- Comportamento compatível com a RunStrategy configurada.

---

### Teste 05 — Conectividade de rede

**Objetivo:** validar os caminhos de comunicação necessários.

Testar:

- Comunicação da VM com a Pod Network.
- Resolução DNS.
- Comunicação com serviços internos.
- Acesso aos destinos externos autorizados.
- VLANs adicionais, quando utilizadas.
- Endereçamento e rotas.
- Comportamento do MTU.

Repita os testes nos diferentes servidores e racks destinados à virtualização.

---

### Teste 06 — Live Migration entre servidores e racks

**Objetivo:** validar a mobilidade das VMs.

Utilize a VM de laboratório com disco persistente compartilhado.

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachineInstanceMigration
metadata:
  name: homologacao-migracao-01
  namespace: virt-lab
spec:
  vmiName: vm-rhel-9
```

```bash
oc create -f homologacao-migracao-01.yaml
```

Acompanhe:

```bash
oc get vmim -n virt-lab -w
```

```bash
oc get vmi vm-rhel-9 -n virt-lab -o wide
```

Critérios de aprovação:

- Migração concluída com sucesso.
- Origem e destino identificados.
- Continuidade da execução do guest.
- Persistência dos dados.
- Conectividade após a migração.
- Impacto de rede dentro dos limites definidos pelo projeto.

No laboratório com três racks, procure obter evidências reais para os diferentes caminhos.

| Origem | Destino | Resultado |
|---|---|---|
| Rack A | Rack B | A validar |
| Rack A | Rack C | A validar |
| Rack B | Rack C | A validar |
| Rack C | Rack A | A validar |

A criação de um VMIM simples não determina por si só o servidor de destino. Registre os destinos efetivamente selecionados e planeje os testes adicionais de placement quando necessário.

---

### Teste 07 — Manutenção planejada de servidor

**Objetivo:** comprovar que a infraestrutura consegue ser mantida sem interromper indevidamente os workloads.

Em um servidor piloto, após executar as verificações da Aula 09:

```bash
oc adm cordon worker-0
```

```bash
oc adm drain worker-0 \
  --ignore-daemonsets \
  --dry-run=true
```

Depois de analisar os recursos e impedimentos:

```bash
oc adm drain worker-0 \
  --ignore-daemonsets \
  --timeout=45m
```

O timeout de 45 minutos permanece como valor ilustrativo do laboratório.

Valide as VMs nos destinos e o estado do servidor.

Após a conclusão da manutenção e das verificações de retorno:

```bash
oc adm uncordon worker-0
```

Critérios de aprovação:

- Drain concluído sem intervenções destrutivas.
- VMs migráveis realocadas.
- Workloads não migráveis tratados conforme planejamento.
- Capacidade dos destinos suficiente.
- Retorno saudável do servidor.
- Rede e storage funcionais após o retorno.

---

### Teste 08 — Coleta de evidências

**Objetivo:** garantir que a equipe consegue obter informações para suporte antes da entrada em produção.

Validar:

- Permissões para consultar VMs e VMIs.
- Acesso aos logs do virt-handler.
- Acesso aos logs do virt-launcher.
- Acesso ao console das VMs.
- Execução do must-gather convencional.
- Execução do must-gather de virtualização.
- Disponibilidade das imagens de coleta em ambientes disconnected.
- Espaço em disco no servidor administrativo.
- Retenção centralizada de logs.

---

## 18. Pré-requisitos específicos para iniciar a implantação de HCP

Esta seção utiliza os requisitos apresentados pela documentação oficial do OpenShift Container Platform 4.22 para Hosted Control Planes sobre OpenShift Virtualization.

Precisamos distinguir a homologação da plataforma de virtualização dos pré-requisitos adicionais para criação do primeiro Hosted Cluster.

### 18.1. Matriz de requisitos

| Requisito | Condição para nosso projeto |
|---|---|
| Management Cluster OpenShift | 4.22 |
| OpenShift Virtualization | 4.22 |
| Infraestrutura | Bare metal on-premises |
| CNI padrão | OVN-Kubernetes |
| StorageClass padrão | Configurada |
| Storage compartilhado | RWX para Live Migration |
| Armazenamento do etcd hospedado | Dispositivos rápidos e adequados aos requisitos de latência |
| Wildcard routes | Habilitadas |
| Load Balancer | Configurado |
| MetalLB | Preparado para o cenário KubeVirt |
| Pull secret | Válido para o repositório de releases |
| CLI `hcp` | Instalada |
| Multicluster Engine | Instalado e com cluster gerenciado |
| Firewall | Comunicação necessária permitida |
| MTU | Recomendação de 9000 ou superior para desempenho ideal |
| Nome do Hosted Cluster | Único no cluster de gerenciamento |

A documentação estabelece como requisito mínimo genérico OpenShift e OpenShift Virtualization 4.14 ou posteriores. Nosso projeto continua utilizando exclusivamente a versão de referência 4.22.

A combinação exata de versões compatíveis de MCE, HyperShift e demais componentes será validada na Fase 4.

---

## 19. Validações adicionais do Management Cluster para HCP

### 19.1. Validar a StorageClass padrão do cluster

Na Aula 04, estudamos a diferença entre a StorageClass padrão do OpenShift e a `virt-default`.

O documento específico de pré-requisitos para HCP exige uma StorageClass padrão do Management Cluster.

Portanto, verifique explicitamente a annotation padrão do Kubernetes.

```bash
oc get sc -o json | jq -r '
  .items[]
  | select(
      .metadata.annotations[
        "storageclass.kubernetes.io/is-default-class"
      ] == "true"
    )
  | .metadata.name
'
```

Verifique separadamente a classe padrão de virtualização:

```bash
oc get sc -o json | jq -r '
  .items[]
  | select(
      .metadata.annotations[
        "storageclass.kubevirt.io/is-default-virt-class"
      ] == "true"
    )
  | .metadata.name
'
```

A existência da `virt-default` não deve ser utilizada como única evidência do atendimento ao requisito específico de StorageClass padrão do HCP.

### 19.2. Validar o planejamento de storage do etcd

A documentação orienta disponibilizar dispositivos rápidos e dedicados para atender às necessidades de latência das instâncias de etcd dos Hosted Control Planes.

Também apresenta a possibilidade de utilizar uma StorageClass local baseada em LVM para os Pods de etcd hospedados.

Durante a homologação, confirme:

- Onde os Pods de etcd serão executados.
- Qual StorageClass será utilizada.
- Que caminhos físicos atendem aos volumes.
- Se existe competição com discos das VMs.
- Como os domínios de falha serão tratados.
- Se há capacidade para múltiplas instâncias de etcd.

O detalhamento da arquitetura de persistência do control plane será retomado na Fase 4.

### 19.3. Validar wildcard routes

A documentação de HCP exige que o Management Cluster permita wildcard routes.

Consulte:

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o json | jq '.spec.routeAdmission'
```

A configuração esperada inclui:

```yaml
routeAdmission:
  wildcardPolicy: WildcardsAllowed
```

Essa configuração influencia o comportamento de admissão de Routes pelo IngressController.

Ela deve ser avaliada antes da criação dos Hosted Clusters, especialmente quando o Management Cluster também hospeda aplicações de outras equipes.

Neste momento, a recomendação é registrar o estado encontrado. A aplicação da configuração necessária será incorporada ao procedimento de preparação da Fase 4.

### 19.4. Validar o planejamento de MetalLB

A documentação de implantação de Hosted Control Planes sobre KubeVirt inclui a preparação de MetalLB entre os requisitos da arquitetura.

Precisaremos planejar:

- Endereços disponíveis para serviços LoadBalancer.
- Separação entre VIPs do Management Cluster e endereços dos Hosted Clusters.
- Roteamento ou anúncio desses endereços.
- Resolução DNS.
- Regras de firewall.
- Capacidade para expansão de múltiplos Hosted Clusters.

A configuração mínima necessária para provisionamento será estudada na Fase 4.

O aprofundamento dos fluxos de networking, publicação de Services e Ingress ocorrerá na Fase 5.

### 19.5. Validar firewall e conectividade

A documentação específica de HCP sobre OpenShift Virtualization destaca os seguintes pontos.

| Comunicação | Requisito |
|---|---|
| API Kubernetes | Porta padrão TCP 6443, quando não alterada |
| API publicada por NodePort | Porta efetivamente atribuída ao Service |
| API publicada por MetalLB | Acesso à faixa de IPs utilizada pelos LoadBalancers |
| Ignition publicado por NodePort | Liberação da porta correspondente |
| OAuth publicado por NodePort | Liberação da porta correspondente |
| Konnectivity Agent | Saída para o endereço da API na porta configurada |
| Aplicações | Portas exigidas pelos workloads |

Os endpoints e portas definitivos dependerão da estratégia de publicação selecionada para cada Hosted Cluster.

Não devemos simplesmente replicar todas as regras de firewall do Management Cluster para os Hosted Clusters.

### 19.6. Validar o registro do cluster no MCE

Após a instalação e preparação do Multicluster Engine, a documentação orienta verificar o cluster local.

```bash
oc get managedclusters local-cluster
```

O `local-cluster` é importado automaticamente conforme o modelo descrito pela documentação.

Essa validação pertence à preparação da Fase 4 e ainda não precisa estar concluída para considerar a camada de virtualização homologada.

### 19.7. Convenções de nomes e namespaces

A documentação também estabelece algumas restrições relevantes para nosso planejamento.

- Cada Hosted Cluster deve possuir um nome único no cluster de gerenciamento.
- Não utilizar `clusters` como nome de um Hosted Cluster.
- Não criar o Hosted Cluster no namespace correspondente a um cluster gerenciado pelo MCE.

Essas restrições devem ser incorporadas ao futuro padrão de provisionamento e GitOps.

---

## 20. Checklist final de homologação da Fase 3

Este será nosso checklist consolidado para avaliar a infraestrutura antes de iniciar o provisionamento dos Hosted Clusters.

### 20.1. Management Cluster

- [ ] OpenShift Container Platform 4.22 instalado.
- [ ] Infraestrutura bare metal validada.
- [ ] Todos os nodes necessários em estado Ready.
- [ ] ClusterOperators saudáveis.
- [ ] MachineConfigPools atualizados.
- [ ] DNS e NTP operacionais.
- [ ] Acesso ao BMC de todos os servidores.
- [ ] Failure domains identificados.
- [ ] Labels de topologia verificadas.
- [ ] Capacidade física documentada.

### 20.2. OpenShift Virtualization

- [ ] OpenShift Virtualization 4.22 instalado.
- [ ] Subscription operacional.
- [ ] CSV em Succeeded.
- [ ] HyperConverged disponível.
- [ ] ReconcileComplete=True.
- [ ] Degraded=False.
- [ ] Progressing=False em operação estável.
- [ ] Upgradeable=True.
- [ ] Placement de infraestrutura validado.
- [ ] Placement dos workloads validado.
- [ ] Virt-handler disponível em todos os servidores elegíveis.
- [ ] Acesso administrativo por `oc` e `virtctl`.

### 20.3. Máquinas virtuais

- [ ] Criação de VM funcional.
- [ ] Criação de VMI funcional.
- [ ] Inicialização do virt-launcher validada.
- [ ] Console serial acessível.
- [ ] Inicialização, desligamento e reinicialização testados.
- [ ] Persistência dos discos validada.
- [ ] Estratégias de execução conhecidas.
- [ ] Relações entre recursos identificadas.

### 20.4. Storage e CDI

- [ ] Driver CSI compatível com a solução.
- [ ] StorageClass padrão do Management Cluster configurada.
- [ ] Virt-default configurada quando necessária.
- [ ] StorageProfiles verificados.
- [ ] RWX homologado.
- [ ] Block homologado.
- [ ] RWX e Block homologados simultaneamente, quando adotados.
- [ ] Importação de imagens funcional.
- [ ] Clonagem de PVCs funcional.
- [ ] VolumeSnapshotClass compatível quando aplicável.
- [ ] Smart cloning validado quando o cache HCP estiver previsto.
- [ ] Capacidade de armazenamento dimensionada.
- [ ] Latência e desempenho avaliados.
- [ ] Armazenamento do etcd planejado.

### 20.5. Networking

- [ ] OVN-Kubernetes como CNI padrão.
- [ ] Pod Network funcional nas VMs.
- [ ] Resolução DNS funcional dentro do guest.
- [ ] Conectividade com destinos necessários.
- [ ] MTU revisado conforme recomendações de HCP.
- [ ] Avaliação da restrição de multiqueue concluída.
- [ ] NMState operacional quando utilizado.
- [ ] Bonds e bridges validados nos servidores selecionados.
- [ ] NNCPs e NNCEs saudáveis.
- [ ] NADs funcionais quando utilizadas.
- [ ] VLANs disponíveis em todos os destinos previstos.
- [ ] Redundância dos links físicos homologada.

### 20.6. Scheduling e capacidade

- [ ] CPU física e lógica inventariadas.
- [ ] Requests efetivos do virt-launcher conhecidos.
- [ ] Overhead de memória considerado.
- [ ] Configuração de CPU overcommit identificada.
- [ ] Política de memory overcommit definida.
- [ ] CPU Manager validado quando necessário.
- [ ] Seletores de nodes configurados.
- [ ] Restrições de afinidade conhecidas.
- [ ] Capacidade de contingência N+1 avaliada.
- [ ] Impacto da perda de rack calculado.
- [ ] Capacidade individual de destinos verificada.

### 20.7. Live Migration e manutenção

- [ ] Condição LiveMigratable validada nas VMs de teste.
- [ ] Migrações manuais realizadas.
- [ ] Migrações entre racks homologadas.
- [ ] Persistência dos discos após migração comprovada.
- [ ] Conectividade após migração validada.
- [ ] Impacto transitório de rede registrado.
- [ ] Estratégias de eviction revisadas.
- [ ] Capacidade de migrações simultâneas avaliada.
- [ ] Procedimento de cordon e drain homologado.
- [ ] Retorno do servidor após manutenção validado.
- [ ] Estratégia para futuras VMs não migráveis definida.

### 20.8. Operação e suporte

- [ ] Monitoramento da infraestrutura disponível.
- [ ] Logs dos componentes acessíveis.
- [ ] Retenção centralizada de logs planejada.
- [ ] Must-gather convencional testado.
- [ ] Must-gather de virtualização testado.
- [ ] Procedimento de coleta de evidências documentado.
- [ ] Procedimentos de manutenção documentados.
- [ ] Configurações relevantes versionadas.
- [ ] Responsabilidades operacionais definidas.

---

## 21. Critérios de decisão para avançar à Fase 4

Nem todos os itens do checklist possuem a mesma criticidade.

Para evitar que a homologação se transforme em um processo interminável, recomendo classificar os resultados em três grupos.

### 21.1. Bloqueadores para a implantação inicial

| Condição | Motivo |
|---|---|
| Management Cluster degradado | A infraestrutura principal ainda não está estável |
| HCO ou KubeVirt indisponível | Provisionamento e execução de VMs comprometidos |
| CDI incapaz de preparar os discos necessários | Workers podem não ser provisionados |
| Ausência de StorageClass padrão | Pré-requisito documentado do HCP |
| Rede padrão das VMs sem conectividade | Workers podem não alcançar seus serviços |
| CNI diferente do requisito documentado | Incompatibilidade com a arquitetura planejada |
| Ausência de capacidade para criar os workers | Provisionamento bloqueado |
| Falta de recursos de hardware necessários à virtualização | Execução das VMs comprometida |

### 21.2. Bloqueadores para nossa proposta de produção com alta disponibilidade

| Condição | Impacto |
|---|---|
| Storage sem RWX para os workers migráveis | Manutenções e upgrades comprometidos |
| Live Migration não homologada | Ausência de comprovação da mobilidade das VMs |
| Servidores com configurações inconsistentes de rede | Risco de falha após migração |
| Ausência de capacidade de contingência | Dificuldade de manutenção e recuperação |
| Distribuição física inadequada | Risco de indisponibilidade simultânea |
| Storage de etcd sem avaliação de desempenho | Risco para os control planes |
| Estratégia indefinida para VMs não migráveis | Risco de interrupção não coordenada |

### 21.3. Recursos que podem ser aprofundados posteriormente

| Recurso | Momento recomendado |
|---|---|
| CPU pinning avançado | Conforme necessidade de desempenho |
| NUMA tuning | Workloads especializados |
| Huge Pages | Quando houver demanda técnica |
| Memory overcommit | Após estabelecer baseline de utilização |
| Post-copy | Após identificar problemas específicos de convergência |
| Rede dedicada de Live Migration | Avaliar conforme volume de migrações e capacidade |
| Descheduler avançado | Após observar a distribuição real dos NodePools |
| Boot sources personalizadas | Conforme necessidade de VMs convencionais |
| Node Maintenance Operator | Conforme estratégia de automação operacional |
| SR-IOV e GPU passthrough | Projetos com requisitos específicos |

Essa classificação é uma recomendação de projeto para nosso ambiente. Ela diferencia os pré-requisitos oficiais dos critérios adicionais de aceitação que escolhemos para produção.

---

## 22. Arquitetura consolidada ao final da Fase 3

Neste momento, já possuímos o conhecimento necessário para compreender a seguinte infraestrutura.

```mermaid
flowchart TB
    subgraph PHYSICAL["Infraestrutura física"]
        R1["Rack A<br/>2 workers"]
        R2["Rack B<br/>2 workers"]
        R3["Rack C<br/>2 workers"]

        NET["Switches e VLANs"]
        STORAGE["Storage compartilhado"]
    end

    subgraph MGMT["Management Cluster — OCP 4.22"]

        subgraph INFRA["Infraestrutura e gerenciamento"]
            HCO["HyperConverged Operator"]
            KV["KubeVirt"]
            CDI["CDI"]
            NM["NMState"]
            OVN["OVN-Kubernetes"]
            MULTUS["Multus"]
        end

        subgraph VIRT["Camada de virtualização"]
            VM1["VirtualMachine"]
            VMI1["VirtualMachineInstance"]
            POD1["virt-launcher"]

            VM1 --> VMI1
            VMI1 --> POD1
        end

        subgraph DISKS["Armazenamento virtual"]
            DV["DataVolume"]
            PVC["PVC RWX Block"]
            CSI["CSI"]

            DV --> PVC
            PVC --> CSI
        end

        subgraph NETWORK["Rede virtual"]
            MASQ["Masquerade"]
            NAD["NAD"]
            BR["Linux bridge"]

            NAD --> BR
        end

        HCO --> KV
        HCO --> CDI

        KV --> VM1
        CDI --> DV

        POD1 --> PVC
        POD1 --> MASQ
        POD1 --> NAD

        OVN --> MASQ
        MULTUS --> NAD
        NM --> BR
    end

    MGMT --- R1
    MGMT --- R2
    MGMT --- R3

    CSI --> STORAGE
    BR --> NET

    subgraph NEXT["Próxima fase"]
        MCE["Multicluster Engine"]
        HS["HyperShift"]
        NODEPOOL["NodePools"]
        HC["Hosted Clusters"]

        MCE --> HS
        HS --> HC
        HS --> NODEPOOL
    end

    NODEPOOL -.->|"Provisionamento futuro"| VM1

    style NEXT fill:#dbeafe,stroke:#2563eb,color:#000
```

O próximo passo será compreender como o HyperShift utiliza toda essa infraestrutura para criar, configurar e administrar os workers dos Hosted Clusters.

Ainda não podemos declarar um ambiente real homologado. Os comandos e testes apresentados são procedimentos de referência e precisam ser executados na infraestrutura efetiva.

---

## 23. Encerramento da Fase 3

Concluímos o roteiro revisado de dez aulas sobre OpenShift Virtualization.

| Aula | Assunto | Conteúdo |
|---|---|---|
| [01](#aula-01) | Arquitetura do OpenShift Virtualization, KubeVirt e HCO | ✅ Apresentado |
| [02](#aula-02) | Instalação e configuração do OpenShift Virtualization | ✅ Apresentado |
| [03](#aula-03) | Ciclo de vida e administração de máquinas virtuais | ✅ Apresentado |
| [04](#aula-04) | Arquitetura de armazenamento para Virtualization e HCP | ✅ Apresentado |
| [05](#aula-05) | CDI, DataVolumes e provisionamento de discos | ✅ Apresentado |
| [06](#aula-06) | Rede das VMs, OVN-Kubernetes e Multus | ✅ Apresentado |
| [07](#aula-07) | NMState, bridges, bonds, VLANs e NADs | ✅ Apresentado |
| [08](#aula-08) | Scheduling, CPU, memória e distribuição das VMs | ✅ Apresentado |
| [09](#aula-09) | Live Migration, eviction e manutenção dos servidores | ✅ Apresentado |
| [10](#aula-10) | Troubleshooting e homologação para HCP | ✅ Apresentado |

### 23.1. Avaliação do conhecimento adquirido

Considerando o objetivo original do nosso treinamento, acredito que atingimos uma profundidade adequada para avançar.

Você possui agora uma base conceitual e operacional para:

- Instalar OpenShift Virtualization.
- Administrar seus principais componentes.
- Compreender o ciclo de vida das VMs.
- Avaliar soluções de armazenamento.
- Preparar redes físicas e virtuais.
- Planejar capacidade computacional.
- Administrar migrações e manutenções.
- Identificar problemas nas diferentes camadas de virtualização.
- Coletar evidências para investigação e suporte.
- Avaliar a preparação da infraestrutura para HCP.

A consolidação prática desses conhecimentos dependerá da execução dos laboratórios e dos testes de homologação.

Não considero necessário ampliar a Fase 3 com novas aulas sobre detalhes internos de QEMU, libvirt, personalização avançada de VMs ou otimizações especializadas neste momento.

Podemos aprofundar esses assuntos futuramente quando um cenário real justificar a investigação.

---

## 24. Próxima fase — HyperShift e provisionamento de Hosted Clusters

**Podemos avançar para a Fase 4.**

Essa será a fase central do treinamento, pois passaremos a utilizar diretamente a infraestrutura construída nas fases anteriores.

Minha recomendação é manter a abordagem objetiva adotada na Fase 3, concentrando a profundidade técnica nos procedimentos necessários para implantação e sustentação de Hosted Clusters.

Os principais objetivos serão:

- Validar os pré-requisitos de HCP.
- Identificar as versões compatíveis de MCE e OpenShift.
- Instalar e configurar o Multicluster Engine.
- Habilitar e validar o HyperShift.
- Preparar a infraestrutura mínima de Load Balancing.
- Instalar e utilizar a CLI `hcp`.
- Provisionar o primeiro Hosted Cluster.
- Compreender os manifests de HostedCluster e NodePool.
- Acompanhar a criação dos workers KubeVirt.
- Administrar múltiplos NodePools.
- Validar o funcionamento do Hosted Cluster.
- Diagnosticar falhas de provisionamento.

A arquitetura completa de publicação de serviços, DNS, Ingress e Load Balancing continuará reservada para a Fase 5.

**Pergunta sugerida para continuidade:**

> Vamos iniciar a Fase 4 — HyperShift e provisionamento de Hosted Clusters. Primeiro, proponha um roteiro objetivo de aulas e gere o índice em Markdown para o GitHub, mantendo o equilíbrio entre profundidade técnica e custo de produção adotado na Fase 3. Na Aula 01, explique os pré-requisitos e a arquitetura de implantação de Hosted Control Planes sobre OpenShift Virtualization 4.22, incluindo compatibilidade entre versões do OpenShift, OpenShift Virtualization, MCE e HyperShift, requisitos de DNS, wildcard routes, storage, MTU, firewall, Load Balancing e preparação do Management Cluster. Utilize exclusivamente o MCP da Red Hat.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Virtualization 4.22 — Instalação e diagnóstico

1. [Subscribe to the OpenShift Virtualization catalog with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/install-conditional_virt_subscribing_cli)  
   Validação do CSV, versões instaladas e condições esperadas do recurso HyperConverged.

2. [OpenShift Virtualization pod logs](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/troubleshoot-virt_troubleshooting_pod_logs)  
   Diagnóstico dos componentes de virtualização, retenção dos logs e importância da agregação centralizada.

3. [View OpenShift Virtualization pod logs with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/troubleshoot-virt_viewing_logs_cli)  
   Identificação e consulta dos logs dos Pods de virtualização.

4. [Use the must-gather tool for OpenShift Virtualization](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/troubleshoot-shared_virt_using_virt_must_gather)  
   Imagem específica de coleta, informações de VMs, imagens, InstanceTypes e parâmetros adicionais.

5. [Troubleshoot data volume imports](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-ref_troubleshooting_datavolume_imports)  
   Condições de DataVolumes, diagnóstico de importação, autenticação, certificados e scratch space.

### Red Hat OpenShift Virtualization 4.22 — Infraestrutura e manutenção

6. [Volume and access modes for VM disks](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_about_storage_volumes_for_vm_disks)  
   Requisitos de armazenamento compartilhado, RWX, Block e limitações de Live Migration.

7. [Customize the storage profile](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_customizing_storage_profile)  
   Reconhecimento dos provisionadores e parâmetros necessários para criação de PVCs pelo CDI.

8. [Physical resource overhead requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cluster_resource_requirements)  
   Estimativas de recursos adicionais para virtualização e dimensionamento da plataforma.

9. [Overcommit CPUs to raise VM density](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_setting_cpu_allocation_ratio)  
   Cálculo de CPU requests e configuração de compartilhamento de CPU.

10. [Live migration requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/migrate-conditional_virt_live_migration_requirements_2)  
    Requisitos de memória, CPU, armazenamento, rede e capacidade de contingência.

11. [Start live migration with the CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/migrate-virt_initiating_vm_migration_cli)  
    Criação de solicitações de migração e validação do resultado.

12. [Run and eviction strategies](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_run_eviction_strategies)  
    Comportamento das VMs durante manutenção e possíveis bloqueios de upgrade.

13. [Connect a VM to the default pod network](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-conditional_virt_connect_vm_to_default_pod_network)  
    Conectividade das VMs e comportamento do tráfego durante migrações.

### Red Hat OpenShift Container Platform 4.22 — Suporte e infraestrutura

14. [About the must-gather tool](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/troubleshoot-about_must_gather)  
    Coleta padrão de informações para diagnóstico do OpenShift.

15. [Gathering data about specific features](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/troubleshoot-gathering_data_specific_features_troubleshoot)  
    Utilização de imagens específicas de must-gather e coleta combinada com OpenShift Virtualization.

16. [Troubleshoot an incorrect node network configuration policy configuration](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_troubleshooting_incorrect_policy_config)  
    Diagnóstico de NNCPs, configurações físicas e falhas individuais de aplicação.

17. [Evacuate pods on nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-nodes_nodes_working_evacuating)  
    Procedimentos de cordon, drain, simulação e retorno dos servidores ao scheduling.

### Red Hat OpenShift Container Platform 4.22 — Hosted Control Planes

18. [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)  
    Requisitos oficiais de plataforma, storage, OVN-Kubernetes, wildcard routes, MTU, multiqueue, MCE e preparação do Management Cluster.

19. [OpenShift Virtualization firewall and port requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_virt_firewall_port_4)  
    Requisitos de comunicação entre Management Cluster, Hosted Control Plane e Hosted Clusters.

20. [Storage for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2)  
    Configuração dos discos dos workers, armazenamento de etcd e mapeamento do KubeVirt CSI.

21. [Enabling KubeVirt VM image caching](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_image_caching_2)  
    Requisitos de smart cloning, cache de imagens e otimização do provisionamento dos workers.

22. [Live migration for compute nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_live_migration)  
    Validação de migrabilidade dos NodePools, requisitos de armazenamento e impacto de falhas de infraestrutura nos Hosted Clusters.
