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

