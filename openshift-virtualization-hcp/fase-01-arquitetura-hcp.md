<a name="indice"></a>

# Fase 1 — Arquitetura e fundamentos de Hosted Control Planes

[↑ Voltar ao índice geral](README.md)

## Objetivo

Compreender a arquitetura de Hosted Control Planes sobre
OpenShift Virtualization, seus componentes, mecanismos de
reconciliação, fluxos de comunicação, ciclo de vida e
dependências entre Management Cluster e Hosted Clusters.

## Versão de referência

- OpenShift Container Platform 4.22
- OpenShift Virtualization 4.22

## Índice

- [Aula 01 — Arquitetura de Hosted Control Planes sobre OpenShift Virtualization](#aula-01)
- [Aula 02 — Arquitetura interna do HyperShift Operator e Control Plane Operator](#aula-02)
- [Aula 03 — Ciclo de vida dos workers KubeVirt](#aula-03)
- [Aula 04 — Comunicação entre workers KubeVirt e Hosted Control Plane](#aula-04)
- [Aula 05 — Arquitetura de DNS, API, Ingress e Load Balancing dos Hosted Clusters](#aula-05)
- [Aula 06 — Domínios de falha e impactos da indisponibilidade do Management Cluster](#aula-06)

---

## Conteúdo programático

### Aula 01 — Arquitetura de Hosted Control Planes sobre OpenShift Virtualization

- Management Cluster e Hosted Clusters.
- Arquitetura de control planes hospedados.
- OpenShift Virtualization e KubeVirt.
- HyperShift e Multicluster Engine.
- Distribuição dos componentes entre clusters.
- Comparação com OpenShift IPI tradicional no VMware.

### Aula 02 — Arquitetura interna do HyperShift Operator e Control Plane Operator

- Responsabilidades dos Operators.
- HostedCluster.
- HostedControlPlane.
- NodePool.
- Reconciliação dos recursos.
- Dependências entre os componentes.

### Aula 03 — Ciclo de vida dos workers KubeVirt

- Criação e reconciliação do NodePool.
- Provisionamento das máquinas virtuais.
- Recursos e controllers envolvidos.
- Inicialização do RHCOS.
- Processamento do Ignition.
- Registro do kubelet.
- Transição do Node para Ready.

### Aula 04 — Comunicação entre workers KubeVirt e Hosted Control Plane

- Comunicação entre control plane e data plane.
- Konnectivity.
- Endpoints da API.
- Endpoints de Ignition.
- Comunicação com o kubelet.
- Fluxos de oc logs, oc exec e oc port-forward.
- Troubleshooting de conectividade.

### Aula 05 — Arquitetura de DNS, API, Ingress e Load Balancing dos Hosted Clusters

- Resolução DNS.
- Exposição da API dos Hosted Clusters.
- Exposição das aplicações.
- Ingress Controllers.
- Serviços de Load Balancing.
- Integração entre as redes dos clusters.

### Aula 06 — Domínios de falha e impactos da indisponibilidade do Management Cluster

- Dependências entre Management Cluster e Hosted Clusters.
- Falhas parciais do Management Cluster.
- Indisponibilidade total do Management Cluster.
- Impactos sobre os Hosted Control Planes.
- Impactos sobre os workers KubeVirt.
- Impactos sobre as aplicações.
- Considerações de disponibilidade e recuperação.

---

[Próxima fase — Bare Metal e instalação do Management Cluster](fase-02-bare-metal.md)

# Fase 1 — Arquitetura e fundamentos de Hosted Control Planes

<a name="aula-01"></a>

## Aula 01 — Arquitetura de Hosted Control Planes sobre OpenShift Virtualization

[↑ Voltar ao índice](#indice)

Vou conduzir nosso aprendizado considerando sua experiência com OpenShift IPI no VMware. Utilizaremos essa arquitetura como referência para compreender o que muda com HyperShift, KubeVirt e Hosted Control Planes.

O objetivo desta primeira aula é construir o **modelo mental da infraestrutura inteira**, antes de começarmos a instalar ou configurar qualquer componente.

---

# 1. A principal mudança arquitetural

Atualmente, quando você instala um cluster OpenShift utilizando IPI no VMware, cada cluster possui uma infraestrutura dedicada para executar seus componentes de control plane e seus workers.

Considere dois clusters convencionais.

```mermaid
flowchart TB
    subgraph VS["VMware vSphere"]
        subgraph A["OpenShift Cluster A"]
            direction TB
            subgraph CPA["Control Plane"]
                AM1["Master VM 1"]
                AM2["Master VM 2"]
                AM3["Master VM 3"]
            end
            subgraph WA["Compute"]
                AW1["Worker VM 1"]
                AW2["Worker VM 2"]
                AW3["Worker VM 3"]
            end
            CPA --> WA
        end

        subgraph B["OpenShift Cluster B"]
            direction TB
            subgraph CPB["Control Plane"]
                BM1["Master VM 1"]
                BM2["Master VM 2"]
                BM3["Master VM 3"]
            end
            subgraph WB["Compute"]
                BW1["Worker VM 1"]
                BW2["Worker VM 2"]
                BW3["Worker VM 3"]
            end
            CPB --> WB
        end
    end

    VS --> HW["Infraestrutura física"]
```

Nesse exemplo, temos:

- 6 VMs de control plane.
- 6 VMs de workers.
- 2 clusters OpenShift independentes.
- Uma infraestrutura de virtualização compartilhada.

Cada cluster possui máquinas dedicadas à execução dos seus componentes de control plane.

Com Hosted Control Planes, essa organização muda.

A documentação da Red Hat define que os control planes passam a ser executados como **pods em um Management Cluster**, eliminando a necessidade de máquinas físicas ou virtuais dedicadas para cada control plane hospedado.

Os workers, no cenário que estudaremos, continuam sendo máquinas virtuais, agora executadas pelo OpenShift Virtualization.

📖 [Relationship between hosted control planes, multicluster engine Operator, and RHACM — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_mce_acm_relationship_intro_4)

---

# 2. Arquitetura completa do ambiente desejado

Vamos representar a arquitetura que você pretende implementar.

```mermaid
flowchart TB
    subgraph PHYSICAL["Camada 1 — Infraestrutura Bare Metal"]
        direction LR
        S1["Servidor físico 01"]
        S2["Servidor físico 02"]
        S3["Servidor físico 03"]
        S4["Servidor físico 04"]
        S5["Servidor físico 05"]
        S6["Servidor físico 06"]
    end

    subgraph MGMT["Camada 2 — Management Cluster OpenShift"]
        direction TB

        MCP["Control Plane próprio do Management Cluster"]

        subgraph OPERATORS["Camada 3 — Operators de infraestrutura"]
            MCE["Multicluster Engine"]
            HS["HyperShift Operator"]
            VIRT["OpenShift Virtualization"]
        end

        subgraph HOSTEDCP["Camada 4 — Hosted Control Planes"]
            direction LR

            subgraph HCPA["Control Plane — Cluster A"]
                APIA["API Server A"]
                ETCDA["etcd A"]
                SCHA["Scheduler A"]
                OTHERA["Controllers e Operators A"]
            end

            subgraph HCPB["Control Plane — Cluster B"]
                APIB["API Server B"]
                ETCDB["etcd B"]
                SCHB["Scheduler B"]
                OTHERB["Controllers e Operators B"]
            end
        end

        subgraph VMS["Camada 5 — VMs KubeVirt"]
            direction LR

            subgraph VMA["Workers do Cluster A"]
                A1["Worker VM A1"]
                A2["Worker VM A2"]
                A3["Worker VM A3"]
            end

            subgraph VMB["Workers do Cluster B"]
                B1["Worker VM B1"]
                B2["Worker VM B2"]
                B3["Worker VM B3"]
            end
        end

        MCE --> HS
        HS --> HCPA
        HS --> HCPB
        VIRT --> VMA
        VIRT --> VMB
        HCPA <-.-> VMA
        HCPB <-.-> VMB
    end

    PHYSICAL --> MGMT

    VMA --> APPA["Aplicações do Cluster A"]
    VMB --> APPB["Aplicações do Cluster B"]

    style MGMT fill:#e3f2fd,stroke:#1565c0,color:#111
    style HOSTEDCP fill:#fff3e0,stroke:#ef6c00,color:#111
    style VMS fill:#e8f5e9,stroke:#2e7d32,color:#111
    style PHYSICAL fill:#eceff1,stroke:#455a64,color:#111
```

O número de servidores e VMs é ilustrativo. Não representa um dimensionamento mínimo ou uma recomendação de produção.

Essa arquitetura introduz uma característica extremamente importante.

**O Management Cluster é simultaneamente uma plataforma de execução de control planes e uma plataforma de virtualização para os workers dos clusters hospedados.**

Isso significa que ele concentra responsabilidades que, no seu ambiente atual, estão distribuídas entre OpenShift, vCenter, ESXi e outras ferramentas de gerenciamento de infraestrutura.

---

# 3. Entendendo as diferentes camadas

## 3.1. Camada física — Bare Metal

É a infraestrutura que fornece os recursos físicos para todo o ambiente.

Compreende elementos como:

- Servidores físicos.
- Processadores.
- Memória RAM.
- Interfaces de rede.
- Dispositivos de armazenamento.
- Infraestrutura de switches.
- Interfaces de gerenciamento BMC.
- Domínios de falha físicos.

Na arquitetura desejada, esses servidores serão utilizados pelo Management Cluster.

Para o cenário de Hosted Control Planes sobre OpenShift Virtualization, a documentação 4.22 estabelece, entre os pré-requisitos:

| Requisito | Condição documentada |
|---|---|
| Management Cluster | OpenShift Container Platform 4.14 ou posterior |
| Infraestrutura | Bare metal on-premises |
| OpenShift Virtualization | 4.14 ou posterior |
| CNI | OVN-Kubernetes |
| Storage | StorageClass padrão configurada |
| DNS | Wildcard routes habilitadas |
| Acesso | Permissões administrativas |

Esses são pré-requisitos gerais da funcionalidade. A compatibilidade específica entre versões deve ser validada separadamente.

> **Atenção:** o requisito mínimo 4.14 não significa que qualquer combinação de versões a partir da 4.14 seja suportada.

📖 [Prerequisites to deploy hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)

---

## 3.2. Management Cluster

Também chamado de **Hosting Cluster**, é o cluster OpenShift responsável por hospedar e administrar a infraestrutura dos Hosted Clusters.

Ele possui seu próprio control plane e seus próprios recursos administrativos.

Entre suas responsabilidades, temos:

- Executar seus próprios componentes OpenShift.
- Executar o OpenShift Virtualization.
- Executar o Multicluster Engine.
- Executar o HyperShift Operator.
- Hospedar os componentes dos control planes gerenciados.
- Hospedar as máquinas virtuais dos workers.
- Disponibilizar recursos de rede e armazenamento para essa infraestrutura.

Uma forma de visualizar essa separação é imaginar três ambientes OpenShift:

| Cluster | Finalidade |
|---|---|
| `mgmt-01` | Management Cluster |
| `hcp-prod-01` | Hosted Cluster de produção |
| `hcp-dev-01` | Hosted Cluster de desenvolvimento |

Você terá três planos de administração OpenShift distintos.

Conceitualmente, poderá trabalhar com três contextos:

```bash
oc --context=mgmt-01 get nodes

oc --context=hcp-prod-01 get nodes

oc --context=hcp-dev-01 get nodes
```

Os nomes são exemplos didáticos de contextos previamente configurados.

O resultado esperado conceitualmente seria:

| Contexto | Nodes visualizados |
|---|---|
| `mgmt-01` | Nodes físicos do Management Cluster |
| `hcp-prod-01` | Workers virtuais de produção |
| `hcp-dev-01` | Workers virtuais de desenvolvimento |

O ponto fundamental é compreender que um Hosted Cluster possui sua própria perspectiva administrativa.

Embora sua infraestrutura seja executada pelo Management Cluster, ele continua sendo um cluster OpenShift com sua própria API e seus próprios recursos.

---

## 3.3. OpenShift Virtualization

O OpenShift Virtualization fornece a camada de virtualização utilizada para executar os workers dos Hosted Clusters.

A documentação do OpenShift 4.22 define que, nessa plataforma, os compute nodes dos Hosted Clusters são hospedados por máquinas virtuais KubeVirt.

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]
        OV["OpenShift Virtualization"]

        subgraph HOST1["Node físico 01"]
            VM1["VM Worker A1"]
            VM2["VM Worker B1"]
        end

        subgraph HOST2["Node físico 02"]
            VM3["VM Worker A2"]
            VM4["VM Worker B2"]
        end

        subgraph HOST3["Node físico 03"]
            VM5["VM Worker A3"]
            VM6["VM Worker B3"]
        end

        OV --> HOST1
        OV --> HOST2
        OV --> HOST3
    end

    VM1 -.-> A["Hosted Cluster A"]
    VM3 -.-> A
    VM5 -.-> A

    VM2 -.-> B["Hosted Cluster B"]
    VM4 -.-> B
    VM6 -.-> B
```

### Comparação conceitual com VMware

| Ambiente VMware | Ambiente OpenShift Virtualization |
|---|---|
| Infraestrutura de virtualização vSphere | OpenShift Virtualization |
| Hosts ESXi | Nodes físicos disponibilizados para virtualização |
| VM worker no vSphere | VM worker KubeVirt |
| Administração de VMs pela plataforma VMware | Administração de VMs pela API do OpenShift |
| Migração de VMs via vMotion | Live Migration do KubeVirt |
| Gerenciamento de capacidade no ambiente virtual | Gerenciamento de capacidade integrado ao Management Cluster |

Essa comparação é funcional e didática. Não representa uma equivalência integral entre as tecnologias ou suas garantias operacionais.

Estudaremos o funcionamento interno do KubeVirt, HCO, `virt-controller`, `virt-handler` e `virt-launcher` na Fase 3.

📖 [Deploying hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)

---

# 4. O que exatamente é um Hosted Cluster?

Um Hosted Cluster é um cluster OpenShift cujo control plane é hospedado em outro cluster OpenShift.

Podemos dividi-lo logicamente em duas partes.

## 4.1. Hosted Control Plane

É o conjunto de componentes responsáveis pelo gerenciamento do cluster hospedado.

Inclui componentes como:

- Kubernetes API Server.
- etcd.
- Kubernetes Scheduler.
- Kubernetes Controller Manager.
- Cluster Version Operator.
- Cluster Network Operator.
- Cluster Ingress Operator.
- Machine Approver.
- Autoscaler.
- Recursos necessários à exposição dos endpoints de gerenciamento.

Esses componentes são administrados no contexto da arquitetura de control plane hospedado.

## 4.2. Data Plane

É a camada de execução das cargas de trabalho.

No nosso cenário, compreende os workers executados como máquinas virtuais KubeVirt e os workloads que utilizam esses workers.

```mermaid
flowchart TB
    subgraph HC["Hosted Cluster A — Visão lógica"]
        direction TB

        subgraph CP["Hosted Control Plane"]
            API["Kube API Server"]
            ETCD["etcd"]
            SCHED["Scheduler"]
            CM["Controller Manager"]
            CVO["Cluster Version Operator"]

            API <--> ETCD
            SCHED --> API
            CM --> API
            CVO --> API
        end

        subgraph DP["Data Plane"]
            direction LR

            subgraph W1["Worker VM 01"]
                P1["Application Pod"]
                P2["Application Pod"]
            end

            subgraph W2["Worker VM 02"]
                P3["Application Pod"]
                P4["Application Pod"]
            end

            subgraph W3["Worker VM 03"]
                P5["Application Pod"]
                P6["Application Pod"]
            end
        end

        CP <--> DP
    end
```

Fisicamente, no cenário que estamos estudando, ambas as partes consomem recursos do Management Cluster.

Entretanto, elas possuem funções e ciclos de vida distintos.

📖 [Updating a control plane in a hosted cluster — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/upgrade-hcp_update_ocp_hc_2)

📖 [Control plane metrics for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-hcp_cp_metrics_overview)

---

# 5. Onde cada componente é executado?

Essa é provavelmente a tabela mais importante desta aula.

| Componente | Onde é executado ou administrado | Responsabilidade |
|---|---|---|
| Control plane do Management Cluster | Management Cluster | Administrar a infraestrutura principal |
| etcd do Management Cluster | Management Cluster | Estado do cluster principal |
| OpenShift Virtualization | Management Cluster | Infraestrutura de virtualização |
| MCE | Management Cluster | Gerenciamento do ciclo de vida dos clusters |
| HyperShift Operator | Management Cluster | Gerenciamento dos Hosted Clusters |
| `HostedCluster` | API do Management Cluster | Configuração declarativa do Hosted Cluster |
| `HostedControlPlane` | Management Cluster | Representação do control plane hospedado |
| `NodePool` | API do Management Cluster | Gerenciamento dos conjuntos de workers |
| Control Plane Operator | Management Cluster | Operação dos componentes do control plane hospedado |
| API Server do Hosted Cluster | Management Cluster | API do cluster hospedado |
| etcd do Hosted Cluster | Control plane hospedado | Estado do cluster hospedado |
| Scheduler do Hosted Cluster | Control plane hospedado | Scheduling dos workloads do cluster hospedado |
| VMs workers | OpenShift Virtualization no Management Cluster | Capacidade computacional do Hosted Cluster |
| Nodes workers | API do Hosted Cluster | Representação dos nós de computação |
| Aplicações | Workers do Hosted Cluster | Execução dos workloads |

Observe uma particularidade:

**Uma mesma VM worker possui duas perspectivas administrativas.**

Na perspectiva do Management Cluster, ela é uma máquina virtual.

Na perspectiva do Hosted Cluster, ela é um node de computação.

```mermaid
flowchart LR
    subgraph M["Management Cluster"]
        VM["Máquina virtual KubeVirt"]
    end

    subgraph H["Hosted Cluster"]
        NODE["Kubernetes Node"]
        POD["Application Pods"]
        NODE --> POD
    end

    VM -->|"Sistema operacional e kubelet"| NODE
```

Isso terá consequências importantes para troubleshooting.

Se um worker estiver `NotReady`, investigar somente o Hosted Cluster pode ser insuficiente.

Você precisará considerar também a condição da máquina virtual e da infraestrutura física que a executa.

---

# 6. HyperShift, MCE e ACM

Esses três componentes costumam causar confusão porque participam do gerenciamento de múltiplos clusters.

Vamos separar suas responsabilidades.

## 6.1. Multicluster Engine — MCE

O **Multicluster Engine for Kubernetes Operator** fornece funcionalidades de gerenciamento do ciclo de vida de clusters.

A documentação 4.22 estabelece que o MCE inclui uma versão suportada do HyperShift Operator.

Para ambientes de produção, a Red Hat orienta a utilização do MCE como mecanismo de disponibilização do HyperShift Operator.

## 6.2. HyperShift Operator

O HyperShift Operator gerencia o ciclo de vida dos Hosted Clusters representados pelos recursos da API `HostedCluster`.

Ele participa da transformação das configurações declarativas em recursos de infraestrutura necessários para o cluster hospedado.

A API utilizada para gerenciar esses recursos é:

```text
hypershift.openshift.io
```

Entre os recursos mais importantes dessa API estão:

- `HostedCluster`
- `HostedControlPlane`
- `NodePool`

## 6.3. Red Hat Advanced Cluster Management — RHACM

O ACM incorpora o MCE e fornece funcionalidades adicionais de gerenciamento de uma frota de clusters.

A documentação é explícita ao estabelecer que **não é necessário instalar o ACM para utilizar Hosted Control Planes**.

É possível utilizar o MCE diretamente.

```mermaid
flowchart TB
    subgraph OPTION1["Opção 1 — Com ACM"]
        ACM["Red Hat Advanced Cluster Management"]
        MCE1["Multicluster Engine"]
        HS1["HyperShift Operator"]

        ACM --> MCE1
        MCE1 --> HS1
    end

    subgraph OPTION2["Opção 2 — Sem ACM"]
        MCE2["Multicluster Engine"]
        HS2["HyperShift Operator"]

        MCE2 --> HS2
    end

    HS1 --> HC["Hosted Clusters"]
    HS2 --> HC
```

### Resumo das responsabilidades

| Componente | Principal responsabilidade |
|---|---|
| MCE | Gerenciamento do ciclo de vida de clusters |
| HyperShift Operator | Gerenciamento da arquitetura de Hosted Clusters |
| Control Plane Operator | Gerenciamento dos componentes de um control plane hospedado |
| OpenShift Virtualization | Execução das máquinas virtuais |
| ACM | Gerenciamento ampliado da frota de clusters |

Como você já possui experiência com ACM, será importante posteriormente distinguir os problemas relacionados ao gerenciamento de um cluster pelo ACM daqueles relacionados ao funcionamento do próprio HyperShift.

📖 [Relationship between hosted control planes, multicluster engine Operator, and RHACM — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_mce_acm_relationship_intro_4)

📖 [Versioning for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)

---

# 7. Os três recursos fundamentais do HyperShift

Para administrar essa arquitetura, você precisará dominar três recursos principais.

```mermaid
flowchart TB
    HC["HostedCluster"]

    HCP["HostedControlPlane"]

    NP1["NodePool — General Purpose"]
    NP2["NodePool — High Memory"]
    NP3["NodePool — GPU"]

    CP["Componentes do Control Plane"]

    VM1["Worker VMs"]
    VM2["Worker VMs"]
    VM3["Worker VMs"]

    HC --> HCP
    HC --> NP1
    HC --> NP2
    HC --> NP3

    HCP --> CP

    NP1 --> VM1
    NP2 --> VM2
    NP3 --> VM3

    style HC fill:#bbdefb,stroke:#1565c0,color:#111
    style HCP fill:#ffe0b2,stroke:#ef6c00,color:#111
    style NP1 fill:#c8e6c9,stroke:#2e7d32,color:#111
    style NP2 fill:#c8e6c9,stroke:#2e7d32,color:#111
    style NP3 fill:#c8e6c9,stroke:#2e7d32,color:#111
```

O diagrama representa relações funcionais. Não pretende representar literalmente as relações de `ownerReferences` entre os recursos Kubernetes.

## 7.1. HostedCluster

O recurso `HostedCluster` representa a configuração declarativa de um cluster hospedado.

Ele contém as configurações do control plane e configurações comuns do data plane.

É o recurso central para a administração do Hosted Cluster pelo HyperShift.

Uma propriedade particularmente importante está documentada pela Red Hat:

> É possível criar um `HostedCluster` com um control plane funcional sem nenhum worker anexado.

Essa é uma diferença significativa para quem está acostumado com o fluxo de instalação tradicional de um cluster OpenShift.

Você pode ter conceitualmente a seguinte situação:

| Componente | Estado |
|---|---|
| HostedCluster | Criado |
| Control Plane | Disponível |
| API Server | Disponível |
| Workers | 0 |
| Capacidade para aplicações nos workers | Indisponível |

Portanto, o sucesso do provisionamento do control plane e o sucesso do provisionamento dos workers precisam ser avaliados separadamente.

---

## 7.2. HostedControlPlane

O `HostedControlPlane` representa o control plane hospedado associado ao Hosted Cluster.

Ele participa da orquestração dos componentes necessários ao funcionamento desse control plane.

A documentação de atualização mostra uma relação importante entre os dois recursos:

```text
HostedCluster.spec.release
            │
            ▼
HostedControlPlane.spec.release
            │
            ▼
Control Plane Operator correspondente
            │
            ▼
Atualização dos componentes
```

Isso evidencia uma separação entre:

- A versão desejada pelo administrador.
- A configuração do control plane hospedado.
- A execução da reconciliação dos componentes.

O Control Plane Operator é disponibilizado como parte do payload de release do OpenShift.

Essa característica será fundamental quando estudarmos a coexistência de Hosted Clusters com versões diferentes.

📖 [Updating a control plane in a hosted cluster — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/upgrade-hcp_update_ocp_hc_2)

---

## 7.3. NodePool

Um `NodePool` representa um conjunto escalável de workers associado a um `HostedCluster`.

É possível organizar diferentes conjuntos de workers conforme as necessidades do ambiente.

Exemplo exclusivamente ilustrativo de planejamento:

| NodePool | Réplicas | vCPU por VM | RAM por VM | Finalidade |
|---|---:|---:|---:|---|
| `general` | 6 | 8 | 32 GiB | Aplicações gerais |
| `memory` | 3 | 16 | 128 GiB | Aplicações intensivas em memória |
| `gpu` | 2 | 16 | 64 GiB | Processamento com GPU |

Nesse exemplo, um único Hosted Cluster possui:

- 3 NodePools.
- 11 workers.
- 128 vCPUs configuradas.
- 704 GiB de memória configurada.

Os valores são exemplos aritméticos, sem representar recomendações de dimensionamento ou compatibilidade de hardware.

### Comparação com seu conhecimento atual

| OpenShift tradicional | Hosted Control Planes |
|---|---|
| MachineSet | NodePool como referência funcional para conjuntos de workers |
| Machine | Infraestrutura individual do worker |
| VM no vSphere | VM KubeVirt |
| Escala de MachineSet | Escala de NodePool |

Essa analogia ajuda a entender a finalidade do `NodePool`, embora seu modelo de gerenciamento e atualização tenha particularidades próprias.

> **Restrição documentada:** um Hosted Cluster suporta uma única plataforma de infraestrutura. Não é possível criar NodePools de plataformas de infraestrutura diferentes dentro do mesmo Hosted Cluster.

📖 [Versioning for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)

📖 [Support matrix for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-hcp_support_matrix)

---

# 8. Como acontece o provisionamento de um Hosted Cluster?

Vamos observar o fluxo conceitual de criação de um cluster chamado `hcp-prod-01`.

```mermaid
sequenceDiagram
    autonumber

    participant ADM as Administrador
    participant API as API Management Cluster
    participant HS as HyperShift Operator
    participant CPO as Control Plane Operator
    participant CP as Hosted Control Plane
    participant VIRT as OpenShift Virtualization
    participant VM as Worker VM

    ADM->>API: Define HostedCluster
    API->>HS: Disponibiliza configuração desejada

    HS->>CPO: Disponibiliza gerenciamento do control plane
    CPO->>CP: Reconcilia componentes

    CP-->>ADM: API do Hosted Cluster disponível

    ADM->>API: Define NodePool
    API->>HS: Disponibiliza configuração dos workers

    HS->>VIRT: Solicita infraestrutura de workers
    VIRT->>VM: Provisiona máquinas virtuais

    VM->>CP: Integração dos workers ao cluster

    CP-->>ADM: Workers disponíveis
```

Esse diagrama é uma simplificação do fluxo funcional. Os resultados consultados não detalham toda a cadeia de controllers intermediários responsável pela criação das VMs, portanto não vamos assumir ainda a sequência interna exata das chamadas.

### Etapa 1 — Definição do cluster

O administrador utiliza a CLI `hcp`, a console ou recursos declarativos para definir o Hosted Cluster.

### Etapa 2 — Reconciliação do control plane

O HyperShift gerencia o ciclo de vida do cluster e disponibiliza os componentes necessários para seu control plane.

### Etapa 3 — Disponibilização da API

O control plane passa a disponibilizar os serviços necessários para a administração do cluster.

### Etapa 4 — Provisionamento do data plane

Os NodePools representam os conjuntos de workers desejados.

No nosso cenário, a infraestrutura desses workers é disponibilizada por máquinas virtuais KubeVirt.

### Etapa 5 — Integração dos workers

Os workers tornam-se nodes do Hosted Cluster e fornecem capacidade para execução de workloads.

Na prática, uma ferramenta de criação pode solicitar control plane e NodePools durante a mesma operação. A separação acima ajuda a compreender as dependências e os pontos de diagnóstico.

---

# 9. Existem dois níveis de scheduling

Este é um dos aspectos mais importantes da arquitetura para quem vai sustentá-la em produção.

Considere uma aplicação executada em um Hosted Cluster.

```mermaid
flowchart TB
    subgraph MANAGEMENT["Management Cluster"]
        MS["Scheduler do Management Cluster"]

        subgraph PHYSICAL["Node físico"]
            subgraph VM["VM Worker do Hosted Cluster"]
                P1["Pod da aplicação"]
                P2["Pod da aplicação"]
                P3["Pod da aplicação"]
            end
        end

        MS -->|"Posicionamento da infraestrutura virtual"| VM
    end

    subgraph HOSTED["Control Plane do Hosted Cluster"]
        HS["Scheduler do Hosted Cluster"]
    end

    HS -->|"Posicionamento dos workloads"| P1
    HS --> P2
    HS --> P3
```

Essa é uma interpretação operacional decorrente da combinação das duas camadas da arquitetura.

## Primeiro nível

O Management Cluster administra a infraestrutura na qual as VMs são executadas.

Nesse nível, você precisará considerar:

- Recursos físicos disponíveis.
- Posicionamento das VMs.
- Capacidade dos servidores.
- Afinidade e distribuição.
- Possibilidade de migração.
- Restrições de hardware.

## Segundo nível

O Hosted Cluster administra o posicionamento de suas aplicações entre os workers virtuais disponíveis.

Nesse nível, continuam relevantes:

- Requests e limits.
- Affinity e anti-affinity.
- Taints e tolerations.
- Topology spread constraints.
- Capacidade alocável dos workers.

## Exemplo de problema em produção

Imagine uma aplicação com três réplicas distribuídas corretamente entre três workers.

Na perspectiva do Hosted Cluster:

| Pod | Worker |
|---|---|
| `app-01` | `worker-01` |
| `app-02` | `worker-02` |
| `app-03` | `worker-03` |

Aparentemente, você possui uma boa distribuição.

Entretanto, ao verificar o Management Cluster:

| Worker virtual | Servidor físico |
|---|---|
| `worker-01` | `baremetal-05` |
| `worker-02` | `baremetal-05` |
| `worker-03` | `baremetal-05` |

```mermaid
flowchart TB
    subgraph BM["Servidor físico baremetal-05"]
        subgraph VM1["Worker 01"]
            P1["Aplicação — Réplica 1"]
        end

        subgraph VM2["Worker 02"]
            P2["Aplicação — Réplica 2"]
        end

        subgraph VM3["Worker 03"]
            P3["Aplicação — Réplica 3"]
        end
    end

    FAILURE["Falha física"] --> BM

    style BM fill:#ffebee,stroke:#c62828,color:#111
    style FAILURE fill:#c62828,stroke:#c62828,color:#fff
```

Uma única falha física pode afetar simultaneamente todos os workers que executam as réplicas.

A própria documentação de gerenciamento de HCP sobre OpenShift Virtualization alerta para o risco de VMs pertencentes a um NodePool serem executadas no mesmo node físico e aborda a utilização de `topologySpreadConstraint` e descheduler para distribuição.

> **Princípio operacional:** a alta disponibilidade dos workloads precisa ser analisada tanto no Hosted Cluster quanto na infraestrutura que hospeda seus workers.

📖 [Manage hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_manage_virt_con_2)

---

# 10. Arquitetura de armazenamento

Outro ponto importante é compreender que existem diferentes consumidores de armazenamento na infraestrutura.

A documentação 4.22 informa que, na ausência de configurações avançadas, a StorageClass padrão é utilizada para:

- Imagens das VMs KubeVirt.
- Mapeamento do KubeVirt CSI.
- Volumes do etcd dos Hosted Control Planes.

Podemos representar essas dependências da seguinte maneira.

```mermaid
flowchart TB
    STORAGE["Infraestrutura de armazenamento"]

    SC["StorageClasses do Management Cluster"]

    STORAGE --> SC

    SC --> ETCD["Volumes etcd dos Hosted Control Planes"]
    SC --> DISKS["Discos das VMs Workers"]
    SC --> CSI["Mapeamento KubeVirt CSI"]

    CSI --> PVC["PVCs dos Hosted Clusters"]
    PVC --> APPS["Aplicações"]

    DISKS --> VMS["Máquinas virtuais"]
```

Isso introduz três necessidades distintas de armazenamento.

| Consumidor | Finalidade |
|---|---|
| etcd dos Hosted Clusters | Persistência do estado dos clusters |
| Discos das VMs | Sistema operacional e armazenamento dos workers |
| PVCs das aplicações | Persistência dos workloads |

### Consequência operacional

Caso todas essas categorias utilizem a mesma infraestrutura de armazenamento, uma degradação do backend poderá afetar diferentes camadas simultaneamente.

Por exemplo, uma investigação de lentidão na API de múltiplos Hosted Clusters poderá exigir a análise do armazenamento utilizado pelos volumes de etcd.

Da mesma forma, problemas de inicialização de workers poderão estar relacionados aos discos das VMs.

Essa é uma análise de dependências da arquitetura. A configuração efetiva, os modos de acesso e as garantias de disponibilidade dependerão do CSI e da solução de storage escolhida.

📖 [Storage for hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_virt_storage)

---

# 11. Arquitetura básica de networking

Vamos separar os fluxos de comunicação antes de estudar os detalhes de MetalLB, Konnectivity e exposição de serviços.

```mermaid
flowchart TB
    ADMIN["Administrador"]
    USERS["Usuários das aplicações"]

    subgraph MGMT["Management Cluster"]

        MAPI["API Management Cluster"]

        subgraph HCP["Hosted Control Plane"]
            API["API Hosted Cluster"]
            KON["Konnectivity"]
            IGN["Ignition"]
        end

        subgraph WORKERS["Workers KubeVirt"]
            VM1["Worker VM 01"]
            VM2["Worker VM 02"]
            INGRESS["Ingress das aplicações"]
            APP["Application Pods"]

            INGRESS --> APP
        end

        VM1 <-.-> HCP
        VM2 <-.-> HCP
    end

    ADMIN --> MAPI
    ADMIN --> API
    USERS --> INGRESS
```

O diagrama mostra fluxos lógicos. Ele omite os recursos intermediários de implementação de rede.

## 11.1. Acesso à API do Management Cluster

Utilizado para administrar:

- Infraestrutura física.
- OpenShift Virtualization.
- HyperShift.
- HostedClusters.
- NodePools.
- Máquinas virtuais.

## 11.2. Acesso à API do Hosted Cluster

Utilizado para administrar os recursos do próprio cluster hospedado.

Por exemplo:

- Deployments.
- Services.
- Routes.
- Projetos.
- Operators.
- Nodes.
- Configurações do cluster.

## 11.3. Comunicação entre control plane e workers

A documentação identifica recursos de infraestrutura para endpoints como:

- Kubernetes API Server.
- Ignition.
- Konnectivity.

Esses serviços possuem responsabilidades distintas na conectividade e no ciclo de vida do Hosted Cluster.

## 11.4. Acesso às aplicações

O tráfego destinado às aplicações precisa alcançar os serviços e mecanismos de Ingress do Hosted Cluster.

A documentação de implantação consultada indica a configuração do MetalLB como pré-requisito para o fluxo de criação de Hosted Clusters na plataforma KubeVirt.

Também são documentadas possibilidades de configuração de rede das VMs utilizando:

- A rede de pods.
- Uma rede externa conectada às VMs por bridge.

Estudaremos as diferenças entre esses modelos na Fase 5.

📖 [Networking overview for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_networking_overview_2)

📖 [Deploying hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)

---

# 12. Domínios de falha e dependências

Agora chegamos a uma das diferenças mais relevantes para sua futura atuação em sustentação.

Em uma arquitetura HCP, diferentes Hosted Clusters podem compartilhar uma mesma infraestrutura física, de virtualização, rede, gerenciamento e armazenamento.

Isso amplia a necessidade de identificar dependências comuns.

## 12.1. Matriz inicial de impacto

A tabela abaixo representa uma **análise operacional de possíveis impactos**, considerando a arquitetura documentada. Os resultados efetivos dependem da redundância, do posicionamento e das configurações adotadas.

| Falha | Impacto potencial | Escopo |
|---|---|---|
| Pod de aplicação | Indisponibilidade parcial da aplicação | Aplicação |
| VM worker | Perda de capacidade computacional | Hosted Cluster |
| Servidor físico | Indisponibilidade de VMs e pods hospedados nele | Um ou vários clusters |
| API de um Hosted Cluster | Falhas administrativas e de reconciliação naquele cluster | Hosted Cluster |
| etcd de um Hosted Cluster | Comprometimento do estado e da operação do control plane | Hosted Cluster |
| HyperShift Operator | Comprometimento da reconciliação de Hosted Clusters | Múltiplos clusters |
| Infraestrutura de virtualização | Problemas de provisionamento ou gerenciamento das VMs | Múltiplos clusters |
| Storage compartilhado | Problemas em volumes de etcd, VMs e aplicações | Múltiplos clusters |
| Rede compartilhada | Perda de conectividade de APIs, workers ou aplicações | Múltiplos clusters |
| Management Cluster | Comprometimento das funções administrativas e da infraestrutura hospedada | Potencialmente toda a plataforma |

## 12.2. Um cuidado importante sobre indisponibilidade

Precisaremos distinguir quatro situações diferentes:

1. A API do Management Cluster está indisponível.
2. O HyperShift Operator está indisponível.
3. Os pods do control plane de um Hosted Cluster estão indisponíveis.
4. As VMs workers de um Hosted Cluster estão indisponíveis.

Essas situações possuem escopos diferentes e precisam ser diagnosticadas individualmente.

Não devemos concluir automaticamente que uma falha de gerenciamento interromperá todas as aplicações em execução.

Também não podemos garantir que elas continuarão disponíveis sem verificar as dependências afetadas.

Os resultados documentais desta consulta ainda não oferecem detalhes suficientes para determinar o comportamento exato de cada um desses cenários, especialmente em relação à continuidade das VMs durante falhas do Management Cluster.

Dedicaremos um estudo específico a isso.

---

# 13. Como muda o troubleshooting?

Considere que você recebeu um chamado informando que um worker do Hosted Cluster de produção está `NotReady`.

Você inicia pelo contexto desse cluster.

```bash
oc --context=hcp-prod-01 get nodes
```

Exemplo hipotético:

```text
NAME                 STATUS     ROLES    AGE
hcp-prod-worker-01   Ready      worker   30d
hcp-prod-worker-02   NotReady   worker   30d
hcp-prod-worker-03   Ready      worker   30d
```

A investigação passa a considerar múltiplas camadas.

```mermaid
flowchart TD
    A["Worker NotReady"] --> B["Investigar Hosted Cluster"]

    B --> C["Verificar condições e eventos do Node"]

    C --> D["Localizar a VM correspondente no Management Cluster"]

    D --> E{"VM operacional?"}

    E -->|"Não"| F["Investigar virtualização, storage e recursos"]
    E -->|"Sim"| G["Investigar sistema operacional, kubelet e rede"]

    F --> H["Verificar node físico"]
    G --> I["Verificar comunicação com Hosted Control Plane"]

    H --> J["Identificar outros clusters afetados"]
    I --> J
```

### Exemplos de pontos de inspeção

Os comandos abaixo são exemplos didáticos de consultas somente leitura aos recursos discutidos. A disponibilidade dos recursos e os namespaces devem ser confirmados no ambiente.

**No Hosted Cluster:**

```bash
oc --context=hcp-prod-01 get nodes -o wide
```

Permite identificar o estado e os endereços dos workers.

**No Management Cluster:**

```bash
oc --context=mgmt-01 get hostedclusters -A
```

Permite inventariar os Hosted Clusters.

```bash
oc --context=mgmt-01 get hostedcontrolplanes -A
```

Permite consultar os recursos de control plane hospedados.

```bash
oc --context=mgmt-01 get nodepools -A
```

Permite visualizar os conjuntos de workers declarados.

```bash
oc --context=mgmt-01 get virtualmachines -A
```

Permite inventariar as máquinas virtuais administradas pelo OpenShift Virtualization.

```bash
oc --context=mgmt-01 get nodes -o wide
```

Permite verificar o estado dos nodes da infraestrutura principal.

O objetivo dessa sequência é estabelecer uma linha de investigação:

```text
Aplicação
    ↓
Pod
    ↓
Worker Node
    ↓
Máquina virtual
    ↓
Node físico
    ↓
Infraestrutura física, rede e armazenamento
```

Em paralelo, existe outra linha de investigação:

```text
API do Hosted Cluster
    ↓
Hosted Control Plane
    ↓
Control Plane Operator
    ↓
HyperShift Operator
    ↓
Management Cluster
```

Ao longo do treinamento, vamos desenvolver procedimentos específicos para cada uma dessas linhas.

---

# 14. Compatibilidade de versões

Você pretende utilizar OpenShift 4.22. Portanto, precisamos estabelecer desde o início como funciona a relação entre as versões.

A matriz oficial consultada apresenta as seguintes combinações para Management Clusters:

| Versão do Management Cluster | Versão do MCE |
|---|---|
| 4.18 a 4.20 | 2.10 |
| 4.19 a 4.21 | 2.11 |
| **4.20 a 4.22** | **2.17** |

Para o HyperShift Operator incluído no MCE 2.17, a tabela consultada indica suporte à criação das seguintes versões de Hosted Clusters:

| Hosted Cluster | HyperShift incluído no MCE 2.17 |
|---|---|
| 4.18 | ❌ |
| 4.19 | ❌ |
| 4.20 | ✅ |
| 4.21 | ✅ |
| 4.22 | ✅ |

Um ambiente conceitual compatível com essas duas tabelas seria:

```mermaid
flowchart TB
    MGMT["Management Cluster OCP 4.22"]

    MCE["MCE 2.17"]

    HS["HyperShift Operator"]

    HC1["Hosted Cluster 4.20"]
    HC2["Hosted Cluster 4.21"]
    HC3["Hosted Cluster 4.22"]

    MGMT --> MCE
    MCE --> HS

    HS --> HC1
    HS --> HC2
    HS --> HC3
```

A matriz também informa que a versão do Hosted Cluster depende do HyperShift Operator incluído no MCE.

Não existe uma relação direta e exclusiva entre a versão do Management Cluster e a versão dos Hosted Clusters.

O HyperShift Operator disponibiliza um ConfigMap chamado `supported-versions` no namespace `hypershift`.

Uma consulta útil em um ambiente instalado seria:

```bash
oc --context=mgmt-01 get configmap supported-versions \
  -n hypershift \
  -o yaml
```

O objetivo é verificar quais versões de Hosted Clusters são informadas como suportadas pelo HyperShift Operator instalado.

> **Atenção para produção:** essas tabelas representam apenas parte da validação de compatibilidade. Ainda precisaremos conferir a matriz específica da plataforma KubeVirt, a versão correspondente do OpenShift Virtualization, a arquitetura de processador, o ciclo de suporte e eventuais restrições da configuração escolhida.

A matriz consultada também informa que um OpenShift Single Node não é suportado como Management Cluster.

📖 [Support matrix for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-hcp_support_matrix)

📖 [Versioning for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)

---

# 15. Comparação consolidada com OpenShift IPI no VMware

| Característica | IPI VMware tradicional | HCP sobre OpenShift Virtualization |
|---|---|---|
| Plataforma física | Infraestrutura VMware | Management Cluster bare metal |
| Virtualização | vSphere | OpenShift Virtualization |
| Control plane de cada cluster | VMs dedicadas | Pods hospedados |
| Workers | VMs VMware | VMs KubeVirt |
| Administração da virtualização | vCenter | API do Management Cluster |
| Ciclo de vida dos clusters | Ferramentas de instalação e gerenciamento | MCE e HyperShift |
| Representação do cluster hospedado | Não se aplica | `HostedCluster` |
| Representação do control plane hospedado | Não se aplica | `HostedControlPlane` |
| Agrupamento de workers | MachineSets | NodePools |
| Atualização do control plane | Modelo convencional do cluster | Gerenciada por meio do HostedCluster |
| Atualização dos workers | Mecanismos convencionais do cluster | Ciclo de atualização dos NodePools |
| Migração de workers virtuais | vMotion | KubeVirt Live Migration |
| Persistência do control plane | Infraestrutura dos masters | Armazenamento associado ao control plane hospedado |
| Domínios de falha | Infraestrutura VMware e clusters | Infraestrutura física, Management Cluster, virtualização e Hosted Clusters |
| Troubleshooting | OpenShift e VMware | OpenShift, HyperShift, virtualização e infraestrutura física |

A tabela contém equivalências funcionais para facilitar o aprendizado. Os mecanismos internos de cada tecnologia serão aprofundados nas respectivas fases.

---

# 16. Exercício de raciocínio arquitetural

Antes de avançarmos, considere o seguinte ambiente hipotético:

- 1 Management Cluster.
- 3 Hosted Clusters.
- 3 NodePools por Hosted Cluster.
- 3 workers por NodePool.

Teremos:

| Recurso | Quantidade |
|---|---:|
| Management Clusters | 1 |
| Hosted Clusters | 3 |
| Clusters OpenShift no total | 4 |
| Hosted Control Planes | 3 |
| NodePools | 9 |
| VMs workers | 27 |
| VMs dedicadas aos masters dos Hosted Clusters | 0 |

Agora imagine que um servidor físico sofre uma falha e nele estavam executando:

- 2 VMs workers do cluster de produção.
- 1 VM worker do cluster de desenvolvimento.
- 1 VM worker do cluster de homologação.
- Componentes de control plane de dois Hosted Clusters.

Para avaliar corretamente o impacto, você precisaria responder:

1. Quais Hosted Clusters perderam capacidade computacional?
2. Quais componentes de control plane foram afetados?
3. Existem recursos físicos disponíveis para recuperação das VMs?
4. Os volumes persistentes continuam acessíveis?
5. Os componentes de control plane possuem redundância suficiente?
6. As aplicações estavam distribuídas entre diferentes domínios de falha físicos?
7. O Management Cluster continua operacional?

Essas perguntas representam o tipo de raciocínio que desenvolveremos ao longo do treinamento.

---

# 17. O que você precisa dominar antes de avançar

Ao concluir o estudo desta primeira arquitetura, você deverá conseguir explicar com segurança:

- [ ] A diferença entre Management Cluster e Hosted Cluster.
- [ ] Por que um Hosted Cluster não precisa de VMs dedicadas aos masters.
- [ ] Onde são executados os componentes do control plane hospedado.
- [ ] Onde são executados os workers.
- [ ] A diferença entre MCE, HyperShift e ACM.
- [ ] A responsabilidade de `HostedCluster`, `HostedControlPlane` e `NodePool`.
- [ ] Como uma VM do Management Cluster representa um worker de outro cluster.
- [ ] Por que a disponibilidade da API e a disponibilidade dos workers são avaliadas separadamente.
- [ ] Como os domínios de falha físicos podem afetar múltiplos Hosted Clusters.
- [ ] Por que o versionamento do HyperShift e do MCE precisa ser considerado no planejamento.

Não considero esses assuntos concluídos apenas por termos realizado esta primeira leitura. Ainda precisamos aprofundar os mecanismos internos que fazem essa arquitetura funcionar.

---

# 18. Referências oficiais consultadas

| Assunto | Documentação oficial |
|---|---|
| Arquitetura e relacionamento com MCE | [Relationship between hosted control planes, multicluster engine Operator, and RHACM](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_mce_acm_relationship_intro_4) |
| Compatibilidade | [Support matrix for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-hcp_support_matrix) |
| HyperShift e APIs | [Versioning for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2) |
| Implantação | [Deploying hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro) |
| Pré-requisitos | [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs) |
| Administração | [Manage hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_manage_virt_con_2) |
| Storage | [Storage for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_virt_storage) |
| Networking | [Networking overview for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_networking_overview_2) |
| Control Plane Operator e atualização | [Updating a control plane in a hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/upgrade-hcp_update_ocp_hc_2) |
| Observabilidade | [Control plane metrics for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-hcp_cp_metrics_overview) |

---

# Fase 1 — Arquitetura e fundamentos do HCP

<a name="aula-02"></a>

## Aula 2 — Arquitetura interna do HyperShift Operator e Control Plane Operator

[↑ Voltar ao índice](#indice)

# 1. O que precisamos compreender nesta aula

Na aula anterior, estabelecemos que:

- O Management Cluster hospeda os control planes.
- O OpenShift Virtualization executa as VMs workers.
- O HyperShift gerencia o ciclo de vida dos Hosted Clusters.
- Os NodePools representam conjuntos de workers.

Agora vamos aprofundar uma questão fundamental:

**Quando você cria um recurso `HostedCluster`, como essa declaração se transforma em um cluster OpenShift operacional?**

Para responder, precisamos compreender a separação entre quatro componentes:

1. Multicluster Engine Operator — MCE.
2. HyperShift Operator — HO.
3. Control Plane Operator — CPO.
4. Cluster Version Operator — CVO.

Cada um participa de uma camada diferente do gerenciamento do ambiente.

---

# 2. Arquitetura dos Operators

## 2.1. Visão geral

Considere um Management Cluster hospedando dois clusters OpenShift.

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster — OCP 4.22"]

        MCE["Multicluster Engine Operator"]

        HO["HyperShift Operator"]

        MCE --> HO

        subgraph A["Hosted Cluster A"]
            HCA["HostedCluster A"]
            HCPA["HostedControlPlane A"]
            CPOA["Control Plane Operator A"]
            CVA["Cluster Version Operator A"]
            CPA["Componentes do Control Plane A"]
            NPA["NodePool A"]

            HCA --> HCPA
            HCPA --> CPOA
            CPOA --> CPA
            CPOA --> CVA
        end

        subgraph B["Hosted Cluster B"]
            HCB["HostedCluster B"]
            HCPB["HostedControlPlane B"]
            CPOB["Control Plane Operator B"]
            CVB["Cluster Version Operator B"]
            CPB["Componentes do Control Plane B"]
            NPB["NodePool B"]

            HCB --> HCPB
            HCPB --> CPOB
            CPOB --> CPB
            CPOB --> CVB
        end

        HO --> HCA
        HO --> HCB
        HO --> NPA
        HO --> NPB

        subgraph VIRT["OpenShift Virtualization"]
            VMA["VMs Workers A"]
            VMB["VMs Workers B"]
        end

        NPA -.-> VMA
        NPB -.-> VMB
    end

    style HO fill:#bbdefb,stroke:#1565c0,color:#111
    style MCE fill:#e1bee7,stroke:#7b1fa2,color:#111
    style CPOA fill:#ffe0b2,stroke:#ef6c00,color:#111
    style CPOB fill:#ffe0b2,stroke:#ef6c00,color:#111
    style VIRT fill:#c8e6c9,stroke:#2e7d32,color:#111
```

O diagrama representa a divisão funcional de responsabilidades. As setas não representam necessariamente chamadas diretas entre processos, nem relações de propriedade Kubernetes.

A característica mais importante dessa arquitetura é a existência de **dois níveis principais de gerenciamento do HyperShift**:

- Um nível compartilhado, responsável pelo ciclo de vida dos Hosted Clusters.
- Um nível associado a cada control plane hospedado, responsável pela operação dos componentes daquela instância.

Essa separação também permite trabalhar com Hosted Clusters em versões diferentes.

📖 [Versioning for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)

---

# 3. Multicluster Engine Operator — MCE

Antes de aprofundar o HyperShift, precisamos estabelecer onde começa sua responsabilidade.

O MCE é o Operator de gerenciamento de ciclo de vida de clusters disponibilizado pela Red Hat.

Segundo a documentação 4.22, ele fornece uma versão suportada do HyperShift Operator para ambientes de produção.

```mermaid
flowchart LR
    OLM["Operator Lifecycle Manager"]
    MCE["Multicluster Engine"]
    HO["HyperShift Operator"]
    HC["Hosted Clusters"]

    OLM --> MCE
    MCE --> HO
    HO --> HC
```

Esse é um fluxo conceitual de disponibilização e gerenciamento.

### Responsabilidades relevantes para nosso ambiente

- Disponibilizar o HyperShift Operator suportado.
- Fornecer funcionalidades de gerenciamento do ciclo de vida de clusters.
- Integrar o gerenciamento de Hosted Clusters ao ecossistema multicluster.
- Disponibilizar acesso à CLI `hcp`.

O MCE pode ser utilizado diretamente ou como parte do RHACM.

## 3.1. Por que essa dependência é importante?

Porque a versão do MCE influencia quais versões de Hosted Clusters podem ser administradas pelo HyperShift Operator que ele disponibiliza.

Para o nosso cenário, a matriz 4.22 consultada anteriormente estabelece:

| Componente | Versão de referência |
|---|---|
| Management Cluster | OpenShift 4.22 |
| Multicluster Engine | 2.17 |
| HyperShift Operator | Build disponibilizado pelo MCE 2.17 |
| Hosted Cluster | OpenShift 4.22 |

Isso significa que o planejamento de atualização do MCE interfere no planejamento de evolução da plataforma HCP.

📖 [Relationship between hosted control planes, multicluster engine Operator, and RHACM — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_mce_acm_relationship_intro_4)

📖 [Support matrix for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-hcp_support_matrix)

---

# 4. HyperShift Operator — HO

O **HyperShift Operator** é o componente responsável pelo gerenciamento do ciclo de vida dos Hosted Clusters representados pelos recursos da API HyperShift.

O grupo de API utilizado é:

```text
hypershift.openshift.io
```

Os recursos centrais que vamos estudar são:

```text
HostedCluster
HostedControlPlane
NodePool
```

A documentação define explicitamente que:

- `HostedCluster` contém configurações do control plane e configurações comuns do data plane.
- `NodePool` representa um conjunto escalável de workers associado a um `HostedCluster`.
- O HyperShift Operator gerencia o ciclo de vida dos clusters representados por `HostedCluster`.

## 4.1. Como pensar no HyperShift Operator

Considerando sua experiência com Operators, podemos utilizar o seguinte modelo de reconciliação:

```mermaid
flowchart LR
    DESIRED["Estado desejado<br/>spec"]
    OPERATOR["Reconciliação"]
    ACTUAL["Recursos existentes"]
    STATUS["Estado observado<br/>status"]

    DESIRED --> OPERATOR
    OPERATOR --> ACTUAL
    ACTUAL --> STATUS
    STATUS --> OPERATOR
```

Aplicando isso ao HyperShift:

```mermaid
flowchart TB
    HC["HostedCluster.spec"]
    NP["NodePool.spec"]

    HO["Gerenciamento pelo HyperShift"]

    HCP["HostedControlPlane"]
    INFRA["Infraestrutura dos workers"]

    HCS["HostedCluster.status"]
    NPS["NodePool.status"]

    HC --> HO
    NP --> HO

    HO --> HCP
    HO --> INFRA

    HCP -.-> HCS
    INFRA -.-> NPS
```

Essa representação descreve o comportamento declarativo observável por meio das APIs documentadas.

Os resultados recuperados não descrevem os detalhes de implementação das filas de reconciliação, dos informers, dos watches ou dos mecanismos internos de retry do HyperShift.

Por isso, não vamos atribuir comportamentos específicos a esses mecanismos sem documentação.

---

# 5. HostedCluster — A declaração do cluster

O recurso `HostedCluster` representa a definição declarativa do cluster hospedado.

É por meio dele que diversas configurações comuns do cluster são administradas.

## 5.1. Exemplo simplificado

O fragmento abaixo apresenta campos documentados relevantes para a reconciliação.

```yaml
kind: HostedCluster
metadata:
  name: hcp-prod-01
  namespace: clusters
spec:
  release:
    image: quay.io/openshift-release-dev/ocp-release:4.22.0-x86_64
```

> **Importante:** este é um fragmento didático de um recurso existente. Ele não contém todos os campos obrigatórios para criar um Hosted Cluster e não deve ser aplicado diretamente.

### Significado dos campos

| Campo | Responsabilidade |
|---|---|
| `metadata.name` | Identificação do Hosted Cluster |
| `metadata.namespace` | Namespace que armazena o recurso |
| `spec.release` | Configuração da release desejada para o control plane |
| `spec.release.image` | Imagem de release utilizada como referência |

A versão `4.22.0` é ilustrativa. Em uma implantação real, precisaremos determinar a release suportada e apropriada para o ambiente.

## 5.2. Como consultar o recurso

No Management Cluster:

```bash
oc get hostedclusters -A
```

Exemplo adaptado da saída apresentada pela documentação:

```text
NAMESPACE   NAME          VERSION   PROGRESS    AVAILABLE   PROGRESSING
clusters    hcp-prod-01   4.22.0    Completed   True        False
```

Para uma inspeção aprofundada:

```bash
oc get hostedcluster hcp-prod-01 \
  -n clusters \
  -o yaml
```

O objetivo é analisar principalmente:

```yaml
spec:
  release: {}

status:
  conditions: []
  version: {}
```

## 5.3. A diferença entre estado desejado e observado

Para um administrador de infraestrutura, essa distinção será fundamental.

| Campo | Pergunta que ajuda a responder |
|---|---|
| `spec.release` | Qual versão foi solicitada? |
| `status.conditions` | Quais condições o Operator está reportando? |
| `status.version` | Qual é o estado observado do processo de versionamento? |
| `status.version.desired` | Qual release aparece como desejada no status? |

Durante um troubleshooting, encontrar uma imagem configurada corretamente em `spec.release` não comprova que todos os componentes concluíram sua atualização.

Você precisará correlacionar essa configuração com o estado observado.

📖 [Updating a control plane in a hosted cluster — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_update_ocp_hc)

---

# 6. HostedControlPlane — A representação do control plane

O recurso `HostedControlPlane` representa o control plane associado a um Hosted Cluster.

Para facilitar nossa comunicação, utilizaremos:

| Sigla | Significado |
|---|---|
| HC | HostedCluster |
| HCP | HostedControlPlane, quando estivermos falando do recurso |
| HO | HyperShift Operator |
| CPO | Control Plane Operator |
| NP | NodePool |

## 6.1. Relacionamento entre HostedCluster e HostedControlPlane

A documentação de atualização do OpenShift 4.22 fornece um exemplo explícito da reconciliação entre esses dois recursos.

Quando a release do Hosted Cluster é alterada, ocorre a propagação de:

```text
HostedCluster.spec.release
```

Para:

```text
HostedControlPlane.spec.release
```

A versão apropriada do Control Plane Operator passa a ser utilizada.

```mermaid
sequenceDiagram
    autonumber

    participant ADM as Administrador
    participant HC as HostedCluster
    participant HO as Gerenciamento HyperShift
    participant HCP as HostedControlPlane
    participant CPO as Control Plane Operator
    participant CP as Componentes do Control Plane

    ADM->>HC: Altera spec.release
    HC-->>HO: Estado desejado atualizado

    HO->>HCP: Propaga spec.release
    HO->>CPO: Disponibiliza versão correspondente

    CPO->>CP: Reconciliação dos componentes

    CP-->>HCP: Estado observado
    HCP-->>HC: Progresso e condições
```

As etapas de propagação da release e seleção do CPO são documentadas. As indicações de retorno de estado são uma representação didática do acompanhamento operacional e não uma especificação das chamadas internas dos controllers.

## 6.2. Como consultar o HostedControlPlane

Primeiramente, descubra os recursos existentes:

```bash
oc get hostedcontrolplanes -A
```

Depois, utilizando o nome e o namespace identificados:

```bash
oc get hostedcontrolplane <nome> \
  -n <namespace-do-control-plane> \
  -o yaml
```

Para consultar especificamente sua release:

```bash
oc get hostedcontrolplane <nome> \
  -n <namespace-do-control-plane> \
  -o jsonpath='{.spec.release.image}{"\n"}'
```

Compare com o recurso `HostedCluster`:

```bash
oc get hostedcluster hcp-prod-01 \
  -n clusters \
  -o jsonpath='{.spec.release.image}{"\n"}'
```

Essa comparação permite verificar se a configuração desejada já está representada no recurso do control plane.

### Exemplo durante um upgrade

| Recurso | Release observada |
|---|---|
| HostedCluster | 4.22.3 |
| HostedControlPlane | 4.22.2 |

Essa divergência, isoladamente, não comprova uma falha. Pode representar uma transição ainda em andamento.

Se persistir, torna-se um ponto de investigação sobre a reconciliação entre as duas camadas.

---

# 7. Control Plane Operator — CPO

O Control Plane Operator participa da operação dos componentes de um control plane hospedado.

Uma das informações mais importantes da documentação 4.22 é que o CPO é disponibilizado como parte da **imagem de release do OpenShift Container Platform**.

Isso permite compreender por que seu versionamento está relacionado à release do Hosted Cluster.

## 7.1. A diferença entre HO e CPO

| Característica | HyperShift Operator | Control Plane Operator |
|---|---|---|
| Escopo funcional | Ciclo de vida dos Hosted Clusters | Componentes de um control plane hospedado |
| Distribuição | Disponibilizado pelo MCE em sua configuração suportada | Incluído no payload da release OpenShift |
| Referência administrativa | HostedCluster | HostedControlPlane |
| Versionamento | Influenciado pelo MCE | Relacionado à release do Hosted Cluster |
| Investigação operacional | Provisionamento e gerenciamento do cluster | Operação e rollout dos componentes do control plane |

O seguinte modelo ajuda a visualizar a separação:

```mermaid
flowchart TB
    MCE["MCE 2.17"]
    HO["HyperShift Operator"]

    MCE --> HO

    HO --> HCA["HostedCluster A — 4.20"]
    HO --> HCB["HostedCluster B — 4.21"]
    HO --> HCC["HostedCluster C — 4.22"]

    HCA --> CPOA["Control Plane Operator<br/>Payload 4.20"]
    HCB --> CPOB["Control Plane Operator<br/>Payload 4.21"]
    HCC --> CPOC["Control Plane Operator<br/>Payload 4.22"]

    CPOA --> CPA["Control Plane A"]
    CPOB --> CPB["Control Plane B"]
    CPOC --> CPC["Control Plane C"]
```

A matriz documentada permite essa combinação de versões no nível do HyperShift incluído no MCE 2.17. A compatibilidade específica de plataforma e demais componentes ainda precisa ser respeitada.

## 7.2. Por que isso é relevante em produção?

Imagine que você possui vinte Hosted Clusters.

Você deseja atualizar apenas um deles.

A separação de versionamento permite que a release desejada seja administrada no recurso daquele Hosted Cluster, respeitando as combinações suportadas.

Esse modelo é a base para a independência de ciclo de vida dos control planes hospedados.

Entretanto, eles continuam compartilhando dependências do Management Cluster e de sua infraestrutura.

📖 [Versioning for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)

---

# 8. Quais componentes fazem parte do HostedControlPlane?

A documentação de atualização do control plane relaciona os seguintes componentes e artefatos ao `HostedControlPlane`:

| Componente | Função arquitetural |
|---|---|
| Cluster Version Operator — CVO | Participação no ciclo de atualização dos componentes OpenShift |
| Cluster Network Operator — CNO | Gerenciamento da configuração de rede |
| Cluster Ingress Operator | Gerenciamento da infraestrutura de Ingress |
| Kube API Server | Disponibilização da API Kubernetes |
| Scheduler | Scheduling dos workloads |
| Controller Manager | Controladores Kubernetes |
| Machine Approver | Participação na aprovação de máquinas |
| Autoscaler | Escalabilidade da infraestrutura |
| Recursos de API | Exposição dos endpoints do control plane |
| Recursos de Ignition | Infraestrutura de acesso ao endpoint de Ignition |
| Recursos de Konnectivity | Infraestrutura de conectividade do control plane |

A documentação de métricas também identifica o etcd entre os componentes cuja saúde pode ser monitorada.

## 8.1. Visão funcional

```mermaid
flowchart TB
    HCP["HostedControlPlane"]
    CPO["Control Plane Operator"]

    HCP --> CPO

    subgraph CONTROL["Componentes do control plane hospedado"]

        subgraph CORE["Kubernetes"]
            API["Kube API Server"]
            ETCD["etcd"]
            SCHED["Scheduler"]
            CM["Controller Manager"]
        end

        subgraph OPENSHIFT["OpenShift"]
            CVO["Cluster Version Operator"]
            CNO["Cluster Network Operator"]
            CIO["Cluster Ingress Operator"]
        end

        subgraph INFRA["Integração com infraestrutura"]
            MA["Machine Approver"]
            AUTO["Autoscaler"]
            IGN["Ignition"]
            KON["Konnectivity"]
        end
    end

    CPO --> CONTROL
```

> **Precisão técnica:** a relação acima representa o conjunto de componentes e artefatos associados ao HostedControlPlane. Os resultados recuperados não estabelecem que todos sejam criados diretamente pelo mesmo controller do CPO, nem detalham individualmente a cadeia de propriedade de cada workload.

Essa distinção é importante porque, ao analisar um problema, precisamos identificar qual componente realmente reconcilia o recurso afetado.

📖 [Updating a control plane in a hosted cluster — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/upgrade-hcp_update_ocp_hc_2)

📖 [Control plane metrics for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-hcp_cp_metrics_overview)

---

# 9. Qual é o papel do Cluster Version Operator?

Você já conhece o CVO dos clusters OpenShift tradicionais.

Na arquitetura HCP, ele continua participando do gerenciamento de versões dos componentes OpenShift.

A documentação 4.22 informa que o `HostedControlPlane` orquestra o rollout da nova versão dos componentes de control plane, juntamente com os componentes OpenShift do data plane, por meio da nova versão do CVO.

Isso cria uma cadeia de versionamento que merece atenção.

```mermaid
flowchart TB
    RELEASE["OpenShift Release Image"]
    HC["HostedCluster.spec.release"]
    HCP["HostedControlPlane.spec.release"]
    CPO["Control Plane Operator"]
    CVO["Cluster Version Operator"]

    HC --> HCP
    RELEASE --> CPO
    HCP --> CPO
    CPO --> CVO

    CVO --> COMPONENTS["Componentes OpenShift envolvidos no rollout"]
```

## 9.1. Comparação com OpenShift tradicional

No seu ambiente VMware, você acompanha a evolução da versão principalmente dentro do próprio cluster, utilizando recursos como `ClusterVersion` e `ClusterOperator`.

No modelo HCP, você terá adicionalmente uma perspectiva externa ao Hosted Cluster.

| Perspectiva | Recursos relevantes |
|---|---|
| Management Cluster | HostedCluster |
| Management Cluster | HostedControlPlane |
| Management Cluster | NodePool |
| Hosted Cluster | ClusterVersion |
| Hosted Cluster | ClusterOperators |

Consequentemente, um troubleshooting de upgrade deverá considerar essas duas perspectivas.

A atualização do control plane e a atualização da versão dos NodePools possuem procedimentos distintos na documentação.

Isso significa que observar a evolução do control plane não é suficiente para concluir que os workers também foram atualizados.

---

# 10. NodePool — Reconciliação do data plane

O NodePool representa um conjunto escalável de workers associado a um Hosted Cluster.

Vamos utilizar o seguinte exemplo:

```mermaid
flowchart TB
    HC["HostedCluster hcp-prod-01"]

    HCP["HostedControlPlane"]
    NP1["NodePool general"]
    NP2["NodePool database"]
    NP3["NodePool gpu"]

    HC --> HCP
    HC --> NP1
    HC --> NP2
    HC --> NP3

    NP1 --> VM1["6 VMs"]
    NP2 --> VM2["3 VMs"]
    NP3 --> VM3["2 VMs"]
```

O Hosted Cluster possui um control plane e três grupos distintos de workers.

Cada NodePool representa um conjunto que pode ter seu próprio ciclo de gerenciamento.

## 10.1. Versionamento do NodePool

A documentação estabelece que o campo responsável pela versão do NodePool é:

```yaml
spec:
  release:
    image: quay.io/openshift-release-dev/ocp-release:4.22.0-x86_64
```

A versão é configurada no próprio recurso `NodePool`.

Existe uma restrição explícita:

> **A versão do NodePool não pode ser superior à versão do Hosted Control Plane.**

### Exemplos

| Control plane | NodePool | Avaliação da regra de versão |
|---|---|---|
| 4.22 | 4.22 | Não ultrapassa o control plane |
| 4.22 | 4.21 | Não ultrapassa o control plane |
| 4.21 | 4.22 | Viola a restrição |

A segunda combinação ainda precisa respeitar as demais regras de suporte e version skew aplicáveis. A tabela demonstra somente a restrição recuperada nesta consulta.

## 10.2. Consultando os NodePools

```bash
oc get nodepools -A
```

Para analisar um recurso específico:

```bash
oc get nodepool general \
  -n clusters \
  -o yaml
```

Para verificar a release:

```bash
oc get nodepool general \
  -n clusters \
  -o jsonpath='{.spec.release.image}{"\n"}'
```

Para verificar suas condições:

```bash
oc get nodepool general \
  -n clusters \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\n"}{end}'
```

A documentação apresenta a condição `ValidReleaseImage` como parte da verificação do NodePool.

Exemplo adaptado:

```yaml
status:
  conditions:
    - type: ValidReleaseImage
      status: "True"
      reason: AsExpected
      message: "Using release image: quay.io/openshift-release-dev/ocp-release:4.22.0-x86_64"
```

### Como interpretar essa condição?

Ela indica o resultado da validação da imagem de release nesse contexto.

Uma imagem válida, isoladamente, não comprova que todas as VMs foram provisionadas nem que todos os workers estão `Ready`.

Essa conclusão exige verificações adicionais nas diferentes camadas.

📖 [Updating node pools in a hosted cluster — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_update_node_pools)

---

# 11. Como o NodePool chega até uma VM KubeVirt?

Esse é um dos pontos mais interessantes da arquitetura.

A documentação de criação de Hosted Clusters sobre OpenShift Virtualization apresenta uma saída de pods contendo componentes como:

```text
capi-provider-5cc7b74f47-n5gkr
catalog-operator-5f799567b7-fd6jw
certified-operators-catalog-784b9899f9-mrp6p
cluster-api-6bbc867966-l4dwl
redhat-operators-catalog-9d5fd4d44-z8qqk
```

Dois componentes merecem atenção:

- `cluster-api`
- `capi-provider`

Eles aparecem no exemplo documentado de provisionamento da plataforma KubeVirt.

Podemos estabelecer o seguinte modelo funcional, mantendo explícito o limite da documentação recuperada:

```mermaid
flowchart TB
    NP["NodePool"]
    MGMT["Gerenciamento da infraestrutura de workers"]

    subgraph COMPONENTS["Componentes observados na documentação"]
        CAPI["cluster-api"]
        PROVIDER["capi-provider"]
    end

    VIRT["OpenShift Virtualization"]
    VM["Máquina virtual KubeVirt"]
    NODE["Worker Node do Hosted Cluster"]

    NP --> MGMT
    MGMT -.-> COMPONENTS
    COMPONENTS -.-> VIRT
    VIRT --> VM
    VM --> NODE
```

As linhas pontilhadas representam relações cuja sequência interna precisa ser confirmada documentalmente.

### O que conseguimos confirmar

- Os workers são máquinas virtuais KubeVirt.
- O NodePool representa conjuntos escaláveis de workers.
- A criação pela CLI permite configurar quantidade de workers, CPU e memória.
- Os componentes `cluster-api` e `capi-provider` aparecem no exemplo de provisionamento.

📖 [Creating a hosted cluster with the KubeVirt platform by using the CLI — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_create_hc_cli)

---

# 12. Organização dos namespaces no Management Cluster

A organização dos recursos é especialmente importante quando você possui dezenas de Hosted Clusters.

A documentação consultada identifica o namespace `hypershift` para o ConfigMap de versões suportadas e utiliza `clusters` como exemplo de namespace dos HostedClusters.

Também apresenta um namespace específico para inspeção dos pods do control plane no exemplo de criação com KubeVirt.

Uma representação didática seria:

```mermaid
flowchart TB
    subgraph M["Management Cluster"]

        subgraph H["Namespace hypershift"]
            SV["ConfigMap supported-versions"]
        end

        subgraph C["Namespace de definição dos clusters"]
            HC1["HostedCluster A"]
            NP1["NodePools A"]
            HC2["HostedCluster B"]
            NP2["NodePools B"]
        end

        subgraph CA["Namespace do Control Plane A"]
            HCPA["HostedControlPlane A"]
            CPA["Pods e recursos associados"]
        end

        subgraph CB["Namespace do Control Plane B"]
            HCPB["HostedControlPlane B"]
            CPB["Pods e recursos associados"]
        end

        HC1 --> HCPA
        HC2 --> HCPB
    end
```

## 12.1. Descobrindo os namespaces reais

Em vez de presumir os nomes de todos os namespaces, comece pelo inventário dos recursos.

```bash
oc get hostedclusters -A
```

```bash
oc get hostedcontrolplanes -A
```

```bash
oc get nodepools -A
```

Depois, consulte os pods do namespace identificado:

```bash
oc get pods -n <namespace-do-control-plane> -o wide
```

Com isso, você poderá identificar:

- Pods existentes.
- Estado de execução.
- Contagem de reinicializações.
- Endereços IP.
- Nodes físicos onde os pods estão posicionados.

## 12.2. Um alerta importante para produção

A documentação de criação do Hosted Cluster em KubeVirt recomenda evitar o armazenamento de informações de todos os Hosted Clusters em um único namespace compartilhado.

O motivo apresentado é o risco de operações de backup e restore de um cluster alterarem involuntariamente outros clusters.

As alternativas documentadas são:

- Separar as informações dos Hosted Clusters em namespaces distintos.
- Configurar operações de backup e restore baseadas em labels.

Para nosso futuro planejamento de produção, considero importante avaliarmos uma estrutura semelhante a:

```text
Management Cluster
│
├── hypershift
│
├── hc-prod-01
├── hc-prod-02
├── hc-hml-01
└── hc-dev-01
```

Esses nomes são uma proposta de organização administrativa. Os namespaces gerados internamente pelo HyperShift deverão ser identificados e respeitados de acordo com a configuração efetivamente utilizada.

📖 [Creating a hosted cluster with the KubeVirt platform by using the CLI — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_create_hc_cli)

---

# 13. Reconciliação na prática — Pausando um Hosted Cluster

Existe uma funcionalidade documentada que demonstra muito bem a relação entre `HostedCluster` e `HostedControlPlane`.

A Red Hat permite pausar a reconciliação desses recursos utilizando:

```yaml
spec:
  pausedUntil: "true"
```

Essa funcionalidade pode ser utilizada em situações como:

- Backup de etcd.
- Restore de etcd.
- Diagnóstico de problemas no Hosted Cluster.
- Diagnóstico de problemas no Hosted Control Plane.

## 13.1. Pausa por tempo indeterminado

O comando documentado, adaptado para nosso exemplo, seria:

```bash
oc patch -n clusters \
  hostedclusters/hcp-prod-01 \
  --type=merge \
  -p '{"spec":{"pausedUntil":"true"}}'
```

Observe que `"true"` é uma string nesse exemplo documentado.

Quando o campo é preenchido no `HostedCluster`, a documentação informa que ele é automaticamente adicionado ao recurso `HostedControlPlane` associado.

```mermaid
sequenceDiagram
    participant ADM as Administrador
    participant HC as HostedCluster
    participant HCP as HostedControlPlane

    ADM->>HC: spec.pausedUntil = "true"
    HC->>HCP: Propagação automática do campo
    Note over HC,HCP: Reconciliação pausada
```

## 13.2. Pausa até um horário específico

Também é possível utilizar um timestamp.

Exemplo ilustrativo:

```yaml
spec:
  pausedUntil: "2030-01-15T03:00:00Z"
```

Utilize um horário apropriado à janela de manutenção, considerando UTC.

## 13.3. Verificando a pausa

No HostedCluster:

```bash
oc get hostedcluster hcp-prod-01 \
  -n clusters \
  -o jsonpath='{.spec.pausedUntil}{"\n"}'
```

No HostedControlPlane:

```bash
oc get hostedcontrolplane <nome> \
  -n <namespace-do-control-plane> \
  -o jsonpath='{.spec.pausedUntil}{"\n"}'
```

## 13.4. Retomando a reconciliação

Para remover o campo:

```bash
oc patch -n clusters \
  hostedclusters/hcp-prod-01 \
  --type=merge \
  -p '{"spec":{"pausedUntil":null}}'
```

> **Cuidado em produção**
>
> Os comandos de pausa alteram o comportamento de reconciliação do ambiente. Utilize-os em um laboratório ou em uma operação planejada.
>
> A pausa da reconciliação de HC e HCP não deve ser interpretada como uma garantia de suspensão das VMs, dos workloads ou de todos os controllers relacionados ao NodePool. Esse escopo adicional não foi confirmado pela documentação recuperada.

Essa funcionalidade é particularmente interessante para troubleshooting porque fornece um exemplo documentado de propagação automática entre duas APIs do HyperShift.

📖 [Pausing the reconciliation of a hosted cluster and hosted control plane — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hosted_control_planes_pause_reconciliation)

---

# 14. Troubleshooting orientado à reconciliação

Vamos estabelecer um método inicial para investigar problemas.

Imagine que você executou a criação de um Hosted Cluster com três workers e, após algum tempo, ele ainda não está operacional.

A documentação de criação com KubeVirt indica que um cluster com workers virtuais normalmente leva de 10 a 15 minutos para ser completamente provisionado.

Esse tempo é uma referência documental, não um SLA.

## 14.1. Primeira camada — HostedCluster

```bash
oc get hostedclusters -A
```

Depois:

```bash
oc get hostedcluster hcp-prod-01 \
  -n clusters \
  -o yaml
```

Analise:

- Release solicitada.
- Condições reportadas.
- Estado de disponibilidade.
- Estado de progresso.
- Existência de `pausedUntil`.

Para visualizar as condições de forma mais objetiva:

```bash
oc get hostedcluster hcp-prod-01 \
  -n clusters \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.message}{"\n"}{end}'
```

## 14.2. Segunda camada — HostedControlPlane

```bash
oc get hostedcontrolplanes -A
```

Perguntas que precisamos responder:

- O recurso existe?
- A release desejada foi propagada?
- O recurso está com a reconciliação pausada?
- Quais condições e mensagens estão sendo reportadas?

## 14.3. Terceira camada — Componentes do control plane

```bash
oc get pods \
  -n <namespace-do-control-plane> \
  -o wide
```

O objetivo é identificar em qual componente o provisionamento apresenta dificuldades.

Por exemplo:

```text
NAME                     READY   STATUS
cluster-api-xxxxx        1/1     Running
capi-provider-xxxxx      1/1     Running
catalog-operator-xxxxx   2/2     Running
```

Os nomes acima seguem os exemplos recuperados da documentação.

## 14.4. Quarta camada — NodePool

```bash
oc get nodepools -A
```

```bash
oc get nodepool general \
  -n clusters \
  -o yaml
```

Verifique especialmente:

- Release desejada.
- Condições reportadas.
- Validação da imagem.
- Mensagens de erro disponíveis.

## 14.5. Quinta camada — Infraestrutura virtual e workers

No Management Cluster:

```bash
oc get virtualmachines -A
```

No Hosted Cluster, utilizando seu contexto:

```bash
oc --context=hcp-prod-01 get nodes -o wide
```

A finalidade é correlacionar a disponibilidade da infraestrutura virtual com o registro dos workers na API do Hosted Cluster.

Os comandos de inspeção são exemplos somente leitura. Nenhum comando foi executado contra um ambiente seu.

---

# 15. Árvore de decisão para troubleshooting

```mermaid
flowchart TD
    START["Hosted Cluster não operacional"]

    START --> HC{"HostedCluster existe?"}

    HC -->|Não| CREATE["Investigar solicitação de criação"]

    HC -->|Sim| PAUSE{"Reconciliação pausada?"}

    PAUSE -->|Sim| CHECK["Identificar motivo da pausa"]

    PAUSE -->|Não| HCP{"HostedControlPlane existe?"}

    HCP -->|Não| HO["Investigar gerenciamento pelo HyperShift"]

    HCP -->|Sim| CP{"Control plane disponível?"}

    CP -->|Não| CPO["Investigar componentes do control plane"]

    CP -->|Sim| NP{"NodePool está configurado?"}

    NP -->|Não| NPC["Verificar capacidade solicitada"]

    NP -->|Sim| VM{"VMs disponíveis?"}

    VM -->|Não| VIRT["Investigar provisionamento e virtualização"]

    VM -->|Sim| NODE{"Workers Ready?"}

    NODE -->|Não| JOIN["Investigar integração dos workers"]

    NODE -->|Sim| APP["Investigar workloads e serviços"]
```

Essa árvore é uma proposta didática de investigação baseada nas dependências documentadas. Ela ajuda a localizar a camada do problema antes de iniciar intervenções.

O objetivo é evitar alguns erros operacionais recorrentes:

- Investigar a VM quando o control plane ainda não está disponível.
- Investigar o HyperShift quando o problema está restrito a uma aplicação.
- Considerar a existência de um NodePool como prova de que os workers estão operacionais.
- Interpretar uma release configurada como uma atualização concluída.

---

# 16. Cenários práticos de diagnóstico

## Cenário 1 — Control plane disponível, nenhum worker operacional

Imagine o seguinte estado:

```text
HostedCluster:
  Available: True
  Progressing: False

NodePool:
  ValidReleaseImage: True

Workers:
  0 Ready
```

### Interpretação

O control plane pode estar disponível mesmo sem workers anexados. Essa possibilidade é explicitamente documentada pela Red Hat.

O próximo domínio de investigação é o data plane.

Eu começaria correlacionando:

1. Configuração do NodePool.
2. Condições do NodePool.
3. Existência das VMs.
4. Estado das VMs.
5. Registro dos workers no Hosted Cluster.

O fato de a API estar acessível não elimina um problema na infraestrutura de workers.

---

## Cenário 2 — Upgrade solicitado, mas o control plane permanece na versão anterior

Considere:

```text
HostedCluster.spec.release:       4.22.3
HostedControlPlane.spec.release:  4.22.2
```

### Interpretação

Existe uma divergência entre a configuração solicitada e a configuração observada no recurso associado.

A investigação inicial deveria considerar:

- Reconciliação pausada.
- Condições do HostedCluster.
- Mensagens de validação da release.
- Progresso da atualização.
- Persistência da divergência ao longo do tempo.

Se a nova release já tiver sido propagada ao `HostedControlPlane`, o foco de investigação passa para o rollout dos componentes associados à nova versão.

---

## Cenário 3 — Vários Hosted Clusters apresentam problemas simultaneamente

Imagine dez Hosted Clusters.

Cinco começam a apresentar dificuldades de provisionamento de novos workers, mas os control planes existentes continuam acessíveis.

Uma análise operacional inicial deveria procurar dependências compartilhadas:

- Gerenciamento dos NodePools.
- Infraestrutura de virtualização.
- Capacidade física.
- Armazenamento utilizado pelas VMs.
- Conectividade da infraestrutura.

O objetivo é determinar se existe uma causa comum antes de iniciar cinco investigações independentes.

Essa é uma hipótese de diagnóstico derivada da arquitetura, sem atribuir previamente a falha a um controller específico.

---

# 17. Modelo mental definitivo desta aula

Se você precisar memorizar uma única representação, recomendo esta:

```mermaid
flowchart TB
    MCE["Multicluster Engine"]
    HO["HyperShift Operator"]

    MCE --> HO

    HO --> HC["HostedCluster"]

    HC --> HCP["HostedControlPlane"]
    HC --> NP["NodePool"]

    HCP --> CPO["Control Plane Operator"]

    CPO --> API["API Server"]
    CPO --> CVO["Cluster Version Operator"]
    CPO --> CORE["Componentes do Control Plane"]

    NP -.-> INFRA["Infraestrutura de workers"]
    INFRA -.-> VM["VMs KubeVirt"]

    VM --> NODE["Workers do Hosted Cluster"]

    API <--> NODE

    style MCE fill:#e1bee7,stroke:#7b1fa2,color:#111
    style HO fill:#bbdefb,stroke:#1565c0,color:#111
    style HC fill:#bbdefb,stroke:#1565c0,color:#111
    style HCP fill:#ffe0b2,stroke:#ef6c00,color:#111
    style CPO fill:#ffe0b2,stroke:#ef6c00,color:#111
    style NP fill:#c8e6c9,stroke:#2e7d32,color:#111
    style VM fill:#c8e6c9,stroke:#2e7d32,color:#111
```

| Recurso ou componente | Pergunta operacional |
|---|---|
| MCE | Qual versão suportada do HyperShift está disponível? |
| HyperShift Operator | O ciclo de vida do Hosted Cluster está sendo gerenciado? |
| HostedCluster | Qual é a configuração desejada do cluster? |
| HostedControlPlane | Qual configuração do control plane está sendo reconciliada? |
| Control Plane Operator | Como os componentes do control plane estão sendo operados? |
| Cluster Version Operator | Como está evoluindo o rollout da versão OpenShift? |
| NodePool | Qual conjunto de workers foi solicitado? |
| VirtualMachine | A infraestrutura virtual do worker está disponível? |
| Node | O worker está operacional no Hosted Cluster? |

---

# 18. Referências oficiais consultadas

| Assunto | Documentação |
|---|---|
| HyperShift Operator e Control Plane Operator | [Versioning for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2) |
| Relação com MCE e ACM | [Relationship between hosted control planes, multicluster engine Operator, and RHACM](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_mce_acm_relationship_intro_4) |
| Compatibilidade | [Support matrix for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-hcp_support_matrix) |
| Reconciliação da release do control plane | [Updating a control plane in a hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/upgrade-hcp_update_ocp_hc_2) |
| Versionamento de NodePools | [Updating node pools in a hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_update_node_pools) |
| Pausa da reconciliação | [Pausing the reconciliation of a hosted cluster and hosted control plane](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hosted_control_planes_pause_reconciliation) |
| Provisionamento KubeVirt | [Creating a hosted cluster with the KubeVirt platform by using the CLI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_create_hc_cli) |
| Gerenciamento sobre virtualização | [Manage hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_manage_virt_con_2) |
| Observabilidade | [Control plane metrics for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-hcp_cp_metrics_overview) |

---

# Fase 1 — Arquitetura e fundamentos do HCP

<a name="aula-03"></a>

## Aula 3 — Ciclo de vida de um worker no OpenShift Virtualization

[↑ Voltar ao índice](#indice)

# 1. Objetivo desta aula

Vamos acompanhar o nascimento de um worker desde o momento em que um administrador solicita capacidade computacional até o momento em que o worker está `Ready` e disponível para executar aplicações.

Utilizaremos o seguinte cenário de referência:

| Componente | Configuração |
|---|---|
| Management Cluster | `mgmt-01` |
| Versão | OpenShift 4.22 |
| Plataforma | Bare metal |
| Virtualização | OpenShift Virtualization 4.22 |
| Hosted Cluster | `hcp-prod-01` |
| Plataforma do Hosted Cluster | KubeVirt |
| NodePool | `general` |
| Quantidade de workers | 3 |
| CPU por worker | 8 vCPUs |
| Memória por worker | 32 GiB |

Os valores de CPU e memória são exemplos didáticos, sem representar uma recomendação de dimensionamento.

Vamos acompanhar especificamente o provisionamento de um desses três workers.

---

# 2. Visão completa do ciclo de vida

Antes de detalharmos cada componente, observe o fluxo geral.

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster — OpenShift 4.22"]

        subgraph HYPER["Camada HyperShift"]
            HC["HostedCluster"]
            NP["NodePool"]
            HO["HyperShift Operator"]

            HC --> NP
            NP --> HO
        end

        subgraph CAPI["Camada de provisionamento"]
            CA["Cluster API"]
            CAP["CAPI Provider"]
            INTER["Recursos intermediários de infraestrutura"]

            CA -.-> CAP
            CAP -.-> INTER
        end

        subgraph KUBEVIRT["Camada OpenShift Virtualization"]
            VM["VirtualMachine"]
            VMI["VirtualMachineInstance"]
            VC["virt-controller"]
            VL["Pod virt-launcher"]
            VH["virt-handler"]
            QEMU["libvirt / QEMU"]

            VM --> VMI
            VMI --> VC
            VC --> VL
            VH --> VL
            VL --> QEMU
        end

        HO -.-> CA
        INTER -.-> VM

        subgraph HCP["Hosted Control Plane"]
            API["Kube API Server"]
            IGN["Endpoint Ignition"]
            APPROVER["Machine Approver"]
        end
    end

    subgraph GUEST["Interior da VM worker"]
        OS["Sistema operacional"]
        BOOT["Bootstrap e configuração"]
        KUBELET["Kubelet"]
    end

    QEMU --> OS
    OS --> BOOT
    IGN -.-> BOOT
    BOOT --> KUBELET
    KUBELET --> API
    APPROVER -.-> API

    API --> NODE["Node registrado"]
    NODE --> READY["Node Ready"]

    style HYPER fill:#e3f2fd,stroke:#1565c0,color:#111
    style CAPI fill:#fff8e1,stroke:#f57f17,color:#111
    style KUBEVIRT fill:#ede7f6,stroke:#512da8,color:#111
    style HCP fill:#e0f2f1,stroke:#00796b,color:#111
    style GUEST fill:#e8f5e9,stroke:#2e7d32,color:#111
    style READY fill:#2e7d32,stroke:#1b5e20,color:#fff
```

Podemos dividir o processo em sete etapas:

| Etapa | Processo | Camada |
|---|---|---|
| 1 | Declaração da capacidade desejada | HyperShift |
| 2 | Reconciliação do NodePool | HyperShift |
| 3 | Provisionamento da infraestrutura | Cluster API e provider |
| 4 | Criação e inicialização da VM | OpenShift Virtualization |
| 5 | Bootstrap do sistema operacional | Sistema operacional e Ignition |
| 6 | Registro e autenticação do kubelet | Hosted Control Plane |
| 7 | Worker operacional | Hosted Cluster |

Vamos aprofundar cada uma dessas etapas.

---

# 3. Etapa 1 — Criação do NodePool

## 3.1. O ponto de entrada do provisionamento

Na arquitetura HyperShift, o `NodePool` representa um conjunto escalável de workers associado a um Hosted Cluster.

A documentação do OpenShift 4.22 estabelece que um `HostedCluster` pode possuir um control plane funcional sem nenhum worker associado.

É o `NodePool` que representa a capacidade computacional que desejamos disponibilizar ao cluster.

```mermaid
flowchart TB
    HC["HostedCluster hcp-prod-01"]

    HCP["HostedControlPlane"]
    NP["NodePool general"]

    HC --> HCP
    HC --> NP

    NP --> W1["Worker 01"]
    NP --> W2["Worker 02"]
    NP --> W3["Worker 03"]
```

📖 [Versioning for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)

## 3.2. Criação utilizando a CLI hcp

A documentação da plataforma KubeVirt apresenta o comando:

```bash
hcp create cluster kubevirt
```

Entre os parâmetros disponíveis, estão:

| Parâmetro | Finalidade |
|---|---|
| `--name` | Nome do Hosted Cluster |
| `--node-pool-replicas` | Quantidade inicial de workers |
| `--memory` | Memória configurada para os workers |
| `--cores` | Quantidade de cores |
| `--pull-secret` | Arquivo de pull secret |
| `--release-image` | Imagem de release do OpenShift |
| `--etcd-storage-class` | StorageClass utilizada pelo etcd |
| `--arch` | Arquitetura do NodePool |

Um exemplo parcial, utilizando nosso cenário:

```bash
hcp create cluster kubevirt \
  --name hcp-prod-01 \
  --node-pool-replicas 3 \
  --memory 32Gi \
  --cores 8 \
  --pull-secret /path/pull-secret.json \
  --release-image "${RELEASE_IMAGE}" \
  --etcd-storage-class "${ETCD_STORAGE_CLASS}"
```

> Este comando demonstra os parâmetros relacionados à arquitetura estudada. Ainda precisaremos validar os demais requisitos de rede, storage, acesso e configuração antes de executá-lo em um ambiente real.

### Um detalhe importante

A documentação informa que `--node-pool-replicas` deve receber um valor igual ou superior a zero para criar o número correspondente de réplicas.

Portanto, a solicitação inicial de workers pode ser tratada separadamente da disponibilidade do control plane.

📖 [Creating a hosted cluster with the KubeVirt platform by using the CLI — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_create_hc_cli)

---

## 3.3. Inspecionando o NodePool

Todos os comandos desta seção são executados contra o **Management Cluster**.

Primeiramente, identifique os NodePools:

```bash
oc --context=mgmt-01 get nodepools -A
```

Depois, inspecione o recurso:

```bash
oc --context=mgmt-01 get nodepool general \
  -n clusters \
  -o yaml
```

O namespace `clusters` é ilustrativo e segue os exemplos da documentação. Em um ambiente real, utilize o namespace identificado no primeiro comando.

Para verificar a versão desejada:

```bash
oc --context=mgmt-01 get nodepool general \
  -n clusters \
  -o jsonpath='{.spec.release.image}{"\n"}'
```

Para verificar as condições:

```bash
oc --context=mgmt-01 get nodepool general \
  -n clusters \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\t"}{.message}{"\n"}{end}'
```

Uma condição documentada é:

```yaml
status:
  conditions:
    - type: ValidReleaseImage
      status: "True"
      reason: AsExpected
      message: "Using release image: quay.io/openshift-release-dev/ocp-release:4.22.0-x86_64"
```

A versão é ilustrativa.

Essa condição indica que a imagem de release foi considerada válida naquele contexto.

Ela ainda não confirma que:

- As máquinas virtuais foram criadas.
- Os discos foram disponibilizados.
- O sistema operacional inicializou.
- O kubelet conseguiu se autenticar.
- Os nodes estão `Ready`.

📖 [Updating node pools in a hosted cluster — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_update_node_pools)

---

# 4. Etapa 2 — Reconciliação do NodePool

Quando o recurso `NodePool` é criado ou alterado, passa a existir uma configuração declarativa de capacidade que precisa ser materializada pela infraestrutura.

Por exemplo:

```text
Capacidade desejada: 3 workers
Capacidade existente: 0 workers
```

O resultado esperado é o provisionamento da capacidade correspondente.

## 4.1. Configuração dos workers

Uma das diferenças mais interessantes em relação ao modelo tradicional do OpenShift é como a configuração de máquinas pode ser fornecida ao NodePool.

A documentação 4.22 apresenta um mecanismo baseado em:

- Um `ConfigMap` no Management Cluster.
- Um objeto `MachineConfig` armazenado dentro desse ConfigMap.
- Uma referência ao ConfigMap no `NodePool`.

```mermaid
flowchart LR
    subgraph MGMT["Management Cluster"]
        CM["ConfigMap"]
        MC["MachineConfig"]
        NP["NodePool"]

        CM --> MC
        NP --> CM
    end

    MC -.-> CONFIG["Configuração dos workers"]
```

### Exemplo didático de ConfigMap

O exemplo abaixo adapta a estrutura documentada para representar a criação de um arquivo de laboratório.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: worker-custom-config
  namespace: clusters
data:
  config: |
    apiVersion: machineconfiguration.openshift.io/v1
    kind: MachineConfig
    metadata:
      name: worker-custom-config
      labels:
        machineconfiguration.openshift.io/role: worker
    spec:
      config:
        ignition:
          version: 3.2.0
        storage:
          files:
            - path: /etc/hcp-lab
              mode: 420
              overwrite: true
              contents:
                source: data:,hcp-prod-01
```

A referência no NodePool seria representada pelo seguinte fragmento:

```yaml
kind: NodePool
metadata:
  name: general
  namespace: clusters
spec:
  config:
    - name: worker-custom-config
```

### Entendendo a configuração

| Campo | Finalidade |
|---|---|
| `data.config` | Armazena o conteúdo do MachineConfig |
| `machineconfiguration.openshift.io/role` | Identifica a configuração destinada aos workers |
| `ignition.version` | Versão da especificação Ignition utilizada no exemplo documentado |
| `storage.files` | Configuração de arquivos |
| `mode: 420` | Representação decimal da permissão `0644` |
| `spec.config` | Referência à configuração pelo NodePool |

> **Atenção:** utilize esse exemplo para compreender a relação entre os recursos. Não o aplique em produção sem validar os impactos sobre os workers existentes e o comportamento de atualização do NodePool.

Essa configuração é especialmente relevante para profissionais acostumados a trabalhar diretamente com MachineConfigs em clusters standalone.

No modelo apresentado pela documentação de HCP, existe um mecanismo para fornecer configurações de máquinas pelo Management Cluster, utilizando o NodePool como ponto de associação.

📖 [Configure node pools for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-configuring_node_pools_for_hcp_2)

---

# 5. Etapa 3 — Cluster API e provisionamento da infraestrutura

Este é o trecho para o qual precisamos manter maior rigor documental.

A documentação oficial de criação de um Hosted Cluster na plataforma KubeVirt apresenta, entre os pods do namespace associado ao control plane:

```text
NAME                                     READY   STATUS
capi-provider-5cc7b74f47-n5gkr           1/1     Running
catalog-operator-5f799567b7-fd6jw        2/2     Running
cluster-api-6bbc867966-l4dwl             1/1     Running
```

Conseguimos confirmar a presença dos seguintes componentes:

- `cluster-api`
- `capi-provider`

## 5.1. O que está confirmado e o que permanece pendente

| Recurso | Situação documental nesta consulta |
|---|---|
| `NodePool` | ✅ Confirmado |
| `cluster-api` | ✅ Presença do componente confirmada |
| `capi-provider` | ✅ Presença do componente confirmada |
| `MachineDeployment` | ⚠️ Participação específica pendente |
| `MachineSet` | ⚠️ Participação específica pendente |
| `Machine` | ⚠️ Cadeia específica pendente |
| `KubevirtMachine` | ⚠️ Participação específica pendente |
| `VirtualMachine` | ✅ Confirmada |
| `VirtualMachineInstance` | ✅ Confirmada na arquitetura KubeVirt |
| `virt-launcher` | ✅ Confirmado |
| `Node` | ✅ Confirmado |

Essa limitação não significa que os recursos intermediários não existam. Significa que ainda não conseguimos estabelecer documentalmente sua participação e suas relações exatas nesse fluxo.

## 5.2. Como investigar essa camada no ambiente

Podemos utilizar a descoberta de APIs do próprio Management Cluster para identificar os recursos disponibilizados.

```bash
oc --context=mgmt-01 api-resources \
  | grep -Ei 'machine|kubevirt|nodepool|hypershift'
```

Esse comando permite descobrir:

- Nomes dos recursos disponíveis.
- Grupos de API.
- Versões disponibilizadas.
- Se os recursos possuem escopo de namespace.

Para identificar os componentes de gerenciamento:

```bash
oc --context=mgmt-01 get pods -A \
  | grep -E 'cluster-api|capi-provider'
```

Depois de identificar o namespace e os pods reais:

```bash
oc --context=mgmt-01 get pods \
  -n <namespace-do-control-plane> \
  -o wide
```

### Como investigar relações de propriedade

É possível examinar os metadados de um recurso descoberto:

```bash
oc --context=mgmt-01 get <recurso> <nome> \
  -n <namespace> \
  -o jsonpath='{.metadata.ownerReferences}{"\n"}'
```

O objetivo é identificar se o objeto possui referências de propriedade para outros recursos.

Uma cadeia de `ownerReferences`, quando presente, ajuda a demonstrar relações de propriedade declaradas no ambiente. Ela não descreve necessariamente todas as relações de reconciliação entre os controllers.

Esses comandos são exemplos de investigação somente leitura. Não foram executados em um ambiente seu.

📖 [Creating a hosted cluster with the KubeVirt platform by using the CLI — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_create_hc_cli)

---

# 6. Etapa 4 — Criação da VirtualMachine no OpenShift Virtualization

A partir deste ponto, temos documentação específica do Red Hat OpenShift Virtualization 4.22 descrevendo os componentes internos envolvidos na execução da VM.

Esta é uma das partes mais importantes para você, considerando sua experiência anterior com VMware.

## 6.1. Arquitetura interna da virtualização

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        subgraph CONTROL["Componentes de gerenciamento da virtualização"]
            VO["virt-operator"]
            API["virt-api"]
            VC["virt-controller"]

            VO --> API
            VO --> VC
        end

        VM["VirtualMachine"]
        VMI["VirtualMachineInstance"]

        VM --> VMI
        VMI --> VC

        subgraph HOST["Servidor físico — Worker do Management Cluster"]
            VH["virt-handler"]

            subgraph POD["Pod virt-launcher"]
                LIB["libvirt"]
                QEMU["QEMU"]
                GUEST["VM Worker do Hosted Cluster"]

                LIB --> QEMU
                QEMU --> GUEST
            end

            VH --> POD
        end

        VC --> POD
    end
```

A documentação do OpenShift Virtualization 4.22 identifica diretamente as responsabilidades de cada um desses componentes.

📖 [OpenShift Virtualization Operator — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_virt_operator)

---

## 6.2. virt-operator

O `virt-operator` é responsável por disponibilizar, atualizar e administrar os componentes do OpenShift Virtualization.

Ele também disponibiliza tipos de instância e preferências comuns.

Na perspectiva de gerenciamento, encontra-se acima dos componentes que executam as operações individuais de virtualização.

O inventário inicial pode ser realizado com:

```bash
oc --context=mgmt-01 get deployments -A \
  | grep virt-operator
```

### Por que ele é importante?

Imagine que você precisa investigar uma falha na infraestrutura de virtualização que afeta vários Hosted Clusters.

A análise do `virt-operator` ajuda a determinar o estado da camada responsável pela administração dos componentes de virtualização.

Uma VM individual com problemas exige também a inspeção dos componentes responsáveis por aquela instância.

---

## 6.3. virt-api

A documentação define o `virt-api` como o servidor HTTP que fornece o ponto de entrada dos fluxos relacionados à virtualização.

Sua representação é um `Deployment`.

```bash
oc --context=mgmt-01 get deployments -A \
  | grep virt-api
```

Ele integra as operações de virtualização à infraestrutura de APIs do ambiente.

Na comparação funcional com VMware, você pode pensar nele como parte da camada de exposição das operações administrativas de virtualização.

---

## 6.4. virt-controller

O `virt-controller` possui um papel central no nascimento da VM.

Segundo a documentação oficial 4.22, ele:

1. Observa a criação de uma nova instância de máquina virtual.
2. Cria o pod correspondente.
3. Após o scheduling do pod, atualiza a VM com o nome do node em que ela foi posicionada.

```mermaid
sequenceDiagram
    autonumber

    participant VMI as VirtualMachineInstance
    participant VC as virt-controller
    participant API as API Management Cluster
    participant S as Scheduler
    participant HOST as Node físico

    VMI->>VC: Instância observada

    VC->>API: Criação do pod correspondente

    API->>S: Pod aguardando scheduling

    S->>HOST: Posicionamento do pod

    HOST-->>VC: Posicionamento observado

    VC->>API: Atualização da informação de node
```

Esse é um dos pontos em que a arquitetura KubeVirt se torna particularmente interessante.

Uma VM passa a utilizar os mecanismos de scheduling da infraestrutura OpenShift por meio do pod correspondente à sua execução.

### Comando de inspeção

```bash
oc --context=mgmt-01 get deployments -A \
  | grep virt-controller
```

Para verificar os pods:

```bash
oc --context=mgmt-01 get pods -A \
  | grep virt-controller
```

---

## 6.5. virt-handler

O `virt-handler` é executado como um `DaemonSet`.

A documentação estabelece que ele:

- Atua individualmente nos nodes.
- Monitora alterações nas VMs.
- Instrui o `virt-launcher` a realizar as operações necessárias.

```mermaid
flowchart TB
    subgraph HOST1["Servidor físico 01"]
        VH1["virt-handler"]
        VL1["virt-launcher A"]
        VL2["virt-launcher B"]

        VH1 --> VL1
        VH1 --> VL2
    end

    subgraph HOST2["Servidor físico 02"]
        VH2["virt-handler"]
        VL3["virt-launcher C"]

        VH2 --> VL3
    end

    subgraph HOST3["Servidor físico 03"]
        VH3["virt-handler"]
        VL4["virt-launcher D"]

        VH3 --> VL4
    end
```

### Por que isso é relevante para troubleshooting?

Imagine o seguinte comportamento:

| Servidor físico | Situação |
|---|---|
| `baremetal-01` | VMs inicializam normalmente |
| `baremetal-02` | VMs inicializam normalmente |
| `baremetal-03` | Diversas VMs apresentam falhas |

Nesse cenário, faz sentido investigar os componentes específicos do terceiro servidor, incluindo o `virt-handler`.

Isso é uma hipótese de diagnóstico baseada na responsabilidade documentada do componente.

### Comandos

```bash
oc --context=mgmt-01 get daemonsets -A \
  | grep virt-handler
```

```bash
oc --context=mgmt-01 get pods -A -o wide \
  | grep virt-handler
```

A segunda consulta permite correlacionar cada instância do `virt-handler` com o node físico onde está executando.

---

## 6.6. virt-launcher

O `virt-launcher` é o pod que contém a VM implementada por meio de libvirt e QEMU.

Essa é uma distinção arquitetural fundamental.

```mermaid
flowchart TB
    subgraph BM["Servidor físico Bare Metal"]
        subgraph OCP["Node do Management Cluster"]

            VH["virt-handler"]

            subgraph VL["Pod virt-launcher"]
                LIB["libvirt"]
                QEMU["QEMU"]

                subgraph GUEST["Máquina virtual"]
                    OS["Sistema operacional"]
                    KUBELET["Kubelet"]
                    RUNTIME["Container Runtime"]

                    subgraph APPS["Workloads do Hosted Cluster"]
                        POD1["Pod aplicação 01"]
                        POD2["Pod aplicação 02"]
                    end

                    RUNTIME --> APPS
                end

                LIB --> QEMU
                QEMU --> GUEST
            end

            VH --> VL
        end
    end
```

Observe que temos ambientes de execução em camadas.

Na perspectiva do Management Cluster, existe um pod associado à execução da máquina virtual.

Dentro da máquina virtual, existe o ambiente operacional do worker do Hosted Cluster.

Nesse worker, serão executados os workloads do Hosted Cluster.

### Comando de inspeção

```bash
oc --context=mgmt-01 get pods -A -o wide \
  | grep virt-launcher
```

Exemplo hipotético:

```text
NAMESPACE        NAME                      READY   STATUS    NODE
hcp-prod-01      virt-launcher-w01-abc12   1/1     Running   bm-01
hcp-prod-01      virt-launcher-w02-def34   1/1     Running   bm-02
hcp-prod-01      virt-launcher-w03-ghi56   1/1     Running   bm-03
```

Os nomes dos objetos e namespaces acima são ilustrativos.

> **Ponto essencial:** um pod `virt-launcher` em execução demonstra que existe atividade na camada de virtualização. Ainda precisamos verificar o estado da VM e do worker dentro do Hosted Cluster.

📖 [OpenShift Virtualization Operator — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_virt_operator)

---

# 7. VirtualMachine versus VirtualMachineInstance

Essa distinção precisa ficar muito clara antes de avançarmos para a operação de VMs.

## 7.1. VirtualMachine — VM

A `VirtualMachine` representa a configuração armazenada da máquina virtual.

Conceitualmente, é onde você espera encontrar informações relacionadas à configuração da VM.

## 7.2. VirtualMachineInstance — VMI

A `VirtualMachineInstance` representa a instância virtual ativa, ligada e em execução.

A documentação também informa que é possível criar VMIs independentes de uma VM proprietária.

No nosso estudo, estamos interessados na relação entre a VM gerenciada e sua instância de execução.

```mermaid
flowchart LR
    VM["VirtualMachine<br/>Configuração persistida"]

    VMI["VirtualMachineInstance<br/>Instância ativa"]

    VL["virt-launcher<br/>Pod de execução"]

    QEMU["QEMU<br/>Execução da VM"]

    VM --> VMI
    VMI --> VL
    VL --> QEMU
```

## 7.3. Comparação funcional

| Característica | VirtualMachine | VirtualMachineInstance |
|---|---|---|
| Representação | Configuração da VM | Instância ativa |
| Finalidade | Definição da máquina virtual | Execução da máquina virtual |
| Associação com execução | Configuração de referência | Estado da instância em execução |
| Investigação | Configuração desejada | Estado operacional |
| Relação de exclusão | A exclusão da VM remove sua VMI associada | Pode existir independentemente em outros cenários |

## 7.4. Inspeção dos recursos

```bash
oc --context=mgmt-01 get virtualmachines -A
```

```bash
oc --context=mgmt-01 get virtualmachineinstances -A -o wide
```

Também podemos consultar objetos individuais:

```bash
oc --context=mgmt-01 get virtualmachine <nome-vm> \
  -n <namespace> \
  -o yaml
```

```bash
oc --context=mgmt-01 describe virtualmachineinstance <nome-vmi> \
  -n <namespace>
```

### Comparação com VMware

| VMware | OpenShift Virtualization |
|---|---|
| Configuração armazenada de uma VM | VirtualMachine |
| Instância ligada da VM | VirtualMachineInstance |
| Infraestrutura de execução da VM | virt-launcher, libvirt e QEMU |
| Controle local da virtualização | virt-handler |

Essa comparação é funcional e serve como apoio ao aprendizado.

📖 [Virtual machine instances — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_vmis)

---

# 8. Onde a VM será executada?

Quando existe capacidade física disponível, as VMs criadas por um NodePool podem ser posicionadas em diferentes nodes do Management Cluster.

A documentação 4.22 informa que, por padrão, essas VMs podem ser posicionadas em qualquer node disponível que possua capacidade para executá-las.

Também alerta para a possibilidade de concentração de VMs de um NodePool no mesmo node físico.

## 8.1. Cenário indesejado

```mermaid
flowchart TB
    subgraph BM1["Bare Metal 01"]
        V1["Worker VM 01"]
        V2["Worker VM 02"]
        V3["Worker VM 03"]
    end

    subgraph BM2["Bare Metal 02"]
        FREE2["Capacidade disponível"]
    end

    subgraph BM3["Bare Metal 03"]
        FREE3["Capacidade disponível"]
    end

    style BM1 fill:#ffebee,stroke:#c62828,color:#111
```

## 8.2. Cenário distribuído

```mermaid
flowchart TB
    subgraph BM1["Bare Metal 01"]
        V1["Worker VM 01"]
    end

    subgraph BM2["Bare Metal 02"]
        V2["Worker VM 02"]
    end

    subgraph BM3["Bare Metal 03"]
        V3["Worker VM 03"]
    end

    style BM1 fill:#e8f5e9,stroke:#2e7d32,color:#111
    style BM2 fill:#e8f5e9,stroke:#2e7d32,color:#111
    style BM3 fill:#e8f5e9,stroke:#2e7d32,color:#111
```

A Red Hat documenta a utilização de `topologySpreadConstraint` e do descheduler para preservar a distribuição dessas VMs.

Os perfis mencionados incluem:

- `SoftTopologyAndDuplicates`
- `KubeVirtRelieveAndMigrate`

Estudaremos sua aplicação prática quando chegarmos à administração de virtualização.

Por enquanto, o importante é compreender que a distribuição física dos workers faz parte do ciclo de provisionamento e da disponibilidade do Hosted Cluster.

📖 [Spreading node pool VMs by using topologySpreadConstraint — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_topology_spread_constraint)

---

# 9. Etapa 5 — Bootstrap do sistema operacional e Ignition

Neste momento, a infraestrutura de virtualização já disponibilizou uma máquina virtual.

Ainda precisamos transformar essa VM em um worker operacional.

## 9.1. O que precisa acontecer logicamente?

```mermaid
flowchart TB
    VM["Máquina virtual inicializada"]

    OS["Inicialização do sistema operacional"]

    IGN["Configuração inicial por Ignition"]

    CONFIG["Configurações necessárias ao worker"]

    KUBELET["Inicialização do kubelet"]

    API["API do Hosted Cluster"]

    VM --> OS
    OS --> IGN
    IGN --> CONFIG
    CONFIG --> KUBELET
    KUBELET --> API
```

Esse é um modelo conceitual do bootstrap, limitado aos elementos identificados na documentação consultada.

A documentação de HCP confirma dois elementos importantes:

1. O HostedControlPlane contempla infraestrutura para exposição do endpoint de Ignition.
2. O NodePool pode receber configuração de MachineConfig contendo especificações Ignition por meio de ConfigMaps no Management Cluster.

## 9.2. Qual é a diferença arquitetural em relação ao IPI VMware?

A mudança relevante para nosso estudo está na origem administrativa das configurações.

No ambiente HCP, precisamos considerar:

- O recurso NodePool no Management Cluster.
- Os ConfigMaps associados ao NodePool.
- Os componentes do control plane hospedado.
- A infraestrutura de exposição do endpoint Ignition.
- A VM que precisa receber sua configuração inicial.

Assim, uma VM pode estar operacional do ponto de vista de virtualização e ainda não completar a integração ao Hosted Cluster.

📖 [Configure node pools for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-configuring_node_pools_for_hcp_2)

📖 [Updating a control plane in a hosted cluster — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/upgrade-hcp_update_ocp_hc_2)

---

# 10. Etapa 6 — Registro do kubelet e certificados

A partir daqui, entramos na relação entre o sistema operacional da máquina virtual e a API do Hosted Cluster.

A documentação geral do OpenShift 4.22 descreve a utilização de Certificate Signing Requests (CSRs) no ingresso de máquinas em um cluster.

Ela estabelece que as solicitações de cliente devem ser tratadas antes das solicitações de servidor.

## 10.1. Fluxo conceitual

```mermaid
sequenceDiagram
    autonumber

    participant VM as VM Worker
    participant K as Kubelet
    participant API as API Hosted Cluster
    participant CSR as Certificate Signing Requests
    participant APPROVER as Mecanismo de aprovação

    VM->>K: Inicialização do kubelet

    K->>API: Solicitação de ingresso

    API->>CSR: Solicitação de certificado de cliente

    CSR->>APPROVER: Avaliação da solicitação

    APPROVER-->>CSR: Aprovação quando aplicável

    CSR-->>K: Disponibilização do certificado

    K->>API: Comunicação autenticada

    K->>API: Registro e atualização do Node
```

Este diagrama representa o processo geral de ingresso documentado para o OpenShift. O mecanismo exato de aprovação automática adotado na plataforma HCP com KubeVirt ainda precisa ser confirmado de maneira específica.

A documentação de HostedControlPlane identifica o componente Machine Approver entre seus artefatos.

## 10.2. Onde devemos consultar as CSRs?

Para investigar o ingresso do worker no Hosted Cluster, utilize o contexto da API desse Hosted Cluster.

```bash
oc --context=hcp-prod-01 get csr
```

Exemplo adaptado da documentação geral:

```text
NAME        AGE   REQUESTOR                                                   CONDITION
csr-8b2br   2m    system:serviceaccount:openshift-machine-config-operator:node-bootstrapper   Pending
csr-8vnps   2m    system:serviceaccount:openshift-machine-config-operator:node-bootstrapper   Approved
```

Esse exemplo demonstra o formato geral da consulta. Não estabelece que o requestor será necessariamente idêntico em um Hosted Cluster KubeVirt.

Para inspecionar uma solicitação:

```bash
oc --context=hcp-prod-01 describe csr <nome-da-csr>
```

Ou:

```bash
oc --context=hcp-prod-01 get csr <nome-da-csr> \
  -o yaml
```

## 10.3. Por que isso é importante?

A documentação alerta que uma máquina pode ainda não aparecer na saída de `oc get nodes` enquanto determinadas CSRs não forem aprovadas.

Assim, durante o diagnóstico, o seguinte cenário é possível:

| Componente | Estado |
|---|---|
| VirtualMachine | Existente |
| VirtualMachineInstance | Ativa |
| virt-launcher | Running |
| Sistema operacional | Inicializado |
| Solicitação de ingresso | Pendente |
| Node | Ainda ausente |

> **Cuidado em produção:** não aprove indiscriminadamente CSRs pendentes. A documentação de aprovação recuperada é genérica do OpenShift 4.22. Ela não estabelece que a aprovação manual seja uma etapa normal do provisionamento de Hosted Clusters KubeVirt.

📖 [Approve the certificate signing requests for your machines — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-installation_approve_csrs_generic)

---

# 11. Etapa 7 — Registro do Node e condição Ready

Quando o worker aparece na API do Hosted Cluster, você passa a conseguir visualizar seu estado por meio do recurso `Node`.

```bash
oc --context=hcp-prod-01 get nodes
```

Durante a inicialização, podemos ter uma situação ilustrativa como:

```text
NAME                STATUS     ROLES    AGE
hcp-prod-worker-01  Ready      worker   10m
hcp-prod-worker-02  Ready      worker   10m
hcp-prod-worker-03  NotReady   worker   25s
```

Posteriormente, o resultado esperado é:

```text
NAME                STATUS   ROLES    AGE
hcp-prod-worker-01  Ready    worker   12m
hcp-prod-worker-02  Ready    worker   12m
hcp-prod-worker-03  Ready    worker   2m
```

## 11.1. Investigando o estado do Node

```bash
oc --context=hcp-prod-01 get nodes -o wide
```

Essa consulta fornece informações adicionais, como:

- Endereço IP interno.
- Versão do sistema operacional.
- Versão do kernel.
- Container runtime.
- Versão do Kubernetes.

Para uma investigação detalhada:

```bash
oc --context=hcp-prod-01 describe node hcp-prod-worker-03
```

Podemos consultar as condições individualmente:

```bash
oc --context=hcp-prod-01 get node hcp-prod-worker-03 \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\t"}{.message}{"\n"}{end}'
```

Exemplo didático de resultado saudável:

```text
MemoryPressure   False
DiskPressure     False
PIDPressure      False
Ready            True
```

## 11.2. Interpretando as condições

| Condição | Estado normalmente desejado | Investigação |
|---|---|---|
| `Ready` | `True` | Disponibilidade operacional do node |
| `MemoryPressure` | `False` | Pressão de memória |
| `DiskPressure` | `False` | Pressão de armazenamento local |
| `PIDPressure` | `False` | Pressão relacionada à disponibilidade de processos |

Nesse momento, o worker está registrado e reportando disponibilidade.

Para determinar se ele pode receber uma aplicação específica, ainda deverão ser considerados fatores de scheduling, como taints, restrições e recursos disponíveis.

📖 [About listing all the nodes in a cluster — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-nodes_nodes_viewing_listing)

---

# 12. A mesma máquina vista pelas diferentes camadas

Este é um dos conceitos que você precisa dominar para sustentar a arquitetura.

Um único worker possui várias representações administrativas.

```mermaid
flowchart TB
    NP["NodePool general"]

    subgraph MANAGEMENT["Management Cluster"]

        VM["VirtualMachine"]
        VMI["VirtualMachineInstance"]
        POD["Pod virt-launcher"]

        subgraph PHYSICAL["Servidor Bare Metal"]
            QEMU["QEMU / libvirt"]
            GUEST["Sistema operacional da VM"]
        end

        VM --> VMI
        VMI --> POD
        POD --> QEMU
        QEMU --> GUEST
    end

    subgraph HOSTED["Hosted Cluster"]
        NODE["Node"]
        APPS["Pods de aplicações"]

        NODE --> APPS
    end

    NP -.-> VM
    GUEST --> NODE
```

| Representação | Onde consultar | O que representa |
|---|---|---|
| NodePool | Management Cluster | Capacidade desejada |
| VirtualMachine | Management Cluster | Configuração da VM |
| VirtualMachineInstance | Management Cluster | Instância ativa |
| virt-launcher | Management Cluster | Pod de execução da VM |
| virt-handler | Management Cluster | Controle local da virtualização |
| Node físico | Management Cluster | Infraestrutura computacional |
| Node virtual | Hosted Cluster | Worker registrado |
| Pods de aplicação | Hosted Cluster | Workloads executados |

Vamos imaginar um chamado de produção:

> O worker `hcp-prod-worker-03` está indisponível.

A investigação precisa descobrir em qual dessas representações surgiu o primeiro problema.

---

# 13. Troubleshooting por estágio de provisionamento

## Cenário 1 — NodePool existe, mas nenhuma VM foi criada

### Situação

```text
HostedCluster: Available
NodePool:      Existe
VM:            Ausente
VMI:           Ausente
Node:          Ausente
```

### Camada de investigação

- Configuração do NodePool.
- Condições do NodePool.
- Configuração da release.
- Componentes responsáveis pelo provisionamento.
- Cluster API e provider.

### Comandos iniciais

```bash
oc --context=mgmt-01 get nodepools -A
```

```bash
oc --context=mgmt-01 describe nodepool general \
  -n clusters
```

```bash
oc --context=mgmt-01 get pods -A \
  | grep -E 'cluster-api|capi-provider'
```

```bash
oc --context=mgmt-01 get virtualmachines -A
```

A ausência da VM indica que ainda não chegamos à etapa de execução da máquina virtual.

---

## Cenário 2 — VirtualMachine existe, mas não possui uma instância ativa

### Situação

```text
NodePool:              Existe
VirtualMachine:        Existe
VirtualMachineInstance: Ausente
Node:                  Ausente
```

### Camada de investigação

- Configuração da VM.
- Estado desejado da VM.
- Eventos associados ao recurso.
- Infraestrutura de virtualização.
- Dependências de armazenamento.

### Comandos

```bash
oc --context=mgmt-01 describe vm <nome-vm> \
  -n <namespace>
```

```bash
oc --context=mgmt-01 get vmi \
  -n <namespace>
```

```bash
oc --context=mgmt-01 get events \
  -n <namespace> \
  --sort-by=.metadata.creationTimestamp
```

A distinção entre configuração armazenada e instância ativa é essencial para esse diagnóstico.

---

## Cenário 3 — VMI existe, mas o virt-launcher está Pending

### Situação

```text
VM:              Existe
VMI:             Existe
virt-launcher:   Pending
Node:            Ausente
```

### Camada de investigação

A prioridade passa para o posicionamento do pod e suas dependências no Management Cluster.

Hipóteses iniciais:

- Capacidade física insuficiente.
- Restrições de scheduling.
- Recursos de armazenamento indisponíveis.
- Restrições de distribuição.
- Taints incompatíveis.

### Comandos

```bash
oc --context=mgmt-01 get pods \
  -n <namespace> \
  -o wide
```

```bash
oc --context=mgmt-01 describe pod <virt-launcher-pod> \
  -n <namespace>
```

```bash
oc --context=mgmt-01 get nodes
```

A análise dos eventos do pod é um ponto de partida para determinar o motivo real.

---

## Cenário 4 — VM ativa, mas o Node não aparece

### Situação

```text
VM:              Existe
VMI:             Ativa
virt-launcher:   Running
Node:            Ausente
```

Esse cenário merece atenção especial porque a camada de virtualização aparentemente conseguiu iniciar a máquina.

O foco da investigação avança para:

- Inicialização do sistema operacional.
- Bootstrap.
- Configuração Ignition.
- Conectividade com a API.
- Solicitações de certificados.
- Inicialização do kubelet.

### No Management Cluster

```bash
oc --context=mgmt-01 describe vmi <nome-vmi> \
  -n <namespace>
```

### No Hosted Cluster

```bash
oc --context=hcp-prod-01 get csr
```

```bash
oc --context=hcp-prod-01 get nodes -o wide
```

Uma VM ligada e um worker integrado ao cluster representam marcos diferentes do provisionamento.

---

## Cenário 5 — Node registrado, mas NotReady

### Situação

```text
VM:              Existe
VMI:             Ativa
virt-launcher:   Running
Node:            NotReady
```

Neste ponto, já existe um recurso `Node` na API.

Você poderá utilizar sua experiência tradicional de troubleshooting OpenShift para investigar suas condições.

```bash
oc --context=hcp-prod-01 describe node <worker>
```

```bash
oc --context=hcp-prod-01 get nodes -o wide
```

Paralelamente, mantenha a correlação com a infraestrutura virtual:

```bash
oc --context=mgmt-01 get vmi -A -o wide
```

```bash
oc --context=mgmt-01 get pods -A -o wide \
  | grep virt-launcher
```

Isso permite investigar se o problema está restrito ao sistema operacional do worker ou se existe uma dependência física compartilhada com outros workers.

---

# 14. Árvore de decisão operacional

```mermaid
flowchart TD
    START["Worker não está Ready"]

    START --> CHECKNP{"NodePool existe?"}

    CHECKNP -->|Não| NPERROR["Revisar definição da capacidade"]
    CHECKNP -->|Sim| CHECKVM{"VirtualMachine existe?"}

    CHECKVM -->|Não| PROVISION["Investigar NodePool e provisionamento"]

    CHECKVM -->|Sim| CHECKVMI{"VMI existe e está ativa?"}

    CHECKVMI -->|Não| VMERROR["Investigar configuração e inicialização da VM"]

    CHECKVMI -->|Sim| CHECKPOD{"virt-launcher operacional?"}

    CHECKPOD -->|Não| PODERROR["Investigar pod e node físico"]

    CHECKPOD -->|Sim| CHECKNODE{"Node registrado no Hosted Cluster?"}

    CHECKNODE -->|Não| BOOT["Investigar bootstrap, Ignition, API e CSR"]

    CHECKNODE -->|Sim| READY{"Ready=True?"}

    READY -->|Não| NODEERROR["Investigar condições do Node e kubelet"]

    READY -->|Sim| SUCCESS["Worker operacional"]

    style SUCCESS fill:#2e7d32,stroke:#1b5e20,color:#fff
    style PROVISION fill:#ffebee,stroke:#c62828,color:#111
    style VMERROR fill:#ffebee,stroke:#c62828,color:#111
    style PODERROR fill:#ffebee,stroke:#c62828,color:#111
    style BOOT fill:#ffebee,stroke:#c62828,color:#111
    style NODEERROR fill:#ffebee,stroke:#c62828,color:#111
```

Essa árvore é uma proposta de diagnóstico construída a partir das responsabilidades documentadas dos componentes. Ela serve como referência para localizar o estágio em que o provisionamento deixou de avançar.

---

# 15. Comparação com o provisionamento tradicional no VMware

| Etapa | OpenShift IPI VMware | HCP sobre OpenShift Virtualization |
|---|---|---|
| Solicitação de capacidade | MachineSet | NodePool |
| Plataforma de infraestrutura | vSphere | KubeVirt |
| Definição da VM | Configuração no ambiente VMware | VirtualMachine |
| Instância ativa | VM ligada no ESXi | VirtualMachineInstance |
| Execução da VM | Infraestrutura do ESXi | virt-launcher, libvirt e QEMU |
| Controle local | Componentes de virtualização VMware | virt-handler |
| Posicionamento | Infraestrutura de virtualização VMware | Scheduling integrado ao OpenShift |
| Configuração de máquinas | Modelo tradicional de MachineConfig | Configuração associada ao NodePool por ConfigMap |
| Registro do worker | API do cluster standalone | API do Hosted Cluster |
| Investigação da virtualização | vCenter e ferramentas VMware | Recursos e componentes do Management Cluster |
| Investigação do worker | API OpenShift | API do Hosted Cluster |

A tabela representa analogias funcionais. Os mecanismos internos e as garantias operacionais de cada plataforma possuem diferenças próprias.

---

# 16. Checklist prático de acompanhamento de um provisionamento

Quando tivermos nosso laboratório, poderemos acompanhar o provisionamento utilizando duas sessões de terminal.

## Terminal 1 — Management Cluster

```bash
oc --context=mgmt-01 get hostedclusters -A
```

```bash
oc --context=mgmt-01 get nodepools -A
```

```bash
oc --context=mgmt-01 get virtualmachines -A -w
```

O parâmetro `-w` permite acompanhar alterações dos recursos durante o provisionamento.

Em outras sessões, poderemos observar:

```bash
oc --context=mgmt-01 get vmi -A -w
```

```bash
oc --context=mgmt-01 get pods \
  -n <namespace-das-vms> \
  -o wide \
  -w
```

## Terminal 2 — Hosted Cluster

Após a API do Hosted Cluster estar disponível:

```bash
oc --context=hcp-prod-01 get csr -w
```

```bash
oc --context=hcp-prod-01 get nodes -w
```

### Marcos que queremos observar

| Marco | Evidência |
|---|---|
| 1 | HostedCluster existe |
| 2 | Control plane disponível |
| 3 | NodePool existe |
| 4 | VirtualMachine criada |
| 5 | VirtualMachineInstance criada |
| 6 | virt-launcher posicionado |
| 7 | VM operacional |
| 8 | Processo de ingresso do worker |
| 9 | Node registrado |
| 10 | Node `Ready` |

Alguns desses eventos podem ocorrer simultaneamente. Essa tabela é uma referência de observação e não estabelece uma ordenação rígida de todos os eventos internos.

---

# 17. Resumo dos controllers e componentes

| Componente | Tipo ou representação | Escopo | Responsabilidade |
|---|---|---|---|
| HyperShift Operator | Operator | Management Cluster | Ciclo de vida dos Hosted Clusters |
| Control Plane Operator | Operator | Control plane hospedado | Operação dos componentes associados ao HCP |
| Cluster API | Componente observado | Infraestrutura de provisionamento | Participação exata pendente de detalhamento |
| CAPI Provider | Componente observado | Infraestrutura de provisionamento | Participação exata pendente de detalhamento |
| virt-operator | Operator | Virtualização | Implantação e gerenciamento da virtualização |
| virt-api | Deployment | Virtualização | Entrada das operações de virtualização |
| virt-controller | Deployment | Virtualização | Observação da VMI e criação do pod correspondente |
| virt-handler | DaemonSet | Node físico | Controle local das operações da VM |
| virt-launcher | Pod | Instância da VM | Ambiente de execução da VM |
| libvirt | Componente de virtualização | Execução da VM | Participação na implementação da VM |
| QEMU | Componente de virtualização | Execução da VM | Implementação da execução virtualizada |
| Machine Approver | Componente do HCP | Hosted Control Plane | Participação no processo de aprovação |
| Kubelet | Componente do worker | Sistema operacional da VM | Integração e comunicação do worker com a API |

---

# 18. Referências oficiais consultadas

## OpenShift Container Platform 4.22

| Assunto | Referência |
|---|---|
| HostedCluster e NodePool | [Versioning for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2) |
| Criação do cluster KubeVirt | [Creating a hosted cluster with the KubeVirt platform by using the CLI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_create_hc_cli) |
| Configuração de workers | [Configure node pools for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-configuring_node_pools_for_hcp_2) |
| Reconciliação de versões | [Updating node pools in a hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_update_node_pools) |
| Componentes do control plane | [Updating a control plane in a hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/upgrade-hcp_update_ocp_hc_2) |
| Distribuição das VMs | [Spreading node pool VMs by using topologySpreadConstraint](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_topology_spread_constraint) |
| Certificados e ingresso de máquinas | [Approve the certificate signing requests for your machines](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-installation_approve_csrs_generic) |
| Estado dos nodes | [About listing all the nodes in a cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-nodes_nodes_viewing_listing) |

## Red Hat OpenShift Virtualization 4.22

| Assunto | Referência |
|---|---|
| virt-operator, virt-controller, virt-handler e virt-launcher | [OpenShift Virtualization Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_virt_operator) |
| VirtualMachine e VirtualMachineInstance | [Virtual machine instances](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_vmis) |

---

# Fase 1 — Arquitetura e fundamentos do HCP

<a name="aula-04"></a>

## Aula 4 — Comunicação entre o Hosted Control Plane e os workers KubeVirt

[↑ Voltar ao índice](#indice)

**Versão de referência: Red Hat OpenShift Container Platform 4.22**

---

# 1. Introdução

Na arquitetura tradicional de OpenShift instalada sobre VMware, os masters e workers são máquinas virtuais que normalmente possuem conectividade de rede entre si.

Os componentes do control plane conseguem estabelecer comunicação com os workers utilizando a infraestrutura de rede disponibilizada ao cluster.

Na arquitetura Hosted Control Planes sobre OpenShift Virtualization, existe uma mudança significativa nessa topologia.

Agora temos:

- Um Management Cluster com sua própria infraestrutura de rede.
- Control planes executados como pods no Management Cluster.
- Workers executados como máquinas virtuais KubeVirt.
- Uma rede de pods pertencente a cada Hosted Cluster.
- Uma rede de Services pertencente a cada Hosted Cluster.
- Endpoints que precisam ser disponibilizados entre essas diferentes camadas.

Isso introduz uma questão arquitetural importante:

**Como um API Server executado como pod em um cluster consegue acessar o kubelet de um worker que é uma máquina virtual pertencente a outro cluster?**

A resposta envolve os mecanismos de publicação dos serviços do Hosted Control Plane e o componente **Konnectivity**.

Nesta aula, vamos compreender:

- A comunicação dos workers com o control plane.
- A comunicação do control plane com os workers.
- O funcionamento do túnel reverso do Konnectivity.
- A publicação dos endpoints de API e Ignition.
- As portas e dependências de rede.
- Os fluxos de `oc logs`, `oc exec` e `oc port-forward`.
- Os procedimentos iniciais de troubleshooting.

---

# 2. Comparação com OpenShift tradicional no VMware

## 2.1. Arquitetura tradicional

Considere um cluster OpenShift instalado utilizando IPI sobre VMware.

```mermaid
flowchart TB
    ADMIN["Administrador<br/>oc / kubectl"]

    LB["Load Balancer<br/>API :6443"]

    subgraph VS["VMware vSphere"]

        subgraph CP["Control Plane"]

            M1["Master VM 01"]
            M2["Master VM 02"]
            M3["Master VM 03"]

        end

        subgraph DP["Data Plane"]

            W1["Worker VM 01<br/>Kubelet :10250"]
            W2["Worker VM 02<br/>Kubelet :10250"]
            W3["Worker VM 03<br/>Kubelet :10250"]

        end

        CP <-->|"Conectividade entre máquinas"| DP

    end

    ADMIN --> LB
    LB --> CP
```

Nesse modelo, considerando uma infraestrutura convencional com conectividade direta:

- O kubelet dos workers acessa a API do cluster.
- O API Server consegue alcançar os endpoints dos kubelets.
- Os componentes compartilham uma infraestrutura de rede que permite essa comunicação.

A documentação de fluxos básicos de rede do OpenShift identifica, entre outras, as portas:

| Porta | Protocolo | Serviço |
|---|---|---|
| 6443 | TCP | Kubernetes API Server |
| 10250 | TCP | Kubelet |

Essa topologia serve como nossa referência comparativa.

📖 [Base network flows — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_flow_matrix_common_configure_firewall_rules_for_installation)

---

## 2.2. Arquitetura com Hosted Control Planes

Agora observe o mesmo cenário utilizando HCP sobre OpenShift Virtualization.

```mermaid
flowchart TB

    ADMIN["Administrador<br/>oc / kubectl"]

    subgraph MGMT["Management Cluster — Bare Metal"]

        subgraph NETWORK["Publicação dos serviços"]

            APIEP["Endpoint API"]
            IGNEP["Endpoint Ignition"]
            KONEP["Endpoint Konnectivity"]

        end

        subgraph HCP["Hosted Control Plane"]

            API["Kube API Server"]
            IGN["Ignition Server"]
            KON["Konnectivity Server"]
            ETCD["etcd"]

            API <--> ETCD

        end

        subgraph VIRT["OpenShift Virtualization"]

            subgraph VM1["Worker VM 01"]

                K1["Kubelet"]
                A1["Konnectivity Agent"]
                P1["Application Pods"]

            end

            subgraph VM2["Worker VM 02"]

                K2["Kubelet"]
                A2["Konnectivity Agent"]
                P2["Application Pods"]

            end

        end

        APIEP --> API
        IGNEP --> IGN
        KONEP --> KON

        K1 --> APIEP
        K2 --> APIEP

        A1 --> KONEP
        A2 --> KONEP

        API -.-> KON

    end

    ADMIN --> APIEP

    style HCP fill:#fff3e0,stroke:#ef6c00,color:#111
    style VIRT fill:#e8f5e9,stroke:#2e7d32,color:#111
    style NETWORK fill:#e3f2fd,stroke:#1565c0,color:#111
```

O diagrama representa os relacionamentos funcionais. A quantidade e o posicionamento dos agents são ilustrativos.

A principal diferença arquitetural está na separação entre o local de execução do control plane e o ambiente de execução dos workers.

O Konnectivity fornece um mecanismo para estabelecer conectividade do control plane em direção ao data plane utilizando um túnel reverso iniciado a partir do lado dos compute nodes.

📖 [Egress requirements for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_egress_reqs_2)

---

# 3. As diferentes redes envolvidas

Antes de estudar o Konnectivity, precisamos separar os domínios de rede existentes nessa arquitetura.

## 3.1. Visão lógica

```mermaid
flowchart TB

    subgraph PHYSICAL["Infraestrutura física"]

        VLAN["VLANs / Rede física"]

        subgraph MGMT["Management Cluster"]

            MPOD["Pod Network do Management Cluster"]
            MSVC["Service Network do Management Cluster"]

            subgraph HCP["Hosted Control Plane"]

                API["API Server"]
                KON["Konnectivity Server"]
                IGN["Ignition"]

            end

            subgraph KUBEVIRT["Rede das VMs KubeVirt"]

                VM1["Worker VM 01"]
                VM2["Worker VM 02"]

            end

            MPOD --> HCP
            MSVC --> HCP

        end

        VLAN --> MGMT

    end

    subgraph GUEST["Redes internas do Hosted Cluster"]

        GPOD["Pod Network do Hosted Cluster"]
        GSVC["Service Network do Hosted Cluster"]

    end

    VM1 --> GUEST
    VM2 --> GUEST
```

## 3.2. Responsabilidade de cada rede

| Rede | Finalidade |
|---|---|
| Rede física | Conectividade dos servidores e infraestrutura externa |
| Management Cluster Pod Network | Comunicação dos pods do Management Cluster |
| Management Cluster Service Network | Serviços internos do Management Cluster |
| Rede das VMs | Conectividade das interfaces virtuais dos workers |
| Hosted Cluster Pod Network | Comunicação entre os pods do Hosted Cluster |
| Hosted Cluster Service Network | Serviços internos do Hosted Cluster |

A documentação de HCP sobre OpenShift Virtualization permite diferentes modelos de conectividade para as VMs dos NodePools, incluindo:

- Utilização da rede de pods.
- Conexão de uma rede externa às VMs por meio de bridge.

Isso significa que a localização das VMs e o caminho de acesso aos endpoints podem variar conforme o desenho de rede adotado.

## 3.3. Exemplo de endereçamento

Considere o seguinte planejamento hipotético:

| Rede | CIDR ilustrativo |
|---|---|
| Rede física do Management Cluster | `192.168.10.0/24` |
| Pod Network do Management Cluster | `10.128.0.0/14` |
| Service Network do Management Cluster | `172.30.0.0/16` |
| Rede externa das VMs | `192.168.20.0/24` |
| Pod Network do Hosted Cluster A | `10.132.0.0/14` |
| Service Network do Hosted Cluster A | `172.31.0.0/16` |
| Pod Network do Hosted Cluster B | `10.136.0.0/14` |
| Service Network do Hosted Cluster B | `172.29.0.0/16` |

Os endereços são exemplos didáticos. Eles não constituem uma recomendação de planejamento de CIDRs nem uma declaração sobre quais redes podem se sobrepor.

Esse planejamento deverá ser aprofundado durante a Fase 5.

📖 [Networking overview for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_networking_overview_2)

---

# 4. Os três fluxos fundamentais de comunicação

Para compreender um Hosted Cluster, é importante separar três fluxos.

| Fluxo | Origem | Destino | Finalidade |
|---|---|---|---|
| Worker → Control Plane | Kubelet | API Server | Registro e comunicação administrativa |
| Worker → Ignition | Worker em bootstrap | Serviço de Ignition | Obtenção da configuração inicial |
| Control Plane → Worker | Componentes do control plane | Data plane | Acesso aos recursos dos workers pelo túnel reverso |

Esses fluxos possuem dependências e mecanismos de exposição diferentes.

```mermaid
flowchart LR

    subgraph WORKER["Worker KubeVirt"]

        BOOT["Bootstrap"]
        KUBELET["Kubelet"]
        AGENT["Konnectivity Agent"]

    end

    subgraph CONTROL["Hosted Control Plane"]

        IGN["Ignition"]
        API["API Server"]
        SERVER["Konnectivity Server"]

    end

    BOOT -->|"Configuração inicial"| IGN

    KUBELET -->|"API TCP 6443"| API

    AGENT -->|"Estabelecimento do túnel"| SERVER

    SERVER -.->|"Comunicação lógica reversa"| AGENT

    style WORKER fill:#e8f5e9,stroke:#2e7d32,color:#111
    style CONTROL fill:#fff3e0,stroke:#ef6c00,color:#111
```

A distinção entre a direção de estabelecimento da conexão e a direção lógica das requisições é fundamental para entender o Konnectivity.

---

# 5. Fluxo 1 — Comunicação do worker com o API Server

## 5.1. Endpoint da API do Hosted Cluster

Cada Hosted Cluster possui seu próprio endpoint de API.

Exemplo ilustrativo:

```text
https://api.hcp-prod-01.example.com:6443
```

Esse endereço representa a API do Hosted Cluster.

O Management Cluster possui um endpoint independente:

```text
https://api.mgmt-01.example.com:6443
```

Mesmo que os dois API Servers executem seus componentes na mesma infraestrutura física, são endpoints administrativos diferentes.

| Endpoint | Administração |
|---|---|
| `api.mgmt-01.example.com` | Management Cluster |
| `api.hcp-prod-01.example.com` | Hosted Cluster de produção |
| `api.hcp-dev-01.example.com` | Hosted Cluster de desenvolvimento |

## 5.2. Como ocorre a comunicação

```mermaid
sequenceDiagram
    autonumber

    participant K as Kubelet do worker
    participant DNS as DNS
    participant EP as Endpoint API
    participant API as Hosted API Server
    participant ETCD as etcd do Hosted Cluster

    K->>DNS: Resolve endereço da API

    DNS-->>K: Endereço do endpoint

    K->>EP: Conexão TCP 6443

    EP->>API: Encaminhamento da comunicação

    K->>API: Comunicação autenticada

    API->>ETCD: Operações de estado quando aplicável

    ETCD-->>API: Resultado

    API-->>K: Resposta da API
```

O diagrama representa o fluxo lógico de acesso à API.

A documentação 4.22 estabelece a porta `6443/TCP` como uma exigência permanente de saída dos compute nodes para a comunicação do kubelet e gerenciamento do cluster.

## 5.3. O que depende dessa conectividade?

Entre os processos associados à comunicação do worker com a API estão:

- Ingresso do worker no cluster.
- Comunicação do kubelet.
- Atualização das informações do node.
- Operações administrativas relacionadas ao cluster.

Uma falha nesse caminho exige investigar a conectividade do worker em direção ao Hosted Control Plane.

## 5.4. Consultando o endpoint configurado

No contexto do Hosted Cluster:

```bash
oc --context=hcp-prod-01 whoami --show-server
```

Exemplo de resultado:

```text
https://api.hcp-prod-01.example.com:6443
```

No Management Cluster:

```bash
oc --context=mgmt-01 whoami --show-server
```

Exemplo:

```text
https://api.mgmt-01.example.com:6443
```

Essa verificação simples ajuda a evitar um erro operacional frequente em ambientes multicluster: executar uma investigação contra a API errada.

> **Importante:** conseguir acessar a API do Management Cluster não comprova que a API dos Hosted Clusters esteja acessível.

📖 [Ingress requirements for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_ingress_reqs_2)

📖 [Egress requirements for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_egress_reqs_2)

---

# 6. Fluxo 2 — Comunicação com o serviço de Ignition

O segundo fluxo é particularmente importante durante a criação e o provisionamento de workers.

## 6.1. Finalidade do Ignition

Na aula anterior, vimos que a configuração das máquinas pode ser associada aos NodePools utilizando recursos como `ConfigMap` e `MachineConfig`.

Durante o bootstrap, o compute node precisa obter a configuração necessária para sua inicialização.

A arquitetura de Hosted Control Planes disponibiliza infraestrutura para exposição do serviço de Ignition.

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        NP["NodePool"]

        CM["ConfigMap com MachineConfig"]

        HCP["Hosted Control Plane"]

        IGN["Ignition Server"]

        PROXY["Ignition Proxy"]

        EP["Endpoint publicado"]

        NP --> CM
        HCP --> IGN

        EP --> PROXY
        PROXY --> IGN

    end

    subgraph VM["Worker VM"]

        BOOT["Bootstrap do sistema operacional"]

        CONFIG["Configuração inicial"]

        KUBELET["Inicialização do kubelet"]

        BOOT --> CONFIG
        CONFIG --> KUBELET

    end

    BOOT -->|"Obtenção da configuração"| EP

    IGN -.->|"Conteúdo de configuração"| CONFIG
```

O diagrama representa o fluxo funcional. A cadeia interna de geração e armazenamento dos payloads Ignition pode incluir outros recursos que não estão detalhados nas referências desta aula.

---

## 6.2. Portas relacionadas ao Ignition

A documentação 4.22 identifica as seguintes portas:

| Porta | Protocolo | Componente | Finalidade |
|---|---|---|---|
| 9090 | TCP | Ignition Server | Comunicação relacionada ao bootstrap |
| 443 | TCP | HTTPS via Route | Acesso ao serviço publicado por Route |
| 8443 | TCP | Ignition Proxy | Publicação direta em cenários específicos de NodePort |

Existe uma distinção importante entre a porta de um serviço interno e a porta pela qual o consumidor acessa o endpoint publicado.

### Exemplo conceitual utilizando Route

```mermaid
flowchart LR

    VM["Worker em bootstrap"]

    ROUTER["OpenShift Router<br/>TCP 443"]

    PROXY["Ignition Proxy"]

    SERVER["Ignition Server<br/>TCP 9090"]

    VM --> ROUTER
    ROUTER --> PROXY
    PROXY --> SERVER
```

A documentação de egress restringe a referência à porta `8443` para Ignition Proxy com NodePort aos cenários indicados de Agent ou bare metal.

Portanto, não devemos assumir que um Hosted Cluster KubeVirt sempre precisará acessar externamente a porta `8443`.

Precisamos verificar a estratégia de publicação efetivamente configurada.

---

## 6.3. Impacto da indisponibilidade do Ignition

Considere o seguinte cenário:

- O Hosted Cluster possui dez workers operacionais.
- Um administrador solicita três workers adicionais.
- As três VMs são criadas.
- Os novos workers não conseguem concluir o bootstrap.

Uma possibilidade é a indisponibilidade do endpoint de Ignition.

| Componente | Estado hipotético |
|---|---|
| API Server | Disponível |
| Workers existentes | Ready |
| Novas VMs | Ligadas |
| Ignition | Inacessível |
| Novos workers | Não registrados |

Esse cenário demonstra por que devemos separar os testes de disponibilidade da API dos testes relacionados ao provisionamento.

A documentação caracteriza o Ignition como uma dependência do bootstrap. Por isso, uma falha nessa etapa pode se manifestar primeiro durante operações de expansão ou substituição de workers.

📖 [Ingress requirements for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_ingress_reqs_2)

📖 [Configure node pools for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-configuring_node_pools_for_hcp_2)

---

# 7. Fluxo 3 — Comunicação do control plane com os workers

Este é o ponto central da arquitetura de rede de Hosted Control Planes.

Já compreendemos que o worker consegue iniciar uma conexão em direção ao API Server.

Entretanto, determinadas operações exigem que o control plane alcance componentes do data plane.

Considere as seguintes operações:

```bash
oc logs
```

```bash
oc exec
```

```bash
oc port-forward
```

Essas operações possuem uma característica comum: precisam interagir com recursos que estão sendo executados no ambiente de computação do Hosted Cluster.

Como o control plane está hospedado em outro ambiente de rede, precisamos de um mecanismo de conectividade entre essas camadas.

É aqui que entra o Konnectivity.

---

# 8. Arquitetura do Konnectivity

## 8.1. Qual problema ele resolve?

Imagine a seguinte topologia:

```text
Pod do API Server:
10.128.15.20

Worker VM:
192.168.20.31

Kubelet do worker:
192.168.20.31:10250
```

Dependendo do desenho de rede, o pod do API Server poderá não possuir conectividade direta com o endereço do worker.

Também podem existir:

- Segmentação de rede.
- Regras de firewall.
- Redes privadas.
- Políticas de isolamento.
- Restrições de roteamento.

A documentação de HCP identifica o Konnectivity como o mecanismo que estabelece um **túnel reverso para acesso do control plane ao data plane**.

## 8.2. Componentes principais

A arquitetura possui dois componentes fundamentais.

| Componente | Localização lógica | Responsabilidade |
|---|---|---|
| Konnectivity Server | Hosted Control Plane | Lado servidor do mecanismo de conectividade |
| Konnectivity Agent | Data plane | Estabelecimento da conectividade a partir do lado dos workers |

```mermaid
flowchart LR

    subgraph CONTROL["Hosted Control Plane"]

        API["Kube API Server"]

        SERVER["Konnectivity Server"]

        API --> SERVER

    end

    subgraph DATA["Data Plane do Hosted Cluster"]

        AGENT["Konnectivity Agent"]

        KUBELET["Kubelet"]

        AGENT --> KUBELET

    end

    AGENT -->|"Conexão iniciada pelo data plane"| SERVER

    SERVER -.->|"Requisições pelo túnel reverso"| AGENT

    style CONTROL fill:#fff3e0,stroke:#ef6c00,color:#111
    style DATA fill:#e8f5e9,stroke:#2e7d32,color:#111
```

A documentação confirma a existência dos pods `konnectivity-agent` no data plane e do Deployment do Konnectivity Server no control plane.

---

## 8.3. Entendendo o túnel reverso

Considere duas perspectivas diferentes.

### Perspectiva 1 — Estabelecimento da conexão

```text
Konnectivity Agent
        │
        │ Conexão de saída
        ▼
Konnectivity Server
```

O lado do data plane inicia a comunicação com o endpoint do servidor.

### Perspectiva 2 — Utilização do túnel

```text
Hosted Control Plane
        │
        ▼
Konnectivity Server
        │
        │ Túnel estabelecido
        ▼
Konnectivity Agent
        │
        ▼
Recursos do Data Plane
```

O control plane utiliza o mecanismo estabelecido para alcançar o data plane.

Assim, temos dois sentidos que precisam ser compreendidos separadamente:

| Operação | Direção |
|---|---|
| Estabelecimento do túnel | Data plane → Control plane |
| Acesso lógico aos recursos | Control plane → Data plane |
| Respostas às requisições | Data plane → Control plane |

Essa característica permite fornecer conectividade lógica em direção aos workers mesmo em arquiteturas nas quais o acesso direto é restrito.

> **Ponto fundamental para firewall:** a origem da conexão de transporte que estabelece o túnel é diferente da origem lógica de algumas requisições que utilizarão esse túnel.

📖 [Egress requirements for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_egress_reqs_2)

📖 [Troubleshooting connectivity from the control plane to the data plane — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-hcp_ts_connect_data_plane)

---

# 9. Publicação dos serviços do Hosted Control Plane

A documentação denomina os mecanismos de exposição desses serviços de **Service Publishing Strategies**.

As estratégias determinam como determinados serviços são disponibilizados aos consumidores externos ao ambiente onde seus componentes estão executando.

A documentação de HCP 4.22 identifica estratégias como:

- `Route`
- `NodePort`
- `LoadBalancer`

A aplicabilidade precisa ser avaliada individualmente para cada serviço e plataforma.

---

## 9.1. Estratégia Route

A documentação apresenta Route como estratégia padrão do OpenShift para a publicação de Ignition Proxy e Konnectivity nesses fluxos.

O tráfego utiliza o OpenShift Router na porta `443`.

```mermaid
flowchart LR

    VM["Worker KubeVirt"]

    DNS["DNS do endpoint"]

    ROUTER["OpenShift Router<br/>TCP 443"]

    SVC["Service"]

    KON["Konnectivity Server"]

    VM --> DNS
    VM -->|"HTTPS 443"| ROUTER
    ROUTER --> SVC
    SVC --> KON
```

### Características operacionais

- Utiliza a infraestrutura de roteamento do OpenShift.
- Depende da resolução DNS do endpoint publicado.
- Utiliza a porta externa `443`.
- Depende do funcionamento da infraestrutura de Ingress correspondente.

Sob a perspectiva de firewall, a documentação informa que essa estratégia não exige regras adicionais além do acesso HTTPS padrão para esses serviços.

---

## 9.2. Estratégia NodePort

A estratégia NodePort fornece acesso direto utilizando a infraestrutura de publicação por portas.

```mermaid
flowchart LR

    VM["Worker KubeVirt"]

    NODE["Endereço de acesso ao NodePort"]

    SVC["Service NodePort"]

    SERVER["Konnectivity Server"]

    VM --> NODE
    NODE --> SVC
    SVC --> SERVER
```

Para Konnectivity, a documentação identifica a necessidade de acesso à porta `8091/TCP` quando utilizada a publicação NodePort.

Para Ignition Proxy, a referência à porta `8443` possui restrições específicas de plataforma.

O desenho efetivo deverá considerar os endereços publicados e os valores configurados nos Services.

---

## 9.3. Estratégia LoadBalancer

Nessa estratégia, o serviço é disponibilizado por meio de um balanceador.

```mermaid
flowchart LR

    VM["Worker KubeVirt"]

    LB["Load Balancer"]

    SVC["Service LoadBalancer"]

    SERVER["Konnectivity Server"]

    VM -->|"TCP 8091"| LB
    LB --> SVC
    SVC --> SERVER
```

A documentação de requisitos de rede estabelece `8091/TCP` para acesso ao Konnectivity Server com publicação LoadBalancer.

No cenário bare metal com KubeVirt, a documentação de implantação também apresenta o MetalLB como pré-requisito para o fluxo de criação dos Hosted Clusters.

Estudaremos posteriormente como o MetalLB participa da disponibilização de endereços IP externos.

---

## 9.4. Comparação das estratégias

| Característica | Route | NodePort | LoadBalancer |
|---|---|---|---|
| Componente de exposição | OpenShift Router | Porta publicada no node | Balanceador |
| Porta documentada para Konnectivity | 443 | 8091 | 8091 |
| Dependência de Ingress Router | Sim | Não diretamente | Não diretamente |
| Dependência de infraestrutura de balanceamento | Infraestrutura do router | Conforme desenho | Sim |
| Endpoint | Hostname publicado | Endereço e porta publicados | Endereço do balanceador |

Essa tabela apresenta os mecanismos descritos para Konnectivity. Ela não implica que todas as estratégias possam ser combinadas livremente com todos os serviços de um Hosted Cluster KubeVirt.

📖 [Ingress requirements for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_ingress_reqs_2)

📖 [Deploying hosted control planes on OpenShift Virtualization — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)

---

# 10. Matriz de comunicação e portas de rede

Esta seção será particularmente útil quando chegar o momento de desenhar a infraestrutura de produção e solicitar liberações de firewall.

## 10.1. Saída dos workers

A documentação 4.22 estabelece os seguintes requisitos de egress dos compute nodes.

| Origem | Destino | Porta | Protocolo | Quando necessária |
|---|---|---:|---|---|
| Worker | Kubernetes API Server | 6443 | TCP | Sempre |
| Worker | Serviços HTTPS e registries | 443 | TCP | Sempre |
| Worker | Konnectivity via Route | 443 | TCP | Publicação Route |
| Worker | Ignition via Route | 443 | TCP | Publicação Route |
| Worker | Konnectivity Server | 8091 | TCP | NodePort ou LoadBalancer |
| Worker | Ignition Proxy | 8443 | TCP | NodePort nos cenários Agent ou bare metal indicados |
| Worker | DNS | 53 | TCP/UDP | Sempre |

---

## 10.2. Saída do Hosted Control Plane

| Origem | Destino | Porta | Protocolo | Finalidade |
|---|---|---:|---|---|
| Hosted Control Plane | Serviços HTTPS | 443 | TCP | Imagens OLM, conteúdo Ignition e serviços externos |
| Hosted Control Plane | API do Management Cluster | 6443 | TCP | Comunicação com a API administrativa |
| Hosted Control Plane | DNS | 53 | TCP/UDP | Resolução de nomes |

---

## 10.3. Entrada no Hosted Control Plane

| Porta | Protocolo | Serviço | Finalidade |
|---|---|---|---|
| 6443 | TCP | Kubernetes API Server | Comunicação administrativa e dos componentes do cluster |
| 9090 | TCP | Ignition Server | Bootstrap dos compute nodes |
| 443 | TCP | Router | Publicação de serviços via Route |
| 8091 | TCP | Konnectivity | Acesso por NodePort ou LoadBalancer |
| 9440 | TCP | KubeVirt CAPI health check | Verificações de saúde e prontidão do provider |

A porta `9440` é identificada especificamente pela documentação para o health check do provider KubeVirt.

> **Cuidado:** essas tabelas representam requisitos de comunicação documentados. Elas não constituem uma solicitação pronta de firewall. Nem todas as portas precisam ser expostas externamente, e determinadas portas pertencem a comunicações internas entre componentes.

Em particular, não devemos interpretar a existência da porta do kubelet `10250` como uma exigência automática de liberação direta entre todos os pods do Management Cluster e todas as VMs workers.

A arquitetura do Konnectivity precisa ser considerada nesse desenho.

📖 [Ingress requirements for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_ingress_reqs_2)

📖 [Egress requirements for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_egress_reqs_2)

---

# 11. O que acontece quando executamos oc get pods?

Antes de detalhar `oc logs`, `oc exec` e `oc port-forward`, vamos utilizar uma operação mais simples para estabelecer uma comparação.

Considere:

```bash
oc --context=hcp-prod-01 get pods -n producao
```

O objetivo é obter as informações dos objetos Pod armazenados e disponibilizados pela API do Hosted Cluster.

## 11.1. Fluxo lógico

```mermaid
sequenceDiagram
    autonumber

    participant ADM as Administrador
    participant EP as Endpoint API
    participant API as Hosted API Server
    participant STATE as Estado dos recursos

    ADM->>EP: oc get pods

    EP->>API: Requisição da API

    API->>STATE: Consulta dos objetos Pod

    STATE-->>API: Objetos encontrados

    API-->>EP: Resposta

    EP-->>ADM: Lista de pods
```

Não é necessário estabelecer uma sessão interativa com o processo de um container para listar seus objetos Pod.

Essa distinção possui uma consequência operacional importante:

**É possível obter informações de recursos pela API e, simultaneamente, enfrentar problemas nas operações que precisam alcançar o data plane.**

Por isso, o sucesso de `oc get pods` sozinho é um teste insuficiente da conectividade completa de um Hosted Cluster.

---

# 12. O que acontece quando executamos oc logs?

Considere uma aplicação chamada `pagamentos`, executada no Hosted Cluster de produção.

```bash
oc --context=hcp-prod-01 logs \
  -n producao \
  pagamentos-7c9d8f6b5-x2abc
```

Diferentemente da listagem de objetos Pod, agora desejamos obter o conteúdo de logs relacionado ao container executado no worker.

## 12.1. Caminho funcional da comunicação

```mermaid
sequenceDiagram
    autonumber

    participant ADM as Administrador
    participant API as Hosted API Server
    participant KS as Konnectivity Server
    participant KA as Konnectivity Agent
    participant K as Kubelet
    participant LOG as Logs do container

    ADM->>API: oc logs

    API->>KS: Acesso ao data plane

    KS->>KA: Comunicação pelo túnel

    KA->>K: Acesso ao worker de destino

    K->>LOG: Obtenção dos logs

    LOG-->>K: Conteúdo dos logs

    K-->>KA: Resposta

    KA-->>KS: Retorno pelo túnel

    KS-->>API: Conteúdo solicitado

    API-->>ADM: Exibição dos logs
```

Esse diagrama é uma reconstrução funcional baseada na arquitetura documentada de conectividade reversa e no papel dos componentes envolvidos. A documentação específica de HCP 4.22 utilizada nesta aula não apresenta o rastreamento interno completo de cada chamada de `oc logs`.

## 12.2. Acompanhamento contínuo

Quando executamos:

```bash
oc --context=hcp-prod-01 logs \
  -f \
  -n producao \
  pagamentos-7c9d8f6b5-x2abc
```

Estamos solicitando o acompanhamento contínuo da saída de logs.

Do ponto de vista de diagnóstico, isso permite avaliar uma característica adicional: a capacidade de manter uma comunicação durante um período prolongado.

Uma conexão que funciona durante uma consulta curta pode apresentar dificuldades quando mantida por mais tempo.

## 12.3. Cenário de falha

Imagine o seguinte resultado:

```bash
oc get pods -n producao
```

```text
NAME                           READY   STATUS    RESTARTS
pagamentos-7c9d8f6b5-x2abc     1/1     Running   0
```

Entretanto:

```bash
oc logs pagamentos-7c9d8f6b5-x2abc -n producao
```

Retorna um erro de comunicação.

Nesse cenário, algumas hipóteses são:

- Problemas de conectividade entre control plane e data plane.
- Indisponibilidade do Konnectivity Server.
- Problemas nos Konnectivity Agents.
- Problemas específicos do worker.
- Problemas de comunicação com o kubelet.
- Restrições de autorização.

A primeira providência deve ser identificar se o problema ocorre com um único pod, com um worker específico ou com todo o Hosted Cluster.

---

# 13. O que acontece quando executamos oc exec?

Considere:

```bash
oc --context=hcp-prod-01 exec \
  -it \
  -n producao \
  pagamentos-7c9d8f6b5-x2abc \
  -- /bin/sh
```

O objetivo é abrir uma sessão interativa dentro de um container existente, desde que a imagem forneça o executável solicitado.

## 13.1. Fluxo funcional

```mermaid
sequenceDiagram
    autonumber

    participant ADM as Terminal do administrador
    participant API as Hosted API Server
    participant KS as Konnectivity Server
    participant KA as Konnectivity Agent
    participant K as Kubelet
    participant C as Container

    ADM->>API: Solicitação de exec

    API->>KS: Acesso ao data plane

    KS->>KA: Encaminhamento pelo túnel

    KA->>K: Requisição para o worker

    K->>C: Execução do comando

    C-->>K: Saída do comando

    K-->>KA: Retorno

    KA-->>KS: Retorno pelo túnel

    KS-->>API: Dados da sessão

    API-->>ADM: Saída no terminal
```

Assim como no exemplo anterior, esse diagrama é uma representação funcional. Os detalhes internos de transporte e encaminhamento de `oc exec` para a plataforma KubeVirt não foram especificados integralmente nas páginas de HCP utilizadas.

## 13.2. Diferença em relação ao oc logs

| Característica | oc logs | oc exec |
|---|---|---|
| Objetivo | Consultar logs | Executar comando |
| Interação com ambiente do container | Leitura de saída | Execução de processo |
| Sessão interativa | Não necessariamente | Possível |
| Comunicação contínua | Com `-f` | Com sessão interativa |
| Dependência operacional do data plane | Sim | Sim |

Uma sessão de `oc exec -it` é particularmente interessante para troubleshooting porque exige comunicação interativa.

É necessário distinguir falhas de conectividade de problemas próprios da aplicação, como a ausência de `/bin/sh` em uma imagem minimalista.

---

# 14. O que acontece quando executamos oc port-forward?

Para essa operação, a documentação do OpenShift 4.22 apresenta uma descrição específica do protocolo utilizado para encaminhar portas entre um cliente e um pod.

Considere a aplicação:

```text
Namespace: producao
Pod: pagamentos-7c9d8f6b5-x2abc
Porta da aplicação: 8080
```

Executamos:

```bash
oc --context=hcp-prod-01 port-forward \
  -n producao \
  pod/pagamentos-7c9d8f6b5-x2abc \
  18080:8080
```

O resultado esperado é semelhante a:

```text
Forwarding from 127.0.0.1:18080 -> 8080
```

Essa configuração permite acessar a aplicação pela porta local:

```text
http://127.0.0.1:18080
```

---

## 14.1. Como funciona o protocolo

A documentação estabelece que:

1. O cliente inicia uma requisição de port forwarding no Kubernetes API Server.
2. A conexão é atualizada para suportar múltiplos fluxos de dados.
3. O cliente cria um fluxo contendo a identificação da porta de destino.
4. Os dados são entregues por meio do kubelet ao pod e à porta especificada.
5. As respostas retornam pelo fluxo correspondente.
6. Ao concluir a operação, o cliente encerra os fluxos e as conexões.

Na arquitetura de Hosted Control Planes, precisamos considerar adicionalmente o mecanismo de conectividade entre o control plane e o data plane.

## 14.2. Diagrama do fluxo

```mermaid
sequenceDiagram
    autonumber

    participant APP as Cliente local
    participant OC as Processo oc
    participant API as Hosted API Server
    participant KS as Konnectivity Server
    participant KA as Konnectivity Agent
    participant K as Kubelet
    participant POD as Pod porta 8080

    OC->>API: Solicitação de port-forward

    API-->>OC: Estabelecimento da conexão de streams

    APP->>OC: Dados enviados para localhost:18080

    OC->>API: Dados do stream para porta 8080

    API->>KS: Acesso ao data plane

    KS->>KA: Encaminhamento pelo túnel

    KA->>K: Encaminhamento ao worker

    K->>POD: Dados na porta 8080

    POD-->>K: Resposta da aplicação

    K-->>KA: Resposta

    KA-->>KS: Retorno pelo túnel

    KS-->>API: Resposta do data plane

    API-->>OC: Retorno pelo stream

    OC-->>APP: Resposta local
```

O trecho cliente → API Server → kubelet → pod é documentado pelo protocolo de port forwarding do OpenShift.

A inclusão do Konnectivity entre o control plane e o data plane representa a interpretação arquitetural dos mecanismos de conectividade HCP documentados.

📖 [Protocol for initiating port forwarding from a client — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-nodes_containers_port_forwarding_protocol)

---

## 14.3. O port-forward utiliza o Ingress da aplicação?

Nesse fluxo direcionado diretamente ao pod, o acesso ocorre por meio da API do cluster e do mecanismo de encaminhamento até o pod.

O caminho é diferente daquele utilizado por um usuário acessando a aplicação por uma Route.

### Acesso convencional pela Route da aplicação

```mermaid
flowchart LR

    U["Usuário"]

    LB["Load Balancer"]

    R["Ingress Router"]

    S["Service"]

    P["Application Pod"]

    U --> LB
    LB --> R
    R --> S
    S --> P
```

### Acesso utilizando port-forward

```mermaid
flowchart LR

    U["Cliente local"]

    OC["oc port-forward"]

    API["Hosted API Server"]

    KON["Konnectivity"]

    K["Kubelet"]

    P["Application Pod"]

    U --> OC
    OC --> API
    API --> KON
    KON --> K
    K --> P
```

Essa diferença é extremamente útil durante um troubleshooting.

| Resultado | Hipótese inicial |
|---|---|
| Route funciona e port-forward falha | Investigar caminho administrativo e acesso ao data plane |
| Port-forward funciona e Route falha | Investigar publicação da aplicação, Ingress, Service e DNS |
| Ambos funcionam | Os dois caminhos estão operacionais para o teste realizado |
| Ambos falham | Investigar dependências comuns e estado da aplicação |

Essas interpretações orientam a investigação, mas não determinam isoladamente a causa raiz.

---

# 15. Comparação entre as operações administrativas

| Operação | Acesso à API | Interação adicional com o ambiente do worker |
|---|---|---|
| `oc get pods` | Sim | Normalmente dispensável para a leitura dos objetos |
| `oc get deployments` | Sim | Normalmente dispensável |
| `oc get nodes` | Sim | Consulta o estado reportado |
| `oc describe pod` | Sim | Predominantemente consulta de recursos e eventos |
| `oc logs` | Sim | Necessária para os logs do container |
| `oc logs -f` | Sim | Comunicação contínua |
| `oc exec` | Sim | Execução no ambiente do container |
| `oc port-forward` | Sim | Encaminhamento até o pod pelo kubelet |

Essa comparação nos permite construir uma metodologia de diagnóstico muito útil para HCP.

Se operações de leitura dos recursos administrativos funcionam, mas operações de acesso aos containers apresentam falhas generalizadas, devemos investigar a comunicação entre o control plane e o data plane.

---

# 16. Como verificar a saúde do Konnectivity

A documentação do OpenShift 4.22 apresenta uma condição particularmente importante para esse diagnóstico:

```text
DataPlaneConnectionAvailable
```

Essa condição representa a capacidade do control plane de alcançar os nodes do data plane por meio dos pods `konnectivity-agent`.

## 16.1. Interpretação

| Valor | Significado |
|---|---|
| `True` | O control plane consegue alcançar os nodes do data plane por meio dos agents |
| `False` | Existe um problema de conectividade do control plane em direção ao data plane |

Essa condição deve fazer parte do procedimento de investigação de problemas de conectividade de um Hosted Cluster.

📖 [Troubleshooting connectivity from the control plane to the data plane — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-hcp_ts_connect_data_plane)

---

## 16.2. Identificando a condição nos recursos

A referência específica de troubleshooting identifica o nome da condição e seu significado. O trecho disponível não identifica explicitamente em qual dos recursos de gerenciamento ela é apresentada.

Por isso, podemos inspecionar os dois recursos sem presumir onde estará disponível.

### Management Cluster — HostedCluster

```bash
oc --context=mgmt-01 get hostedclusters -A
```

```bash
oc --context=mgmt-01 get hostedcluster hcp-prod-01 \
  -n clusters \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\t"}{.message}{"\n"}{end}'
```

### Management Cluster — HostedControlPlane

```bash
oc --context=mgmt-01 get hostedcontrolplanes -A
```

```bash
oc --context=mgmt-01 get hostedcontrolplane <nome> \
  -n <namespace-do-control-plane> \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\t"}{.message}{"\n"}{end}'
```

Procure pela condição:

```text
DataPlaneConnectionAvailable
```

Exemplo conceitual:

```yaml
status:
  conditions:
    - type: DataPlaneConnectionAvailable
      status: "True"
```

A ausência dessa condição na saída de um recurso específico não deve ser interpretada automaticamente como falha de conectividade.

---

# 17. Inspecionando os componentes do Konnectivity

Quando `DataPlaneConnectionAvailable` estiver `False`, a Red Hat orienta investigar quatro áreas:

1. NetworkPolicies que possam bloquear o tráfego.
2. Regras de firewall entre o control plane e o data plane.
3. Estado dos pods `konnectivity-agent`.
4. Deployment do Konnectivity Server.

Vamos transformar essas orientações em um fluxo operacional.

## 17.1. Localizando o Konnectivity Server

Execute no Management Cluster:

```bash
oc --context=mgmt-01 get deployments -A \
  | grep -i konnectivity
```

Depois:

```bash
oc --context=mgmt-01 get pods -A -o wide \
  | grep -i konnectivity
```

O objetivo é identificar:

- Namespace onde o servidor está executando.
- Nome do Deployment.
- Quantidade de réplicas disponíveis.
- Estado dos pods.
- Reinicializações.
- Posicionamento nos nodes físicos.

Para examinar o Deployment identificado:

```bash
oc --context=mgmt-01 describe deployment <deployment> \
  -n <namespace-do-control-plane>
```

Para consultar os logs:

```bash
oc --context=mgmt-01 logs \
  -n <namespace-do-control-plane> \
  deployment/<deployment> \
  --all-containers=true \
  --tail=200
```

Procure mensagens relacionadas a falhas de conexão, resolução de nomes, indisponibilidade e autenticação.

---

## 17.2. Localizando os Konnectivity Agents

Execute contra o Hosted Cluster:

```bash
oc --context=hcp-prod-01 get pods -A -o wide \
  | grep -i konnectivity
```

Esse comando ajuda a identificar os agents instalados no data plane.

Depois de localizar um pod:

```bash
oc --context=hcp-prod-01 describe pod <agent-pod> \
  -n <namespace-do-agent>
```

Para consultar os logs:

```bash
oc --context=hcp-prod-01 logs \
  -n <namespace-do-agent> \
  <agent-pod> \
  --all-containers=true \
  --tail=200
```

### Uma dificuldade operacional importante

Se o problema investigado estiver justamente na comunicação do control plane com o data plane, a consulta de logs dos agents pelo Hosted Cluster também poderá apresentar falhas.

Nesse caso, priorize as evidências que continuam disponíveis:

- Estado dos objetos Pod.
- Eventos da API.
- Condições dos recursos do Hosted Cluster.
- Logs dos componentes hospedados no Management Cluster.
- Estado das VMs KubeVirt.

Essa é uma razão importante para conhecer os dois contextos administrativos.

---

## 17.3. Verificando Services e Routes

No namespace em que o control plane está hospedado:

```bash
oc --context=mgmt-01 get services \
  -n <namespace-do-control-plane> \
  -o wide
```

```bash
oc --context=mgmt-01 get routes \
  -n <namespace-do-control-plane>
```

Para filtrar os componentes relacionados:

```bash
oc --context=mgmt-01 get services \
  -n <namespace-do-control-plane> \
  | grep -Ei 'konnectivity|ignition|api'
```

```bash
oc --context=mgmt-01 get routes \
  -n <namespace-do-control-plane> \
  | grep -Ei 'konnectivity|ignition|api'
```

O objetivo é descobrir como os serviços estão efetivamente publicados.

Não presuma que todas as instalações utilizarão exatamente os mesmos nomes ou estratégias de exposição.

Para investigar individualmente:

```bash
oc --context=mgmt-01 get service <nome-do-service> \
  -n <namespace-do-control-plane> \
  -o yaml
```

Observe especialmente:

```yaml
spec:
  type:
  ports:
  selector:
```

Para uma Route:

```bash
oc --context=mgmt-01 get route <nome-da-route> \
  -n <namespace-do-control-plane> \
  -o yaml
```

Observe:

```yaml
spec:
  host:
  to:
  port:
  tls:
```

Esses comandos permitem correlacionar a configuração declarada com a infraestrutura utilizada para publicação.

---

## 17.4. Verificando NetworkPolicies

No Management Cluster:

```bash
oc --context=mgmt-01 get networkpolicies \
  -n <namespace-do-control-plane>
```

No Hosted Cluster:

```bash
oc --context=hcp-prod-01 get networkpolicies \
  -n <namespace-do-agent>
```

Para investigar uma política:

```bash
oc --context=mgmt-01 describe networkpolicy <nome> \
  -n <namespace-do-control-plane>
```

Avalie:

- Seletores de pods.
- Restrições de entrada.
- Restrições de saída.
- Portas permitidas.
- Namespaces autorizados.
- Destinos permitidos.

A documentação aponta explicitamente NetworkPolicies como uma das áreas de investigação quando o control plane não consegue acessar o data plane.

---

# 18. Cenários reais de troubleshooting

## Cenário 1 — A API funciona, mas oc logs e oc exec falham em todos os workers

### Sintomas

```text
oc get nodes                 OK
oc get pods                  OK
oc get deployments           OK
oc logs                      FALHA
oc exec                      FALHA
oc port-forward              FALHA
```

### Interpretação inicial

A API está respondendo a determinadas operações administrativas.

As operações que exigem interação com o ambiente de execução dos workers estão apresentando problemas.

### Ordem de investigação

1. Verificar `DataPlaneConnectionAvailable`.
2. Verificar o Deployment do Konnectivity Server.
3. Verificar os pods do Konnectivity Agent.
4. Identificar a estratégia de publicação.
5. Verificar a porta correspondente.
6. Verificar NetworkPolicies.
7. Revisar firewall e resolução DNS.
8. Descartar problemas de autorização administrativa.

Essa combinação de sintomas torna o Konnectivity uma das principais hipóteses de investigação.

---

## Cenário 2 — Novos workers não ingressam, mas os existentes continuam operacionais

### Sintomas

| Componente | Situação |
|---|---|
| API do Hosted Cluster | Disponível |
| Workers existentes | Ready |
| Novas VMs | Executando |
| Novos nodes | Ausentes |
| Aplicações existentes | Operacionais |

### Hipóteses iniciais

- Endpoint de Ignition indisponível.
- Problemas de DNS durante o bootstrap.
- Falha de acesso à API.
- Configuração inicial inválida.
- Problemas no processo de ingresso do worker.

### Investigação

No Management Cluster:

```bash
oc --context=mgmt-01 get nodepools -A
```

```bash
oc --context=mgmt-01 get vmi -A -o wide
```

```bash
oc --context=mgmt-01 get services \
  -n <namespace-do-control-plane>
```

No Hosted Cluster:

```bash
oc --context=hcp-prod-01 get nodes
```

```bash
oc --context=hcp-prod-01 get csr
```

A investigação deve localizar em qual estágio o ingresso deixou de avançar.

---

## Cenário 3 — Apenas um worker apresenta problemas com logs e exec

Considere:

| Worker | oc logs | oc exec |
|---|---|---|
| `worker-01` | Funciona | Funciona |
| `worker-02` | Funciona | Funciona |
| `worker-03` | Falha | Falha |

Nesse cenário, a infraestrutura compartilhada do control plane continua funcionando para outros workers.

A prioridade passa a ser a identificação das dependências específicas do terceiro node.

### Pontos de investigação

- Estado do worker.
- Condições reportadas pelo node.
- Conectividade até o worker.
- Estado dos componentes de conectividade no data plane.
- Estado da VMI.
- Posicionamento físico da VM.
- Problemas de rede no servidor físico correspondente.

```bash
oc --context=hcp-prod-01 describe node worker-03
```

```bash
oc --context=hcp-prod-01 get pods -A -o wide
```

```bash
oc --context=mgmt-01 get vmi -A -o wide
```

```bash
oc --context=mgmt-01 get pods -A -o wide \
  | grep virt-launcher
```

A correlação entre o node virtual e o servidor físico ajuda a determinar se existe um problema localizado na infraestrutura de virtualização.

---

## Cenário 4 — Diversos Hosted Clusters apresentam problemas simultaneamente

Imagine que três Hosted Clusters apresentam os seguintes sintomas:

| Hosted Cluster | API | oc logs | oc exec |
|---|---|---|---|
| Produção | OK | Falha | Falha |
| Homologação | OK | Falha | Falha |
| Desenvolvimento | OK | Falha | Falha |

Antes de investigar individualmente cada cluster, precisamos identificar os componentes compartilhados.

```mermaid
flowchart TB

    subgraph SHARED["Infraestrutura compartilhada"]

        DNS["DNS"]

        ROUTER["Ingress Router"]

        FW["Firewall"]

        NET["Rede do Management Cluster"]

        LB["Load Balancing"]

    end

    subgraph A["Hosted Cluster A"]
        KA["Konnectivity A"]
    end

    subgraph B["Hosted Cluster B"]
        KB["Konnectivity B"]
    end

    subgraph C["Hosted Cluster C"]
        KC["Konnectivity C"]
    end

    SHARED --> A
    SHARED --> B
    SHARED --> C

    style SHARED fill:#ffebee,stroke:#c62828,color:#111
```

Se todos utilizam a mesma infraestrutura de publicação por Route, por exemplo, uma falha compartilhada nessa infraestrutura torna-se uma hipótese relevante.

O mesmo raciocínio se aplica à infraestrutura DNS, às regras de firewall e aos componentes de rede utilizados pelos endpoints.

Essa capacidade de identificar dependências comuns será fundamental para administrar dezenas de Hosted Clusters.

---

# 19. Árvore de decisão para falhas de conectividade

```mermaid
flowchart TD

    A["Problema de comunicação no Hosted Cluster"]

    A --> B{"API responde?"}

    B -->|Não| C["Investigar DNS, endpoint API, balanceamento e control plane"]

    B -->|Sim| D{"oc get pods funciona?"}

    D -->|Não| E["Investigar API, autenticação e autorização"]

    D -->|Sim| F{"logs, exec e port-forward funcionam?"}

    F -->|Sim| G["Caminhos administrativos testados estão operacionais"]

    F -->|Não| H{"Problema afeta vários workers?"}

    H -->|Não| I["Investigar worker, VM, kubelet e conectividade local"]

    H -->|Sim| J{"DataPlaneConnectionAvailable está False?"}

    J -->|Sim| K["Investigar Konnectivity"]

    J -->|Não ou ausente| L["Investigar autorização, operação específica e alcance dos destinos"]

    K --> M["Verificar Konnectivity Server"]

    K --> N["Verificar Konnectivity Agents"]

    K --> O["Verificar NetworkPolicies"]

    K --> P["Verificar firewall, DNS e publicação"]

    style K fill:#fff3e0,stroke:#ef6c00,color:#111
    style G fill:#e8f5e9,stroke:#2e7d32,color:#111
    style C fill:#ffebee,stroke:#c62828,color:#111
```

Essa árvore representa um procedimento inicial de isolamento de falhas.

Ela deve ser complementada pelas mensagens reais dos componentes, pelos eventos e pelas condições reportadas pelos recursos.

---

# 20. Considerações importantes para ambientes de produção

## 20.1. Monitore os caminhos de comunicação separadamente

Uma plataforma HCP precisa oferecer visibilidade sobre diferentes dimensões de disponibilidade.

| Verificação | Objetivo |
|---|---|
| API do Management Cluster | Disponibilidade administrativa da plataforma |
| API de cada Hosted Cluster | Disponibilidade do respectivo control plane |
| Endpoint de Ignition | Capacidade de provisionar novos workers |
| Konnectivity | Comunicação do control plane com o data plane |
| Estado dos workers | Disponibilidade computacional |
| Ingress das aplicações | Disponibilidade dos serviços aos usuários |

Uma plataforma pode apresentar saúde em algumas dessas dimensões e falha em outras.

---

## 20.2. Considere a latência entre as camadas

A matriz de suporte de Hosted Control Planes 4.22 estabelece uma latência máxima de **200 ms entre o Management Cluster e os Hosted Clusters**.

A documentação destaca esse requisito especialmente para ambientes de infraestrutura mista.

Em nossa arquitetura, na qual os workers são VMs hospedadas sobre o próprio Management Cluster, o planejamento deve considerar também:

- Latência da infraestrutura física.
- Congestionamento de rede.
- Capacidade das interfaces.
- Segmentação.
- Caminho de publicação dos serviços.
- Infraestrutura compartilhada entre os Hosted Clusters.

O limite documentado de 200 ms não deve ser utilizado como objetivo de desempenho de uma instalação local bare metal.

📖 [Support matrix for hosted control planes — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-hcp_support_matrix)

---

## 20.3. Não confunda disponibilidade administrativa com disponibilidade das aplicações

Considere os seguintes caminhos:

```mermaid
flowchart TB

    subgraph ADMIN["Caminho administrativo"]

        OC["oc"]

        API["Hosted API Server"]

        KON["Konnectivity"]

        K["Kubelet"]

        OC --> API
        API --> KON
        KON --> K

    end

    subgraph USER["Caminho da aplicação"]

        CLIENT["Cliente"]

        LB["Load Balancer"]

        ROUTER["Ingress"]

        SVC["Service"]

        CLIENT --> LB
        LB --> ROUTER
        ROUTER --> SVC

    end

    POD["Application Pod"]

    K --> POD
    SVC --> POD

    style ADMIN fill:#e3f2fd,stroke:#1565c0,color:#111
    style USER fill:#e8f5e9,stroke:#2e7d32,color:#111
```

Uma aplicação pode continuar respondendo aos usuários enquanto determinadas operações administrativas enfrentam problemas de conectividade.

Da mesma forma, um administrador pode conseguir executar comandos dentro de um container enquanto a aplicação permanece inacessível externamente.

Por isso, o monitoramento de produção precisa abranger os dois caminhos.

---

## 20.4. Delimitação técnica sobre certificados e protocolos internos

Os requisitos de comunicação documentam endpoints HTTPS, portas, estratégias de publicação e o túnel reverso do Konnectivity.

As referências específicas da versão 4.22 utilizadas nesta aula não detalham integralmente:

- A cadeia de certificados entre Konnectivity Agent e Server.
- O mecanismo exato de autenticação mútua entre esses componentes.
- Os nomes dos Secrets utilizados.
- Os procedimentos internos de rotação desses certificados.
- A configuração detalhada do API Server para seleção de conexões de saída.
- O protocolo interno completo de multiplexação do Konnectivity.
- A correspondência exata entre agents e workers para cada requisição.
- O rastreamento interno de cada chamada de `oc logs` e `oc exec`.

Esses detalhes não devem ser presumidos a partir dos diagramas funcionais.

Para atividades de análise de certificados, alterações de NetworkPolicies ou configuração de firewall em produção, será necessário confirmar os recursos efetivamente utilizados pela instalação.

---

# 21. Resumo arquitetural

A arquitetura de comunicação de um Hosted Cluster sobre OpenShift Virtualization pode ser consolidada em cinco caminhos principais.

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        subgraph HCP["Hosted Control Plane"]

            API["API Server"]

            IGN["Ignition Server"]

            KON["Konnectivity Server"]

            ETCD["etcd"]

            API <--> ETCD

        end

        subgraph PUB["Publicação dos serviços"]

            APIEP["API Endpoint"]

            IGNEP["Ignition Endpoint"]

            KONEP["Konnectivity Endpoint"]

            APIEP --> API
            IGNEP --> IGN
            KONEP --> KON

        end

        subgraph VIRT["OpenShift Virtualization"]

            subgraph WORKER["Worker VM"]

                BOOT["Bootstrap"]

                KUBELET["Kubelet"]

                AGENT["Konnectivity Agent"]

                APP["Pods da aplicação"]

                KUBELET --> APP

            end

        end

        BOOT -->|"1. Configuração inicial"| IGNEP

        KUBELET -->|"2. Comunicação com API"| APIEP

        AGENT -->|"3. Estabelecimento do túnel"| KONEP

        API -.->|"4. Acesso lógico ao data plane"| KON

        KON -.-> AGENT

        AGENT -.-> KUBELET

    end

    ADMIN["Administrador"]

    USER["Usuário da aplicação"]

    INGRESS["Ingress da aplicação"]

    ADMIN --> APIEP

    USER -->|"5. Tráfego da aplicação"| INGRESS

    INGRESS --> APP

    style HCP fill:#fff3e0,stroke:#ef6c00,color:#111
    style PUB fill:#e3f2fd,stroke:#1565c0,color:#111
    style VIRT fill:#e8f5e9,stroke:#2e7d32,color:#111
```

| Caminho | Finalidade | Principal dependência |
|---|---|---|
| 1 | Bootstrap do worker | Ignition |
| 2 | Registro e gerenciamento do worker | API Server |
| 3 | Estabelecimento da conectividade reversa | Konnectivity Agent e Server |
| 4 | Acesso administrativo ao data plane | Túnel Konnectivity e componentes do worker |
| 5 | Acesso dos usuários às aplicações | Infraestrutura de publicação das aplicações |

O conhecimento desses cinco caminhos permite separar falhas de provisionamento, gerenciamento, comunicação reversa e exposição de aplicações.

Essa separação será uma das principais ferramentas de diagnóstico ao longo da administração de uma plataforma com múltiplos Hosted Clusters.

---

# 22. Referências oficiais consultadas

## Red Hat OpenShift Container Platform 4.22

| Assunto | Documentação oficial |
|---|---|
| Arquitetura de rede dos Hosted Control Planes | [Networking overview for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_networking_overview_2) |
| Portas de entrada do Hosted Control Plane | [Ingress requirements for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_ingress_reqs_2) |
| Portas de saída dos workers e control planes | [Egress requirements for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_egress_reqs_2) |
| Konnectivity e condição DataPlaneConnectionAvailable | [Troubleshooting connectivity from the control plane to the data plane](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-hcp_ts_connect_data_plane) |
| Fluxos básicos de rede e porta do kubelet | [Base network flows](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_flow_matrix_common_configure_firewall_rules_for_installation) |
| Protocolo de port forwarding | [Protocol for initiating port forwarding from a client](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-nodes_containers_port_forwarding_protocol) |
| Comandos administrativos da CLI | [OpenShift CLI (oc) developer commands](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/reference-oc_by_example_content) |
| Configuração de workers e Ignition | [Configure node pools for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-configuring_node_pools_for_hcp_2) |
| Componentes e endpoints do Hosted Control Plane | [Updating a control plane in a hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/upgrade-hcp_update_ocp_hc_2) |
| Implantação sobre OpenShift Virtualization | [Deploying hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro) |
| Matriz de suporte e latência | [Support matrix for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-hcp_support_matrix) |

---

# Fase 1 — Arquitetura e fundamentos do HCP

<a name="aula-05"></a>

## Aula 5 — Domínios de falha e impactos da indisponibilidade do Management Cluster

[↑ Voltar ao índice](#indice)

**Versões de referência**

- Red Hat OpenShift Container Platform 4.22.
- Red Hat OpenShift Virtualization 4.22.

---

# 1. Introdução

Uma das principais preocupações ao adotar Hosted Control Planes em produção é o impacto da centralização de componentes de infraestrutura em um Management Cluster compartilhado.

Considere uma infraestrutura que hospeda:

- 1 Management Cluster.
- 1 instalação do OpenShift Virtualization.
- 1 instalação do Multicluster Engine.
- 10 Hosted Clusters.
- 100 máquinas virtuais workers.
- Centenas de aplicações.

Diversos componentes dessa arquitetura compartilham recursos computacionais, armazenamento, rede e serviços administrativos.

Isso levanta algumas questões fundamentais:

- O que acontece quando a API do Management Cluster fica indisponível?
- Os Hosted Clusters continuam funcionando?
- As máquinas virtuais permanecem ligadas?
- Os Hosted Control Planes continuam operacionais?
- As aplicações continuam atendendo aos usuários?
- O que acontece quando um servidor físico perde energia?
- Existe recuperação automática das VMs em outro servidor?
- O que acontece se perdermos o quorum do etcd do Management Cluster?
- Qual é o impacto de uma indisponibilidade completa do datacenter?

Para responder corretamente, precisamos distinguir os diferentes **domínios de falha**, identificar as dependências entre os componentes e compreender os mecanismos de recuperação disponíveis em cada camada.

---

# 2. O conceito de domínio de falha

Um domínio de falha representa um conjunto de recursos que pode ser afetado simultaneamente por um mesmo evento.

Por exemplo:

| Domínio de falha | Evento possível |
|---|---|
| Processo | Falha de um componente |
| Pod | Encerramento ou CrashLoopBackOff |
| Máquina virtual | Travamento do sistema operacional |
| Servidor físico | Falha de hardware |
| Rack | Perda de alimentação elétrica |
| Switch | Perda de conectividade |
| Storage | Indisponibilidade de volumes |
| Availability Zone | Falha de uma zona de infraestrutura |
| Management Cluster | Perda de serviços de gerenciamento |
| Datacenter | Indisponibilidade completa do site |

Um mesmo servidor físico pode participar de vários desses domínios simultaneamente.

Por exemplo, um servidor pode:

- Executar componentes do Management Cluster.
- Hospedar pods de control planes de diferentes Hosted Clusters.
- Executar máquinas virtuais workers.
- Participar de uma solução de armazenamento hiperconvergente.
- Compartilhar switches e alimentação elétrica com outros servidores.

Uma falha nesse servidor pode, portanto, produzir impactos em diversas camadas.

---

# 3. Arquitetura de referência para análise de falhas

Utilizaremos o seguinte ambiente hipotético durante esta aula.

## 3.1. Infraestrutura física

| Servidor | Função principal |
|---|---|
| `bm-master-01` | Control plane do Management Cluster |
| `bm-master-02` | Control plane do Management Cluster |
| `bm-master-03` | Control plane do Management Cluster |
| `bm-worker-01` | Virtualização e Hosted Control Planes |
| `bm-worker-02` | Virtualização e Hosted Control Planes |
| `bm-worker-03` | Virtualização e Hosted Control Planes |
| `bm-worker-04` | Virtualização e Hosted Control Planes |
| `bm-worker-05` | Virtualização e Hosted Control Planes |
| `bm-worker-06` | Virtualização e Hosted Control Planes |

## 3.2. Hosted Clusters

| Hosted Cluster | Workers | Finalidade |
|---|---:|---|
| `hcp-prod-01` | 6 | Produção |
| `hcp-prod-02` | 6 | Produção |
| `hcp-hml-01` | 3 | Homologação |
| `hcp-dev-01` | 3 | Desenvolvimento |

Total de 18 máquinas virtuais workers.

O dimensionamento é exclusivamente didático.

## 3.3. Distribuição ilustrativa

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        subgraph MCPC["Control Plane do Management Cluster"]
            M1["Master 01<br/>API e etcd"]
            M2["Master 02<br/>API e etcd"]
            M3["Master 03<br/>API e etcd"]
        end

        subgraph COMPUTE["Infraestrutura de computação"]

            subgraph H1["BM Worker 01"]
                CP1["Componentes HCP A"]
                VM1["VM A1"]
                VM2["VM B1"]
            end

            subgraph H2["BM Worker 02"]
                CP2["Componentes HCP B"]
                VM3["VM A2"]
                VM4["VM B2"]
            end

            subgraph H3["BM Worker 03"]
                CP3["Componentes HCP A"]
                VM5["VM A3"]
                VM6["VM C1"]
            end

            subgraph H4["BM Worker 04"]
                CP4["Componentes HCP C"]
                VM7["VM B3"]
                VM8["VM D1"]
            end

        end

        MCPC --> COMPUTE

    end

    STORAGE["Infraestrutura de armazenamento"]
    NETWORK["Infraestrutura de rede"]

    STORAGE --> MGMT
    NETWORK --> MGMT

    style MCPC fill:#e3f2fd,stroke:#1565c0,color:#111
    style COMPUTE fill:#e8f5e9,stroke:#2e7d32,color:#111
```

O diagrama apresenta somente parte dos servidores e das VMs para facilitar a visualização.

O aspecto fundamental é perceber que a infraestrutura física responsável por executar o Management Cluster também executa os componentes essenciais dos Hosted Clusters.

---

# 4. O que a Red Hat estabelece sobre falhas do Management Cluster?

A documentação do OpenShift 4.22 possui uma seção específica denominada **Impact of the failed management cluster component**.

Nela, a Red Hat apresenta uma matriz de impacto baseada na separação entre control plane e data plane.

## 4.1. Matriz oficial de disponibilidade

| Componente do Management Cluster que falhou | API do Hosted Control Plane | Data plane do Hosted Cluster |
|---|---|---|
| Worker node | Disponível | Disponível |
| Availability Zone | Disponível | Disponível |
| Control plane do Management Cluster | Disponível | Disponível |
| Control plane e workers do Management Cluster | Indisponível | Disponível |

A própria documentação ressalta que essa tabela não contempla todos os cenários possíveis de falha.

📖 [Impact of the failed management cluster component — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/troubleshoot-hcp_mgmt_component_loss_impact_2)

## 4.2. Como interpretar essa matriz no cenário KubeVirt?

Este é um dos pontos mais importantes de toda a arquitetura.

A matriz de HCP descreve o comportamento geral decorrente da separação entre control plane e data plane.

Entretanto, Hosted Control Planes pode ser utilizado com diferentes plataformas de infraestrutura, incluindo cenários nos quais os workers estão fisicamente separados do Management Cluster.

No nosso ambiente, os workers são máquinas virtuais executadas pelo próprio OpenShift Virtualization instalado no Management Cluster.

Consequentemente, precisamos considerar duas dimensões de disponibilidade:

1. A separação lógica entre control plane e data plane.
2. A dependência física das VMs em relação aos servidores do Management Cluster.

```mermaid
flowchart TB

    subgraph LOGICAL["Separação lógica"]

        CP["Hosted Control Plane"]

        DP["Data Plane"]

        CP <-->|"Comunicação"| DP

    end

    subgraph PHYSICAL["Dependência física compartilhada"]

        HOST["Servidores Bare Metal"]

        PODS["Pods do Hosted Control Plane"]

        VMS["VMs dos workers"]

        HOST --> PODS
        HOST --> VMS

    end

    CP -.-> PODS
    DP -.-> VMS
```

> **Atenção:** a indicação de data plane disponível na matriz geral de HCP não constitui garantia de que máquinas virtuais KubeVirt continuarão executando após a perda física de todos os servidores que as hospedam.

Essa distinção será utilizada em todos os cenários seguintes.

---

# 5. Os diferentes níveis de disponibilidade

Ao analisar uma indisponibilidade, precisamos evitar tratar o ambiente inteiro como uma entidade binária que está funcionando ou parada.

Podemos separar pelo menos seis dimensões.

| Dimensão | Pergunta operacional |
|---|---|
| Disponibilidade do Management Cluster | Consigo administrar a infraestrutura? |
| Disponibilidade do HyperShift | Os Hosted Clusters estão sendo reconciliados? |
| Disponibilidade do Hosted Control Plane | Consigo acessar a API do Hosted Cluster? |
| Disponibilidade da virtualização | As VMs continuam executando? |
| Disponibilidade do data plane | Os workers continuam operacionais? |
| Disponibilidade da aplicação | O usuário consegue utilizar o serviço? |

Essas dimensões podem apresentar estados diferentes simultaneamente.

Por exemplo:

```text
Management Cluster API:       Indisponível
Hosted Cluster API:           Disponível
VMs workers:                  Executando
Aplicações:                   Disponíveis
Criação de novos NodePools:   Comprometida
```

Ou:

```text
Management Cluster API:       Disponível
Hosted Cluster API:           Disponível
VMs workers:                  Executando
Aplicações:                   Indisponíveis
Storage das aplicações:       Indisponível
```

Essa separação será essencial para definir corretamente a causa raiz e o impacto de um incidente.

---

# 6. Cenário 1 — Falha de um master do Management Cluster

Considere um Management Cluster com três servidores de control plane.

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        subgraph ETCD["Control Plane e etcd"]

            M1["Master 01<br/>Falha"]

            M2["Master 02<br/>Operacional"]

            M3["Master 03<br/>Operacional"]

        end

        API["API Management Cluster"]

        M2 --> API
        M3 --> API

        API --> HCP["Hosted Control Planes"]

        API --> VIRT["OpenShift Virtualization"]

    end

    style M1 fill:#ffcdd2,stroke:#c62828,color:#111
    style M2 fill:#c8e6c9,stroke:#2e7d32,color:#111
    style M3 fill:#c8e6c9,stroke:#2e7d32,color:#111
```

## 6.1. Impacto no etcd

O etcd utiliza quorum baseado na maioria dos membros.

A documentação 4.22 estabelece:

| Quantidade de membros | Quorum necessário | Falhas simultâneas toleradas para manter quorum |
|---:|---:|---:|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

Em um ambiente de três membros, a perda de um deles ainda permite manter quorum com os dois membros restantes, desde que estejam saudáveis e conectados entre si.

📖 [Restoring etcd quorum for high availability clusters — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-dr_restoring_etcd_quorum_ha)

## 6.2. Impacto esperado nas demais camadas

Considerando que os demais componentes estejam saudáveis e que a falha esteja restrita a um master:

| Componente | Impacto esperado |
|---|---|
| Management API | Pode permanecer disponível |
| etcd do Management Cluster | Mantém quorum |
| HyperShift Operator | Pode continuar operacional |
| Hosted Control Planes | Sem impacto direto esperado |
| Workers KubeVirt | Sem impacto direto esperado |
| Aplicações | Sem impacto direto esperado |
| Redundância do Management Cluster | Reduzida |

A preocupação operacional passa a ser a perda de margem para uma segunda falha.

## 6.3. Investigação inicial

No Management Cluster:

```bash
oc --context=mgmt-01 get nodes
```

```bash
oc --context=mgmt-01 get clusteroperators
```

```bash
oc --context=mgmt-01 get pods \
  -n openshift-etcd \
  -o wide
```

```bash
oc --context=mgmt-01 get pods \
  -n openshift-kube-apiserver \
  -o wide
```

O objetivo é determinar:

- Qual servidor falhou.
- Quais membros permanecem operacionais.
- Se a API continua acessível.
- Se existem Operators degradados.
- Se houve impacto adicional em componentes hospedados.

> **Cuidados em produção:** a documentação alerta que determinadas intervenções simultâneas em mais de uma máquina de control plane podem causar perda de quorum e perda de dados.

📖 [Recovering a degraded etcd Operator — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/troubleshoot-cpmso_ts_mhc_etcd_degraded)

---

# 7. Cenário 2 — Perda do quorum do Management Cluster

Agora considere uma falha simultânea de dois dos três masters.

```mermaid
flowchart TB

    subgraph MGMTCP["Control Plane do Management Cluster"]

        M1["Master 01<br/>Indisponível"]

        M2["Master 02<br/>Indisponível"]

        M3["Master 03<br/>Operacional"]

        M3 --> Q["1 de 3 membros disponíveis"]

        Q --> LOSS["Quorum perdido"]

    end

    LOSS --> API["API administrativa comprometida"]

    API -.-> OPER["Reconciliação dos Operators comprometida"]

    API -.-> SCHED["Novas operações de scheduling comprometidas"]

    style M1 fill:#ffcdd2,stroke:#c62828,color:#111
    style M2 fill:#ffcdd2,stroke:#c62828,color:#111
    style LOSS fill:#ef9a9a,stroke:#b71c1c,color:#111
```

A perda de quorum compromete o funcionamento da API do OpenShift e as operações que dependem de leitura e escrita consistentes no etcd.

A documentação de recuperação de quorum identifica a restauração do acesso de leitura e escrita à API como resultado do procedimento de recuperação.

## 7.1. O que acontece com os Hosted Clusters?

A matriz oficial de HCP 4.22 indica que a falha do control plane do Management Cluster pode preservar:

- A disponibilidade da API dos Hosted Control Planes.
- A disponibilidade do data plane dos Hosted Clusters.

Para interpretar esse comportamento, considere que o Hosted Cluster possui componentes próprios de API e estado.

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        subgraph MGTCP["Control Plane administrativo indisponível"]

            MAPI["API Management Cluster"]

            METCD["etcd Management Cluster"]

        end

        subgraph WORKERS["Servidores físicos ainda operacionais"]

            subgraph HCPA["Hosted Control Plane A"]

                APIA["API Server A"]

                ETCDA["etcd A"]

                APIA <--> ETCDA

            end

            subgraph HCPB["Hosted Control Plane B"]

                APIB["API Server B"]

                ETCDB["etcd B"]

                APIB <--> ETCDB

            end

            VMA["VMs Workers A"]

            VMB["VMs Workers B"]

            APIA <--> VMA

            APIB <--> VMB

        end

    end

    style MGTCP fill:#ffcdd2,stroke:#c62828,color:#111
    style WORKERS fill:#e8f5e9,stroke:#2e7d32,color:#111
```

O cenário pressupõe que:

- Os servidores que executam os pods dos Hosted Control Planes continuam funcionando.
- Os respectivos volumes de etcd permanecem acessíveis.
- A infraestrutura de rede permanece operacional.
- Os endpoints de publicação permanecem funcionais.
- As máquinas virtuais continuam executando em seus hosts físicos.

## 7.2. Quais operações ficam comprometidas?

Mesmo que os Hosted Clusters permaneçam disponíveis, parte da capacidade administrativa depende da API do Management Cluster.

Como análise operacional das dependências:

| Operação | Impacto esperado durante a perda da API administrativa |
|---|---|
| Consultar `HostedCluster` | Comprometida |
| Consultar `HostedControlPlane` | Comprometida |
| Alterar `NodePool` | Comprometida |
| Criar Hosted Cluster | Comprometida |
| Criar novas VMs pela API | Comprometida |
| Administrar VMs via console do Management Cluster | Comprometida |
| Realizar atualização pelo HyperShift | Comprometida |
| Acessar API de um Hosted Cluster ainda operacional | Possível |
| Consultar pods de um Hosted Cluster operacional | Possível |
| Utilizar aplicações existentes | Possível, conforme dependências |

## 7.3. O Hosted Cluster pode continuar aceitando novas aplicações?

Se o Hosted Control Plane, seu etcd, seus componentes de scheduling e seus workers continuarem operacionais, operações internas do Hosted Cluster podem permanecer disponíveis.

Entretanto, existe uma distinção importante entre:

- Criar um pod utilizando capacidade já existente.
- Criar uma nova VM para aumentar a capacidade do Hosted Cluster.

A segunda operação depende da infraestrutura administrativa do Management Cluster.

Da mesma forma, um novo workload que precise provisionar armazenamento por meio de componentes dependentes do Management Cluster poderá enfrentar problemas adicionais.

A documentação geral de HA não garante individualmente o funcionamento de todas essas operações durante uma indisponibilidade prolongada.

> **A conclusão para produção é que a continuidade das aplicações existentes pode coexistir com a perda da capacidade de expansão e recuperação da infraestrutura.**

---

# 8. Cenário 3 — Indisponibilidade do HyperShift Operator

Considere agora que:

- A API do Management Cluster está saudável.
- O etcd está operacional.
- O OpenShift Virtualization está funcional.
- Os Hosted Control Planes estão executando.
- O HyperShift Operator apresenta falha.

```mermaid
flowchart TB

    MCE["Multicluster Engine"]

    HO["HyperShift Operator<br/>Indisponível"]

    MCE --> HO

    subgraph A["Hosted Cluster A"]

        CPOA["Control Plane Operator A"]

        CPA["Control Plane A"]

        WKA["Workers A"]

        CPOA --> CPA
        CPA --> WKA

    end

    subgraph B["Hosted Cluster B"]

        CPOB["Control Plane Operator B"]

        CPB["Control Plane B"]

        WKB["Workers B"]

        CPOB --> CPB
        CPB --> WKB

    end

    HO -.-> A
    HO -.-> B

    style HO fill:#ffcdd2,stroke:#c62828,color:#111
    style A fill:#e8f5e9,stroke:#2e7d32,color:#111
    style B fill:#e8f5e9,stroke:#2e7d32,color:#111
```

Como vimos na Aula 2, o HyperShift Operator gerencia o ciclo de vida dos Hosted Clusters.

O Control Plane Operator participa da operação dos componentes de cada control plane hospedado.

Essa separação permite identificar diferentes escopos de impacto.

## 8.1. Impactos potenciais

| Funcionalidade | Impacto potencial |
|---|---|
| Reconciliação de HostedCluster | Comprometida |
| Criação de Hosted Clusters | Comprometida |
| Alterações de configuração | Podem não ser reconciliadas |
| Alterações de versão | Podem ficar pendentes |
| Provisionamento de workers | Pode ser comprometido |
| VMs existentes | Não há evidência de desligamento automático causado apenas pela falha do HO |
| Control planes existentes | Podem permanecer executando |
| Aplicações existentes | Podem continuar operacionais |

Essa tabela representa uma análise da separação de responsabilidades dos Operators. A documentação consultada não estabelece garantias específicas para todos os modos de falha do processo do HyperShift Operator.

## 8.2. Investigação inicial

```bash
oc --context=mgmt-01 get deployments -A \
  | grep -i hypershift
```

```bash
oc --context=mgmt-01 get pods -A \
  | grep -i hypershift
```

```bash
oc --context=mgmt-01 get hostedclusters -A
```

```bash
oc --context=mgmt-01 get nodepools -A
```

Depois de identificar o Deployment correspondente:

```bash
oc --context=mgmt-01 logs \
  -n <namespace> \
  deployment/<deployment> \
  --all-containers=true \
  --tail=200
```

O objetivo é correlacionar a saúde do Operator com o estado da reconciliação dos diferentes Hosted Clusters.

📖 [Versioning for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)

---

# 9. Cenário 4 — Falha de um servidor físico que executa VMs

Este é um dos cenários mais importantes para quem está migrando de VMware para OpenShift Virtualization.

Considere três servidores físicos.

```mermaid
flowchart TB

    subgraph BM1["Servidor físico BM-01"]

        A1["Worker A1"]

        B1["Worker B1"]

        C1["Worker C1"]

    end

    subgraph BM2["Servidor físico BM-02"]

        A2["Worker A2"]

        B2["Worker B2"]

        C2["Worker C2"]

    end

    subgraph BM3["Servidor físico BM-03"]

        A3["Worker A3"]

        B3["Worker B3"]

        C3["Worker C3"]

    end

    FAILURE["Falha elétrica"] --> BM1

    style BM1 fill:#ffcdd2,stroke:#c62828,color:#111
    style FAILURE fill:#c62828,stroke:#c62828,color:#fff
```

O servidor `BM-01` perde energia abruptamente.

Nesse cenário, as máquinas virtuais que estavam sendo executadas nele perdem sua capacidade de execução naquele servidor.

Consequentemente:

| Hosted Cluster | Impacto inicial |
|---|---|
| Cluster A | Perda do worker A1 |
| Cluster B | Perda do worker B1 |
| Cluster C | Perda do worker C1 |

Uma única falha física afeta três clusters diferentes.

---

## 9.1. As VMs serão reiniciadas automaticamente em outro servidor?

**Por padrão, não.**

Essa é uma informação explícita da documentação do Red Hat OpenShift Virtualization 4.22.

A Red Hat estabelece que, por padrão, as máquinas virtuais não são automaticamente recuperadas em outros nodes disponíveis quando um node falha.

Para reduzir a indisponibilidade e permitir recuperação automática, a documentação recomenda:

1. Configurar uma estratégia de execução apropriada para as VMs.
2. Instalar e configurar o Node Health Check Operator.
3. Configurar um mecanismo de remediação.
4. Garantir capacidade suficiente nos demais nodes.

Sem os mecanismos de monitoramento e remediação, as VMs podem permanecer indisponíveis até que o servidor original seja recuperado.

📖 [Node health monitoring for protection of virtual machines — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_recommended_node_practices)

---

## 9.2. Comparação com VMware HA

Para quem possui experiência com VMware, essa é uma diferença operacional relevante.

| Funcionalidade | VMware | OpenShift Virtualization |
|---|---|---|
| Monitoramento de hosts | Infraestrutura VMware HA | Node Health Check Operator |
| Recuperação após falha física | Conforme configuração do vSphere HA | Requer política e remediação apropriadas |
| Migração planejada | vMotion | Live Migration |
| Isolamento de host com falha | Mecanismos de HA da infraestrutura | Remediation e fencing |
| Reinicialização de VMs | Conforme políticas VMware | RunStrategy e mecanismos de recuperação |
| Capacidade de recuperação | Capacidade disponível nos hosts | Capacidade disponível nos nodes |

A comparação é funcional. Os mecanismos de implementação e as garantias de disponibilidade são diferentes.

> **Instalar o OpenShift Virtualization e criar VMs não significa que a infraestrutura já possui uma solução completa de recuperação automática equivalente à configuração de HA que você utilizava no VMware.**

---

# 10. Node Health Check e mecanismos de remediação

Para compreender a recuperação de uma VM após falha física, precisamos introduzir três componentes.

- Node Health Check Operator — NHC.
- Self Node Remediation — SNR.
- Fence Agents Remediation — FAR.

## 10.1. Arquitetura de recuperação

```mermaid
flowchart TB

    NODE["Servidor físico"]

    FAILURE["Falha ou perda de conectividade"]

    HEALTH["Node Health Check Operator"]

    POLICY["Condições e duração da falha"]

    REM["Remediation Operator"]

    SNR["Self Node Remediation"]

    FAR["Fence Agents Remediation"]

    RECOVERY["Recuperação das VMs em capacidade disponível"]

    FAILURE --> NODE

    NODE -.-> HEALTH

    HEALTH --> POLICY

    POLICY --> REM

    REM --> SNR

    REM --> FAR

    SNR --> RECOVERY

    FAR --> RECOVERY

    style FAILURE fill:#ffcdd2,stroke:#c62828,color:#111
    style RECOVERY fill:#c8e6c9,stroke:#2e7d32,color:#111
```

O diagrama representa as alternativas de remediação. A escolha depende das características da infraestrutura.

---

## 10.2. Node Health Check Operator

O NHC monitora alterações no estado dos nodes e permite acionar ações de remediação automática.

A documentação esclarece que as ações são iniciadas depois que as condições monitoradas permanecem no estado configurado durante o período definido em:

```yaml
spec:
  unhealthyConditions:
    - duration: <duracao-configurada>
```

Esse é um fragmento estrutural, sem os demais campos necessários para aplicação.

O tempo de detecção depende da configuração das condições monitoradas.

Consequentemente, o tempo de recuperação de uma VM inclui mais fatores além do tempo necessário para inicializar seu sistema operacional.

---

## 10.3. Self Node Remediation — SNR

O SNR é recomendado para cenários nos quais:

- O node não possui uma interface de gerenciamento.
- A interface de gerenciamento pode ficar inacessível.
- Não existe dependência de um BMC para executar o mecanismo de remediação.

Existe uma restrição importante na documentação 4.22.

> **A Red Hat orienta não utilizar Self Node Remediation com armazenamento hiperconvergente.**

A justificativa é que a indisponibilidade da API pode provocar ações de remediação que afetem negativamente os domínios de proteção do armazenamento hiperconvergente.

Esse detalhe será extremamente importante se adotarmos uma arquitetura com armazenamento hiperconvergente nos mesmos servidores responsáveis pela virtualização.

---

## 10.4. Fence Agents Remediation — FAR

O FAR utiliza a infraestrutura de gerenciamento do servidor, como o BMC, para realizar a remediação.

A documentação o identifica como a opção de recuperação mais rápida entre os mecanismos recomendados para esse contexto.

Seu funcionamento exige que a interface de gerenciamento esteja acessível pela rede de pods Kubernetes.

```mermaid
flowchart LR

    NHC["Node Health Check"]

    FAR["Fence Agents Remediation"]

    NET["Rede de gerenciamento"]

    BMC["BMC do servidor"]

    HOST["Servidor físico"]

    NHC --> FAR

    FAR --> NET

    NET --> BMC

    BMC --> HOST
```

Essa arquitetura tem uma consequência direta para o planejamento da rede bare metal.

A rede de gerenciamento dos servidores precisa ser considerada também no desenho dos mecanismos de recuperação.

A existência de um BMC acessível pelo notebook do administrador não comprova que a rede dos pods responsáveis pela remediação consiga alcançá-lo.

### Requisito para armazenamento hiperconvergente

A documentação estabelece que, para configurações hiperconvergentes, deve ser utilizado o FAR.

Também orienta configurar o parâmetro `minHealthy` do Node Health Check com o número total de nodes menos um, dentro do contexto de proteção descrito.

Por exemplo, considerando um conjunto monitorado de seis nodes:

```text
Total de nodes: 6
minHealthy:     5
```

A finalidade é evitar remediações simultâneas de múltiplos workers dentro do mesmo domínio relevante de armazenamento e replicação.

📖 [Node remediation strategies for OpenShift Virtualization — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_node_remediation_strategies)

---

# 11. RunStrategy das máquinas virtuais

Outro elemento necessário para compreender a recuperação de VMs é a configuração `runStrategy`.

A documentação do OpenShift Virtualization 4.22 recomenda a estratégia:

```yaml
spec:
  runStrategy: Always
```

Essa configuração permite que a VM seja recuperada em outros nodes disponíveis dentro do modelo de recuperação documentado.

Entretanto, a estratégia de execução precisa estar acompanhada dos mecanismos de monitoramento, remediação e capacidade disponível.

## 11.1. Como inspecionar as VMs existentes

No Management Cluster:

```bash
oc --context=mgmt-01 get virtualmachines -A
```

Para visualizar as estratégias registradas:

```bash
oc --context=mgmt-01 get virtualmachines -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,VM:.metadata.name,RUNSTRATEGY:.spec.runStrategy'
```

Exemplo ilustrativo:

```text
NAMESPACE        VM                 RUNSTRATEGY
clusters-prod    prod-worker-01     Always
clusters-prod    prod-worker-02     Always
clusters-hml     hml-worker-01      Always
```

Para inspecionar uma máquina específica:

```bash
oc --context=mgmt-01 get virtualmachine <nome-vm> \
  -n <namespace> \
  -o yaml
```

> **Atenção para VMs gerenciadas pelo HyperShift:** a recomendação de `runStrategy: Always` vem da documentação geral de virtualização. Não devemos editar diretamente as VMs dos NodePools sem confirmar como essa configuração é controlada pelo mecanismo de provisionamento do HyperShift e quais alterações são suportadas.

As referências desta aula não estabelecem o valor padrão de `runStrategy` para todas as VMs criadas pelos NodePools KubeVirt.

---

# 12. Falha inesperada versus manutenção planejada

Uma das distinções mais importantes na operação da plataforma é a diferença entre migração e recuperação.

## 12.1. Manutenção planejada

O servidor físico continua operacional.

É possível transferir a execução de uma VM para outro node antes de desligar o servidor.

```mermaid
sequenceDiagram

    participant ADM as Administrador
    participant SRC as Servidor físico de origem
    participant VM as VM Worker
    participant DST as Servidor físico de destino

    ADM->>SRC: Inicia manutenção planejada

    SRC->>DST: Inicia Live Migration

    VM->>DST: Transferência da execução

    DST-->>ADM: VM operacional no destino

    ADM->>SRC: Prossegue com manutenção
```

## 12.2. Falha inesperada

O servidor deixa de executar a VM abruptamente.

```mermaid
sequenceDiagram

    participant SRC as Servidor físico de origem
    participant NHC as Node Health Check
    participant REM as Remediation Operator
    participant DST as Servidor físico de destino
    participant HC as Hosted Cluster

    SRC--xNHC: Falha física

    NHC->>NHC: Detecta condição de falha

    NHC->>REM: Solicita remediação

    REM->>SRC: Executa mecanismo de isolamento

    REM-->>DST: Possibilita recuperação

    DST->>DST: Inicialização da VM

    DST->>HC: Worker retorna à operação
```

O segundo diagrama descreve uma sequência funcional simplificada. A recuperação efetiva depende da estratégia configurada, do acesso ao armazenamento e dos componentes disponíveis.

## 12.3. Comparação

| Característica | Live Migration | Recuperação após falha |
|---|---|---|
| Servidor de origem operacional | Necessário | Pode estar indisponível |
| Preservação da execução da VM | Objetivo da migração | Não deve ser presumida |
| Inicialização do sistema operacional | Normalmente evitada | Pode ser necessária |
| Dependência de detecção de falha | Não | Sim |
| Dependência de remediação | Não no fluxo normal de migração | Pode ser necessária |
| Interrupção dos workloads | Pode ser evitada | Pode ocorrer |
| Necessidade de capacidade alternativa | Sim | Sim |

Uma VM cujo host perdeu energia não pode ser live migrated a partir daquele host.

Essa diferença precisa orientar tanto os procedimentos de manutenção quanto o planejamento de disaster recovery.

---

# 13. Live Migration dos workers KubeVirt

A documentação específica de HCP sobre OpenShift Virtualization 4.22 estabelece que as VMs dos Hosted Clusters podem ser automaticamente migradas durante atualizações e manutenções do Management Cluster.

O objetivo é preservar a disponibilidade dos workloads.

## 13.1. Requisitos de armazenamento

A documentação informa que a Live Migration é habilitada por padrão quando as VMs utilizam armazenamento `ReadWriteMany` — RWX — para:

- O volume raiz da máquina virtual.
- As StorageClasses mapeadas ao provider `kubevirt-csi`.

Esse requisito possui impacto direto no planejamento de armazenamento da plataforma.

```mermaid
flowchart TB

    subgraph SRC["Servidor físico de origem"]

        VM1["VM Worker em execução"]

    end

    subgraph DST["Servidor físico de destino"]

        VM2["Execução após migração"]

    end

    STORAGE["Armazenamento compartilhado RWX"]

    VM1 --> STORAGE
    VM2 --> STORAGE

    VM1 -.->|"Live Migration"| VM2

    style STORAGE fill:#e3f2fd,stroke:#1565c0,color:#111
```

A documentação de pré-requisitos também estabelece a utilização de OVN-Kubernetes para suporte à Live Migration dos nodes nessa arquitetura.

## 13.2. Como verificar se um NodePool suporta Live Migration

A Red Hat disponibiliza uma condição específica no recurso NodePool:

```text
KubeVirtNodesLiveMigratable
```

Essa condição permite verificar se as VMs daquele conjunto podem ser migradas.

```bash
oc --context=mgmt-01 get nodepool general \
  -n clusters \
  -o jsonpath='{range .status.conditions[?(@.type=="KubeVirtNodesLiveMigratable")]}{.status}{"\n"}{.reason}{"\n"}{.message}{"\n"}{end}'
```

Exemplo de resultado indicando problema:

```text
False
DisksNotLiveMigratable
3 of 3 machines are not live migratable
```

A documentação registra exemplos nos quais as máquinas não podem ser migradas porque os PVCs utilizados pelos discos não são compartilhados.

Para visualizar todas as condições:

```bash
oc --context=mgmt-01 get nodepool general \
  -n clusters \
  -o yaml
```

## 13.3. Por que isso deve ser verificado antes de um upgrade?

Imagine que você possui:

- 10 Hosted Clusters.
- 30 NodePools.
- 120 máquinas virtuais.

Se um conjunto de workers não permitir Live Migration, a manutenção do servidor físico poderá ter consequências diferentes para aquele grupo.

Por isso, a análise de migrabilidade deve ser realizada antes de:

- Atualizações do Management Cluster.
- Atualizações do OpenShift Virtualization.
- Manutenções de firmware.
- Substituições de hardware.
- Reinicializações de servidores.
- Operações de manutenção de rede e armazenamento.

📖 [Live migration for compute nodes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_live_migration)

📖 [Prerequisites to deploy hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)

---

# 14. Cenário 5 — Falha de um servidor que hospeda control planes e VMs

Esse cenário demonstra a importância de considerar o posicionamento de workloads do Management Cluster.

Considere um servidor físico hospedando simultaneamente:

- Um componente do Hosted Control Plane A.
- Um membro de etcd do Hosted Cluster B.
- Dois workers virtuais do Hosted Cluster A.
- Um worker virtual do Hosted Cluster C.

```mermaid
flowchart TB

    FAILURE["Falha física"]

    subgraph BM["Servidor BM-04"]

        APIA["Componente do API Server A"]

        ETCDB["Membro etcd B"]

        VMA1["Worker VM A1"]

        VMA2["Worker VM A2"]

        VMC1["Worker VM C1"]

    end

    FAILURE --> BM

    APIA -.-> A["Hosted Cluster A"]

    VMA1 -.-> A

    VMA2 -.-> A

    ETCDB -.-> B["Hosted Cluster B"]

    VMC1 -.-> C["Hosted Cluster C"]

    style BM fill:#ffebee,stroke:#c62828,color:#111
```

O evento físico possui impactos diferentes em cada cluster.

| Hosted Cluster | Impacto inicial |
|---|---|
| Cluster A | Perda de capacidade de controle e computação |
| Cluster B | Redução da redundância do etcd |
| Cluster C | Perda de um worker |

A severidade dependerá de fatores como:

- Quantidade de réplicas dos componentes.
- Distribuição de componentes entre hosts.
- Disponibilidade dos volumes.
- Capacidade computacional remanescente.
- Redundância das aplicações.
- Existência de remediação automática.

Esse exemplo mostra como uma falha pode atingir simultaneamente os dois lados de um mesmo Hosted Cluster.

---

# 15. Cenário 6 — Indisponibilidade do control plane de um Hosted Cluster

Agora considere que o Management Cluster continua saudável, mas o Hosted Control Plane de produção apresenta uma falha.

```mermaid
flowchart TB

    MGMT["Management Cluster operacional"]

    subgraph A["Hosted Cluster A"]

        CPA["Control Plane A<br/>Indisponível"]

        VMA["VMs Workers A<br/>Executando"]

        APPA["Aplicações A"]

        VMA --> APPA

    end

    subgraph B["Hosted Cluster B"]

        CPB["Control Plane B<br/>Operacional"]

        VMB["VMs Workers B"]

        APPB["Aplicações B"]

        CPB --> VMB
        VMB --> APPB

    end

    MGMT --> A
    MGMT --> B

    style CPA fill:#ffcdd2,stroke:#c62828,color:#111
    style CPB fill:#c8e6c9,stroke:#2e7d32,color:#111
```

A falha pode estar relacionada a:

- API Server.
- etcd.
- Infraestrutura de publicação.
- Control Plane Operator.
- Armazenamento.
- Rede.
- Componentes de conectividade.

## 15.1. Impactos potenciais

| Funcionalidade | Impacto |
|---|---|
| `oc get nodes` no cluster afetado | Comprometido se a API estiver indisponível |
| `oc get pods` | Comprometido |
| `oc logs` | Comprometido |
| `oc exec` | Comprometido |
| Alterações de Deployments | Comprometidas |
| Novas decisões de scheduling | Comprometidas |
| Workers virtuais existentes | Podem continuar executando |
| Aplicações existentes | Podem continuar atendendo |
| Demais Hosted Clusters | Podem permanecer operacionais |

A disponibilidade das aplicações dependerá da continuidade dos workers e das demais dependências.

## 15.2. O maior risco durante esse incidente

Uma aplicação pode continuar respondendo inicialmente e perder disponibilidade posteriormente.

Considere:

```text
10:00 — Control plane fica indisponível.
10:05 — Aplicação continua respondendo.
10:15 — Um worker apresenta falha.
10:16 — Capacidade de recuperação de workloads está comprometida.
10:20 — Aplicação perde parte significativa das réplicas.
```

Essa linha do tempo é um exemplo hipotético.

Ela representa o risco de uma segunda falha durante um período em que os mecanismos de gerenciamento e reconciliação estão prejudicados.

---

# 16. Cenário 7 — Perda do armazenamento compartilhado

O armazenamento pode ser um dos maiores domínios de falha compartilhados da plataforma.

Como vimos anteriormente, a documentação de HCP sobre OpenShift Virtualization estabelece que, na ausência de configuração avançada, a StorageClass padrão é utilizada para:

- Imagens das máquinas virtuais KubeVirt.
- Mapeamento do KubeVirt CSI.
- Volumes de etcd dos Hosted Control Planes.

```mermaid
flowchart TB

    STORAGE["Backend de armazenamento compartilhado"]

    SC["StorageClass padrão"]

    STORAGE --> SC

    SC --> ETCD["Volumes etcd<br/>Hosted Clusters"]

    SC --> VM["Discos das VMs Workers"]

    SC --> CSI["KubeVirt CSI"]

    CSI --> PVC["PVCs das aplicações"]

    ETCD --> CP["Disponibilidade das APIs"]

    VM --> NODE["Disponibilidade dos workers"]

    PVC --> APPS["Disponibilidade das aplicações"]

    style STORAGE fill:#ffebee,stroke:#c62828,color:#111
```

📖 [Storage for hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2)

## 16.1. Impacto potencial por consumidor

| Consumidor | Consequência potencial da perda de storage |
|---|---|
| etcd dos Hosted Clusters | Comprometimento das APIs e do estado dos clusters |
| Disco raiz das VMs | Problemas de execução, inicialização ou recuperação |
| PVCs das aplicações | Indisponibilidade ou falhas de acesso aos dados |
| Provisionamento de novas VMs | Falha na disponibilização de volumes |
| Live Migration | Comprometimento da mobilidade das VMs |

O comportamento exato durante uma falha de I/O depende da solução de armazenamento, do CSI e da configuração dos volumes.

Não existe uma resposta universal que permita afirmar que todas as VMs serão imediatamente desligadas ou permanecerão operacionais após a perda do backend.

## 16.2. Falha compartilhada de storage externo

Mesmo que os servidores físicos estejam distribuídos entre vários racks, todos os workloads podem depender do mesmo storage externo.

Nesse caso, a distribuição física de computação não elimina o risco de indisponibilidade compartilhada do armazenamento.

## 16.3. Falha de storage hiperconvergente

Quando os mesmos servidores fornecem computação e armazenamento, uma falha física pode remover simultaneamente:

- CPU.
- Memória.
- Máquinas virtuais.
- Componentes de control planes.
- Capacidade de armazenamento.
- Parte da redundância dos dados.

Esse é um dos motivos pelos quais a documentação estabelece cuidados específicos para a remediação automática em ambientes hiperconvergentes.

> **Para o planejamento de produção, a escolha do mecanismo de remediação deve considerar a arquitetura física do armazenamento desde o início.**

---

# 17. Cenário 8 — Falha de conectividade de rede

Uma falha de rede pode produzir sintomas semelhantes aos de uma falha física.

Imagine um servidor que continua ligado e executando suas VMs, mas perde a conectividade com parte da infraestrutura.

```mermaid
flowchart LR

    subgraph MGMT["Management Cluster"]

        API["API Management Cluster"]

        HCP["Hosted Control Planes"]

        NHC["Node Health Check"]

    end

    PARTITION["Partição de rede"]

    subgraph HOST["Servidor físico isolado"]

        VM1["Worker A1"]

        VM2["Worker B1"]

        VM3["Worker C1"]

    end

    MGMT --- PARTITION

    PARTITION -.- HOST

    style PARTITION fill:#ffcdd2,stroke:#c62828,color:#111
```

## 17.1. O servidor pode continuar executando as VMs?

A perda de conectividade não demonstra, por si só, que o servidor perdeu energia ou deixou de executar processos.

Essa diferença é fundamental para a segurança das operações de recuperação.

| Situação | Servidor pode continuar executando VMs? |
|---|---|
| Perda completa de energia | Não |
| Falha total do hardware | Não, dependendo da falha |
| Falha de uma interface de rede | Sim |
| Falha de switch | Sim |
| Perda de acesso à API | Sim |
| Partição de rede | Sim |

## 17.2. Risco de recuperação simultânea

Considere uma VM que permanece em execução em um servidor isolado.

Se uma recuperação inadequada permitir o início de outra instância utilizando os mesmos recursos persistentes, existe o risco de condições concorrentes de acesso aos dados.

A preocupação operacional é assegurar que o servidor anterior esteja adequadamente isolado antes de recuperar workloads que dependem de exclusividade de execução ou armazenamento.

É justamente nesse contexto que os mecanismos de fencing e remediação assumem importância.

## 17.3. Falha do Konnectivity

Relembrando a aula anterior, existe uma condição específica para investigar a capacidade do control plane de alcançar o data plane:

```text
DataPlaneConnectionAvailable
```

A indisponibilidade dessa comunicação pode afetar operações administrativas mesmo quando os workers continuam executando suas aplicações.

| Operação | Comportamento possível |
|---|---|
| `oc get pods` | Funciona |
| `oc get nodes` | Funciona |
| `oc logs` | Falha |
| `oc exec` | Falha |
| `oc port-forward` | Falha |
| Tráfego da aplicação | Pode permanecer operacional |

A documentação orienta verificar os agents, o servidor Konnectivity, as NetworkPolicies e as regras de firewall.

📖 [Troubleshooting connectivity from the control plane to the data plane — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-hcp_ts_connect_data_plane)

---

# 18. Cenário 9 — Perda de um rack ou Availability Zone

A matriz de disponibilidade de HCP indica que a perda de uma Availability Zone pode preservar a disponibilidade do control plane e do data plane.

Para interpretar essa capacidade no ambiente bare metal, precisamos analisar como os recursos estão distribuídos fisicamente.

## 18.1. Distribuição inadequada

Considere três masters localizados no mesmo rack.

```mermaid
flowchart TB

    subgraph R1["Rack 01"]

        M1["Master 01"]

        M2["Master 02"]

        M3["Master 03"]

        W1["Worker físico 01"]

    end

    subgraph R2["Rack 02"]

        W2["Worker físico 02"]

        W3["Worker físico 03"]

    end

    subgraph R3["Rack 03"]

        W4["Worker físico 04"]

        W5["Worker físico 05"]

    end

    FAILURE["Falha elétrica do Rack 01"] --> R1

    style R1 fill:#ffcdd2,stroke:#c62828,color:#111
```

Embora existam três masters, todos pertencem ao mesmo domínio de falha elétrica.

A perda do rack representa a perda simultânea dos três.

## 18.2. Distribuição mais resiliente

```mermaid
flowchart TB

    subgraph R1["Rack 01"]

        M1["Master 01"]

        W1["Worker físico 01"]

        W2["Worker físico 02"]

        A1["Worker virtual A1"]

    end

    subgraph R2["Rack 02"]

        M2["Master 02"]

        W3["Worker físico 03"]

        W4["Worker físico 04"]

        A2["Worker virtual A2"]

    end

    subgraph R3["Rack 03"]

        M3["Master 03"]

        W5["Worker físico 05"]

        W6["Worker físico 06"]

        A3["Worker virtual A3"]

    end

    style R1 fill:#e3f2fd,stroke:#1565c0,color:#111
    style R2 fill:#e8f5e9,stroke:#2e7d32,color:#111
    style R3 fill:#fff3e0,stroke:#ef6c00,color:#111
```

Esse desenho ilustrativo distribui os masters e os workers virtuais entre três racks.

Para que essa distribuição realmente produza os benefícios desejados, também precisamos avaliar:

- Alimentação elétrica independente.
- Redundância de switches.
- Caminhos de acesso ao storage.
- Independência dos domínios de replicação.
- Distribuição dos componentes de control plane.
- Capacidade restante após a perda de um rack.

Um rack pode ser utilizado como referência para representar um domínio físico de falha. Isso não significa automaticamente que ele esteja configurado como uma Availability Zone reconhecida pelos componentes da plataforma.

## 18.3. Distribuição das VMs dos NodePools

A documentação do OpenShift 4.22 alerta explicitamente que VMs de um mesmo NodePool podem ser posicionadas no mesmo node físico.

Ela apresenta a utilização de:

- `topologySpreadConstraint`.
- Kube Descheduler Operator.
- Perfil `SoftTopologyAndDuplicates`.
- Perfil `KubeVirtRelieveAndMigrate`.

Esses mecanismos ajudam a manter uma distribuição mais adequada das VMs entre os nodes.

📖 [Spreading node pool VMs by using topologySpreadConstraint — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_topology_spread_constraint)

---

# 19. Os três níveis de alta disponibilidade das aplicações

Nesta arquitetura, a disponibilidade de uma aplicação deve ser analisada em três níveis simultaneamente.

## 19.1. Primeiro nível — Aplicação

A aplicação possui três réplicas distribuídas entre diferentes workers.

```mermaid
flowchart LR

    APP["Deployment<br/>3 réplicas"]

    APP --> P1["Pod 01"]

    APP --> P2["Pod 02"]

    APP --> P3["Pod 03"]

    P1 --> W1["Worker VM 01"]

    P2 --> W2["Worker VM 02"]

    P3 --> W3["Worker VM 03"]
```

## 19.2. Segundo nível — Virtualização

Os workers virtuais precisam estar distribuídos entre servidores físicos distintos.

```mermaid
flowchart LR

    W1["Worker VM 01"] --> BM1["Bare Metal 01"]

    W2["Worker VM 02"] --> BM2["Bare Metal 02"]

    W3["Worker VM 03"] --> BM3["Bare Metal 03"]
```

## 19.3. Terceiro nível — Infraestrutura física

Os servidores precisam estar distribuídos de forma coerente com os domínios físicos de falha.

```mermaid
flowchart LR

    BM1["Bare Metal 01"] --> R1["Rack 01"]

    BM2["Bare Metal 02"] --> R2["Rack 02"]

    BM3["Bare Metal 03"] --> R3["Rack 03"]
```

## 19.4. Visão consolidada

| Réplica | Worker virtual | Servidor físico | Rack |
|---|---|---|---|
| Pod 01 | VM 01 | BM 01 | Rack 01 |
| Pod 02 | VM 02 | BM 02 | Rack 02 |
| Pod 03 | VM 03 | BM 03 | Rack 03 |

Essa distribuição reduz a concentração das réplicas em um mesmo domínio físico.

Entretanto, se todas utilizarem um serviço de armazenamento indisponível ou uma infraestrutura de rede comum sem redundância, ainda haverá pontos compartilhados de falha.

**A disponibilidade de uma aplicação precisa ser avaliada desde o pod até suas dependências físicas e persistentes.**

---

# 20. Cenário 10 — Indisponibilidade completa do Management Cluster

Agora chegamos ao cenário mais crítico.

Precisamos distinguir diferentes significados de indisponibilidade completa.

## 20.1. Situação A — Perda completa do control plane administrativo

Os três masters estão indisponíveis, mas os servidores físicos de computação continuam operacionais.

```mermaid
flowchart TB

    subgraph CONTROL["Control Plane Management Cluster"]

        M1["Master 01 OFF"]

        M2["Master 02 OFF"]

        M3["Master 03 OFF"]

    end

    subgraph COMPUTE["Infraestrutura de computação operacional"]

        HCP["Hosted Control Planes"]

        VM["Workers KubeVirt"]

        APP["Aplicações"]

        HCP <--> VM
        VM --> APP

    end

    style CONTROL fill:#ffcdd2,stroke:#c62828,color:#111
    style COMPUTE fill:#e8f5e9,stroke:#2e7d32,color:#111
```

Neste cenário, a matriz de HCP contempla a possibilidade de continuidade dos Hosted Control Planes e do data plane.

A continuidade depende dos componentes e da infraestrutura que ainda estão executando.

O risco aumenta conforme o tempo de indisponibilidade, principalmente se forem necessárias novas operações de gerenciamento ou recuperação.

---

## 20.2. Situação B — Perda dos servidores que hospedam os control planes, com workers externos

Esta é uma possibilidade em arquiteturas HCP que utilizam infraestrutura de computação externa.

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster indisponível"]

        MCP["Control Plane do Management Cluster"]

        HCP["Hosted Control Planes"]

    end

    subgraph EXT["Infraestrutura de computação externa"]

        W1["Worker 01"]

        W2["Worker 02"]

        W3["Worker 03"]

        APP["Aplicações"]

        W1 --> APP
        W2 --> APP
        W3 --> APP

    end

    style MGMT fill:#ffcdd2,stroke:#c62828,color:#111
    style EXT fill:#e8f5e9,stroke:#2e7d32,color:#111
```

Nessa topologia, existe uma independência física maior entre os ambientes.

Ela ajuda a compreender por que a matriz genérica da Red Hat contempla um data plane ainda disponível mesmo quando o control plane e os workers do Management Cluster estão indisponíveis.

---

## 20.3. Situação C — Perda física de todos os servidores do Management Cluster com KubeVirt local

Essa é a situação correspondente à perda completa da infraestrutura que estamos planejando.

```mermaid
flowchart TB

    FAILURE["Perda total da infraestrutura física"]

    subgraph MGMT["Management Cluster"]

        MCP["Control Plane administrativo"]

        HO["HyperShift"]

        HCP["Hosted Control Planes"]

        VIRT["OpenShift Virtualization"]

        VM["Máquinas virtuais workers"]

        APPS["Aplicações"]

        VIRT --> VM
        VM --> APPS

    end

    FAILURE --> MGMT

    style MGMT fill:#ffebee,stroke:#c62828,color:#111
    style FAILURE fill:#c62828,stroke:#c62828,color:#fff
```

Se todos os servidores físicos que executam as VMs estão desligados ou destruídos:

| Componente | Situação |
|---|---|
| API do Management Cluster | Indisponível |
| etcd do Management Cluster | Indisponível |
| HyperShift Operator | Indisponível |
| Hosted Control Planes locais | Indisponíveis |
| OpenShift Virtualization local | Indisponível |
| VMs workers locais | Sem capacidade de execução |
| Aplicações executadas nessas VMs | Indisponíveis |
| Recuperação | Dependente da restauração da infraestrutura ou de um ambiente alternativo |

Essa conclusão decorre diretamente da dependência física das cargas virtuais em relação aos hosts.

O desacoplamento lógico dos control planes não fornece, sozinho, recuperação contra a perda física de toda a infraestrutura compartilhada.

---

# 21. Planejamento de capacidade para recuperação de falhas

A documentação de OpenShift Virtualization recomenda que haja capacidade disponível para receber as VMs dos nodes afetados.

Precisamos transformar essa orientação em um planejamento quantitativo.

## 21.1. Exemplo com seis servidores físicos

Considere:

| Recurso por servidor | Capacidade |
|---|---:|
| CPU física | 64 cores |
| Memória RAM | 512 GiB |
| Quantidade de servidores | 6 |

Capacidade física total:

| Recurso | Total |
|---|---:|
| CPU | 384 cores |
| Memória | 3.072 GiB |

Após a perda de um servidor:

| Recurso | Capacidade remanescente |
|---|---:|
| CPU | 320 cores |
| Memória | 2.560 GiB |

Após a perda de dois servidores:

| Recurso | Capacidade remanescente |
|---|---:|
| CPU | 256 cores |
| Memória | 2.048 GiB |

## 21.2. Modelo N+1

Se desejamos suportar a perda de um servidor entre seis servidores idênticos, o limite matemático inicial de ocupação antes da falha é:

\[
\frac{6-1}{6}\times100 = 83{,}33\%
\]

## 21.3. Modelo N+2

Para suportar a perda de dois servidores:

\[
\frac{6-2}{6}\times100 = 66{,}67\%
\]

| Servidores | Tolerância planejada | Limite teórico de ocupação |
|---:|---|---:|
| 3 | N+1 | 66,67% |
| 4 | N+1 | 75% |
| 6 | N+1 | 83,33% |
| 6 | N+2 | 66,67% |
| 8 | N+1 | 87,50% |
| 8 | N+2 | 75% |

Esses percentuais são cálculos de capacidade bruta para servidores idênticos. Não representam limites recomendados oficialmente pela Red Hat.

Em um planejamento real, precisamos descontar ou considerar:

- Recursos reservados pelo sistema operacional.
- Recursos utilizados pelo Management Cluster.
- Consumo dos Hosted Control Planes.
- Overhead de virtualização.
- Capacidade necessária para Live Migration.
- Fragmentação de CPU e memória.
- Restrições de afinidade.
- Restrições NUMA.
- Dispositivos dedicados.
- Overcommit.
- Recursos indisponíveis por falha de storage.

### Exemplo de fragmentação

Imagine que existem três servidores com memória disponível:

| Servidor | Memória livre |
|---|---:|
| BM-01 | 40 GiB |
| BM-02 | 40 GiB |
| BM-03 | 40 GiB |
| **Total** | **120 GiB** |

Precisamos recuperar uma VM que exige 64 GiB de memória disponível em um único servidor.

Embora exista capacidade agregada suficiente, nenhum servidor possui individualmente a memória necessária.

Por isso, a análise de recuperação deve considerar também o tamanho e as restrições de cada VM.

---

# 22. Como calcular o tempo de recuperação de um worker?

A documentação de remediação informa que o tempo de recuperação depende, entre outros fatores, da quantidade de VMs nos nodes que falharam.

Podemos utilizar o seguinte modelo conceitual de planejamento:

\[
T_{recuperação} \approx
T_{detecção} +
T_{remediação} +
T_{provisionamento} +
T_{boot} +
T_{Ready}
\]

| Componente | Significado |
|---|---|
| \(T_{detecção}\) | Tempo para identificar a falha do node |
| \(T_{remediação}\) | Tempo necessário para executar a estratégia de recuperação |
| \(T_{provisionamento}\) | Tempo para disponibilizar a infraestrutura virtual no destino |
| \(T_{boot}\) | Tempo de inicialização do sistema operacional |
| \(T_{Ready}\) | Tempo para o worker voltar a reportar disponibilidade |

A fórmula é um modelo didático. Algumas dessas etapas podem ocorrer parcialmente em paralelo.

## 22.1. Exemplo hipotético

| Etapa | Tempo |
|---|---:|
| Detecção | 3 minutos |
| Remediação | 2 minutos |
| Disponibilização da VM | 1 minuto |
| Inicialização | 2 minutos |
| Worker Ready | 1 minuto |
| **Total estimado** | **9 minutos** |

Esses tempos não são valores padrão do produto nem um SLA da Red Hat.

Em um laboratório, será importante medir o comportamento real da infraestrutura sob diferentes condições de carga e quantidade de VMs afetadas.

A recuperação do worker também não corresponde necessariamente à recuperação completa da aplicação.

Dependendo do workload, ainda poderão existir processos de montagem de volumes, inicialização de containers, recuperação de bancos de dados e verificação de readiness.

---

# 23. Matriz consolidada de impacto

A tabela abaixo reúne os principais cenários estudados.

Ela combina a matriz oficial de HCP com análises operacionais específicas da dependência física de KubeVirt.

**Legenda**

- 🟢 Disponibilidade esperada nas condições consideradas.
- 🟡 Possibilidade de degradação ou dependência da configuração.
- 🔴 Indisponibilidade esperada do componente diretamente afetado.

| Evento | Management API | Hosted API | Workers KubeVirt | Aplicações |
|---|---|---|---|---|
| Perda de um master entre três | 🟢 | 🟢 | 🟢 | 🟢 |
| Perda de quorum do Management Cluster | 🔴 | 🟡 | 🟡 | 🟡 |
| Falha isolada do HyperShift Operator | 🟢 | 🟡 | 🟢 | 🟢 |
| Falha isolada do CPO de um cluster | 🟢 | 🟡 | 🟢 | 🟡 |
| Falha física de um servidor de virtualização | 🟢 | 🟡 | 🟡 | 🟡 |
| Falha de uma VM worker | 🟢 | 🟢 | 🟡 | 🟡 |
| Falha do Konnectivity | 🟢 | 🟢 | 🟡 | 🟡 |
| Indisponibilidade do Ignition | 🟢 | 🟢 | 🟡 | 🟡 |
| Perda do etcd de um Hosted Cluster | 🟢 | 🔴 | 🟡 | 🟡 |
| Perda de um rack | 🟡 | 🟡 | 🟡 | 🟡 |
| Perda do storage compartilhado | 🟡 | 🟡 | 🟡 | 🟡 |
| Perda de todos os hosts de virtualização | 🟡 | 🟡 | 🔴 | 🔴 |
| Perda física completa do site local | 🔴 | 🔴 | 🔴 | 🔴 |

As classificações pressupõem que os componentes não diretamente afetados estejam saudáveis. Topologias compactas, compartilhamento de storage e concentração de componentes podem modificar significativamente esses resultados.

---

# 24. Procedimento inicial de troubleshooting de falhas generalizadas

Imagine que você esteja de plantão e receba o seguinte chamado:

> Diversas aplicações de diferentes Hosted Clusters estão indisponíveis ao mesmo tempo.

A primeira necessidade é determinar a extensão da falha.

## 24.1. Etapa 1 — Verificar a infraestrutura administrativa

```bash
oc --context=mgmt-01 get nodes -o wide
```

```bash
oc --context=mgmt-01 get clusteroperators
```

```bash
oc --context=mgmt-01 get hostedclusters -A
```

```bash
oc --context=mgmt-01 get hostedcontrolplanes -A
```

Verifique se a própria API administrativa está respondendo.

Se ela estiver indisponível, prossiga com a avaliação independente dos Hosted Clusters e dos mecanismos externos de monitoramento disponíveis.

---

## 24.2. Etapa 2 — Identificar falhas físicas compartilhadas

```bash
oc --context=mgmt-01 get nodes
```

```bash
oc --context=mgmt-01 get pods -A -o wide \
  | grep virt-launcher
```

```bash
oc --context=mgmt-01 get vmi -A -o wide
```

Procure correlações entre as VMs afetadas e os servidores físicos.

Perguntas importantes:

- As VMs afetadas estavam no mesmo servidor?
- Os servidores pertencem ao mesmo rack?
- Compartilham a mesma infraestrutura de rede?
- Utilizam o mesmo backend de armazenamento?
- Existe alguma manutenção em andamento?

---

## 24.3. Etapa 3 — Verificar os componentes de virtualização

```bash
oc --context=mgmt-01 get pods -A -o wide \
  | grep -E 'virt-controller|virt-handler|virt-operator'
```

```bash
oc --context=mgmt-01 get vm -A
```

```bash
oc --context=mgmt-01 get vmi -A
```

Procure identificar diferenças entre:

- Configuração da VM.
- Existência da instância.
- Estado do pod de execução.
- Disponibilidade do host físico.

---

## 24.4. Etapa 4 — Verificar cada Hosted Cluster

```bash
oc --context=hcp-prod-01 get nodes -o wide
```

```bash
oc --context=hcp-prod-02 get nodes -o wide
```

```bash
oc --context=hcp-hml-01 get nodes -o wide
```

```bash
oc --context=hcp-dev-01 get nodes -o wide
```

A finalidade é determinar quais clusters continuam acessíveis e qual capacidade computacional permanece disponível.

Uma tabela de incidentes pode ser organizada da seguinte maneira:

| Cluster | API | Workers esperados | Workers Ready | Situação |
|---|---|---:|---:|---|
| Produção 01 | OK | 6 | 5 | Degradado |
| Produção 02 | OK | 6 | 5 | Degradado |
| Homologação | OK | 3 | 2 | Degradado |
| Desenvolvimento | OK | 3 | 3 | Normal |

Esse padrão pode indicar uma falha física compartilhada entre três Hosted Clusters.

---

## 24.5. Etapa 5 — Verificar impacto nas aplicações

Nos Hosted Clusters acessíveis:

```bash
oc --context=hcp-prod-01 get pods -A -o wide
```

```bash
oc --context=hcp-prod-01 get deployments -A
```

```bash
oc --context=hcp-prod-01 get statefulsets -A
```

```bash
oc --context=hcp-prod-01 get pvc -A
```

Correlacione os resultados com:

- Monitoramento externo das aplicações.
- Disponibilidade dos endpoints.
- Distribuição das réplicas.
- Estado dos volumes persistentes.
- Eventos recentes.

O estado `Ready` dos workers é apenas uma das informações necessárias para determinar a disponibilidade real de um serviço.

---

# 25. Árvore de decisão para incidentes multicluster

```mermaid
flowchart TD

    START["Incidente em um ou vários Hosted Clusters"]

    START --> MGMT{"Management API disponível?"}

    MGMT -->|Não| EXT["Verificar APIs dos Hosted Clusters independentemente"]

    EXT --> GUEST{"Hosted APIs disponíveis?"}

    GUEST -->|Sim| ADMIN["Investigar control plane administrativo"]

    GUEST -->|Não| SHARED["Investigar infraestrutura física e dependências compartilhadas"]

    MGMT -->|Sim| NODES{"Nodes físicos saudáveis?"}

    NODES -->|Não| HOST["Investigar hosts, BMC, rede e remediação"]

    NODES -->|Sim| HCP{"Hosted Control Planes disponíveis?"}

    HCP -->|Não| CP["Investigar pods, etcd, storage e endpoints"]

    HCP -->|Sim| VM{"VMs workers operacionais?"}

    VM -->|Não| VIRT["Investigar KubeVirt, scheduling e armazenamento"]

    VM -->|Sim| READY{"Workers Ready?"}

    READY -->|Não| NETWORK["Investigar sistema operacional e conectividade"]

    READY -->|Sim| APPS{"Aplicações disponíveis?"}

    APPS -->|Não| DATA["Investigar Ingress, serviços, storage e workloads"]

    APPS -->|Sim| OBS["Avaliar degradação e capacidade de recuperação"]

    style START fill:#e3f2fd,stroke:#1565c0,color:#111
    style SHARED fill:#ffebee,stroke:#c62828,color:#111
    style HOST fill:#ffebee,stroke:#c62828,color:#111
    style OBS fill:#e8f5e9,stroke:#2e7d32,color:#111
```

---

# 26. Backup e recuperação após desastre

Embora esse assunto seja aprofundado na Fase 7, precisamos compreender desde agora o que deve ser protegido.

## 26.1. Backup do Management Cluster

O Management Cluster possui seu próprio estado administrativo.

Uma perda de quorum ou uma corrupção grave do estado pode exigir procedimentos específicos de recuperação do etcd.

A documentação do OpenShift 4.22 apresenta mecanismos de:

- Recuperação de quorum.
- Restauração para um estado anterior.
- Recuperação de membros degradados.

A restauração de um snapshot anterior é considerada uma operação destrutiva e desestabilizadora, indicada como último recurso conforme o cenário.

Não devemos executar uma restauração de etcd apenas porque um endpoint da API deixou de responder.

O diagnóstico precisa distinguir uma falha de rede, de balanceamento, de API Server e de quorum.

📖 [About restoring to an earlier cluster state — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-dr_restoring_cluster_state_about)

---

## 26.2. Backup dos Hosted Clusters sobre OpenShift Virtualization

A documentação específica de HCP sobre OpenShift Virtualization apresenta informações muito importantes.

O backup de um Hosted Cluster pode ser realizado enquanto ele permanece em execução.

O conteúdo documentado inclui:

- Componentes do Hosted Control Plane.
- etcd do Hosted Cluster.
- Dados de workloads armazenados em PVCs provisionados pelo KubeVirt CSI, nas condições de infraestrutura local descritas.

Existe uma particularidade especialmente relevante:

**O backup documentado do Hosted Cluster não inclui as VMs KubeVirt utilizadas como compute nodes.**

A documentação estabelece que essas VMs são automaticamente recriadas após a conclusão do processo de restore.

```mermaid
flowchart TB

    subgraph SOURCE["Hosted Cluster de origem"]

        HCP["Hosted Control Plane"]

        ETCD["etcd do Hosted Cluster"]

        PVC["PVCs elegíveis dos workloads"]

        VM["VMs Workers"]

    end

    BACKUP["Backup do Hosted Cluster"]

    HCP --> BACKUP
    ETCD --> BACKUP
    PVC --> BACKUP

    VM -.->|"VMs não incluídas"| EXCLUDED["Infraestrutura recriável"]

    BACKUP --> RESTORE["Processo de restore"]

    RESTORE --> RCP["Control Plane restaurado"]

    RESTORE --> RDATA["Dados restaurados"]

    RESTORE --> RVM["VMs workers recriadas"]

    style BACKUP fill:#e3f2fd,stroke:#1565c0,color:#111
    style RVM fill:#e8f5e9,stroke:#2e7d32,color:#111
```

Essa característica altera significativamente o planejamento de recuperação em comparação com uma estratégia tradicional baseada exclusivamente em backup integral de máquinas virtuais.

O processo de recuperação precisa proteger corretamente o estado do cluster e os dados persistentes das aplicações, além de garantir que a infraestrutura necessária à recriação dos workers esteja disponível.

📖 [Backing up a hosted cluster on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-backup_hosted_cluster_virt)

---

## 26.3. O backup do Management Cluster é suficiente para proteger todos os Hosted Clusters?

Não devemos assumir essa equivalência.

A arquitetura possui diferentes conjuntos de dados e procedimentos de proteção.

| Elemento | Necessidade de proteção |
|---|---|
| Estado do Management Cluster | Recuperação administrativa do cluster principal |
| Configurações de HostedCluster | Reconstrução e gerenciamento dos clusters |
| Configurações de NodePool | Recriação da capacidade de computação |
| etcd de cada Hosted Cluster | Estado individual de cada cluster |
| PVCs das aplicações | Dados persistentes |
| Configurações de rede | Recuperação da conectividade |
| Configurações de storage | Recuperação do acesso aos volumes |
| Credenciais e certificados | Recuperação segura dos serviços |
| Infraestrutura de backup | Disponibilidade dos dados após um desastre |

As referências de backup do Hosted Cluster distinguem explicitamente o estado do control plane, os dados persistentes elegíveis e as VMs recriáveis.

Esse é o ponto de partida para a construção de uma estratégia de disaster recovery completa.

---

# 27. Exercícios de validação para um futuro laboratório

Para adquirir autonomia operacional, será importante validar empiricamente os comportamentos estudados.

Os exercícios abaixo representam um plano de testes para um ambiente isolado, com procedimentos de recuperação previamente preparados.

| Teste | Objetivo |
|---|---|
| Indisponibilidade de um master | Verificar manutenção de quorum |
| Manutenção de um worker físico | Observar Live Migration |
| Falha inesperada de um servidor | Medir recuperação das VMs |
| Falha isolada do HyperShift Operator | Observar impacto na reconciliação |
| Indisponibilidade de um Hosted Control Plane | Avaliar continuidade das aplicações |
| Interrupção controlada da conectividade Konnectivity | Identificar impacto administrativo |
| Indisponibilidade do Ignition | Avaliar novos provisionamentos |
| Falha de um domínio físico | Avaliar distribuição e redundância |
| Recuperação de Hosted Cluster | Validar restauração do estado |
| Recuperação de aplicação com PVC | Validar consistência dos dados |

Para cada teste, deveremos medir:

- Tempo de detecção.
- Tempo de indisponibilidade.
- Tempo de remediação.
- Tempo de recuperação dos workers.
- Tempo de recuperação das aplicações.
- Perda de capacidade.
- Impacto em outros Hosted Clusters.
- Necessidade de intervenção manual.
- Integridade dos dados após a recuperação.

Testes de perda de quorum, fencing, storage e energia exigem planejamento específico e devem ser realizados em um ambiente de laboratório preparado para recuperação.

---

# 28. Conclusões arquiteturais

A arquitetura de Hosted Control Planes sobre OpenShift Virtualization introduz uma separação entre os mecanismos de gerenciamento dos clusters e a execução das cargas de trabalho.

Essa separação fornece resiliência diante de determinadas falhas administrativas.

Ao mesmo tempo, a hospedagem dos workers como VMs no próprio Management Cluster cria dependências físicas compartilhadas que precisam ser planejadas cuidadosamente.

Os principais princípios para o desenho de uma plataforma de produção são:

1. **A indisponibilidade da API do Management Cluster não implica automaticamente a indisponibilidade dos Hosted Clusters.**

2. **A continuidade das aplicações existentes não garante a capacidade de expansão ou recuperação de workloads.**

3. **As VMs KubeVirt dependem fisicamente dos servidores que as executam.**

4. **A recuperação automática de VMs após falha de host exige mecanismos de monitoramento, remediação e capacidade disponível.**

5. **Live Migration e recuperação após falha física possuem procedimentos e requisitos diferentes.**

6. **A utilização de armazenamento hiperconvergente influencia diretamente a escolha do mecanismo de fencing.**

7. **A distribuição das réplicas de aplicações deve ser correlacionada com a distribuição das VMs, dos servidores e dos domínios físicos de falha.**

8. **O armazenamento pode representar uma dependência compartilhada entre control planes, workers e aplicações.**

9. **O planejamento de capacidade deve contemplar a infraestrutura que permanecerá disponível após uma falha.**

10. **A recuperação de Hosted Clusters exige uma estratégia de proteção específica para seu estado e seus dados persistentes.**

O objetivo final é construir uma plataforma na qual a perda de um componente individual seja tratada como uma degradação controlada e na qual os impactos de falhas maiores sejam conhecidos, mensuráveis e recuperáveis.

---

# 29. Referências oficiais consultadas

## Red Hat OpenShift Container Platform 4.22

| Assunto | Documentação oficial |
|---|---|
| Impacto da falha de componentes do Management Cluster | [Impact of the failed management cluster component](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/troubleshoot-hcp_mgmt_component_loss_impact_2) |
| Alta disponibilidade e recuperação de Hosted Control Planes | [High availability and disaster recovery for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-high_availability_for_hosted_control_planes_about) |
| Recuperação de quorum do etcd | [Restoring etcd quorum for high availability clusters](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-dr_restoring_etcd_quorum_ha) |
| Recuperação de etcd degradado | [Recovering a degraded etcd Operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/troubleshoot-cpmso_ts_mhc_etcd_degraded) |
| Restauração do estado do cluster | [About restoring to an earlier cluster state](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-dr_restoring_cluster_state_about) |
| HyperShift Operator e Control Plane Operator | [Versioning for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2) |
| Pré-requisitos de HCP sobre KubeVirt | [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs) |
| Live Migration dos workers | [Live migration for compute nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_live_migration) |
| Distribuição das VMs dos NodePools | [Spreading node pool VMs by using topologySpreadConstraint](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_topology_spread_constraint) |
| Armazenamento dos Hosted Clusters | [Storage for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2) |
| Conectividade entre control plane e data plane | [Troubleshooting connectivity from the control plane to the data plane](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-hcp_ts_connect_data_plane) |
| Backup de Hosted Clusters KubeVirt | [Backing up a hosted cluster on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-backup_hosted_cluster_virt) |

## Red Hat OpenShift Virtualization 4.22

| Assunto | Documentação oficial |
|---|---|
| Recuperação automática e proteção de VMs | [Node health monitoring for protection of virtual machines](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_recommended_node_practices) |
| Self Node Remediation e Fence Agents Remediation | [Node remediation strategies for OpenShift Virtualization](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_node_remediation_strategies) |
| Componentes da infraestrutura de virtualização | [OpenShift Virtualization Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_virt_operator) |
| Ciclo de vida das instâncias virtuais | [Virtual machine instances](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_vmis) |
