# Fase 3 — OpenShift Virtualization

Nesta fase, avançaremos da administração da infraestrutura física para a administração da camada de virtualização do Management Cluster.

Como seu objetivo é sustentar uma infraestrutura de múltiplos Hosted Clusters, organizei as aulas com maior profundidade nos componentes que influenciam diretamente o provisionamento, desempenho, disponibilidade e manutenção dos workers virtualizados.

## Índice da Fase 3

O conteúdo abaixo pode ser utilizado no início do arquivo `fase-03-openshift-virtualization.md`.

```markdown
<a name="indice"></a>

# Fase 3 — OpenShift Virtualization

[↑ Voltar ao índice geral](README.md)

[← Fase anterior — Bare Metal e instalação do Management Cluster](fase-02-bare-metal.md)

## Objetivo

Compreender, instalar, configurar, administrar e realizar
troubleshooting do OpenShift Virtualization, preparando o
Management Cluster para executar máquinas virtuais destinadas
aos workers de múltiplos Hosted Clusters.

## Versão de referência

- OpenShift Container Platform 4.22
- Red Hat OpenShift Virtualization 4.22

## Índice

### Bloco 1 — Arquitetura e instalação

- [Aula 01 — Arquitetura do OpenShift Virtualization, KubeVirt e HCO](#aula-01)
- [Aula 02 — Arquitetura interna do virt-api, virt-controller, virt-handler e virt-launcher](#aula-02)
- [Aula 03 — Instalação e configuração do OpenShift Virtualization Operator](#aula-03)
- [Aula 04 — Configuração do HyperConverged, node placement, labels, taints e tolerations](#aula-04)

### Bloco 2 — Máquinas virtuais e gerenciamento de recursos

- [Aula 05 — VirtualMachine, VirtualMachineInstance e ciclo de vida das VMs](#aula-05)
- [Aula 06 — Criação e administração de VMs via console, YAML, oc e virtctl](#aula-06)
- [Aula 07 — Templates, InstanceTypes, Preferences, Boot Sources e cloud-init](#aula-07)
- [Aula 08 — Scheduling, CPU, memória, requests, limits e overcommit](#aula-08)
- [Aula 09 — CPU dedicada, NUMA, Huge Pages, afinidade e compatibilidade de CPU](#aula-09)

### Bloco 3 — Armazenamento

- [Aula 10 — Arquitetura de armazenamento para máquinas virtuais](#aula-10)
- [Aula 11 — Containerized Data Importer, DataVolume, PVC e importação de imagens](#aula-11)
- [Aula 12 — StorageClass, StorageProfile, modos de acesso e modos de volume](#aula-12)
- [Aula 13 — Administração de discos, expansão, clonagem, snapshots e restore](#aula-13)

### Bloco 4 — Networking

- [Aula 14 — Arquitetura de rede das VMs e integração com OVN-Kubernetes](#aula-14)
- [Aula 15 — Multus, CNI, NetworkAttachmentDefinition e redes secundárias](#aula-15)
- [Aula 16 — Kubernetes NMState Operator, NNCP, NNCE e NNS](#aula-16)
- [Aula 17 — Linux Bridge, VLANs, bonds e conectividade externa das VMs](#aula-17)
- [Aula 18 — Networking avançado, OVN-Kubernetes secundário e SR-IOV](#aula-18)

### Bloco 5 — Disponibilidade e manutenção

- [Aula 19 — Arquitetura e funcionamento da Live Migration](#aula-19)
- [Aula 20 — Configuração de rede dedicada e políticas de migração](#aula-20)
- [Aula 21 — EvictionStrategy, RunStrategy e recuperação de falhas](#aula-21)
- [Aula 22 — Manutenção de servidores físicos que executam máquinas virtuais](#aula-22)
- [Aula 23 — Failure Domains, distribuição das VMs e capacidade de contingência](#aula-23)

### Bloco 6 — Operação, troubleshooting e integração com HCP

- [Aula 24 — Monitoramento, métricas, alertas e análise de desempenho](#aula-24)
- [Aula 25 — Troubleshooting de máquinas virtuais e componentes KubeVirt](#aula-25)
- [Aula 26 — Troubleshooting de storage, networking e Live Migration](#aula-26)
- [Aula 27 — Homologação da plataforma e preparação para Hosted Control Planes](#aula-27)

---

[Próxima fase — HyperShift e provisionamento de Hosted Clusters](fase-04-hypershift.md)

---
```

A divisão em 27 aulas é uma proposta didática para cobrir essa camada com a profundidade necessária. Os seis blocos também permitirão dividir o material em arquivos menores futuramente, caso o volume de conteúdo justifique essa organização.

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

