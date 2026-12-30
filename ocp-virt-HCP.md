# Fase 1 — Arquitetura e fundamentos de Hosted Control Planes

## Aula 1 — Arquitetura completa de HCP sobre OpenShift Virtualization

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

## Aula 2 — Arquitetura interna do HyperShift Operator e Control Plane Operator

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

## Aula 3 — Ciclo de vida de um worker no OpenShift Virtualization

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

## Aula 4 — Comunicação entre o Hosted Control Plane e os workers KubeVirt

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

## Aula 5 — Domínios de falha e impactos da indisponibilidade do Management Cluster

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


---

# Fase 2 — Bare Metal e instalação do Management Cluster

## Aula 1 — Requisitos de hardware e dimensionamento da infraestrutura para OpenShift Virtualization e Hosted Control Planes

**Versões de referência**

- Red Hat OpenShift Container Platform 4.22.
- Red Hat OpenShift Virtualization 4.22.
- Multicluster Engine for Kubernetes 2.17.

---

# 1. Introdução

Na Fase 1, estudamos a arquitetura de Hosted Control Planes, o funcionamento dos componentes de gerenciamento, o provisionamento dos workers KubeVirt e os diferentes domínios de falha.

Agora iniciaremos o planejamento da infraestrutura física que sustentará toda essa arquitetura.

Essa é uma das etapas mais importantes do projeto, porque determinadas decisões tomadas durante o dimensionamento e a instalação do Management Cluster terão consequências durante todo o ciclo de vida da plataforma.

Entre elas:

- Capacidade de expansão dos Hosted Clusters.
- Quantidade de máquinas virtuais suportadas.
- Desempenho dos control planes.
- Capacidade de realizar Live Migration.
- Tempo de recuperação após falhas físicas.
- Desempenho do armazenamento.
- Disponibilidade das aplicações.
- Possibilidade de realizar manutenções sem interrupção.
- Capacidade de absorver novas gerações de hardware.

Ao contrário de um ambiente tradicional instalado sobre VMware, agora também seremos responsáveis pelo planejamento da infraestrutura que fornece os recursos de virtualização.

O Management Cluster precisará sustentar simultaneamente:

1. Seus próprios componentes OpenShift.
2. A infraestrutura de virtualização.
3. Os componentes de gerenciamento multicluster.
4. Os control planes dos Hosted Clusters.
5. As máquinas virtuais workers.
6. Os serviços compartilhados de infraestrutura.
7. A capacidade de contingência para manutenção e recuperação de falhas.

> **Importante:** nesta aula, diferenciaremos requisitos documentados pela Red Hat, estimativas derivadas das fórmulas oficiais e recomendações de engenharia para o dimensionamento inicial. Os exemplos de hardware não representam configurações oficialmente prescritas pela Red Hat.

---

# 2. Arquitetura física que vamos dimensionar

Utilizaremos como referência uma infraestrutura dedicada à hospedagem de múltiplos clusters OpenShift.

```mermaid
flowchart TB

    subgraph PHYSICAL["Infraestrutura física"]

        subgraph MASTERS["Control Plane do Management Cluster"]
            M1["Master 01"]
            M2["Master 02"]
            M3["Master 03"]
        end

        subgraph INFRA["Infraestrutura compartilhada"]
            I1["Infra 01"]
            I2["Infra 02"]
            I3["Infra 03"]
        end

        subgraph COMPUTE["Servidores de virtualização"]
            W1["Virt Worker 01"]
            W2["Virt Worker 02"]
            W3["Virt Worker 03"]
            W4["Virt Worker 04"]
            W5["Virt Worker 05"]
            W6["Virt Worker 06"]
        end

    end

    MASTERS --> MGMT["OpenShift Management Cluster"]

    INFRA --> SERVICES["Ingress, Monitoring, Operators e HCP"]

    COMPUTE --> VIRT["OpenShift Virtualization"]

    VIRT --> A["Workers virtuais HCP A"]
    VIRT --> B["Workers virtuais HCP B"]
    VIRT --> C["Workers virtuais HCP C"]
    VIRT --> D["Workers virtuais HCP D"]

    STORAGE["Storage compartilhado"] --> INFRA
    STORAGE --> COMPUTE

    NETWORK["Infraestrutura de rede redundante"] --> PHYSICAL

    style MASTERS fill:#e3f2fd,stroke:#1565c0,color:#111
    style INFRA fill:#fff3e0,stroke:#ef6c00,color:#111
    style COMPUTE fill:#e8f5e9,stroke:#2e7d32,color:#111
```

Essa arquitetura possui:

- 3 servidores de control plane.
- 3 servidores de infraestrutura.
- 6 servidores de virtualização.
- Armazenamento compartilhado.
- Infraestrutura de rede redundante.

Total de 12 servidores físicos permanentes.

Essa divisão é uma proposta de referência para produção. É possível adotar uma infraestrutura menor, compartilhando determinadas funções entre os servidores.

Estudaremos as vantagens e desvantagens de cada alternativa.

---

# 3. Requisitos mínimos do OpenShift Container Platform

Antes de dimensionar a virtualização e os Hosted Clusters, precisamos estabelecer a capacidade básica requerida pelo OpenShift.

## 3.1. Referência mínima de recursos por máquina

A documentação geral de instalação do OpenShift Container Platform 4.22 apresenta os seguintes requisitos mínimos na seção de instalação em infraestrutura provisionada pelo usuário.

| Componente | CPU | Memória RAM | Armazenamento | IOPS |
|---|---:|---:|---:|---:|
| Bootstrap | 4 vCPUs | 16 GB | 100 GB | 300 |
| Control Plane | 4 vCPUs | 16 GB | 100 GB | 300 |
| Compute | 2 vCPUs | 8 GB | 100 GB | 300 |

Esses valores servem como referência básica dos recursos exigidos pelo OpenShift.

A página específica de pré-requisitos do IPI bare metal também identifica requisitos próprios de hardware, firmware, rede e instalação. Os valores da tabela acima foram recuperados da documentação geral de recursos mínimos de UPI 4.22, portanto não devem ser utilizados isoladamente para homologar uma configuração IPI bare metal.

Para uma infraestrutura de produção com virtualização e múltiplos Hosted Clusters, devemos acrescentar os recursos de todas as demais camadas.

📖 [Minimum resource requirements for cluster installation — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_minimum_resource_requirements_install_on_any_platform_upi)

📖 [Verify bare metal IPI prerequisites — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-verify_bare_metal_ipi_prerequisites_intro_verify_bare_metal_ipi_prerequisites)

---

## 3.2. Requisitos específicos de alta disponibilidade do OpenShift Virtualization

A documentação do OpenShift 4.22 estabelece algumas condições que precisam ser consideradas durante a instalação.

| Requisito | Condição |
|---|---|
| Control plane altamente disponível | Três control plane nodes no momento da instalação |
| `controlPlaneTopology` | `HighlyAvailable` |
| Live Migration | Múltiplos worker nodes |
| `infrastructureTopology` para Live Migration | `HighlyAvailable` |
| Quantidade recomendada para Live Migration | Pelo menos três workers |
| Armazenamento para Live Migration | Compartilhado, com acesso RWX conforme requisitos documentados |

A Red Hat também diferencia a alta disponibilidade dos componentes centrais do OpenShift Virtualization da alta disponibilidade das aplicações executadas sobre a plataforma.

Essa distinção é relevante porque configurar corretamente a topologia de HA do cluster representa apenas parte da estratégia de disponibilidade.

Também precisaremos planejar:

- Distribuição das VMs.
- Remediação de falhas.
- Capacidade de contingência.
- Distribuição dos control planes hospedados.
- Redundância do armazenamento.

📖 [High availability requirements for OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_ha_prepare_to_install_on_bare_metal)

📖 [Live migration requirements for OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_lm_verify_bare_metal_ipi_prerequisites)

---

# 4. Requisitos adicionais para Hosted Control Planes sobre OpenShift Virtualization

A instalação do Management Cluster também deve contemplar os pré-requisitos específicos da plataforma KubeVirt utilizada pelo HyperShift.

A documentação do OpenShift 4.22 identifica os seguintes requisitos:

| Componente | Requisito documentado |
|---|---|
| Management Cluster | OpenShift Container Platform 4.14 ou posterior |
| OpenShift Virtualization | 4.14 ou posterior |
| Infraestrutura | Bare metal on-premises |
| CNI | OVN-Kubernetes |
| Wildcard DNS routes | Habilitadas |
| StorageClass padrão | Configurada |
| Permissões administrativas | Necessárias |
| MetalLB | Necessário no fluxo documentado de implantação KubeVirt |
| Single Node OpenShift como Management Cluster | Não suportado |

Para nossa arquitetura, adotaremos:

| Produto | Versão planejada |
|---|---|
| Management Cluster | OCP 4.22 |
| OpenShift Virtualization | 4.22 |
| MCE | 2.17 |
| Hosted Clusters iniciais | OCP 4.22 |
| Plataforma de workers | KubeVirt |

A versão mínima mencionada nos pré-requisitos gerais não elimina a necessidade de validar as combinações específicas da matriz de suporte.

📖 [Prerequisites to deploy hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)

📖 [Support matrix for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-hcp_support_matrix)

📖 [Deploying hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)

---

# 5. Separação dos perfis de servidores físicos

Uma das primeiras decisões arquiteturais será definir quais funções cada servidor físico desempenhará.

Podemos trabalhar com três grandes grupos.

| Perfil | Responsabilidade |
|---|---|
| Control Plane | Administração do Management Cluster |
| Infraestrutura | Serviços compartilhados e control planes hospedados |
| Virtualização | Execução das máquinas virtuais workers |

Em ambientes hiperconvergentes, podemos acrescentar uma quarta responsabilidade relacionada ao armazenamento distribuído.

---

## 5.1. Servidores de control plane

Executam os principais componentes administrativos do Management Cluster, incluindo:

- Kubernetes API Server.
- etcd.
- Scheduler.
- Controller Manager.
- Componentes de controle do próprio OpenShift.

Esses servidores são responsáveis pelo gerenciamento da infraestrutura.

Em uma implantação dedicada, a intenção é preservar recursos suficientes para o funcionamento estável da API e do etcd administrativo.

### Características desejáveis

- Processadores com desempenho consistente.
- Memória suficiente para crescimento do número de objetos.
- Armazenamento de baixa latência.
- Redundância de alimentação.
- Redundância de interfaces de rede.
- Interface BMC.
- Distribuição entre domínios físicos de falha.

---

## 5.2. Servidores de infraestrutura

Podemos planejar servidores destinados, por exemplo, à execução de:

- Ingress Controllers.
- Monitoramento.
- Serviços de infraestrutura.
- HyperShift Operator.
- Componentes de gerenciamento multicluster.
- Componentes dos Hosted Control Planes.

A distribuição efetiva dependerá das políticas de scheduling, dos mecanismos de configuração suportados por cada componente e da arquitetura escolhida.

A simples atribuição de uma role `infra` a um servidor não garante que todos esses componentes serão automaticamente posicionados nele.

### Vantagens de uma camada dedicada

- Maior previsibilidade de capacidade.
- Separação entre virtualização e serviços administrativos.
- Menor competição entre VMs e componentes de control plane.
- Maior facilidade de planejamento de manutenções.
- Possibilidade de expansão independente.

### Desvantagens

- Maior quantidade de servidores físicos.
- Maior custo inicial.
- Potencial subutilização em ambientes pequenos.
- Necessidade de configurar e validar o posicionamento dos componentes.
- Um domínio adicional de capacidade que precisa ser protegido.

---

## 5.3. Servidores de virtualização

Esses servidores executarão os componentes locais do OpenShift Virtualization e as VMs dos workers.

```mermaid
flowchart TB

    subgraph BM["Servidor físico de virtualização"]

        CPU["Processadores físicos"]

        MEM["Memória RAM"]

        NIC["Interfaces de rede"]

        DISK["Armazenamento local"]

        subgraph RHCOS["Red Hat Enterprise Linux CoreOS"]

            KUBELET["Kubelet do Management Cluster"]

            VH["virt-handler"]

            subgraph VMA["virt-launcher A"]
                QA["QEMU / libvirt"]
                WA["Worker virtual A"]
            end

            subgraph VMB["virt-launcher B"]
                QB["QEMU / libvirt"]
                WB["Worker virtual B"]
            end

            subgraph VMC["virt-launcher C"]
                QC["QEMU / libvirt"]
                WC["Worker virtual C"]
            end

        end

        CPU --> RHCOS
        MEM --> RHCOS
        NIC --> RHCOS
        DISK --> RHCOS

    end
```

Nesses servidores, os principais fatores de dimensionamento serão:

- CPU física.
- Quantidade de threads.
- Memória RAM.
- Compatibilidade entre modelos de CPU.
- Capacidade de acesso ao armazenamento.
- Capacidade de rede.
- Quantidade e tamanho das VMs.
- Recursos adicionais de virtualização.
- Capacidade remanescente após falhas.

---

# 6. Dimensionamento dos servidores de control plane

O control plane do Management Cluster apresenta uma característica importante: sua demanda depende da quantidade e do tipo de objetos que precisa administrar.

Em nosso ambiente, teremos objetos adicionais relacionados a:

- HostedClusters.
- HostedControlPlanes.
- NodePools.
- VirtualMachines.
- VirtualMachineInstances.
- Pods `virt-launcher`.
- Services.
- Routes.
- PVCs.
- Secrets.
- ConfigMaps.
- Componentes dos Hosted Control Planes.
- Recursos de gerenciamento multicluster.

O número de servidores físicos, isoladamente, não demonstra toda a carga administrativa.

## 6.1. Referência de dimensionamento da Red Hat

A documentação de sizing do control plane apresenta recomendações baseadas em testes de densidade de objetos.

| Compute nodes | Namespaces do teste de densidade | CPU por control plane | Memória por control plane |
|---:|---:|---:|---:|
| 24 | 500 | 4 cores | 16 GB |
| 120 | 1.000 | 8 cores | 32 GB |
| 252 | 4.000 | 16 cores | 64 GB |
| 252 com OVN-Kubernetes | 4.000 | 24 cores | 128 GB |
| 501 | 4.000 | 16 cores | 96 GB |

A última configuração não foi testada com OVN-Kubernetes na referência apresentada.

Esses resultados foram obtidos em uma infraestrutura AWS e com um perfil específico de teste de densidade.

Portanto, não podemos interpretar a tabela como uma relação direta entre quantidade de VMs KubeVirt e capacidade necessária de um Management Cluster HyperShift.

Ela demonstra como o crescimento da infraestrutura e da quantidade de objetos influencia o control plane.

📖 [Control plane node sizing — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-master_node_sizing_2)

---

## 6.2. Por que os Hosted Clusters alteram o dimensionamento?

Considere os dois ambientes:

| Recurso | Ambiente A | Ambiente B |
|---|---:|---:|
| Masters físicos | 3 | 3 |
| Workers físicos | 6 | 6 |
| Hosted Clusters | 0 | 20 |
| VMs workers | 0 | 120 |
| HostedControlPlanes | 0 | 20 |
| NodePools | 0 | 40 |

Embora possuam a mesma quantidade de servidores físicos, os ambientes possuem quantidades diferentes de recursos administrativos.

Além disso, os componentes dos Hosted Control Planes geram workloads adicionais dentro do Management Cluster.

Precisamos distinguir:

- O consumo de recursos dos próprios masters do Management Cluster.
- O consumo dos pods dos control planes hospedados.
- O consumo administrativo adicional causado pelo gerenciamento de todos esses objetos.

Um Hosted Cluster com seis workers virtuais não deve ser contabilizado como seis novos nodes físicos diretamente registrados na API do Management Cluster.

Ele adiciona objetos de virtualização e gerenciamento à API administrativa, enquanto seus nodes Kubernetes pertencem à API do Hosted Cluster correspondente.

---

## 6.3. Proposta inicial de hardware para produção

Para um ambiente com múltiplos Hosted Clusters e expectativa de crescimento, eu adotaria a seguinte configuração como ponto de partida para avaliação:

| Recurso | Configuração proposta por master |
|---|---|
| Quantidade | 3 servidores |
| CPU | 16 cores físicos |
| RAM | 64 a 128 GiB |
| Disco do sistema | SSD ou NVMe com redundância |
| Capacidade de disco | 480 GB ou superior |
| Rede | Interfaces redundantes |
| BMC | Dedicado e acessível |
| Alimentação | Fontes redundantes |

Essa é uma recomendação preliminar de engenharia para o cenário estudado.

A definição final dependerá da densidade de objetos, do número de Hosted Clusters, da taxa de operações na API e das medições realizadas durante a homologação.

---

## 6.4. Dimensionamento considerando a perda de um master

A documentação alerta que, em clusters grandes e densos, o consumo de CPU e memória dos control plane nodes restantes aumenta quando um dos masters é interrompido.

Considere três masters com utilização distribuída uniformemente.

| Master | Consumo hipotético |
|---|---:|
| Master 01 | 8 cores |
| Master 02 | 8 cores |
| Master 03 | 8 cores |
| Total | 24 cores |

Se essa demanda pudesse ser redistribuída uniformemente após uma falha:

| Master | Consumo estimado |
|---|---:|
| Master 01 | Indisponível |
| Master 02 | 12 cores |
| Master 03 | 12 cores |

Nesse exemplo simplificado, o consumo dos servidores restantes aumentaria 50%.

O comportamento real depende de quais componentes estavam sendo executados, da carga de trabalho e dos mecanismos de recuperação.

Esse é o motivo pelo qual não devemos dimensionar os masters considerando somente a operação normal com três servidores disponíveis.

---

# 7. Requisitos e dimensionamento de CPU para virtualização

## 7.1. CPU física, core, thread e vCPU

Essa distinção será importante durante a aquisição dos servidores.

Considere um servidor com:

- 2 sockets.
- 32 cores físicos por processador.
- 2 threads por core.

A documentação de recursos mínimos do OpenShift utiliza a seguinte relação para a contabilização de CPUs lógicas quando SMT está habilitado:

\[
CPU_{lógica} =
Sockets \times CoresPorSocket \times ThreadsPorCore
\]

Aplicando os valores:

\[
2 \times 32 \times 2 = 128
\]

O servidor possui:

| Recurso | Quantidade |
|---|---:|
| Sockets | 2 |
| Cores físicos por socket | 32 |
| Cores físicos totais | 64 |
| Threads por core | 2 |
| CPUs lógicas | 128 |

É importante evitar tratar duas threads de um mesmo core como garantia de desempenho equivalente a dois cores físicos independentes.

Para planejamento conservador de desempenho, podemos utilizar os cores físicos como referência inicial e validar os benefícios do SMT com testes representativos.

---

## 7.2. Compatibilidade de CPU entre servidores

Esse é um requisito especialmente importante quando pensamos em Live Migration.

A documentação do OpenShift Virtualization 4.22 estabelece que, por padrão, uma VMI utiliza a configuração de CPU `host-model`.

Essa configuração seleciona um modelo próximo ao processador físico do servidor e pode disponibilizar recursos adicionais daquela CPU.

Em um ambiente homogêneo, essa abordagem é adequada.

Entretanto, considere:

| Servidor | Processador |
|---|---|
| BM-01 | Geração A |
| BM-02 | Geração A |
| BM-03 | Geração B |
| BM-04 | Geração C |

Uma VM inicializada em um servidor mais recente poderá apresentar requisitos de CPU incompatíveis com servidores antigos.

Isso reduz o conjunto de destinos possíveis para migração.

```mermaid
flowchart LR

    VM["VM iniciada com recursos da CPU mais recente"]

    H1["Host com CPU antiga"]

    H2["Host com CPU compatível"]

    H3["Host com CPU compatível"]

    VM -.->|"Possível incompatibilidade"| H1

    VM -->|"Destino elegível"| H2

    VM -->|"Destino elegível"| H3

    style H1 fill:#ffcdd2,stroke:#c62828,color:#111
    style H2 fill:#c8e6c9,stroke:#2e7d32,color:#111
    style H3 fill:#c8e6c9,stroke:#2e7d32,color:#111
```

## 7.3. Named CPU Models

A documentação permite utilizar modelos nomeados de CPU para estabelecer um conjunto comum de recursos entre servidores heterogêneos.

Cada servidor precisa disponibilizar os recursos necessários ao modelo utilizado.

O OpenShift Virtualization identifica essa compatibilidade por meio de labels como:

```text
cpu-model.node.kubevirt.io/
```

É possível inspecionar as informações disponíveis em um node:

```bash
oc get node bm-worker-01 -o yaml
```

Ou filtrar as labels relacionadas aos modelos:

```bash
oc get node bm-worker-01 -o yaml \
  | grep 'cpu-model.node.kubevirt.io'
```

Em termos de planejamento, essa funcionalidade possui finalidade semelhante à necessidade que você já conhece de manter compatibilidade de CPU entre hosts VMware para operações de mobilidade.

Os mecanismos específicos são diferentes dos utilizados pelo EVC do VMware.

### Recomendação para aquisição

Para o primeiro conjunto de servidores de virtualização, eu priorizaria:

- Mesmo fabricante de CPU.
- Mesma geração de processadores.
- Configurações de firmware consistentes.
- Mesma quantidade de sockets.
- Configurações de memória equivalentes.
- Homogeneidade das funcionalidades necessárias às VMs.

Isso simplifica o planejamento de Live Migration e reduz as restrições de scheduling durante uma contingência.

📖 [Host-model CPU for homogeneous clusters — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_about_host_model)

📖 [Named CPU models for heterogeneous clusters — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_about_named_cpu_models)

---

# 8. Overhead de CPU do OpenShift Virtualization

A documentação específica do OpenShift Virtualization 4.22 apresenta estimativas de recursos adicionais que devem ser consideradas no dimensionamento.

Esse é um dos documentos mais importantes para a construção do sizing da plataforma.

## 8.1. Overhead de CPU da infraestrutura

A Red Hat estima a necessidade de aproximadamente quatro cores adicionais distribuídos entre os nodes que hospedam componentes de infraestrutura.

```text
Overhead total de infraestrutura ≈ 4 cores
```

Esse consumo adicional está associado ao impacto da virtualização em serviços compartilhados, como:

- Logging.
- Routing.
- Monitoring.

Os quatro cores são uma estimativa distribuída entre os servidores de infraestrutura.

## 8.2. Overhead por worker de virtualização

Para cada worker que hospeda máquinas virtuais, a documentação estabelece uma estimativa adicional de:

```text
2 cores por worker físico
```

Esses recursos são utilizados pelos workloads administrativos do OpenShift Virtualization.

Considerando seis servidores físicos:

\[
6 \times 2 = 12\ cores
\]

Somando a estimativa de infraestrutura:

\[
12 + 4 = 16\ cores
\]

| Componente | CPU adicional estimada |
|---|---:|
| Infraestrutura compartilhada | 4 cores |
| Seis workers de virtualização | 12 cores |
| **Total** | **16 cores** |

Esse valor deve ser contabilizado adicionalmente aos recursos do OpenShift e aos workloads das VMs, evitando contagem duplicada quando forem utilizadas medições reais de consumo e requests.

## 8.3. CPU dedicada para máquinas virtuais

A documentação informa que, quando são solicitadas CPUs dedicadas, o impacto de CPU é de 1:1.

Para VMs sem CPU dedicada, a Red Hat não estabelece uma regra universal sobre quantas CPUs físicas cada VM deve exigir.

Consequentemente, não existe uma taxa universal de overcommit adequada para todas as aplicações.

📖 [Physical resource overhead requirements — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cluster_resource_requirements)

---

# 9. CPU overcommit

Considere um cluster de virtualização com:

- Seis servidores físicos.
- 64 cores físicos por servidor.
- 384 cores físicos totais.

O ambiente hospeda:

- 60 VMs.
- 8 vCPUs por VM.

A capacidade virtual configurada será:

\[
60 \times 8 = 480\ vCPUs
\]

A relação entre vCPUs configuradas e cores físicos será:

\[
\frac{480}{384} = 1{,}25
\]

Temos uma relação nominal de:

```text
1,25 vCPU para cada core físico
```

Essa relação ainda desconsidera:

- Recursos utilizados pelo próprio OpenShift.
- Overhead de virtualização.
- Componentes de infraestrutura.
- Capacidade reservada para falhas.
- Diferenças entre requests, limites e consumo efetivo.
- Configurações de CPU dedicada.

## 9.1. Comparação de diferentes relações

| vCPUs configuradas | Cores físicos | Relação nominal |
|---:|---:|---:|
| 192 | 384 | 0,5:1 |
| 384 | 384 | 1:1 |
| 480 | 384 | 1,25:1 |
| 768 | 384 | 2:1 |
| 1.152 | 384 | 3:1 |
| 1.536 | 384 | 4:1 |

Essa tabela representa uma relação matemática entre recursos configurados.

Ela não representa uma matriz de suporte nem uma recomendação de overcommit da Red Hat.

## 9.2. Minha abordagem para o dimensionamento inicial

Para a primeira implantação de uma infraestrutura corporativa, eu trabalharia inicialmente com uma política conservadora de CPU, utilizando 1:1 entre vCPU configurada e core físico disponível como referência de planejamento de desempenho.

Posteriormente, avaliaria alterações com base em:

- Utilização efetiva de CPU.
- Perfil das aplicações.
- Picos simultâneos.
- Desempenho durante manutenção.
- Desempenho durante falhas.
- Necessidade de CPU dedicada.
- Comportamento real dos workloads dentro das VMs.

Uma infraestrutura que hospeda clusters de desenvolvimento pode admitir uma política diferente daquela utilizada para workloads de produção sensíveis à latência.

---

# 10. Dimensionamento de memória RAM

O dimensionamento de memória possui uma particularidade importante.

Uma VM configurada com 32 GiB de RAM gera consumo adicional relacionado à sua execução no OpenShift Virtualization.

A documentação da versão 4.22 fornece uma fórmula específica para estimar esse impacto.

## 10.1. Overhead de memória por VM

A estimativa documentada é:

\[
Overhead_{VM} \approx
0{,}002 \times M +
218 +
8 \times V +
16 \times G +
A
\]

Onde:

| Variável | Significado |
|---|---|
| \(M\) | Memória solicitada pela VM em MiB |
| \(V\) | Número de vCPUs |
| \(G\) | Número de dispositivos gráficos virtuais |
| \(A\) | Overheads adicionais em MiB |

Os componentes da fórmula representam:

| Componente | Overhead estimado |
|---|---:|
| Proporcional à memória solicitada | 0,2% |
| Processos do virt-launcher | 218 MiB |
| Por vCPU | 8 MiB |
| Por dispositivo gráfico virtual | 16 MiB |

Existem também recursos adicionais que podem aumentar o consumo.

| Configuração adicional | Memória adicional |
|---|---:|
| Dispositivo SR-IOV | 1 GiB por dispositivo |
| GPU | 1 GiB por dispositivo |
| Secure Encrypted Virtualization — SEV | 256 MiB |
| Trusted Platform Module — TPM | 53 MiB |

Os valores são estimativas obtidas segundo a metodologia de testes da Red Hat e podem variar conforme o ambiente.

📖 [Physical resource overhead requirements — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cluster_resource_requirements)

---

## 10.2. Exemplo 1 — Worker com 8 vCPUs e 32 GiB de RAM

Considere:

```text
Memória solicitada: 32 GiB
vCPUs: 8
Dispositivos gráficos virtuais: 1
GPU: Não
SR-IOV: Não
SEV: Não
TPM: Não
```

Primeiramente, convertemos a memória:

\[
32 \times 1024 = 32768\ MiB
\]

Aplicando a fórmula:

\[
0{,}002 \times 32768 = 65{,}536
\]

\[
8 \times 8 = 64
\]

\[
16 \times 1 = 16
\]

Somando os componentes:

\[
65{,}536 + 218 + 64 + 16 = 363{,}536\ MiB
\]

O overhead estimado será de aproximadamente:

```text
363,54 MiB
```

Consumo total estimado:

\[
32768 + 363{,}536 = 33131{,}536\ MiB
\]

Equivalente a:

```text
32,355 GiB por VM
```

| Recurso | Memória |
|---|---:|
| Memória configurada na VM | 32 GiB |
| Overhead estimado | 0,355 GiB |
| **Total estimado** | **32,355 GiB** |

---

## 10.3. Exemplo 2 — Worker com 16 vCPUs e 128 GiB de RAM

Considerando um dispositivo gráfico virtual e nenhum recurso adicional:

\[
128 \times 1024 = 131072\ MiB
\]

\[
0{,}002 \times 131072 + 218 + 128 + 16
\]

\[
=624{,}144\ MiB
\]

Consumo total estimado:

```text
128,610 GiB
```

## 10.4. Tabela comparativa de memória por VM

Considerando um dispositivo gráfico virtual por VM e sem dispositivos adicionais:

| Perfil | vCPUs | RAM configurada | Overhead estimado | Total estimado |
|---|---:|---:|---:|---:|
| Pequeno | 2 | 8 GiB | 266,38 MiB | 8,260 GiB |
| Geral | 4 | 16 GiB | 298,77 MiB | 16,292 GiB |
| Produção | 8 | 32 GiB | 363,54 MiB | 32,355 GiB |
| Avançado | 16 | 64 GiB | 493,07 MiB | 64,482 GiB |
| Alta memória | 16 | 128 GiB | 624,14 MiB | 128,610 GiB |
| Grande porte | 32 | 256 GiB | 1.014,29 MiB | 256,991 GiB |

Embora o overhead individual possa parecer pequeno, seu impacto aumenta conforme cresce a quantidade de máquinas virtuais.

---

# 11. Overhead de memória da infraestrutura de virtualização

Além do consumo individual das VMs, a documentação apresenta estimativas adicionais para o cluster.

| Componente | Overhead estimado |
|---|---:|
| Cada node de infraestrutura | 150 MiB |
| Cada worker de virtualização | 360 MiB |
| Recursos compartilhados da virtualização | 2.179 MiB distribuídos entre os nodes de infraestrutura |

Para nosso ambiente:

- 3 nodes de infraestrutura.
- 6 workers de virtualização.

### Infraestrutura

\[
3 \times 150 = 450\ MiB
\]

### Workers

\[
6 \times 360 = 2160\ MiB
\]

### Recursos compartilhados

\[
2179\ MiB
\]

### Total

\[
450 + 2160 + 2179 = 4789\ MiB
\]

Ou aproximadamente:

```text
4,68 GiB
```

| Componente | Overhead |
|---|---:|
| Infra nodes | 450 MiB |
| Workers físicos | 2.160 MiB |
| Recursos compartilhados | 2.179 MiB |
| **Total adicional da virtualização** | **4.789 MiB** |

Esse valor representa o overhead adicional da infraestrutura de OpenShift Virtualization conforme a fórmula documentada.

Ainda precisamos contabilizar o próprio OpenShift, o monitoramento, os Hosted Control Planes e as VMs individualmente.

---

# 12. Dimensionamento dos Hosted Control Planes

Esta é uma das principais diferenças em relação ao dimensionamento de uma infraestrutura de virtualização convencional.

No VMware tradicional, cada cluster OpenShift utiliza máquinas virtuais dedicadas aos masters.

Em nossa arquitetura, seus componentes são executados como pods no Management Cluster.

Isso reduz a necessidade de máquinas virtuais dedicadas ao control plane, mas continua existindo consumo de CPU, memória, armazenamento e rede.

## 12.1. Componentes que precisam ser contabilizados

Entre os componentes associados aos Hosted Control Planes estão:

| Componente | Recursos relevantes |
|---|---|
| Kubernetes API Server | CPU, memória e rede |
| etcd | Memória, CPU, latência de disco e rede |
| Scheduler | CPU e memória |
| Controller Manager | CPU e memória |
| Control Plane Operator | CPU e memória |
| Cluster Version Operator | CPU, memória e acesso a imagens |
| Cluster Network Operator | CPU e memória |
| Cluster Ingress Operator | CPU e memória |
| Konnectivity Server | CPU, memória e rede |
| Ignition Server | CPU, memória e rede |
| Cluster API e provider | CPU e memória |
| Componentes adicionais | Dependentes das funcionalidades habilitadas |

## 12.2. Quanto consome cada Hosted Control Plane?

As referências 4.22 utilizadas nesta aula não estabeleceram uma tabela universal de CPU e memória por Hosted Cluster KubeVirt.

Não seria adequado afirmar que todo Hosted Control Plane exige uma quantidade fixa de cores e memória.

O consumo depende de fatores como:

- Quantidade de workers.
- Quantidade de objetos Kubernetes.
- Número de namespaces.
- Quantidade de Operators.
- Taxa de operações na API.
- Volume de eventos.
- Tamanho do etcd.
- Configuração de alta disponibilidade.
- Funcionalidades habilitadas.
- Operações de atualização e provisionamento.

Portanto, precisamos estabelecer um orçamento preliminar e posteriormente validá-lo por meio de medições.

---

## 12.3. Modelo de orçamento para os Hosted Control Planes

Para fins de simulação de capacidade, utilizaremos os seguintes valores hipotéticos.

| Perfil | Reserva de CPU por Hosted Control Plane | Reserva de RAM |
|---|---:|---:|
| Desenvolvimento | 4 cores | 16 GiB |
| Homologação | 6 cores | 24 GiB |
| Produção | 8 cores | 32 GiB |
| Produção de maior densidade | 16 cores | 64 GiB |

> **Esses valores são premissas de engenharia para demonstrar o cálculo. Não são requisitos mínimos, valores padrão de requests ou recomendações oficiais da Red Hat.**

Considere nosso ambiente inicial:

| Hosted Cluster | Perfil | CPU reservada | RAM reservada |
|---|---|---:|---:|
| `hcp-prod-01` | Produção | 8 | 32 GiB |
| `hcp-prod-02` | Produção | 8 | 32 GiB |
| `hcp-hml-01` | Homologação | 6 | 24 GiB |
| `hcp-dev-01` | Desenvolvimento | 4 | 16 GiB |
| **Total** | | **26 cores** | **104 GiB** |

Esse orçamento será utilizado para demonstrar a capacidade necessária na camada de infraestrutura.

Ele deverá incluir todos os componentes efetivamente executados pelos control planes considerados, conforme sua distribuição real.

---

## 12.4. Como medir o consumo real

Após a implantação de um Hosted Cluster de referência, podemos identificar seus recursos:

```bash
oc --context=mgmt-01 get hostedclusters -A
```

```bash
oc --context=mgmt-01 get hostedcontrolplanes -A
```

Depois de identificar o namespace de um control plane:

```bash
oc --context=mgmt-01 adm top pods \
  -n <namespace-do-control-plane> \
  --containers
```

Esse comando permite observar o consumo atual dos containers, desde que a infraestrutura de métricas esteja disponível.

Para inspecionar os recursos solicitados:

```bash
oc --context=mgmt-01 get pods \
  -n <namespace-do-control-plane> \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{range .spec.containers[*]}{"  "}{.name}{" CPU="}{.resources.requests.cpu}{" RAM="}{.resources.requests.memory}{"\n"}{end}{end}'
```

O objetivo é identificar os requests estabelecidos em cada componente.

A soma simples dos containers não substitui uma análise completa dos recursos utilizados pelo scheduler, especialmente quando existem init containers e outros overheads.

### Métricas que devemos acompanhar

| Medida | Finalidade |
|---|---|
| CPU média | Consumo habitual |
| CPU p95 e p99 | Comportamento em períodos de maior demanda |
| Memória utilizada | Demanda operacional |
| Requests | Capacidade solicitada ao scheduler |
| Limites | Restrições configuradas |
| Quantidade de objetos | Crescimento administrativo |
| Consumo do etcd | Evolução do estado do cluster |
| Latência da API | Desempenho administrativo |

Também será necessário medir o comportamento durante:

- Criação de um Hosted Cluster.
- Atualizações.
- Expansão de NodePools.
- Reinicialização de componentes.
- Falha de um node de infraestrutura.
- Retorno após uma manutenção.

---

# 13. Dimensionamento de armazenamento

A arquitetura possui diferentes consumidores de armazenamento.

Misturar todos em um único cálculo de capacidade pode esconder requisitos importantes de desempenho e disponibilidade.

## 13.1. Categorias de armazenamento

```mermaid
flowchart TB

    STORAGE["Infraestrutura de armazenamento"]

    STORAGE --> LOCAL["Discos locais dos servidores"]

    STORAGE --> HCP["Volumes dos Hosted Control Planes"]

    STORAGE --> VM["Discos das VMs workers"]

    STORAGE --> APP["PVCs das aplicações"]

    STORAGE --> SHARED["Serviços compartilhados"]

    LOCAL --> OS["RHCOS"]

    LOCAL --> METCD["etcd do Management Cluster"]

    HCP --> HETCD["etcd dos Hosted Clusters"]

    VM --> ROOT["Discos raiz das VMs"]

    APP --> DATA["Dados persistentes"]

    SHARED --> MON["Monitoramento e demais serviços"]
```

Os discos locais dos servidores podem pertencer a uma infraestrutura diferente daquela utilizada para os volumes persistentes compartilhados.

Cada categoria precisa ser dimensionada individualmente.

---

## 13.2. Armazenamento dos masters do Management Cluster

O etcd é particularmente sensível ao desempenho do armazenamento.

A documentação de requisitos do OpenShift estabelece como referência uma duração de `fsync` no percentil 99 de até 10 ms para os nodes de control plane.

A documentação de desempenho do etcd também identifica como fatores relevantes:

- Latência de disco.
- Latência de rede.
- Jitter.
- Tempo de consenso.
- Tamanho do banco de dados.
- Taxa de transações da API Kubernetes.

Portanto, um disco que forneça capacidade suficiente em gigabytes pode ainda apresentar desempenho inadequado para o funcionamento do etcd.

### Recomendação de engenharia

Para os servidores de control plane, eu priorizaria:

- SSDs ou NVMe de classe corporativa.
- Redundância de disco apropriada.
- Baixa latência de escrita.
- Desempenho consistente em operações síncronas.
- Monitoramento de latência.
- Capacidade de expansão e substituição.

O valor de IOPS mínimo de instalação não deve ser utilizado como objetivo exclusivo de desempenho.

📖 [Factors that affect etcd performance — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-understand_etcd_performance)

---

## 13.3. Armazenamento local dos servidores de virtualização

A documentação de OpenShift Virtualization estima um impacto adicional de aproximadamente:

```text
10 GiB por node do cluster
```

Esse valor corresponde ao overhead agregado de instalação da virtualização.

Para um Management Cluster com 12 servidores:

\[
12 \times 10 = 120\ GiB
\]

Essa capacidade está distribuída pelos discos dos servidores.

Além desse valor, deverão ser considerados:

- Sistema operacional.
- Imagens de containers.
- Armazenamento efêmero.
- Logs locais.
- Atualizações.
- Espaço temporário.
- Demais componentes executados localmente.

A documentação também indica que o overhead de armazenamento por VM depende dos recursos de armazenamento solicitados pela própria máquina virtual.

📖 [Physical resource overhead requirements — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cluster_resource_requirements)

---

## 13.4. Armazenamento dos discos das VMs workers

Considere 18 workers virtuais com discos raiz de 120 GiB.

\[
18 \times 120 = 2160\ GiB
\]

Equivalente a aproximadamente:

```text
2,11 TiB
```

Essa capacidade representa somente os discos provisionados para as máquinas virtuais workers.

Ainda não contempla:

- PVCs das aplicações.
- Volumes de etcd dos Hosted Clusters.
- Snapshots.
- Backups.
- Réplicas internas do storage.
- Capacidade de crescimento.
- Reservas operacionais.

### Requisito de mobilidade

Para o fluxo documentado de Live Migration dos workers KubeVirt, devemos considerar armazenamento compartilhado com acesso RWX para o volume raiz e para as StorageClasses mapeadas ao KubeVirt CSI.

Esse requisito deve ser avaliado durante a seleção da solução de armazenamento.

📖 [Live migration for compute nodes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_live_migration)

---

## 13.5. Armazenamento do etcd dos Hosted Clusters

Cada Hosted Cluster necessita de persistência para seu próprio estado.

Como exercício de dimensionamento, considere quatro Hosted Clusters, cada um com três volumes de etcd de 20 GiB.

\[
4 \times 3 \times 20 = 240\ GiB
\]

Essa é uma configuração hipotética utilizada para demonstrar a fórmula.

O número de réplicas e o tamanho dos volumes devem ser definidos segundo a configuração de disponibilidade e os requisitos efetivos do ambiente.

O fator mais importante é que esses volumes também exigem desempenho compatível com as operações de consenso e persistência do etcd.

Se diversos Hosted Clusters utilizarem o mesmo backend de armazenamento, será necessário verificar o comportamento durante picos simultâneos de escrita.

---

## 13.6. Armazenamento das aplicações

Considere a seguinte demanda de dados persistentes:

| Hosted Cluster | Capacidade lógica de PVCs |
|---|---:|
| Produção 01 | 10 TiB |
| Produção 02 | 8 TiB |
| Homologação | 3 TiB |
| Desenvolvimento | 2 TiB |
| **Total** | **23 TiB** |

Agora podemos consolidar o exemplo.

| Consumidor | Capacidade lógica |
|---|---:|
| Discos das VMs | 2,11 TiB |
| Volumes do etcd hospedado | 0,23 TiB |
| PVCs das aplicações | 23 TiB |
| Serviços compartilhados — exemplo | 2 TiB |
| **Total aproximado** | **27,34 TiB** |

Se acrescentarmos 30% de previsão de crescimento:

\[
27{,}34375 \times 1{,}30 = 35{,}55\ TiB
\]

Portanto, precisaríamos planejar aproximadamente 35,55 TiB de capacidade lógica utilizável nesse exemplo.

## 13.7. Capacidade lógica versus capacidade bruta

Em uma solução hipotética de armazenamento com três cópias completas dos dados:

\[
35{,}55 \times 3 \approx 106{,}65\ TiB
\]

Esse valor ainda não contempla overhead interno do storage, metadados, espaço de reconstrução, snapshots, backups ou reservas de funcionamento.

O cálculo final depende da tecnologia adotada, da política de replicação e das funcionalidades de eficiência de dados.

> **Cuidado:** não utilize o exemplo de multiplicação por três como regra universal para dimensionar ODF, SAN, NAS ou qualquer outro backend. Cada solução possui mecanismos próprios de proteção e capacidade utilizável.

📖 [Storage for hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2)

---

# 14. Armazenamento externo versus hiperconvergente

Essa decisão terá grande influência sobre o hardware que será adquirido.

## 14.1. Arquitetura com armazenamento externo

```mermaid
flowchart TB

    subgraph COMPUTE["Servidores de virtualização"]

        BM1["BM-01"]

        BM2["BM-02"]

        BM3["BM-03"]

        BM4["BM-04"]

    end

    subgraph STORAGE["Infraestrutura de armazenamento externa"]

        CTRL1["Controladora A"]

        CTRL2["Controladora B"]

        DATA["Volumes persistentes"]

        CTRL1 --> DATA
        CTRL2 --> DATA

    end

    BM1 --> STORAGE
    BM2 --> STORAGE
    BM3 --> STORAGE
    BM4 --> STORAGE
```

### Consequências para o dimensionamento

- A capacidade computacional pode ser expandida independentemente do backend de armazenamento.
- Os servidores de virtualização precisam de conectividade suficiente com o storage.
- A disponibilidade depende também da infraestrutura externa.
- A compatibilidade do CSI e dos modos de acesso torna-se fundamental.

---

## 14.2. Arquitetura hiperconvergente

```mermaid
flowchart TB

    subgraph BM1["Servidor físico 01"]

        CPU1["CPU e RAM"]

        VM1["VMs"]

        D1["Discos de dados"]

    end

    subgraph BM2["Servidor físico 02"]

        CPU2["CPU e RAM"]

        VM2["VMs"]

        D2["Discos de dados"]

    end

    subgraph BM3["Servidor físico 03"]

        CPU3["CPU e RAM"]

        VM3["VMs"]

        D3["Discos de dados"]

    end

    D1 <--> D2
    D2 <--> D3
    D3 <--> D1
```

Nesse modelo, os servidores compartilham as responsabilidades de computação e armazenamento.

Será necessário contabilizar adicionalmente:

- CPU utilizada pela solução de armazenamento.
- Memória utilizada pelos componentes de storage.
- Discos de dados.
- Tráfego de replicação.
- Capacidade de reconstrução.
- Redundância dos domínios de armazenamento.
- Impacto combinado de falhas físicas.

### Um requisito importante para hardware

Como vimos na aula anterior, a documentação do OpenShift Virtualization 4.22 estabelece que ambientes com armazenamento hiperconvergente devem utilizar Fence Agents Remediation.

O FAR exige conectividade com a interface BMC a partir da rede de pods Kubernetes.

Portanto, a escolha da arquitetura de armazenamento já interfere no planejamento das interfaces de gerenciamento dos servidores físicos.

📖 [Node remediation strategies for OpenShift Virtualization — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_node_remediation_strategies)

---

# 15. Dimensionamento das interfaces de rede

A infraestrutura de virtualização introduz vários consumidores de largura de banda que precisam compartilhar ou utilizar interfaces físicas dedicadas.

Entre eles:

- Tráfego administrativo do Management Cluster.
- Tráfego de pods.
- Comunicação entre VMs workers.
- Comunicação com os Hosted Control Planes.
- Acesso ao armazenamento.
- Live Migration.
- Provisionamento de servidores.
- Comunicação com BMCs.
- Acesso às aplicações.
- Backup e recuperação.

## 15.1. Modelo de interfaces físicas

Uma alternativa de projeto para servidores de produção seria:

| Interface | Velocidade proposta | Finalidade |
|---|---:|---|
| BMC | Conforme hardware | Gerenciamento físico e fencing |
| NIC 1 | 25 GbE | Rede principal |
| NIC 2 | 25 GbE | Redundância da rede principal |
| NIC 3 | 25 GbE | Storage e/ou migração |
| NIC 4 | 25 GbE | Redundância de storage e/ou migração |

Esse desenho representa uma proposta inicial de engenharia para ambientes corporativos.

As referências 4.22 utilizadas não estabelecem que quatro interfaces de 25 GbE sejam obrigatórias para HCP sobre KubeVirt.

A velocidade necessária dependerá da densidade das VMs, do perfil de rede, do backend de armazenamento e das janelas de manutenção.

```mermaid
flowchart TB

    subgraph HOST["Servidor físico"]

        BMC["BMC"]

        N1["NIC 01<br/>25 GbE"]

        N2["NIC 02<br/>25 GbE"]

        N3["NIC 03<br/>25 GbE"]

        N4["NIC 04<br/>25 GbE"]

    end

    BMC --> OOB["Rede de gerenciamento"]

    N1 --> SW1["Switch A"]

    N2 --> SW2["Switch B"]

    N3 --> SW3["Switch Storage A"]

    N4 --> SW4["Switch Storage B"]

    SW1 --> PROD["Rede de produção"]

    SW2 --> PROD

    SW3 --> STG["Rede de armazenamento e mobilidade"]

    SW4 --> STG
```

---

## 15.2. Impacto da Live Migration na largura de banda

Considere uma VM com 64 GiB de memória.

Para uma estimativa teórica simplificada da transferência dessa quantidade de dados, podemos utilizar:

\[
Tempo =
\frac{VolumeEmBits}{LarguraDeBanda}
\]

### Tempo teórico de transferência de 64 GiB

| Velocidade disponível | Tempo mínimo teórico aproximado |
|---|---:|
| 1 Gb/s | 550 segundos |
| 10 Gb/s | 55 segundos |
| 25 Gb/s | 22 segundos |
| 40 Gb/s | 14 segundos |
| 100 Gb/s | 5,5 segundos |

Essa tabela representa apenas a transferência matemática do volume de memória indicado.

Ela não prevê o tempo real de uma Live Migration, pois desconsidera:

- Alterações de memória durante a transferência.
- Overhead dos protocolos.
- Concorrência com outros fluxos de rede.
- Limitações da política de migração.
- Desempenho dos servidores de origem e destino.
- Paralelismo de múltiplas migrações.

Agora imagine um servidor com oito VMs de 64 GiB:

\[
8 \times 64 = 512\ GiB
\]

Uma manutenção física poderá exigir a movimentação de um volume significativo de memória.

Por isso, o planejamento de rede deve considerar o tráfego durante manutenção e contingência, além do consumo habitual das aplicações.

---

# 16. BMC, firmware e requisitos físicos para IPI bare metal

Uma infraestrutura OpenShift IPI bare metal depende da capacidade de gerenciamento dos servidores físicos durante a instalação.

A documentação 4.22 apresenta requisitos específicos relacionados a:

- Hardware dos nodes.
- Interfaces de gerenciamento.
- Compatibilidade de firmware.
- Redfish Virtual Media.
- Configuração de rede.
- Provisioning network.
- Baremetal network.
- NC-SI, quando utilizado.

## 16.1. Interface BMC

O Baseboard Management Controller é uma interface administrativa do servidor físico que permite realizar operações de gerenciamento independentemente do sistema operacional principal.

Entre os exemplos de implementações conhecidas estão:

- Dell iDRAC.
- HPE iLO.
- Lenovo XClarity Controller.

Esses nomes são exemplos de famílias de interfaces de gerenciamento. A compatibilidade dos modelos e versões de firmware deverá ser validada individualmente antes da aquisição.

```mermaid
flowchart LR

    INSTALLER["Infraestrutura de instalação"]

    NETWORK["Rede de gerenciamento"]

    BMC["BMC do servidor"]

    SERVER["Servidor Bare Metal"]

    MEDIA["Virtual Media"]

    INSTALLER --> NETWORK

    NETWORK --> BMC

    BMC --> SERVER

    BMC --> MEDIA
```

## 16.2. Compatibilidade de firmware

A documentação alerta que a instalação IPI depende da compatibilidade do hardware e do firmware com Redfish Virtual Media quando esse mecanismo é utilizado.

Uma incompatibilidade pode impedir a conclusão da instalação.

Isso significa que o levantamento de hardware precisa incluir:

| Informação | Exemplo de inventário |
|---|---|
| Fabricante | Fabricante do servidor |
| Modelo | Modelo comercial completo |
| Processadores | Modelo e geração |
| BIOS/UEFI | Versão instalada |
| BMC | Modelo |
| Firmware do BMC | Versão |
| NIC | Fabricante e modelo |
| Firmware da NIC | Versão |
| Controladora de discos | Modelo e firmware |
| Virtual Media | Capacidade e compatibilidade |
| Endereço BMC | IP de gerenciamento |
| Endereços MAC | Identificação das interfaces |

A documentação também estabelece que, para utilização de NC-SI, tanto os BMCs quanto as NICs precisam fornecer suporte a essa funcionalidade.

### Pontos que ainda exigem validação específica

As referências utilizadas nesta aula não recuperaram a lista completa de:

- Extensões obrigatórias de virtualização por arquitetura de processador.
- Configurações específicas de BIOS/UEFI.
- Versões mínimas de firmware por modelo de servidor.
- Requisitos numéricos completos do provisioner para o IPI 4.22.
- Matriz detalhada de compatibilidade de cada BMC.

Esses requisitos deverão ser aprofundados antes da instalação física. Não devemos emitir uma especificação definitiva de aquisição sem essa validação.

📖 [Verify bare metal IPI prerequisites — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-verify_bare_metal_ipi_prerequisites_intro_verify_bare_metal_ipi_prerequisites)

📖 [Bare-metal cluster installation requirements for OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_prepare_to_install_on_bare_metal)

---

# 17. Dimensionamento completo de um ambiente com quatro Hosted Clusters

Agora vamos aplicar os conceitos anteriores em um projeto de referência.

## 17.1. Levantamento da demanda

Consideraremos os quatro clusters utilizados na aula anterior.

| Hosted Cluster | Workers | vCPU por worker | RAM por worker | Disco por worker |
|---|---:|---:|---:|---:|
| `hcp-prod-01` | 6 | 8 | 32 GiB | 120 GiB |
| `hcp-prod-02` | 6 | 8 | 32 GiB | 120 GiB |
| `hcp-hml-01` | 3 | 4 | 16 GiB | 120 GiB |
| `hcp-dev-01` | 3 | 4 | 16 GiB | 120 GiB |

## 17.2. Demanda total das VMs

| Hosted Cluster | vCPU total | RAM total | Disco total |
|---|---:|---:|---:|
| Produção 01 | 48 | 192 GiB | 720 GiB |
| Produção 02 | 48 | 192 GiB | 720 GiB |
| Homologação | 12 | 48 GiB | 360 GiB |
| Desenvolvimento | 12 | 48 GiB | 360 GiB |
| **Total** | **120** | **480 GiB** | **2.160 GiB** |

Essa tabela representa somente os recursos configurados dentro das máquinas virtuais.

---

## 17.3. Acrescentando o overhead das máquinas virtuais

Temos:

- 12 VMs com 8 vCPUs e 32 GiB.
- 6 VMs com 4 vCPUs e 16 GiB.

Considerando um dispositivo gráfico virtual em cada VM e nenhum dispositivo adicional:

| Perfil | Quantidade | Overhead unitário | Overhead total |
|---|---:|---:|---:|
| 8 vCPU / 32 GiB | 12 | 363,54 MiB | 4.362,43 MiB |
| 4 vCPU / 16 GiB | 6 | 298,77 MiB | 1.792,61 MiB |
| **Total** | **18** | | **6.155,04 MiB** |

Equivalente a aproximadamente:

```text
6,01 GiB de overhead das VMs
```

O consumo estimado passa a ser:

\[
480 + 6{,}01 = 486{,}01\ GiB
\]

---

## 17.4. Acrescentando os Hosted Control Planes

Utilizando o orçamento hipotético definido anteriormente:

| Camada | CPU | Memória |
|---|---:|---:|
| VMs workers | 120 vCPUs | 480 GiB |
| Overhead das VMs | Dependente da configuração | 6,01 GiB |
| Hosted Control Planes | 26 cores reservados | 104 GiB |
| Overhead da infraestrutura de virtualização | 16 cores | 4,68 GiB |
| **Subtotal de planejamento** | **162 unidades de CPU sob hipótese 1:1** | **594,69 GiB** |

Esse subtotal ainda não contempla completamente:

- Recursos básicos do Management Cluster.
- MCE e demais Operators.
- Monitoramento adicional.
- Logging.
- Ingress e serviços complementares.
- Soluções de armazenamento hiperconvergente.
- Reservas para manutenção.
- Crescimento futuro.
- Capacidade para recuperação após falhas.

Os componentes acima devem ser contabilizados conforme sua localização física, evitando somar novamente recursos já incluídos nos orçamentos de infraestrutura e virtualização.

---

# 18. Dimensionamento considerando crescimento e N+1

Agora vamos dimensionar especificamente o conjunto de servidores que executará as VMs.

Para esse exercício, adotaremos as seguintes premissas de engenharia:

| Premissa | Valor |
|---|---:|
| Servidores de virtualização | 6 |
| Tolerância planejada | Perda de 1 servidor |
| Crescimento previsto das VMs | 30% |
| Política conservadora de CPU | 1:1 em cores físicos para planejamento |
| Reserva adicional por host para sistema e componentes locais | 4 cores e 16 GiB |
| Overhead documentado de CPU do OpenShift Virtualization | 2 cores por host |
| Overhead documentado de memória do OpenShift Virtualization | 360 MiB por host |

As reservas de quatro cores e 16 GiB para o sistema são hipóteses adicionais do exercício e precisam ser ajustadas após medições.

---

## 18.1. CPU necessária

Demanda atual das VMs:

\[
120\ vCPUs
\]

Com crescimento de 30%:

\[
120 \times 1{,}30 = 156
\]

Após a perda de um servidor, restarão cinco hosts.

Distribuindo a capacidade:

\[
\frac{156}{5} = 31{,}2
\]

Somando os recursos administrativos por servidor:

\[
31{,}2 + 4 + 2 = 37{,}2
\]

Portanto, o requisito matemático médio seria de aproximadamente 38 cores físicos por host.

Esse cálculo ainda precisa considerar o encaixe das VMs individuais.

Como nossos perfis possuem quatro ou oito vCPUs, escolher um servidor com 40 cores físicos deixaria uma margem pequena para determinados cenários de distribuição.

Uma configuração com 48 cores físicos por servidor oferece maior flexibilidade para esse exercício.

---

## 18.2. Memória necessária

Demanda atual das VMs incluindo overhead:

\[
486{,}01\ GiB
\]

Com crescimento de 30%:

\[
486{,}01 \times 1{,}30 = 631{,}81\ GiB
\]

Distribuição entre cinco servidores:

\[
\frac{631{,}81}{5} = 126{,}36\ GiB
\]

Acrescentando a reserva administrativa de 16 GiB e o overhead de 360 MiB:

\[
126{,}36 + 16 + 0{,}352 = 142{,}71\ GiB
\]

Nesse exercício, aproximadamente 143 GiB por servidor atendem ao cálculo médio de capacidade.

Escolher servidores com 256 GiB oferece espaço adicional para crescimento, restrições de distribuição e evolução dos perfis de VMs.

---

## 18.3. Configuração proposta para os workers físicos

| Recurso | Configuração por servidor |
|---|---:|
| Quantidade de servidores | 6 |
| Cores físicos | 48 |
| Memória RAM | 256 GiB |
| Disco local para RHCOS | 2 SSDs de 480 GB, com redundância |
| Rede principal | 2 interfaces de 25 GbE |
| Rede adicional | 2 interfaces de 25 GbE |
| BMC | Dedicado |
| Fontes | Redundantes |

Essa é uma configuração inicial de referência para o exercício com storage externo.

A adoção de armazenamento hiperconvergente exigirá acrescentar os recursos necessários à solução de storage.

---

## 18.4. Validando a capacidade N+1

### Capacidade normal

| Recurso | Capacidade |
|---|---:|
| Cores físicos | 288 |
| Memória | 1.536 GiB |

### Capacidade após perda de um servidor

| Recurso | Capacidade |
|---|---:|
| Cores físicos | 240 |
| Memória | 1.280 GiB |

### Capacidade estimada utilizável pelas VMs após reservas locais

CPU:

\[
240 - (5 \times 6) = 210\ cores
\]

Memória:

\[
1280 - (5 \times 16{,}352) = 1198{,}24\ GiB
\]

### Comparação com a demanda planejada

| Recurso | Disponível após falha | Demanda com crescimento | Margem |
|---|---:|---:|---:|
| CPU | 210 cores | 156 | 54 cores |
| Memória | 1.198,24 GiB | 631,81 GiB | 566,43 GiB |

Nesse exemplo, a CPU é o recurso que se aproxima primeiro do limite de capacidade.

A disponibilidade de memória isoladamente não permitiria concluir que novos Hosted Clusters podem ser adicionados com segurança.

---

# 19. Como calcular a quantidade máxima de VMs por servidor

Podemos utilizar um cálculo inicial baseado no recurso mais restritivo.

Considere o servidor proposto:

```text
48 cores físicos
256 GiB de memória
```

Descontando as reservas do exercício:

```text
CPU disponível: 42 cores
RAM disponível: aproximadamente 239,65 GiB
```

## 19.1. VMs de produção

Cada VM possui:

```text
8 vCPUs
32,355 GiB incluindo overhead
```

### Limite calculado por CPU

\[
\left\lfloor \frac{42}{8} \right\rfloor = 5
\]

### Limite calculado por memória

\[
\left\lfloor \frac{239{,}65}{32{,}355} \right\rfloor = 7
\]

### Limite inicial

\[
VMsPorHost = \min(5,7)=5
\]

Nesse modelo, o servidor poderia acomodar cinco VMs desse perfil sob a política conservadora de CPU.

## 19.2. Comparação de perfis

| Perfil | Limite por CPU | Limite por memória | Limite inicial por host |
|---|---:|---:|---:|
| 4 vCPU / 16 GiB | 10 | 14 | 10 |
| 8 vCPU / 32 GiB | 5 | 7 | 5 |
| 16 vCPU / 64 GiB | 2 | 3 | 2 |
| 16 vCPU / 128 GiB | 2 | 1 | 1 |

Esses números representam limites aritméticos preliminares.

O posicionamento real poderá ser restringido por:

- Afinidade e antiafinidade.
- Compatibilidade de CPU.
- Disponibilidade de dispositivos.
- NUMA.
- Políticas de distribuição.
- Recursos solicitados pelos pods.
- Capacidade de armazenamento e rede.
- Necessidade de Live Migration.

## 19.3. Quantidade de VMs com tolerância N+1

Se utilizarmos exclusivamente o perfil de produção com cinco VMs por host:

```text
6 servidores × 5 VMs = 30 VMs
```

Para preservar a capacidade de perder um servidor:

```text
5 servidores × 5 VMs = 25 VMs
```

Portanto, o limite preliminar de planejamento seria de 25 VMs desse perfil.

O resultado não constitui o limite oficial do OpenShift Virtualization. É consequência das premissas de hardware e capacidade adotadas neste exercício.

---

# 20. N+1 versus perda de um rack completo

O planejamento de N+1 pode ser insuficiente quando o domínio de falha envolve mais de um servidor.

Considere os seis servidores distribuídos entre três racks.

| Rack | Servidores |
|---|---|
| Rack 01 | BM-01 e BM-02 |
| Rack 02 | BM-03 e BM-04 |
| Rack 03 | BM-05 e BM-06 |

```mermaid
flowchart TB

    subgraph R1["Rack 01"]
        H1["BM-01"]
        H2["BM-02"]
    end

    subgraph R2["Rack 02"]
        H3["BM-03"]
        H4["BM-04"]
    end

    subgraph R3["Rack 03"]
        H5["BM-05"]
        H6["BM-06"]
    end

    FAILURE["Falha elétrica do Rack 01"] --> R1

    style R1 fill:#ffcdd2,stroke:#c62828,color:#111
```

A perda de um rack representa a indisponibilidade de dois servidores.

Restariam quatro hosts.

### Capacidade de CPU após reservas

\[
4 \times (48-6)=168\ cores
\]

### Capacidade de memória após reservas

\[
4 \times (256-16{,}352)=958{,}59\ GiB
\]

Comparando com a demanda projetada:

| Recurso | Disponível após perda do rack | Demanda com crescimento |
|---|---:|---:|
| CPU | 168 cores | 156 |
| Memória | 958,59 GiB | 631,81 GiB |

O cálculo agregado indica 12 cores de margem.

Entretanto, ainda precisamos verificar se o conjunto de VMs pode ser distribuído individualmente entre os quatro servidores e se as demais dependências físicas sobreviverão à falha.

> **O projeto deve ser dimensionado pelo maior domínio de falha que a organização pretende suportar. Se a exigência for sobreviver à perda de um rack inteiro, validar somente N+1 será insuficiente.**

---

# 21. Dimensionamento da camada de infraestrutura e HCP

Agora precisamos dimensionar os servidores destinados aos componentes de infraestrutura.

Voltando ao nosso orçamento inicial:

| Consumidor | CPU | Memória |
|---|---:|---:|
| Quatro Hosted Control Planes | 26 cores | 104 GiB |
| Overhead compartilhado de virtualização | 4 cores | Aproximadamente 2,57 GiB |
| Demais serviços compartilhados — hipótese | 12 cores | 48 GiB |
| **Total estimado** | **42 cores** | **154,57 GiB** |

O overhead de memória de infraestrutura corresponde aos três nodes de 150 MiB mais os 2.179 MiB distribuídos.

Aplicando crescimento de 30% ao conjunto dos Hosted Control Planes e dos demais serviços compartilhados:

### CPU

\[
(26 + 12)\times1{,}30 + 4 = 53{,}4\ cores
\]

### Memória

\[
(104 + 48)\times1{,}30 + 2{,}57 = 200{,}17\ GiB
\]

Com três servidores e tolerância à perda de um:

\[
\frac{53{,}4}{2}=26{,}7\ cores
\]

\[
\frac{200{,}17}{2}=100{,}085\ GiB
\]

Uma configuração inicial a ser avaliada seria:

| Recurso | Configuração proposta por servidor |
|---|---|
| Quantidade | 3 |
| CPU | 32 cores físicos |
| RAM | 192 GiB |
| Armazenamento local | SSD ou NVMe redundante |
| Rede | Interfaces redundantes de alta velocidade |
| BMC | Dedicado |

Nesse exemplo, os dois servidores restantes após uma falha forneceriam 64 cores físicos e 384 GiB de memória bruta.

A margem de CPU antes das reservas locais seria de aproximadamente 10,6 cores no conjunto. Precisamos validar os recursos efetivamente alocáveis e o comportamento de distribuição dos pods antes de considerar o desenho aprovado.

---

# 22. Arquitetura de hardware consolidada

Com base nas premissas anteriores, chegamos à seguinte proposta preliminar.

## 22.1. Configuração de referência

| Recurso | Masters | Infra/HCP | Virtualização |
|---|---:|---:|---:|
| Quantidade | 3 | 3 | 6 |
| Cores físicos por servidor | 16 | 32 | 48 |
| RAM por servidor | 128 GiB | 192 GiB | 256 GiB |
| Discos locais | 2 × 480 GB | 2 × 480 GB | 2 × 480 GB |
| Rede principal | 2 × 25 GbE | 2 × 25 GbE | 2 × 25 GbE |
| Rede adicional | Conforme projeto | Conforme projeto | 2 × 25 GbE |
| BMC | Sim | Sim | Sim |
| Fontes redundantes | Sim | Sim | Sim |

## 22.2. Capacidade física total

| Perfil | Servidores | Cores físicos | Memória RAM |
|---|---:|---:|---:|
| Control Plane | 3 | 48 | 384 GiB |
| Infraestrutura | 3 | 96 | 576 GiB |
| Virtualização | 6 | 288 | 1.536 GiB |
| **Total** | **12** | **432** | **2.496 GiB** |

Equivalente a aproximadamente:

```text
432 cores físicos
2,44 TiB de memória RAM
```

### Armazenamento compartilhado do exercício

```text
Capacidade lógica estimada: 35,55 TiB
```

O exemplo assume utilização de armazenamento externo. A infraestrutura de armazenamento, a máquina de provisionamento, os equipamentos de rede e a infraestrutura de backup não estão incluídos na quantidade de 12 servidores.

### Distribuição arquitetural

```mermaid
flowchart TB

    subgraph R1["Rack 01"]

        M1["Master 01<br/>16 cores / 128 GiB"]

        I1["Infra 01<br/>32 cores / 192 GiB"]

        W1["Virt 01<br/>48 cores / 256 GiB"]

        W2["Virt 02<br/>48 cores / 256 GiB"]

    end

    subgraph R2["Rack 02"]

        M2["Master 02<br/>16 cores / 128 GiB"]

        I2["Infra 02<br/>32 cores / 192 GiB"]

        W3["Virt 03<br/>48 cores / 256 GiB"]

        W4["Virt 04<br/>48 cores / 256 GiB"]

    end

    subgraph R3["Rack 03"]

        M3["Master 03<br/>16 cores / 128 GiB"]

        I3["Infra 03<br/>32 cores / 192 GiB"]

        W5["Virt 05<br/>48 cores / 256 GiB"]

        W6["Virt 06<br/>48 cores / 256 GiB"]

    end

    STORAGE["Storage compartilhado<br/>35,55 TiB lógicos no exemplo"]

    NETWORK["Rede redundante"]

    R1 --> STORAGE
    R2 --> STORAGE
    R3 --> STORAGE

    R1 --> NETWORK
    R2 --> NETWORK
    R3 --> NETWORK

    style R1 fill:#e3f2fd,stroke:#1565c0,color:#111
    style R2 fill:#e8f5e9,stroke:#2e7d32,color:#111
    style R3 fill:#fff3e0,stroke:#ef6c00,color:#111
```

Essa arquitetura foi calculada para um cenário hipotético de quatro Hosted Clusters e 18 workers iniciais, considerando margem de crescimento.

Ela não deve ser interpretada como a quantidade mínima de servidores necessária para instalar a solução.

---

# 23. Alternativas de topologia física

Dependendo do orçamento e da quantidade de Hosted Clusters, poderemos trabalhar com outras arquiteturas.

## 23.1. Modelo A — Laboratório

| Perfil | Quantidade |
|---|---:|
| Masters | 3 |
| Workers compartilhados | 3 |
| **Total** | **6 servidores** |

Nesse ambiente, os workers físicos permitem compartilhar:

- Componentes de infraestrutura.
- Hosted Control Planes.
- OpenShift Virtualization.
- VMs workers.

```mermaid
flowchart TB

    CP["3 Masters"]

    subgraph WORKERS["3 Workers físicos compartilhados"]

        HCP["Hosted Control Planes"]

        INFRA["Serviços compartilhados"]

        VIRT["VMs KubeVirt"]

    end

    CP --> WORKERS
```

### Aplicabilidade

- Laboratórios.
- Provas de conceito.
- Desenvolvimento.
- Estudos de arquitetura.
- Validação de procedimentos.

A capacidade dos servidores precisa ser suficiente para todas as funções compartilhadas.

---

## 23.2. Modelo B — Produção com infraestrutura compartilhada

| Perfil | Quantidade |
|---|---:|
| Masters | 3 |
| Workers compartilhados | 6 |
| **Total** | **9 servidores** |

```mermaid
flowchart TB

    CP["3 Masters"]

    subgraph WORKERS["6 Workers físicos"]

        HCP["Hosted Control Planes"]

        INFRA["Ingress, Monitoring e Operators"]

        VIRT["OpenShift Virtualization"]

        VM["Workers virtuais"]

        VIRT --> VM

    end

    CP --> WORKERS
```

### Vantagens

- Menor quantidade inicial de servidores.
- Maior compartilhamento de capacidade.
- Flexibilidade na distribuição de workloads.
- Possibilidade de expansão horizontal.

### Cuidados

- Competição por CPU e memória.
- Distribuição dos control planes hospedados.
- Impacto combinado de manutenção e falhas.
- Necessidade de reservas adequadas.

O hardware precisará ser redimensionado para absorver também os recursos da camada de infraestrutura.

---

## 23.3. Modelo C — Produção com funções segregadas

| Perfil | Quantidade |
|---|---:|
| Masters | 3 |
| Infraestrutura/HCP | 3 |
| Virtualização | 6 |
| **Total** | **12 servidores** |

Esse foi o modelo utilizado no cálculo principal da aula.

### Vantagens

- Maior previsibilidade de capacidade.
- Separação dos recursos de infraestrutura.
- Organização dos domínios de manutenção.
- Expansão independente dos grupos.
- Melhor identificação dos consumidores de recursos.

### Cuidados

- Cada grupo precisa manter capacidade de recuperação própria.
- A distribuição dos pods deve ser configurada e validada.
- Recursos ociosos em um grupo podem não estar imediatamente disponíveis para outro.
- Maior custo inicial.

A escolha entre as topologias precisa considerar as metas de disponibilidade e o perfil real de utilização.

---

# 24. Como acompanhar o dimensionamento depois da instalação

O dimensionamento realizado antes da compra representa uma estimativa inicial.

Na operação, precisaremos validar três conceitos distintos:

- Capacidade física.
- Capacidade alocável.
- Consumo efetivo.

## 24.1. Consultando capacidade e recursos alocáveis

```bash
oc --context=mgmt-01 get nodes \
  -o custom-columns='NODE:.metadata.name,CPU:.status.capacity.cpu,CPU-ALLOCATABLE:.status.allocatable.cpu,RAM:.status.capacity.memory,RAM-ALLOCATABLE:.status.allocatable.memory'
```

O objetivo é comparar os recursos físicos identificados pelo cluster com os recursos alocáveis aos workloads.

Exemplo hipotético com SMT desabilitado:

```text
NODE           CPU   CPU-ALLOCATABLE   RAM           RAM-ALLOCATABLE
bm-worker-01   48    46500m            268435456Ki   258000000Ki
bm-worker-02   48    46500m            268435456Ki   258000000Ki
bm-worker-03   48    46500m            268435456Ki   258000000Ki
```

Os valores são ilustrativos.

## 24.2. Consultando utilização atual

```bash
oc --context=mgmt-01 adm top nodes
```

Exemplo:

```text
NAME           CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
bm-worker-01   18400m       39%    128432Mi       51%
bm-worker-02   20100m       43%    139450Mi       55%
bm-worker-03   17200m       36%    119330Mi       47%
```

Esse comando fornece uma perspectiva do consumo observado.

## 24.3. Analisando recursos já solicitados

```bash
oc --context=mgmt-01 describe node bm-worker-01
```

Procure a seção:

```text
Allocated resources:
```

O resultado apresenta informações relacionadas aos recursos solicitados e limites dos workloads posicionados naquele node.

Precisamos comparar essa informação com a utilização efetiva.

Considere:

| Métrica | Estado do servidor |
|---|---:|
| CPU utilizada | 40% |
| CPU solicitada | 95% |
| Memória utilizada | 50% |
| Memória solicitada | 90% |

Embora o consumo atual seja relativamente baixo, a capacidade de receber novos workloads poderá estar comprometida pelos recursos já solicitados.

Essa diferença é particularmente importante em ambientes que utilizam VMs de grande porte.

---

## 24.4. Identificando a distribuição das VMs

```bash
oc --context=mgmt-01 get vmi -A -o wide
```

```bash
oc --context=mgmt-01 get pods -A -o wide \
  | grep virt-launcher
```

Para examinar a distribuição de pods em um servidor específico:

```bash
oc --context=mgmt-01 get pods -A \
  --field-selector spec.nodeName=bm-worker-01 \
  -o wide
```

Essas consultas ajudam a correlacionar:

- Capacidade alocável.
- Quantidade de máquinas virtuais.
- Distribuição dos Hosted Clusters.
- Concentração de workloads.
- Impacto potencial de uma falha física.

---

# 25. Indicadores que deverão ser monitorados em produção

O acompanhamento de capacidade deverá considerar as diferentes camadas da arquitetura.

| Camada | Indicadores |
|---|---|
| Servidores físicos | CPU, memória, falhas de hardware e disponibilidade |
| Management Cluster | API, etcd, recursos alocáveis e quantidade de objetos |
| Infraestrutura | Consumo de Ingress, monitoramento e Operators |
| Virtualização | Quantidade de VMs, consumo dos virt-launchers e migrabilidade |
| Hosted Control Planes | CPU, memória, API, etcd e reconciliação |
| Workers virtuais | Recursos alocáveis, consumo e condições dos nodes |
| Storage | IOPS, throughput, latência e capacidade disponível |
| Rede | Throughput, latência, erros e saturação |
| Recuperação | Capacidade N+1, tempo de remediação e Live Migration |

O objetivo é conseguir responder antecipadamente:

- Quantos Hosted Clusters adicionais podemos criar?
- Quantos workers adicionais podemos provisionar?
- Ainda conseguimos retirar um servidor para manutenção?
- Ainda conseguimos suportar a perda de um rack?
- Qual servidor representa o maior impacto potencial?
- Qual recurso será esgotado primeiro?
- Qual camada precisa ser expandida?

Essa visão transforma o dimensionamento em uma atividade contínua de gerenciamento de capacidade.

---

# 26. Checklist de planejamento antes da aquisição dos servidores

## 26.1. Processamento

- [ ] Definir quantidade de sockets por servidor.
- [ ] Definir quantidade de cores físicos.
- [ ] Definir utilização de SMT.
- [ ] Validar compatibilidade da arquitetura de CPU.
- [ ] Validar os recursos de virtualização exigidos.
- [ ] Planejar compatibilidade de CPU para Live Migration.
- [ ] Identificar workloads que exigem CPU dedicada.
- [ ] Definir política de overcommit.
- [ ] Verificar impacto de NUMA e dispositivos dedicados.

## 26.2. Memória

- [ ] Inventariar memória solicitada pelas VMs.
- [ ] Calcular overhead individual das VMs.
- [ ] Acrescentar overhead de OpenShift Virtualization.
- [ ] Reservar memória para o Management Cluster.
- [ ] Reservar memória para Hosted Control Planes.
- [ ] Considerar memória para armazenamento hiperconvergente.
- [ ] Planejar crescimento.
- [ ] Validar N+1 e demais domínios de falha.

## 26.3. Armazenamento

- [ ] Definir discos locais dos servidores.
- [ ] Validar latência do etcd.
- [ ] Definir StorageClasses para control planes hospedados.
- [ ] Definir StorageClasses para discos das VMs.
- [ ] Validar suporte a RWX.
- [ ] Validar integração com KubeVirt CSI.
- [ ] Calcular capacidade lógica e física.
- [ ] Planejar snapshots e backups.
- [ ] Dimensionar IOPS e throughput.
- [ ] Considerar reconstrução e falhas do backend.

## 26.4. Rede

- [ ] Definir quantidade e velocidade das NICs.
- [ ] Planejar redundância física.
- [ ] Planejar switches e caminhos alternativos.
- [ ] Definir VLANs.
- [ ] Planejar bonds.
- [ ] Definir MTU.
- [ ] Planejar rede de provisioning.
- [ ] Planejar rede baremetal.
- [ ] Planejar rede de armazenamento.
- [ ] Dimensionar tráfego de Live Migration.
- [ ] Planejar acesso à rede BMC.

## 26.5. Gerenciamento físico

- [ ] Validar modelos de BMC.
- [ ] Validar firmware.
- [ ] Validar Redfish Virtual Media.
- [ ] Registrar endereços MAC.
- [ ] Registrar endereços IP dos BMCs.
- [ ] Validar conectividade dos mecanismos de fencing.
- [ ] Planejar inventário e gerenciamento de credenciais.
- [ ] Validar compatibilidade das controladoras de discos.
- [ ] Confirmar requisitos específicos do provisioner.

## 26.6. Disponibilidade

- [ ] Distribuir os três masters entre domínios independentes.
- [ ] Garantir capacidade de recuperação das VMs.
- [ ] Planejar Node Health Check.
- [ ] Selecionar o mecanismo de remediação.
- [ ] Validar os requisitos de Live Migration.
- [ ] Planejar distribuição das VMs dos NodePools.
- [ ] Avaliar perda de um servidor.
- [ ] Avaliar perda de um rack.
- [ ] Avaliar falha de armazenamento.
- [ ] Avaliar falha de rede.
- [ ] Definir objetivos de recuperação RTO e RPO.

---

# 27. Conclusões para o projeto de infraestrutura

O dimensionamento de um Management Cluster bare metal com OpenShift Virtualization e Hosted Control Planes precisa considerar sete grandes componentes de capacidade.

\[
\begin{aligned}
CapacidadeTotal =\;& OpenShift \\
&+ Virtualização \\
&+ HostedControlPlanes \\
&+ MáquinasVirtuais \\
&+ ServiçosCompartilhados \\
&+ Crescimento \\
&+ Contingência
\end{aligned}
\]

Para o cenário estudado nesta aula, construímos uma proposta inicial de infraestrutura composta por:

| Componente | Dimensionamento de referência |
|---|---|
| Masters | 3 servidores |
| Infraestrutura/HCP | 3 servidores |
| Virtualização | 6 servidores |
| Cores físicos totais | 432 |
| Memória RAM total | 2.496 GiB |
| Hosted Clusters iniciais | 4 |
| Workers virtuais iniciais | 18 |
| vCPUs configuradas nos workers | 120 |
| RAM configurada nos workers | 480 GiB |
| Overhead estimado das VMs | 6,01 GiB |
| Armazenamento compartilhado lógico | 35,55 TiB |
| Crescimento considerado | 30% |
| Contingência calculada | N+1, com avaliação adicional da perda de um rack |

Os valores representam um exercício de planejamento com armazenamento externo e pressupostos conservadores. Ainda precisam de validação por testes de carga, compatibilidade de hardware e medições dos Hosted Control Planes.

O principal aprendizado desta aula é que **a capacidade útil de uma plataforma de produção deve ser calculada considerando os recursos que permanecerão disponíveis quando ela estiver degradada**.

Um ambiente capaz de executar todas as VMs em condições normais, mas incapaz de absorver a indisponibilidade de um único servidor físico, possui uma limitação operacional que precisa ser resolvida antes de receber workloads críticos.

---

# 28. Referências oficiais consultadas

## Red Hat OpenShift Container Platform 4.22

| Assunto | Documentação oficial |
|---|---|
| Pré-requisitos de instalação IPI bare metal | [Verify bare metal IPI prerequisites](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-verify_bare_metal_ipi_prerequisites_intro_verify_bare_metal_ipi_prerequisites) |
| Requisitos mínimos gerais de CPU, memória e disco | [Minimum resource requirements for cluster installation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_minimum_resource_requirements_install_on_any_platform_upi) |
| Quantidade de máquinas para instalação bare metal | [Required machines for cluster installation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_machine_requirements_installing_bare_metal) |
| Requisitos de instalação para virtualização | [Bare-metal cluster installation requirements for OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_prepare_to_install_on_bare_metal) |
| Alta disponibilidade da virtualização | [High availability requirements for OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_ha_prepare_to_install_on_bare_metal) |
| Requisitos de Live Migration | [Live migration requirements for OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_lm_verify_bare_metal_ipi_prerequisites) |
| Dimensionamento do control plane | [Control plane node sizing](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-master_node_sizing_2) |
| Planejamento da infraestrutura de control plane | [Size control plane infrastructure](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-size_control_plane_infrastructure_con) |
| Desempenho do etcd | [Factors that affect etcd performance](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-understand_etcd_performance) |
| Requisitos de HCP sobre KubeVirt | [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs) |
| Implantação de Hosted Control Planes | [Deploying hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro) |
| Matriz de suporte do HyperShift e MCE | [Support matrix for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-hcp_support_matrix) |
| Armazenamento de Hosted Clusters | [Storage for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2) |
| Mobilidade das VMs dos NodePools | [Live migration for compute nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_live_migration) |
| Distribuição das VMs entre servidores | [Spreading node pool VMs by using topologySpreadConstraint](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_topology_spread_constraint) |
| Impacto das falhas do Management Cluster | [Impact of the failed management cluster component](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/troubleshoot-hcp_mgmt_component_loss_impact_2) |

## Red Hat OpenShift Virtualization 4.22

| Assunto | Documentação oficial |
|---|---|
| Fórmulas de dimensionamento de CPU, memória e armazenamento | [Physical resource overhead requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cluster_resource_requirements) |
| Compatibilidade de CPU em ambientes homogêneos | [Host-model CPU for homogeneous clusters](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_about_host_model) |
| Compatibilidade de CPU em ambientes heterogêneos | [Named CPU models for heterogeneous clusters](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_about_named_cpu_models) |
| Proteção e recuperação das VMs | [Node health monitoring for protection of virtual machines](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_recommended_node_practices) |
| Estratégias de remediação e fencing | [Node remediation strategies for OpenShift Virtualization](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_node_remediation_strategies) |
| Componentes da virtualização | [OpenShift Virtualization Operator](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/discover-virt_about_virt_operator) |

---

# Fase 2 — Bare Metal e instalação do Management Cluster

## Aula 2 — Arquitetura e fluxo de instalação IPI Bare Metal no OpenShift 4.22

**Versão de referência — Red Hat OpenShift Container Platform 4.22**

---

# 1. Introdução

Na aula anterior, estudamos os requisitos de hardware e o dimensionamento da infraestrutura física necessária para executar um Management Cluster com OpenShift Virtualization e múltiplos Hosted Clusters.

Agora vamos compreender como transformar um conjunto de servidores físicos, inicialmente sem sistema operacional instalado, em um cluster OpenShift operacional.

Para quem possui experiência com instalações IPI sobre VMware, a principal mudança está na maneira como o instalador interage com a infraestrutura.

No VMware, o instalador utiliza as APIs do vCenter para criar e configurar máquinas virtuais. No Bare Metal, ele precisa interagir diretamente com o hardware dos servidores para executar operações como:

- Identificar os servidores físicos.
- Validar as credenciais de gerenciamento.
- Controlar a alimentação elétrica dos servidores.
- Configurar mecanismos de inicialização.
- Inicializar imagens de provisionamento.
- Inspecionar o hardware.
- Preparar os discos.
- Instalar o Red Hat Enterprise Linux CoreOS (RHCOS).
- Inicializar o control plane.
- Transferir o gerenciamento da infraestrutura para o próprio OpenShift.

Para realizar essas operações, a arquitetura utiliza componentes que provavelmente serão novos para quem trabalha predominantemente com VMware:

- Provisioner.
- Bootstrap VM.
- Baseboard Management Controller (BMC).
- Redfish.
- IPMI.
- Ironic.
- Ironic Python Agent (IPA).
- Bare Metal Operator (BMO).
- BareMetalHost (BMH).
- PXE.
- Virtual Media.
- Provisioning Network.

O objetivo desta aula é compreender como todos esses componentes trabalham em conjunto durante a instalação e o que permanece em execução depois que o cluster se torna operacional.

---

# 2. Comparação entre IPI VMware e IPI Bare Metal

## 2.1. Instalação IPI tradicional sobre VMware

No ambiente VMware, você normalmente possui uma infraestrutura de virtualização previamente instalada e operacional.

```mermaid
flowchart TB

    ADMIN["Administrador"]

    INSTALLER["openshift-install"]

    VC["VMware vCenter"]

    subgraph VSPHERE["Infraestrutura VMware"]

        ESX1["ESXi 01"]
        ESX2["ESXi 02"]
        ESX3["ESXi 03"]

        BOOT["Bootstrap VM"]

        M1["Master VM 01"]
        M2["Master VM 02"]
        M3["Master VM 03"]

        W1["Worker VM 01"]
        W2["Worker VM 02"]

    end

    ADMIN --> INSTALLER
    INSTALLER --> VC
    VC --> VSPHERE

    BOOT --> M1
    BOOT --> M2
    BOOT --> M3

    M1 --> W1
    M2 --> W2

    style VSPHERE fill:#e3f2fd,stroke:#1565c0,color:#111
```

O vCenter oferece uma camada de abstração para operações de infraestrutura.

Você solicita a criação de uma máquina virtual e a plataforma VMware cuida da interação com os recursos físicos subjacentes.

---

## 2.2. Instalação IPI Bare Metal

No Bare Metal, o instalador precisa disponibilizar um mecanismo de gerenciamento da infraestrutura física.

```mermaid
flowchart TB

    ADMIN["Administrador"]

    subgraph PROVISIONER["Provisioner — RHEL 9.8"]

        INSTALLER["openshift-baremetal-install"]

        LIBVIRT["libvirt / KVM"]

        subgraph BOOT["Bootstrap VM"]

            BMO["Bare Metal Operator"]

            IRONIC["Ironic"]

            HTTP["Ironic HTTP Server"]

            DHCP["Ironic dnsmasq"]

        end

        INSTALLER --> LIBVIRT
        LIBVIRT --> BOOT

        BMO --> IRONIC

    end

    subgraph PHYSICAL["Servidores físicos"]

        subgraph S1["Master 01"]
            BMC1["BMC 01"]
            DISK1["Disco físico"]
        end

        subgraph S2["Master 02"]
            BMC2["BMC 02"]
            DISK2["Disco físico"]
        end

        subgraph S3["Master 03"]
            BMC3["BMC 03"]
            DISK3["Disco físico"]
        end

        subgraph S4["Worker 01"]
            BMC4["BMC 04"]
            DISK4["Disco físico"]
        end

    end

    IRONIC --> BMC1
    IRONIC --> BMC2
    IRONIC --> BMC3
    IRONIC --> BMC4

    HTTP -.-> PHYSICAL
    DHCP -.-> PHYSICAL

    style PROVISIONER fill:#e3f2fd,stroke:#1565c0,color:#111
    style BOOT fill:#fff3e0,stroke:#ef6c00,color:#111
    style PHYSICAL fill:#e8f5e9,stroke:#2e7d32,color:#111
```

O componente `ironic-dnsmasq` é utilizado no cenário documentado com provisioning network.

A arquitetura temporária disponibilizada pelo instalador permite realizar o provisionamento físico antes mesmo de existir um cluster OpenShift operacional.

📖 [Installation overview — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites)

---

## 2.3. Comparação funcional dos componentes

| Função | IPI VMware | IPI Bare Metal |
|---|---|---|
| Instalador | `openshift-install` | `openshift-baremetal-install` no procedimento documentado |
| Gerenciamento da infraestrutura | vCenter | BMO, Ironic e BMC |
| Máquina de destino | Máquina virtual | Servidor físico |
| Controle de energia | API do vCenter | Redfish ou IPMI |
| Inicialização do servidor | Infraestrutura virtual | PXE ou Virtual Media |
| Seleção do disco | Configuração da VM | `rootDeviceHints` |
| Imagem de instalação | Imagem disponibilizada à infraestrutura VMware | Imagens de provisionamento e RHCOS |
| Inventário de hardware | vCenter | Inspeção do hardware pelo mecanismo de provisionamento |
| Representação do host físico | Gerenciada pelo VMware | `BareMetalHost` |
| Bootstrap | VM temporária no vSphere | VM temporária no provisioner |
| Infraestrutura necessária antes da instalação | Plataforma VMware | Servidores, BMCs, redes e provisioner |

Essa comparação é funcional. O Ironic e o Bare Metal Operator possuem responsabilidades específicas de gerenciamento físico e não correspondem integralmente a todas as funcionalidades oferecidas pelo vCenter.

---

# 3. Os dois ambientes existentes durante a instalação

Um conceito fundamental para compreender o IPI Bare Metal é a existência de duas estruturas de gerenciamento ao longo do processo.

## 3.1. Ambiente temporário de instalação

Inicialmente, ainda não existe um cluster OpenShift operacional.

Precisamos de um ambiente capaz de iniciar o processo.

Esse ambiente é composto principalmente por:

- Provisioner.
- Instalador do OpenShift.
- libvirt e KVM.
- Bootstrap VM.
- Componentes temporários de gerenciamento bare metal.

## 3.2. Ambiente permanente do OpenShift

Depois que os servidores de control plane são instalados e configurados, o gerenciamento é transferido para o próprio cluster.

A infraestrutura permanente passa a contar com:

- Control plane do Management Cluster.
- etcd.
- API Server.
- Operators.
- Bare Metal Operator.
- Serviço Ironic.
- Recursos BareMetalHost.
- Demais componentes de gerenciamento da infraestrutura.

```mermaid
flowchart LR

    subgraph TEMP["Ambiente temporário"]

        PROV["Provisioner"]

        BOOT["Bootstrap VM"]

        IR1["Ironic temporário"]

        BM1["BMO temporário"]

        PROV --> BOOT
        BOOT --> IR1
        BOOT --> BM1

    end

    subgraph PERM["Ambiente permanente"]

        CP["Control Plane OpenShift"]

        API["API Kubernetes"]

        BM2["Bare Metal Operator"]

        IR2["Ironic"]

        BMH["BareMetalHost"]

        CP --> API
        API --> BMH
        BM2 --> IR2
        BM2 --> BMH

    end

    TEMP -->|"Transferência de controle"| PERM

    style TEMP fill:#fff3e0,stroke:#ef6c00,color:#111
    style PERM fill:#e8f5e9,stroke:#2e7d32,color:#111
```

Essa transferência será um dos principais marcos da instalação.

---

# 4. Provisioner — A máquina que inicia o processo

## 4.1. O que é o provisioner?

O provisioner é a máquina responsável por fornecer o ambiente de execução do instalador e hospedar a máquina virtual de bootstrap.

Na documentação específica do procedimento IPI Bare Metal do OpenShift 4.22, a Red Hat orienta instalar **RHEL 9.8** no provisioner.

Ele atua como orquestrador durante a instalação.

```mermaid
flowchart TB

    subgraph PROV["Provisioner"]

        OS["Red Hat Enterprise Linux 9.8"]

        INSTALLER["OpenShift Bare Metal Installer"]

        CONFIG["install-config.yaml"]

        KVM["KVM / libvirt"]

        BOOT["Bootstrap VM"]

        LOGS["Logs da instalação"]

        OS --> INSTALLER
        CONFIG --> INSTALLER
        INSTALLER --> KVM
        KVM --> BOOT
        INSTALLER --> LOGS

    end

    BOOT --> MASTERS["Servidores físicos de control plane"]

    BOOT --> WORKERS["Servidores físicos de computação"]

    BOOT --> BMC["Interfaces de gerenciamento BMC"]
```

📖 [Install a bare metal IPI cluster — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-install_a_bare_metal_ipi_cluster_intro_install_a_bare_metal_ipi_cluster)

---

## 4.2. Responsabilidades do provisioner

Durante a instalação, o provisioner fornece a infraestrutura para:

- Executar o instalador.
- Armazenar as configurações de instalação.
- Criar e executar a Bootstrap VM.
- Disponibilizar as bridges de rede.
- Permitir conectividade com a infraestrutura física.
- Acompanhar os logs de instalação.
- Hospedar opcionalmente um cache das imagens RHCOS.

O cache de imagens é particularmente útil em ambientes com largura de banda limitada.

## 4.3. O provisioner será um master do Management Cluster?

No fluxo documentado, o provisioner é uma máquina separada que hospeda o ambiente temporário da instalação.

Os servidores físicos definidos com a função `master` no `install-config.yaml` formarão o control plane permanente.

```text
Provisioner
    └── Bootstrap VM temporária

Management Cluster
    ├── Master físico 01
    ├── Master físico 02
    ├── Master físico 03
    ├── Worker físico 01
    ├── Worker físico 02
    └── Worker físico 03
```

Após a transferência do gerenciamento para os control plane nodes, a Bootstrap VM é removida pelo instalador.

As funções posteriores do servidor provisioner dependerão do projeto. Ele pode ser mantido como uma máquina administrativa, desde que sejam avaliadas as demais funções eventualmente configuradas nele.

---

## 4.4. Preparação do provisioner

A documentação apresenta a criação de um usuário administrativo denominado `kni`.

Exemplo:

```bash
useradd kni
```

```bash
passwd kni
```

O procedimento documentado fornece privilégios de `sudo` ao usuário utilizado durante a instalação.

Em um ambiente corporativo, essa concessão precisa ser compatibilizada com as políticas de segurança e acesso administrativo.

### Pacotes utilizados

A documentação apresenta os seguintes pacotes:

```bash
sudo dnf install -y \
  libvirt \
  qemu-kvm \
  mkisofs \
  python3-devel \
  jq \
  ipmitool
```

| Pacote | Finalidade no contexto da instalação |
|---|---|
| `libvirt` | Gerenciamento da virtualização do bootstrap |
| `qemu-kvm` | Execução da máquina virtual |
| `mkisofs` | Manipulação e criação de imagens ISO |
| `python3-devel` | Dependências de ferramentas |
| `jq` | Processamento de informações JSON |
| `ipmitool` | Comunicação e diagnóstico de BMCs por IPMI |
| `nmstate` | Configuração declarativa de rede |
| `nmstatectl` | Interface de linha de comando do NMState |

O usuário de instalação também precisa possuir o acesso adequado ao libvirt.

A documentação orienta incluir esse usuário no grupo correspondente.

Exemplo:

```bash
sudo usermod --append --groups libvirt kni
```

Esses comandos representam parte da preparação do ambiente. A configuração completa inclui o registro do RHEL, repositórios, serviços de virtualização, firewall e rede.

📖 [Preparing the provisioner node for OpenShift Container Platform installation — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-preparing_the_provisioner_node_for_openshift_install_install_a_bare_metal_ipi_cluster)

---

# 5. Bootstrap VM — O ambiente temporário de gerenciamento

## 5.1. Por que precisamos de uma Bootstrap VM?

Existe uma dependência circular durante a criação de um cluster bare metal.

Precisamos de componentes que consigam instalar e administrar os servidores físicos. Entretanto, esses componentes normalmente serão executados dentro do próprio cluster que ainda será instalado.

A Bootstrap VM resolve essa dependência inicial.

Ela fornece um ambiente temporário para executar os componentes necessários ao provisionamento dos servidores que formarão o control plane permanente.

```mermaid
flowchart TB

    PROV["Provisioner RHEL"]

    subgraph BOOT["Bootstrap VM"]

        SERVICES["Serviços systemd"]

        BMO["Metal3 Bare Metal Operator"]

        IRONIC["Ironic"]

        DNSMASQ["Ironic dnsmasq"]

        HTTP["Ironic httpd"]

        CUSTOM["Image customization"]

        RAMDISK["Ironic ramdisk logs"]

        EXTRACT["Extract machine OS"]

        PI["Provisioning interface"]

        SERVICES --> BMO
        SERVICES --> IRONIC
        SERVICES --> DNSMASQ
        SERVICES --> HTTP
        SERVICES --> CUSTOM
        SERVICES --> RAMDISK
        SERVICES --> EXTRACT
        SERVICES --> PI

    end

    PROV --> BOOT

    BOOT --> HOST1["Master físico 01"]

    BOOT --> HOST2["Master físico 02"]

    BOOT --> HOST3["Master físico 03"]

    style BOOT fill:#fff3e0,stroke:#ef6c00,color:#111
```

A documentação do OpenShift 4.22 identifica os componentes da plataforma bare metal iniciados como serviços systemd que utilizam containers.

---

## 5.2. Componentes da Bootstrap VM

| Componente | Responsabilidade |
|---|---|
| `ironic` | Gerenciamento do processo de provisionamento físico |
| `ironic-dnsmasq` | DHCP e informações de boot na provisioning network |
| `ironic-httpd` | Disponibilização das imagens aos servidores |
| `image-customization` | Customização de imagens |
| `ironic-ramdisk-logs` | Coleta de informações relacionadas ao ramdisk |
| `extract-machine-os` | Extração dos componentes de imagem do sistema operacional |
| `provisioning-interface` | Preparação da interface de provisionamento |
| `metal3-baremetal-operator` | Gerenciamento declarativo dos hosts físicos |

### Uma observação importante sobre o Ironic Inspector

A visão geral da instalação do OpenShift 4.22 identifica o componente separado `ironic-inspector` como disponível no OpenShift 4.16 e versões anteriores.

Algumas páginas de troubleshooting da versão 4.22 ainda apresentam exemplos que mencionam esse container.

Por isso, durante a investigação de uma instalação 4.22, devemos verificar os containers efetivamente existentes no ambiente antes de direcionar comandos de diagnóstico.

📖 [Installation overview — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites)

---

## 5.3. Como verificar a Bootstrap VM

Após iniciar a instalação, a documentação recomenda verificar a disponibilidade da VM de bootstrap em aproximadamente 10 a 15 minutos.

No provisioner:

```bash
sudo virsh list
```

Exemplo de resultado:

```text
 Id   Name                          State
------------------------------------------------
 12   mgmt-01-xf6fq-bootstrap       running
```

A nomenclatura segue o padrão:

```text
<nome-do-cluster>-<identificador-aleatorio>-bootstrap
```

Se a VM ainda não estiver executando, será necessário investigar o ambiente libvirt utilizado pelo provisioner.

A página de troubleshooting apresenta a consulta:

```bash
systemctl status libvirtd
```

Entretanto, o procedimento de preparação do provisioner também apresenta a inicialização dos sockets modulares do libvirt.

Portanto, é importante verificar o modelo de serviços efetivamente utilizado pelo RHEL instalado.

Uma ausência da unidade monolítica `libvirtd` deve ser interpretada considerando essa configuração.

📖 [Troubleshooting bootstrap VM issues — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_troubleshooting_bootstrap_vm_troubleshoot_bare_metal_ipi_installation)

---

# 6. Arquitetura de rede da instalação

Para compreender o fluxo de instalação, precisamos separar três funções de rede.

1. Baremetal Network.
2. Provisioning Network.
3. Rede de gerenciamento dos BMCs.

Elas podem utilizar diferentes interfaces físicas ou compartilhar determinados recursos de rede, conforme o projeto.

## 6.1. Exemplo de endereçamento

Utilizaremos o seguinte ambiente hipotético:

| Rede | Sub-rede | Finalidade |
|---|---|---|
| Baremetal | `192.168.10.0/24` | Comunicação operacional do cluster |
| Provisioning | `172.22.0.0/24` | Provisionamento dos servidores |
| BMC/OOB | `192.168.100.0/24` | Gerenciamento físico |

Os endereços são exemplos didáticos.

```mermaid
flowchart TB

    subgraph PROV["Provisioner"]

        BMBR["Bridge baremetal"]

        PBR["Bridge provisioning"]

        BOOT["Bootstrap VM"]

        BOOT --> BMBR
        BOOT --> PBR

    end

    subgraph NET["Infraestrutura de rede"]

        BMNET["Baremetal Network<br/>192.168.10.0/24"]

        PNET["Provisioning Network<br/>172.22.0.0/24"]

        OOB["BMC Network<br/>192.168.100.0/24"]

    end

    subgraph HOST["Servidor físico"]

        BMC["Interface BMC"]

        NIC1["NIC de provisionamento"]

        NIC2["NIC operacional"]

    end

    BMBR --> BMNET
    PBR --> PNET

    BMNET --> NIC2
    PNET --> NIC1
    OOB --> BMC

    BOOT -.->|"Conectividade administrativa roteada"| OOB

    style BMNET fill:#e3f2fd,stroke:#1565c0,color:#111
    style PNET fill:#fff3e0,stroke:#ef6c00,color:#111
    style OOB fill:#e8f5e9,stroke:#2e7d32,color:#111
```

📖 [Configuring networking — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_networking_install_a_bare_metal_ipi_cluster)

---

## 6.2. Baremetal Network

A baremetal network representa a rede utilizada pela infraestrutura operacional dos servidores do cluster.

Ela participa da conectividade necessária aos componentes administrativos do OpenShift.

Em um projeto de instalação, planejaremos nessa camada elementos como:

- Endereços dos masters.
- Endereços dos workers físicos.
- API VIP.
- Ingress VIP.
- Comunicação com serviços externos.
- DNS.
- Acesso administrativo.
- Conectividade necessária durante o bootstrap.

Quando comparada à sua experiência com VMware, ela possui uma finalidade próxima à rede em que conectávamos as interfaces das VMs masters e workers.

---

## 6.3. Provisioning Network

A provisioning network é utilizada pelo mecanismo de instalação e provisionamento dos servidores físicos.

No cenário de inicialização PXE documentado, participa de operações como:

- Atribuição de endereços IP.
- Distribuição das informações necessárias ao boot.
- Inicialização via rede.
- Disponibilização das imagens.
- Comunicação entre o ambiente de provisionamento e os servidores que estão sendo instalados.

A presença de uma provisioning network é opcional em determinadas arquiteturas, dependendo da estratégia de inicialização adotada.

Entretanto, existe uma restrição explícita:

> **Ao utilizar PXE com endereçamento BMC por IPMI, é necessário possuir uma provisioning network.**

O OpenShift também oferece o fluxo de instalação por Virtual Media, permitindo cenários sem provisioning network dedicada.

---

## 6.4. Rede BMC ou Out-of-Band

A rede de gerenciamento físico permite estabelecer comunicação com os controladores administrativos dos servidores.

Exemplo:

| Servidor | IP operacional | IP BMC |
|---|---|---|
| Master 01 | `192.168.10.11` | `192.168.100.11` |
| Master 02 | `192.168.10.12` | `192.168.100.12` |
| Master 03 | `192.168.10.13` | `192.168.100.13` |
| Worker 01 | `192.168.10.21` | `192.168.100.21` |
| Worker 02 | `192.168.10.22` | `192.168.100.22` |
| Worker 03 | `192.168.10.23` | `192.168.100.23` |

Durante a instalação, o mecanismo de provisionamento precisa alcançar os endereços BMC dos servidores.

Após a instalação, a conectividade de gerenciamento continua relevante para o ciclo de vida dos hosts físicos e para os mecanismos de remediação.

---

# 7. Baseboard Management Controller — BMC

## 7.1. O que é o BMC?

O BMC é o componente de gerenciamento físico integrado ao servidor.

Ele oferece uma interface administrativa independente do sistema operacional principal instalado no equipamento.

Alguns exemplos de implementações são:

| Fabricante | Tecnologia de gerenciamento |
|---|---|
| Dell | iDRAC |
| Hewlett Packard Enterprise | iLO |

O modelo e a versão de firmware devem ser avaliados individualmente durante o planejamento da instalação.

```mermaid
flowchart TB

    subgraph SERVER["Servidor físico"]

        subgraph BMC["Baseboard Management Controller"]

            FW["Firmware de gerenciamento"]

            RED["Redfish"]

            IPMI["IPMI"]

            MEDIA["Virtual Media"]

        end

        subgraph HARDWARE["Hardware principal"]

            CPU["CPU"]

            RAM["Memória"]

            NIC["Interfaces de rede"]

            DISK["Discos"]

            BIOS["BIOS / UEFI"]

        end

        OS["Sistema operacional RHCOS"]

        BMC --> HARDWARE

        HARDWARE --> OS

    end

    IRONIC["Ironic"] --> BMC
```

## 7.2. Por que o BMC é necessário para uma instalação física automatizada?

Considere um servidor que acabou de sair da fábrica.

Ele ainda pode estar:

- Sem sistema operacional.
- Sem endereço IP na interface operacional.
- Sem configuração de boot adequada.
- Com discos sem configuração compatível com o projeto.
- Desligado.

Nesse momento, ferramentas como SSH e `oc` ainda não podem administrar o sistema operacional do servidor.

O BMC disponibiliza o caminho administrativo necessário para determinadas operações de hardware.

Por meio dos mecanismos suportados, o provisionamento pode controlar a inicialização e acessar informações do equipamento.

## 7.3. BMC versus sistema operacional

| Característica | BMC | Sistema operacional |
|---|---|---|
| Executa no controlador administrativo | Sim | Não |
| Depende do RHCOS estar instalado | Não | Sim |
| Participa do gerenciamento físico | Sim | Parcialmente |
| Pode ser utilizado antes da instalação do RHCOS | Sim | Não |
| Possui credenciais administrativas próprias | Sim | Sim |
| Possui sua própria configuração de rede | Conforme hardware | Sim |

Essa separação também é importante para segurança.

Uma credencial BMC pode permitir controle administrativo da infraestrutura física independentemente das permissões existentes dentro do OpenShift.

Por isso, recomendo tratar a rede BMC e suas credenciais como ativos administrativos críticos.

---

# 8. Redfish — Gerenciamento moderno do hardware

O Redfish é um dos mecanismos utilizados pelo OpenShift para estabelecer comunicação com os controladores de gerenciamento dos servidores.

Na arquitetura IPI Bare Metal, precisamos distinguir dois modelos.

- Redfish Network Boot.
- Redfish Virtual Media.

Essa diferença é fundamental para decidir se precisaremos utilizar PXE e provisioning network.

---

## 8.1. Redfish Network Boot

No modelo de network boot, o protocolo Redfish é utilizado para acessar o BMC e controlar operações administrativas do servidor.

A inicialização da imagem de provisionamento acontece pela infraestrutura de rede.

```mermaid
sequenceDiagram

    participant I as Ironic

    participant B as BMC Redfish

    participant S as Servidor físico

    participant D as DHCP / PXE

    participant H as HTTP Server

    I->>B: Gerencia inicialização do servidor

    B->>S: Inicialização pela rede

    S->>D: Solicita informações de boot

    D-->>S: Endereço e informações de inicialização

    S->>H: Obtém sistema de arquivos da imagem

    H-->>S: Imagem de provisionamento

    S->>I: Comunicação do agente de provisionamento
```

O endereço BMC pode utilizar o esquema:

```text
redfish://
```

Para um servidor Dell iDRAC, a documentação apresenta a estrutura:

```text
redfish://192.168.100.11/redfish/v1/Systems/System.Embedded.1
```

O endereço contém:

| Parte | Significado |
|---|---|
| `redfish://` | Mecanismo utilizado pelo driver |
| `192.168.100.11` | Endereço de gerenciamento do BMC |
| `/redfish/v1/Systems/` | Caminho do recurso Redfish |
| `System.Embedded.1` | Identificador do sistema no exemplo Dell |

O identificador do sistema deverá corresponder à implementação do equipamento utilizado.

A documentação também identifica o esquema `redfish+http://` para comunicação sem proteção TLS. Para ambientes de produção, a preferência deve ser pela comunicação protegida e pela validação de certificados.

📖 [Redfish network boot for iDRAC — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_network_boot_for_idrac)

---

## 8.2. Redfish Virtual Media

No modelo Virtual Media, o mecanismo de gerenciamento utiliza a funcionalidade de mídia virtual disponibilizada pelo controlador do servidor.

O fluxo permite disponibilizar uma imagem ao equipamento por meio do BMC.

Podemos pensar funcionalmente na inserção de uma mídia de instalação em um leitor virtual do servidor.

```mermaid
sequenceDiagram

    participant I as Ironic

    participant B as BMC

    participant M as Imagem de provisionamento

    participant S as Servidor físico

    participant IPA as Ironic Python Agent

    I->>B: Solicita associação de mídia virtual

    B->>M: Acessa imagem disponibilizada

    B->>S: Disponibiliza mídia virtual

    I->>B: Solicita inicialização

    S->>S: Boot pela mídia virtual

    S->>IPA: Inicialização do ambiente de provisionamento

    IPA->>I: Comunicação de provisionamento
```

Esse diagrama mostra o fluxo funcional. A forma exata de obtenção e disponibilização da imagem pode variar de acordo com a implementação do BMC.

A principal vantagem arquitetural é a possibilidade de realizar instalações sem uma provisioning network dedicada, utilizando uma opção de BMC compatível com Virtual Media.

A compatibilidade de hardware e firmware é indispensável para esse fluxo.

---

## 8.3. Particularidade importante do Dell iDRAC

A documentação do OpenShift 4.22 apresenta uma orientação específica para Virtual Media em servidores Dell.

Deve ser utilizado:

```text
idrac-virtualmedia://
```

Exemplo:

```yaml
platform:
  baremetal:
    hosts:
      - name: mgmt-master-01
        role: master
        bmc:
          address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
          username: "<usuario-bmc>"
          password: "<senha-bmc>"
```

Esse fragmento é ilustrativo e representa somente parte da configuração necessária.

A Red Hat informa explicitamente que utilizar o esquema genérico abaixo não funciona para esse cenário Dell:

```text
redfish-virtualmedia://
```

O motivo é que `idrac-virtualmedia://` seleciona o tipo de hardware iDRAC e o protocolo Redfish com as extensões OEM da Dell utilizadas pelo Ironic.

### Configuração adicional do iDRAC

A documentação também orienta habilitar o modo AutoAttach na interface administrativa:

```text
Configuration
    └── Virtual Media
        └── Attach Mode
            └── AutoAttach
```

Esse detalhe pode ser decisivo durante uma investigação em que o BMC está acessível, as credenciais funcionam, mas o servidor não consegue inicializar pela mídia virtual.

📖 [Redfish virtual media for Dell iDRAC — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_dell_idrac)

---

# 9. IPMI — Intelligent Platform Management Interface

O IPMI é outra alternativa documentada para comunicação com o BMC durante a instalação.

A sintaxe de endereço utiliza:

```text
ipmi://<endereco>:<porta>
```

A porta padrão documentada é `623`.

Exemplo:

```yaml
platform:
  baremetal:
    hosts:
      - name: mgmt-master-01
        role: master
        bmc:
          address: ipmi://192.168.100.11:623
          username: "<usuario-bmc>"
          password: "<senha-bmc>"
```

## 9.1. Como funciona o provisionamento com IPMI?

No fluxo IPI documentado com IPMI e PXE:

1. O Ironic estabelece comunicação com o BMC.
2. As credenciais são validadas.
3. O mecanismo de gerenciamento controla a inicialização física.
4. O servidor utiliza PXE.
5. A provisioning network fornece as informações iniciais de boot.
6. O servidor inicializa o ambiente de provisionamento.
7. O agente estabelece comunicação com o Ironic.

```mermaid
flowchart TB

    IRONIC["Ironic"]

    BMC["BMC via IPMI"]

    SERVER["Servidor físico"]

    DHCP["DHCP na provisioning network"]

    TFTP["Servidor de boot TFTP"]

    HTTP["Servidor HTTP"]

    IPA["Ironic Python Agent"]

    IRONIC --> BMC

    BMC --> SERVER

    SERVER --> DHCP

    DHCP --> TFTP

    SERVER --> HTTP

    HTTP --> IPA

    IPA --> IRONIC
```

## 9.2. Restrição de arquitetura

A documentação estabelece que o PXE com IPMI exige uma provisioning network.

Caso você pretenda instalar o cluster sem essa rede, deverá utilizar uma alternativa compatível com Virtual Media.

📖 [IPMI — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipmi)

---

## 9.3. Comparação entre as estratégias de inicialização

| Característica | IPMI + PXE | Redfish Network Boot | Redfish Virtual Media |
|---|---|---|---|
| Comunicação com o BMC | IPMI | Redfish | Redfish ou extensão do fabricante |
| Inicialização por rede PXE | Sim | Sim | Não é necessária para o boot pela mídia |
| Provisioning network para PXE | Obrigatória | Necessária no fluxo PXE | Pode ser dispensada |
| Dependência de Virtual Media | Não | Não | Sim |
| Dependência de firmware compatível com Virtual Media | Não | Não para esse recurso | Sim |
| Dependência da infraestrutura DHCP/TFTP de PXE | Sim | Sim | Dispensada para esse mecanismo de boot |
| Disponibilização da imagem inicial | Rede de provisionamento | Rede de provisionamento | Mídia virtual disponibilizada pelo BMC |

A ausência de PXE não elimina a necessidade de conectividade de rede para o restante do provisionamento, incluindo a comunicação do ambiente inicializado com os serviços de instalação.

### Qual estratégia eu avaliaria primeiro?

Para uma infraestrutura nova, com servidores modernos e firmware homologado, avaliaria inicialmente Redfish Virtual Media.

Essa escolha pode simplificar o desenho da rede de provisionamento.

Entretanto, a decisão deverá considerar:

- Compatibilidade dos BMCs.
- Firmware disponível.
- Políticas de segurança.
- Certificados.
- Conectividade entre BMCs e serviços de instalação.
- Capacidade de diagnóstico da equipe.
- Padronização do parque de servidores.

Em ambientes com uma rede PXE consolidada ou com limitações de Virtual Media, a utilização da provisioning network pode ser mais adequada.

---

# 10. Certificados e segurança das interfaces BMC

A comunicação com BMCs merece atenção especial porque estamos lidando com interfaces capazes de administrar fisicamente os servidores.

A documentação sobre Dell iDRAC recomenda possuir uma autoridade certificadora para os endereços de gerenciamento out-of-band.

Para OpenShift 4.17 e versões posteriores, incluindo 4.22, a documentação identifica a utilização de:

```yaml
disableCertificateVerification: false
```

Em conjunto com a configuração:

```yaml
bmcCACert:
```

Essa combinação permite trabalhar com validação de certificados utilizando a CA correspondente.

## 10.1. Por que isso é importante?

Considere o seguinte cenário:

```mermaid
flowchart LR

    IRONIC["Ironic"]

    TLS["Validação do certificado BMC"]

    CA["Autoridade certificadora"]

    BMC["Controlador físico"]

    IRONIC --> TLS

    CA --> TLS

    TLS --> BMC
```

Uma falha nessa etapa poderá estar relacionada a fatores como:

- Certificado não confiável.
- CA ausente na configuração.
- Nome ou endereço diferente do certificado apresentado.
- Configuração TLS incompatível.
- Firmware ou configuração do controlador.

Na preparação de um ambiente de produção, devemos preferir a validação adequada das identidades dos BMCs.

Também é importante proteger:

- O arquivo `install-config.yaml`.
- As credenciais BMC.
- O pull secret.
- Os arquivos de autenticação gerados pelo instalador.
- Os logs que possam conter informações sensíveis.
- As rotas de acesso à rede de gerenciamento físico.

📖 [Redfish virtual media for Dell iDRAC — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_dell_idrac)

---

# 11. Ironic — O mecanismo de provisionamento físico

O Ironic é um dos principais componentes da arquitetura bare metal.

Ele participa diretamente do processo de gerenciamento e provisionamento dos servidores físicos.

Sua atuação inclui etapas de:

- Comunicação com BMCs.
- Validação das credenciais administrativas.
- Participação na inspeção do hardware.
- Disponibilização do ambiente de provisionamento.
- Recebimento das informações de inventário.
- Coordenação da instalação do sistema operacional.

## 11.1. Arquitetura funcional

```mermaid
flowchart TB

    subgraph CONTROL["Gerenciamento Bare Metal"]

        BMH["BareMetalHost"]

        BMO["Bare Metal Operator"]

        IRONIC["Ironic"]

        BMH --> BMO

        BMO --> IRONIC

    end

    subgraph HOST["Servidor físico"]

        BMC["BMC"]

        HARDWARE["CPU, memória, NICs e discos"]

        IPA["Ironic Python Agent"]

        INSTALL["coreos-installer"]

        RHCOS["RHCOS instalado"]

        BMC --> HARDWARE

        IPA --> INSTALL

        INSTALL --> RHCOS

    end

    IRONIC -->|"Redfish ou IPMI"| BMC

    IRONIC <-->|"Provisionamento e inventário"| IPA

    IPA --> HARDWARE

    style CONTROL fill:#e3f2fd,stroke:#1565c0,color:#111
    style HOST fill:#e8f5e9,stroke:#2e7d32,color:#111
```

A relação entre BMO e Ironic pode ser compreendida por meio das responsabilidades declarativas e operacionais.

O Bare Metal Operator trabalha com os recursos Kubernetes que representam os servidores físicos.

O Ironic fornece os mecanismos de interação com a infraestrutura necessários ao provisionamento.

---

## 11.2. Ironic durante a instalação e após a instalação

A localização da infraestrutura de gerenciamento muda ao longo do processo.

| Momento | Localização funcional |
|---|---|
| Antes da criação do control plane | Ambiente temporário da Bootstrap VM |
| Provisionamento inicial | Bootstrap VM |
| Após transferência de gerenciamento | Infraestrutura permanente do cluster |
| Operações posteriores | Componentes de gerenciamento bare metal do OpenShift |

Essa mudança é importante durante troubleshooting.

Se o problema ocorrer antes da transferência de controle, precisaremos investigar o ambiente da Bootstrap VM.

Se ocorrer após a transferência, a investigação avançará para os recursos e componentes do Management Cluster.

---

# 12. Ironic Python Agent — IPA

Existe uma diferença fundamental entre o gerenciamento do servidor pelo BMC e a execução de operações dentro do próprio hardware.

O BMC permite controlar elementos administrativos do equipamento.

Entretanto, para operações como identificação detalhada de dispositivos e instalação do RHCOS no disco, o processo utiliza um ambiente inicializado no próprio servidor físico.

O componente central desse ambiente é o **Ironic Python Agent (IPA)**.

## 12.1. Onde o IPA executa?

O IPA executa no ambiente temporário de provisionamento inicializado pelo servidor físico.

```mermaid
flowchart TB

    subgraph BOOT["Bootstrap VM"]

        IRONIC["Ironic"]

        IMAGE["Imagem Live de provisionamento"]

    end

    subgraph SERVER["Servidor físico"]

        subgraph LIVE["Ambiente temporário inicializado"]

            IPA["Ironic Python Agent"]

            CI["coreos-installer"]

        end

        subgraph DISKS["Discos físicos"]

            D1["Disco de sistema"]

            D2["Disco de dados"]

        end

    end

    IMAGE --> LIVE

    IRONIC <--> IPA

    IPA --> CI

    CI --> D1
```

## 12.2. Responsabilidades documentadas do IPA

Durante o fluxo de instalação:

1. O servidor inicializa uma imagem contendo o IPA.
2. As informações do hardware são disponibilizadas ao serviço Ironic.
3. O processo de instalação avança pelas fases de inspeção e preparação.
4. O IPA executa o comando `coreos-installer`.
5. A imagem RHCOS é gravada no disco selecionado.
6. O servidor inicializa utilizando o RHCOS instalado.

## 12.3. Imagem Live versus RHCOS instalado

Existem dois momentos distintos de inicialização.

| Característica | Ambiente Live de provisionamento | RHCOS instalado |
|---|---|---|
| Finalidade | Preparar e instalar o servidor | Executar o OpenShift |
| IPA | Participa do provisionamento | Não é o ambiente permanente de provisionamento |
| Origem inicial | PXE ou Virtual Media | Disco selecionado |
| Persistência | Temporária | Instalação permanente |
| Participação no cluster | Preparação do host | Ingresso como node |

Essa distinção é extremamente útil quando visualizamos o console remoto do equipamento.

O fato de um servidor ter inicializado um ambiente Linux ainda não comprova que o RHCOS definitivo foi instalado no disco.

📖 [Installation overview — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites)

---

# 13. Bare Metal Operator — BMO

O Bare Metal Operator introduz um modelo declarativo para administração dos servidores físicos.

A documentação estabelece que o BMO utiliza diversos recursos para provisionar, administrar e inspecionar hosts bare metal.

## 13.1. Recursos principais

| Recurso | Finalidade |
|---|---|
| `BareMetalHost` | Representação do servidor físico |
| `HostFirmwareSettings` | Configurações de firmware do servidor |
| `FirmwareSchema` | Tipos, valores e limites das configurações de firmware |
| `HostFirmwareComponents` | Componentes de firmware do equipamento |
| `HostUpdatePolicy` | Políticas relacionadas às atualizações do host |

```mermaid
flowchart TB

    BMO["Bare Metal Operator"]

    BMO --> BMH["BareMetalHost"]

    BMO --> HFS["HostFirmwareSettings"]

    BMO --> FS["FirmwareSchema"]

    BMO --> HFC["HostFirmwareComponents"]

    BMO --> HUP["HostUpdatePolicy"]

    BMO --> IRONIC["Ironic"]

    IRONIC --> BMC["BMC do servidor"]

    BMC --> HW["Hardware físico"]

    style BMO fill:#e3f2fd,stroke:#1565c0,color:#111
    style IRONIC fill:#fff3e0,stroke:#ef6c00,color:#111
```

📖 [Bare Metal Operator architecture — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-bmo_bare_metal_operator_architecture_configure_bare_metal_post_installation)

---

## 13.2. BareMetalHost — BMH

O recurso `BareMetalHost` representa um servidor físico e suas propriedades.

Ele contém informações de provisionamento, como:

- Imagem de sistema operacional.
- Especificações de deployment.
- Estado de provisionamento.
- Endereço do BMC.
- Estado desejado de energia.

E informações relacionadas ao hardware, como:

- Quantidade de CPUs.
- Endereços MAC das interfaces.
- Capacidade dos dispositivos de armazenamento.
- Estado atual de energia.

### Visão conceitual

```yaml
kind: BareMetalHost
metadata:
  name: mgmt-worker-01
spec:
  online: true
  bootMACAddress: "00:11:22:33:44:55"
  bmc:
    address: idrac-virtualmedia://192.168.100.21/redfish/v1/Systems/System.Embedded.1
    credentialsName: mgmt-worker-01-bmc-secret
```

Esse fragmento ilustra a representação declarativa do host. Ele não contém todas as informações necessárias para criar ou modificar um BMH em um ambiente real.

### Como consultar os servidores físicos

Após a API do Management Cluster estar operacional:

```bash
oc get baremetalhosts -A
```

Ou utilizando o nome abreviado, quando disponível:

```bash
oc get bmh -A
```

Para inspecionar um servidor específico:

```bash
oc get baremetalhost mgmt-worker-01 \
  -n openshift-machine-api \
  -o yaml
```

O objetivo é correlacionar a configuração desejada com as informações observadas durante o provisionamento.

---

## 13.3. HostFirmwareSettings

Quando o host alcança o estado `Available`, a documentação indica que o Ironic lê suas configurações de firmware e cria um recurso `HostFirmwareSettings`.

Existe uma correspondência de um para um entre o `BareMetalHost` e o recurso de configurações de firmware associado.

```mermaid
flowchart LR

    BMH["BareMetalHost"]

    IRONIC["Ironic"]

    BMC["BMC"]

    HFS["HostFirmwareSettings"]

    FS["FirmwareSchema"]

    BMH --> IRONIC

    IRONIC --> BMC

    BMC --> HFS

    FS --> HFS
```

Podemos consultar os recursos:

```bash
oc get hostfirmwaresettings -A
```

```bash
oc get firmwareschemas -A
```

O `FirmwareSchema` oferece informações sobre os tipos e limites válidos para configurações de firmware de determinado modelo.

Como essas configurações podem variar entre fabricantes e equipamentos, qualquer alteração deve respeitar o schema correspondente.

Essa funcionalidade será particularmente relevante em uma infraestrutura de virtualização na qual queremos manter configurações físicas consistentes entre servidores.

---

# 14. O arquivo install-config.yaml no IPI Bare Metal

O `install-config.yaml` passa a representar também o inventário dos servidores físicos que participarão da instalação.

Diferentemente do fluxo tradicional do VMware, em que informamos parâmetros para criação das VMs, no Bare Metal precisamos descrever os equipamentos existentes.

## 14.1. Estrutura geral

A documentação 4.22 apresenta configurações relacionadas a:

- Domínio base.
- Nome do cluster.
- Rede de máquinas.
- Quantidade de masters.
- Quantidade de workers.
- API VIPs.
- Ingress VIPs.
- Configuração de provisionamento.
- Inventário de hosts.
- Credenciais BMC.
- Endereços MAC.
- Seleção de discos.
- Pull secret.
- Chave SSH.

Exemplo estrutural:

```yaml
apiVersion: v1

baseDomain: example.com

metadata:
  name: mgmt-01

networking:
  networkType: OVNKubernetes
  machineNetwork:
    - cidr: 192.168.10.0/24

controlPlane:
  name: master
  replicas: 3

compute:
  - name: worker
    replicas: 3

platform:
  baremetal:
    apiVIPs:
      - 192.168.10.5

    ingressVIPs:
      - 192.168.10.6

    provisioningNetworkCIDR: 172.22.0.0/24

    hosts:
      - name: mgmt-master-01
        role: master
        bmc:
          address: ipmi://192.168.100.11:623
          username: "<usuario-bmc>"
          password: "<senha-bmc>"
        bootMACAddress: "00:11:22:33:44:01"
        rootDeviceHints:
          deviceName: "/dev/sda"

      - name: mgmt-master-02
        role: master
        bmc:
          address: ipmi://192.168.100.12:623
          username: "<usuario-bmc>"
          password: "<senha-bmc>"
        bootMACAddress: "00:11:22:33:44:02"
        rootDeviceHints:
          deviceName: "/dev/sda"

      - name: mgmt-master-03
        role: master
        bmc:
          address: ipmi://192.168.100.13:623
          username: "<usuario-bmc>"
          password: "<senha-bmc>"
        bootMACAddress: "00:11:22:33:44:03"
        rootDeviceHints:
          deviceName: "/dev/sda"

      - name: mgmt-worker-01
        role: worker
        bmc:
          address: ipmi://192.168.100.21:623
          username: "<usuario-bmc>"
          password: "<senha-bmc>"
        bootMACAddress: "00:11:22:33:44:11"

      - name: mgmt-worker-02
        role: worker
        bmc:
          address: ipmi://192.168.100.22:623
          username: "<usuario-bmc>"
          password: "<senha-bmc>"
        bootMACAddress: "00:11:22:33:44:12"

      - name: mgmt-worker-03
        role: worker
        bmc:
          address: ipmi://192.168.100.23:623
          username: "<usuario-bmc>"
          password: "<senha-bmc>"
        bootMACAddress: "00:11:22:33:44:13"

pullSecret: '<pull-secret>'

sshKey: '<chave-ssh-publica>'
```

> **Atenção:** esse YAML é um exemplo didático para compreender a arquitetura. Ele ainda precisa das validações e configurações específicas de rede, segurança, discos e provisionamento do ambiente real. Não deve ser executado diretamente.

📖 [Configuring the install-config.yaml file — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_the_install_config_file_install_a_bare_metal_ipi_cluster)

---

## 14.2. Entendendo a seção hosts

Vamos analisar um único servidor.

```yaml
- name: mgmt-master-01
  role: master
  bmc:
    address: ipmi://192.168.100.11:623
    username: "<usuario-bmc>"
    password: "<senha-bmc>"
  bootMACAddress: "00:11:22:33:44:01"
  rootDeviceHints:
    deviceName: "/dev/sda"
```

### name

```yaml
name: mgmt-master-01
```

Identifica o servidor definido no inventário de instalação.

### role

```yaml
role: master
```

Define a função do host no fluxo de instalação.

No exemplo:

- `master` representa um servidor de control plane.
- `worker` representa um servidor de computação.

### bmc.address

```yaml
address: ipmi://192.168.100.11:623
```

Define como o mecanismo de provisionamento alcançará o controlador administrativo.

É importante observar que esse endereço pertence ao BMC.

### bootMACAddress

```yaml
bootMACAddress: "00:11:22:33:44:01"
```

Identifica o endereço MAC associado ao boot do servidor.

Um erro nesse campo pode fazer com que o mecanismo de provisionamento trabalhe com uma identificação de interface incompatível com o servidor esperado.

### rootDeviceHints

```yaml
rootDeviceHints:
  deviceName: "/dev/sda"
```

Fornece informações utilizadas para selecionar o disco de instalação do RHCOS.

Esse parâmetro merece atenção especial em servidores com:

- Múltiplos discos.
- Discos NVMe.
- Controladoras RAID.
- Discos destinados ao armazenamento distribuído.
- Dispositivos locais de sistema e dados.

---

## 14.3. O risco de selecionar o disco incorreto

Considere um servidor com os seguintes dispositivos:

| Dispositivo | Finalidade |
|---|---|
| `/dev/sda` | Disco de sistema |
| `/dev/sdb` | Disco de dados |
| `/dev/sdc` | Disco de dados |
| `/dev/nvme0n1` | Dispositivo NVMe de dados |

O processo precisa identificar corretamente onde instalar o RHCOS.

A documentação também descreve uma fase de limpeza dos discos antes do deployment.

> **Alerta crítico de segurança operacional:** o processo de provisionamento bare metal pode limpar discos existentes. Todos os servidores destinados à instalação devem ter seus dispositivos inventariados e qualquer dado relevante deve estar protegido antes do início do procedimento.

A seleção do disco de instalação por `rootDeviceHints` não deve ser interpretada como garantia de preservação automática dos demais dispositivos durante todas as fases de limpeza.

Estudaremos posteriormente as opções de seleção e tratamento dos discos antes de elaborar um `install-config.yaml` definitivo.

---

# 15. O ciclo de vida do provisionamento físico

Agora que conhecemos os componentes individuais, podemos acompanhar a instalação de um servidor físico desde seu registro inicial até a entrada no cluster.

A documentação do OpenShift 4.22 apresenta as seguintes fases principais.

```mermaid
flowchart TD

    A["Registro do servidor"]

    B["Validação das credenciais BMC"]

    C["Manageable"]

    D["Inspeção de hardware"]

    E["Cleaning"]

    F["Available"]

    G["Deploying"]

    H["Instalação do RHCOS"]

    I["Boot pelo disco"]

    J["Configuração do OpenShift"]

    K["Active"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K

    style B fill:#e3f2fd,stroke:#1565c0,color:#111
    style D fill:#fff3e0,stroke:#ef6c00,color:#111
    style E fill:#ffebee,stroke:#c62828,color:#111
    style K fill:#c8e6c9,stroke:#2e7d32,color:#111
```

Os termos representam as fases descritas na visão geral da instalação pelo Ironic. Os nomes apresentados pela API `BareMetalHost` podem possuir nomenclatura e granularidade próprias.

---

## 15.1. Registro — Enrollment

Os servidores definidos no inventário são registrados no mecanismo de provisionamento.

Nesse momento, temos informações como:

- Nome.
- Função.
- Endereço BMC.
- Credenciais.
- Endereço MAC.
- Informações do disco de destino.

O sistema ainda precisa validar se consegue administrar aquele equipamento.

## 15.2. Validação — Validation

O Ironic valida o acesso ao BMC.

Essa etapa é necessária antes que o mecanismo consiga controlar o processo de inicialização do equipamento.

Possíveis causas de falha:

- Credenciais incorretas.
- BMC inacessível.
- Problema de roteamento.
- Restrições de firewall.
- URL do BMC incorreta.
- Protocolo incompatível.
- Problema de certificado.
- Privilégios insuficientes.

## 15.3. Manageable

Após a validação, o host alcança uma condição em que pode ser administrado pelo mecanismo de provisionamento.

A partir dessa fase, inicia-se o processo de inspeção.

## 15.4. Inspection

A inspeção permite coletar informações e avaliar se o hardware atende aos requisitos necessários para a instalação.

Entre as informações relevantes ao gerenciamento estão:

- CPU.
- Interfaces de rede.
- Endereços MAC.
- Dispositivos de armazenamento.
- Capacidade dos discos.
- Informações administrativas do equipamento.

Durante esse processo, o servidor inicializa o ambiente que contém o IPA.

## 15.5. Cleaning

A documentação apresenta uma fase de limpeza dos discos antes da continuidade da instalação.

Esse é um dos pontos mais sensíveis do provisionamento.

Deve ser tratado como uma operação potencialmente destrutiva.

## 15.6. Available

Após concluir as etapas anteriores, o host alcança o estado disponível para deployment.

A infraestrutura já realizou as verificações e preparações necessárias para avançar com a instalação.

## 15.7. Deploying

O IPA executa o `coreos-installer` para instalar a imagem RHCOS no disco selecionado.

A instalação utiliza as informações definidas no `install-config.yaml`, incluindo os critérios de seleção do dispositivo raiz.

## 15.8. Active

Após a instalação e a inicialização dos componentes, o host alcança o estado ativo na perspectiva do provisionamento.

É importante distinguir essa condição da disponibilidade Kubernetes do node.

| Camada | Estado observado |
|---|---|
| Provisionamento físico | Host provisionado e ativo |
| Sistema operacional | RHCOS inicializado |
| Kubernetes | Node registrado |
| OpenShift | Node `Ready` e componentes disponíveis |

Esses marcos devem ser avaliados separadamente durante troubleshooting.

📖 [Installation overview — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites)

---

# 16. Fluxo completo da instalação IPI Bare Metal

Vamos integrar todos os componentes em uma sequência de instalação.

```mermaid
sequenceDiagram

    autonumber

    participant ADM as Administrador

    participant INST as Instalador

    participant PROV as Provisioner

    participant BOOT as Bootstrap VM

    participant IR as Ironic

    participant BMC as BMC

    participant IPA as Ironic Python Agent

    participant CP as Masters físicos

    participant BMO as BMO permanente

    participant WK as Workers físicos

    ADM->>INST: Fornece install-config.yaml

    INST->>INST: Processa configuração e manifests

    INST->>PROV: Solicita ambiente de bootstrap

    PROV->>BOOT: Inicializa VM com libvirt/KVM

    BOOT->>IR: Inicializa serviços de provisionamento

    IR->>BMC: Valida credenciais

    BMC-->>IR: Acesso administrativo disponível

    IR->>BMC: Configura inicialização

    BMC->>CP: Inicia servidor por PXE ou Virtual Media

    CP->>IPA: Inicializa imagem Live

    IPA->>IR: Disponibiliza informações do hardware

    IR->>IPA: Coordena preparação do host

    IPA->>CP: Instala RHCOS no disco

    CP->>CP: Inicializa RHCOS

    BOOT->>CP: Configuração inicial do control plane

    CP->>CP: Disponibiliza gerenciamento permanente

    BOOT->>CP: Transferência de controle

    INST->>PROV: Remove Bootstrap VM

    CP->>BMO: Gerenciamento permanente dos hosts

    BMO->>WK: Continua provisionamento dos workers

    WK->>WK: Inicialização do RHCOS e ingresso

    INST-->>ADM: Conclusão da instalação
```

O diagrama apresenta o fluxo funcional do procedimento.

Na execução real, várias operações acontecem em paralelo, especialmente durante a validação, inspeção e preparação dos diferentes servidores.

---

# 17. Transferência de controle — Bootstrap para o Management Cluster

Essa é uma das etapas mais importantes da instalação.

Depois que os servidores de control plane são configurados, o instalador transfere o gerenciamento da Bootstrap VM para os control plane nodes permanentes.

Esse processo é frequentemente referido conceitualmente como *pivot*.

## 17.1. Antes da transferência

```mermaid
flowchart TB

    subgraph PROV["Provisioner"]

        subgraph BOOT["Bootstrap VM"]

            BMO1["BMO temporário"]

            IR1["Ironic temporário"]

            BMO1 --> IR1

        end

    end

    IR1 --> M1["Master 01"]

    IR1 --> M2["Master 02"]

    IR1 --> M3["Master 03"]

    IR1 --> W1["Worker 01"]

    style BOOT fill:#fff3e0,stroke:#ef6c00,color:#111
```

## 17.2. Depois da transferência

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        CP["Control Plane permanente"]

        API["API OpenShift"]

        BMO["Bare Metal Operator"]

        IRONIC["Ironic"]

        BMH["BareMetalHost resources"]

        CP --> API

        API --> BMH

        BMO --> BMH

        BMO --> IRONIC

    end

    IRONIC --> H1["Servidor físico 01"]

    IRONIC --> H2["Servidor físico 02"]

    IRONIC --> H3["Servidor físico 03"]

    IRONIC --> H4["Novo worker físico"]

    style MGMT fill:#e8f5e9,stroke:#2e7d32,color:#111
```

A documentação estabelece que, após configurar os control plane nodes:

1. O controle é transferido para esses nodes.
2. A Bootstrap VM é removida.
3. O Bare Metal Operator continua o deployment dos demais servidores.
4. O ambiente avança para as operações de pós-instalação.

Esse comportamento explica por que podemos observar a remoção da Bootstrap VM enquanto algumas etapas relacionadas aos workers ainda estão em andamento.

Também explica por que o diagnóstico muda de localização durante a instalação.

---

# 18. O que acontece com o provisioner depois da instalação?

Quando a instalação termina, a infraestrutura permanente assume o gerenciamento dos servidores físicos.

A Bootstrap VM deixa de existir.

O provisioner pode continuar sendo utilizado para atividades administrativas, conforme o projeto, como:

- Administração pela CLI `oc`.
- Armazenamento protegido dos artefatos de instalação.
- Diagnóstico de conectividade.
- Acesso administrativo à rede de gerenciamento.
- Preparação de operações futuras.

Entretanto, antes de desativar ou reutilizar essa máquina, precisamos identificar se ela também fornece serviços necessários ao ambiente.

Por exemplo:

- DNS.
- DHCP.
- Servidor HTTP.
- Repositório local de imagens.
- Mirror Registry.
- Serviços de apoio à infraestrutura.
- Acesso administrativo.

**O encerramento da função temporária de bootstrap não elimina automaticamente eventuais serviços adicionais instalados no provisioner.**

Essa distinção deverá constar no planejamento operacional do ambiente.

---

# 19. Execução prática do instalador

Após concluir a preparação do ambiente, o procedimento documentado para OpenShift 4.22 utiliza o instalador bare metal.

```bash
./openshift-baremetal-install \
  --dir ~/clusterconfigs \
  --log-level debug \
  create cluster
```

## 19.1. Explicação dos parâmetros

| Parâmetro | Finalidade |
|---|---|
| `openshift-baremetal-install` | Executável do instalador bare metal |
| `--dir` | Diretório contendo os artefatos de instalação |
| `--log-level debug` | Aumenta o detalhamento dos logs |
| `create cluster` | Inicia a criação do cluster |

Antes da execução, o diretório poderá conter o arquivo de configuração preparado:

```text
~/clusterconfigs/
└── install-config.yaml
```

A geração antecipada de manifests também faz parte das possibilidades do fluxo de instalação documentado.

### Cuidados antes da execução

- Confirmar o inventário físico.
- Confirmar os endereços BMC.
- Validar o método de boot.
- Validar os endereços MAC.
- Confirmar a seleção dos discos.
- Validar DNS e NTP.
- Confirmar as configurações de rede.
- Verificar a compatibilidade dos firmwares.
- Preservar uma cópia protegida das configurações.
- Garantir que não existam dados que precisem ser preservados nos discos sujeitos ao provisionamento.

📖 [Deploying the cluster via the OpenShift Container Platform installer — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-deploying_the_cluster_via_the_openshift_installer_install_a_bare_metal_ipi_cluster)

---

# 20. Acompanhamento da instalação em diferentes terminais

Em uma futura instalação de laboratório, uma metodologia útil será acompanhar simultaneamente as diferentes camadas do processo.

## 20.1. Terminal 1 — Instalador

```bash
./openshift-baremetal-install \
  --dir ~/clusterconfigs \
  --log-level debug \
  create cluster
```

Nesse terminal, acompanharemos o progresso geral da instalação.

## 20.2. Terminal 2 — Logs da instalação

```bash
tail -f ~/clusterconfigs/.openshift_install.log
```

Esse arquivo permite observar o histórico detalhado do processo e identificar em qual etapa ocorreu uma falha.

## 20.3. Terminal 3 — Bootstrap VM

```bash
sudo virsh list
```

Para acompanhamento contínuo:

```bash
watch -n 5 'sudo virsh list'
```

O objetivo é identificar:

- Criação da Bootstrap VM.
- Estado da VM.
- Eventual encerramento inesperado.
- Remoção após a transferência de gerenciamento.

## 20.4. Terminal 4 — Serviços do bootstrap

A documentação utiliza o seguinte endereço como exemplo de acesso:

```bash
ssh core@172.22.0.2
```

O endereço deverá ser ajustado conforme a rede real da instalação.

Dentro da Bootstrap VM:

```bash
sudo podman ps
```

Para incluir containers que não estejam executando:

```bash
sudo podman ps -a
```

Para consultar os logs do Ironic:

```bash
sudo podman logs -f ironic
```

Caso o nome do container seja diferente, utilize o nome ou ID identificado no inventário do Podman.

A documentação de troubleshooting recomenda examinar os logs do Ironic quando a VM de bootstrap não consegue inicializar os servidores físicos.

📖 [Bootstrap VM cannot boot up the cluster nodes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_troubleshooting_bootstrap_vm_cannot_boot_troubleshoot_bare_metal_ipi_installation)

---

## 20.5. Terminal 5 — API do Management Cluster

Depois que a API estiver acessível e o kubeconfig estiver disponível:

```bash
oc get nodes -o wide
```

```bash
oc get clusteroperators
```

```bash
oc get baremetalhosts -A
```

```bash
oc get pods -n openshift-machine-api -o wide
```

```bash
oc get machines -A
```

Essas consultas permitem acompanhar o momento em que a infraestrutura administrativa do próprio OpenShift passa a disponibilizar informações sobre os servidores físicos.

Os comandos de inspeção apresentados são exemplos para o futuro laboratório e não foram executados contra um cluster real nesta aula.

---

# 21. Troubleshooting orientado às fases da instalação

Um dos maiores erros durante o troubleshooting de IPI Bare Metal é investigar uma camada que ainda não está participando do fluxo.

Precisamos primeiro identificar em qual fase o processo parou.

---

## 21.1. Cenário 1 — Bootstrap VM não foi criada

### Sintoma

```bash
sudo virsh list
```

```text
 Id   Name   State
-------------------
```

### Camadas de investigação

- Ambiente RHEL do provisioner.
- Instalação do libvirt.
- Configuração do KVM.
- Permissões do usuário.
- Serviços e sockets de virtualização.
- Recursos disponíveis no provisioner.
- Logs do instalador.

### Comandos iniciais

```bash
sudo virsh list --all
```

```bash
systemctl status libvirtd
```

```bash
systemctl list-units 'virt*'
```

```bash
tail -n 200 ~/clusterconfigs/.openshift_install.log
```

Nesse estágio, a ausência da máquina virtual indica que ainda precisamos solucionar a infraestrutura inicial do provisioner.

---

## 21.2. Cenário 2 — Bootstrap VM operacional, mas servidores não ligam

### Sintoma

```text
Bootstrap VM: Running
Ironic: Executando
Masters físicos: Desligados
```

### Hipóteses

- Endereço BMC incorreto.
- Usuário ou senha incorretos.
- Permissões insuficientes.
- BMC inacessível.
- Protocolo de gerenciamento incompatível.
- Falha de validação de certificado.
- Problema de conectividade out-of-band.

### Investigação

Na Bootstrap VM:

```bash
sudo podman ps -a
```

```bash
sudo podman logs -f ironic
```

No inventário de instalação, revise a seção:

```yaml
bmc:
  address: ...
  username: ...
  password: ...
```

Em servidores Dell com Virtual Media, confirme também o esquema:

```text
idrac-virtualmedia://
```

---

## 21.3. Cenário 3 — Servidores ligam, mas não inicializam via PXE

### Sintoma

O console físico apresenta mensagens relacionadas à tentativa de inicialização pela rede, mas a imagem não é carregada.

### Camadas de investigação

- Provisioning network.
- Interface utilizada para PXE.
- Endereço MAC configurado.
- VLAN da interface física.
- Serviço DHCP de provisionamento.
- Servidor de boot TFTP.
- Bridge de provisionamento.
- Serviços da Bootstrap VM.

```mermaid
flowchart TD

    SERVER["Servidor iniciou"]

    DHCP{"Recebeu endereço IP?"}

    TFTP{"Recebeu informações de boot?"}

    HTTP{"Conseguiu obter a imagem?"}

    IPA{"IPA inicializou?"}

    SUCCESS["Inspeção pode prosseguir"]

    SERVER --> DHCP

    DHCP -->|Não| NETWORK["Investigar VLAN, DHCP e interface"]

    DHCP -->|Sim| TFTP

    TFTP -->|Não| BOOT["Investigar configuração PXE e boot server"]

    TFTP -->|Sim| HTTP

    HTTP -->|Não| IMAGE["Investigar HTTP e acesso às imagens"]

    HTTP -->|Sim| IPA

    IPA -->|Não| RAMDISK["Investigar ambiente Live"]

    IPA -->|Sim| SUCCESS
```

A documentação recomenda verificar o componente Ironic quando os control plane nodes não conseguem inicializar via PXE.

---

## 21.4. Cenário 4 — Virtual Media configurada, mas servidor não inicia a imagem

### Sintoma

- BMC acessível.
- Credenciais válidas.
- Servidor é ligado.
- Mídia virtual não é apresentada corretamente ou o boot não ocorre.

### Pontos de investigação

- Compatibilidade de firmware.
- Esquema de endereço BMC.
- Caminho do system ID.
- Configuração de Virtual Media.
- Permissões administrativas do usuário.
- Validação TLS.
- Acesso à imagem.
- Configuração AutoAttach em servidores Dell.

Esse cenário demonstra que conseguir autenticar no controlador é apenas uma das etapas necessárias para provisionar o equipamento.

---

## 21.5. Cenário 5 — Host permanece em inspeção

### Sintoma

O servidor consegue inicializar a imagem Live, mas o processo não avança.

### Hipóteses

- Falha de comunicação do IPA com o Ironic.
- Problemas de conectividade após o boot inicial.
- Dificuldades na identificação dos dispositivos de hardware.
- Falha na coleta de informações.
- Hardware incompatível com as configurações solicitadas.

### Investigação inicial

```bash
sudo podman logs -f ironic
```

Verifique também os logs dos componentes de ramdisk identificados na Bootstrap VM.

O console remoto do servidor físico pode ajudar a determinar se o ambiente temporário foi inicializado completamente.

---

## 21.6. Cenário 6 — Falha durante instalação do RHCOS

### Sintoma

O host conclui a inspeção, mas apresenta falha durante a escrita da imagem no dispositivo de destino.

### Pontos de investigação

- `rootDeviceHints`.
- Existência do dispositivo selecionado.
- Estado da controladora RAID.
- Configuração dos discos.
- Capacidade do dispositivo.
- Disponibilidade da imagem RHCOS.
- Mensagens relacionadas ao `coreos-installer`.

Nesse ponto, o foco deve estar na instalação do sistema operacional e na identificação correta do hardware.

---

## 21.7. Cenário 7 — RHCOS instalado, mas o servidor não ingressa no cluster

Considere o seguinte estado:

```text
BMC: Acessível
Boot inicial: Concluído
IPA: Executado
Instalação RHCOS: Concluída
Boot pelo disco: Concluído
Node no OpenShift: Ausente
```

A investigação deve avançar para as dependências da configuração do sistema operacional e do OpenShift.

Entre as hipóteses:

- DNS.
- NTP.
- Configuração das interfaces.
- Endereço IP.
- Acesso aos endpoints necessários ao bootstrap.
- Configuração inicial do RHCOS.
- Comunicação com os componentes do control plane.

A documentação do procedimento IPI destaca que cada node precisa acessar um servidor NTP para a conclusão da instalação.

Essa é uma dependência que deve ser validada antes do deployment.

---

# 22. Matriz de troubleshooting por fase

| Sintoma | Componente prioritário | Onde investigar |
|---|---|---|
| Instalador não inicia | Configuração e executável | Provisioner |
| Bootstrap VM não aparece | libvirt/KVM | Provisioner |
| Bootstrap VM encerra inesperadamente | Recursos e serviços de virtualização | Provisioner |
| BMC não responde | Rede out-of-band | Provisioner e Bootstrap VM |
| Servidor não liga | Ironic, BMC e credenciais | Bootstrap VM |
| PXE não obtém IP | Provisioning network e DHCP | Bootstrap VM e switches |
| PXE não carrega imagem | TFTP/HTTP | Bootstrap VM |
| Virtual Media não funciona | Firmware, driver BMC e mídia virtual | Ironic e console BMC |
| Inspeção não termina | IPA e comunicação com Ironic | Bootstrap e servidor físico |
| Cleaning não termina | Discos e operações de preparação | Ironic e servidor físico |
| Instalação RHCOS falha | IPA, imagem e disco selecionado | Ambiente Live |
| Servidor não inicia pelo disco | Seleção de disco e boot | Console físico |
| Control plane não fica disponível | Configuração do cluster e infraestrutura | Bootstrap e masters |
| Workers não são provisionados após bootstrap | Bare Metal Operator e Ironic | Management Cluster |
| Host físico provisionado, mas Node não está Ready | Sistema operacional e componentes OpenShift | Management Cluster e servidor |

Essa tabela é uma referência de investigação baseada nas fases funcionais da instalação.

A causa raiz deverá ser confirmada pelos logs e pelo estado real dos recursos.

---

# 23. Relação entre a instalação Bare Metal e nossa futura arquitetura HCP

É importante visualizar como tudo o que estamos estudando agora será utilizado nas próximas fases.

Quando concluirmos o IPI Bare Metal, teremos o Management Cluster.

Depois, instalaremos o OpenShift Virtualization e os componentes de gerenciamento dos Hosted Clusters.

Assim, coexistirão dois mecanismos de provisionamento.

## 23.1. Provisionamento de servidores físicos

```mermaid
flowchart LR

    BMH["BareMetalHost"]

    BMO["Bare Metal Operator"]

    IR["Ironic"]

    BMC["BMC"]

    HOST["Servidor físico"]

    NODE["Node do Management Cluster"]

    BMH --> BMO
    BMO --> IR
    IR --> BMC
    BMC --> HOST
    HOST --> NODE
```

## 23.2. Provisionamento de workers virtuais

```mermaid
flowchart LR

    NP["NodePool"]

    HS["HyperShift e gerenciamento de infraestrutura"]

    VIRT["OpenShift Virtualization"]

    VM["VirtualMachine"]

    VMI["VirtualMachineInstance"]

    NODE["Node do Hosted Cluster"]

    NP --> HS
    HS --> VIRT
    VIRT --> VM
    VM --> VMI
    VMI --> NODE
```

## 23.3. Arquitetura consolidada

```mermaid
flowchart TB

    subgraph PHYSICAL["Gerenciamento da infraestrutura física"]

        BMH["BareMetalHost"]

        BMO["Bare Metal Operator"]

        IR["Ironic"]

        BMC["BMC"]

        BMH --> BMO
        BMO --> IR
        IR --> BMC

    end

    BMC --> HOST["Servidor físico Bare Metal"]

    HOST --> MGMT["Management Cluster OpenShift"]

    subgraph VIRT["Camada de virtualização"]

        KUBEVIRT["OpenShift Virtualization"]

        VM["Máquinas virtuais workers"]

        KUBEVIRT --> VM

    end

    subgraph HYPER["Camada HyperShift"]

        HC["HostedCluster"]

        HCP["HostedControlPlane"]

        NP["NodePool"]

        HC --> HCP
        HC --> NP

    end

    MGMT --> VIRT
    MGMT --> HYPER

    NP --> VM

    VM --> NODE["Worker do Hosted Cluster"]

    HCP <--> NODE

    NODE --> APP["Aplicações"]

    style PHYSICAL fill:#e3f2fd,stroke:#1565c0,color:#111
    style VIRT fill:#e8f5e9,stroke:#2e7d32,color:#111
    style HYPER fill:#fff3e0,stroke:#ef6c00,color:#111
```

Essa arquitetura permite compreender dois ciclos de vida independentes, mas relacionados.

| Operação | Camada responsável |
|---|---|
| Adicionar um novo servidor físico | Infraestrutura bare metal |
| Reinstalar um servidor físico | BMO e Ironic |
| Consultar inventário físico | BareMetalHost |
| Administrar configurações de firmware | Recursos de firmware do BMO |
| Adicionar um worker virtual a um Hosted Cluster | NodePool |
| Executar a VM worker | OpenShift Virtualization |
| Administrar aplicações | API do Hosted Cluster |
| Investigar falha física de host | Management Cluster, BMC e infraestrutura |
| Investigar falha de VM | OpenShift Virtualization |
| Investigar worker virtual NotReady | Hosted Cluster e infraestrutura de virtualização |

Essa separação será extremamente importante durante a expansão da infraestrutura.

Por exemplo, se um Hosted Cluster solicitar dez workers adicionais e não houver recursos físicos disponíveis, o problema deverá ser tratado inicialmente na capacidade do Management Cluster.

Poderá ser necessário adicionar novos servidores físicos antes de conseguir atender à expansão dos NodePools.

---

# 24. Modelo mental definitivo da instalação IPI Bare Metal

A sequência completa pode ser consolidada da seguinte maneira:

```mermaid
flowchart TD

    A["Preparação dos servidores físicos"]

    B["Configuração dos BMCs"]

    C["Preparação das redes"]

    D["Preparação do Provisioner RHEL 9.8"]

    E["Criação do install-config.yaml"]

    F["Execução do instalador"]

    G["Inicialização da Bootstrap VM"]

    H["Inicialização do Ironic e BMO"]

    I["Validação dos BMCs"]

    J{"Estratégia de boot"}

    K["PXE pela provisioning network"]

    L["Redfish Virtual Media"]

    M["Imagem Live com IPA"]

    N["Inspeção de hardware"]

    O["Limpeza e preparação dos discos"]

    P["Instalação do RHCOS"]

    Q["Inicialização dos masters"]

    R["Disponibilização do control plane"]

    S["Transferência do gerenciamento"]

    T["Remoção da Bootstrap VM"]

    U["Continuidade do provisionamento dos workers"]

    V["Management Cluster operacional"]

    W["Instalação posterior do OpenShift Virtualization"]

    X["Instalação posterior do MCE e HyperShift"]

    Y["Criação dos Hosted Clusters"]

    A --> B --> C --> D --> E --> F

    F --> G --> H --> I --> J

    J --> K
    J --> L

    K --> M
    L --> M

    M --> N --> O --> P --> Q --> R

    R --> S --> T --> U --> V

    V --> W --> X --> Y

    style G fill:#fff3e0,stroke:#ef6c00,color:#111
    style O fill:#ffebee,stroke:#c62828,color:#111
    style S fill:#e3f2fd,stroke:#1565c0,color:#111
    style V fill:#c8e6c9,stroke:#2e7d32,color:#111
    style Y fill:#c8e6c9,stroke:#2e7d32,color:#111
```

Os conceitos que precisam ficar consolidados são:

- O **provisioner** fornece o ambiente inicial de instalação.
- A **Bootstrap VM** executa temporariamente os componentes necessários ao provisionamento dos servidores.
- O **BMC** fornece acesso administrativo ao hardware físico.
- O **Redfish** e o **IPMI** são mecanismos de comunicação com os controladores de gerenciamento.
- O **PXE** e o **Virtual Media** são mecanismos de inicialização do ambiente de provisionamento.
- O **Ironic** coordena as operações de provisionamento físico.
- O **IPA** executa no ambiente temporário inicializado no servidor físico e participa da instalação do RHCOS.
- O **Bare Metal Operator** administra os recursos declarativos relacionados aos servidores.
- O **BareMetalHost** representa o servidor físico no modelo de recursos Kubernetes.
- A transferência de controle permite que o próprio Management Cluster assuma o gerenciamento permanente da infraestrutura.
- A instalação do Management Cluster estabelece a base sobre a qual serão implantados o OpenShift Virtualization, o HyperShift e os Hosted Clusters.

---

# 25. Referências oficiais consultadas

## Red Hat OpenShift Container Platform 4.22

| Assunto | Documentação oficial |
|---|---|
| Visão geral e fluxo completo da instalação IPI Bare Metal | [Installation overview](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites) |
| Pré-requisitos de instalação | [Verify bare metal IPI prerequisites](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-verify_bare_metal_ipi_prerequisites_intro_verify_bare_metal_ipi_prerequisites) |
| Procedimento de instalação IPI | [Install a bare metal IPI cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-install_a_bare_metal_ipi_cluster_intro_install_a_bare_metal_ipi_cluster) |
| Preparação do provisioner | [Preparing the provisioner node for OpenShift Container Platform installation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-preparing_the_provisioner_node_for_openshift_install_install_a_bare_metal_ipi_cluster) |
| Configuração das bridges e redes | [Configuring networking](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_networking_install_a_bare_metal_ipi_cluster) |
| Configuração do inventário de servidores | [Configuring the install-config.yaml file](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_the_install_config_file_install_a_bare_metal_ipi_cluster) |
| Gerenciamento de hardware por IPMI | [IPMI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipmi) |
| Endereçamento BMC para Dell iDRAC | [BMC addressing for Dell iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-bmc_addressing_for_dell_idrac_install_a_bare_metal_ipi_cluster) |
| Redfish com inicialização pela rede | [Redfish network boot for iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_network_boot_for_idrac) |
| Redfish Virtual Media em servidores Dell | [Redfish virtual media for Dell iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_dell_idrac) |
| Arquitetura do Bare Metal Operator e BareMetalHost | [Bare Metal Operator architecture](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-bmo_bare_metal_operator_architecture_configure_bare_metal_post_installation) |
| Execução do instalador bare metal | [Deploying the cluster via the OpenShift Container Platform installer](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-deploying_the_cluster_via_the_openshift_installer_install_a_bare_metal_ipi_cluster) |
| Diagnóstico da máquina virtual de bootstrap | [Troubleshooting bootstrap VM issues](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_troubleshooting_bootstrap_vm_troubleshoot_bare_metal_ipi_installation) |
| Diagnóstico do boot dos servidores físicos e Ironic | [Bootstrap VM cannot boot up the cluster nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_troubleshooting_bootstrap_vm_cannot_boot_troubleshoot_bare_metal_ipi_installation) |
| Planejamento da instalação para OpenShift Virtualization | [Bare-metal cluster installation requirements for OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_prepare_to_install_on_bare_metal) |

---

# Fase 2 — Bare Metal e instalação do Management Cluster

## Aula 3 — Arquitetura de rede para instalação IPI Bare Metal no OpenShift 4.22

**Versão de referência — Red Hat OpenShift Container Platform 4.22**

---

# 1. Introdução

Na aula anterior, estudamos a arquitetura de instalação IPI Bare Metal e compreendemos as responsabilidades do provisioner, da Bootstrap VM, do Ironic, do Bare Metal Operator e dos controladores BMC.

Agora vamos aprofundar uma das etapas mais importantes da implantação de uma infraestrutura física OpenShift — o planejamento e a configuração das redes.

Para quem possui experiência com OpenShift instalado via IPI em VMware, existe uma mudança significativa de responsabilidade.

No VMware, normalmente recebemos uma infraestrutura previamente configurada contendo:

- Distributed Virtual Switches (vDS).
- Port Groups.
- VLANs.
- Uplinks redundantes.
- Configurações de NIC Teaming.
- Conectividade com o armazenamento.
- Políticas de MTU.
- Redes de gerenciamento.
- Redes de vMotion.

Ao instalar OpenShift diretamente sobre servidores físicos, precisamos compreender como essas responsabilidades serão distribuídas entre os switches físicos, as interfaces dos servidores, o RHCOS, o NetworkManager, o NMState, o Open vSwitch e o OVN-Kubernetes.

Além disso, o processo de instalação bare metal possui dependências específicas de rede que precisam funcionar antes mesmo de o OpenShift estar operacional.

Nesta aula, estudaremos:

- Baremetal Network.
- Provisioning Network.
- Rede de gerenciamento BMC.
- Instalação com e sem Provisioning Network.
- Configuração das interfaces físicas.
- Bridges do provisioner.
- VLANs.
- Bonds.
- LACP.
- NMState.
- MTU.
- Integração com OVN-Kubernetes.
- Planejamento de rede para OpenShift Virtualization.
- Troubleshooting das diferentes etapas de inicialização.

O objetivo é construir uma arquitetura de rede adequada para um Management Cluster que posteriormente hospedará múltiplos Hosted Clusters.

---

# 2. Visão geral da arquitetura de rede

A documentação do OpenShift 4.22 estabelece duas redes principais utilizadas na instalação IPI Bare Metal:

- Uma rede roteável denominada `baremetal`.
- Uma rede opcional, não roteável, denominada `provisioning`.

Precisamos considerar também a conectividade com as interfaces de gerenciamento out-of-band dos servidores.

Além dessas redes, nossa arquitetura de produção poderá apresentar redes adicionais destinadas ao armazenamento, à mobilidade das máquinas virtuais e à conectividade dos Hosted Clusters.

## 2.1. Arquitetura física de referência

```mermaid
flowchart TB

    subgraph EXTERNAL["Infraestrutura corporativa"]
        DNS["DNS"]
        NTP["NTP"]
        REG["Registries"]
        ADMIN["Administração"]
        INTERNET["Internet ou Mirror Registry"]
    end

    subgraph NETWORK["Infraestrutura de rede"]

        BM["VLAN 10<br/>Baremetal Network"]

        PN["VLAN 20<br/>Provisioning Network"]

        BMCNET["VLAN 30<br/>BMC / Out-of-Band"]

        STG["VLAN 40<br/>Storage"]

        MIG["VLAN 50<br/>Live Migration"]

        VMNET["VLAN 60<br/>Redes das VMs"]

    end

    subgraph PROV["Provisioner RHEL"]

        BRBM["Bridge baremetal"]

        BRPN["Bridge provisioning"]

        BOOT["Bootstrap VM"]

        BOOT --> BRBM
        BOOT --> BRPN

    end

    subgraph HOST["Servidor físico OpenShift"]

        BMC["BMC"]

        PXE["NIC de provisionamento"]

        BOND0["bond0<br/>Rede principal"]

        BOND1["bond1<br/>Redes adicionais"]

        RHCOS["RHCOS"]

        BOND0 --> RHCOS
        BOND1 --> RHCOS

    end

    EXTERNAL --> BM

    BM --> BRBM
    PN --> BRPN

    BM --> BOND0
    PN --> PXE
    BMCNET --> BMC

    STG --> BOND1
    MIG --> BOND1
    VMNET --> BOND1

    BM <-->|"Roteamento administrativo"| BMCNET

    style BM fill:#bbdefb,stroke:#1565c0,color:#111
    style PN fill:#ffe0b2,stroke:#ef6c00,color:#111
    style BMCNET fill:#e1bee7,stroke:#7b1fa2,color:#111
    style STG fill:#c8e6c9,stroke:#2e7d32,color:#111
    style MIG fill:#fff9c4,stroke:#f9a825,color:#111
    style VMNET fill:#b2dfdb,stroke:#00695c,color:#111
```

As VLANs e os endereçamentos utilizados nesta aula representam uma proposta de arquitetura. A Red Hat não exige que todas essas funções possuam VLANs ou interfaces físicas dedicadas.

Precisamos distinguir os requisitos da instalação das decisões adicionais de engenharia para produção.

📖 [Network requirements — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_verify_bare_metal_ipi_prerequisites)

---

# 3. Identificando todas as redes da plataforma

Antes de entrarmos nos detalhes, vamos organizar as diferentes redes que existirão ao longo do projeto.

| Rede | Finalidade | Necessária para IPI? | Roteabilidade |
|---|---|---|---|
| Baremetal Network | Rede operacional dos nodes | Sim | Roteável |
| Provisioning Network | Provisionamento dos servidores físicos | Conforme estratégia de boot | Não roteável no modelo documentado |
| BMC Network | Gerenciamento físico | Necessária para o fluxo de gerenciamento por BMC | Conforme desenho de gerenciamento |
| Storage Network | Acesso aos volumes e armazenamento | Conforme solução | Conforme arquitetura |
| Migration Network | Migração de VMs | Rede dedicada opcional | Conforme arquitetura |
| Management Cluster Pod Network | Comunicação entre pods | Sim | Administrada pelo CNI |
| Management Cluster Service Network | Serviços internos | Sim | Administrada pelo cluster |
| VM Network | Conectividade das máquinas virtuais | Conforme configuração das VMs | Conforme arquitetura |
| Hosted Cluster Pod Network | Pods dos Hosted Clusters | Posteriormente | Administrada pelo CNI do Hosted Cluster |
| Hosted Cluster Service Network | Services dos Hosted Clusters | Posteriormente | Administrada pelo Hosted Cluster |

Nesta aula, concentraremos nossos estudos principalmente nas redes que precisam estar disponíveis para instalar corretamente o Management Cluster.

As redes adicionais de virtualização serão aprofundadas durante as Fases 3 e 5.

---

# 4. Baremetal Network

## 4.1. O que é a Baremetal Network?

A `baremetal network` é a rede roteável utilizada pelos servidores físicos que formarão o cluster OpenShift.

Ela fornece a conectividade operacional principal dos hosts.

Podemos associar essa rede, funcionalmente, à rede de infraestrutura em que as VMs masters e workers estavam conectadas no ambiente VMware.

Entretanto, no bare metal, precisamos configurar diretamente as interfaces físicas e os elementos de rede associados.

```mermaid
flowchart TB

    subgraph BM["Baremetal Network — 192.168.10.0/24"]

        API["API VIP<br/>192.168.10.5"]

        INGRESS["Ingress VIP<br/>192.168.10.6"]

        PROV["Provisioner<br/>192.168.10.7"]

        BOOT["Bootstrap VM<br/>192.168.10.8"]

        M1["Master 01<br/>192.168.10.11"]

        M2["Master 02<br/>192.168.10.12"]

        M3["Master 03<br/>192.168.10.13"]

        W1["Worker 01<br/>192.168.10.21"]

        W2["Worker 02<br/>192.168.10.22"]

        W3["Worker 03<br/>192.168.10.23"]

    end

    GW["Gateway<br/>192.168.10.1"]

    DNS["DNS corporativo"]

    NTP["NTP corporativo"]

    REG["Registries"]

    GW --> BM

    GW --> DNS
    GW --> NTP
    GW --> REG

    style BM fill:#e3f2fd,stroke:#1565c0,color:#111
```

## 4.2. Responsabilidades da Baremetal Network

Essa rede participa de diferentes etapas do ciclo de vida do cluster:

### Durante a instalação

- Acesso aos serviços necessários ao bootstrap.
- Comunicação operacional da Bootstrap VM.
- Inicialização dos control plane nodes.
- Comunicação entre os servidores físicos.
- Acesso aos serviços de DNS e NTP.
- Acesso aos registries ou ao mirror registry.
- Disponibilização dos endpoints administrativos.

### Após a instalação

- Comunicação entre os nodes.
- Acesso à API do Management Cluster.
- Disponibilização dos serviços de infraestrutura.
- Comunicação necessária ao funcionamento do CNI.
- Acesso aos endpoints externos.
- Comunicação com as interfaces BMC quando configuradas por meio dessa rede.
- Transporte dos fluxos relacionados à infraestrutura OpenShift.

---

## 4.3. Relação com machineNetwork

No arquivo `install-config.yaml`, a rede das máquinas é representada pela configuração:

```yaml
networking:
  networkType: OVNKubernetes

  machineNetwork:
    - cidr: 192.168.10.0/24
```

O parâmetro `machineNetwork` identifica o espaço de endereçamento utilizado pelos hosts do cluster.

No nosso cenário:

```text
Master 01: 192.168.10.11
Master 02: 192.168.10.12
Master 03: 192.168.10.13

Worker 01: 192.168.10.21
Worker 02: 192.168.10.22
Worker 03: 192.168.10.23
```

Todos estão inseridos na rede:

```text
192.168.10.0/24
```

Já as redes internas de pods e serviços serão representadas por configurações diferentes.

Exemplo didático:

```yaml
networking:
  networkType: OVNKubernetes

  machineNetwork:
    - cidr: 192.168.10.0/24

  clusterNetwork:
    - cidr: 10.128.0.0/14
      hostPrefix: 23

  serviceNetwork:
    - 172.30.0.0/16
```

| Parâmetro | Rede representada |
|---|---|
| `machineNetwork` | Rede dos servidores |
| `clusterNetwork` | Endereçamento dos pods |
| `serviceNetwork` | Endereçamento dos Services |
| `networkType` | Plugin de rede utilizado |

A seleção dos CIDRs precisa considerar as redes corporativas existentes e o planejamento futuro dos Hosted Clusters.

O exemplo utiliza redes distintas para facilitar a compreensão e evitar conflitos no laboratório.

---

## 4.4. A Baremetal Network precisa possuir acesso à internet?

A documentação de instalação sem provisioning network descreve uma rede baremetal roteável com acesso à internet para o cenário conectado.

Em ambientes desconectados, o desenho deverá fornecer acesso aos serviços e conteúdos necessários por meio da infraestrutura local correspondente.

Isso deverá ser contemplado no planejamento de:

- Mirror registry.
- DNS.
- NTP.
- Certificados.
- Rotas.
- Proxy, quando aplicável.
- Disponibilidade das imagens de instalação.

Não devemos confundir a necessidade de acesso aos conteúdos requeridos pelo instalador com uma obrigação universal de acesso irrestrito à internet.

📖 [Node configuration without the provisioning network — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-node_configuration_without_the_provisioning_network)

---

# 5. Provisioning Network

## 5.1. O que é a Provisioning Network?

A `provisioning network` é uma rede utilizada pelo mecanismo de gerenciamento bare metal para instalar o sistema operacional nos servidores físicos.

Na arquitetura IPI documentada, essa rede é:

- Não roteável.
- Isolada.
- Utilizada para operações de provisionamento.
- Necessária quando o processo utiliza PXE.
- Opcional quando utilizada uma estratégia compatível com Virtual Media.

Uma configuração de referência utiliza:

```text
172.22.0.0/24
```

Essa rede é diferente da rede em que os servidores executarão suas funções permanentes como nodes OpenShift.

```mermaid
flowchart TB

    subgraph PROVISIONING["Provisioning Network — 172.22.0.0/24"]

        PB["Provisioner<br/>Bridge provisioning"]

        BOOT["Bootstrap VM<br/>172.22.0.2"]

        SERVICE["Serviços de provisionamento permanentes<br/>172.22.0.3"]

        DHCP["Faixa DHCP<br/>172.22.0.10 — 172.22.0.100"]

        M1["Master 01<br/>NIC PXE"]

        M2["Master 02<br/>NIC PXE"]

        M3["Master 03<br/>NIC PXE"]

        W1["Worker 01<br/>NIC PXE"]

        W2["Worker 02<br/>NIC PXE"]

        BOOT --> DHCP
        DHCP --> M1
        DHCP --> M2
        DHCP --> M3
        DHCP --> W1
        DHCP --> W2

    end

    style PROVISIONING fill:#fff3e0,stroke:#ef6c00,color:#111
```

---

## 5.2. Por que utilizar uma rede isolada?

Durante o provisionamento PXE, o servidor físico ainda não possui o sistema operacional permanente configurado.

Ele precisa descobrir como inicializar o ambiente de instalação.

No modelo gerenciado, o próprio OpenShift disponibiliza serviços de provisionamento, incluindo DHCP e mecanismos de boot.

Se existir um servidor DHCP não previsto atendendo ao mesmo domínio de broadcast, poderão ocorrer comportamentos como:

- Atribuição de endereço IP incorreto.
- Recebimento de informações inesperadas de boot.
- Inicialização por um servidor PXE diferente.
- Falha na comunicação com o ambiente de provisionamento.
- Instalação interrompida.

A documentação estabelece que uma rede de provisionamento configurada como `Managed` não deve possuir outro servidor DHCP.

Por esse motivo, uma VLAN dedicada e isolada é uma implementação apropriada para esse modelo.

> **Cuidado:** conectar uma provisioning network gerenciada diretamente a uma VLAN corporativa que já possui um serviço DHCP pode comprometer a instalação e interferir em outros equipamentos dessa rede.

---

## 5.3. Fluxo de comunicação durante o boot PXE

Vamos acompanhar a instalação de um servidor físico utilizando a provisioning network.

```mermaid
sequenceDiagram

    autonumber

    participant IR as Ironic

    participant BMC as BMC

    participant NIC as NIC PXE do servidor

    participant DHCP as Ironic dnsmasq

    participant TFTP as Serviço de boot

    participant HTTP as Ironic HTTP Server

    participant IPA as Ironic Python Agent

    IR->>BMC: Solicita inicialização pela rede

    BMC->>NIC: Inicia o servidor

    NIC->>DHCP: Solicita endereço e informações de boot

    DHCP-->>NIC: Entrega IP e informações do servidor TFTP

    NIC->>TFTP: Solicita componentes iniciais de boot

    TFTP-->>NIC: Disponibiliza arquivos de inicialização

    NIC->>HTTP: Solicita sistema de arquivos da imagem Live

    HTTP-->>NIC: Entrega conteúdo da imagem

    NIC->>IPA: Inicializa ambiente temporário

    IPA->>IR: Disponibiliza inventário do hardware

    IR->>IPA: Coordena provisionamento

    IPA->>IPA: Executa coreos-installer
```

A sequência demonstra por que o acesso ao BMC representa apenas o primeiro estágio da instalação.

É perfeitamente possível observar:

```text
BMC acessível:                  Sim
Servidor liga:                 Sim
Boot PXE inicia:               Sim
Endereço DHCP recebido:         Não
Instalação concluída:           Não
```

Nesse caso, devemos investigar a rede de provisionamento e o caminho utilizado pela NIC de boot.

📖 [Installation overview — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites)

---

# 6. Os três modos de Provisioning Network

A documentação do OpenShift 4.22 estabelece três configurações para o parâmetro:

```yaml
platform:
  baremetal:
    provisioningNetwork: Managed
```

Os valores disponíveis são:

- `Managed`
- `Unmanaged`
- `Disabled`

Essa escolha altera significativamente as dependências de infraestrutura.

---

## 6.1. Managed

O modo `Managed` é o padrão documentado.

Nesse modelo, o OpenShift administra os serviços da provisioning network, incluindo DHCP e TFTP.

```mermaid
flowchart TB

    subgraph OCP["Infraestrutura IPI"]

        IR["Ironic"]

        DHCP["DHCP gerenciado"]

        TFTP["TFTP gerenciado"]

        HTTP["HTTP Server"]

        IR --> DHCP
        IR --> TFTP
        IR --> HTTP

    end

    PN["Provisioning Network isolada"]

    DHCP --> PN
    TFTP --> PN
    HTTP --> PN

    PN --> M1["Master 01"]
    PN --> M2["Master 02"]
    PN --> M3["Master 03"]
    PN --> W1["Worker 01"]
```

### Exemplo de configuração

```yaml
platform:
  baremetal:
    provisioningNetwork: Managed

    provisioningNetworkCIDR: 172.22.0.0/24

    provisioningDHCPRange: "172.22.0.10,172.22.0.100"

    bootstrapProvisioningIP: 172.22.0.2

    clusterProvisioningIP: 172.22.0.3
```

### Comportamento esperado

- O processo de instalação administra os serviços de provisionamento.
- A rede deve estar adequadamente isolada.
- Não deve existir outro servidor DHCP concorrente.
- Os servidores físicos precisam alcançar os serviços pela interface destinada ao provisionamento.

Esse é um modelo interessante para ambientes com infraestrutura dedicada e necessidade de controle do ciclo de vida dos servidores.

---

## 6.2. Unmanaged

No modo `Unmanaged`, a provisioning network continua existindo, mas o administrador assume a responsabilidade pela configuração manual do DHCP.

```mermaid
flowchart TB

    DHCP["DHCP administrado externamente"]

    IR["Ironic"]

    PN["Provisioning Network"]

    DHCP --> PN

    IR --> PN

    PN --> M1["Master 01"]

    PN --> M2["Master 02"]

    PN --> W1["Worker 01"]
```

Configuração:

```yaml
platform:
  baremetal:
    provisioningNetwork: Unmanaged

    provisioningNetworkCIDR: 172.22.0.0/24
```

A documentação recomenda Virtual Media nesse cenário, embora PXE continue disponível quando necessário.

### Quando considerar esse modelo?

Como decisão de arquitetura, ele pode ser avaliado quando:

- Existe uma infraestrutura de DHCP corporativa destinada ao provisionamento.
- A administração dos serviços de rede é centralizada em outra equipe.
- É necessário manter controle externo sobre a distribuição de endereços.
- Existe um processo corporativo consolidado de boot via rede.

O DHCP externo precisa fornecer as informações apropriadas ao fluxo escolhido. A simples existência de um servidor DHCP não garante que o PXE funcionará corretamente.

---

## 6.3. Disabled

No modo `Disabled`, a instalação não utiliza uma provisioning network separada.

```yaml
platform:
  baremetal:
    provisioningNetwork: Disabled
```

Nesse cenário de instalação IPI, a documentação exige um método de provisionamento compatível com Virtual Media.

Exemplos:

```text
redfish-virtualmedia://
```

```text
idrac-virtualmedia://
```

A escolha depende do fabricante e da implementação do BMC.

```mermaid
flowchart TB

    subgraph NETWORK["Rede Baremetal roteável"]

        PROV["Provisioner"]

        BOOT["Bootstrap VM"]

        IR["Ironic"]

        M1["Master 01"]

        M2["Master 02"]

        W1["Worker 01"]

    end

    subgraph OOB["Rede de gerenciamento"]

        BMC1["BMC Master 01"]

        BMC2["BMC Master 02"]

        BMC3["BMC Worker 01"]

    end

    BOOT --> IR

    IR --> BMC1
    IR --> BMC2
    IR --> BMC3

    BMC1 --> M1
    BMC2 --> M2
    BMC3 --> W1
```

### Requisitos importantes

A documentação estabelece que:

- O PXE exige provisioning network.
- Sem provisioning network, devem ser utilizados mecanismos de Virtual Media no fluxo IPI.
- Quando utilizado gerenciamento de energia, os BMCs precisam estar acessíveis pela baremetal network.
- Devem ser disponibilizados dois endereços IP na baremetal network para os serviços de provisionamento.

Esse último requisito merece atenção durante a elaboração do inventário de endereços.

Desabilitar a provisioning network não elimina os serviços de provisionamento. A conectividade necessária a esses serviços passa a utilizar a infraestrutura disponível na rede baremetal.

📖 [Deploying with no provisioning network — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-modifying_install_config_for_no_provisioning_network_install_a_bare_metal_ipi_cluster)

📖 [Additional installation configuration parameters — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-additional_install_config_parameters_install_a_bare_metal_ipi_cluster)

---

## 6.4. Comparação consolidada

| Característica | Managed | Unmanaged | Disabled |
|---|---|---|---|
| Provisioning network | Sim | Sim | Não |
| DHCP de provisionamento | Administrado pela plataforma | Administrado externamente | Não utilizado como rede dedicada |
| PXE | Disponível | Disponível | Não |
| Virtual Media | Possível conforme configuração | Recomendado | Necessário no fluxo IPI |
| Interface dedicada ao provisionamento | Prevista no modelo documentado | Prevista no modelo documentado | Dispensada |
| Dependência de compatibilidade Virtual Media | Conforme estratégia | Conforme estratégia | Sim |
| IPs dos serviços de provisionamento | Provisioning network | Provisioning network | Baremetal network |
| Configuração totalmente estática | Provisionamento ainda utiliza dnsmasq no modelo indicado | Requer avaliação específica | Virtual Media permite o fluxo totalmente estático |

---

# 7. Planejamento dos endereços IP de provisionamento

A documentação apresenta parâmetros específicos para identificar os serviços de provisionamento durante e depois da instalação.

## 7.1. bootstrapProvisioningIP

```yaml
bootstrapProvisioningIP: 172.22.0.2
```

Representa o endereço utilizado pela Bootstrap VM para disponibilizar os serviços de provisionamento enquanto os control plane nodes estão sendo implantados.

Por padrão, corresponde ao segundo endereço IP da sub-rede de provisionamento.

## 7.2. clusterProvisioningIP

```yaml
clusterProvisioningIP: 172.22.0.3
```

Representa o endereço utilizado pelos serviços de provisionamento dentro do cluster permanente.

Por padrão, corresponde ao terceiro endereço IP da sub-rede.

## 7.3. provisioningDHCPRange

```yaml
provisioningDHCPRange: "172.22.0.10,172.22.0.100"
```

Define a faixa de endereços utilizada para o provisionamento dos servidores.

## 7.4. provisioningNetworkCIDR

```yaml
provisioningNetworkCIDR: 172.22.0.0/24
```

Identifica o bloco de endereçamento destinado à provisioning network.

### Exemplo consolidado

| Endereço | Finalidade |
|---|---|
| `172.22.0.0` | Identificação da rede |
| `172.22.0.1` | Endereço reservado no projeto para o provisioner |
| `172.22.0.2` | Serviços de provisionamento da Bootstrap VM |
| `172.22.0.3` | Serviços de provisionamento do cluster permanente |
| `172.22.0.10–100` | Faixa DHCP de provisionamento |
| `172.22.0.101–254` | Disponibilidade adicional conforme planejamento |
| `172.22.0.255` | Broadcast da sub-rede IPv4 |

O endereço `.1` é uma escolha do exemplo, sem implicar a necessidade de um gateway nessa rede isolada.

---

## 7.5. O que muda durante o pivot?

Na aula anterior, estudamos a transferência do gerenciamento da Bootstrap VM para o control plane definitivo.

Essa mudança também possui consequências para a rede.

### Durante o bootstrap

```mermaid
flowchart LR

    HOST["Servidor físico"]

    BOOT["Bootstrap VM<br/>172.22.0.2"]

    IR["Ironic temporário"]

    HOST <--> BOOT

    BOOT --> IR
```

### Após a transferência do gerenciamento

```mermaid
flowchart LR

    HOST["Servidor físico ou novo worker"]

    CLUSTER["Serviços permanentes<br/>172.22.0.3"]

    IR["Ironic do Management Cluster"]

    HOST <--> CLUSTER

    CLUSTER --> IR
```

Os serviços permanentes precisam possuir conectividade adequada para continuar as operações de gerenciamento bare metal.

Por isso, uma instalação que provisiona corretamente os masters, mas apresenta problemas posteriores na instalação dos workers, pode exigir investigação da conectividade disponível após a transferência de controle.

---

# 8. A rede de gerenciamento BMC

## 8.1. O que é uma rede out-of-band?

A rede out-of-band (OOB) permite administrar os servidores físicos por meio dos seus controladores BMC.

Ela fornece uma perspectiva de gerenciamento independente da conectividade operacional do servidor.

```mermaid
flowchart TB

    subgraph SERVER["Servidor físico"]

        BMC["BMC<br/>192.168.100.11"]

        subgraph OS["Sistema operacional"]

            NIC1["Interface principal<br/>192.168.10.11"]

            NIC2["Interface de provisionamento"]

            RHCOS["RHCOS"]

            NIC1 --> RHCOS
            NIC2 --> RHCOS

        end

        BMC --> HW["Controle administrativo do hardware"]

    end

    OOB["Rede de gerenciamento"] --> BMC

    BM["Baremetal Network"] --> NIC1

    PN["Provisioning Network"] --> NIC2
```

Um servidor pode apresentar:

```text
Sistema operacional: Desligado
Interface operacional: Indisponível
API do OpenShift: Inacessível
BMC: Acessível
```

Essa independência permite realizar operações físicas mesmo quando o servidor apresenta problemas no sistema operacional ou ainda não foi instalado.

---

## 8.2. A comunicação com o BMC é bidirecional?

Essa é uma questão especialmente importante no planejamento de firewall.

Normalmente, a equipe de infraestrutura considera o seguinte fluxo:

```text
Provisioner → BMC
```

Entretanto, a documentação do IPI Bare Metal 4.22 identifica também requisitos de acesso no sentido contrário.

O endereço de gerenciamento out-of-band deve possuir acesso à porta `6180` no provisioner e nos control plane nodes do OpenShift.

Para instalações utilizando Virtual Media, como Redfish, a documentação também estabelece a necessidade da porta TLS `6183`.

```mermaid
sequenceDiagram

    participant I as Infraestrutura de provisionamento

    participant B as BMC

    participant P as Provisioner

    participant M as Control Plane Nodes

    I->>B: Operações administrativas pelo protocolo BMC

    B->>P: Acesso aos serviços de provisionamento

    B->>M: Acesso aos serviços permanentes

    Note over B,M: Portas documentadas 6180 e 6183 TLS para Virtual Media
```

### Matriz parcial de comunicação

| Origem | Destino | Porta | Finalidade |
|---|---|---:|---|
| Infraestrutura de provisionamento | BMC IPMI | 623 | Gerenciamento IPMI |
| Infraestrutura de provisionamento | BMC Redfish | Conforme endpoint HTTPS | Gerenciamento Redfish |
| Rede BMC | Provisioner | 6180 | Acesso aos serviços de provisionamento |
| Rede BMC | Control plane nodes | 6180 | Comunicação com serviços de provisionamento |
| Rede BMC | Infraestrutura de provisionamento | 6183 | TLS para Virtual Media |

A tabela destaca os fluxos relacionados ao gerenciamento físico. Ela não representa a matriz completa de firewall do OpenShift.

> **Erro de projeto que devemos evitar:** liberar o acesso administrativo ao iDRAC ou iLO e bloquear o caminho necessário para o BMC obter os conteúdos disponibilizados pela infraestrutura de provisionamento.

📖 [Port access for the out-of-band management IP address — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_out_of_band_verify_bare_metal_ipi_prerequisites)

---

## 8.3. Dependência da rede BMC após a instalação

Na futura arquitetura com OpenShift Virtualization, a comunicação com os BMCs também será importante para mecanismos de recuperação de falhas físicas.

O Fence Agents Remediation (FAR), por exemplo, exige uma interface de gerenciamento acessível pela rede dos pods Kubernetes.

Em ambientes hiperconvergentes, a documentação do OpenShift Virtualization 4.22 estabelece a utilização desse mecanismo de remediação.

Portanto, precisamos considerar três perspectivas de acesso:

```mermaid
flowchart TB

    PROV["Provisioner e Bootstrap VM"]

    IRONIC["Ironic permanente"]

    FAR["Fence Agents Remediation"]

    FIREWALL["Firewall administrativo"]

    BMC["Rede BMC"]

    PROV --> FIREWALL

    IRONIC --> FIREWALL

    FAR --> FIREWALL

    FIREWALL --> BMC
```

O acesso deve ser planejado de forma restrita às origens e aos serviços autorizados.

📖 [Node remediation strategies for OpenShift Virtualization — OpenShift Virtualization 4.22](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_node_remediation_strategies)

---

# 9. Configuração das interfaces físicas dos servidores

A documentação do IPI Bare Metal 4.22 apresenta requisitos específicos para a associação das NICs às redes de instalação.

## 9.1. Cenário com Provisioning Network

No exemplo documentado:

| Interface | Rede | PXE | Ordem de boot |
|---|---|---|---:|
| NIC1 | Provisioning | Habilitado | 1 |
| NIC2 | Baremetal | Desabilitado nos nodes do cluster | 2 |

A documentação orienta habilitar PXE na interface utilizada para provisionamento e desabilitá-lo nas demais interfaces dos control plane e worker nodes.

Também alerta que inconsistências entre os nodes podem causar falhas na instalação.

```mermaid
flowchart LR

    subgraph SERVER["Servidor OpenShift"]

        NIC1["NIC1<br/>eno1<br/>PXE habilitado"]

        NIC2["NIC2<br/>eno2<br/>PXE desabilitado"]

        BMC["BMC"]

    end

    NIC1 --> PN["VLAN 20<br/>Provisioning"]

    NIC2 --> BM["VLAN 10<br/>Baremetal"]

    BMC --> OOB["VLAN 30<br/>Gerenciamento"]
```

A NIC destinada à baremetal network pode variar de posição, desde que não seja a interface selecionada para a provisioning network.

O procedimento básico documentado concentra-se nas duas interfaces principais de instalação, embora o servidor possa possuir interfaces adicionais.

Essas interfaces adicionais podem ser utilizadas nos desenhos mais avançados de rede.

📖 [Configuring NICs — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_nics)

📖 [Node configuration when using the provisioning network — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-node_configuration_when_using_the_provisioning_network)

---

## 9.2. Cenário sem Provisioning Network

A documentação estabelece que o processo de instalação sem provisioning network pode utilizar uma única NIC operacional no servidor.

```mermaid
flowchart LR

    subgraph SERVER["Servidor OpenShift"]

        NIC1["NIC operacional"]

        BMC["BMC com Virtual Media"]

    end

    NIC1 --> BM["Baremetal Network"]

    BMC --> OOB["Rede de gerenciamento"]
```

Isso representa o requisito funcional básico do fluxo.

Para nossa futura arquitetura de produção, ainda consideraremos a utilização de interfaces redundantes e bonds.

---

## 9.3. O papel do bootMACAddress

No inventário do `install-config.yaml`, cada servidor pode ser identificado por meio do endereço MAC associado ao boot.

```yaml
hosts:
  - name: mgmt-master-01
    role: master

    bmc:
      address: ipmi://192.168.100.11:623
      username: "<usuario>"
      password: "<senha>"

    bootMACAddress: "00:11:22:33:44:01"
```

A documentação orienta utilizar `bootMACAddress` para permitir ao Ironic identificar a interface relevante em versões a partir do OpenShift 4.9, em substituição à dependência do nome da interface fornecido por `provisioningNetworkInterface`.

Essa característica é importante quando o parque possui equipamentos cujas interfaces possuem nomes diferentes.

Exemplo:

| Servidor | Interface Linux | MAC de boot |
|---|---|---|
| Master 01 | `eno1` | `00:11:22:33:44:01` |
| Master 02 | `ens1f0` | `00:11:22:33:44:02` |
| Master 03 | `enp65s0f0` | `00:11:22:33:44:03` |

O endereço MAC ajuda a correlacionar o inventário físico com a interface utilizada durante o provisionamento.

Mesmo assim, a padronização do cabeamento e da associação das interfaces continua sendo extremamente importante.

---

# 10. Bridges do provisioner

O provisioner executa uma máquina virtual de bootstrap utilizando KVM e libvirt.

Essa VM precisa possuir conectividade com as redes envolvidas na instalação.

Para isso, a documentação apresenta a criação de bridges Linux no provisioner.

## 10.1. Arquitetura com duas bridges

```mermaid
flowchart TB

    subgraph PROV["Provisioner RHEL 9.8"]

        subgraph BOOT["Bootstrap VM"]

            VNIC1["Interface virtual 01"]

            VNIC2["Interface virtual 02"]

        end

        BRBM["Linux Bridge<br/>baremetal"]

        BRPN["Linux Bridge<br/>provisioning"]

        NIC1["Interface física<br/>eno1"]

        NIC2["Interface física<br/>eno2"]

        VNIC1 --> BRBM

        VNIC2 --> BRPN

        BRBM --> NIC1

        BRPN --> NIC2

    end

    NIC1 --> BM["Baremetal Network"]

    NIC2 --> PN["Provisioning Network"]

    style BRBM fill:#bbdefb,stroke:#1565c0,color:#111
    style BRPN fill:#ffe0b2,stroke:#ef6c00,color:#111
```

Essas bridges permitem conectar as interfaces virtuais da Bootstrap VM às redes físicas correspondentes.

Na comparação com VMware, você pode imaginar funcionalmente uma VM com duas vNICs conectadas a dois Port Groups distintos.

---

## 10.2. Parâmetros do instalador

A documentação apresenta os parâmetros:

```yaml
platform:
  baremetal:
    externalBridge: baremetal
    provisioningBridge: provisioning
```

| Parâmetro | Finalidade |
|---|---|
| `externalBridge` | Nome da bridge conectada à baremetal network |
| `provisioningBridge` | Nome da bridge conectada à provisioning network |

Os nomes padrão documentados são `baremetal` e `provisioning`.

---

## 10.3. Exemplo de configuração NMState da bridge baremetal

Considere uma interface física `eno1` conectada à rede operacional.

O exemplo abaixo adapta a estrutura apresentada pela documentação para uma bridge com endereço dinâmico.

```yaml
interfaces:
  - name: eno1
    type: ethernet
    state: up
    ipv4:
      enabled: false
    ipv6:
      enabled: false

  - name: baremetal
    type: linux-bridge
    state: up

    ipv4:
      enabled: true
      dhcp: true

    bridge:
      options:
        stp:
          enabled: false

      port:
        - name: eno1
```

### O que está acontecendo?

A interface física participa da bridge `baremetal`.

A configuração de endereçamento IP está associada à bridge, enquanto a interface Ethernet funciona como porta dessa estrutura.

```text
Endereço IP
    │
    ▼
Bridge baremetal
    │
    ▼
Interface eno1
    │
    ▼
Switch físico
```

## 10.4. Verificando as bridges

No provisioner:

```bash
sudo nmcli con show
```

Exemplo de resultado:

```text
NAME             TYPE       DEVICE
baremetal        bridge     baremetal
provisioning     bridge     provisioning
Wired connection ethernet   eno1
Wired connection ethernet   eno2
```

Outras consultas úteis para inspeção:

```bash
ip -br address
```

```bash
ip -br link
```

```bash
ip route
```

```bash
nmstatectl show
```

O objetivo é verificar se:

- As bridges existem.
- As portas físicas estão associadas corretamente.
- Os endereços foram configurados na interface apropriada.
- A rota padrão utiliza o caminho esperado.
- A rede de provisionamento permanece isolada.

> **Cuidado:** alterações de bridges podem interromper a própria sessão SSH utilizada para administrar o provisioner. Planeje acesso alternativo ao console antes de aplicar mudanças na interface de gerenciamento.

A documentação também descreve mecanismos de rollback do NMState para alterações de conectividade.

📖 [Configuring networking — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_networking_install_a_bare_metal_ipi_cluster)

---

# 11. VLANs na arquitetura IPI Bare Metal

## 11.1. Separação lógica das redes

Em um datacenter corporativo, normalmente queremos separar os diferentes tipos de tráfego.

Um exemplo de planejamento seria:

| VLAN | Nome | Sub-rede | Finalidade |
|---:|---|---|---|
| 10 | OCP-BAREMETAL | `192.168.10.0/24` | Rede principal |
| 20 | OCP-PROVISIONING | `172.22.0.0/24` | Provisionamento físico |
| 30 | OCP-BMC | `192.168.100.0/24` | Gerenciamento físico |
| 40 | OCP-STORAGE | `192.168.40.0/24` | Acesso ao armazenamento |
| 50 | OCP-MIGRATION | `192.168.50.0/24` | Mobilidade das VMs |
| 60 | HCP-PROD | `192.168.60.0/24` | Rede externa de VMs de produção |
| 70 | HCP-HML | `192.168.70.0/24` | Rede externa de VMs de homologação |
| 80 | HCP-DEV | `192.168.80.0/24` | Rede externa de VMs de desenvolvimento |

Essa separação é uma proposta de projeto.

A definição final deve considerar os requisitos de segurança, roteamento, capacidade física e conectividade das aplicações.

---

## 11.2. Portas Access e Trunk

Existem duas maneiras comuns de disponibilizar uma VLAN a uma interface física.

### Access — Tráfego sem tag na interface do servidor

```mermaid
flowchart LR

    SW["Switch<br/>Porta Access VLAN 20"]

    NIC["Interface eno1"]

    OS["Servidor físico"]

    SW -->|"Frames sem tag"| NIC

    NIC --> OS
```

Nesse modelo, a classificação da VLAN é realizada pelo switch.

O servidor recebe o tráfego sem precisar criar uma subinterface VLAN para aquela rede.

### Trunk — Múltiplas VLANs identificadas por tags

```mermaid
flowchart LR

    SW["Switch<br/>Trunk 40, 50 e 60"]

    NIC["Interface física ou bond"]

    V40["VLAN 40<br/>Storage"]

    V50["VLAN 50<br/>Migração"]

    V60["VLAN 60<br/>VMs"]

    SW -->|"802.1Q"| NIC

    NIC --> V40
    NIC --> V50
    NIC --> V60
```

O servidor precisa possuir a configuração apropriada para interpretar as VLANs utilizadas.

A documentação de configuração de interfaces do IPI Bare Metal permite utilizar o NMState para configurar VLANs e outros recursos de rede.

---

## 11.3. Qual modelo utilizar para a Provisioning Network?

Para o modelo de referência com provisioning network gerenciada e PXE, adotaria uma interface física conectada a uma rede isolada e nativa, com tráfego sem tag apresentado ao servidor.

A documentação referente à habilitação da provisioning network identifica a necessidade de isolamento da rede física nativa sem tag.

```text
Switch físico
    │
    │ Access VLAN 20
    │
    ▼
NIC de provisionamento
    │
    ▼
Firmware PXE
    │
    ▼
Ambiente Live
```

A vantagem operacional está na redução das dependências durante a inicialização.

O processo ocorre antes de o sistema operacional definitivo conseguir executar as configurações declarativas de rede.

Portanto, não devemos presumir que uma subinterface VLAN definida posteriormente no RHCOS resolverá uma falha de conectividade do firmware PXE.

📖 [Enabling a provisioning network after installation — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-enabling_a_provisioning_network_after_installation_configure_bare_metal_post_installation)

---

## 11.4. Exemplo de configuração de VLAN com NMState

Considere uma interface `eno3` que receberá tráfego da VLAN 40.

```yaml
interfaces:
  - name: eno3
    type: ethernet
    state: up

    ipv4:
      enabled: false

    ipv6:
      enabled: false

  - name: eno3.40
    type: vlan
    state: up

    vlan:
      base-iface: eno3
      id: 40

    ipv4:
      enabled: true
      dhcp: false

      address:
        - ip: 192.168.40.21
          prefix-length: 24
```

### Explicação

| Campo | Finalidade |
|---|---|
| `name: eno3.40` | Nome da interface lógica |
| `type: vlan` | Tipo de interface |
| `base-iface: eno3` | Interface física utilizada como base |
| `id: 40` | Identificador VLAN |
| `192.168.40.21` | Endereço do servidor nessa rede |
| `prefix-length: 24` | Máscara equivalente a `/24` |

Esse exemplo demonstra uma configuração de interface destinada ao armazenamento.

Não configuramos uma segunda rota padrão nessa interface. Rotas adicionais devem ser planejadas conforme a necessidade de alcançar outras redes pelo caminho de storage.

📖 [Example: VLAN interface node network configuration policy — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_example_vlan_nncp)

---

# 12. Bonds — Redundância das interfaces físicas

O bonding permite agrupar interfaces de rede físicas em uma interface lógica.

Em uma infraestrutura bare metal que executará dezenas ou centenas de máquinas virtuais, uma falha de NIC, cabo ou porta de switch pode afetar simultaneamente diversos Hosted Clusters.

Por isso, o planejamento de redundância física torna-se particularmente importante.

## 12.1. Arquitetura básica

```mermaid
flowchart TB

    subgraph SERVER["Servidor Bare Metal"]

        OCP["RHCOS / OpenShift"]

        BOND["bond0"]

        N1["eno1<br/>25 GbE"]

        N2["eno2<br/>25 GbE"]

        OCP --> BOND

        BOND --> N1

        BOND --> N2

    end

    N1 --> S1["Switch A"]

    N2 --> S2["Switch B"]

    S1 --> NET["Rede corporativa"]

    S2 --> NET

    style BOND fill:#bbdefb,stroke:#1565c0,color:#111
```

O sistema operacional utiliza a interface lógica `bond0`.

As interfaces físicas fornecem os caminhos de comunicação associados ao bond.

---

## 12.2. Modos de bonding suportados pelo OpenShift Virtualization

A documentação do OpenShift 4.22 referente à configuração de NICs de duas portas estabelece que o OpenShift Virtualization suporta os seguintes modos:

| Mode | Nome | Característica funcional |
|---:|---|---|
| 1 | `active-backup` | Redundância com uma interface ativa |
| 2 | `balance-xor` | Distribuição por política de seleção de enlaces |
| 4 | `802.3ad` | Agregação dinâmica utilizando LACP |

Essa restrição precisa ser considerada desde o projeto de instalação do Management Cluster.

Não devemos selecionar arbitrariamente um modo disponível no sistema operacional sem assegurar sua compatibilidade com a plataforma de virtualização.

📖 [Configuring host network interfaces for dual-port NIC — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_dual_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)

---

# 13. Bond mode 1 — Active-backup

No modo `active-backup`, uma interface é utilizada como caminho ativo e outra permanece disponível para assumir a comunicação em caso de falha do enlace principal.

## 13.1. Operação normal

```mermaid
flowchart TB

    BOND["bond0<br/>192.168.10.21"]

    N1["eno1<br/>Ativa"]

    N2["eno2<br/>Backup"]

    SW1["Switch A"]

    SW2["Switch B"]

    BOND --> N1

    BOND -.-> N2

    N1 --> SW1

    N2 -.-> SW2

    style N1 fill:#c8e6c9,stroke:#2e7d32,color:#111
    style N2 fill:#eeeeee,stroke:#616161,color:#111
```

## 13.2. Após perda do enlace ativo

```mermaid
flowchart TB

    BOND["bond0<br/>192.168.10.21"]

    N1["eno1<br/>Falha"]

    N2["eno2<br/>Nova interface ativa"]

    SW1["Switch A"]

    SW2["Switch B"]

    BOND -.-> N1

    BOND --> N2

    N1 -.-> SW1

    N2 --> SW2

    style N1 fill:#ffcdd2,stroke:#c62828,color:#111
    style N2 fill:#c8e6c9,stroke:#2e7d32,color:#111
```

### Características

- Implementação relativamente simples.
- Redundância de interfaces.
- Possibilidade de utilizar switches físicos distintos, respeitando a topologia de rede.
- Ausência de necessidade de negociação LACP.
- Capacidade ativa normalmente limitada à interface em utilização.

Considerando duas interfaces de 25 GbE:

```text
Capacidade nominal da interface ativa: 25 Gb/s
Capacidade nominal da interface reserva: 25 Gb/s
```

A finalidade principal nesse modelo é a redundância.

---

## 13.3. Exemplo NMState de bond active-backup

O exemplo abaixo adapta a estrutura de bonding apresentada pela documentação para duas interfaces Ethernet físicas convencionais.

```yaml
interfaces:
  - name: eno1
    type: ethernet
    state: up

    ipv4:
      enabled: false

    ipv6:
      enabled: false

  - name: eno2
    type: ethernet
    state: up

    ipv4:
      enabled: false

    ipv6:
      enabled: false

  - name: bond0
    type: bond
    state: up

    link-aggregation:
      mode: active-backup

      options:
        primary: eno1

      port:
        - eno1
        - eno2

    ipv4:
      enabled: true
      dhcp: false

      address:
        - ip: 192.168.10.21
          prefix-length: 24

    ipv6:
      enabled: false

dns-resolver:
  config:
    server:
      - 192.168.10.2
      - 192.168.10.3

routes:
  config:
    - destination: 0.0.0.0/0
      next-hop-address: 192.168.10.1
      next-hop-interface: bond0
      table-id: 254
```

### O que está sendo configurado?

| Elemento | Configuração |
|---|---|
| Interface lógica | `bond0` |
| Interfaces participantes | `eno1` e `eno2` |
| Modo | `active-backup` |
| Interface preferencial | `eno1` |
| IP | `192.168.10.21/24` |
| Gateway | `192.168.10.1` |
| DNS | `192.168.10.2` e `192.168.10.3` |

Esse é um exemplo de estado desejado para uma implantação IPv4.

Antes de utilizá-lo na instalação, devemos validar os nomes das interfaces, o comportamento de detecção de falha, as configurações dos switches e a integração com a rede principal do OpenShift.

---

# 14. Bond mode 4 — 802.3ad e LACP

O modo `802.3ad` permite trabalhar com agregação dinâmica de enlaces por meio de LACP.

Ele é especialmente interessante quando existe necessidade de redundância e distribuição de tráfego por múltiplas interfaces físicas.

```mermaid
flowchart TB

    subgraph NODE["Servidor Bare Metal"]

        BOND["bond0<br/>802.3ad"]

        N1["eno1<br/>25 GbE"]

        N2["eno2<br/>25 GbE"]

        BOND --> N1
        BOND --> N2

    end

    subgraph FABRIC["Infraestrutura de switching compatível"]

        LAG["Agregação lógica LACP"]

        SW1["Switch A"]

        SW2["Switch B"]

        SW1 --> LAG
        SW2 --> LAG

    end

    N1 --> SW1
    N2 --> SW2

    LAG --> NET["Rede de produção"]
```

## 14.1. Cuidados com switches físicos distintos

Em uma implantação utilizando duas portas distribuídas entre switches diferentes, precisamos garantir que a infraestrutura de switching esteja adequadamente configurada para apresentar a agregação compatível com o servidor.

Isso pode envolver tecnologias específicas do fabricante, como mecanismos de agregação multichassis.

A configuração exata do switch não está especificada nas referências de OpenShift utilizadas nesta aula e deverá ser validada com a equipe responsável pela infraestrutura física.

## 14.2. Capacidade agregada

Considere duas interfaces de 25 GbE.

```text
Interface 01: 25 Gb/s
Interface 02: 25 Gb/s
```

A capacidade nominal agregada pode alcançar:

```text
50 Gb/s
```

Isso não garante que uma única conexão ou uma única operação de Live Migration atingirá 50 Gb/s.

O resultado dependerá da distribuição dos fluxos, da política de seleção dos enlaces, da topologia e dos demais componentes da infraestrutura.

## 14.3. Fragmento NMState

```yaml
interfaces:
  - name: bond0
    type: bond
    state: up

    link-aggregation:
      mode: 802.3ad

      port:
        - eno1
        - eno2

    ipv4:
      enabled: true
      dhcp: false

      address:
        - ip: 192.168.10.21
          prefix-length: 24
```

Esse fragmento apresenta a seleção do modo e das interfaces participantes. Uma configuração definitiva poderá precisar incluir opções adicionais de bonding coerentes com a infraestrutura de switching.

---

## 14.4. Comparação dos modos

| Característica | Active-backup | Balance-xor | 802.3ad |
|---|---|---|---|
| Suportado para OpenShift Virtualization 4.22 | Sim | Sim | Sim |
| Redundância de enlaces | Sim | Sim | Sim |
| Agregação de tráfego | Não | Possível | Possível |
| Negociação LACP | Não | Não | Sim |
| Dependência de configuração de agregação no switch | Geralmente menor | Sim, conforme desenho | Sim |
| Complexidade operacional | Menor | Intermediária | Maior |
| Aplicação de referência | Rede administrativa | Agregação estática | Redes com agregação dinâmica |

### Qual modo utilizaríamos no nosso projeto?

Para o laboratório inicial, eu adotaria `active-backup`, por facilitar a compreensão dos fluxos e reduzir as dependências de configuração dos switches.

Para produção, avaliaria `802.3ad` quando houver necessidade comprovada de agregação de capacidade e suporte adequado da infraestrutura física.

Essa é uma decisão de engenharia, sem uma preferência obrigatória da Red Hat entre os três modos suportados.

---

# 15. O desafio de utilizar bonds durante a instalação

Esta é uma das principais diferenças entre o provisionamento de VMs no VMware e a instalação direta em hardware físico.

Durante o boot inicial de um servidor, existem diferentes ambientes de execução.

```mermaid
flowchart LR

    A["Firmware<br/>BIOS ou UEFI"]

    B["PXE ou Virtual Media"]

    C["Ambiente Live"]

    D["RHCOS instalado"]

    E["OpenShift operacional"]

    A --> B --> C --> D --> E
```

Cada etapa possui mecanismos próprios de configuração de rede.

| Etapa | Responsabilidade principal |
|---|---|
| Firmware | Identificação da interface e mecanismo de boot |
| PXE | Descoberta e carregamento do ambiente inicial |
| Virtual Media | Inicialização pela mídia disponibilizada pelo BMC |
| Ambiente Live | Configurações necessárias ao provisionamento |
| RHCOS | Configuração persistente das interfaces |
| OpenShift | Integração com o CNI e demais componentes de rede |

Uma configuração NMState válida para o sistema operacional não garante automaticamente que o firmware consiga inicializar via PXE utilizando aquela mesma topologia.

## 15.1. Exemplo de problema com LACP

Imagine:

```text
eno1 e eno2 configuradas no switch como agregação LACP.

O sistema operacional definitivo ainda não foi instalado.

O servidor inicia pelo firmware PXE utilizando apenas eno1.
```

Dependendo do comportamento do firmware e das configurações do switch, a comunicação inicial poderá não estar disponível enquanto a negociação de agregação não ocorrer.

Essa é uma hipótese de falha que deve ser validada previamente em laboratório.

## 15.2. Desenho que reduz dependências durante o boot

Uma alternativa conservadora é separar a NIC de provisionamento das interfaces que compõem o bond operacional.

```mermaid
flowchart TB

    subgraph HOST["Servidor físico"]

        PXE["eno1<br/>Provisionamento"]

        N1["eno2"]

        N2["eno3"]

        BOND["bond0<br/>Rede operacional"]

        BMC["BMC dedicado"]

        N1 --> BOND
        N2 --> BOND

    end

    PXE --> PN["Provisioning Network"]

    BOND --> BM["Baremetal Network"]

    BMC --> OOB["Rede de gerenciamento"]
```

Essa arquitetura permite:

- Provisionamento por uma interface independente.
- Redundância na rede operacional.
- Diagnóstico separado dos fluxos.
- Menor dependência entre o firmware PXE e a agregação utilizada pelo sistema operacional.

Ela exige interfaces físicas adicionais e precisa ser compatibilizada com o procedimento escolhido de instalação.

Outra alternativa é utilizar Virtual Media e eliminar a dependência de inicialização via PXE, mantendo a necessidade de configurar corretamente a conectividade do ambiente Live.

---

# 16. Utilizando VLANs sobre bonds

Uma arquitetura eficiente de aproveitamento das interfaces físicas consiste em transportar múltiplas VLANs sobre um bond.

Considere um servidor com quatro interfaces de 25 GbE destinadas à operação.

```text
eno1 + eno2 = bond0
eno3 + eno4 = bond1
```

A distribuição poderia ser:

| Interface lógica | Finalidade |
|---|---|
| `bond0` | Rede principal do OpenShift |
| `bond1.40` | Storage |
| `bond1.50` | Live Migration |
| `bond1.60` | Rede externa das VMs de produção |
| `bond1.70` | Rede externa das VMs de homologação |

```mermaid
flowchart TB

    subgraph HOST["Servidor físico"]

        N1["eno1"]
        N2["eno2"]
        N3["eno3"]
        N4["eno4"]

        B0["bond0"]
        B1["bond1"]

        N1 --> B0
        N2 --> B0

        N3 --> B1
        N4 --> B1

        B0 --> MAIN["Rede operacional"]

        B1 --> V40["bond1.40"]

        B1 --> V50["bond1.50"]

        B1 --> V60["bond1.60"]

        B1 --> V70["bond1.70"]

    end

    V40 --> STORAGE["Storage"]

    V50 --> MIG["Migração"]

    V60 --> PROD["VMs Produção"]

    V70 --> HML["VMs Homologação"]
```

## 16.1. Exemplo NMState de VLAN sobre bond

```yaml
interfaces:
  - name: eno3
    type: ethernet
    state: up

    ipv4:
      enabled: false

    ipv6:
      enabled: false

  - name: eno4
    type: ethernet
    state: up

    ipv4:
      enabled: false

    ipv6:
      enabled: false

  - name: bond1
    type: bond
    state: up

    link-aggregation:
      mode: active-backup
      port:
        - eno3
        - eno4

    ipv4:
      enabled: false

    ipv6:
      enabled: false

  - name: bond1.40
    type: vlan
    state: up

    vlan:
      base-iface: bond1
      id: 40

    ipv4:
      enabled: true
      dhcp: false

      address:
        - ip: 192.168.40.21
          prefix-length: 24
```

Esse exemplo combina as estruturas documentadas de configuração de bond e VLAN.

Observe a hierarquia:

```text
Endereço IP 192.168.40.21
            │
            ▼
       VLAN bond1.40
            │
            ▼
          bond1
         /     \
       eno3    eno4
         \     /
       Switches físicos
```

A criação dessa subinterface fornece a conectividade do host naquela VLAN.

A utilização posterior da rede pelas máquinas virtuais ou pelos serviços de migração poderá exigir configurações adicionais específicas do OpenShift Virtualization. A simples criação da VLAN não associa automaticamente esses consumidores à interface.

---

# 17. NMState durante a instalação IPI Bare Metal

O NMState é particularmente importante porque permite definir configurações de rede de forma declarativa.

A documentação do OpenShift 4.22 permite utilizar o campo:

```yaml
networkConfig:
```

Dentro da definição de cada host do `install-config.yaml`.

Esse recurso oferece suporte à configuração de:

- Interfaces físicas.
- Endereços estáticos.
- VLANs.
- VXLANs.
- Bridges.
- Bonds.
- Rotas.
- MTU.
- DNS resolver.

📖 [Configuring host network interfaces — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)

---

## 17.1. Exemplo de host com bond e IP estático

Considere:

| Parâmetro | Valor |
|---|---|
| Hostname | `mgmt-worker-01` |
| BMC | `192.168.100.21` |
| Interface de provisionamento | `eno1` |
| Interfaces operacionais | `eno2` e `eno3` |
| Bond operacional | `bond0` |
| IP operacional | `192.168.10.21/24` |
| Gateway | `192.168.10.1` |
| DNS | `192.168.10.2` e `192.168.10.3` |
| MTU física | 1500 |

Fragmento estrutural do `install-config.yaml`:

```yaml
platform:
  baremetal:

    provisioningNetwork: Managed
    provisioningNetworkCIDR: 172.22.0.0/24

    hosts:
      - name: mgmt-worker-01
        role: worker

        bmc:
          address: ipmi://192.168.100.21:623
          username: "<usuario-bmc>"
          password: "<senha-bmc>"

        bootMACAddress: "00:11:22:33:44:21"

        networkConfig:

          interfaces:
            - name: eno2
              type: ethernet
              state: up
              mtu: 1500

              ipv4:
                enabled: false

              ipv6:
                enabled: false

            - name: eno3
              type: ethernet
              state: up
              mtu: 1500

              ipv4:
                enabled: false

              ipv6:
                enabled: false

            - name: bond0
              type: bond
              state: up
              mtu: 1500

              link-aggregation:
                mode: active-backup

                options:
                  primary: eno2

                port:
                  - eno2
                  - eno3

              ipv4:
                enabled: true
                dhcp: false

                address:
                  - ip: 192.168.10.21
                    prefix-length: 24

              ipv6:
                enabled: false

          dns-resolver:
            config:
              server:
                - 192.168.10.2
                - 192.168.10.3

          routes:
            config:
              - destination: 0.0.0.0/0
                next-hop-address: 192.168.10.1
                next-hop-interface: bond0
                table-id: 254
```

Esse fragmento demonstra uma implantação com provisioning network gerenciada e configuração estática da rede operacional.

A interface de provisionamento não recebeu uma configuração estática no exemplo, pois a documentação orienta utilizar o `dnsmasq` do Ironic quando existe provisioning network.

O YAML é um exemplo de composição das funcionalidades documentadas e ainda precisa ser validado no hardware e na topologia reais.

---

## 17.2. Instalação totalmente estática

A documentação estabelece que uma implantação totalmente estática deve utilizar Virtual Media.

Nesse cenário, a configuração poderá utilizar:

```yaml
platform:
  baremetal:

    provisioningNetwork: Disabled

    apiVIPs:
      - 192.168.10.5

    ingressVIPs:
      - 192.168.10.6

    hosts:
      - name: mgmt-worker-01
        role: worker

        bmc:
          address: idrac-virtualmedia://192.168.100.21/redfish/v1/Systems/System.Embedded.1
          username: "<usuario-bmc>"
          password: "<senha-bmc>"

        bootMACAddress: "00:11:22:33:44:21"

        networkConfig:
          interfaces:
            - name: eno1
              type: ethernet
              state: up

              ipv4:
                enabled: true
                dhcp: false

                address:
                  - ip: 192.168.10.21
                    prefix-length: 24

          dns-resolver:
            config:
              server:
                - 192.168.10.2
                - 192.168.10.3

          routes:
            config:
              - destination: 0.0.0.0/0
                next-hop-address: 192.168.10.1
                next-hop-interface: eno1
```

O fragmento demonstra apenas a configuração de um host.

Uma instalação totalmente estática também precisa considerar os endereços específicos do bootstrap e dos serviços de provisionamento, além da configuração completa do cluster.

### Requisitos adicionais documentados

Para hosts com IP estático:

- Deve existir um registro DNS reverso PTR com hostname válido para cada node.
- A ferramenta NMState deve estar instalada para preparar e validar as configurações.
- A opção `rotate` do DNS resolver não deve ser utilizada, pois a documentação alerta para problemas na resolução da API interna.

---

## 17.3. Como validar a sintaxe do NMState

A documentação recomenda testar a configuração antes de inseri-la no `install-config.yaml`.

Exemplo:

```bash
nmstatectl gc worker-01-network.yaml
```

O arquivo utilizado deve conter o estado de rede NMState:

```yaml
interfaces:
  - name: eno1
    type: ethernet
    state: up
```

O comando `gc` permite gerar configurações a partir do estado informado e ajuda a identificar problemas de estrutura e sintaxe.

Uma particularidade importante é que o instalador não realiza a validação completa da sintaxe YAML interna do NMState.

Isso significa que o arquivo `install-config.yaml` pode ser aceito em uma etapa inicial e ainda assim apresentar falhas quando a configuração de rede precisar ser aplicada.

> **Recomendação operacional:** valide individualmente a configuração NMState de cada perfil de servidor antes de executar o deployment completo. Uma validação sintática bem-sucedida ainda não comprova a conectividade física do ambiente.

---

# 18. Rede do provisioner versus rede dos nodes OpenShift

Uma distinção que pode causar confusão é a existência de bridges durante a preparação do provisioner e de bridges depois que o OpenShift está instalado.

## 18.1. Bridges do provisioner

A documentação utiliza bridges Linux como:

```text
baremetal
provisioning
```

Elas conectam a Bootstrap VM às redes da infraestrutura de instalação.

## 18.2. Bridge br-ex dos nodes OpenShift

No ambiente OpenShift, existe também a bridge externa do Open vSwitch, conhecida como `br-ex`.

A documentação de instalação bare metal apresenta um procedimento específico para substituir a configuração automática dessa bridge utilizando MachineConfig e NMState.

São elementos pertencentes a momentos e ambientes diferentes.

| Interface | Ambiente | Função |
|---|---|---|
| `baremetal` | Provisioner | Conectar a VM de bootstrap à rede operacional |
| `provisioning` | Provisioner | Conectar a VM de bootstrap à rede de provisionamento |
| `bond0` | Host físico | Agregação de interfaces |
| `bond1.40` | Host físico | Subinterface VLAN |
| `br-ex` | Node do OpenShift | Integração externa da infraestrutura OVS |

Uma representação conceitual após a instalação seria:

```mermaid
flowchart TB

    subgraph NODE["Node OpenShift"]

        PODS["Rede de pods"]

        OVN["OVN-Kubernetes"]

        OVS["Open vSwitch"]

        BREX["br-ex"]

        BOND["bond0"]

        NIC1["eno2"]

        NIC2["eno3"]

        PODS --> OVN

        OVN --> OVS

        OVS --> BREX

        BREX --> BOND

        BOND --> NIC1
        BOND --> NIC2

    end

    NIC1 --> SW1["Switch A"]
    NIC2 --> SW2["Switch B"]
```

O diagrama demonstra uma relação funcional possível. A configuração efetiva da bridge dependerá da topologia e das configurações aplicadas na instalação.

Não devemos criar manualmente bridges adicionais sobre a interface principal sem considerar como o OpenShift administra o `br-ex`.

Essa decisão será especialmente relevante quando começarmos a conectar máquinas virtuais a redes externas.

📖 [Install a bare metal IPI cluster — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-install_a_bare_metal_ipi_cluster)

---

# 19. MTU — Maximum Transmission Unit

O planejamento de MTU é um dos pontos mais importantes em uma arquitetura OpenShift que utilizará virtualização e Hosted Control Planes.

Existirão múltiplas camadas de comunicação, algumas delas com encapsulamento adicional.

Um erro nessa configuração pode produzir sintomas difíceis de identificar, especialmente quando comunicações pequenas funcionam e transferências maiores apresentam falhas.

---

## 19.1. MTU física versus MTU do cluster

A documentação do OpenShift 4.22 distingue dois valores principais:

- MTU da interface física de rede.
- MTU da rede do cluster.

O overhead do mecanismo de overlay precisa ser considerado durante esse cálculo.

Para OVN-Kubernetes, a documentação estabelece uma diferença de pelo menos 100 bytes.

\[
MTU_{Cluster} \leq MTU_{Infraestrutura} - 100
\]

### Exemplos

| MTU disponível na infraestrutura | Reserva para OVN-Kubernetes | MTU máxima correspondente da rede do cluster |
|---:|---:|---:|
| 1500 | 100 | 1400 |
| 1600 | 100 | 1500 |
| 2000 | 100 | 1900 |
| 9000 | 100 | 8900 |

A documentação apresenta 8900 como exemplo de otimização para throughput quando a infraestrutura utiliza MTU 9000.

📖 [Optimizing the MTU for your network — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-optimizing_mtu_networking_2)

---

## 19.2. Por que o overhead é necessário?

Considere um pacote originado por um pod.

Na comunicação entre nodes, o mecanismo de overlay precisa transportar o pacote através da infraestrutura subjacente.

```mermaid
flowchart TB

    subgraph PACKET["Pacote transportado pela infraestrutura"]

        OUTER["Espaço para encapsulamento e cabeçalhos"]

        INNER["Pacote da rede de pods"]

    end

    POD["Pod de origem"]

    OVN["OVN-Kubernetes"]

    NIC["NIC física<br/>MTU 1500"]

    POD --> OVN

    OVN --> PACKET

    PACKET --> NIC
```

Em um projeto com MTU física de 1500:

```text
MTU da infraestrutura:       1500 bytes
Reserva para overlay:         100 bytes
MTU da rede de pods:         1400 bytes
```

Os 100 bytes representam a margem documentada para o OVN-Kubernetes no dimensionamento da MTU.

Esse valor não deve ser interpretado como uma medição exata e invariável do cabeçalho presente em cada pacote individual.

---

## 19.3. Como a MTU é definida durante a instalação?

A documentação informa que, durante a instalação, a MTU da rede do cluster é definida automaticamente com base na MTU da interface principal dos nodes.

Em uma infraestrutura com interfaces principais configuradas adequadamente para 1500 bytes, podemos esperar a seleção correspondente ao overhead da rede OVN-Kubernetes.

Caso a infraestrutura apresente características diferentes ou exija uma configuração específica, poderá ser necessário ajustar o planejamento.

📖 [About the cluster MTU — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-nw_cluster_mtu_change_about)

---

## 19.4. O problema de utilizar valores diferentes entre servidores

Considere:

| Servidor | MTU operacional |
|---|---:|
| Master 01 | 9000 |
| Master 02 | 9000 |
| Master 03 | 9000 |
| Worker 01 | 9000 |
| Worker 02 | 9000 |
| Worker 03 | 1500 |

Se uma rede precisa operar entre todos esses nodes, devemos considerar o menor valor disponível no caminho.

O menor MTU do exemplo é:

```text
1500 bytes
```

Aplicando a reserva do OVN-Kubernetes:

```text
1500 - 100 = 1400 bytes
```

Configurar a rede de pods para 8900 bytes, considerando somente os servidores com jumbo frames, criaria incompatibilidade com o servidor que suporta apenas 1500.

A documentação orienta considerar a menor MTU utilizada pelos nodes ao selecionar o valor da rede do cluster.

Além disso, recomenda verificar a MTU máxima suportada pela interface utilizando:

```bash
ip -d link
```

Para uma interface específica:

```bash
ip -d link show eno1
```

Exemplo ilustrativo:

```text
2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP>
    mtu 1500
    minmtu 68
    maxmtu 9700
```

O valor `maxmtu` indica a capacidade aceita pela interface local.

Ele não comprova que todos os switches, enlaces e demais equipamentos do caminho suportem o mesmo tamanho.

📖 [MTU value selection — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-mtu_value_selection_configure_aws_compute_edge_zone_tasks)

---

# 20. MTU em ambientes com OpenShift Virtualization e Hosted Clusters

Nossa arquitetura possui uma característica adicional.

Teremos um cluster OpenShift executando máquinas virtuais que, por sua vez, serão os workers de outros clusters OpenShift.

Dependendo do modelo de conectividade das VMs, poderemos ter múltiplas camadas de rede.

```mermaid
flowchart TB

    subgraph PHYSICAL["Infraestrutura física"]

        NIC["NIC física do servidor"]

        subgraph MGMT["Management Cluster"]

            OVN1["OVN-Kubernetes do Management Cluster"]

            subgraph VM["Worker VM KubeVirt"]

                VNIC["Interface virtual da VM"]

                OVN2["OVN-Kubernetes do Hosted Cluster"]

                POD["Pod da aplicação"]

                POD --> OVN2
                OVN2 --> VNIC
                 
            end

            VNIC --> OVN1

        end

        OVN1 --> NIC

    end
```

A documentação de networking dos Hosted Control Planes permite diferentes configurações para as VMs dos NodePools, incluindo:

- Utilização da rede de pods do Management Cluster.
- Conexão de uma rede externa às VMs por meio de bridge.

Esses modelos podem apresentar diferentes caminhos e diferentes disponibilidades de MTU.

## 20.1. Exemplo conceitual de encapsulamentos sucessivos

Considere uma infraestrutura com MTU física de 1500 bytes.

Após a reserva para o overlay do Management Cluster:

```text
1500 - 100 = 1400
```

Se, em um determinado desenho, a interface de rede do worker virtual efetivamente disponibilizar apenas 1400 bytes ao Hosted Cluster, ainda será necessário considerar o overhead de rede desse Hosted Cluster.

A conta conceitual seria:

```text
1400 - 100 = 1300
```

```mermaid
flowchart TB

    PHYSICAL["Infraestrutura física<br/>1500 bytes"]

    MGMT["Rede OVN do Management Cluster<br/>1400 bytes"]

    VNIC["MTU disponível na VM<br/>Hipótese de 1400 bytes"]

    HCP["Rede OVN do Hosted Cluster<br/>Hipótese de 1300 bytes"]

    PHYSICAL --> MGMT
    MGMT --> VNIC
    VNIC --> HCP
```

> **Importante:** esse cálculo representa uma hipótese de orçamento de encapsulamento. Ele não estabelece que o OpenShift 4.22 configure automaticamente todos os Hosted Clusters KubeVirt com MTU 1300.

O valor efetivo dependerá do caminho utilizado pela interface virtual, da rede escolhida para a VM e da configuração específica de cada camada.

As referências utilizadas nesta aula não apresentam uma fórmula universal de MTU efetiva para todas as combinações de redes HCP sobre OpenShift Virtualization.

## 20.2. Implicação para o planejamento

Ao desenhar a infraestrutura física, devemos avaliar:

- MTU suportada pelas NICs.
- MTU configurada nos bonds.
- MTU das subinterfaces VLAN.
- MTU suportada pelos switches.
- MTU dos caminhos roteados.
- MTU da rede de pods do Management Cluster.
- MTU disponível para as interfaces das VMs.
- MTU das redes dos Hosted Clusters.
- Overheads adicionais de segurança ou encapsulamento.

Essa avaliação precisa acontecer antes de definir definitivamente o endereçamento e a configuração de rede do Management Cluster.

📖 [Networking overview for hosted control planes — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_networking_overview_2)

---

# 21. Jumbo Frames — Devemos utilizar MTU 9000?

A documentação do OpenShift 4.22 apresenta a possibilidade de utilizar valores elevados de MTU para otimização de throughput.

Para uma infraestrutura que transportará grandes volumes de dados, isso merece avaliação.

Entre os consumidores potenciais estão:

- Armazenamento.
- Live Migration.
- Backup.
- Replicação de dados.
- Comunicação entre workloads de alto throughput.

## 21.1. Exemplo de projeto com MTUs diferentes por função

| Rede | MTU planejada | Justificativa do exemplo |
|---|---:|---|
| BMC | 1500 | Gerenciamento administrativo |
| Provisioning | 1500 | Simplificação da inicialização |
| Baremetal | 1500 ou 9000 | Conforme validação integral da infraestrutura |
| Storage | 9000 | Avaliação de throughput |
| Live Migration | 9000 | Avaliação de throughput |
| Rede externa das VMs | Conforme serviço | Compatibilidade com o ambiente consumidor |
| Pod Network do Management Cluster | Conforme underlay | Reserva para OVN-Kubernetes |

Esses valores representam uma proposta de projeto.

Não existe uma obrigação de configurar todas as redes com jumbo frames.

## 21.2. O que acontece se apenas parte do caminho suportar jumbo frames?

Considere:

```mermaid
flowchart LR

    H1["Servidor A<br/>MTU 9000"]

    SW1["Switch A<br/>MTU compatível"]

    SW2["Switch B<br/>MTU 1500"]

    H2["Servidor B<br/>MTU 9000"]

    H1 --> SW1
    SW1 --> SW2
    SW2 --> H2

    style SW2 fill:#ffcdd2,stroke:#c62828,color:#111
```

Os servidores podem possuir MTU local configurada corretamente e ainda apresentar problemas durante a comunicação entre eles.

Sintomas operacionais possíveis incluem:

- Comunicação de pequenos pacotes funcionando.
- Transferências maiores apresentando falhas.
- Conexões com comportamento intermitente.
- Degradação de throughput.
- Dificuldades em determinadas comunicações entre pods.
- Problemas durante operações intensivas de rede.

Por isso, a validação precisa considerar o caminho completo.

## 21.3. Qual estratégia utilizaria no laboratório?

Para o primeiro laboratório, utilizaria MTU física de 1500 bytes, salvo se a infraestrutura já tiver jumbo frames integralmente validados.

Após compreender e testar os fluxos de comunicação, avaliaria uma arquitetura com MTU superior para redes específicas e para os caminhos em que exista benefício comprovado.

Em produção, a decisão deve ser tomada antes da instalação sempre que possível, pois alterações posteriores na MTU da rede do cluster podem envolver interrupções e operações de manutenção.

---

# 22. Arquitetura de rede recomendada para nosso Management Cluster

Vamos consolidar os conhecimentos utilizando o ambiente dimensionado na aula anterior:

- 3 masters físicos.
- 3 servidores de infraestrutura.
- 6 servidores de virtualização.
- 4 Hosted Clusters.
- 18 VMs workers.

Apresentarei duas alternativas.

---

## 22.1. Alternativa A — Provisioning Network dedicada com PXE

### Interfaces dos servidores de virtualização

| Interface | Finalidade | Configuração |
|---|---|---|
| BMC | Gerenciamento | VLAN 30 |
| `eno1` | Provisionamento | Access VLAN 20, PXE habilitado |
| `eno2` | Rede principal | Membro do bond0 |
| `eno3` | Rede principal | Membro do bond0 |
| `eno4` | Redes adicionais | Membro do bond1 |
| `eno5` | Redes adicionais | Membro do bond1 |

### Interfaces lógicas

| Interface | Finalidade |
|---|---|
| `bond0` | Baremetal Network |
| `bond1.40` | Storage |
| `bond1.50` | Live Migration |
| `bond1.60` | Redes adicionais para VMs |

```mermaid
flowchart TB

    subgraph HOST["Servidor físico de virtualização"]

        BMC["BMC"]

        PXE["eno1<br/>PXE"]

        N2["eno2"]
        N3["eno3"]

        N4["eno4"]
        N5["eno5"]

        B0["bond0<br/>Rede operacional"]

        B1["bond1<br/>Trunk adicional"]

        N2 --> B0
        N3 --> B0

        N4 --> B1
        N5 --> B1

        B1 --> V40["VLAN 40"]
        B1 --> V50["VLAN 50"]
        B1 --> V60["VLAN 60"]

    end

    BMC --> OOB["Gerenciamento"]

    PXE --> PN["Provisionamento"]

    B0 --> BM["Baremetal"]

    V40 --> STG["Storage"]

    V50 --> MIG["Migration"]

    V60 --> VM["VM Network"]
```

### Vantagens

- Separação clara das redes.
- Maior facilidade inicial de diagnóstico de PXE.
- Redundância na rede operacional.
- Redundância nas redes adicionais.
- Menor dependência das capacidades de Virtual Media.

### Desvantagens

- Maior quantidade de interfaces físicas.
- Maior quantidade de portas de switch.
- Necessidade de manter uma rede de provisionamento.
- Administração da infraestrutura de DHCP e PXE.

Essa alternativa exige uma interface física adicional em relação ao exemplo de quatro portas apresentado na aula de dimensionamento.

A NIC de provisionamento pode possuir capacidade diferente das interfaces utilizadas pelos workloads, desde que atenda aos requisitos do procedimento de instalação.

---

## 22.2. Alternativa B — Redfish Virtual Media sem Provisioning Network

### Interfaces dos servidores de virtualização

| Interface | Finalidade |
|---|---|
| BMC | Gerenciamento e Virtual Media |
| `eno1` | Membro do bond0 |
| `eno2` | Membro do bond0 |
| `eno3` | Membro do bond1 |
| `eno4` | Membro do bond1 |

```mermaid
flowchart TB

    subgraph HOST["Servidor físico"]

        BMC["BMC com Redfish Virtual Media"]

        N1["eno1"]
        N2["eno2"]
        N3["eno3"]
        N4["eno4"]

        B0["bond0"]

        B1["bond1"]

        N1 --> B0
        N2 --> B0

        N3 --> B1
        N4 --> B1

        B1 --> V40["Storage VLAN 40"]
        B1 --> V50["Migration VLAN 50"]
        B1 --> V60["VM VLAN 60"]

    end

    BMC --> OOB["Rede de gerenciamento"]

    B0 --> BM["Baremetal Network"]

    BM <-->|"Conectividade controlada"| OOB

    B1 --> TRUNK["Trunk de redes adicionais"]
```

### Vantagens

- Elimina a rede dedicada ao boot PXE.
- Reduz a quantidade de interfaces físicas necessárias ao desenho.
- Permite explorar uma instalação totalmente estática.
- Reduz as dependências de DHCP e TFTP para o boot inicial.

### Desvantagens

- Maior dependência da implementação de Virtual Media.
- Necessidade de validar firmwares e certificados.
- Necessidade de acesso bidirecional adequado entre as redes.
- Necessidade de verificar a configuração de rede efetiva durante a inicialização do ambiente Live.

## 22.3. Qual arquitetura escolheria para nosso projeto?

Para servidores novos, com BMCs e firmwares compatíveis, eu avaliaria primeiro a alternativa com Redfish Virtual Media sem provisioning network dedicada.

Ela preserva as quatro interfaces de alta velocidade planejadas na aula anterior e reduz a quantidade de redes exclusivas para o processo de boot.

Entretanto, validaria em laboratório os seguintes requisitos antes de adotá-la em produção:

- Inicialização real pela mídia virtual.
- Validação dos certificados dos BMCs.
- Conectividade com as portas de provisionamento.
- Aplicação das configurações NMState.
- Funcionamento dos bonds durante o ambiente Live.
- Instalação e reinstalação de um servidor.
- Adição de um novo worker após o pivot.
- Remediação do servidor por meio do BMC.

Caso existam limitações nesses testes, a arquitetura com provisioning network dedicada continua sendo uma alternativa válida.

---

# 23. Exemplo de plano de endereçamento IP

Vamos construir um inventário preliminar do Management Cluster.

## 23.1. Rede principal

```text
Nome: OCP-BAREMETAL
VLAN: 10
CIDR: 192.168.10.0/24
Gateway: 192.168.10.1
MTU inicial: 1500
```

| Endereço | Função |
|---|---|
| `192.168.10.1` | Gateway |
| `192.168.10.2` | DNS 01 |
| `192.168.10.3` | DNS 02 |
| `192.168.10.5` | API VIP |
| `192.168.10.6` | Ingress VIP |
| `192.168.10.7` | Provisioner |
| `192.168.10.8` | Bootstrap |
| `192.168.10.9–10` | Reserva para serviços de provisionamento quando necessários |
| `192.168.10.11–13` | Masters |
| `192.168.10.21–23` | Infra nodes |
| `192.168.10.31–36` | Workers de virtualização |
| `192.168.10.37–49` | Expansão física |
| `192.168.10.100–150` | Reserva preliminar para serviços de balanceamento |
| Demais endereços | Crescimento futuro |

Os endereços destinados ao balanceamento precisarão ser compatibilizados com o desenho posterior do MetalLB.

As reservas propostas devem ser excluídas de qualquer distribuição dinâmica que possa provocar conflitos.

---

## 23.2. Rede BMC

```text
Nome: OCP-BMC
VLAN: 30
CIDR: 192.168.100.0/24
```

| Servidor | IP BMC | IP operacional |
|---|---|---|
| `mgmt-master-01` | `192.168.100.11` | `192.168.10.11` |
| `mgmt-master-02` | `192.168.100.12` | `192.168.10.12` |
| `mgmt-master-03` | `192.168.100.13` | `192.168.10.13` |
| `mgmt-infra-01` | `192.168.100.21` | `192.168.10.21` |
| `mgmt-infra-02` | `192.168.100.22` | `192.168.10.22` |
| `mgmt-infra-03` | `192.168.100.23` | `192.168.10.23` |
| `mgmt-virt-01` | `192.168.100.31` | `192.168.10.31` |
| `mgmt-virt-02` | `192.168.100.32` | `192.168.10.32` |
| `mgmt-virt-03` | `192.168.100.33` | `192.168.10.33` |
| `mgmt-virt-04` | `192.168.100.34` | `192.168.10.34` |
| `mgmt-virt-05` | `192.168.100.35` | `192.168.10.35` |
| `mgmt-virt-06` | `192.168.100.36` | `192.168.10.36` |

Manter correspondência entre o último octeto do IP operacional e o IP BMC é uma convenção administrativa que pode facilitar a identificação dos equipamentos durante incidentes.

---

## 23.3. Redes de armazenamento e migração

| Servidor | Storage VLAN 40 | Migration VLAN 50 |
|---|---|---|
| `mgmt-virt-01` | `192.168.40.31` | `192.168.50.31` |
| `mgmt-virt-02` | `192.168.40.32` | `192.168.50.32` |
| `mgmt-virt-03` | `192.168.40.33` | `192.168.50.33` |
| `mgmt-virt-04` | `192.168.40.34` | `192.168.50.34` |
| `mgmt-virt-05` | `192.168.40.35` | `192.168.50.35` |
| `mgmt-virt-06` | `192.168.40.36` | `192.168.50.36` |

A utilização desses endereços é uma proposta de planejamento. A configuração efetiva das redes de armazenamento e migração dependerá dos mecanismos suportados pelos respectivos componentes.

---

# 24. Troubleshooting da arquitetura de rede durante a instalação

A investigação deve considerar o momento exato em que a conectividade deixou de funcionar.

## 24.1. Cenário 1 — Bootstrap VM criada, mas nenhum servidor físico inicia

### Sintomas

```text
Provisioner operacional: Sim
Bootstrap VM running: Sim
Ironic operacional: Sim
Servidores físicos iniciados: Não
```

### Investigação prioritária

- Conectividade até os BMCs.
- Roteamento entre as redes.
- Credenciais administrativas.
- Compatibilidade do protocolo.
- Configuração de firewall.
- Certificados.
- Compatibilidade do firmware.

No provisioner:

```bash
ip -br address
```

```bash
ip route
```

```bash
ip route get 192.168.100.11
```

O último comando permite identificar qual caminho o sistema pretende utilizar para alcançar o endereço BMC.

Na Bootstrap VM:

```bash
sudo podman ps
```

```bash
sudo podman logs -f ironic
```

O objetivo é identificar mensagens relacionadas ao acesso ao controlador físico.

---

## 24.2. Cenário 2 — Servidor liga, mas permanece aguardando DHCP PXE

### Sintomas

```text
BMC: OK
Power On: OK
PXE: Iniciado
DHCP: Sem resposta
```

### Hipóteses

- Porta de switch na VLAN errada.
- Cabo conectado na NIC incorreta.
- PXE habilitado na interface errada.
- Endereço MAC incorreto.
- Bridge `provisioning` associada à interface errada.
- Serviço DHCP do Ironic indisponível.
- Configuração incompatível de trunk ou agregação.

### Investigação

No provisioner:

```bash
sudo nmcli con show
```

```bash
ip -br link
```

```bash
nmstatectl show
```

Na Bootstrap VM:

```bash
sudo podman ps -a
```

Identifique o container responsável pelo `dnsmasq` quando estiver utilizando provisioning network gerenciada.

```bash
sudo podman logs <container-dnsmasq>
```

O ponto central é determinar se a solicitação DHCP originada pela NIC de boot consegue alcançar o serviço correto.

---

## 24.3. Cenário 3 — PXE recebe IP, mas não carrega o sistema operacional

### Sintomas

```text
DHCP: OK
IP recebido: 172.22.0.25
Inicialização da imagem: Falha
```

### Possíveis causas

- Informações incorretas de boot.
- Falha na entrega dos arquivos iniciais.
- Problemas de acesso ao servidor HTTP.
- Indisponibilidade das imagens.
- Erro na conectividade entre a VM de bootstrap e a interface física.

A investigação deverá avançar do DHCP para os serviços de boot e distribuição da imagem.

---

## 24.4. Cenário 4 — Redfish funciona, mas Virtual Media não inicializa

### Sintomas

```text
Autenticação BMC: OK
Operações de energia: OK
Associação da mídia: Falha
```

### Pontos de investigação

- Firmware compatível com Virtual Media.
- Endereço correto do BMC.
- Driver correspondente ao fabricante.
- Configuração AutoAttach, em servidores Dell.
- Comunicação do BMC em direção ao provisioner.
- Acesso às portas 6180 e 6183 conforme o fluxo.
- Certificados utilizados no acesso TLS.

Esse é um exemplo de situação em que testar somente o acesso administrativo ao BMC oferece uma visão incompleta da conectividade necessária.

---

## 24.5. Cenário 5 — O host inicia, mas perde conectividade depois da aplicação do NMState

### Sintomas

- O ambiente Live inicializa.
- O servidor recebe conectividade durante parte do processo.
- A instalação avança.
- Após a aplicação da configuração de rede, o host se torna inacessível.

### Pontos de investigação

- Nomes das interfaces.
- Associação das portas ao bond.
- Configuração do modo de agregação.
- VLANs permitidas no trunk.
- Endereço IP e máscara.
- Gateway.
- Rotas.
- Resolução DNS.
- Configuração de MTU.
- Sintaxe do NMState.

Se o sistema estiver acessível pelo console físico, consulte:

```bash
ip -br address
```

```bash
ip route
```

```bash
nmcli device status
```

```bash
nmcli connection show
```

```bash
nmstatectl show
```

Para uma interface de bonding existente:

```bash
cat /proc/net/bonding/bond0
```

Essa consulta permite examinar o estado observado do bond Linux, incluindo as interfaces participantes e, no modo active-backup, a interface ativa.

---

## 24.6. Cenário 6 — Rede funciona para operações pequenas, mas falha sob transferência

### Sintomas

- Resolução DNS funciona.
- Comunicação básica funciona.
- Algumas conexões são estabelecidas.
- Transferências maiores falham ou apresentam comportamento irregular.

### Hipótese inicial

Inconsistência de MTU entre os elementos do caminho.

### Investigação

```bash
ip -d link show eno1
```

```bash
ip -d link show eno2
```

```bash
ip -d link show bond0
```

```bash
ip -d link show bond1.40
```

Verifique os valores configurados em cada camada e compare com a configuração dos switches.

Depois da instalação, também podemos inspecionar a configuração de rede do OpenShift:

```bash
oc get network.operator.openshift.io cluster -o yaml
```

```bash
oc get network.config.openshift.io cluster -o yaml
```

Esses comandos permitem observar a configuração do cluster e as informações disponibilizadas pelos componentes de rede.

Os resultados precisam ser correlacionados com a infraestrutura física.

---

# 25. Árvore de decisão para diagnóstico de rede

```mermaid
flowchart TD

    START["Instalação IPI não avança"]

    START --> BMC{"BMC acessível?"}

    BMC -->|Não| OOB["Investigar rota, credenciais, firewall e TLS"]

    BMC -->|Sim| POWER{"Servidor inicia?"}

    POWER -->|Não| HW["Investigar protocolo BMC e hardware"]

    POWER -->|Sim| MODE{"Método de boot"}

    MODE --> PXE["PXE"]

    MODE --> VMEDIA["Virtual Media"]

    PXE --> DHCP{"Recebeu IP?"}

    DHCP -->|Não| PXENET["Verificar VLAN, NIC, DHCP e bridge"]

    DHCP -->|Sim| IMAGE{"Imagem carregada?"}

    IMAGE -->|Não| BOOTSERVER["Investigar TFTP e HTTP"]

    VMEDIA --> MEDIA{"Mídia apresentada?"}

    MEDIA -->|Não| MEDIAERROR["Investigar firmware, URL e portas de provisionamento"]

    MEDIA -->|Sim| LIVE["Ambiente Live"]

    IMAGE -->|Sim| LIVE

    LIVE --> NET{"Rede operacional disponível?"}

    NET -->|Não| NMSTATE["Investigar NMState, bond, VLAN, gateway e MTU"]

    NET -->|Sim| IPA{"IPA comunica com Ironic?"}

    IPA -->|Não| IRONIC["Investigar caminho de provisionamento"]

    IPA -->|Sim| INSTALL["Instalação RHCOS"]

    INSTALL --> RHCOS{"Rede após boot pelo disco?"}

    RHCOS -->|Não| PERSIST["Investigar configuração persistente"]

    RHCOS -->|Sim| API["Validar DNS, NTP, API e ingresso do node"]

    style START fill:#e3f2fd,stroke:#1565c0,color:#111
    style NMSTATE fill:#fff3e0,stroke:#ef6c00,color:#111
    style API fill:#c8e6c9,stroke:#2e7d32,color:#111
```

---

# 26. Comparação com a arquitetura de rede VMware

| Conceito no VMware | Referência funcional no OpenShift Bare Metal |
|---|---|
| Physical NIC do ESXi | NIC física do servidor RHCOS |
| NIC Teaming | Bond Linux |
| Active/Standby Uplinks | Bond active-backup |
| LACP no vDS | Bond 802.3ad |
| Port Group Access | Interface conectada à rede sem tag |
| VLAN Trunk | Interface física ou bond com subinterfaces VLAN |
| Distributed Virtual Switch | Funções distribuídas entre OVS, OVN e configuração de hosts |
| VM Network | Rede disponibilizada às VMs KubeVirt |
| Management Network | Baremetal Network |
| Rede de vMotion | Rede planejada para Live Migration |
| Rede de armazenamento | Redes utilizadas pela solução CSI e backend |
| vCenter | APIs e componentes administrativos do Management Cluster |
| Host Profiles | Configurações declarativas de host, conforme recurso utilizado |
| Gerenciamento físico do ESXi | BMC, Ironic e Bare Metal Operator |

Essas associações ajudam a transferir o conhecimento adquirido em VMware para o novo ambiente.

Entretanto, no OpenShift, os mecanismos de gerenciamento e de rede são distribuídos entre diferentes componentes e recursos declarativos.

Isso muda significativamente a maneira de provisionar, modificar e diagnosticar a infraestrutura.

---

# 27. Checklist de preparação da rede antes da instalação

## 27.1. Baremetal Network

- [ ] Definir VLAN e sub-rede.
- [ ] Definir gateways e rotas.
- [ ] Reservar endereços dos masters.
- [ ] Reservar endereços dos workers.
- [ ] Reservar API VIP e Ingress VIP.
- [ ] Reservar endereços do provisioner e bootstrap.
- [ ] Reservar os endereços de provisionamento exigidos pelo modo escolhido.
- [ ] Validar conectividade com DNS.
- [ ] Validar conectividade com NTP.
- [ ] Validar acesso aos registries ou ao mirror registry.
- [ ] Verificar conflitos de endereçamento.

## 27.2. Provisioning Network

- [ ] Escolher `Managed`, `Unmanaged` ou `Disabled`.
- [ ] Definir se o boot utilizará PXE ou Virtual Media.
- [ ] Definir VLAN de provisionamento quando necessária.
- [ ] Garantir isolamento da rede gerenciada.
- [ ] Verificar ausência de DHCP concorrente no modelo Managed.
- [ ] Planejar a faixa DHCP.
- [ ] Reservar `bootstrapProvisioningIP`.
- [ ] Reservar `clusterProvisioningIP`.
- [ ] Inventariar endereços MAC.
- [ ] Configurar a ordem de boot.
- [ ] Desabilitar PXE nas interfaces inadequadas.

## 27.3. BMC

- [ ] Inventariar todos os endereços de gerenciamento.
- [ ] Validar firmware.
- [ ] Confirmar compatibilidade com Redfish ou IPMI.
- [ ] Validar Virtual Media, quando utilizada.
- [ ] Confirmar o esquema de endereço correto para o fabricante.
- [ ] Validar credenciais e privilégios.
- [ ] Validar certificados.
- [ ] Garantir roteamento administrativo.
- [ ] Verificar acesso às portas 6180 e 6183 conforme necessário.
- [ ] Planejar conectividade posterior para fencing e remediação.

## 27.4. Bonds e VLANs

- [ ] Identificar fisicamente as interfaces.
- [ ] Documentar a associação entre NIC e porta de switch.
- [ ] Definir portas access e trunk.
- [ ] Identificar VLANs permitidas em cada trunk.
- [ ] Definir modo de bonding suportado.
- [ ] Validar a configuração LACP, quando utilizada.
- [ ] Validar redundância entre switches.
- [ ] Verificar compatibilidade da estratégia de boot.
- [ ] Preparar os arquivos NMState.
- [ ] Validar a sintaxe com `nmstatectl gc`.

## 27.5. MTU

- [ ] Identificar a MTU máxima das NICs.
- [ ] Validar a MTU dos bonds.
- [ ] Validar a MTU das VLANs.
- [ ] Confirmar o tamanho suportado pelos switches.
- [ ] Avaliar todos os caminhos entre nodes.
- [ ] Considerar o overhead de 100 bytes do OVN-Kubernetes.
- [ ] Planejar a MTU das futuras VMs KubeVirt.
- [ ] Avaliar o impacto das redes dos Hosted Clusters.
- [ ] Validar jumbo frames antes de adotá-los.
- [ ] Documentar os valores utilizados em cada rede.

---

# 28. Conclusões arquiteturais

A arquitetura de rede de um Management Cluster instalado via IPI Bare Metal precisa atender a três momentos distintos.

## Primeiro momento — Antes da existência do OpenShift

A infraestrutura precisa permitir:

- Comunicação com os BMCs.
- Criação da Bootstrap VM.
- Inicialização dos servidores.
- Carregamento das imagens.
- Inspeção e provisionamento físico.

## Segundo momento — Durante a formação do cluster

A rede precisa permitir:

- Aplicação das configurações NMState.
- Comunicação entre os control plane nodes.
- Acesso à infraestrutura DNS e NTP.
- Acesso aos endpoints administrativos.
- Transferência do gerenciamento do bootstrap para o cluster permanente.
- Continuidade do provisionamento dos workers.

## Terceiro momento — Durante a operação da plataforma

A infraestrutura precisa sustentar:

- Comunicação do Management Cluster.
- OpenShift Virtualization.
- Hosted Control Planes.
- Workers virtuais.
- Armazenamento persistente.
- Live Migration.
- Recuperação após falhas.
- Redes externas das máquinas virtuais.
- Conectividade das aplicações.

A principal conclusão desta aula é que o desenho de rede deve ser validado durante todas essas etapas.

Uma arquitetura perfeitamente funcional depois que o RHCOS e o OpenShift estão inicializados ainda pode apresentar problemas de instalação caso o firmware, a Bootstrap VM ou o ambiente Live não disponham da conectividade necessária.

Da mesma maneira, uma instalação concluída com sucesso não comprova que a infraestrutura possui redundância, largura de banda e MTU adequadas para hospedar múltiplos clusters virtualizados em produção.

---

# 29. Referências oficiais consultadas

## Red Hat OpenShift Container Platform 4.22 — Arquitetura e instalação

| Assunto | Documentação oficial |
|---|---|
| Requisitos gerais de rede do IPI Bare Metal | [Network requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_verify_bare_metal_ipi_prerequisites) |
| Pré-requisitos da instalação bare metal | [Verify bare metal IPI prerequisites](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-verify_bare_metal_ipi_prerequisites_intro_verify_bare_metal_ipi_prerequisites) |
| Fluxo de provisionamento dos servidores | [Installation overview](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites) |
| Procedimento de instalação IPI | [Install a bare metal IPI cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-install_a_bare_metal_ipi_cluster_intro_install_a_bare_metal_ipi_cluster) |
| Configuração das interfaces físicas | [Configuring NICs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_nics) |
| Configuração com provisioning network | [Node configuration when using the provisioning network](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-node_configuration_when_using_the_provisioning_network) |
| Configuração sem provisioning network | [Node configuration without the provisioning network](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-node_configuration_without_the_provisioning_network) |
| Instalação com provisioningNetwork Disabled | [Deploying with no provisioning network](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-modifying_install_config_for_no_provisioning_network_install_a_bare_metal_ipi_cluster) |
| Parâmetros Managed, Unmanaged e Disabled | [Additional installation configuration parameters](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-additional_install_config_parameters_install_a_bare_metal_ipi_cluster) |
| Habilitação posterior da provisioning network | [Enabling a provisioning network after installation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-enabling_a_provisioning_network_after_installation_configure_bare_metal_post_installation) |

## Red Hat OpenShift Container Platform 4.22 — Configuração das interfaces

| Assunto | Documentação oficial |
|---|---|
| Bridges do provisioner | [Configuring networking](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_networking_install_a_bare_metal_ipi_cluster) |
| NMState e configuração de interfaces durante a instalação | [Configuring host network interfaces](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster) |
| Interfaces de duas portas e modos de bonding suportados | [Configuring host network interfaces for dual-port NIC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_dual_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster) |
| Configuração declarativa de VLANs | [Example: VLAN interface node network configuration policy](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_example_vlan_nncp) |
| Configuração do install-config.yaml | [Configuring the install-config.yaml file](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_the_install_config_file_install_a_bare_metal_ipi_cluster) |

## Red Hat OpenShift Container Platform 4.22 — BMC e gerenciamento físico

| Assunto | Documentação oficial |
|---|---|
| Portas de comunicação out-of-band | [Port access for the out-of-band management IP address](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_out_of_band_verify_bare_metal_ipi_prerequisites) |
| IPMI e requisitos de PXE | [IPMI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipmi) |
| Redfish Network Boot | [Redfish network boot for iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_network_boot_for_idrac) |
| Redfish Virtual Media | [Redfish virtual media for Dell iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_dell_idrac) |
| Troubleshooting de inicialização dos servidores | [Bootstrap VM cannot boot up the cluster nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_troubleshooting_bootstrap_vm_cannot_boot_troubleshoot_bare_metal_ipi_installation) |

## Red Hat OpenShift Container Platform 4.22 — MTU e Hosted Control Planes

| Assunto | Documentação oficial |
|---|---|
| Otimização de MTU e overhead do OVN-Kubernetes | [Optimizing the MTU for your network](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-optimizing_mtu_networking_2) |
| Definição automática da MTU do cluster | [About the cluster MTU](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-nw_cluster_mtu_change_about) |
| Seleção dos valores de MTU | [MTU value selection](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-mtu_value_selection_configure_aws_compute_edge_zone_tasks) |
| Redes das VMs dos Hosted Clusters | [Networking overview for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_networking_overview_2) |

## Red Hat OpenShift Virtualization 4.22

| Assunto | Documentação oficial |
|---|---|
| Conectividade BMC para fencing e mecanismos de recuperação | [Node remediation strategies for OpenShift Virtualization](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_node_remediation_strategies) |

---

# Fase 2 — Bare Metal e instalação do Management Cluster

## Aula 4 — DNS, DHCP, API VIP, Ingress VIP e Load Balancing no IPI Bare Metal

**Versão de referência — Red Hat OpenShift Container Platform 4.22**

---

# 1. Introdução

Na aula anterior, estudamos a arquitetura de rede necessária para instalar um Management Cluster OpenShift diretamente sobre servidores físicos, incluindo:

- Baremetal Network.
- Provisioning Network.
- Rede de gerenciamento BMC.
- VLANs.
- Bonds.
- Bridges.
- NMState.
- MTU.

Agora precisamos compreender como os servidores físicos recebem seus endereços IP, como o cluster estabelece suas identidades DNS e como os clientes e componentes internos conseguem acessar os serviços do OpenShift de maneira estável e altamente disponível.

Essas dependências precisam funcionar durante todo o ciclo de vida do cluster, inclusive antes de o OpenShift estar completamente instalado.

Para quem possui experiência com IPI sobre VMware, boa parte dos conceitos de DNS e balanceamento já será familiar. Entretanto, a instalação IPI Bare Metal apresenta particularidades importantes relacionadas ao gerenciamento dos endereços virtuais, DHCP de provisionamento, Bootstrap VM e identificação das interfaces físicas.

Nesta aula, vamos responder às seguintes questões:

- Quais registros DNS precisam existir antes da instalação?
- Como o RHCOS determina o hostname de cada servidor?
- Precisamos obrigatoriamente de DHCP?
- Qual é a diferença entre o DHCP corporativo e o DHCP do Ironic?
- Como são definidos o API VIP e o Ingress VIP?
- Quem disponibiliza esses endereços durante a instalação?
- É necessário instalar um balanceador externo?
- Como configurar um balanceador externo quando necessário?
- Por que a porta `22623` é tão importante?
- O que muda quando a Bootstrap VM é removida?
- Como diagnosticar uma instalação interrompida por problemas de DNS ou balanceamento?
- Como essas decisões influenciarão os futuros Hosted Clusters?

---

# 2. Arquitetura de referência

Vamos utilizar o ambiente definido nas aulas anteriores.

## 2.1. Identificação do Management Cluster

| Parâmetro | Valor |
|---|---|
| Nome do cluster | `mgmt-01` |
| Base domain | `example.com` |
| Domínio completo | `mgmt-01.example.com` |
| Plataforma | Bare Metal IPI |
| Versão | OpenShift 4.22 |
| Network plugin | OVN-Kubernetes |
| Masters | 3 |
| Infra nodes | 3 |
| Workers de virtualização | 6 |

## 2.2. Plano de endereçamento

| Componente | Endereço |
|---|---|
| Baremetal Network | `192.168.10.0/24` |
| Gateway | `192.168.10.1` |
| DNS primário | `192.168.10.2` |
| DNS secundário | `192.168.10.3` |
| API VIP | `192.168.10.5` |
| Ingress VIP | `192.168.10.6` |
| Provisioner | `192.168.10.7` |
| Bootstrap VM na rede operacional | `192.168.10.8` |
| Masters | `192.168.10.11–13` |
| Infra nodes | `192.168.10.21–23` |
| Workers de virtualização | `192.168.10.31–36` |
| Provisioning Network | `172.22.0.0/24` |
| Bootstrap Provisioning IP | `172.22.0.2` |
| Cluster Provisioning IP | `172.22.0.3` |

Todos os endereços são ilustrativos.

## 2.3. Visão geral

```mermaid
flowchart TB

    ADMIN["Administradores<br/>oc / kubectl"]

    USERS["Usuários das aplicações"]

    DNS["DNS corporativo"]

    DHCP["DHCP corporativo"]

    subgraph BM["Baremetal Network — 192.168.10.0/24"]

        API["API VIP<br/>192.168.10.5"]

        INGRESS["Ingress VIP<br/>192.168.10.6"]

        subgraph CP["Control Plane"]

            M1["Master 01<br/>192.168.10.11"]

            M2["Master 02<br/>192.168.10.12"]

            M3["Master 03<br/>192.168.10.13"]

        end

        subgraph INFRA["Infraestrutura de Ingress"]

            R1["Router 01"]

            R2["Router 02"]

            R3["Router 03"]

        end

        subgraph WORKERS["Workers físicos"]

            W1["Virt Worker 01"]

            W2["Virt Worker 02"]

            W3["Virt Worker 03"]

        end

    end

    ADMIN --> DNS

    USERS --> DNS

    ADMIN -->|"TCP 6443"| API

    USERS -->|"TCP 443 e 80"| INGRESS

    API --> M1
    API --> M2
    API --> M3

    INGRESS --> R1
    INGRESS --> R2
    INGRESS --> R3

    DHCP --> CP
    DHCP --> INFRA
    DHCP --> WORKERS

    style API fill:#bbdefb,stroke:#1565c0,color:#111
    style INGRESS fill:#c8e6c9,stroke:#2e7d32,color:#111
```

O diagrama representa o fluxo lógico dos serviços.

Na arquitetura ilustrada, os Ingress Controllers foram planejados para nodes de infraestrutura. Por padrão, a documentação de instalação considera os routers executando nos workers.

---

# 3. Os quatro serviços fundamentais para a instalação

Antes de iniciar o instalador, devemos compreender as responsabilidades de quatro elementos principais.

| Componente | Responsabilidade |
|---|---|
| DNS | Resolver nomes e permitir identificação de endpoints |
| DHCP | Fornecer endereçamento e informações de configuração aos servidores |
| API VIP | Disponibilizar um endereço estável para os serviços administrativos |
| Ingress VIP | Disponibilizar um endereço estável para acesso às aplicações |

O Load Balancer atua na disponibilização e distribuição das conexões destinadas aos serviços correspondentes.

É importante separar essas funções durante o troubleshooting.

Considere o seguinte cenário:

```text
DNS responde corretamente:           Sim
API VIP pertence à sub-rede:        Sim
Conexão TCP 6443 funciona:           Não
```

O funcionamento do DNS permite identificar o endereço esperado, mas não comprova que o serviço naquele endereço esteja operacional.

Outro exemplo:

```text
Servidor recebeu endereço DHCP:      Sim
Servidor recebeu hostname correto:   Não
Registro DNS reverso existe:         Não
```

A conectividade IP pode existir enquanto o processo de identificação do servidor ainda apresenta problemas.

---

# 4. Arquitetura DNS do OpenShift Bare Metal

## 4.1. Formação do domínio do cluster

O domínio do cluster é construído a partir de dois parâmetros do `install-config.yaml`.

```yaml
apiVersion: v1

baseDomain: example.com

metadata:
  name: mgmt-01
```

O resultado será:

```text
mgmt-01.example.com
```

A partir desse domínio, são formados os endpoints administrativos e os endpoints das aplicações.

```mermaid
flowchart TB

    BASE["example.com"]

    CLUSTER["mgmt-01.example.com"]

    API["api.mgmt-01.example.com"]

    APIINT["api-int.mgmt-01.example.com"]

    APPS["*.apps.mgmt-01.example.com"]

    NODES["Nomes dos servidores"]

    CONSOLE["console-openshift-console.apps.mgmt-01.example.com"]

    OAUTH["oauth-openshift.apps.mgmt-01.example.com"]

    APP["pagamentos.apps.mgmt-01.example.com"]

    BASE --> CLUSTER

    CLUSTER --> API
    CLUSTER --> APIINT
    CLUSTER --> APPS
    CLUSTER --> NODES

    APPS --> CONSOLE
    APPS --> OAUTH
    APPS --> APP
```

A presença de um nome no diagrama não significa que todos os registros precisem ser cadastrados manualmente no DNS corporativo.

Essa distinção é especialmente importante no IPI Bare Metal.

---

# 5. Quais registros DNS são obrigatórios antes da instalação?

A documentação específica de pré-requisitos do IPI Bare Metal 4.22 apresenta dois componentes principais que exigem resolução DNS:

1. Kubernetes API.
2. Wildcard Ingress das aplicações.

## 5.1. Registros principais

| Componente | Registro | Tipo | Destino |
|---|---|---|---|
| API Kubernetes | `api.mgmt-01.example.com` | A | `192.168.10.5` |
| API Kubernetes IPv6 | `api.mgmt-01.example.com` | AAAA | Endereço IPv6, quando aplicável |
| Wildcard de aplicações | `*.apps.mgmt-01.example.com` | A | `192.168.10.6` |
| Wildcard de aplicações IPv6 | `*.apps.mgmt-01.example.com` | AAAA | Endereço IPv6, quando aplicável |
| Resolução reversa da API | `192.168.10.5` | PTR | `api.mgmt-01.example.com` |

A documentação estabelece que os registros da API e do wildcard de aplicações precisam ser resolvidos:

- Pelos clientes externos ao cluster.
- Por todos os nodes do cluster.

Para a API, a documentação identifica explicitamente a necessidade de resolução direta e reversa.

📖 [DNS requirements — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_dns_verify_bare_metal_ipi_prerequisites)

---

## 5.2. Exemplo de zona DNS direta

Considere uma zona DNS corporativa:

```text
example.com
```

Os registros poderiam ser representados de maneira semelhante à seguinte configuração de zona BIND.

```dns
$ORIGIN example.com.
$TTL 300

; API do Management Cluster
api.mgmt-01              IN A    192.168.10.5

; Wildcard das aplicações
*.apps.mgmt-01           IN A    192.168.10.6

; Provisioner
provisioner.mgmt-01      IN A    192.168.10.7

; Masters
master-01.mgmt-01        IN A    192.168.10.11
master-02.mgmt-01        IN A    192.168.10.12
master-03.mgmt-01        IN A    192.168.10.13

; Infra nodes
infra-01.mgmt-01         IN A    192.168.10.21
infra-02.mgmt-01         IN A    192.168.10.22
infra-03.mgmt-01         IN A    192.168.10.23

; Workers de virtualização
virt-01.mgmt-01          IN A    192.168.10.31
virt-02.mgmt-01          IN A    192.168.10.32
virt-03.mgmt-01          IN A    192.168.10.33
virt-04.mgmt-01          IN A    192.168.10.34
virt-05.mgmt-01          IN A    192.168.10.35
virt-06.mgmt-01          IN A    192.168.10.36
```

Esse é um exemplo de planejamento DNS para um ambiente IPv4 com inventário explícito dos servidores.

O arquivo contém somente registros ilustrativos e não representa uma configuração completa de um servidor BIND.

O TTL de 300 segundos é uma escolha operacional para o exemplo, sem constituir um requisito da Red Hat.

---

# 6. Resolução DNS reversa e registros PTR

A resolução reversa merece atenção especial em instalações bare metal.

Ela permite identificar um hostname a partir de um endereço IP.

Exemplo:

```text
192.168.10.11
      ↓
master-01.mgmt-01.example.com
```

## 6.1. Exemplo de zona reversa

Para a rede:

```text
192.168.10.0/24
```

A zona reversa correspondente será:

```text
10.168.192.in-addr.arpa.
```

Exemplo:

```dns
$ORIGIN 10.168.192.in-addr.arpa.
$TTL 300

5    IN PTR api.mgmt-01.example.com.

7    IN PTR provisioner.mgmt-01.example.com.

11   IN PTR master-01.mgmt-01.example.com.
12   IN PTR master-02.mgmt-01.example.com.
13   IN PTR master-03.mgmt-01.example.com.

21   IN PTR infra-01.mgmt-01.example.com.
22   IN PTR infra-02.mgmt-01.example.com.
23   IN PTR infra-03.mgmt-01.example.com.

31   IN PTR virt-01.mgmt-01.example.com.
32   IN PTR virt-02.mgmt-01.example.com.
33   IN PTR virt-03.mgmt-01.example.com.
34   IN PTR virt-04.mgmt-01.example.com.
35   IN PTR virt-05.mgmt-01.example.com.
36   IN PTR virt-06.mgmt-01.example.com.
```

## 6.2. Por que o PTR é importante para o RHCOS?

A documentação do OpenShift 4.22 estabelece que o NetworkManager configura o hostname das máquinas RHCOS.

O método padrão e recomendado é receber o hostname via DHCP.

Quando essa informação não é fornecida pelo DHCP, o processo pode depender de uma consulta de resolução reversa.

```mermaid
flowchart TD

    BOOT["Inicialização do RHCOS"]

    NM["NetworkManager"]

    DHCP{"DHCP forneceu hostname?"}

    NAME["Hostname disponível"]

    PTR["Consulta DNS reversa"]

    RESOLVE{"PTR válido?"}

    DEFAULT["Possibilidade de hostname temporário ou inadequado"]

    BOOT --> NM

    NM --> DHCP

    DHCP -->|Sim| NAME

    DHCP -->|Não| PTR

    PTR --> RESOLVE

    RESOLVE -->|Sim| NAME

    RESOLVE -->|Não| DEFAULT

    style NAME fill:#c8e6c9,stroke:#2e7d32,color:#111
    style DEFAULT fill:#ffcdd2,stroke:#c62828,color:#111
```

A documentação alerta que a resolução reversa ocorre depois da inicialização da rede e pode levar tempo.

Nesse intervalo, outros serviços podem inicializar e identificar um hostname provisório, como `localhost`.

Essa é uma das razões pelas quais a Red Hat recomenda utilizar o DHCP para fornecer os hostnames.

📖 [Setting the cluster node hostnames through DHCP — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_setting_cluster_node_hostnames_dhcp_install_a_bare_metal_ipi_cluster)

---

## 6.3. Requisitos para instalações com IP estático

Quando utilizamos o `networkConfig` do NMState para definir endereços estáticos, a documentação estabelece a necessidade de um registro PTR com hostname válido para cada node.

Portanto, em uma instalação totalmente estática, devemos planejar explicitamente a resolução reversa dos servidores.

| Modelo de endereçamento | Estratégia de hostname |
|---|---|
| DHCP com hostname fornecido | Método recomendado pela documentação |
| DHCP sem hostname | Pode depender de DNS reverso |
| IP estático com NMState | Configurar PTR válido para cada node |
| DHCP com reserva fixa e PTR | Permite uma estratégia de identificação consistente |

📖 [Configuring host network interfaces — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)

---

# 7. API versus API-INT

Esse é um ponto que costuma gerar dúvidas entre profissionais que alternam entre instalações IPI e UPI.

## 7.1. Endpoint API

O endpoint:

```text
api.mgmt-01.example.com
```

É utilizado para acessar a API Kubernetes do Management Cluster.

Exemplo:

```bash
oc login https://api.mgmt-01.example.com:6443
```

O DNS direciona o cliente ao endereço virtual reservado para a API.

```text
api.mgmt-01.example.com
          │
          ▼
    192.168.10.5
          │
          ▼
       TCP 6443
```

## 7.2. Endpoint API-INT

O nome utilizado para a API interna segue o padrão:

```text
api-int.mgmt-01.example.com
```

Esse endpoint está relacionado à comunicação interna da infraestrutura do cluster.

A particularidade relevante para o nosso procedimento é que a tabela de registros DNS obrigatórios do IPI Bare Metal 4.22 apresenta explicitamente:

- `api.<cluster>.<baseDomain>`.
- `*.apps.<cluster>.<baseDomain>`.

Ela não inclui `api-int` como um registro externo que o administrador obrigatoriamente deva criar nessa tabela.

Isso é importante para evitar reproduzir indiscriminadamente os procedimentos de DNS utilizados em instalações UPI.

### Comparação operacional

| Registro | Cadastro externo exigido pela tabela específica de IPI Bare Metal |
|---|---|
| `api.mgmt-01.example.com` | Sim |
| `*.apps.mgmt-01.example.com` | Sim |
| PTR do API VIP | Sim |
| `api-int.mgmt-01.example.com` | Não listado como requisito externo nessa tabela |
| Registros diretos individuais de todos os nodes | Podem ser gerados com informações de associação ao cluster |
| PTR dos nodes com IP estático | Necessário |

> **Cuidado:** a ausência de `api-int` na tabela de requisitos externos não significa que o endpoint interno seja dispensável. A estratégia de resolução precisa respeitar o método de instalação e o modelo de balanceamento escolhido.

A documentação utilizada nesta aula não detalhou integralmente o mecanismo interno de criação e resolução de `api-int` em todas as combinações possíveis de balanceamento IPI bare metal.

---

# 8. Como funciona o wildcard DNS das aplicações?

O OpenShift utiliza um domínio de aplicações que permite publicar diferentes Routes sem criar um registro corporativo individual para cada hostname.

Para nosso cluster:

```text
*.apps.mgmt-01.example.com
```

Esse wildcard aponta para:

```text
192.168.10.6
```

## 8.1. Exemplos de resolução

| Hostname | IP retornado |
|---|---|
| `console-openshift-console.apps.mgmt-01.example.com` | `192.168.10.6` |
| `oauth-openshift.apps.mgmt-01.example.com` | `192.168.10.6` |
| `grafana.apps.mgmt-01.example.com` | `192.168.10.6` |
| `pagamentos.apps.mgmt-01.example.com` | `192.168.10.6` |
| `estoque.apps.mgmt-01.example.com` | `192.168.10.6` |

Observe que todas essas aplicações podem resolver para o mesmo endereço.

A diferenciação do destino ocorre posteriormente na camada de Ingress.

```mermaid
flowchart TB

    USER["Usuário"]

    DNS["DNS corporativo"]

    VIP["Ingress VIP<br/>192.168.10.6"]

    ROUTER["OpenShift Ingress Controller"]

    APP1["Console OpenShift"]

    APP2["OAuth"]

    APP3["Aplicação pagamentos"]

    APP4["Aplicação estoque"]

    USER --> DNS

    DNS --> VIP

    VIP --> ROUTER

    ROUTER --> APP1
    ROUTER --> APP2
    ROUTER --> APP3
    ROUTER --> APP4

    style VIP fill:#c8e6c9,stroke:#2e7d32,color:#111
```

O plano de endereçamento precisa reservar um IP estável para esse endpoint, mesmo quando os routers forem reinicializados ou movimentados entre servidores.

---

## 8.2. O wildcard precisa existir antes da instalação?

Sim. A documentação estabelece o wildcard como um dos requisitos de resolução DNS do IPI Bare Metal.

Existe ainda uma particularidade do instalador.

Se `ingressVIPs` não estiver informado explicitamente na configuração, o instalador pode utilizar a resolução de:

```text
test.apps.mgmt-01.example.com
```

Para determinar o endereço do Ingress.

Por esse motivo, uma validação útil durante a preparação é:

```bash
dig +short test.apps.mgmt-01.example.com
```

Resultado esperado:

```text
192.168.10.6
```

📖 [Additional installation configuration parameters — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-additional_install_config_parameters_install_a_bare_metal_ipi_cluster)

---

# 9. DNS corporativo e DNS interno do OpenShift

Existem duas perspectivas de DNS que precisam ser consideradas.

## 9.1. DNS externo ao cluster

É a infraestrutura DNS administrada fora do OpenShift.

Ela será responsável pela resolução dos nomes necessários durante a instalação e para o acesso dos clientes.

Exemplos:

```text
api.mgmt-01.example.com
*.apps.mgmt-01.example.com
master-01.mgmt-01.example.com
virt-01.mgmt-01.example.com
```

## 9.2. DNS administrado pelo cluster

A documentação informa que o OpenShift possui funcionalidades capazes de utilizar informações de associação dos nodes ao cluster para gerar registros A e AAAA.

Depois que os nodes são registrados na API, o cluster consegue distribuir informações dos nodes sem utilizar CoreDNS-mDNS.

Isso reduz o tráfego associado à resolução multicast.

```mermaid
flowchart TB

    subgraph OCP["Management Cluster"]

        NODE["Nodes registrados"]

        API["Kubernetes API"]

        INTERNAL["Infraestrutura DNS do cluster"]

        POD["Pod"]

        NODE --> API

        API --> INTERNAL

        POD --> INTERNAL

    end

    UPSTREAM["Servidores DNS upstream"]

    INTERNAL <-->|"UDP e TCP"| UPSTREAM

    CLIENT["Clientes externos"] --> UPSTREAM
```

## 9.3. DNS precisa funcionar em TCP e UDP

A documentação estabelece explicitamente que o CoreDNS precisa conseguir estabelecer comunicação TCP e UDP com os servidores DNS upstream.

Portanto, a matriz de firewall deve considerar:

| Origem | Destino | Porta | Protocolo |
|---|---|---:|---|
| Nodes OpenShift | DNS upstream | 53 | UDP |
| Nodes OpenShift | DNS upstream | 53 | TCP |
| Provisioner | DNS corporativo | 53 | UDP/TCP |
| Ambiente de bootstrap | DNS corporativo | 53 | UDP/TCP |

As duas últimas linhas representam a aplicação dessa necessidade de resolução ao ambiente de instalação conectado.

Uma configuração que permita exclusivamente consultas UDP pode produzir falhas difíceis de identificar.

### Validação

```bash
dig @192.168.10.2 api.mgmt-01.example.com
```

```bash
dig +tcp @192.168.10.2 api.mgmt-01.example.com
```

Os dois comandos devem conseguir obter a resposta correta.

---

# 10. Arquitetura DHCP no IPI Bare Metal

Esse é um dos pontos mais importantes para compreender o comportamento do instalador.

Podemos possuir dois ambientes DHCP completamente distintos:

1. DHCP da baremetal network.
2. DHCP da provisioning network.

Eles apresentam responsabilidades e ciclos de vida diferentes.

```mermaid
flowchart TB

    subgraph CORPORATE["Baremetal Network"]

        DHCP1["DHCP corporativo"]

        MIP["IP operacional do Master"]

        WIP["IP operacional do Worker"]

        PROVIP["IP do Provisioner"]

        DHCP1 --> MIP
        DHCP1 --> WIP
        DHCP1 --> PROVIP

    end

    subgraph PROVISIONING["Provisioning Network"]

        DHCP2["Ironic dnsmasq"]

        PXE1["NIC PXE Master"]

        PXE2["NIC PXE Worker"]

        DHCP2 --> PXE1
        DHCP2 --> PXE2

    end

    subgraph HOST["Mesmo servidor físico"]

        NIC1["Interface de provisionamento"]

        NIC2["Interface operacional"]

    end

    PXE1 --> NIC1

    MIP --> NIC2

    style CORPORATE fill:#e3f2fd,stroke:#1565c0,color:#111
    style PROVISIONING fill:#fff3e0,stroke:#ef6c00,color:#111
```

---

# 11. DHCP da Baremetal Network

Na instalação que utiliza DHCP para a rede operacional, a documentação orienta reservar endereços individuais para os servidores do cluster.

Isso permite que cada node mantenha um endereço estável.

## 11.1. Exemplo de inventário DHCP

| Hostname | MAC operacional | Endereço reservado |
|---|---|---|
| `provisioner.mgmt-01.example.com` | `00:11:22:33:10:07` | `192.168.10.7` |
| `master-01.mgmt-01.example.com` | `00:11:22:33:10:11` | `192.168.10.11` |
| `master-02.mgmt-01.example.com` | `00:11:22:33:10:12` | `192.168.10.12` |
| `master-03.mgmt-01.example.com` | `00:11:22:33:10:13` | `192.168.10.13` |
| `infra-01.mgmt-01.example.com` | `00:11:22:33:10:21` | `192.168.10.21` |
| `virt-01.mgmt-01.example.com` | `00:11:22:33:10:31` | `192.168.10.31` |

A estrutura exata da configuração depende do servidor DHCP utilizado pela organização.

O ponto principal é garantir que o endereço entregue permaneça consistente com o inventário físico e com os registros DNS.

## 11.2. Informações que devem ser planejadas

Para cada node, precisamos definir:

- Endereço IP.
- Prefixo ou máscara.
- Gateway.
- Servidores DNS.
- Hostname.
- Identificador utilizado pela reserva DHCP.
- Tempo de concessão conforme a política administrativa.

Em servidores com bonds, é particularmente importante identificar qual endereço MAC ou identificador de cliente DHCP será efetivamente utilizado pela configuração operacional.

O endereço MAC da interface de provisionamento pode ser diferente daquele utilizado para obter o endereço da baremetal network.

---

## 11.3. Exemplo conceitual de reserva

Uma definição de reserva DHCP poderia representar as seguintes informações:

```text
Hostname:
master-01.mgmt-01.example.com

Endereço reservado:
192.168.10.11

Identificação da interface:
00:11:22:33:10:11

Gateway:
192.168.10.1

DNS:
192.168.10.2
192.168.10.3
```

O objetivo é que cada inicialização do servidor produza uma identidade consistente.

Essa é uma preocupação especialmente importante quando os endereços dos nodes são utilizados como destinos de um balanceador administrado externamente.

A documentação também destaca que a interface de armazenamento deve possuir reserva DHCP ou endereço estático.

📖 [Reserving IP addresses for nodes with the DHCP server — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_reserving_ip_addresses_verify_bare_metal_ipi_prerequisites)

---

# 12. DHCP da Provisioning Network

A responsabilidade desse DHCP é permitir a inicialização do servidor físico no ambiente de provisionamento.

No modelo `Managed`, o instalador disponibiliza o componente `ironic-dnsmasq` com DHCP habilitado.

```yaml
platform:
  baremetal:
    provisioningNetwork: Managed

    provisioningNetworkCIDR: 172.22.0.0/24

    provisioningDHCPRange: "172.22.0.10,172.22.0.100"

    bootstrapProvisioningIP: 172.22.0.2

    clusterProvisioningIP: 172.22.0.3
```

## 12.1. Como um mesmo servidor pode possuir dois endereços DHCP?

Considere o seguinte servidor físico:

```mermaid
flowchart TB

    subgraph SERVER["Servidor Master 01"]

        BMC["BMC<br/>192.168.100.11"]

        PNIC["eno1<br/>172.22.0.15"]

        MNIC["bond0<br/>192.168.10.11"]

        OS["RHCOS"]

        PNIC --> OS

        MNIC --> OS

    end

    DHCP1["Ironic dnsmasq"] --> PNIC

    DHCP2["DHCP corporativo"] --> MNIC

    OOB["Rede de gerenciamento"] --> BMC
```

| Interface | IP | Finalidade |
|---|---|---|
| BMC | `192.168.100.11` | Gerenciamento físico |
| `eno1` | `172.22.0.15` | Provisionamento |
| `bond0` | `192.168.10.11` | Operação do node |

O endereço da interface de provisionamento atende ao processo de instalação.

O endereço da rede baremetal representa a conectividade operacional do node.

---

## 12.2. Comparação dos dois ambientes DHCP

| Característica | DHCP Baremetal | DHCP Provisioning Managed |
|---|---|---|
| Gerenciamento | Infraestrutura externa | Ironic |
| Rede | Roteável | Isolada |
| Endereço permanente dos nodes | Sim, por meio de reservas | Não é sua finalidade principal |
| Participação no PXE | Conforme arquitetura | Sim |
| Fornecimento de informações de boot | Conforme configuração | Sim |
| Hostname operacional | Recomendado | Não substitui o planejamento da identidade operacional |
| Outro DHCP na mesma rede | Conforme arquitetura corporativa | Não permitido no modelo Managed |

A documentação estabelece que, caso exista um servidor DHCP administrado externamente na provisioning network, o parâmetro deve ser configurado como:

```yaml
provisioningNetwork: Unmanaged
```

📖 [Dynamic Host Configuration Protocol (DHCP) requirements — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_dhcp_reqs_verify_bare_metal_ipi_prerequisites)

---

# 13. É possível instalar o OpenShift sem DHCP?

Sim. A arquitetura documentada permite uma implantação totalmente estática utilizando Virtual Media e configuração de rede por NMState.

Essa escolha precisa considerar separadamente a existência da provisioning network e o endereçamento da baremetal network.

## 13.1. Comparação dos modelos

| Modelo | DHCP Baremetal | DHCP Provisioning | Método de boot |
|---|---|---|---|
| IPI com Managed | Reservas DHCP ou configuração estática dos hosts | Gerenciado pelo Ironic | PXE ou estratégia compatível |
| IPI com Unmanaged | Conforme configuração operacional | Administrado externamente | PXE ou Virtual Media |
| IPI com Disabled e DHCP | DHCP corporativo | Não existe rede dedicada | Virtual Media |
| IPI totalmente estático | Não | Não | Virtual Media |

## 13.2. Exemplo de configuração estática de um host

```yaml
platform:
  baremetal:

    provisioningNetwork: Disabled

    apiVIPs:
      - 192.168.10.5

    ingressVIPs:
      - 192.168.10.6

    hosts:
      - name: master-01
        role: master

        bmc:
          address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
          username: "<usuario-bmc>"
          password: "<senha-bmc>"

        bootMACAddress: "00:11:22:33:10:11"

        networkConfig:

          interfaces:
            - name: eno1
              type: ethernet
              state: up

              ipv4:
                enabled: true
                dhcp: false

                address:
                  - ip: 192.168.10.11
                    prefix-length: 24

          dns-resolver:
            config:
              server:
                - 192.168.10.2
                - 192.168.10.3

          routes:
            config:
              - destination: 0.0.0.0/0
                next-hop-address: 192.168.10.1
                next-hop-interface: eno1
                table-id: 254
```

Esse fragmento demonstra a configuração de um host. Uma instalação totalmente estática ainda precisa contemplar as configurações completas do bootstrap, dos serviços de provisionamento e dos demais servidores.

## 13.3. Qual modelo eu utilizaria em produção?

Para uma infraestrutura corporativa nova, avaliaria as duas alternativas:

### DHCP com reservas fixas

Vantagens:

- Centralização do inventário de endereços.
- Distribuição automatizada dos hostnames.
- Menor quantidade de configurações individuais no NMState.
- Facilidade de atualização centralizada dos parâmetros de rede.

Cuidados:

- Disponibilidade do serviço DHCP.
- Consistência das reservas.
- Identificação correta da interface que realiza a solicitação.
- Dependências durante inicializações e renovações.

### Endereçamento estático com NMState

Vantagens:

- Configuração declarativa e explícita dos endereços.
- Independência do DHCP para o endereçamento operacional.
- Facilidade de versionamento das definições.
- Integração com uma estratégia de instalação automatizada.

Cuidados:

- Registros PTR válidos.
- Configuração individual de cada host.
- Correspondência entre nomes e interfaces.
- Validação do YAML.
- Compatibilidade com o método de inicialização utilizado.

Para nosso futuro laboratório, a instalação com endereçamento estático e Redfish Virtual Media é particularmente interessante por permitir estudar detalhadamente as dependências de rede do ambiente físico.

---

# 14. API VIP — Virtual IP da API Kubernetes

## 14.1. O que é um VIP?

Um Virtual IP é um endereço utilizado como ponto estável de acesso a um serviço.

Considere três masters:

```text
Master 01: 192.168.10.11
Master 02: 192.168.10.12
Master 03: 192.168.10.13
```

Se os usuários precisassem acessar individualmente cada master, teríamos três possíveis destinos administrativos.

O API VIP fornece um endereço único:

```text
192.168.10.5
```

O DNS fornece o nome correspondente:

```text
api.mgmt-01.example.com
```

```mermaid
flowchart TB

    USER["Administrador"]

    DNS["api.mgmt-01.example.com"]

    VIP["API VIP<br/>192.168.10.5:6443"]

    LB["Mecanismo de balanceamento da API"]

    M1["Master 01<br/>192.168.10.11:6443"]

    M2["Master 02<br/>192.168.10.12:6443"]

    M3["Master 03<br/>192.168.10.13:6443"]

    USER --> DNS

    DNS --> VIP

    VIP --> LB

    LB --> M1
    LB --> M2
    LB --> M3

    style VIP fill:#bbdefb,stroke:#1565c0,color:#111
```

O VIP fornece uma identidade de rede estável, enquanto o mecanismo de balanceamento seleciona os destinos que atenderão às conexões.

---

## 14.2. Configuração no install-config.yaml

```yaml
platform:
  baremetal:

    apiVIPs:
      - 192.168.10.5
```

Observe que o parâmetro recebe um endereço IP.

A documentação orienta utilizar o endereço virtual em vez do FQDN nesse campo.

Exemplo correto:

```yaml
apiVIPs:
  - 192.168.10.5
```

Exemplo incompatível com essa orientação:

```yaml
apiVIPs:
  - api.mgmt-01.example.com
```

O endereço precisa ser reservado dentro da rede definida por `machineNetwork`, considerando o modelo convencional de configuração dos VIPs do IPI.

Caso o valor não seja fornecido, a documentação informa que o instalador pode utilizar o DNS para determinar o endereço correspondente a:

```text
api.mgmt-01.example.com
```

Para facilitar a auditoria da configuração, minha preferência seria declarar explicitamente os VIPs no arquivo e manter os registros DNS coerentes com esses valores.

📖 [Additional installation configuration parameters — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-additional_install_config_parameters_install_a_bare_metal_ipi_cluster)

---

## 14.3. Quais serviços utilizam o endpoint administrativo?

No modelo de balanceamento documentado, existem dois serviços importantes associados à infraestrutura de API.

| Porta | Serviço | Consumidor |
|---:|---|---|
| 6443/TCP | OpenShift/Kubernetes API | Administradores e componentes do cluster |
| 22623/TCP | Machine Config API | Nodes do OpenShift durante a obtenção de configurações |

Essa distinção é importante porque um servidor pode alcançar a API Kubernetes e ainda assim apresentar problemas durante sua inicialização por não alcançar o serviço de configuração.

---

# 15. Machine Config Server e a porta 22623

Essa é uma das dependências mais importantes durante o bootstrap dos servidores OpenShift.

## 15.1. Finalidade

A documentação identifica a porta `22623/TCP` como utilizada pelo serviço que pode disponibilizar configurações Ignition necessárias à inicialização dos nodes.

O endereço funcional normalmente associado à comunicação interna utiliza o domínio da API interna do cluster.

A infraestrutura de balanceamento deve permitir que os nodes alcancem esse serviço durante as etapas necessárias da instalação.

```mermaid
flowchart TB

    M1["Novo servidor Master"]

    W1["Novo servidor Worker"]

    ENDPOINT["Endpoint interno de configuração"]

    LB["Balanceamento TCP 22623"]

    BOOT["Bootstrap<br/>Machine Config Service"]

    CP1["Master 01<br/>22623"]

    CP2["Master 02<br/>22623"]

    CP3["Master 03<br/>22623"]

    M1 --> ENDPOINT
    W1 --> ENDPOINT

    ENDPOINT --> LB

    LB --> BOOT
    LB --> CP1
    LB --> CP2
    LB --> CP3

    style BOOT fill:#fff3e0,stroke:#ef6c00,color:#111
```

O conjunto de destinos varia conforme a fase da instalação e o modelo de balanceamento utilizado.

---

## 15.2. Diferença entre 6443 e 22623

| Característica | 6443 | 22623 |
|---|---|---|
| Serviço | Kubernetes API | Machine Config API |
| Administração por `oc` | Sim | Não |
| Comunicação dos componentes Kubernetes | Sim | Função específica de configuração |
| Disponibilização de configurações Ignition | Não é a finalidade do serviço | Sim |
| Acesso por usuários externos autorizados | Sim | Não deve ser disponibilizado a esses usuários |
| Acesso pelos nodes do OpenShift | Sim | Sim |

A documentação é explícita ao estabelecer que, em um balanceador administrado pelo usuário, a porta de frontend `22623` deve ser acessível somente pelos nodes OpenShift.

> **Alerta de segurança:** não publique a porta `22623` indiscriminadamente para usuários externos ou para a internet. Sua finalidade é atender à infraestrutura de configuração dos nodes.

---

## 15.3. Cenário típico de falha

Imagine:

```text
DNS da API:             OK
Acesso TCP 6443:        OK
Acesso TCP 22623:       FALHA
BMC:                    OK
Instalação do RHCOS:    OK
Ingresso do worker:     FALHA
```

Essa combinação é possível porque a máquina já foi provisionada fisicamente, mas ainda depende das configurações necessárias à sua inicialização como node OpenShift.

É importante distinguir:

1. A entrega da imagem Live pelo Ironic.
2. A instalação do RHCOS no disco.
3. A obtenção das configurações de inicialização.
4. A comunicação posterior com a API Kubernetes.

Cada estágio possui requisitos próprios de conectividade.

---

# 16. Ingress VIP — Endereço virtual das aplicações

## 16.1. Finalidade

O Ingress VIP fornece um endereço estável para os serviços publicados pelo Ingress Controller do OpenShift.

No exemplo:

```text
Ingress VIP: 192.168.10.6
```

Registro DNS:

```text
*.apps.mgmt-01.example.com
```

Configuração:

```yaml
platform:
  baremetal:

    ingressVIPs:
      - 192.168.10.6
```

## 16.2. Fluxo de acesso

Considere o acesso à console:

```text
https://console-openshift-console.apps.mgmt-01.example.com
```

```mermaid
sequenceDiagram

    autonumber

    participant U as Navegador

    participant D as DNS

    participant VIP as Ingress VIP

    participant LB as Load Balancer

    participant R as OpenShift Router

    participant APP as Backend da Console

    U->>D: Resolve hostname da console

    D-->>U: 192.168.10.6

    U->>VIP: Conexão TCP 443

    VIP->>LB: Encaminhamento

    LB->>R: Seleção de router disponível

    R->>R: Identifica Route correspondente

    R->>APP: Encaminha requisição

    APP-->>U: Resposta da aplicação pelo caminho estabelecido
```

## 16.3. Onde estão os routers?

Por padrão, a documentação identifica os workers como os nodes que executam os pods do Ingress Controller.

Em uma arquitetura com servidores de infraestrutura dedicados, podemos planejar o posicionamento dos routers nesses servidores.

Exemplo:

| Node | IP | Função |
|---|---|---|
| Infra 01 | `192.168.10.21` | Ingress |
| Infra 02 | `192.168.10.22` | Ingress |
| Infra 03 | `192.168.10.23` | Ingress |

Essa movimentação exige que o balanceador esteja configurado de forma compatível com os hosts realmente elegíveis para executar os routers.

A documentação alerta que uma mudança de posicionamento para um node ausente dos destinos do balanceador administrado pelo usuário pode causar indisponibilidade.

> **O backend do Ingress deve acompanhar o posicionamento real dos Ingress Controllers.**

📖 [Services for a user-managed load balancer — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-nw_osp_services_external_load_balancer_install_a_bare_metal_ipi_cluster)

---

# 17. API VIP versus Ingress VIP

Embora ambos representem endereços virtuais, possuem consumidores e responsabilidades diferentes.

| Característica | API VIP | Ingress VIP |
|---|---|---|
| Endereço do exemplo | `192.168.10.5` | `192.168.10.6` |
| DNS principal | `api.mgmt-01.example.com` | `*.apps.mgmt-01.example.com` |
| Porta principal | 6443 | 443 e 80 |
| Serviço adicional relevante | Machine Config API 22623 | Health check dos routers em 1936 |
| Backend permanente | Control plane nodes | Nodes com Ingress Controller |
| Administração por `oc` | Sim | Não é o destino principal da API |
| Console web | Depende da API para funcionamento | Publicada pelo Ingress |
| Aplicações | Administração de seus objetos | Acesso aos serviços publicados |

## 17.1. Por que uma falha em um VIP não implica necessariamente falha no outro?

Considere:

```text
API VIP:     Operacional
Ingress VIP: Indisponível
```

Podemos observar:

```bash
oc get nodes
```

Funcionando normalmente, enquanto a console web e as aplicações publicadas por Routes estão indisponíveis.

Agora considere:

```text
API VIP:     Indisponível
Ingress VIP: Operacional
```

Algumas aplicações existentes podem continuar atendendo requisições, enquanto as operações administrativas pela API apresentam falhas.

Isso depende da continuidade dos routers, dos backends e das demais dependências das aplicações.

---

# 18. Balanceamento padrão do IPI Bare Metal

Uma das principais vantagens do modelo IPI é a possibilidade de utilizar o mecanismo de balanceamento padrão disponibilizado pela plataforma.

A documentação também oferece a possibilidade de substituí-lo, total ou parcialmente, por um balanceador administrado pelo usuário.

## 18.1. Precisamos obrigatoriamente de um F5 ou HAProxy externo?

**Não.**

A existência de um balanceador externo previamente configurado não é uma exigência universal do modelo IPI Bare Metal.

O procedimento permite utilizar a solução de balanceamento padrão e configurar os endereços virtuais correspondentes.

```yaml
platform:
  baremetal:

    apiVIPs:
      - 192.168.10.5

    ingressVIPs:
      - 192.168.10.6
```

A responsabilidade do administrador inclui:

- Reservar os endereços apropriados.
- Configurar o DNS.
- Garantir conectividade adequada.
- Evitar conflitos de IP.
- Garantir que a infraestrutura física permita o funcionamento dos serviços.

## 18.2. VIP e Load Balancer são a mesma coisa?

Não.

São conceitos relacionados, mas possuem funções diferentes.

```mermaid
flowchart LR

    DNS["Nome DNS"]

    VIP["Endereço virtual"]

    LB["Mecanismo de distribuição"]

    B1["Backend 01"]

    B2["Backend 02"]

    B3["Backend 03"]

    DNS --> VIP

    VIP --> LB

    LB --> B1
    LB --> B2
    LB --> B3
```

| Elemento | Função |
|---|---|
| DNS | Identificar o endereço de destino |
| VIP | Disponibilizar um endereço estável |
| Load Balancer | Distribuir conexões |
| Health Check | Determinar quais destinos podem receber conexões |
| Backend | Executar o serviço solicitado |

Em uma investigação de indisponibilidade, precisamos verificar separadamente a resolução do endereço, a entrega do tráfego ao VIP e a disponibilidade dos backends.

## 18.3. Limite da descrição dos mecanismos internos

As referências específicas de instalação 4.22 utilizadas nesta aula confirmam o balanceador padrão, os parâmetros de VIP e a alternativa de balanceamento administrado pelo usuário.

Entretanto, não apresentaram detalhamento suficiente para estabelecer, em todas as configurações IPI Bare Metal 4.22:

- O processo interno exato de eleição do proprietário de cada VIP.
- A implementação específica de Keepalived e VRRP.
- A localização exata de cada instância interna de HAProxy.
- Os intervalos utilizados para o failover dos VIPs.
- A sequência de anúncios ARP durante cada transição.

Por esse motivo, os diagramas desta aula representam a arquitetura funcional do balanceamento. Os detalhes internos desses mecanismos precisam de validação documental específica antes de serem utilizados como procedimento de troubleshooting ou configuração de firewall.

---

# 19. Balanceamento administrado externamente — User-managed Load Balancer

Em ambientes corporativos, é comum já existir uma infraestrutura centralizada de balanceamento.

Por exemplo:

- Appliances F5.
- Infraestrutura dedicada de HAProxy.
- Appliances virtuais ou físicos utilizados pela organização.

A documentação do OpenShift 4.22 estabelece suporte à utilização de balanceadores administrados pelo usuário para os seguintes serviços:

- Ingress Controller.
- OpenShift API.
- OpenShift MachineConfig API.

É possível escolher um serviço ou todos eles, conforme a arquitetura.

A configuração externa somente do Ingress Controller é apresentada como uma alternativa comum.

📖 [Services for a user-managed load balancer — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-nw_osp_services_external_load_balancer_install_a_bare_metal_ipi_cluster)

---

## 19.1. Arquitetura com balanceador externo

```mermaid
flowchart TB

    ADMIN["Administradores"]

    NODES["Nodes OpenShift"]

    USERS["Usuários"]

    subgraph LB["Infraestrutura de Load Balancing"]

        FRONTAPI["192.168.10.5<br/>TCP 6443"]

        FRONTMCS["192.168.10.5<br/>TCP 22623"]

        FRONTAPP["192.168.10.6<br/>TCP 80 e 443"]

    end

    subgraph MASTER["Control Plane Nodes"]

        M1["Master 01"]

        M2["Master 02"]

        M3["Master 03"]

    end

    subgraph INFRA["Nodes com Ingress Controller"]

        I1["Infra 01"]

        I2["Infra 02"]

        I3["Infra 03"]

    end

    ADMIN --> FRONTAPI

    NODES --> FRONTAPI

    NODES --> FRONTMCS

    USERS --> FRONTAPP

    FRONTAPI --> MASTER

    FRONTMCS --> MASTER

    FRONTAPP --> INFRA

    style LB fill:#e3f2fd,stroke:#1565c0,color:#111
    style MASTER fill:#fff3e0,stroke:#ef6c00,color:#111
    style INFRA fill:#c8e6c9,stroke:#2e7d32,color:#111
```

## 19.2. Requisitos de conectividade

A documentação de reserva de IPs para bare metal estabelece que os serviços de balanceamento externo e os control plane nodes devem utilizar a mesma rede de camada 2 e a mesma VLAN quando VLANs forem utilizadas para essa comunicação.

Essa condição precisa ser considerada especialmente na integração com balanceadores corporativos que atendem vários segmentos de rede.

O desenho da interface de backend do balanceador precisa respeitar essa exigência.

Além disso:

- Os IPs dos control plane nodes utilizados como backends devem permanecer estáveis.
- Os nodes de Ingress precisam estar corretamente definidos.
- Os serviços devem ser monitorados individualmente.
- A configuração do fabricante precisa ser compatível com o comportamento esperado pela instalação.

📖 [Reserving IP addresses for nodes with the DHCP server — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_reserving_ip_addresses_verify_bare_metal_ipi_prerequisites)

---

# 20. Matriz de configuração dos balanceadores

Esta é uma das tabelas mais importantes para utilizar em uma reunião com a equipe de redes.

Os valores de frontend são exemplos aplicados ao nosso projeto.

| Serviço | Frontend | Porta | Backend | Porta de backend |
|---|---|---:|---|---:|
| API OpenShift | `192.168.10.5` | 6443 | Masters | 6443 |
| Machine Config API | `192.168.10.5` | 22623 | Masters | 22623 |
| Ingress HTTP | `192.168.10.6` | 80 | Nodes com routers | 80 |
| Ingress HTTPS | `192.168.10.6` | 443 | Nodes com routers | 443 |

Durante o bootstrap, também devem ser consideradas as dependências temporárias relacionadas à Bootstrap VM, conforme o fluxo de balanceamento utilizado.

## 20.1. Pool de API

```text
Virtual Server:
192.168.10.5:6443

Pool:
192.168.10.11:6443
192.168.10.12:6443
192.168.10.13:6443
```

## 20.2. Pool de Machine Config API

```text
Virtual Server:
192.168.10.5:22623

Pool:
192.168.10.11:22623
192.168.10.12:22623
192.168.10.13:22623
```

## 20.3. Pool de Ingress HTTP

```text
Virtual Server:
192.168.10.6:80

Pool:
192.168.10.21:80
192.168.10.22:80
192.168.10.23:80
```

## 20.4. Pool de Ingress HTTPS

```text
Virtual Server:
192.168.10.6:443

Pool:
192.168.10.21:443
192.168.10.22:443
192.168.10.23:443
```

Os exemplos de Ingress consideram que os routers já estão posicionados nos servidores de infraestrutura.

Se estiverem executando nos workers, os endereços dos backends deverão representar esses workers.

---

# 21. Health Checks do balanceador

Um balanceador de produção precisa conseguir identificar se o serviço de destino está em condições de receber novas conexões.

Verificar somente se uma porta TCP está aberta pode fornecer uma visão insuficiente sobre a disponibilidade do serviço.

A documentação de configuração do balanceador externo fornece exemplos específicos de health checks para os componentes do OpenShift.

## 21.1. Matriz de health checks documentada

| Serviço | Protocolo | Porta | Endpoint | Intervalo | Timeout | Rise | Fall |
|---|---|---:|---|---:|---:|---:|---:|
| Kubernetes API | HTTPS | 6443 | `/readyz` | 10 s | 10 s | 2 | 2 |
| Machine Config API | HTTPS | 22623 | `/healthz` | 10 s | 10 s | 2 | 2 |
| Ingress Controller | HTTP | 1936 | `/healthz/ready` | 10 s | 5 s | 2 | 2 |

Esses valores são exemplos fornecidos pela documentação e devem ser adaptados às funcionalidades e à sintaxe do balanceador utilizado.

📖 [Configuring a user-managed load balancer — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-nw_osp_configuring_external_load_balancer_ipi_install_installation_workflow)

---

## 21.2. Health check do Kubernetes API Server

Exemplo:

```text
https://192.168.10.11:6443/readyz
```

O objetivo é identificar se a instância do API Server está pronta para atender às requisições consideradas pelo mecanismo de readiness.

Consulta de diagnóstico:

```bash
curl -k https://192.168.10.11:6443/readyz
```

Exemplo de resposta saudável:

```text
ok
```

Para uma investigação administrativa por meio do próprio cluster:

```bash
oc get --raw='/readyz?verbose'
```

A consulta permite observar os resultados disponibilizados pelo endpoint de readiness.

A opção `-k` dos exemplos de `curl` ignora a validação do certificado TLS e deve ser utilizada somente para diagnóstico controlado. A validação de produção deve considerar a cadeia de confiança adequada.

---

## 21.3. Health check do Machine Config Server

Exemplo:

```text
https://192.168.10.11:22623/healthz
```

Consulta de diagnóstico realizada a partir de uma origem autorizada:

```bash
curl -k -o /dev/null \
  -s \
  -w '%{http_code}\n' \
  https://192.168.10.11:22623/healthz
```

Resultado esperado para um backend saudável:

```text
200
```

Observe que estamos verificando a saúde do serviço.

Não precisamos solicitar o conteúdo de configuração Ignition de um node para validar esse endpoint.

---

## 21.4. Health check do Ingress Controller

Exemplo:

```text
http://192.168.10.21:1936/healthz/ready
```

Consulta:

```bash
curl -o /dev/null \
  -s \
  -w '%{http_code}\n' \
  http://192.168.10.21:1936/healthz/ready
```

Resultado esperado:

```text
200
```

A porta `1936` é utilizada pelo health check do router no exemplo documentado.

O tráfego dos usuários continua sendo encaminhado para as portas `80` e `443`.

```mermaid
flowchart LR

    LB["Load Balancer"]

    ROUTER["Ingress Controller"]

    USER["Usuário"]

    USER -->|"HTTPS 443"| LB

    LB -->|"Tráfego HTTP 80 ou HTTPS 443"| ROUTER

    LB -.->|"Health Check HTTP 1936"| ROUTER
```

Não há necessidade de disponibilizar esse endpoint de verificação ao público geral.

---

## 21.5. Como interpretar Rise e Fall?

Considere:

```text
Intervalo: 10 segundos
Rise: 2
Fall: 2
```

Conceitualmente:

- Duas verificações malsucedidas consecutivas podem retirar um destino da rotação.
- Duas verificações bem-sucedidas consecutivas podem permitir seu retorno.

O tempo efetivo dependerá do momento da falha, do timeout, do algoritmo do balanceador e de como ele implementa essas verificações.

Não devemos transformar o intervalo multiplicado pelo número de verificações em uma garantia universal de tempo de recuperação.

---

# 22. Exemplo de configuração de HAProxy externo

A documentação utiliza exemplos de HAProxy em modo TCP para demonstrar a configuração de balanceamento.

A seguir, apresentaremos uma adaptação para nosso ambiente.

> **Importante:** este exemplo representa os serviços e destinos permanentes do cluster. Não é uma configuração integral pronta para implantação. O fluxo de instalação deve contemplar também os destinos temporários, a disponibilidade dos próprios balanceadores e a seleção correta do modo de balanceamento no IPI.

## 22.1. Balanceamento da API

```haproxy
listen mgmt-01-api-6443
    bind 192.168.10.5:6443
    mode tcp
    balance roundrobin

    option httpchk
    http-check connect ssl
    http-check send meth GET uri /readyz
    http-check expect status 200

    server master-01 192.168.10.11:6443 check inter 10s rise 2 fall 2
    server master-02 192.168.10.12:6443 check inter 10s rise 2 fall 2
    server master-03 192.168.10.13:6443 check inter 10s rise 2 fall 2
```

### Significado dos parâmetros

| Parâmetro | Finalidade |
|---|---|
| `bind` | Endereço e porta de frontend |
| `mode tcp` | Encaminhamento no nível de transporte |
| `balance roundrobin` | Distribuição de conexões entre destinos elegíveis |
| `option httpchk` | Habilita verificações HTTP |
| `http-check connect ssl` | Utiliza TLS na conexão de verificação |
| `/readyz` | Endpoint de readiness da API |
| `expect status 200` | Considera a resposta HTTP 200 como saudável |
| `rise 2` | Verificações necessárias para retorno |
| `fall 2` | Verificações necessárias para retirada |

A configuração definitiva deve incluir o tratamento adequado de timeout, certificados, confiança TLS, logging e demais parâmetros exigidos pela versão do HAProxy utilizada.

---

## 22.2. Balanceamento do Machine Config Server

```haproxy
listen mgmt-01-machine-config-22623
    bind 192.168.10.5:22623
    mode tcp
    balance roundrobin

    option httpchk
    http-check connect ssl
    http-check send meth GET uri /healthz
    http-check expect status 200

    server master-01 192.168.10.11:22623 check inter 10s rise 2 fall 2
    server master-02 192.168.10.12:22623 check inter 10s rise 2 fall 2
    server master-03 192.168.10.13:22623 check inter 10s rise 2 fall 2
```

O acesso ao frontend desse serviço precisa permanecer restrito aos nodes autorizados do OpenShift, conforme os requisitos de segurança documentados.

---

## 22.3. Balanceamento do Ingress HTTPS

```haproxy
listen mgmt-01-ingress-443
    bind 192.168.10.6:443
    mode tcp
    balance roundrobin

    option httpchk
    http-check connect
    http-check send meth GET uri /healthz/ready
    http-check expect status 200

    server infra-01 192.168.10.21:443 check port 1936 inter 10s rise 2 fall 2
    server infra-02 192.168.10.22:443 check port 1936 inter 10s rise 2 fall 2
    server infra-03 192.168.10.23:443 check port 1936 inter 10s rise 2 fall 2
```

Observe a diferença entre:

```text
Porta do serviço:      443
Porta de health check: 1936
```

O balanceador utiliza o endpoint de readiness do Ingress Controller para decidir se o destino está disponível.

---

## 22.4. Balanceamento do Ingress HTTP

```haproxy
listen mgmt-01-ingress-80
    bind 192.168.10.6:80
    mode tcp
    balance roundrobin

    option httpchk
    http-check connect
    http-check send meth GET uri /healthz/ready
    http-check expect status 200

    server infra-01 192.168.10.21:80 check port 1936 inter 10s rise 2 fall 2
    server infra-02 192.168.10.22:80 check port 1936 inter 10s rise 2 fall 2
    server infra-03 192.168.10.23:80 check port 1936 inter 10s rise 2 fall 2
```

Esses exemplos são adaptações didáticas das funções apresentadas pela documentação oficial. Não foram executados ou validados em uma instância específica do HAProxy.

A Red Hat ressalta que as configurações de balanceamento dependem do fabricante e que os exemplos devem ser utilizados como orientação.

---

# 23. O balanceamento durante o bootstrap

Essa é uma das etapas mais importantes da instalação.

Durante o início do deployment, os servidores de control plane ainda não possuem todos os seus componentes permanentemente operacionais.

A infraestrutura temporária da Bootstrap VM participa da formação do cluster.

A documentação de configuração do balanceador administrado pelo usuário apresenta exemplos com a inclusão do bootstrap nos serviços das portas `6443` e `22623`.

## 23.1. Fase inicial

```mermaid
flowchart TB

    API["Frontend API<br/>6443"]

    MCS["Frontend Machine Config<br/>22623"]

    BOOT["Bootstrap VM<br/>192.168.10.8"]

    M1["Master 01<br/>192.168.10.11"]

    M2["Master 02<br/>192.168.10.12"]

    M3["Master 03<br/>192.168.10.13"]

    API --> BOOT
    API --> M1
    API --> M2
    API --> M3

    MCS --> BOOT
    MCS --> M1
    MCS --> M2
    MCS --> M3

    style BOOT fill:#fff3e0,stroke:#ef6c00,color:#111
```

Um exemplo de backend temporário para API seria:

```haproxy
server bootstrap 192.168.10.8:6443 check inter 10s rise 2 fall 2
```

E para Machine Config API:

```haproxy
server bootstrap 192.168.10.8:22623 check inter 10s rise 2 fall 2
```

Essas entradas representam o modelo externo durante a fase em que o bootstrap participa do serviço. Devem ser compatibilizadas com o procedimento efetivo de instalação escolhido.

## 23.2. Fase de transição

À medida que os masters são configurados, seus componentes passam a disponibilizar os serviços permanentes.

```mermaid
sequenceDiagram

    autonumber

    participant INST as Instalador

    participant BOOT as Bootstrap VM

    participant LB as Load Balancer

    participant M1 as Master 01

    participant M2 as Master 02

    participant M3 as Master 03

    INST->>BOOT: Inicialização do ambiente temporário

    LB->>BOOT: Verificação dos serviços disponíveis

    BOOT->>M1: Configuração inicial

    BOOT->>M2: Configuração inicial

    BOOT->>M3: Configuração inicial

    M1-->>LB: Serviços operacionais

    M2-->>LB: Serviços operacionais

    M3-->>LB: Serviços operacionais

    INST->>INST: Transferência do gerenciamento

    INST->>BOOT: Remoção da Bootstrap VM

    LB->>M1: Tráfego permanente

    LB->>M2: Tráfego permanente

    LB->>M3: Tráfego permanente
```

## 23.3. Fase permanente

Depois que o bootstrap é concluído e a VM temporária é removida, o ambiente permanente precisa atender às requisições sem depender daquele endereço.

```mermaid
flowchart TB

    API["API VIP<br/>6443"]

    MCS["Machine Config API<br/>22623"]

    M1["Master 01"]

    M2["Master 02"]

    M3["Master 03"]

    API --> M1
    API --> M2
    API --> M3

    MCS --> M1
    MCS --> M2
    MCS --> M3
```

Em uma configuração de balanceamento externo com backends mantidos manualmente, a entrada temporária de bootstrap deverá ser tratada conforme o procedimento de transição, evitando mantê-la como destino permanente.

---

# 24. Diferença entre o balanceador padrão e o balanceador externo

## 24.1. Modelo padrão da plataforma

```mermaid
flowchart TB

    DNS["DNS externo"]

    subgraph CLUSTER["OpenShift IPI Bare Metal"]

        API["API VIP"]

        INGRESS["Ingress VIP"]

        INTERNAL["Balanceamento administrado pela plataforma"]

        CP["Control Plane"]

        ROUTERS["Ingress Controllers"]

        API --> INTERNAL
        INGRESS --> INTERNAL

        INTERNAL --> CP
        INTERNAL --> ROUTERS

    end

    DNS --> API
    DNS --> INGRESS
```

### Vantagens

- Menor dependência inicial de equipamentos externos.
- Integração com o fluxo de implantação da plataforma.
- Menor quantidade de pools externos mantidos pela equipe.
- Simplificação do laboratório.

### Cuidados

- Disponibilidade da infraestrutura que hospeda os VIPs.
- Rede de camada 2 compatível com o mecanismo utilizado.
- Ausência de conflitos de endereçamento.
- Conhecimento dos mecanismos internos para troubleshooting.

---

## 24.2. Modelo com balanceamento externo

```mermaid
flowchart TB

    DNS["DNS externo"]

    subgraph LB["Infraestrutura corporativa"]

        API["Virtual Server API"]

        MCS["Virtual Server Machine Config"]

        APPS["Virtual Server Ingress"]

    end

    subgraph OCP["OpenShift"]

        MASTERS["Control Plane Nodes"]

        ROUTERS["Ingress Controller Nodes"]

    end

    DNS --> LB

    API --> MASTERS

    MCS --> MASTERS

    APPS --> ROUTERS
```

### Vantagens

- Integração com infraestrutura corporativa existente.
- Monitoramento centralizado dos serviços de balanceamento.
- Controle detalhado dos health checks.
- Possibilidade de políticas administrativas padronizadas.
- Integração com processos existentes de rede e segurança.

### Cuidados

- Dependência da disponibilidade dos próprios balanceadores.
- Necessidade de manter os pools atualizados.
- Coordenação durante bootstrap e operações posteriores.
- Configuração correta das portas e controles de acesso.
- Validação de mudanças no posicionamento dos routers.
- Coordenação com a equipe responsável pelos appliances.

## 24.3. Comparação

| Característica | Balanceamento padrão | Balanceamento externo |
|---|---|---|
| Administração | Plataforma OpenShift | Equipe responsável pelo LB |
| Infraestrutura adicional | Conforme desenho padrão | Necessária |
| Configuração dos backends | Administrada pela plataforma conforme seu mecanismo | Responsabilidade externa |
| Health checks | Conforme implementação da plataforma | Configuráveis no equipamento |
| Integração com F5 corporativo | Não necessária | Possível |
| Dependência da equipe de redes | Menor para administração de pools | Maior |
| Possibilidade de substituir somente Ingress | Não se aplica | Sim |
| Possibilidade de substituir API e Machine Config | Não se aplica | Sim |

### Qual modelo utilizaria no nosso laboratório?

Minha escolha inicial seria o balanceamento padrão do IPI Bare Metal.

Isso permitirá estudar o comportamento nativo do cluster antes de introduzir dependências adicionais.

Para produção, avaliaria a integração com um balanceador externo caso a organização já possua uma infraestrutura altamente disponível, monitorada e administrada por uma equipe especializada.

Também consideraria um desenho híbrido, mantendo o mecanismo padrão para a API administrativa e utilizando balanceamento externo para o Ingress.

---

# 25. Como o OpenShift identifica o endereço IP correto dos nodes?

Esse é um aspecto particularmente importante em servidores com várias NICs, VLANs e bonds.

Considere um worker físico com os seguintes endereços:

| Interface | IP | Finalidade |
|---|---|---|
| `eno1` | `172.22.0.15` | Provisionamento |
| `bond0` ou interface operacional correspondente | `192.168.10.31` | Rede principal |
| `bond1.40` | `192.168.40.31` | Storage |
| `bond1.50` | `192.168.50.31` | Migração |

A pergunta é:

**Como o OpenShift determina qual desses endereços deverá representar o node na infraestrutura administrativa?**

## 25.1. O componente baremetal-runtimecfg

A documentação do OpenShift 4.22 apresenta o componente `baremetal-runtimecfg`, responsável pela lógica de seleção de endereços entre a infraestrutura física e o control plane Kubernetes.

A ferramenta considera:

1. O parâmetro `NODEIP_HINT`.
2. Os endereços dos VIPs de API e Ingress.
3. A identificação de um endereço na mesma sub-rede.
4. Na ausência de correspondência, a interface associada à rota padrão.

```mermaid
flowchart TD

    START["Servidor com múltiplos endereços"]

    CHECK["Avaliar NODEIP_HINT e VIPs"]

    MATCH{"Existe IP na sub-rede correspondente?"}

    SELECT["Selecionar endereço candidato"]

    ROUTE["Consultar rota padrão"]

    ROUTEIP["Selecionar IP da interface da rota padrão"]

    END["Endereço operacional do node"]

    START --> CHECK

    CHECK --> MATCH

    MATCH -->|Sim| SELECT

    MATCH -->|Não| ROUTE

    ROUTE --> ROUTEIP

    SELECT --> END

    ROUTEIP --> END
```

A ferramenta utiliza ainda critérios de prioridade para ordenar endereços candidatos.

Entre eles:

- Prioridade da rota padrão.
- Índice da interface.
- Família do endereço.
- Sub-rede contendo o gateway padrão.
- Características do endereço.
- Ordenação estável.

A documentação alerta para potenciais problemas quando uma interface principal, como `br-ex`, possui múltiplos endereços IP na mesma sub-rede.

📖 [The baremetal-runtimecfg tool — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_baremetal_runtimecfg_ip_assignment_install_a_bare_metal_ipi_cluster)

---

## 25.2. Exemplo de seleção correta

```text
API VIP:       192.168.10.5
Ingress VIP:   192.168.10.6

IP principal:  192.168.10.31
IP storage:    192.168.40.31
IP migration:  192.168.50.31
```

A interface operacional fornece um endereço na mesma sub-rede dos VIPs.

Esse desenho facilita a identificação do IP principal esperado.

## 25.3. Exemplo de configuração potencialmente problemática

```text
br-ex:
  192.168.10.31/24
  192.168.10.131/24
```

Se ambos os endereços puderem ser considerados candidatos, os critérios de ordenação poderão influenciar o endereço efetivamente selecionado durante a inicialização.

Isso pode introduzir inconsistências entre:

- Endereço esperado no DNS.
- Reserva DHCP.
- Endereço configurado no balanceador.
- Endereço registrado no Kubernetes.
- Identidade operacional do servidor.

Para nossa arquitetura, devemos reduzir ambiguidades no endereçamento principal e planejar conscientemente os endereços secundários.

---

# 26. Integração com MetalLB e futuros Hosted Clusters

Agora precisamos relacionar o que estamos aprendendo com a arquitetura final do projeto.

O Management Cluster possuirá seus próprios endpoints administrativos.

Posteriormente, cada Hosted Cluster também precisará de mecanismos de publicação de seus serviços.

## 26.1. Exemplo de inventário futuro

| Cluster | Endpoint | IP ilustrativo |
|---|---|---|
| Management | `api.mgmt-01.example.com` | `192.168.10.5` |
| Management | `*.apps.mgmt-01.example.com` | `192.168.10.6` |
| HCP Produção 01 | `api.hcp-prod-01.example.com` | `192.168.10.101` |
| HCP Produção 01 | `*.apps.hcp-prod-01.example.com` | `192.168.10.102` |
| HCP Produção 02 | `api.hcp-prod-02.example.com` | `192.168.10.103` |
| HCP Produção 02 | `*.apps.hcp-prod-02.example.com` | `192.168.10.104` |
| HCP Homologação | `api.hcp-hml-01.example.com` | `192.168.10.105` |
| HCP Homologação | `*.apps.hcp-hml-01.example.com` | `192.168.10.106` |

Os endereços dos Hosted Clusters representam uma hipótese de publicação com IPs dedicados.

A quantidade efetiva de endereços consumidos dependerá das estratégias de publicação escolhidas para API, Ingress, Ignition, Konnectivity e demais serviços.

## 26.2. Separação entre os mecanismos de balanceamento

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        MAPI["API VIP do Management Cluster"]

        MING["Ingress VIP do Management Cluster"]

        METAL["MetalLB"]

        subgraph A["Hosted Cluster A"]

            APIA["Endpoint API A"]

            INGA["Endpoint Ingress A"]

        end

        subgraph B["Hosted Cluster B"]

            APIB["Endpoint API B"]

            INGB["Endpoint Ingress B"]

        end

        METAL -.-> APIA
        METAL -.-> INGA
        METAL -.-> APIB
        METAL -.-> INGB

    end

    USERS["Clientes e administradores"]

    USERS --> MAPI
    USERS --> MING

    USERS --> APIA
    USERS --> APIB

    USERS --> INGA
    USERS --> INGB
```

As linhas pontilhadas representam uma possível utilização do MetalLB para Services publicados por LoadBalancer.

A documentação de criação de Hosted Clusters sobre KubeVirt estabelece a configuração do MetalLB como pré-requisito para o fluxo apresentado.

Entretanto, o planejamento dos VIPs utilizados na instalação inicial do Management Cluster possui um ciclo de vida próprio.

### Ordem lógica do nosso projeto

1. Preparar infraestrutura de DNS e endereçamento.
2. Instalar o Management Cluster.
3. Validar API e Ingress do Management Cluster.
4. Implantar os componentes de infraestrutura necessários à virtualização.
5. Configurar MetalLB conforme o desenho escolhido.
6. Disponibilizar MCE e HyperShift.
7. Criar e publicar os Hosted Clusters.

Não devemos reservar o mesmo endereço simultaneamente para o VIP inicial do Management Cluster e para um pool de distribuição dinâmica do MetalLB.

📖 [Deploying hosted control planes on OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)

---

# 27. Plano de endereçamento consolidado para produção

Com o conhecimento adquirido até aqui, podemos melhorar nosso plano original.

## 27.1. Baremetal Network

```text
Rede:       192.168.10.0/24
VLAN:       10
Gateway:    192.168.10.1
DNS:        192.168.10.2 e 192.168.10.3
```

| Intervalo | Finalidade | Administração |
|---|---|---|
| `.1` | Gateway | Infraestrutura de rede |
| `.2–.3` | DNS | Infraestrutura corporativa |
| `.5` | API VIP | Reserva exclusiva |
| `.6` | Ingress VIP | Reserva exclusiva |
| `.7` | Provisioner | IP estático ou reserva DHCP |
| `.8` | Bootstrap externo | Reserva de instalação |
| `.9–.10` | Reserva adicional para provisionamento | Conforme modelo escolhido |
| `.11–.13` | Masters | IP estático ou reserva DHCP |
| `.14–.20` | Reserva administrativa | Planejamento |
| `.21–.23` | Infra nodes | IP estático ou reserva DHCP |
| `.24–.30` | Expansão de infraestrutura | Planejamento |
| `.31–.36` | Workers de virtualização | IP estático ou reserva DHCP |
| `.37–.79` | Expansão dos workers físicos | Planejamento |
| `.100–.150` | Pool preliminar para MetalLB | Reserva exclusiva |
| `.151–.200` | Crescimento de serviços | Planejamento |

Todas essas faixas são propostas de organização.

O detalhamento dos dois IPs para os serviços de provisionamento no modo `Disabled` deverá ser compatibilizado com as configurações efetivas do bootstrap e do ambiente permanente, evitando duplicidade de reservas ou usos.

## 27.2. Regras de consistência

- Os VIPs não devem ser entregues a clientes comuns pelo DHCP.
- Os endereços do MetalLB devem ser exclusivos.
- Os servidores definidos como backends precisam manter endereços estáveis.
- Os registros DNS precisam corresponder ao endereço planejado.
- Os registros PTR devem ser consistentes com os hostnames.
- As reservas de MAC precisam corresponder às interfaces que realmente solicitam o endereço.
- Os endereços de provisionamento precisam permanecer separados de usos conflitantes.
- A expansão futura dos Hosted Clusters deve ser considerada no dimensionamento do pool.

---

# 28. Validação prática antes da instalação

Antes de executar o instalador, devemos realizar uma bateria de testes de infraestrutura.

## 28.1. Validar a resolução da API

```bash
dig +short api.mgmt-01.example.com
```

Resultado esperado:

```text
192.168.10.5
```

## 28.2. Validar o wildcard de aplicações

```bash
dig +short test.apps.mgmt-01.example.com
```

Resultado esperado:

```text
192.168.10.6
```

Realize também um teste com um nome arbitrário:

```bash
dig +short validacao-123.apps.mgmt-01.example.com
```

O resultado esperado permanece:

```text
192.168.10.6
```

Essa segunda consulta ajuda a identificar casos em que apenas registros individuais foram cadastrados e o wildcard está ausente.

---

## 28.3. Validar a resolução reversa da API

```bash
dig -x 192.168.10.5 +short
```

Resultado esperado:

```text
api.mgmt-01.example.com.
```

## 28.4. Validar a resolução reversa dos nodes

```bash
dig -x 192.168.10.11 +short
```

Resultado esperado:

```text
master-01.mgmt-01.example.com.
```

Para consultar vários endereços:

```bash
for ip in 11 12 13 21 22 23 31 32 33 34 35 36
do
  printf '%-18s' "192.168.10.${ip}"
  dig -x "192.168.10.${ip}" +short
done
```

Resultado ilustrativo:

```text
192.168.10.11     master-01.mgmt-01.example.com.
192.168.10.12     master-02.mgmt-01.example.com.
192.168.10.13     master-03.mgmt-01.example.com.
192.168.10.21     infra-01.mgmt-01.example.com.
192.168.10.22     infra-02.mgmt-01.example.com.
192.168.10.23     infra-03.mgmt-01.example.com.
192.168.10.31     virt-01.mgmt-01.example.com.
```

---

## 28.5. Validar os dois servidores DNS

```bash
dig @192.168.10.2 api.mgmt-01.example.com +short
```

```bash
dig @192.168.10.3 api.mgmt-01.example.com +short
```

Ambos devem retornar:

```text
192.168.10.5
```

Depois, teste TCP:

```bash
dig +tcp @192.168.10.2 api.mgmt-01.example.com +short
```

```bash
dig +tcp @192.168.10.3 api.mgmt-01.example.com +short
```

Uma divergência entre os servidores DNS pode produzir falhas intermitentes, dependendo de qual servidor respondeu a determinada consulta.

---

## 28.6. Validar o acesso à API depois que ela estiver disponível

```bash
curl -k https://api.mgmt-01.example.com:6443/readyz
```

Resultado esperado quando o serviço estiver pronto:

```text
ok
```

Antes da criação do cluster, é esperado que o serviço ainda não esteja atendendo, mesmo que o DNS já esteja corretamente configurado.

Essa distinção evita tratar a ausência de uma API ainda não instalada como erro de resolução DNS.

---

## 28.7. Testar o balanceador independentemente da propagação DNS

A documentação apresenta a utilização de `curl --resolve` para validar o acesso pelo balanceador.

Exemplo:

```bash
curl -I -L --insecure \
  --resolve console-openshift-console.apps.mgmt-01.example.com:443:192.168.10.6 \
  https://console-openshift-console.apps.mgmt-01.example.com
```

O parâmetro `--resolve` informa ao cliente qual endereço utilizar para aquele hostname e porta.

Isso permite testar o frontend mantendo o hostname original da aplicação, mesmo durante uma transição de DNS.

A opção `--insecure` desabilita a validação do certificado apenas para esse teste. Além disso, redirecionamentos para outros hostnames podem continuar dependendo da resolução DNS normal.

Esse método é especialmente útil para separar problemas de:

- DNS.
- Balanceamento.
- Disponibilidade dos routers.
- Publicação da aplicação.

---

# 29. Troubleshooting de cenários reais

## Cenário 1 — A API resolve, mas não responde

### Sintomas

```text
dig api.mgmt-01.example.com:     192.168.10.5
Resolução reversa:                OK
Conexão TCP 6443:                 Falha
```

### Hipóteses principais

- VIP indisponível.
- Conflito de endereço IP.
- Problema de firewall.
- Balanceador sem backend saudável.
- API Server indisponível.
- Falha de conectividade entre frontend e backend.

### Investigação

```bash
dig +short api.mgmt-01.example.com
```

```bash
curl -kv https://api.mgmt-01.example.com:6443/readyz
```

A partir de uma rede administrativa autorizada, compare com os backends:

```bash
curl -k https://192.168.10.11:6443/readyz
```

```bash
curl -k https://192.168.10.12:6443/readyz
```

```bash
curl -k https://192.168.10.13:6443/readyz
```

### Interpretação

| Resultado | Hipótese inicial |
|---|---|
| Backends saudáveis e VIP indisponível | Investigar VIP e balanceamento |
| Todos os backends indisponíveis | Investigar control plane e fase da instalação |
| Um backend indisponível | Investigar master específico |
| Apenas uma origem não consegue acessar | Investigar caminho de rede e políticas dessa origem |

---

## Cenário 2 — Console indisponível e API funcionando

### Sintomas

```bash
oc get nodes
```

Funciona normalmente.

Entretanto:

```text
https://console-openshift-console.apps.mgmt-01.example.com
```

Não responde.

### Investigação inicial

```bash
dig +short console-openshift-console.apps.mgmt-01.example.com
```

```bash
oc get ingresscontroller \
  -n openshift-ingress-operator
```

```bash
oc get pods \
  -n openshift-ingress \
  -o wide
```

```bash
oc get routes \
  -n openshift-console
```

Depois, verifique se os endereços dos nodes que executam os routers correspondem aos backends disponíveis no balanceador.

Uma causa possível em ambientes com balanceamento externo é a movimentação dos routers para servidores que ainda não foram cadastrados no pool de Ingress.

---

## Cenário 3 — Instalação interrompida após o bootstrap

### Sintomas

```text
Bootstrap VM criada:           Sim
Masters inicializados:         Sim
API parcialmente disponível:   Sim
Workers não ingressam:         Sim
```

### Pontos de investigação

1. Resolução DNS dos servidores recém-instalados.
2. Endereços recebidos pelo DHCP.
3. Disponibilidade da porta `22623`.
4. Disponibilidade da porta `6443`.
5. Backends de API e Machine Config.
6. Estado da transferência do bootstrap.
7. Configuração da interface principal dos nodes.

Especialmente em ambientes com balanceador externo, verifique se os control plane nodes permanentes passaram a atender aos serviços que anteriormente dependiam do bootstrap.

---

## Cenário 4 — Nodes aparecem com hostnames incorretos

### Sintomas

```text
Hostname esperado: master-01.mgmt-01.example.com
Hostname observado: localhost
```

### Hipóteses

- DHCP não forneceu o hostname.
- PTR inexistente.
- PTR apontando para o nome incorreto.
- Problema de resolução DNS durante a inicialização.
- DNS corporativo inconsistente.
- Múltiplas interfaces com configuração inadequada.

No servidor afetado:

```bash
hostnamectl
```

```bash
ip -br address
```

```bash
nmcli device show
```

Verifique a resolução reversa correspondente:

```bash
dig -x 192.168.10.11 +short
```

A documentação recomenda fornecer os hostnames pelo DHCP justamente para reduzir os problemas de identificação associados ao atraso da resolução reversa.

---

## Cenário 5 — Worker registra o endereço de storage como IP principal

### Situação observada

```text
Endereço esperado: 192.168.10.31
Endereço registrado: 192.168.40.31
```

### Investigação

```bash
oc get nodes -o wide
```

No host:

```bash
ip -br address
```

```bash
ip route
```

```bash
ip rule
```

Verifique:

- Endereço dos VIPs.
- Interfaces com endereços na mesma sub-rede.
- Rota padrão.
- Prioridades das rotas.
- Endereços adicionais em `br-ex`.
- Configuração persistente do host.

Esse cenário está relacionado à lógica de seleção de endereços do `baremetal-runtimecfg`.

---

## Cenário 6 — Aplicações ficam intermitentes após movimentação dos routers

Considere:

| Router | Node anterior | Node atual |
|---|---|---|
| Router 01 | Infra 01 | Infra 01 |
| Router 02 | Infra 02 | Infra 03 |
| Router 03 | Infra 03 | Worker 04 |

O balanceador externo continua configurado com:

```text
192.168.10.21
192.168.10.22
192.168.10.23
```

Entretanto, um router passou a executar no Worker 04.

A equipe precisa verificar:

- Políticas de posicionamento do Ingress Controller.
- Hosts elegíveis para os routers.
- Configuração dos pools.
- Capacidade dos destinos remanescentes.
- Health checks na porta `1936`.

A consequência pode variar desde perda de parte da capacidade até indisponibilidade completa, dependendo dos backends ainda saudáveis.

---

# 30. Árvore de decisão para troubleshooting

```mermaid
flowchart TD

    START["Problema de acesso ou instalação"]

    DNS{"DNS resolve corretamente?"}

    DNSFAIL["Investigar registros A, AAAA, PTR e wildcard"]

    TYPE{"Qual serviço apresenta falha?"}

    API["API 6443"]

    MCS["Machine Config 22623"]

    ING["Ingress 80 e 443"]

    APIVIP{"API VIP acessível?"}

    APIBACK{"Masters respondem em readyz?"}

    APIERR["Investigar API Server e control plane"]

    LBERR["Investigar VIP, balanceador e firewall"]

    MCSBACK{"Backends respondem em healthz?"}

    MCSERR["Investigar configuração e bootstrap"]

    ROUTER{"Routers saudáveis em 1936?"}

    ROUTERERR["Investigar Ingress Controllers"]

    APP["Investigar Route, Service e aplicação"]

    START --> DNS

    DNS -->|Não| DNSFAIL

    DNS -->|Sim| TYPE

    TYPE --> API

    TYPE --> MCS

    TYPE --> ING

    API --> APIVIP

    APIVIP -->|Não| APIBACK

    APIBACK -->|Sim| LBERR

    APIBACK -->|Não| APIERR

    APIVIP -->|Sim| APIERR

    MCS --> MCSBACK

    MCSBACK -->|Não| MCSERR

    MCSBACK -->|Sim| LBERR

    ING --> ROUTER

    ROUTER -->|Não| ROUTERERR

    ROUTER -->|Sim| APP

    style DNSFAIL fill:#ffcdd2,stroke:#c62828,color:#111
    style LBERR fill:#fff3e0,stroke:#ef6c00,color:#111
    style ROUTERERR fill:#ffcdd2,stroke:#c62828,color:#111
```

Essa árvore serve como orientação inicial para localizar a camada responsável pela falha.

A análise deve considerar também qual método de balanceamento está sendo utilizado e em qual fase da instalação o ambiente se encontra.

---

# 31. Checklist de pré-instalação

## 31.1. DNS

- [ ] Definir o domínio base.
- [ ] Definir o nome do Management Cluster.
- [ ] Criar ou delegar a zona DNS correspondente.
- [ ] Registrar `api.<cluster>.<baseDomain>`.
- [ ] Registrar `*.apps.<cluster>.<baseDomain>`.
- [ ] Criar o PTR do API VIP.
- [ ] Configurar os registros reversos dos nodes estáticos.
- [ ] Validar resolução de nomes a partir do provisioner.
- [ ] Validar resolução a partir das redes dos nodes.
- [ ] Validar DNS TCP e UDP.
- [ ] Garantir consistência entre os servidores DNS.
- [ ] Avaliar cenários de split-horizon DNS.

## 31.2. DHCP

- [ ] Definir a estratégia de endereçamento operacional.
- [ ] Identificar as interfaces que solicitarão DHCP.
- [ ] Confirmar o inventário de endereços MAC.
- [ ] Configurar reservas para os masters.
- [ ] Configurar reservas para os workers.
- [ ] Configurar reservas do provisioner quando aplicável.
- [ ] Configurar os hostnames entregues pelo DHCP.
- [ ] Reservar ou configurar estaticamente as interfaces de armazenamento.
- [ ] Excluir os VIPs da distribuição dinâmica comum.
- [ ] Excluir as faixas reservadas para o MetalLB.
- [ ] Garantir ausência de DHCP concorrente na provisioning network Managed.

## 31.3. API VIP

- [ ] Reservar um endereço exclusivo.
- [ ] Validar a sub-rede de `machineNetwork`.
- [ ] Confirmar o registro DNS direto.
- [ ] Confirmar o registro DNS reverso.
- [ ] Definir explicitamente `apiVIPs` quando essa for a estratégia.
- [ ] Verificar conectividade com a porta `6443`.
- [ ] Planejar o acesso restrito ao serviço `22623`.
- [ ] Validar o caminho de comunicação durante o bootstrap.

## 31.4. Ingress VIP

- [ ] Reservar um endereço estável.
- [ ] Configurar `ingressVIPs`.
- [ ] Configurar o wildcard DNS.
- [ ] Validar múltiplos nomes dentro de `*.apps`.
- [ ] Planejar o posicionamento dos routers.
- [ ] Planejar a exposição das portas `80` e `443`.
- [ ] Planejar os health checks na porta `1936`.
- [ ] Validar a distribuição dos routers entre os domínios de falha.

## 31.5. Balanceamento externo, quando utilizado

- [ ] Definir os serviços que ficarão sob administração externa.
- [ ] Validar os requisitos de camada 2 e VLAN.
- [ ] Garantir endereços estáveis dos backends.
- [ ] Configurar o frontend da API.
- [ ] Configurar o frontend de Machine Config.
- [ ] Configurar os frontends de Ingress.
- [ ] Configurar os health checks específicos.
- [ ] Planejar os destinos temporários do bootstrap.
- [ ] Planejar a remoção dos destinos temporários.
- [ ] Validar redundância dos próprios balanceadores.
- [ ] Testar acesso direto aos backends a partir das origens autorizadas.
- [ ] Atualizar e validar os registros DNS.
- [ ] Confirmar a configuração específica do instalador para o modelo escolhido.

---

# 32. Conclusões arquiteturais

O planejamento de DNS, DHCP e balanceamento de carga do Management Cluster representa uma das bases de toda a infraestrutura de Hosted Control Planes.

Durante a implantação, precisamos estabelecer quatro identidades fundamentais:

```text
Identidade física
    └── BMC e interfaces do servidor

Identidade operacional
    └── Endereço IP e hostname do node

Identidade administrativa
    └── API VIP e domínio da API

Identidade das aplicações
    └── Ingress VIP e wildcard DNS
```

Cada uma possui mecanismos próprios de configuração, disponibilidade e diagnóstico.

Os princípios mais importantes desta aula são:

1. **O API VIP e o Ingress VIP devem possuir endereços estáveis e coerentes com o DNS.**

2. **O DNS da API e o wildcard de aplicações precisam ser acessíveis tanto pelos clientes externos quanto pelos nodes do cluster.**

3. **O DHCP corporativo e o DHCP de provisionamento possuem responsabilidades distintas.**

4. **Uma instalação totalmente estática exige planejamento de Virtual Media, NMState e registros PTR.**

5. **A porta 22623 faz parte do fluxo de configuração dos servidores e deve permanecer restrita aos consumidores autorizados.**

6. **O balanceador precisa avaliar a saúde individual de cada serviço utilizando os endpoints adequados.**

7. **O posicionamento dos Ingress Controllers precisa estar coerente com os backends configurados no balanceador externo.**

8. **A infraestrutura de balanceamento precisa contemplar a transição entre a Bootstrap VM e o control plane permanente.**

9. **Servidores com múltiplas interfaces exigem atenção à seleção do IP operacional.**

10. **Os VIPs do Management Cluster e os futuros endereços de publicação dos Hosted Clusters precisam ser planejados conjuntamente, preservando a independência de seus mecanismos de gerenciamento.**

Com essas definições, já possuímos uma visão mais completa das dependências de infraestrutura necessárias para elaborar uma configuração de instalação IPI Bare Metal consistente.

---

# 33. Referências oficiais consultadas

## Red Hat OpenShift Container Platform 4.22 — DNS e DHCP

| Assunto | Documentação oficial |
|---|---|
| Requisitos DNS da instalação IPI Bare Metal | [DNS requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_dns_verify_bare_metal_ipi_prerequisites) |
| Requisitos DHCP da instalação IPI | [Dynamic Host Configuration Protocol (DHCP) requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_dhcp_reqs_verify_bare_metal_ipi_prerequisites) |
| Reservas de endereços IP | [Reserving IP addresses for nodes with the DHCP server](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_reserving_ip_addresses_verify_bare_metal_ipi_prerequisites) |
| Configuração dos hostnames pelo DHCP | [Setting the cluster node hostnames through DHCP](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_setting_cluster_node_hostnames_dhcp_install_a_bare_metal_ipi_cluster) |
| Endereçamento estático e NMState | [Configuring host network interfaces](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster) |
| Requisitos gerais de rede | [Network requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_verify_bare_metal_ipi_prerequisites) |

## Red Hat OpenShift Container Platform 4.22 — VIPs e balanceamento de carga

| Assunto | Documentação oficial |
|---|---|
| Parâmetros `apiVIPs`, `ingressVIPs` e provisioning network | [Additional installation configuration parameters](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-additional_install_config_parameters_install_a_bare_metal_ipi_cluster) |
| Serviços suportados por balanceadores externos | [Services for a user-managed load balancer](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-nw_osp_services_external_load_balancer_install_a_bare_metal_ipi_cluster) |
| Configuração do balanceador, portas, health checks e HAProxy | [Configuring a user-managed load balancer](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-nw_osp_configuring_external_load_balancer_ipi_install_installation_workflow) |
| Configuração de balanceamento após a instalação bare metal | [Configuring a user-managed load balancer — Bare Metal postinstallation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-nw_osp_configuring_external_load_balancer_configure_bare_metal_post_installation) |
| Seleção do endereço IP operacional dos nodes | [The baremetal-runtimecfg tool](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_baremetal_runtimecfg_ip_assignment_install_a_bare_metal_ipi_cluster) |

## Red Hat OpenShift Container Platform 4.22 — Instalação e integração com HCP

| Assunto | Documentação oficial |
|---|---|
| Arquitetura e sequência da instalação | [Installation overview](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites) |
| Configuração do inventário e install-config.yaml | [Configuring the install-config.yaml file](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_the_install_config_file_install_a_bare_metal_ipi_cluster) |
| Instalação sem provisioning network | [Deploying with no provisioning network](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-modifying_install_config_for_no_provisioning_network_install_a_bare_metal_ipi_cluster) |
| Configuração de rede do provisioner | [Configuring networking](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_networking_install_a_bare_metal_ipi_cluster) |
| Implantação posterior de HCP sobre KubeVirt | [Deploying hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro) |

---

# Fase 2 — Bare Metal e instalação do Management Cluster

## Aula 5 — Elaboração do install-config.yaml para IPI Bare Metal com Redfish Virtual Media, IPs estáticos e bonds

**Versão de referência — Red Hat OpenShift Container Platform 4.22**

---

# 1. Introdução

Nas aulas anteriores, estudamos os principais elementos necessários para instalar um Management Cluster OpenShift sobre servidores físicos:

- Dimensionamento de hardware.
- Arquitetura IPI Bare Metal.
- Provisioner e Bootstrap VM.
- Ironic e Bare Metal Operator.
- Redfish, Virtual Media e IPMI.
- Provisioning Network e Baremetal Network.
- VLANs, bonds e MTU.
- DNS, DHCP, API VIP e Ingress VIP.
- Balanceamento dos serviços de infraestrutura.

Agora vamos reunir esses conhecimentos em um dos principais artefatos da implantação do OpenShift:

```text
install-config.yaml
```

Para quem já possui experiência com IPI no VMware, a estrutura geral desse arquivo será familiar.

Entretanto, a seção `platform.baremetal` introduz responsabilidades que anteriormente estavam associadas ao gerenciamento da infraestrutura VMware.

Precisaremos informar ao instalador:

- Quais servidores físicos serão utilizados.
- Como acessar seus BMCs.
- Qual mecanismo de inicialização será utilizado.
- Qual interface de rede identifica cada servidor.
- Em qual disco instalar o RHCOS.
- Quais endereços IP serão configurados.
- Como criar os bonds das interfaces físicas.
- Como configurar a Bootstrap VM sem DHCP.
- Quais certificados serão utilizados para estabelecer confiança com os BMCs.
- Quais VIPs serão disponibilizados pelo Management Cluster.

O objetivo desta aula é que você consiga construir, interpretar, revisar e diagnosticar um `install-config.yaml` para essa arquitetura.

> **Atenção:** os exemplos desta aula utilizam endereços, interfaces, identificadores de discos e credenciais fictícios. O modelo consolidado precisa ser validado com o inventário físico e com o instalador da release efetivamente utilizada antes de qualquer provisionamento.

---

# 2. Arquitetura que vamos implementar

Para facilitar o aprendizado, utilizaremos uma instalação inicial com seis servidores físicos.

Posteriormente, poderemos expandir essa infraestrutura para o modelo de 12 servidores estudado na Aula 1.

## 2.1. Características do ambiente

| Componente | Configuração |
|---|---|
| Nome do cluster | `mgmt-01` |
| Domínio base | `example.com` |
| Domínio completo | `mgmt-01.example.com` |
| Plataforma | IPI Bare Metal |
| OpenShift | 4.22 |
| Arquitetura | amd64 |
| Fabricante utilizado no exemplo | Dell |
| Gerenciamento físico | iDRAC |
| Método de boot | Redfish Virtual Media |
| Provisioning Network | Disabled |
| DHCP | Não utilizado |
| Endereçamento | IPv4 estático |
| Network plugin | OVN-Kubernetes |
| Bond principal | `bond0` |
| Modo de bonding | `active-backup` |
| MTU física | 1500 |
| Masters | 3 |
| Workers | 3 |
| Balanceamento inicial | Padrão do IPI |
| Storage das futuras VMs | Compartilhado, a definir posteriormente |

O objetivo dessa configuração é estabelecer um Management Cluster preparado para receber:

- OpenShift Virtualization.
- Multicluster Engine.
- HyperShift.
- MetalLB.
- Hosted Control Planes.

Esses componentes serão instalados em etapas posteriores.

---

## 2.2. Diagrama da infraestrutura

```mermaid
flowchart TB

    subgraph CORP["Infraestrutura corporativa"]

        DNS1["DNS 01<br/>192.168.10.2"]

        DNS2["DNS 02<br/>192.168.10.3"]

        NTP["NTP<br/>192.168.10.4"]

        GW["Gateway<br/>192.168.10.1"]

        REG["Registries"]

    end

    subgraph PROVISIONER["Provisioner — RHEL 9.8"]

        INST["openshift-baremetal-install"]

        CONFIG["install-config.yaml"]

        BR["Bridge baremetal"]

        BOOT["Bootstrap VM<br/>192.168.10.8"]

        CONFIG --> INST
        INST --> BOOT
        BOOT --> BR

    end

    subgraph BM["Baremetal Network — VLAN 10"]

        API["API VIP<br/>192.168.10.5"]

        INGRESS["Ingress VIP<br/>192.168.10.6"]

        subgraph MASTERS["Control Plane"]

            M1["Master 01<br/>192.168.10.11"]

            M2["Master 02<br/>192.168.10.12"]

            M3["Master 03<br/>192.168.10.13"]

        end

        subgraph WORKERS["Workers físicos"]

            W1["Worker 01<br/>192.168.10.31"]

            W2["Worker 02<br/>192.168.10.32"]

            W3["Worker 03<br/>192.168.10.33"]

        end

    end

    subgraph OOB["BMC Network — VLAN 30"]

        B1["iDRAC Master 01"]

        B2["iDRAC Master 02"]

        B3["iDRAC Master 03"]

        B4["iDRAC Worker 01"]

        B5["iDRAC Worker 02"]

        B6["iDRAC Worker 03"]

    end

    CORP --> BM

    BR --> BM

    BOOT <-->|"Redfish e Virtual Media"| OOB

    B1 --> M1
    B2 --> M2
    B3 --> M3
    B4 --> W1
    B5 --> W2
    B6 --> W3

    API --> MASTERS

    INGRESS --> WORKERS

    style BM fill:#e3f2fd,stroke:#1565c0,color:#111
    style OOB fill:#fff3e0,stroke:#ef6c00,color:#111
    style PROVISIONER fill:#e8f5e9,stroke:#2e7d32,color:#111
```

Observe que não existe uma rede exclusiva para PXE.

Os servidores serão inicializados utilizando Virtual Media através de suas interfaces iDRAC.

A rede operacional será configurada utilizando endereços estáticos declarados por meio do NMState.

---

# 3. Inventário físico antes de elaborar o YAML

Uma instalação IPI Bare Metal começa pelo inventário dos equipamentos.

No VMware, normalmente definimos parâmetros como datastore, template, resource pool e rede virtual.

No Bare Metal, precisamos identificar precisamente cada equipamento que será provisionado.

## 3.1. Endereçamento operacional

| Servidor | Função | IP operacional | IP BMC |
|---|---|---|---|
| `master-01` | master | `192.168.10.11` | `192.168.100.11` |
| `master-02` | master | `192.168.10.12` | `192.168.100.12` |
| `master-03` | master | `192.168.10.13` | `192.168.100.13` |
| `worker-01` | worker | `192.168.10.31` | `192.168.100.31` |
| `worker-02` | worker | `192.168.10.32` | `192.168.100.32` |
| `worker-03` | worker | `192.168.10.33` | `192.168.100.33` |

## 3.2. Endereços administrativos

| Componente | Endereço |
|---|---|
| Baremetal Network | `192.168.10.0/24` |
| Gateway | `192.168.10.1` |
| DNS 01 | `192.168.10.2` |
| DNS 02 | `192.168.10.3` |
| NTP | `192.168.10.4` |
| API VIP | `192.168.10.5` |
| Ingress VIP | `192.168.10.6` |
| Provisioner | `192.168.10.7` |
| Bootstrap VM | `192.168.10.8` |
| Reserva adicional para provisionamento | `192.168.10.9–10` |
| BMC Network | `192.168.100.0/24` |

Os endereços `.9` e `.10` foram reservados preventivamente no plano de IPs. A documentação exige dois endereços disponíveis na rede baremetal para serviços de provisionamento quando a provisioning network está desabilitada. O mapeamento definitivo desses endereços deve ser conferido na configuração efetiva da instalação, evitando duplicidade com o endereço do bootstrap.

---

## 3.3. Inventário das interfaces físicas

Para o exemplo, cada servidor terá duas interfaces de rede operacional.

| Servidor | Interface | Endereço MAC |
|---|---|---|
| Master 01 | `eno1` | `00:11:22:33:11:01` |
| Master 01 | `eno2` | `00:11:22:33:11:02` |
| Master 02 | `eno1` | `00:11:22:33:12:01` |
| Master 02 | `eno2` | `00:11:22:33:12:02` |
| Master 03 | `eno1` | `00:11:22:33:13:01` |
| Master 03 | `eno2` | `00:11:22:33:13:02` |
| Worker 01 | `eno1` | `00:11:22:33:31:01` |
| Worker 01 | `eno2` | `00:11:22:33:31:02` |
| Worker 02 | `eno1` | `00:11:22:33:32:01` |
| Worker 02 | `eno2` | `00:11:22:33:32:02` |
| Worker 03 | `eno1` | `00:11:22:33:33:01` |
| Worker 03 | `eno2` | `00:11:22:33:33:02` |

No nosso modelo:

```text
eno1 ─┐
      ├── bond0 ── Endereço IP operacional
eno2 ─┘
```

A interface `eno1` será utilizada como referência de `bootMACAddress`.

Essa associação é uma premissa do laboratório. No ambiente real, deverá ser confirmada pela identificação física das interfaces durante a instalação.

---

## 3.4. Inventário dos discos

A identificação do disco de instalação é uma das informações mais críticas do projeto.

Exemplo:

| Servidor | Identificador WWN do disco de sistema |
|---|---|
| Master 01 | `0x64cd98f04fde100024684cf3034da501` |
| Master 02 | `0x64cd98f04fde100024684cf3034da502` |
| Master 03 | `0x64cd98f04fde100024684cf3034da503` |
| Worker 01 | `0x64cd98f04fde100024684cf3034da511` |
| Worker 02 | `0x64cd98f04fde100024684cf3034da512` |
| Worker 03 | `0x64cd98f04fde100024684cf3034da513` |

Esses valores são fictícios.

> **Alerta crítico:** um erro no inventário dos discos pode ocasionar a instalação do RHCOS em um dispositivo incorreto ou a perda de dados. O processo de provisionamento também contempla operações de limpeza dos discos. A validação precisa ocorrer antes de iniciar o deployment.

---

# 4. Estrutura geral do install-config.yaml

O arquivo pode ser dividido em oito grandes blocos.

```yaml
apiVersion:

baseDomain:

metadata:

networking:

controlPlane:

compute:

platform:

pullSecret:

sshKey:
```

Alguns blocos possuem diversos níveis de configuração.

```mermaid
flowchart TB

    FILE["install-config.yaml"]

    FILE --> ID["Identidade do cluster"]

    FILE --> NETWORK["Networking"]

    FILE --> CP["Control Plane"]

    FILE --> COMPUTE["Compute"]

    FILE --> PLATFORM["Platform Baremetal"]

    FILE --> AUTH["Autenticação"]

    PLATFORM --> VIP["API e Ingress VIPs"]

    PLATFORM --> PROV["Provisioning Network"]

    PLATFORM --> BOOT["Bootstrap Static Network"]

    PLATFORM --> CA["BMC CA"]

    PLATFORM --> HOSTS["Inventário de Hosts"]

    HOSTS --> BMC["Redfish / iDRAC"]

    HOSTS --> MAC["bootMACAddress"]

    HOSTS --> DISK["rootDeviceHints"]

    HOSTS --> NM["networkConfig"]

    NM --> BOND["Bonds"]

    NM --> IP["IPs estáticos"]

    NM --> DNS["DNS"]

    NM --> ROUTES["Rotas"]
```

📖 [Configuring the install-config.yaml file — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_the_install_config_file_install_a_bare_metal_ipi_cluster)

📖 [Additional installation configuration parameters — OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-additional_install_config_parameters_install_a_bare_metal_ipi_cluster)

---

# 5. Identidade do cluster

O primeiro bloco define a identidade administrativa do cluster.

```yaml
apiVersion: v1

baseDomain: example.com

metadata:
  name: mgmt-01
```

## 5.1. apiVersion

```yaml
apiVersion: v1
```

Identifica a versão da estrutura de configuração utilizada pelo instalador.

Esse arquivo será interpretado pelo programa de instalação.

Embora utilize YAML e uma estrutura semelhante à dos objetos Kubernetes, o `install-config.yaml` não deve ser aplicado diretamente com:

```bash
oc apply -f install-config.yaml
```

## 5.2. baseDomain

```yaml
baseDomain: example.com
```

Define o domínio base utilizado para formar os nomes DNS do cluster.

## 5.3. metadata.name

```yaml
metadata:
  name: mgmt-01
```

Define o nome do cluster.

A combinação resultará em:

```text
mgmt-01.example.com
```

### Endpoints resultantes

| Serviço | Endereço |
|---|---|
| API | `api.mgmt-01.example.com` |
| API interna | `api-int.mgmt-01.example.com` |
| Wildcard de aplicações | `*.apps.mgmt-01.example.com` |
| Console | `console-openshift-console.apps.mgmt-01.example.com` |
| OAuth | `oauth-openshift.apps.mgmt-01.example.com` |

Essas informações precisam estar coerentes com a infraestrutura DNS estudada na aula anterior.

---

# 6. Configuração das redes do OpenShift

O bloco `networking` define as redes lógicas principais do cluster.

```yaml
networking:
  networkType: OVNKubernetes

  machineNetwork:
    - cidr: 192.168.10.0/24

  clusterNetwork:
    - cidr: 10.128.0.0/14
      hostPrefix: 23

  serviceNetwork:
    - 172.30.0.0/16
```

## 6.1. networkType

```yaml
networkType: OVNKubernetes
```

Em nosso projeto, utilizaremos OVN-Kubernetes.

Essa escolha também atende ao pré-requisito documentado para implantação de Hosted Control Planes sobre OpenShift Virtualization.

## 6.2. machineNetwork

```yaml
machineNetwork:
  - cidr: 192.168.10.0/24
```

Representa a rede operacional dos servidores físicos do Management Cluster.

Nela estarão:

- Masters.
- Workers.
- VIPs do exemplo.
- Interfaces operacionais do ambiente de instalação.

O `machineNetwork` não configura individualmente os endereços dos servidores.

Essa configuração será realizada posteriormente por host, por meio do campo `networkConfig`.

---

## 6.3. clusterNetwork

```yaml
clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
```

Define o espaço de endereçamento da rede de pods do Management Cluster.

Com essa configuração, o CIDR `/14` pode ser dividido matematicamente em redes `/23`.

\[
QuantidadeDeSubRedes = 2^{23-14}
\]

\[
QuantidadeDeSubRedes = 512
\]

Cada bloco `/23` possui:

\[
2^{32-23} = 512
\]

endereços IPv4 brutos.

Isso não representa uma capacidade garantida de 512 pods por servidor nem um limite suportado de 512 nodes. Existem outras restrições relacionadas à plataforma, ao CNI, à configuração dos nodes e à escalabilidade.

Na nossa arquitetura, essa rede será utilizada pelos workloads do Management Cluster, incluindo componentes de virtualização e Hosted Control Planes.

---

## 6.4. serviceNetwork

```yaml
serviceNetwork:
  - 172.30.0.0/16
```

Define o espaço de endereçamento utilizado pelos Services internos do Management Cluster.

## 6.5. Separação das redes

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        MACHINE["Machine Network<br/>192.168.10.0/24"]

        POD["Cluster Network<br/>10.128.0.0/14"]

        SERVICE["Service Network<br/>172.30.0.0/16"]

        HOST["Servidores físicos"]

        HCP["Pods dos Hosted Control Planes"]

        VIRT["Componentes KubeVirt"]

        SVC["Services do Management Cluster"]

        MACHINE --> HOST

        POD --> HCP
        POD --> VIRT

        SERVICE --> SVC

    end

    subgraph FUTURE["Hosted Clusters futuros"]

        HCPNET["Redes próprias dos Hosted Clusters"]

    end

    VIRT -.-> FUTURE
```

As redes dos futuros Hosted Clusters serão administradas em suas próprias configurações.

O `install-config.yaml` que estamos construindo estabelece a infraestrutura de rede do Management Cluster.

---

# 7. Configuração de control plane e compute

## 7.1. Control Plane

```yaml
controlPlane:
  name: master
  replicas: 3
```

Essa definição estabelece a quantidade de servidores que formarão o control plane permanente.

Como planejamos utilizar os recursos de alta disponibilidade do OpenShift Virtualization, utilizaremos três control plane nodes desde a instalação.

## 7.2. Compute

```yaml
compute:
  - name: worker
    replicas: 3
```

Define a quantidade inicial de workers físicos do cluster.

A documentação de configuração do Bare Metal 4.22 estabelece que os valores possíveis incluem:

- `0`, para um cluster de três nodes contendo apenas o control plane.
- Números inteiros iguais ou superiores a `2`, para uma instalação com compute nodes.

A instalação com apenas um compute node não é permitida nesse procedimento.

Para nossa infraestrutura, optaremos por três workers físicos, alinhados à recomendação de pelo menos três workers para o planejamento de Live Migration.

📖 [High availability requirements for OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_ha_prepare_to_install_on_bare_metal)

📖 [Live migration requirements for OpenShift Virtualization — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_lm_verify_bare_metal_ipi_prerequisites)

---

## 7.3. Como essa configuração evoluiria para 12 servidores?

Na arquitetura de produção estudada anteriormente, tínhamos:

- 3 masters.
- 3 servidores destinados à infraestrutura.
- 6 workers destinados à virtualização.

Para uma implantação inicial que provisionasse os nove servidores de computação sob o papel de worker, a estrutura de réplicas seria:

```yaml
controlPlane:
  name: master
  replicas: 3

compute:
  - name: worker
    replicas: 9
```

O inventário de hosts precisaria conter os 12 equipamentos correspondentes.

A classificação posterior de determinados workers como nodes de infraestrutura e a configuração do posicionamento dos componentes serão tratadas na etapa de pós-instalação.

---

# 8. Configuração da plataforma bare metal

Chegamos ao principal bloco de diferenciação em relação ao VMware.

```yaml
platform:
  baremetal:

    provisioningNetwork: Disabled

    externalBridge: baremetal

    apiVIPs:
      - 192.168.10.5

    ingressVIPs:
      - 192.168.10.6

    bootstrapExternalStaticIP: "192.168.10.8/24"

    bootstrapExternalStaticGateway: "192.168.10.1"

    bootstrapExternalStaticDNS: "192.168.10.2"

    additionalNTPServers:
      - 192.168.10.4
```

Vamos analisar individualmente cada configuração.

---

# 9. provisioningNetwork: Disabled

```yaml
provisioningNetwork: Disabled
```

Define que a instalação acontecerá sem uma provisioning network dedicada.

Na arquitetura selecionada:

- Não utilizaremos PXE.
- Não configuraremos uma rede isolada `172.22.0.0/24`.
- Não utilizaremos o DHCP de provisionamento do Ironic.
- Utilizaremos Redfish Virtual Media.
- A infraestrutura de provisionamento dependerá da baremetal network.

A documentação estabelece que o modo `Disabled` exige o uso de Virtual Media no fluxo IPI estudado.

Também estabelece que os BMCs precisam estar acessíveis pela rede baremetal quando utilizados mecanismos de controle de energia.

## 9.1. Parâmetros que serão omitidos

Para evitar misturar os dois modelos de instalação, não incluiremos os parâmetros relacionados à rede dedicada de provisionamento.

```yaml
provisioningNetworkCIDR:
provisioningDHCPRange:
provisioningBridge:
bootstrapProvisioningIP:
clusterProvisioningIP:
```

Esses campos foram apresentados aqui somente para identificar quais configurações pertencem ao modelo com provisioning network.

Não devem ser copiados como chaves vazias para o exemplo consolidado.

## 9.2. Comparação visual

```mermaid
flowchart LR

    subgraph WITH["Com Provisioning Network"]

        B1["Bootstrap VM"]

        P1["Provisioning Network"]

        N1["NIC PXE"]

        H1["Servidor físico"]

        B1 --> P1 --> N1 --> H1

    end

    subgraph WITHOUT["Sem Provisioning Network"]

        B2["Bootstrap VM"]

        BM["Baremetal Network"]

        BMC["BMC Virtual Media"]

        H2["Servidor físico"]

        B2 --> BM --> BMC --> H2

    end
```

A inicialização pela mídia virtual é acompanhada da necessidade de conectividade do ambiente Live com os serviços de provisionamento.

📖 [Deploying with no provisioning network — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-modifying_install_config_for_no_provisioning_network_install_a_bare_metal_ipi_cluster)

---

# 10. externalBridge — Integração com o provisioner

```yaml
externalBridge: baremetal
```

Esse parâmetro identifica a bridge do hypervisor do provisioner conectada à baremetal network.

O valor padrão documentado é `baremetal`.

```mermaid
flowchart TB

    subgraph PROV["Provisioner RHEL"]

        subgraph BOOT["Bootstrap VM"]

            VNIC["Interface virtual"]

        end

        BR["Linux Bridge<br/>baremetal"]

        NIC["Interface física ou bond do provisioner"]

        VNIC --> BR

        BR --> NIC

    end

    NIC --> NETWORK["VLAN 10<br/>192.168.10.0/24"]
```

É importante distinguir a configuração do provisioner daquela aplicada aos servidores que formarão o cluster.

O `externalBridge` referencia uma bridge que precisa existir no ambiente em que a Bootstrap VM será executada.

Exemplo de verificação:

```bash
sudo nmcli connection show
```

```bash
ip -br address
```

```bash
ip link show baremetal
```

Se o provisioner utilizar seu próprio bond físico, será necessário configurar sua bridge de acordo com a topologia daquele servidor.

Os campos `networkConfig` dos hosts físicos não configuram automaticamente as interfaces do provisioner.

📖 [Configuring networking — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_networking_install_a_bare_metal_ipi_cluster)

---

# 11. Configuração dos VIPs

## 11.1. API VIP

```yaml
apiVIPs:
  - 192.168.10.5
```

Define o endereço virtual da API Kubernetes.

Registro DNS correspondente:

```text
api.mgmt-01.example.com    A    192.168.10.5
```

Esse endereço será utilizado para acesso administrativo à API:

```text
https://api.mgmt-01.example.com:6443
```

## 11.2. Ingress VIP

```yaml
ingressVIPs:
  - 192.168.10.6
```

Define o endereço virtual destinado ao acesso às aplicações.

Registro DNS correspondente:

```text
*.apps.mgmt-01.example.com    A    192.168.10.6
```

## 11.3. Por que os parâmetros são listas?

A documentação 4.22 estabelece a utilização dos parâmetros:

```yaml
apiVIPs:
ingressVIPs:
```

No formato de lista.

Os parâmetros singulares:

```yaml
apiVIP:
ingressVIP:
```

Estão depreciados desde o OpenShift 4.12.

A estrutura em lista também permite representar configurações dual-stack.

Mesmo utilizando exclusivamente IPv4, devemos utilizar o formato atual.

## 11.4. Checklist de consistência

| Verificação | Resultado esperado |
|---|---|
| API VIP pertence à machineNetwork | Sim |
| Ingress VIP pertence à machineNetwork | Sim |
| API VIP e Ingress VIP são distintos no modelo escolhido | Sim |
| Endereços estão reservados | Sim |
| Endereços estão fora de pools DHCP conflitantes | Sim |
| Endereços estão fora de pools MetalLB futuros | Sim |
| DNS aponta para os endereços corretos | Sim |

---

# 12. Configuração estática da Bootstrap VM

Esta é uma das seções mais importantes para nossa instalação.

É comum configurar todos os servidores físicos com IPs estáticos e esquecer que a Bootstrap VM também precisa de conectividade.

No modelo selecionado, não há um servidor DHCP disponível para atribuir automaticamente seu endereço operacional.

A documentação 4.22 identifica três parâmetros necessários nessa situação.

```yaml
bootstrapExternalStaticIP: "192.168.10.8/24"

bootstrapExternalStaticGateway: "192.168.10.1"

bootstrapExternalStaticDNS: "192.168.10.2"
```

## 12.1. bootstrapExternalStaticIP

Define o endereço IP estático da Bootstrap VM na rede externa.

No nosso planejamento:

```text
192.168.10.8
```

O exemplo utiliza a representação com prefixo `/24`. O conteúdo documental recuperado confirma a obrigatoriedade do campo, mas não apresentou integralmente um exemplo preenchido que permita confirmar o formato exato do valor para todas as builds 4.22. Esse formato deverá ser conferido com o schema do instalador utilizado.

## 12.2. bootstrapExternalStaticGateway

```yaml
bootstrapExternalStaticGateway: "192.168.10.1"
```

Define o gateway utilizado pela Bootstrap VM.

Essa configuração permite alcançar redes diferentes da sub-rede local, conforme as rotas disponibilizadas pela infraestrutura.

No nosso exemplo, isso inclui potencialmente:

- Rede BMC.
- Serviços DNS externos.
- Servidores NTP.
- Registries.
- Outros serviços necessários à instalação.

## 12.3. bootstrapExternalStaticDNS

```yaml
bootstrapExternalStaticDNS: "192.168.10.2"
```

Define o endereço DNS da Bootstrap VM.

A documentação apresenta uma particularidade importante.

Quando esse campo não é definido, o instalador pode utilizar o endereço configurado em `bootstrapExternalStaticGateway` como DNS.

Considere:

```text
Gateway: 192.168.10.1
DNS:     192.168.10.2
```

Nesse cenário, omitir o DNS pode fazer a Bootstrap VM tentar resolver nomes utilizando o gateway.

Se o gateway não fornecer resolução DNS, a instalação poderá apresentar falhas.

> **Recomendação:** em uma instalação sem DHCP, declare explicitamente os três parâmetros do bootstrap e confirme separadamente o formato esperado de cada campo.

---

## 12.4. A rede da Bootstrap VM e a rede dos servidores são independentes

```mermaid
flowchart TB

    subgraph P["Provisioner"]

        BOOT["Bootstrap VM"]

        BIP["192.168.10.8"]

        BGW["Gateway 192.168.10.1"]

        BDNS["DNS 192.168.10.2"]

        BOOT --> BIP
        BOOT --> BGW
        BOOT --> BDNS

    end

    subgraph PHYSICAL["Servidor Master 01"]

        NM["networkConfig"]

        BOND["bond0"]

        MIP["192.168.10.11"]

        MGW["Gateway 192.168.10.1"]

        MDNS["DNS 192.168.10.2 e .3"]

        NM --> BOND

        BOND --> MIP
        BOND --> MGW
        BOND --> MDNS

    end
```

Os parâmetros do bootstrap são definidos diretamente em `platform.baremetal`.

Os parâmetros dos servidores físicos são definidos individualmente em:

```yaml
platform:
  baremetal:
    hosts:
      - networkConfig:
```

Essa distinção é fundamental para localizar problemas de conectividade.

---

# 13. Configuração de NTP

A documentação do instalador permite configurar servidores NTP adicionais por meio de:

```yaml
additionalNTPServers:
  - 192.168.10.4
```

Também é possível utilizar nomes de servidores, desde que a infraestrutura de DNS esteja disponível para resolvê-los.

Exemplo:

```yaml
additionalNTPServers:
  - ntp01.example.com
  - ntp02.example.com
```

O parâmetro representa servidores adicionais de sincronização de horário.

Durante a preparação da instalação, devemos garantir que o ambiente consiga alcançar os servidores de tempo necessários.

Na operação, uma consulta útil nos hosts que utilizam chrony é:

```bash
chronyc sources
```

E:

```bash
chronyc tracking
```

O objetivo é verificar a disponibilidade das referências e o estado da sincronização.

Para um ambiente corporativo, eu utilizaria referências de tempo redundantes disponíveis internamente.

---

# 14. Configuração do Redfish Virtual Media

Agora chegamos ao mecanismo que permitirá ao instalador administrar os servidores físicos.

## 14.1. Identificando o driver correto

O esquema de endereço utilizado depende do fabricante e do mecanismo de inicialização.

| Fabricante | Mecanismo | Esquema documentado |
|---|---|---|
| Dell iDRAC | Redfish Virtual Media | `idrac-virtualmedia://` |
| HPE iLO | Redfish Virtual Media | `redfish-virtualmedia://` |
| Dell iDRAC | Redfish Network Boot | `redfish://` |
| BMC compatível com IPMI | IPMI com PXE | `ipmi://` |

Para nossa instalação, utilizaremos servidores Dell.

## 14.2. Exemplo para Dell iDRAC

```yaml
bmc:
  address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
  username: "<usuario-bmc>"
  password: "<senha-bmc>"
  disableCertificateVerification: false
```

O endereço pode ser dividido em quatro partes.

```text
idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
│                    │              │                   │
│                    │              │                   └─ System ID
│                    │              └─ Caminho da API Redfish
│                    └─ Endereço BMC
└─ Driver de gerenciamento e Virtual Media
```

A documentação estabelece explicitamente que servidores Dell utilizando Redfish Virtual Media devem utilizar o esquema `idrac-virtualmedia://`.

O esquema genérico `redfish-virtualmedia://` não funciona nesse cenário Dell.

Além disso, deverá ser verificada a configuração de Virtual Media no iDRAC:

```text
Configuration
    └── Virtual Media
        └── Attach Mode
            └── AutoAttach
```

📖 [Redfish virtual media for Dell iDRAC — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_dell_idrac)

---

## 14.3. Exemplo equivalente para HPE iLO

Caso o ambiente utilize servidores HPE, a estrutura documentada é semelhante a:

```yaml
bmc:
  address: redfish-virtualmedia://192.168.100.11/redfish/v1/Systems/1
  username: "<usuario-bmc>"
  password: "<senha-bmc>"
  disableCertificateVerification: false
```

Observe as diferenças:

| Elemento | Dell | HPE |
|---|---|---|
| Driver | `idrac-virtualmedia` | `redfish-virtualmedia` |
| System ID do exemplo | `System.Embedded.1` | `1` |

O System ID real deverá ser confirmado no equipamento.

📖 [Redfish virtual media for HPE iLO — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_hpe_ilo)

---

# 15. Configuração de certificados dos BMCs

Os controladores de gerenciamento físico possuem interfaces que permitem executar operações administrativas críticas sobre o hardware.

O ideal é estabelecer uma cadeia de confiança válida entre o mecanismo de provisionamento e os BMCs.

A documentação do OpenShift 4.22 apresenta a configuração:

```yaml
bmcCACert:
```

Em conjunto com:

```yaml
disableCertificateVerification: false
```

## 15.1. Estrutura no install-config.yaml

```yaml
platform:
  baremetal:

    bmcCACert: |
      -----BEGIN CERTIFICATE-----
      <CONTEUDO-PEM-DA-CA-DOS-BMCS>
      -----END CERTIFICATE-----

    hosts:
      - name: master-01
        role: master

        bmc:
          address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
          username: "<usuario-bmc>"
          password: "<senha-bmc>"
          disableCertificateVerification: false
```

O certificado informado precisa representar a cadeia de confiança aplicável aos BMCs.

O conteúdo entre os delimitadores PEM deve ser substituído pelo certificado verdadeiro.

## 15.2. Como ocorre a validação de confiança?

```mermaid
flowchart LR

    CA["Autoridade certificadora"]

    CERT["Certificado do iDRAC"]

    IR["Ironic"]

    BMC["BMC do servidor"]

    CONFIG["bmcCACert"]

    CA --> CERT

    CONFIG --> IR

    IR <-->|"Comunicação TLS"| BMC

    BMC --> CERT
```

O provisionamento precisa confiar no certificado apresentado pelo controlador de gerenciamento.

Como o exemplo utiliza um endereço IP na URL, a identidade apresentada pelo certificado deve ser compatível com esse endereço. Caso a infraestrutura de certificados utilize nomes DNS, o desenho do acesso deverá refletir essa configuração.

## 15.3. E se os BMCs utilizarem certificados self-signed?

A documentação apresenta exemplos com a desativação da validação de certificados e também com a utilização de uma CA configurada.

Para o nosso modelo de produção, adotaremos:

```yaml
disableCertificateVerification: false
```

Com uma infraestrutura de confiança válida configurada em `bmcCACert`.

Desabilitar a verificação reduz as garantias de identidade do controlador administrativo e não será o padrão adotado nesta arquitetura.

---

# 16. Definição dos hosts físicos

Cada servidor será representado por uma entrada dentro da lista:

```yaml
platform:
  baremetal:
    hosts:
```

Exemplo:

```yaml
- name: master-01
  role: master

  bmc:
    address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
    username: "<usuario-bmc>"
    password: "<senha-bmc>"
    disableCertificateVerification: false

  bootMACAddress: "00:11:22:33:11:01"

  bootMode: UEFI

  rootDeviceHints:
    wwnWithExtension: "0x64cd98f04fde100024684cf3034da501"

  networkConfig:
    interfaces: []
```

## 16.1. name

```yaml
name: master-01
```

Identifica o servidor no inventário de instalação.

O nome deve estar consistente com a estratégia de hostname e os registros DNS utilizados no ambiente.

No exemplo:

```text
master-01.mgmt-01.example.com
```

Não devemos depender exclusivamente desse campo para resolver os requisitos de identidade do RHCOS em instalações estáticas. Os registros PTR permanecem relevantes.

## 16.2. role

```yaml
role: master
```

Ou:

```yaml
role: worker
```

Define a função do servidor na implantação inicial.

## 16.3. bootMACAddress

```yaml
bootMACAddress: "00:11:22:33:11:01"
```

Identifica a interface física utilizada como referência de boot e identificação do equipamento.

Em nosso exemplo, escolhemos o endereço MAC da primeira interface que participará do bond operacional.

É importante não utilizar acidentalmente:

- O MAC do BMC.
- O MAC de uma interface desconectada.
- O endereço de outro servidor.
- Um endereço virtual gerado sem validação.
- O endereço de uma interface de armazenamento sem função no provisionamento.

A associação deverá refletir a configuração física real do host.

---

## 16.4. bootMode

```yaml
bootMode: UEFI
```

A documentação identifica os seguintes valores:

| Valor | Significado |
|---|---|
| `legacy` | Inicialização em modo legado |
| `UEFI` | Inicialização UEFI |
| `UEFISecureBoot` | Inicialização UEFI com Secure Boot |

A referência apresenta `UEFI` como o valor padrão.

Também estabelece que equipamentos com a configuração BootMode somente leitura, como determinadas implementações HP ou Cisco, precisam ser configurados manualmente em modo UEFI antes da instalação, com o parâmetro explicitamente declarado.

Para o nosso laboratório, utilizaremos UEFI sem introduzir ainda as dependências adicionais do Secure Boot.

---

# 17. rootDeviceHints — Selecionando corretamente o disco do RHCOS

Esse parâmetro merece uma seção própria devido ao impacto operacional de uma seleção incorreta.

## 17.1. Seleção utilizando o nome do dispositivo

Uma configuração simples seria:

```yaml
rootDeviceHints:
  deviceName: "/dev/sda"
```

Entretanto, a documentação do OpenShift 4.22 alerta que a ordem de identificação dos discos não é garantida.

Em equipamentos com múltiplos dispositivos:

```text
/dev/sda
/dev/sdb
/dev/sdc
```

O mesmo dispositivo físico pode receber um nome diferente dependendo da inicialização e da forma como o hardware é identificado.

Um dispositivo anteriormente chamado `/dev/sda` pode aparecer como `/dev/sdb`.

---

## 17.2. Seleção utilizando um caminho persistente

A Red Hat recomenda a utilização de atributos persistentes, como um caminho:

```text
/dev/disk/by-path/
```

Exemplo estrutural:

```yaml
rootDeviceHints:
  deviceName: "/dev/disk/by-path/<caminho-persistente-do-disco>"
```

O caminho deverá ser obtido no equipamento.

Uma consulta de inventário:

```bash
ls -l /dev/disk/by-path/
```

Exemplo hipotético:

```text
pci-0000:18:00.0-scsi-0:2:0:0 -> ../../sda
pci-0000:18:00.0-scsi-0:2:1:0 -> ../../sdb
```

A identificação por caminho é particularmente útil quando a intenção é selecionar uma posição específica na infraestrutura de armazenamento do servidor.

---

## 17.3. Seleção utilizando WWN

Outra opção documentada é:

```yaml
rootDeviceHints:
  wwnWithExtension: "0x64cd98f04fde100024684cf3034da501"
```

O identificador deve estar entre aspas para que o valor seja tratado como uma string.

A documentação alerta que declarar um WWN de forma inadequada pode provocar erros semelhantes a:

```text
No disks satisfied root device hints
```

Para inventariar os discos em um ambiente Linux disponível no servidor:

```bash
lsblk -d -o NAME,SIZE,MODEL,SERIAL,WWN,TYPE
```

Exemplo ilustrativo:

```text
NAME   SIZE MODEL          SERIAL       WWN
sda    447G SYSTEM-RAID    SYS001       0x64cd98f04fde100024684cf3034da501
sdb    3.5T DATA-DISK-01   DATA001      0x64cd98f04fde100024684cf3034da601
sdc    3.5T DATA-DISK-02   DATA002      0x64cd98f04fde100024684cf3034da602
```

A intenção é selecionar o disco lógico de sistema.

```mermaid
flowchart TB

    IPA["Ironic Python Agent"]

    HINT["rootDeviceHints"]

    MATCH["Identificação do dispositivo correspondente"]

    SYS["Disco de sistema<br/>RHCOS"]

    DATA1["Disco de dados 01"]

    DATA2["Disco de dados 02"]

    IPA --> HINT

    HINT --> MATCH

    MATCH --> SYS

    MATCH -.-> DATA1

    MATCH -.-> DATA2

    style SYS fill:#c8e6c9,stroke:#2e7d32,color:#111
```

## 17.4. Comparação das estratégias

| Estratégia | Campo | Consideração |
|---|---|---|
| Nome do kernel | `deviceName: /dev/sda` | Pode variar entre inicializações |
| Caminho persistente | `deviceName: /dev/disk/by-path/...` | Recomendado pela documentação |
| WWN | `wwnWithExtension` | Identificação persistente do dispositivo |

### Cuidado com ambientes hiperconvergentes

Quando os servidores possuem discos destinados ao armazenamento distribuído, a seleção incorreta pode comprometer o planejamento do storage.

Além disso, o `rootDeviceHints` seleciona o destino da instalação. Ele não deve ser interpretado como um mecanismo de proteção ou exclusão dos demais discos durante todas as operações de limpeza do Ironic.

📖 [Configuring the install-config.yaml file — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_the_install_config_file_install_a_bare_metal_ipi_cluster)

---

# 18. networkConfig — Configuração declarativa de rede por servidor

O bloco `networkConfig` permite incorporar configurações NMState diretamente na definição dos hosts.

A documentação do IPI Bare Metal 4.22 apresenta suporte a recursos como:

- Configuração estática de IP.
- Ethernet.
- VLAN.
- VXLAN.
- Bridges.
- Bonds.
- MTU.
- DNS.
- Rotas.

Essa funcionalidade é fundamental para nosso projeto.

## 18.1. Estrutura

```yaml
networkConfig:

  interfaces:
    - name: eno1

    - name: eno2

    - name: bond0

  dns-resolver:
    config:
      server: []

  routes:
    config: []
```

O NMState descreve o estado de rede desejado para aquele servidor.

É importante observar que o campo está dentro da definição de cada host.

```yaml
platform:
  baremetal:
    hosts:
      - name: master-01
        networkConfig: {}

      - name: master-02
        networkConfig: {}

      - name: master-03
        networkConfig: {}
```

Cada servidor possui seu próprio endereço IP, inventário de interfaces e demais configurações individuais.

📖 [Configuring host network interfaces — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)

---

# 19. Configuração do bond active-backup

Na aula anterior, vimos que o OpenShift Virtualization suporta os seguintes modos de bonding:

| Modo | Nome |
|---:|---|
| 1 | `active-backup` |
| 2 | `balance-xor` |
| 4 | `802.3ad` |

Para o nosso primeiro ambiente, utilizaremos `active-backup`.

A escolha reduz a dependência de uma negociação LACP durante as diferentes fases da instalação.

## 19.1. Configuração física esperada

```mermaid
flowchart TB

    subgraph SERVER["Master 01"]

        RHCOS["RHCOS"]

        BOND["bond0<br/>192.168.10.11/24"]

        E1["eno1<br/>Interface preferencial"]

        E2["eno2<br/>Interface de backup"]

        RHCOS --> BOND

        BOND --> E1

        BOND -.-> E2

    end

    E1 --> SW1["Switch A<br/>Access VLAN 10"]

    E2 --> SW2["Switch B<br/>Access VLAN 10"]

    SW1 --> NET["Baremetal Network"]

    SW2 --> NET

    style E1 fill:#c8e6c9,stroke:#2e7d32,color:#111
    style E2 fill:#eeeeee,stroke:#616161,color:#111
```

Os switches devem fornecer conectividade à mesma rede operacional pelas duas portas.

O exemplo pressupõe que a VLAN 10 seja apresentada sem tag ao servidor.

---

## 19.2. Declaração das interfaces físicas

```yaml
interfaces:

  - name: eno1
    type: ethernet
    state: up
    mtu: 1500
    mac-address: "00:11:22:33:11:01"

    ipv4:
      enabled: false

    ipv6:
      enabled: false

  - name: eno2
    type: ethernet
    state: up
    mtu: 1500
    mac-address: "00:11:22:33:11:02"

    ipv4:
      enabled: false

    ipv6:
      enabled: false
```

### Explicação dos campos

| Campo | Finalidade |
|---|---|
| `name` | Nome da interface no servidor |
| `type: ethernet` | Interface Ethernet |
| `state: up` | Interface administrativamente ativa |
| `mtu: 1500` | MTU configurada |
| `mac-address` | Endereço MAC utilizado na configuração da interface |
| `ipv4.enabled: false` | Ausência de endereçamento IPv4 individual |
| `ipv6.enabled: false` | IPv6 desabilitado no perfil IPv4 deste exemplo |

O endereço IP operacional será configurado na interface lógica do bond.

O campo `mac-address` precisa ser tratado com cuidado. Ele representa um endereço configurado pelo NMState e não deve ser utilizado indiscriminadamente como substituto de um mecanismo de descoberta ou renomeação automática de interfaces.

No modelo consolidado, utilizaremos os nomes reais esperados das interfaces e omitiremos a redefinição de seus endereços MAC nas portas físicas.

---

## 19.3. Declaração do bond

```yaml
- name: bond0
  type: bond
  state: up
  mtu: 1500

  link-aggregation:

    mode: active-backup

    options:
      primary: eno1

    port:
      - eno1
      - eno2
```

### Explicação

| Campo | Valor | Finalidade |
|---|---|---|
| `name` | `bond0` | Identificação da interface lógica |
| `type` | `bond` | Agregação de interfaces |
| `mode` | `active-backup` | Redundância ativo/reserva |
| `primary` | `eno1` | Interface preferencial |
| `port` | `eno1`, `eno2` | Participantes do bond |
| `mtu` | `1500` | MTU operacional |

A política de monitoramento dos enlaces também deverá ser validada na configuração final.

Nos exemplos consolidados, acrescentaremos `miimon: "150"` como parâmetro ilustrativo de monitoramento, baseado na estrutura de configuração NMState apresentada pela documentação 4.22 de bonds e VLANs.

O valor de 150 ms é uma premissa do exemplo e não constitui um requisito específico do IPI.

---

## 19.4. Configurando o IP estático no bond

```yaml
- name: bond0
  type: bond
  state: up
  mtu: 1500

  link-aggregation:
    mode: active-backup

    options:
      primary: eno1
      miimon: "150"

    port:
      - eno1
      - eno2

  ipv4:
    enabled: true
    dhcp: false

    address:
      - ip: 192.168.10.11
        prefix-length: 24

  ipv6:
    enabled: false
```

O resultado desejado será:

```text
eno1
  └── Participante de bond0

eno2
  └── Participante de bond0

bond0
  └── 192.168.10.11/24
```

O endereço IPv4 pertence à interface lógica utilizada pelo servidor.

Posteriormente, a integração com Open vSwitch e OVN-Kubernetes deverá ser considerada durante a análise da configuração efetiva do node.

📖 [Configuring host network interfaces for dual-port NIC — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_dual_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)

---

# 20. Configuração de DNS e rota padrão

## 20.1. Servidores DNS

```yaml
dns-resolver:
  config:
    server:
      - 192.168.10.2
      - 192.168.10.3
```

Os servidores DNS utilizados pelos hosts precisam resolver os nomes envolvidos na instalação.

Entre eles:

```text
api.mgmt-01.example.com

*.apps.mgmt-01.example.com

Nomes dos servidores físicos

Registries

Serviços externos necessários
```

A documentação apresenta uma restrição específica:

> Não configure a opção `rotate` nos parâmetros do DNS resolver do cluster. Essa opção pode interromper a resolução DNS da API interna.

---

## 20.2. Rota padrão

```yaml
routes:
  config:
    - destination: 0.0.0.0/0
      next-hop-address: 192.168.10.1
      next-hop-interface: bond0
      table-id: 254
```

### Interpretação

| Parâmetro | Significado |
|---|---|
| `destination: 0.0.0.0/0` | Rota padrão IPv4 |
| `next-hop-address` | Gateway da rede |
| `next-hop-interface` | Interface utilizada para a saída |
| `table-id: 254` | Tabela principal de roteamento utilizada no exemplo |

O resultado operacional esperado é equivalente a uma rota:

```text
default via 192.168.10.1 dev bond0
```

Essa informação influencia também o processo de identificação do endereço operacional do servidor, conforme estudamos com o `baremetal-runtimecfg`.

---

# 21. Configuração completa de um servidor físico

Antes de construir o arquivo integral, vamos consolidar todas as informações de um master.

```yaml
- name: master-01
  role: master

  bmc:
    address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
    username: "<usuario-bmc>"
    password: "<senha-bmc>"
    disableCertificateVerification: false

  bootMACAddress: "00:11:22:33:11:01"

  bootMode: UEFI

  rootDeviceHints:
    wwnWithExtension: "0x64cd98f04fde100024684cf3034da501"

  networkConfig:

    interfaces:

      - name: eno1
        type: ethernet
        state: up
        mtu: 1500
        ipv4:
          enabled: false
        ipv6:
          enabled: false

      - name: eno2
        type: ethernet
        state: up
        mtu: 1500
        ipv4:
          enabled: false
        ipv6:
          enabled: false

      - name: bond0
        type: bond
        state: up
        mtu: 1500

        link-aggregation:

          mode: active-backup

          options:
            primary: eno1
            miimon: "150"

          port:
            - eno1
            - eno2

        ipv4:
          enabled: true
          dhcp: false

          address:
            - ip: 192.168.10.11
              prefix-length: 24

        ipv6:
          enabled: false

    dns-resolver:
      config:
        server:
          - 192.168.10.2
          - 192.168.10.3

    routes:
      config:
        - destination: 0.0.0.0/0
          next-hop-address: 192.168.10.1
          next-hop-interface: bond0
          table-id: 254
```

Essa entrada define quatro dimensões do servidor:

| Dimensão | Configuração |
|---|---|
| Identidade administrativa | Nome e role |
| Gerenciamento físico | Redfish, credenciais e BMC |
| Instalação do sistema operacional | BootMode e disco |
| Conectividade operacional | NMState, bond, IP, DNS e rota |

Os demais hosts seguirão o mesmo padrão, alterando os parâmetros específicos de cada equipamento.

---

# 22. Pull Secret e chave SSH

## 22.1. pullSecret

```yaml
pullSecret: '<CONTEUDO-JSON-DO-PULL-SECRET>'
```

O pull secret contém as credenciais utilizadas para acesso aos registries necessários à instalação.

O conteúdo real normalmente possui uma estrutura JSON semelhante a:

```json
{
  "auths": {
    "registry.example.com": {
      "auth": "<credencial>"
    }
  }
}
```

No `install-config.yaml`, o JSON precisa ser representado como uma string válida.

O exemplo acima é meramente estrutural e não representa o conteúdo suficiente para uma instalação da Red Hat.

---

## 22.2. sshKey

```yaml
sshKey: 'ssh-ed25519 <CHAVE-PUBLICA> administrador@provisioner'
```

A chave pública será utilizada para permitir o acesso administrativo por SSH aos nodes conforme o processo de instalação.

Essa possibilidade é especialmente importante durante o troubleshooting do IPI Bare Metal.

Quando a API ainda não está disponível, a investigação pode depender do acesso ao console físico e ao sistema operacional dos servidores.

### Cuidados

- Informar somente a chave pública.
- Manter a chave privada protegida.
- Evitar inserir credenciais reais em exemplos compartilhados.
- Proteger o diretório de instalação.
- Evitar versionar o `install-config.yaml` contendo segredos em texto aberto.

---

# 23. Exemplo consolidado do install-config.yaml

Agora podemos reunir os componentes estudados em um único modelo de configuração.

O exemplo considera:

- 3 masters.
- 3 workers.
- Dell iDRAC.
- Redfish Virtual Media.
- IPv4 estático.
- Ausência de DHCP.
- Ausência de provisioning network dedicada.
- Bond active-backup.
- MTU de 1500.
- Dois servidores DNS.
- Um servidor NTP.
- Discos identificados por WWN.
- Certificados BMC validados por CA.

Para reduzir a repetição, determinadas estruturas YAML simples foram escritas em formato compacto, mantendo a declaração individual de cada host.

> **Modelo de referência para revisão e homologação.** Os placeholders precisam ser substituídos. A configuração não foi executada contra hardware real nem validada por um binário do instalador 4.22. A representação exata do IP estático do bootstrap e a alocação dos serviços de provisionamento sem rede dedicada são pontos de validação obrigatória antes do deployment.

```yaml
apiVersion: v1

baseDomain: example.com

metadata:
  name: mgmt-01

networking:
  networkType: OVNKubernetes

  machineNetwork:
    - cidr: 192.168.10.0/24

  clusterNetwork:
    - cidr: 10.128.0.0/14
      hostPrefix: 23

  serviceNetwork:
    - 172.30.0.0/16

controlPlane:
  name: master
  replicas: 3

compute:
  - name: worker
    replicas: 3

platform:
  baremetal:

    provisioningNetwork: Disabled

    externalBridge: baremetal

    apiVIPs:
      - 192.168.10.5

    ingressVIPs:
      - 192.168.10.6

    bootstrapExternalStaticIP: "192.168.10.8/24"
    bootstrapExternalStaticGateway: "192.168.10.1"
    bootstrapExternalStaticDNS: "192.168.10.2"

    additionalNTPServers:
      - 192.168.10.4

    bmcCACert: |
      -----BEGIN CERTIFICATE-----
      <CONTEUDO-PEM-DA-CA-DOS-BMCS>
      -----END CERTIFICATE-----

    hosts:

      # ==================================================
      # MASTER 01
      # ==================================================

      - name: master-01
        role: master

        bmc:
          address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
          username: "<USUARIO-BMC-MASTER-01>"
          password: "<SENHA-BMC-MASTER-01>"
          disableCertificateVerification: false

        bootMACAddress: "00:11:22:33:11:01"
        bootMode: UEFI

        rootDeviceHints:
          wwnWithExtension: "0x64cd98f04fde100024684cf3034da501"

        networkConfig:
          interfaces:

            - name: eno1
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: eno2
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: bond0
              type: bond
              state: up
              mtu: 1500

              link-aggregation:
                mode: active-backup
                options:
                  primary: eno1
                  miimon: "150"
                port:
                  - eno1
                  - eno2

              ipv4:
                enabled: true
                dhcp: false
                address:
                  - ip: 192.168.10.11
                    prefix-length: 24

              ipv6: {enabled: false}

          dns-resolver:
            config:
              server:
                - 192.168.10.2
                - 192.168.10.3

          routes:
            config:
              - destination: 0.0.0.0/0
                next-hop-address: 192.168.10.1
                next-hop-interface: bond0
                table-id: 254

      # ==================================================
      # MASTER 02
      # ==================================================

      - name: master-02
        role: master

        bmc:
          address: idrac-virtualmedia://192.168.100.12/redfish/v1/Systems/System.Embedded.1
          username: "<USUARIO-BMC-MASTER-02>"
          password: "<SENHA-BMC-MASTER-02>"
          disableCertificateVerification: false

        bootMACAddress: "00:11:22:33:12:01"
        bootMode: UEFI

        rootDeviceHints:
          wwnWithExtension: "0x64cd98f04fde100024684cf3034da502"

        networkConfig:
          interfaces:

            - name: eno1
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: eno2
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: bond0
              type: bond
              state: up
              mtu: 1500

              link-aggregation:
                mode: active-backup
                options:
                  primary: eno1
                  miimon: "150"
                port:
                  - eno1
                  - eno2

              ipv4:
                enabled: true
                dhcp: false
                address:
                  - ip: 192.168.10.12
                    prefix-length: 24

              ipv6: {enabled: false}

          dns-resolver:
            config:
              server:
                - 192.168.10.2
                - 192.168.10.3

          routes:
            config:
              - destination: 0.0.0.0/0
                next-hop-address: 192.168.10.1
                next-hop-interface: bond0
                table-id: 254

      # ==================================================
      # MASTER 03
      # ==================================================

      - name: master-03
        role: master

        bmc:
          address: idrac-virtualmedia://192.168.100.13/redfish/v1/Systems/System.Embedded.1
          username: "<USUARIO-BMC-MASTER-03>"
          password: "<SENHA-BMC-MASTER-03>"
          disableCertificateVerification: false

        bootMACAddress: "00:11:22:33:13:01"
        bootMode: UEFI

        rootDeviceHints:
          wwnWithExtension: "0x64cd98f04fde100024684cf3034da503"

        networkConfig:
          interfaces:

            - name: eno1
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: eno2
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: bond0
              type: bond
              state: up
              mtu: 1500

              link-aggregation:
                mode: active-backup
                options:
                  primary: eno1
                  miimon: "150"
                port:
                  - eno1
                  - eno2

              ipv4:
                enabled: true
                dhcp: false
                address:
                  - ip: 192.168.10.13
                    prefix-length: 24

              ipv6: {enabled: false}

          dns-resolver:
            config:
              server:
                - 192.168.10.2
                - 192.168.10.3

          routes:
            config:
              - destination: 0.0.0.0/0
                next-hop-address: 192.168.10.1
                next-hop-interface: bond0
                table-id: 254

      # ==================================================
      # WORKER 01
      # ==================================================

      - name: worker-01
        role: worker

        bmc:
          address: idrac-virtualmedia://192.168.100.31/redfish/v1/Systems/System.Embedded.1
          username: "<USUARIO-BMC-WORKER-01>"
          password: "<SENHA-BMC-WORKER-01>"
          disableCertificateVerification: false

        bootMACAddress: "00:11:22:33:31:01"
        bootMode: UEFI

        rootDeviceHints:
          wwnWithExtension: "0x64cd98f04fde100024684cf3034da511"

        networkConfig:
          interfaces:

            - name: eno1
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: eno2
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: bond0
              type: bond
              state: up
              mtu: 1500

              link-aggregation:
                mode: active-backup
                options:
                  primary: eno1
                  miimon: "150"
                port:
                  - eno1
                  - eno2

              ipv4:
                enabled: true
                dhcp: false
                address:
                  - ip: 192.168.10.31
                    prefix-length: 24

              ipv6: {enabled: false}

          dns-resolver:
            config:
              server:
                - 192.168.10.2
                - 192.168.10.3

          routes:
            config:
              - destination: 0.0.0.0/0
                next-hop-address: 192.168.10.1
                next-hop-interface: bond0
                table-id: 254

      # ==================================================
      # WORKER 02
      # ==================================================

      - name: worker-02
        role: worker

        bmc:
          address: idrac-virtualmedia://192.168.100.32/redfish/v1/Systems/System.Embedded.1
          username: "<USUARIO-BMC-WORKER-02>"
          password: "<SENHA-BMC-WORKER-02>"
          disableCertificateVerification: false

        bootMACAddress: "00:11:22:33:32:01"
        bootMode: UEFI

        rootDeviceHints:
          wwnWithExtension: "0x64cd98f04fde100024684cf3034da512"

        networkConfig:
          interfaces:

            - name: eno1
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: eno2
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: bond0
              type: bond
              state: up
              mtu: 1500

              link-aggregation:
                mode: active-backup
                options:
                  primary: eno1
                  miimon: "150"
                port:
                  - eno1
                  - eno2

              ipv4:
                enabled: true
                dhcp: false
                address:
                  - ip: 192.168.10.32
                    prefix-length: 24

              ipv6: {enabled: false}

          dns-resolver:
            config:
              server:
                - 192.168.10.2
                - 192.168.10.3

          routes:
            config:
              - destination: 0.0.0.0/0
                next-hop-address: 192.168.10.1
                next-hop-interface: bond0
                table-id: 254

      # ==================================================
      # WORKER 03
      # ==================================================

      - name: worker-03
        role: worker

        bmc:
          address: idrac-virtualmedia://192.168.100.33/redfish/v1/Systems/System.Embedded.1
          username: "<USUARIO-BMC-WORKER-03>"
          password: "<SENHA-BMC-WORKER-03>"
          disableCertificateVerification: false

        bootMACAddress: "00:11:22:33:33:01"
        bootMode: UEFI

        rootDeviceHints:
          wwnWithExtension: "0x64cd98f04fde100024684cf3034da513"

        networkConfig:
          interfaces:

            - name: eno1
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: eno2
              type: ethernet
              state: up
              mtu: 1500
              ipv4: {enabled: false}
              ipv6: {enabled: false}

            - name: bond0
              type: bond
              state: up
              mtu: 1500

              link-aggregation:
                mode: active-backup
                options:
                  primary: eno1
                  miimon: "150"
                port:
                  - eno1
                  - eno2

              ipv4:
                enabled: true
                dhcp: false
                address:
                  - ip: 192.168.10.33
                    prefix-length: 24

              ipv6: {enabled: false}

          dns-resolver:
            config:
              server:
                - 192.168.10.2
                - 192.168.10.3

          routes:
            config:
              - destination: 0.0.0.0/0
                next-hop-address: 192.168.10.1
                next-hop-interface: bond0
                table-id: 254

pullSecret: '<CONTEUDO-JSON-DO-PULL-SECRET>'

sshKey: 'ssh-ed25519 <CHAVE-PUBLICA> administrador@provisioner'
```

---

# 24. Como adaptar o arquivo para LACP — 802.3ad

Caso a infraestrutura física de rede esteja configurada para agregação dinâmica de enlaces, podemos avaliar a utilização do modo `802.3ad`.

Esse modo está entre aqueles suportados pelo OpenShift Virtualization na documentação 4.22.

A alteração principal ocorrerá dentro da configuração `link-aggregation`.

## 24.1. Configuração atual

```yaml
link-aggregation:
  mode: active-backup

  options:
    primary: eno1
    miimon: "150"

  port:
    - eno1
    - eno2
```

## 24.2. Exemplo para LACP

```yaml
link-aggregation:
  mode: 802.3ad

  options:
    miimon: "150"

  port:
    - eno1
    - eno2
```

A configuração final deverá considerar os parâmetros de agregação exigidos pelo desenho de switching.

A opção de interface preferencial utilizada pelo `active-backup` foi retirada do exemplo de LACP.

## 24.3. Dependências externas

```mermaid
flowchart TB

    subgraph NODE["Servidor físico"]

        BOND["bond0<br/>802.3ad"]

        E1["eno1"]

        E2["eno2"]

        BOND --> E1
        BOND --> E2

    end

    subgraph SWITCHING["Infraestrutura de switching"]

        S1["Switch A"]

        S2["Switch B"]

        LAG["Agregação LACP lógica"]

        S1 --> LAG

        S2 --> LAG

    end

    E1 --> S1

    E2 --> S2

    LAG --> NETWORK["Baremetal Network"]
```

Antes de utilizar essa configuração, precisamos validar:

- Compatibilidade dos switches.
- Configuração da agregação multichassis, quando aplicável.
- VLANs disponibilizadas pelo agregado.
- Configurações de MTU.
- Comportamento durante a inicialização do ambiente Live.
- Recuperação após falha de uma interface.
- Funcionamento após reboot do RHCOS.

O uso de Virtual Media elimina a dependência do PXE para inicializar o servidor. A conectividade do ambiente Live continua necessária para o provisionamento.

---

# 25. Como adaptar o arquivo para VLAN sobre bond

Em alguns ambientes, a rede principal do OpenShift será fornecida por uma VLAN tagged, em vez de uma VLAN apresentada sem tag ao servidor.

Considere:

```text
eno1 + eno2
     │
     ▼
   bond0
     │
     ▼
  bond0.10
     │
     ▼
192.168.10.11/24
```

A configuração de endereçamento deverá ser movida para a interface VLAN.

## 25.1. Exemplo NMState

```yaml
networkConfig:

  interfaces:

    - name: eno1
      type: ethernet
      state: up
      mtu: 1500
      ipv4:
        enabled: false
      ipv6:
        enabled: false

    - name: eno2
      type: ethernet
      state: up
      mtu: 1500
      ipv4:
        enabled: false
      ipv6:
        enabled: false

    - name: bond0
      type: bond
      state: up
      mtu: 1500

      link-aggregation:
        mode: active-backup

        options:
          primary: eno1
          miimon: "150"

        port:
          - eno1
          - eno2

      ipv4:
        enabled: false

      ipv6:
        enabled: false

    - name: bond0.10
      type: vlan
      state: up
      mtu: 1500

      vlan:
        base-iface: bond0
        id: 10

      ipv4:
        enabled: true
        dhcp: false

        address:
          - ip: 192.168.10.11
            prefix-length: 24

      ipv6:
        enabled: false

  dns-resolver:
    config:
      server:
        - 192.168.10.2
        - 192.168.10.3

  routes:
    config:
      - destination: 0.0.0.0/0
        next-hop-address: 192.168.10.1
        next-hop-interface: bond0.10
        table-id: 254
```

## 25.2. Diferença entre os dois modelos

| Característica | Rede sem tag | VLAN tagged |
|---|---|---|
| Interface com IP | `bond0` | `bond0.10` |
| Interface da rota padrão | `bond0` | `bond0.10` |
| VLAN definida no NMState | Não | Sim |
| Porta do switch | Access ou apresentação equivalente sem tag | Trunk compatível |
| Identificação da VLAN no host | Não necessária | Necessária |

O exemplo combina estruturas NMState de bonds e VLANs com o mecanismo `networkConfig` do IPI.

A documentação de bonds e VLANs utilizada como apoio apresenta também exemplos do Agent-based Installer. A estrutura externa `agent-config.yaml` desse método não deve ser transferida para uma instalação IPI. O que estamos reaproveitando é a estrutura interna de configuração NMState.

O desenho de VLAN sobre bond como interface principal, incluindo sua integração com `br-ex` e o ambiente de bootstrap, deverá ser homologado antes da utilização em produção.

---

# 26. O que acontece quando o instalador processa esse arquivo?

Vamos acompanhar o comportamento esperado da arquitetura.

```mermaid
sequenceDiagram

    autonumber

    participant A as Administrador

    participant I as Instalador

    participant P as Provisioner

    participant B as Bootstrap VM

    participant R as Ironic

    participant D as iDRAC

    participant H as Servidor físico

    participant C as Control Plane definitivo

    A->>I: Fornece install-config.yaml

    I->>I: Interpreta inventário e parâmetros do cluster

    I->>P: Solicita criação da Bootstrap VM

    P->>B: Inicializa VM pela bridge baremetal

    B->>B: Configura IP, gateway e DNS do bootstrap

    B->>R: Inicializa serviços de provisionamento

    R->>D: Valida acesso Redfish e certificados

    R->>D: Solicita associação da mídia virtual

    D->>H: Inicializa imagem de provisionamento

    H->>H: Disponibiliza configuração de rede do host

    H->>R: Estabelece comunicação de provisionamento

    R->>H: Inspeção e preparação

    H->>H: Seleciona disco conforme rootDeviceHints

    H->>H: Instala RHCOS

    H->>C: Formação do control plane

    B->>C: Transferência do gerenciamento

    I->>P: Remove Bootstrap VM
```

A figura representa o fluxo funcional das operações.

A aplicação específica das configurações de rede aos diferentes artefatos de boot e ao RHCOS permanente envolve mecanismos internos adicionais. A sequência detalhada de geração de cada artefato não foi estabelecida integralmente pelas referências desta aula.

---

# 27. Como validar o install-config.yaml antes da instalação

Uma configuração dessa complexidade precisa ser validada em diferentes níveis.

Não devemos considerar um arquivo pronto para provisionamento apenas porque ele possui indentação YAML válida.

Existem pelo menos seis camadas de validação.

| Camada | Verificação |
|---|---|
| Sintaxe YAML | Estrutura e indentação |
| Schema do instalador | Campos e tipos reconhecidos pela release |
| NMState | Configuração das interfaces de rede |
| Inventário físico | MACs, BMCs, discos e roles |
| Infraestrutura externa | DNS, gateway, NTP e conectividade |
| Comportamento real | Teste controlado de provisionamento |

---

## 27.1. Validação do NMState

A documentação recomenda utilizar:

```bash
nmstatectl gc <arquivo-de-configuracao>
```

Por exemplo, podemos preparar um arquivo temporário contendo apenas a configuração NMState do primeiro master.

```yaml
interfaces:

  - name: eno1
    type: ethernet
    state: up
    mtu: 1500
    ipv4: {enabled: false}
    ipv6: {enabled: false}

  - name: eno2
    type: ethernet
    state: up
    mtu: 1500
    ipv4: {enabled: false}
    ipv6: {enabled: false}

  - name: bond0
    type: bond
    state: up
    mtu: 1500

    link-aggregation:
      mode: active-backup
      options:
        primary: eno1
        miimon: "150"
      port:
        - eno1
        - eno2

    ipv4:
      enabled: true
      dhcp: false
      address:
        - ip: 192.168.10.11
          prefix-length: 24

    ipv6:
      enabled: false

dns-resolver:
  config:
    server:
      - 192.168.10.2
      - 192.168.10.3

routes:
  config:
    - destination: 0.0.0.0/0
      next-hop-address: 192.168.10.1
      next-hop-interface: bond0
      table-id: 254
```

O conteúdo deve começar em `interfaces`, e não incluir a chave externa `networkConfig`.

Depois:

```bash
nmstatectl gc master-01-network.yaml
```

O objetivo é verificar se a estrutura pode ser processada pelo NMState.

A documentação alerta que o instalador não verifica completamente a sintaxe YAML interna do NMState.

Consequentemente, um arquivo pode passar pela interpretação inicial do instalador e apresentar falha posteriormente durante a configuração da rede do servidor.

> Utilize `nmstatectl gc` para gerar e verificar a configuração. Não execute indiscriminadamente `nmstatectl apply` no provisioner com o perfil destinado a outro servidor, pois isso poderá alterar a conectividade da própria máquina administrativa.

---

## 27.2. Validação do DNS

```bash
dig +short api.mgmt-01.example.com
```

Resultado esperado:

```text
192.168.10.5
```

```bash
dig +short test.apps.mgmt-01.example.com
```

Resultado esperado:

```text
192.168.10.6
```

Para os masters:

```bash
dig -x 192.168.10.11 +short
```

```bash
dig -x 192.168.10.12 +short
```

```bash
dig -x 192.168.10.13 +short
```

Resultados esperados:

```text
master-01.mgmt-01.example.com.
master-02.mgmt-01.example.com.
master-03.mgmt-01.example.com.
```

Faça a mesma validação para os workers.

Além disso, confirme a resolução mediante os dois servidores DNS:

```bash
dig @192.168.10.2 api.mgmt-01.example.com +short
```

```bash
dig @192.168.10.3 api.mgmt-01.example.com +short
```

---

## 27.3. Validação das interfaces físicas

A partir de um ambiente de inventário ou sistema operacional temporário disponível no equipamento:

```bash
ip -br link
```

Exemplo esperado:

```text
lo               UNKNOWN
eno1             UP
eno2             UP
eno3             DOWN
eno4             DOWN
```

Depois:

```bash
ip link show eno1
```

```bash
ip link show eno2
```

Compare os endereços MAC apresentados com o inventário do projeto.

Um dos erros mais comuns na preparação de servidores físicos é assumir que equipamentos aparentemente idênticos sempre apresentarão a mesma nomenclatura de interfaces.

A confirmação deve ser feita individualmente ou pelo inventário de hardware qualificado para o projeto.

---

## 27.4. Validação dos discos

```bash
lsblk -d -o NAME,SIZE,MODEL,SERIAL,WWN,TYPE
```

```bash
ls -l /dev/disk/by-path/
```

Para cada equipamento, confirme:

- Identificador persistente.
- Capacidade.
- Controladora.
- Disco destinado ao sistema operacional.
- Discos reservados para outras funções.
- Ausência de dados que precisem ser preservados.

Essa validação deverá ser realizada também para servidores que utilizam volumes RAID apresentados ao sistema operacional como um único dispositivo lógico.

---

## 27.5. Validação do BMC e Virtual Media

Para cada equipamento, devemos confirmar:

| Verificação | Resultado esperado |
|---|---|
| Endereço IP do BMC | Corresponde ao inventário |
| Conectividade com o BMC | Disponível |
| Usuário administrativo | Autorizado |
| Protocolo Redfish | Compatível |
| Virtual Media | Funcional |
| System ID | Confirmado |
| Firmware | Compatível com o procedimento |
| CA | Disponível e confiável |
| AutoAttach no Dell | Habilitado |
| Acesso às portas 6180 e 6183 | Conforme fluxo documentado |

A documentação do Dell iDRAC exige que o usuário informado possua privilégios administrativos.

Além da comunicação do instalador com o BMC, precisamos considerar o acesso dos controladores aos serviços de provisionamento.

📖 [BMC addressing for Dell iDRAC — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-bmc_addressing_for_dell_idrac_install_a_bare_metal_ipi_cluster)

📖 [Port access for the out-of-band management IP address — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_out_of_band_verify_bare_metal_ipi_prerequisites)

---

# 28. Organização e proteção dos arquivos de instalação

Para um ambiente de produção, recomendo separar os artefatos de planejamento dos artefatos utilizados diretamente pelo instalador.

Exemplo de organização administrativa:

```text
mgmt-01/
│
├── inventory/
│   ├── hardware.yaml
│   ├── network.yaml
│   └── storage.yaml
│
├── nmstate/
│   ├── master-01.yaml
│   ├── master-02.yaml
│   ├── master-03.yaml
│   ├── worker-01.yaml
│   ├── worker-02.yaml
│   └── worker-03.yaml
│
├── certificates/
│   └── bmc-ca.pem
│
├── templates/
│   └── install-config.yaml.template
│
├── protected/
│   └── install-config.yaml.original
│
└── clusterconfigs/
    └── install-config.yaml
```

Essa é uma proposta de organização para o projeto.

Somente o diretório de instalação deverá ser entregue ao comando do instalador.

## 28.1. Proteção do arquivo

O arquivo de configuração consolidado contém ou pode conter:

- Senhas dos BMCs.
- Pull secret.
- Endereços administrativos.
- Inventário dos servidores.
- Informações de rede.
- Certificados.
- Configurações de infraestrutura.

Uma prática administrativa seria criar o diretório com permissões restritas.

```bash
mkdir -p ~/mgmt-01/clusterconfigs
```

```bash
chmod 700 ~/mgmt-01/clusterconfigs
```

```bash
chmod 600 ~/mgmt-01/clusterconfigs/install-config.yaml
```

A cópia original contendo credenciais também precisa permanecer protegida.

Em uma futura automatização utilizando GitOps, a recomendação é manter templates e inventários não sensíveis sob versionamento e tratar as credenciais por mecanismos apropriados de gerenciamento de segredos.

---

# 29. Execução do instalador

Somente depois de concluir as validações anteriores, estaremos em condições de iniciar o procedimento.

A documentação do OpenShift 4.22 apresenta o comando:

```bash
./openshift-baremetal-install \
  --dir ~/mgmt-01/clusterconfigs \
  --log-level debug \
  create cluster
```

O diretório foi adaptado para a organização proposta nesta aula.

## 29.1. O que pode acontecer após esse comando?

O processo poderá:

- Criar a Bootstrap VM.
- Estabelecer comunicação com os BMCs.
- Controlar a inicialização dos servidores.
- Associar mídias virtuais.
- Iniciar operações de inspeção.
- Limpar discos.
- Instalar o RHCOS.
- Reinicializar os equipamentos.
- Formar o Management Cluster.

> **Este comando inicia operações reais de provisionamento e pode provocar perda de dados nos servidores físicos selecionados. Não deve ser utilizado como simples mecanismo de validação de YAML.**

📖 [Deploying the cluster via the OpenShift Container Platform installer — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-deploying_the_cluster_via_the_openshift_installer_install_a_bare_metal_ipi_cluster)

---

# 30. Acompanhamento e troubleshooting da configuração

## 30.1. Verificar o log do instalador

```bash
tail -f ~/mgmt-01/clusterconfigs/.openshift_install.log
```

O objetivo é identificar a fase atual da instalação e as mensagens de erro relacionadas ao inventário, provisionamento e bootstrap.

## 30.2. Verificar a Bootstrap VM

```bash
sudo virsh list --all
```

Exemplo esperado durante a fase temporária:

```text
 Id   Name                       State
------------------------------------------
 10   mgmt-01-abcde-bootstrap    running
```

## 30.3. Verificar os componentes do bootstrap

Quando o acesso SSH estiver disponível na rede do exemplo:

```bash
ssh core@192.168.10.8
```

Depois:

```bash
sudo podman ps -a
```

Para os logs do Ironic:

```bash
sudo podman logs -f ironic
```

O nome do container deve ser confirmado no ambiente.

## 30.4. Verificar os recursos após a API estar disponível

```bash
oc get nodes -o wide
```

```bash
oc get baremetalhosts -A
```

```bash
oc get machines -A
```

```bash
oc get clusteroperators
```

```bash
oc get pods -n openshift-machine-api -o wide
```

O objetivo é correlacionar as configurações declaradas no inventário inicial com o estado efetivo dos hosts físicos e dos nodes Kubernetes.

---

# 31. Problemas frequentes relacionados ao install-config.yaml

## 31.1. Problema — Bootstrap VM criada, mas sem acesso externo

### Configuração

```yaml
bootstrapExternalStaticIP: "192.168.10.8/24"
bootstrapExternalStaticGateway: "192.168.10.1"
```

O parâmetro de DNS está ausente.

### Possível consequência

O instalador poderá utilizar o gateway como referência DNS.

Caso o gateway não forneça resolução de nomes, o ambiente temporário poderá apresentar falhas para alcançar serviços necessários.

### Investigação

Confirme:

```yaml
bootstrapExternalStaticDNS: "192.168.10.2"
```

E verifique se a bridge `baremetal` está corretamente conectada.

---

## 31.2. Problema — Falha ao utilizar Virtual Media em servidores Dell

### Configuração inadequada para esse cenário

```yaml
bmc:
  address: redfish-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
```

### Configuração documentada para Dell

```yaml
bmc:
  address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
```

Também devem ser investigados:

- AutoAttach.
- Firmware.
- Certificados.
- System ID.
- Permissões do usuário.
- Conectividade de retorno do BMC.

---

## 31.3. Problema — Host não encontra o disco de instalação

### Mensagem possível

```text
No disks satisfied root device hints
```

### Hipóteses

- WWN incorreto.
- Identificador registrado para outro servidor.
- Nome do dispositivo alterado.
- Valor hexadecimal YAML interpretado inadequadamente.
- Disco lógico não apresentado pela controladora.

### Configuração correta do tipo de dado

```yaml
rootDeviceHints:
  wwnWithExtension: "0x64cd98f04fde100024684cf3034da501"
```

As aspas são importantes para preservar a representação textual do identificador.

---

## 31.4. Problema — Instalação aceita o YAML, mas a rede do host não funciona

### Hipótese

Erro na configuração interna do NMState.

Exemplo:

```yaml
link-aggregation:
  mode: active-backup
  port:
    - eno1
    - eno3
```

Entretanto, o hardware possui:

```text
eno1
eno2
```

O arquivo pode possuir uma estrutura YAML válida, mas referenciar uma interface inexistente ou inadequada ao desenho.

### Investigação

- Confirmar nomes das interfaces.
- Comparar endereços MAC.
- Verificar as portas do switch.
- Verificar o modo de bonding.
- Validar o NMState separadamente.
- Consultar o console remoto do equipamento.

---

## 31.5. Problema — Servidor recebe endereço, mas apresenta erro de hostname

### Possíveis causas

- Registro PTR inexistente.
- Registro PTR incorreto.
- Falha de resolução DNS durante o bootstrap.
- DNS configurado incorretamente no NMState.

Exemplo de validação:

```bash
dig -x 192.168.10.31 +short
```

Resultado esperado:

```text
worker-01.mgmt-01.example.com.
```

---

## 31.6. Problema — Bond funciona com uma interface, mas falha durante a perda do enlace

Esse cenário pode ocorrer quando a configuração é aceita e o tráfego funciona inicialmente, mas a infraestrutura alternativa não possui conectividade equivalente.

Pontos de investigação:

- Associação correta dos membros.
- VLAN disponível nas duas portas.
- Cabeamento.
- Estado dos links.
- Estratégia de monitoramento.
- Disponibilidade dos switches.
- Acesso ao gateway pelo enlace alternativo.

Depois da instalação, quando for possível acessar o node:

```bash
cat /proc/net/bonding/bond0
```

O objetivo é verificar os membros ativos, as interfaces participantes e o estado observado pelo mecanismo de bonding.

Uma instalação concluída com sucesso não comprova que a redundância física funciona corretamente durante uma falha real.

---

# 32. O que acontece com o install-config.yaml após a instalação?

Essa é uma diferença importante entre um artefato de instalação e uma configuração administrativa contínua.

Depois que o cluster está implantado, não devemos esperar que alterações posteriores no arquivo original sejam reconciliadas automaticamente.

A documentação é explícita em relação ao campo `networkConfig`.

Após o deployment, alterações nas interfaces dos hosts devem utilizar o Kubernetes NMState Operator.

## 32.1. Comparação entre instalação e operação

| Necessidade | Durante a instalação | Após a instalação |
|---|---|---|
| Configurar IP estático | `networkConfig` | Kubernetes NMState Operator |
| Configurar bond | `networkConfig` | Kubernetes NMState Operator |
| Configurar VLAN | `networkConfig` | Kubernetes NMState Operator |
| Configurar rota adicional | `networkConfig` | Kubernetes NMState Operator |
| Configurar DNS dos hosts | Configuração inicial de rede | Procedimento de administração suportado |
| Selecionar disco para provisionamento | `rootDeviceHints` | Gerenciamento do ciclo de vida bare metal |
| Gerenciar servidor físico | Inventário `hosts` | BareMetalHost e mecanismos de gerenciamento |
| Expandir infraestrutura | `compute.replicas` e inventário inicial | Procedimentos de expansão do cluster |

```mermaid
flowchart LR

    subgraph INSTALL["Instalação — Day 0"]

        CONFIG["install-config.yaml"]

        HOSTS["Inventário físico"]

        NM["networkConfig"]

        CONFIG --> HOSTS
        CONFIG --> NM

    end

    subgraph RUNNING["Cluster operacional — Day 2"]

        BMH["BareMetalHost"]

        NNCP["NodeNetworkConfigurationPolicy"]

        OPS["Operators"]

    end

    INSTALL -->|"Provisionamento"| RUNNING
```

Isso terá consequências importantes quando começarmos a administrar redes adicionais de armazenamento, Live Migration e conectividade externa das VMs.

---

# 33. Checklist final de revisão do install-config.yaml

## 33.1. Identidade do cluster

- [ ] `apiVersion: v1` configurado.
- [ ] `baseDomain` correto.
- [ ] Nome do cluster validado.
- [ ] Domínio completo compatível com o DNS.
- [ ] Registros de API e Ingress existentes.

## 33.2. Redes OpenShift

- [ ] `networkType: OVNKubernetes`.
- [ ] `machineNetwork` correspondente à rede operacional.
- [ ] `clusterNetwork` dimensionada.
- [ ] `serviceNetwork` planejada.
- [ ] Ausência de conflitos de endereçamento.
- [ ] Planejamento das redes futuras dos Hosted Clusters.

## 33.3. Bootstrap e provisionamento

- [ ] `provisioningNetwork: Disabled`.
- [ ] Bridge `baremetal` existente no provisioner.
- [ ] IP estático do bootstrap reservado.
- [ ] Formato de `bootstrapExternalStaticIP` confirmado para a release utilizada.
- [ ] Gateway do bootstrap configurado.
- [ ] DNS do bootstrap explicitamente configurado.
- [ ] Endereços dos serviços de provisionamento planejados.
- [ ] Comunicação entre BMCs e infraestrutura de provisionamento validada.

## 33.4. BMC e Redfish

- [ ] Endereços BMC corretos.
- [ ] Credenciais administrativas disponíveis.
- [ ] Driver compatível com o fabricante.
- [ ] System ID validado.
- [ ] Virtual Media funcional.
- [ ] AutoAttach habilitado quando necessário.
- [ ] Firmware compatível.
- [ ] `bmcCACert` válido.
- [ ] Validação dos certificados habilitada.

## 33.5. Inventário dos servidores

- [ ] Três entradas com `role: master`.
- [ ] Quantidade de workers coerente com `compute.replicas`.
- [ ] Nomes únicos.
- [ ] Endereços MAC únicos.
- [ ] Endereços BMC únicos.
- [ ] BootMode validado.
- [ ] Discos identificados individualmente.
- [ ] WWNs representados como strings.
- [ ] Dados que precisam ser preservados protegidos.

## 33.6. NMState

- [ ] Interfaces físicas presentes no hardware.
- [ ] Modo de bonding suportado.
- [ ] Interfaces corretamente associadas ao bond.
- [ ] Endereço IP configurado na interface lógica correta.
- [ ] Gateway correto.
- [ ] DNS configurado.
- [ ] Registros PTR válidos.
- [ ] MTU compatível com os switches.
- [ ] Ausência da opção `rotate` no DNS.
- [ ] Configurações testadas com `nmstatectl gc`.

## 33.7. Segurança e operação

- [ ] Pull secret válido.
- [ ] Chave SSH pública correta.
- [ ] Arquivos de instalação protegidos.
- [ ] Credenciais ausentes dos repositórios em texto aberto.
- [ ] Cópia original protegida.
- [ ] Console remoto dos servidores disponível.
- [ ] Procedimento de recuperação de uma instalação malsucedida planejado.
- [ ] Validação final utilizando o binário da release 4.22 selecionada.

---

# 34. Conclusões arquiteturais

O `install-config.yaml` de uma instalação IPI Bare Metal representa uma combinação de elementos que, em ambientes VMware, normalmente estão distribuídos entre diferentes ferramentas de gerenciamento.

```mermaid
flowchart TB

    INSTALL["install-config.yaml"]

    INSTALL --> CLUSTER["Identidade e configuração OpenShift"]

    INSTALL --> HARDWARE["Inventário físico"]

    INSTALL --> BMC["Gerenciamento Redfish"]

    INSTALL --> DISK["Seleção dos discos"]

    INSTALL --> BOOT["Rede do bootstrap"]

    INSTALL --> NETWORK["Rede individual dos hosts"]

    NETWORK --> BOND["Bonds"]

    NETWORK --> IP["IPs estáticos"]

    NETWORK --> ROUTE["Gateways e rotas"]

    NETWORK --> DNS["DNS"]

    HARDWARE --> DEPLOY["Provisionamento físico"]

    BMC --> DEPLOY

    DISK --> DEPLOY

    BOOT --> DEPLOY

    NETWORK --> DEPLOY

    CLUSTER --> DEPLOY

    DEPLOY --> MGMT["Management Cluster OpenShift 4.22"]

    MGMT --> VIRT["OpenShift Virtualization"]

    MGMT --> MCE["Multicluster Engine"]

    MCE --> HCP["Hosted Control Planes"]

    VIRT --> WORKERS["Workers virtuais dos Hosted Clusters"]
```

Os principais conhecimentos que devem permanecer consolidados são:

1. O inventário físico é parte fundamental da configuração IPI Bare Metal.
2. O uso de Virtual Media permite eliminar a dependência de uma provisioning network dedicada.
3. Uma instalação sem DHCP exige configuração explícita da conectividade da Bootstrap VM.
4. A escolha do driver Redfish depende da implementação do controlador BMC.
5. A validação dos certificados BMC deve integrar o planejamento de segurança.
6. Os discos de instalação devem ser identificados por atributos persistentes.
7. Cada servidor pode possuir uma configuração NMState individual.
8. O endereço IP operacional deve ser associado à interface lógica adequada ao projeto.
9. A sintaxe do NMState precisa ser validada separadamente.
10. A configuração de instalação não substitui os mecanismos de administração contínua do OpenShift.
11. A validação do inventário deve ocorrer antes de qualquer operação capaz de limpar ou instalar sistemas operacionais nos discos físicos.

A qualidade desse arquivo terá impacto direto na previsibilidade da instalação, na repetibilidade das expansões futuras e na estabilidade da infraestrutura que hospedará os Hosted Clusters.

---

# 35. Referências oficiais consultadas

## Red Hat OpenShift Container Platform 4.22 — Configuração do instalador

| Assunto | Documentação oficial |
|---|---|
| Estrutura do install-config.yaml para Bare Metal | [Configuring the install-config.yaml file](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_the_install_config_file_install_a_bare_metal_ipi_cluster) |
| Parâmetros adicionais, VIPs, bootstrap e BootMode | [Additional installation configuration parameters](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-additional_install_config_parameters_install_a_bare_metal_ipi_cluster) |
| Instalação sem provisioning network | [Deploying with no provisioning network](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-modifying_install_config_for_no_provisioning_network_install_a_bare_metal_ipi_cluster) |
| Pré-requisitos de instalação | [Verify bare metal IPI prerequisites](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-verify_bare_metal_ipi_prerequisites_intro_verify_bare_metal_ipi_prerequisites) |
| Arquitetura e fluxo do provisionamento | [Installation overview](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites) |
| Procedimento de implantação Bare Metal | [Install a bare metal IPI cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-install_a_bare_metal_ipi_cluster_intro_install_a_bare_metal_ipi_cluster) |
| Execução do instalador | [Deploying the cluster via the OpenShift Container Platform installer](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-deploying_the_cluster_via_the_openshift_installer_install_a_bare_metal_ipi_cluster) |

## Red Hat OpenShift Container Platform 4.22 — Redfish e BMC

| Assunto | Documentação oficial |
|---|---|
| Endereçamento BMC para Dell | [BMC addressing for Dell iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-bmc_addressing_for_dell_idrac_install_a_bare_metal_ipi_cluster) |
| Virtual Media, certificados e AutoAttach no Dell | [Redfish virtual media for Dell iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_dell_idrac) |
| Virtual Media e certificados no HPE | [Redfish virtual media for HPE iLO](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_hpe_ilo) |
| Redfish Network Boot | [Redfish network boot for iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_network_boot_for_idrac) |
| IPMI e dependência de PXE | [IPMI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipmi) |
| Portas de comunicação out-of-band | [Port access for the out-of-band management IP address](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_out_of_band_verify_bare_metal_ipi_prerequisites) |

## Red Hat OpenShift Container Platform 4.22 — NMState, bonds e endereçamento

| Assunto | Documentação oficial |
|---|---|
| Configuração de interfaces pelo install-config.yaml | [Configuring host network interfaces](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster) |
| Configuração de NICs de duas portas e modos de bonding suportados | [Configuring host network interfaces for dual-port NIC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_dual_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster) |
| Configuração das bridges do provisioner | [Configuring networking](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_networking_install_a_bare_metal_ipi_cluster) |
| Configuração de interfaces físicas | [Configuring NICs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_nics) |
| Exemplo de interface VLAN com NMState | [Example: VLAN interface node network configuration policy](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-virt_example_vlan_nncp) |
| Requisitos de DNS | [DNS requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_dns_verify_bare_metal_ipi_prerequisites) |
| Reservas de IP e identidade dos nodes | [Reserving IP addresses for nodes with the DHCP server](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_reserving_ip_addresses_verify_bare_metal_ipi_prerequisites) |
| Seleção do IP operacional | [The baremetal-runtimecfg tool](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_baremetal_runtimecfg_ip_assignment_install_a_bare_metal_ipi_cluster) |

## Red Hat OpenShift Container Platform 4.22 — Preparação para virtualização e HCP

| Assunto | Documentação oficial |
|---|---|
| Requisitos de alta disponibilidade | [High availability requirements for OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_ha_prepare_to_install_on_bare_metal) |
| Requisitos de Live Migration | [Live migration requirements for OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_lm_verify_bare_metal_ipi_prerequisites) |
| Pré-requisitos para Hosted Control Planes sobre KubeVirt | [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs) |

---

# Fase 2 — Bare Metal e instalação do Management Cluster

## Aula 6 — Preparação do provisioner RHEL 9.8 e execução da instalação IPI Bare Metal

**Versão de referência:** Red Hat OpenShift Container Platform 4.22.

Nesta aula, vamos transformar o planejamento das aulas anteriores em um procedimento de instalação do Management Cluster.

Partiremos de servidores físicos preparados, infraestrutura de rede disponível, DNS configurado e um `install-config.yaml` previamente elaborado.

Nosso objetivo será compreender tanto a execução dos comandos quanto os processos internos desencadeados pelo instalador.

Ao final, você deverá compreender como:

- Preparar o servidor provisioner.
- Configurar o ambiente de virtualização utilizado durante o bootstrap.
- Configurar a bridge Linux da rede bare metal.
- Obter o instalador correspondente à versão desejada.
- Validar as configurações de rede dos servidores físicos.
- Executar a instalação IPI utilizando Redfish Virtual Media.
- Acompanhar o provisionamento dos servidores.
- Identificar falhas nas diferentes etapas da instalação.
- Validar o funcionamento inicial do Management Cluster.

> **Importante:** Os comandos e configurações apresentados constituem um roteiro de laboratório baseado na documentação do OpenShift 4.22. Eles não foram executados em servidores físicos. Os endereços, interfaces, credenciais e identificadores de hardware devem corresponder ao ambiente real.

---

# 1. Arquitetura do ambiente que será instalado

Manteremos a arquitetura definida nas aulas anteriores.

## 1.1. Características do ambiente

| Componente | Configuração |
|---|---|
| OpenShift Container Platform | 4.22 |
| Método de instalação | IPI Bare Metal |
| Sistema operacional do provisioner | RHEL 9.8 |
| Arquitetura | x86_64 |
| Fabricante dos servidores | Dell PowerEdge |
| BMC | Dell iDRAC |
| Protocolo de gerenciamento | Redfish |
| Método de boot remoto | Virtual Media |
| Provisioning Network | Disabled |
| Endereçamento IP | Estático |
| DHCP | Ausente |
| Bond dos servidores | Active-backup |
| MTU | 1500 |
| Control plane nodes | 3 |
| Worker nodes | 3 |
| Network plugin | OVN-Kubernetes |
| Load Balancing | Gerenciado pela plataforma |

Estamos preparando o Management Cluster que, posteriormente, receberá o OpenShift Virtualization e os componentes necessários para hospedar múltiplos Hosted Clusters.

## 1.2. Planejamento de endereçamento

### Baremetal Network — VLAN 10

| Componente | Endereço IP |
|---|---|
| Rede | `192.168.10.0/24` |
| Gateway | `192.168.10.1` |
| DNS primário | `192.168.10.2` |
| DNS secundário | `192.168.10.3` |
| NTP | `192.168.10.4` |
| API VIP | `192.168.10.5` |
| Ingress VIP | `192.168.10.6` |
| Provisioner | `192.168.10.7` |
| Bootstrap VM | `192.168.10.8` |
| master-0 | `192.168.10.11` |
| master-1 | `192.168.10.12` |
| master-2 | `192.168.10.13` |
| worker-0 | `192.168.10.31` |
| worker-1 | `192.168.10.32` |
| worker-2 | `192.168.10.33` |

### Rede de gerenciamento Out-of-Band — VLAN 100

| Equipamento | Endereço iDRAC |
|---|---|
| master-0 | `192.168.100.11` |
| master-1 | `192.168.100.12` |
| master-2 | `192.168.100.13` |
| worker-0 | `192.168.100.31` |
| worker-1 | `192.168.100.32` |
| worker-2 | `192.168.100.33` |

Para este exemplo, consideraremos que existe roteamento entre as redes, com as respectivas políticas de firewall permitindo os fluxos necessários.

## 1.3. Visão geral da arquitetura durante a instalação

```mermaid
flowchart TB

    ADMIN[Administrador OpenShift]

    subgraph PROV["Provisioner — RHEL 9.8"]
        INSTALL[openshift-baremetal-install]
        OC[OpenShift CLI]
        LIB[Libvirt + QEMU/KVM]
        BR[Linux Bridge baremetal]
        BOOT[Bootstrap VM<br/>192.168.10.8]
        NIC[Interface física eno1]

        INSTALL --> LIB
        LIB --> BOOT
        BOOT --> BR
        BR --> NIC
    end

    subgraph NET["Baremetal Network — VLAN 10"]
        SW[Switches de rede]
        DNS[DNS]
        NTP[NTP]
        REG[Registries]
    end

    subgraph OOB["Rede Out-of-Band — VLAN 100"]
        BMC1[iDRAC master-0]
        BMC2[iDRAC master-1]
        BMC3[iDRAC master-2]
        BMC4[iDRAC workers]
    end

    subgraph CLUSTER["Servidores físicos"]
        M0[master-0]
        M1[master-1]
        M2[master-2]
        W[worker-0 a worker-2]
    end

    ADMIN --> INSTALL
    NIC --> SW

    SW --> DNS
    SW --> NTP
    SW --> REG

    BOOT -. Redfish .-> BMC1
    BOOT -. Redfish .-> BMC2
    BOOT -. Redfish .-> BMC3
    BOOT -. Redfish .-> BMC4

    BMC1 --> M0
    BMC2 --> M1
    BMC3 --> M2
    BMC4 --> W

    SW --- M0
    SW --- M1
    SW --- M2
    SW --- W
```

Observe que existem dois ambientes de virtualização conceitualmente diferentes ao longo do projeto.

| Tecnologia | Finalidade |
|---|---|
| Libvirt e QEMU/KVM no provisioner | Executar a Bootstrap VM durante a instalação |
| OpenShift Virtualization no Management Cluster | Executar futuramente as VMs dos Hosted Clusters |

Não precisamos instalar o OpenShift Virtualization para executar o bootstrap do próprio Management Cluster.

Essa distinção é fundamental para compreender a arquitetura.

---

# 2. O que é efetivamente o provisioner?

O provisioner é o servidor utilizado para orquestrar a instalação IPI Bare Metal.

Ele executa o instalador e fornece a infraestrutura local necessária para inicializar a Bootstrap VM.

Durante a instalação, o provisioner reúne os seguintes componentes.

| Componente | Responsabilidade |
|---|---|
| RHEL 9.8 | Sistema operacional do provisioner |
| `openshift-baremetal-install` | Orquestração da instalação |
| `oc` | Manipulação da release e administração do cluster |
| Libvirt | Gerenciamento da Bootstrap VM |
| QEMU/KVM | Execução da máquina virtual |
| NMState | Configuração declarativa de rede |
| Linux Bridge | Conectividade da Bootstrap VM |
| SSH | Acesso administrativo |
| Pull Secret | Autenticação para obtenção de imagens |
| Firewalld | Controle de acesso aos serviços locais |

## 2.1. Comparação com a instalação IPI no VMware

Como você já possui experiência em VMware, vale estabelecer uma correspondência entre os ambientes.

| OpenShift IPI VMware | OpenShift IPI Bare Metal |
|---|---|
| vCenter | BMCs e componentes de gerenciamento bare metal |
| ESXi | Servidores físicos que receberão RHCOS |
| Bootstrap VM no vSphere | Bootstrap VM local no provisioner |
| Port Group | Rede física e bridge Linux |
| Datastore | Discos físicos selecionados para instalação |
| API do vCenter | Redfish e APIs dos BMCs |
| Criação de VMs | Provisionamento de servidores físicos |
| Infraestrutura virtual previamente disponível | Hardware preparado individualmente |

A principal diferença operacional é que, no Bare Metal, o processo de instalação precisa interagir diretamente com o hardware.

Isso inclui operações como:

- Identificar servidores.
- Consultar informações de hardware.
- Controlar o estado de energia.
- Montar mídia virtual.
- Inicializar o servidor.
- Preparar discos.
- Instalar o RHCOS.
- Inicializar o sistema operacional instalado.

## 2.2. O provisioner permanece necessário após a instalação?

A arquitetura prevê que, após a configuração do control plane, o gerenciamento do provisionamento seja transferido da Bootstrap VM para os componentes executados no próprio cluster.

Essa transferência é frequentemente chamada de **pivot**.

A Bootstrap VM é removida pelo instalador.

O provisioner pode continuar sendo utilizado como servidor administrativo, desde que essa função seja planejada.

Entretanto, ele não passa a integrar automaticamente o control plane do OpenShift.

> **Recomendação operacional:** mantenha o provisioner e os artefatos da instalação disponíveis até a conclusão de todas as validações do ambiente. Se ele também hospedar serviços adicionais, como registry, DNS ou outros recursos administrativos, essas dependências deverão ser tratadas separadamente.

---

# 3. Visão geral das etapas de instalação

Antes de executar os comandos, vamos visualizar o processo completo.

```mermaid
flowchart TD
    A[Instalar RHEL 9.8]
    B[Preparar usuário administrativo]
    C[Registrar RHEL e habilitar repositórios]
    D[Instalar pacotes]
    E[Configurar Libvirt e KVM]
    F[Configurar bridge baremetal]
    G[Validar DNS NTP e BMC]
    H[Obter release e instalador]
    I[Preparar install-config.yaml]
    J[Validar configurações NMState]
    K[Executar create cluster]
    L[Criar Bootstrap VM]
    M[Inicializar Ironic]
    N[Provisionar servidores físicos]
    O[Inicializar control plane]
    P[Transferir gerenciamento para o cluster]
    Q[Remover Bootstrap VM]
    R[Concluir workers]
    S[Validar Management Cluster]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K
    K --> L --> M --> N --> O
    O --> P --> Q --> R --> S
```

Dividiremos a aula seguindo essas etapas.

---

# 4. Etapa 1 — Instalação do RHEL 9.8

A documentação do OpenShift Container Platform 4.22 especifica o **RHEL 9.8** para o provisioner.

A instalação do sistema operacional pode ser realizada, por exemplo, utilizando:

- Mídia de instalação do RHEL.
- Red Hat Satellite.
- PXE.
- Outros mecanismos de instalação da infraestrutura existente.

A instalação detalhada do próprio RHEL encontra-se fora do escopo do procedimento IPI documentado.

## 4.1. Configuração utilizada no laboratório

Para o provisioner, adotaremos a seguinte configuração inicial.

| Parâmetro | Valor |
|---|---|
| Hostname | `provisioner.example.com` |
| Sistema operacional | RHEL 9.8 |
| Arquitetura | x86_64 |
| Interface de rede | `eno1` |
| IP | `192.168.10.7/24` |
| Gateway | `192.168.10.1` |
| DNS primário | `192.168.10.2` |
| DNS secundário | `192.168.10.3` |
| NTP | `192.168.10.4` |

Para manter o procedimento alinhado ao exemplo oficial de configuração da bridge do provisioner, utilizaremos uma interface física nesse servidor.

Os seis servidores físicos que formarão o cluster utilizarão bonds com duas interfaces.

Essa é uma escolha de topologia do laboratório. A documentação consultada apresenta diretamente a bridge do provisioner sobre uma interface física e o bond dos servidores por meio de `hosts[].networkConfig`.

---

# 5. Etapa 2 — Preparação do usuário administrativo

A Red Hat utiliza nos procedimentos de referência um usuário chamado `kni`.

Esse usuário será responsável por executar as operações de instalação.

## 5.1. Criar o usuário

Inicialmente, execute como `root`.

```bash
useradd kni
```

Defina a senha.

```bash
passwd kni
```

Configure os privilégios administrativos.

```bash
echo "kni ALL=(root) NOPASSWD:ALL" \
  | tee -a /etc/sudoers.d/kni
```

Ajuste as permissões.

```bash
chmod 0440 /etc/sudoers.d/kni
```

### O que estamos configurando?

O usuário `kni` poderá executar comandos administrativos por meio de `sudo`.

Durante a preparação do ambiente, isso será necessário para realizar operações como:

- Instalar pacotes.
- Configurar serviços.
- Manipular interfaces de rede.
- Configurar recursos do Libvirt.
- Instalar os binários do OpenShift.

> **Cuidado em produção:** a configuração `NOPASSWD:ALL` concede privilégios administrativos amplos. Esse usuário e suas credenciais devem receber o mesmo nível de proteção aplicado a contas administrativas privilegiadas.

## 5.2. Gerar a chave SSH

Execute:

```bash
su - kni -c \
  "ssh-keygen -t ed25519 \
  -f /home/kni/.ssh/id_rsa \
  -N ''"
```

O comando segue o procedimento apresentado na documentação de instalação.

Embora o arquivo seja denominado `id_rsa`, o algoritmo utilizado nesse exemplo é Ed25519.

Serão gerados os arquivos:

```text
/home/kni/.ssh/
├── id_rsa
└── id_rsa.pub
```

| Arquivo | Finalidade |
|---|---|
| `id_rsa` | Chave privada |
| `id_rsa.pub` | Chave pública |

A chave pública será utilizada no campo `sshKey` do `install-config.yaml`.

Exemplo:

```yaml
sshKey: 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... kni@provisioner'
```

A chave permite o acesso administrativo aos sistemas RHCOS provisionados, incluindo a Bootstrap VM, quando necessário para troubleshooting.

**Nunca inclua o conteúdo da chave privada no `install-config.yaml`.**

## 5.3. Acessar o usuário

```bash
su - kni
```

A partir deste ponto, considere que os comandos serão executados como `kni`, utilizando `sudo` quando necessário.

---

# 6. Etapa 3 — Registro e habilitação dos repositórios RHEL

O provisioner precisa ter acesso aos pacotes necessários para executar o ambiente de instalação.

## 6.1. Registrar o servidor

O procedimento documentado utiliza o Red Hat Subscription Manager.

```bash
sudo subscription-manager register \
  --username='<USUARIO_RED_HAT>' \
  --password='<SENHA_RED_HAT>' \
  --auto-attach
```

Os valores entre `< >` representam parâmetros a serem substituídos.

> **Segurança:** evite registrar credenciais reais no histórico do shell ou em scripts compartilhados. Utilize o mecanismo de registro aprovado pela sua organização.

## 6.2. Habilitar os repositórios

Para a arquitetura x86_64:

```bash
sudo subscription-manager repos \
  --enable=rhel-9-for-x86_64-appstream-rpms \
  --enable=rhel-9-for-x86_64-baseos-rpms
```

Os dois repositórios utilizados são:

| Repositório | Finalidade |
|---|---|
| BaseOS | Componentes fundamentais do RHEL |
| AppStream | Aplicações e componentes adicionais |

O objetivo é disponibilizar os pacotes exigidos na preparação do provisioner.

---

# 7. Etapa 4 — Instalação dos pacotes

Execute:

```bash
sudo dnf install -y \
  libvirt \
  qemu-kvm \
  mkisofs \
  python3-devel \
  jq \
  ipmitool
```

Instale também as ferramentas necessárias para configuração declarativa de rede e sincronização de horário.

```bash
sudo dnf install -y \
  nmstate \
  chrony
```

## 7.1. Função dos pacotes

| Pacote | Responsabilidade |
|---|---|
| `libvirt` | Gerenciamento da infraestrutura de virtualização |
| `qemu-kvm` | Execução da Bootstrap VM |
| `mkisofs` | Manipulação e criação de imagens ISO |
| `python3-devel` | Dependências de desenvolvimento Python |
| `jq` | Manipulação de estruturas JSON |
| `ipmitool` | Administração e diagnóstico de dispositivos IPMI |
| `nmstate` | Configuração declarativa da rede |
| `chrony` | Sincronização de horário |

### Por que instalar `ipmitool` se utilizaremos Redfish?

O `ipmitool` integra a lista de pacotes indicada no procedimento de preparação do provisioner.

Sua instalação não determina qual protocolo será utilizado no provisionamento.

Essa escolha será definida pela configuração de BMC em cada host do `install-config.yaml`.

No nosso ambiente Dell, utilizaremos:

```yaml
address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
```

Portanto, o provisionamento planejado utilizará Redfish Virtual Media.

---

# 8. Etapa 5 — Configuração do Libvirt e QEMU/KVM

Esta é uma das etapas mais importantes da preparação.

O provisioner precisa ser capaz de executar localmente a Bootstrap VM.

## 8.1. Entendendo a pilha de virtualização

```mermaid
flowchart TB

    INSTALL[openshift-baremetal-install]
    LIB[Libvirt]
    QEMU[QEMU]
    KVM[KVM]
    CPU[CPU e memória físicas]

    VM[Bootstrap VM RHCOS]

    INSTALL --> LIB
    LIB --> QEMU
    QEMU --> KVM
    KVM --> CPU
    QEMU --> VM
```

O instalador utiliza a infraestrutura de virtualização disponibilizada pelo RHEL.

A Bootstrap VM será um ambiente temporário de execução dos componentes necessários para inicializar o cluster.

## 8.2. Adicionar o usuário ao grupo Libvirt

```bash
sudo usermod --append --groups libvirt kni
```

Abra uma nova sessão do usuário para que a associação ao grupo esteja disponível.

## 8.3. Configurar o Firewalld

Execute:

```bash
sudo systemctl start firewalld
```

Adicione o serviço HTTP à zona pública.

```bash
sudo firewall-cmd \
  --zone=public \
  --add-service=http \
  --permanent
```

Recarregue as configurações.

```bash
sudo firewall-cmd --reload
```

### Atenção às portas adicionais

A configuração anterior faz parte do procedimento básico de preparação do provisioner.

Para um ambiente que utiliza Virtual Media, também é necessário considerar os requisitos de conectividade Out-of-Band.

A documentação do OpenShift 4.22 estabelece os seguintes requisitos.

| Porta | Finalidade |
|---|---|
| TCP 6180 | Acesso relacionado ao provisionamento Out-of-Band |
| TCP 6183 | Acesso TLS necessário para Virtual Media |

Esses acessos devem ser considerados tanto no provisioner quanto nos control plane nodes, conforme a etapa do provisionamento.

> **Importante:** liberar o serviço HTTP na zona pública não garante automaticamente que todos os fluxos necessários ao Redfish Virtual Media estejam disponíveis. As políticas de firewall locais e da infraestrutura precisam contemplar os requisitos adicionais.

## 8.4. Inicializar os sockets modulares do Libvirt

No procedimento de instalação do OpenShift 4.22 com RHEL 9.8, a Red Hat utiliza os sockets modulares do Libvirt.

Execute em Bash:

```bash
for drv in qemu interface network nodedev nwfilter secret storage
do
  sudo systemctl start virt${drv}d{,-ro,-admin}.socket
done
```

Esse comando inicializa diferentes sockets relacionados aos componentes do Libvirt.

Entre eles:

```text
virtqemud.socket
virtinterfaced.socket
virtnetworkd.socket
virtnodedevd.socket
virtnwfilterd.socket
virtsecretd.socket
virtstoraged.socket
```

O comando também contempla as variantes administrativas e de acesso somente leitura.

### Por que isso é importante?

Ao analisar procedimentos de versões anteriores do RHEL, você poderá encontrar instruções relacionadas ao serviço monolítico `libvirtd`.

Na preparação documentada especificamente para o OpenShift 4.22, o procedimento utiliza os sockets modulares apresentados acima.

Essa diferença deve ser considerada durante o troubleshooting.

## 8.5. Criar o storage pool do Libvirt

O Libvirt precisa de um local para armazenar os recursos de disco das máquinas virtuais.

Crie o storage pool padrão.

```bash
sudo virsh pool-define-as \
  --name default \
  --type dir \
  --target /var/lib/libvirt/images
```

Inicialize o pool.

```bash
sudo virsh pool-start default
```

Configure sua inicialização automática.

```bash
sudo virsh pool-autostart default
```

Esse procedimento considera um provisioner recém-instalado, sem um storage pool `default` previamente configurado.

## 8.6. Arquitetura resultante

```mermaid
flowchart TB

    subgraph RHEL["Provisioner RHEL 9.8"]
        LIB[Libvirt]
        POOL[Storage Pool default]
        DIR["/var/lib/libvirt/images"]
        VM[Bootstrap VM]
        DISK[Disco virtual]

        LIB --> POOL
        POOL --> DIR
        LIB --> VM
        VM --> DISK
        DISK --> DIR
    end
```

O storage utilizado pela Bootstrap VM pertence ao servidor provisioner.

Ele é independente dos discos físicos que receberão o RHCOS e do storage que será utilizado futuramente pelo OpenShift Virtualization.

---

# 9. Etapa 6 — Configuração da rede do provisioner

Esta é uma das etapas que exigem maior atenção em instalações Bare Metal.

Um erro de configuração pode impedir:

- O acesso SSH ao provisioner.
- A comunicação da Bootstrap VM com os servidores.
- O acesso aos BMCs.
- A resolução DNS.
- O download das imagens.
- A inicialização do control plane.

## 9.1. Por que precisamos de uma Linux Bridge?

Inicialmente, após a instalação do RHEL, o provisioner poderá possuir uma configuração semelhante a esta:

```mermaid
flowchart TB

    HOST["RHEL<br/>192.168.10.7"]
    NIC[eno1]
    SW[Switch VLAN 10]

    HOST --> NIC
    NIC --> SW
```

Precisamos disponibilizar essa mesma rede física para a Bootstrap VM.

Para isso, o procedimento IPI utiliza uma Linux Bridge denominada `baremetal`.

A configuração resultante será:

```mermaid
flowchart TB

    subgraph PROV["Provisioner RHEL 9.8"]
        HOST["RHEL<br/>192.168.10.7"]
        VM["Bootstrap VM<br/>192.168.10.8"]
        BR[Linux Bridge baremetal]
        NIC[eno1]

        HOST --> BR
        VM --> BR
        BR --> NIC
    end

    SW[Switch VLAN 10]

    NIC --> SW
```

O endereço IP do provisioner será configurado na bridge.

A interface física `eno1` será utilizada como porta dessa bridge.

Essa organização é semelhante, conceitualmente, à conexão de uma VM e da administração do host com uma rede virtual associada a um uplink físico no VMware.

## 9.2. Por que não criaremos uma bridge de provisioning?

Estamos utilizando a seguinte configuração:

```yaml
platform:
  baremetal:
    provisioningNetwork: Disabled
```

O OpenShift permite realizar a instalação sem uma Provisioning Network dedicada quando é utilizado um mecanismo de boot por Virtual Media.

Consequentemente, neste cenário:

- Não utilizaremos PXE.
- Não configuraremos uma bridge dedicada chamada `provisioning`.
- Não dependeremos de uma rede privada de provisioning para inicializar os servidores.
- A conectividade necessária deverá existir pela infraestrutura da Baremetal Network e da rede Out-of-Band.

## 9.3. Criar a configuração NMState

Crie o arquivo:

```bash
vim ~/baremetal-bridge.yaml
```

Conteúdo adaptado ao laboratório:

```yaml
dns-resolver:
  config:
    server:
      - 192.168.10.2
      - 192.168.10.3

routes:
  config:
    - destination: 0.0.0.0/0
      next-hop-interface: baremetal
      next-hop-address: 192.168.10.1

interfaces:
  - name: eno1
    type: ethernet
    state: up
    mtu: 1500

    ipv4:
      enabled: false

    ipv6:
      enabled: false

  - name: baremetal
    type: linux-bridge
    state: up
    mtu: 1500

    ipv4:
      enabled: true
      dhcp: false

      address:
        - ip: 192.168.10.7
          prefix-length: 24

    ipv6:
      enabled: false

    bridge:
      options:
        stp:
          enabled: false

      port:
        - name: eno1
```

O exemplo considera que a VLAN 10 chega à interface física sem tagging.

## 9.4. Analisando os parâmetros

### Interface física

```yaml
- name: eno1
  type: ethernet
  state: up
```

A interface física permanecerá operacional e será conectada à bridge.

### Desabilitação do IP na interface física

```yaml
ipv4:
  enabled: false
```

A configuração de camada 3 será atribuída à bridge.

A interface física será utilizada como porta de camada 2.

### Criação da bridge

```yaml
- name: baremetal
  type: linux-bridge
  state: up
```

Define uma bridge Linux com o nome esperado pelo procedimento de instalação.

### Endereço IP estático

```yaml
ipv4:
  enabled: true
  dhcp: false

  address:
    - ip: 192.168.10.7
      prefix-length: 24
```

O provisioner utilizará o endereço `192.168.10.7/24`.

Esse endereço não pertence à Bootstrap VM.

### Rota padrão

```yaml
routes:
  config:
    - destination: 0.0.0.0/0
      next-hop-interface: baremetal
      next-hop-address: 192.168.10.1
```

A saída para outras redes ocorrerá através da bridge `baremetal`.

Isso inclui os acessos roteados à rede dos BMCs.

### Associação da interface física

```yaml
bridge:
  port:
    - name: eno1
```

Estabelece a associação entre a interface física e a bridge Linux.

### Spanning Tree Protocol

```yaml
stp:
  enabled: false
```

Segue a configuração apresentada no exemplo oficial da bridge de instalação.

## 9.5. Salvar a configuração atual

Como precaução operacional, registre o estado anterior da rede.

```bash
sudo nmstatectl show > ~/network-before-ipi.yaml
```

Isso facilita a comparação das configurações caso seja necessário investigar algum problema.

## 9.6. Aplicar a configuração

```bash
sudo nmstatectl apply ~/baremetal-bridge.yaml
```

> **Atenção:** essa operação modifica a conectividade de rede do próprio provisioner. Se estiver executando remotamente, mantenha acesso ao console Out-of-Band do servidor. O NMState possui mecanismo de rollback para situações de perda de conectividade SSH, conforme descrito na documentação.

## 9.7. Verificar o estado resultante

```bash
sudo nmstatectl show
```

O estado esperado, de forma resumida, será:

```yaml
interfaces:
  - name: eno1
    type: ethernet
    state: up

  - name: baremetal
    type: linux-bridge
    state: up

    ipv4:
      address:
        - ip: 192.168.10.7
          prefix-length: 24
```

Confira também:

- Associação de `eno1` à bridge.
- Endereço IP do provisioner.
- Gateway.
- Servidores DNS.
- MTU.
- Ausência de DHCP na configuração estática.

Salve o estado configurado.

```bash
sudo nmstatectl show > ~/backup-nmstate.yml
```

---

# 10. Etapa 7 — Validação de DNS e NTP

Antes de executar a instalação, precisamos confirmar os serviços externos dos quais o cluster dependerá.

## 10.1. Registros DNS

Considerando o cluster:

```yaml
baseDomain: example.com

metadata:
  name: mgmt-01
```

Teremos os seguintes registros planejados.

| Registro | Endereço |
|---|---|
| `api.mgmt-01.example.com` | `192.168.10.5` |
| `api-int.mgmt-01.example.com` | `192.168.10.5` |
| `*.apps.mgmt-01.example.com` | `192.168.10.6` |
| `master-0.mgmt-01.example.com` | `192.168.10.11` |
| `master-1.mgmt-01.example.com` | `192.168.10.12` |
| `master-2.mgmt-01.example.com` | `192.168.10.13` |
| `worker-0.mgmt-01.example.com` | `192.168.10.31` |
| `worker-1.mgmt-01.example.com` | `192.168.10.32` |
| `worker-2.mgmt-01.example.com` | `192.168.10.33` |

## 10.2. Registros PTR

No cenário de endereçamento estático configurado via NMState, a documentação estabelece a necessidade de registros PTR válidos para os servidores.

Exemplo:

```text
192.168.10.11 → master-0.mgmt-01.example.com
192.168.10.12 → master-1.mgmt-01.example.com
192.168.10.13 → master-2.mgmt-01.example.com

192.168.10.31 → worker-0.mgmt-01.example.com
192.168.10.32 → worker-1.mgmt-01.example.com
192.168.10.33 → worker-2.mgmt-01.example.com
```

Esse ponto merece atenção especial porque não teremos um servidor DHCP fornecendo informações de hostname aos servidores.

## 10.3. Verificar sincronização de horário

Execute no provisioner:

```bash
chronyc sources
```

Exemplo ilustrativo de resultado:

```text
MS Name/IP address       Stratum Poll Reach LastRx
==================================================
^* 192.168.10.4                2    6   377     25
```

O objetivo é confirmar que o servidor possui uma fonte de horário disponível e sincronizada.

A documentação estabelece que todos os nós precisam ter acesso a uma fonte NTP para conclusão da instalação.

No `install-config.yaml`, podemos utilizar a configuração planejada anteriormente:

```yaml
platform:
  baremetal:
    additionalNTPServers:
      - 192.168.10.4
```

Não basta garantir que somente o provisioner esteja sincronizado.

O servidor NTP também precisa estar acessível pelos servidores que receberão o RHCOS.

---

# 11. Etapa 8 — Preparação dos BMCs e Redfish Virtual Media

Antes de executar o instalador, precisamos verificar a infraestrutura de gerenciamento dos servidores físicos.

## 11.1. Fluxos de comunicação

É importante compreender que existem dois sentidos de comunicação envolvidos na utilização de Virtual Media.

```mermaid
sequenceDiagram
    participant I as Ironic
    participant B as Dell iDRAC
    participant V as Serviço de Virtual Media
    participant H as Servidor físico

    I->>B: Autenticação Redfish
    I->>B: Solicitar montagem da mídia
    B->>V: Recuperar imagem de boot
    V-->>B: Fornecer conteúdo da imagem
    I->>B: Solicitar inicialização
    B->>H: Inicializar pela mídia virtual
    H->>I: Informações de provisionamento
```

O diagrama representa os fluxos funcionais principais e simplifica as operações internas do Ironic.

Um erro comum de planejamento é considerar apenas o acesso da infraestrutura de instalação aos BMCs.

Também precisamos garantir que os BMCs consigam alcançar os serviços necessários para recuperar a mídia virtual.

## 11.2. Matriz de conectividade

| Origem | Destino | Finalidade |
|---|---|---|
| Provisioner | iDRACs | Gerenciamento Out-of-Band |
| Bootstrap VM | iDRACs | Operações de provisionamento |
| iDRACs | Infraestrutura de provisionamento | Recuperação da mídia virtual |
| iDRACs | Control plane nodes | Operações de provisionamento após o pivot |
| Bootstrap VM | DNS | Resolução de nomes |
| Bootstrap VM | Registries | Obtenção de imagens |
| Servidores físicos | NTP | Sincronização de horário |
| Servidores físicos | Infraestrutura de instalação | Provisionamento do RHCOS |

Considere especialmente as portas TCP `6180` e `6183` nos fluxos Out-of-Band documentados.

## 11.3. Configuração específica para Dell iDRAC

A configuração para Dell deve utilizar:

```yaml
bmc:
  address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
  username: "<USUARIO_IDRAC>"
  password: "<SENHA_IDRAC>"
  disableCertificateVerification: false
```

### Por que utilizar `idrac-virtualmedia://`?

A documentação da Red Hat informa explicitamente que, em servidores Dell, deve ser utilizado o protocolo:

```text
idrac-virtualmedia://
```

A utilização de:

```text
redfish-virtualmedia://
```

não funciona nesse cenário Dell, conforme a documentação específica do fabricante apresentada para o OpenShift 4.22.

O driver `idrac-virtualmedia` utiliza o padrão Redfish com as extensões OEM da Dell.

## 11.4. Certificados dos BMCs

Para um ambiente de produção, manteremos a validação dos certificados habilitada.

```yaml
platform:
  baremetal:
    bmcCACert: |
      -----BEGIN CERTIFICATE-----
      CONTEUDO_DO_CERTIFICADO_DA_CA
      -----END CERTIFICATE-----
```

Em cada BMC:

```yaml
disableCertificateVerification: false
```

A documentação permite, a partir do OpenShift 4.17, configurar a autoridade certificadora através de `bmcCACert` para esse cenário.

## 11.5. Checklist dos servidores físicos

Antes de prosseguir, valide individualmente:

- [ ] BMC acessível.
- [ ] Credenciais administrativas válidas.
- [ ] Redfish disponível.
- [ ] Virtual Media disponível.
- [ ] Configuração de Virtual Media compatível com o fabricante.
- [ ] Certificados confiáveis.
- [ ] Identificador Redfish correto.
- [ ] Boot UEFI configurado conforme planejamento.
- [ ] MAC address da interface de boot confirmado.
- [ ] Interfaces físicas identificadas.
- [ ] Discos de instalação identificados.
- [ ] Conectividade com os serviços de mídia virtual.
- [ ] VLANs configuradas nas portas dos switches.

---

# 12. Etapa 9 — Obtenção do Pull Secret

O Pull Secret permite o acesso autenticado às imagens necessárias para a instalação.

O procedimento oficial orienta obter o Pull Secret por meio da área de instalação de OpenShift Bare Metal da Red Hat.

Crie o arquivo:

```bash
vim ~/pull-secret.txt
```

Insira o conteúdo obtido.

Sua estrutura será semelhante a:

```json
{
  "auths": {
    "cloud.openshift.com": {
      "auth": "..."
    },
    "quay.io": {
      "auth": "..."
    },
    "registry.redhat.io": {
      "auth": "..."
    }
  }
}
```

Esse exemplo representa somente a estrutura do arquivo.

Utilize o conteúdo completo fornecido pela Red Hat.

Como medida de proteção local:

```bash
chmod 600 ~/pull-secret.txt
```

## 12.1. Onde esse Pull Secret será utilizado?

Existem dois pontos importantes neste procedimento.

### Extração do instalador

```bash
oc adm release extract \
  --registry-config="${pullsecret_file}"
```

### Configuração do cluster

```yaml
pullSecret: '<CONTEUDO_COMPLETO_DO_PULL_SECRET>'
```

É importante distinguir o arquivo utilizado pelo administrador durante a preparação do provisioner da configuração incorporada ao processo de instalação do cluster.

---

# 13. Etapa 10 — Obtenção do instalador OpenShift 4.22

No procedimento IPI Bare Metal, a documentação orienta extrair o binário:

```text
openshift-baremetal-install
```

a partir da release do OpenShift.

## 13.1. Definir a versão

Como usuário `kni`:

```bash
cd ~
```

Defina:

```bash
export VERSION=stable-4.22
```

Configure a arquitetura:

```bash
export RELEASE_ARCH=x86_64
```

## 13.2. Identificar a imagem da release

```bash
export RELEASE_IMAGE=$(
  curl -s \
    https://mirror.openshift.com/pub/openshift-v4/$RELEASE_ARCH/clients/ocp/$VERSION/release.txt \
  | grep 'Pull From: quay.io' \
  | awk -F ' ' '{print $3}'
)
```

Confira o valor:

```bash
echo "${RELEASE_IMAGE}"
```

O resultado esperado terá uma estrutura semelhante a:

```text
quay.io/openshift-release-dev/ocp-release@sha256:<DIGEST>
```

### O que esse comando está fazendo?

1. Consulta o arquivo de informações da release selecionada.
2. Identifica a imagem correspondente.
3. Extrai a referência da imagem.
4. Armazena o resultado na variável `RELEASE_IMAGE`.

### Consideração importante para produção

O identificador:

```text
stable-4.22
```

representa uma referência à versão estável disponibilizada naquela linha.

Para um ambiente com controle de mudanças, registre a versão exata e o digest efetivamente selecionados durante a preparação.

Isso é particularmente importante quando diferentes ambientes precisam ser reproduzidos em momentos distintos.

## 13.3. Definir variáveis de extração

```bash
export cmd=openshift-baremetal-install
```

```bash
export pullsecret_file=~/pull-secret.txt
```

```bash
export extract_dir=$(pwd)
```

| Variável | Conteúdo |
|---|---|
| `cmd` | Nome do binário a extrair |
| `pullsecret_file` | Caminho do Pull Secret |
| `extract_dir` | Diretório de destino |
| `RELEASE_IMAGE` | Imagem da release |
| `VERSION` | Linha de versão selecionada |
| `RELEASE_ARCH` | Arquitetura dos binários |

## 13.4. Obter o OpenShift CLI

```bash
curl -s \
  https://mirror.openshift.com/pub/openshift-v4/clients/ocp/$VERSION/openshift-client-linux.tar.gz \
  | tar zxvf - oc
```

Instale o binário:

```bash
sudo cp oc /usr/local/bin
```

## 13.5. Extrair o instalador Bare Metal

```bash
oc adm release extract \
  --registry-config "${pullsecret_file}" \
  --command=$cmd \
  --to "${extract_dir}" \
  ${RELEASE_IMAGE}
```

Copie o binário:

```bash
sudo cp openshift-baremetal-install /usr/local/bin
```

Ao final, teremos:

```text
/usr/local/bin/
├── oc
└── openshift-baremetal-install
```

## 13.6. Entendendo a relação entre release e instalador

```mermaid
flowchart LR

    RELEASE[Release OpenShift 4.22]
    IMAGE[Release Image]
    OC[oc adm release extract]
    INSTALL[openshift-baremetal-install]

    RELEASE --> IMAGE
    IMAGE --> OC
    OC --> INSTALL
```

Ao extrair o instalador da release selecionada, seguimos a abordagem documentada para obter o binário correspondente ao processo de instalação.

---

# 14. Etapa 11 — Preparação do diretório da instalação

Crie o diretório de trabalho:

```bash
mkdir -p ~/clusterconfigs
```

Adotaremos a seguinte organização operacional:

```text
/home/kni/
├── .ssh/
│   ├── id_rsa
│   └── id_rsa.pub
├── pull-secret.txt
├── oc
├── openshift-baremetal-install
├── baremetal-bridge.yaml
├── backup-nmstate.yml
├── network-before-ipi.yaml
├── clusterconfigs/
│   └── install-config.yaml
└── backups/
    └── install-config.yaml
```

Crie o diretório de backup:

```bash
mkdir -p ~/backups
```

Restrinja o acesso:

```bash
chmod 700 ~/clusterconfigs
chmod 700 ~/backups
```

O arquivo `install-config.yaml` contém informações sensíveis, incluindo:

- Credenciais dos BMCs.
- Pull Secret.
- Endereçamento da infraestrutura.
- Identificadores dos equipamentos.
- Configuração de rede.
- Informações dos discos físicos.

Não armazene esses arquivos diretamente em um repositório Git sem o tratamento adequado dos segredos.

---

# 15. Etapa 12 — Revisão do install-config.yaml

Na aula anterior, estudamos a elaboração detalhada do arquivo.

Nesta etapa, vamos revisar os blocos que possuem influência direta na execução da instalação.

## 15.1. Configuração geral

```yaml
apiVersion: v1

baseDomain: example.com

metadata:
  name: mgmt-01

compute:
  - name: worker
    replicas: 3

controlPlane:
  name: master
  replicas: 3

networking:
  networkType: OVNKubernetes

  machineNetwork:
    - cidr: 192.168.10.0/24

  clusterNetwork:
    - cidr: 10.128.0.0/14
      hostPrefix: 23

  serviceNetwork:
    - 172.30.0.0/16
```

Os valores representam a topologia definida no laboratório.

## 15.2. Configuração da plataforma Bare Metal

```yaml
platform:
  baremetal:

    apiVIPs:
      - 192.168.10.5

    ingressVIPs:
      - 192.168.10.6

    provisioningNetwork: Disabled

    bootstrapExternalStaticIP: "<IP_E_PREFIXO_DO_BOOTSTRAP>"

    bootstrapExternalStaticGateway: 192.168.10.1

    bootstrapExternalStaticDNS: 192.168.10.2

    additionalNTPServers:
      - 192.168.10.4

    bmcCACert: |
      -----BEGIN CERTIFICATE-----
      CONTEUDO_DO_CERTIFICADO
      -----END CERTIFICATE-----
```

> **Limitação documental:** as páginas consultadas confirmam a obrigatoriedade dos três parâmetros `bootstrapExternalStatic*` quando não existe DHCP. Entretanto, o conteúdo recuperado não apresenta um exemplo preenchido que permita confirmar inequivocamente o formato do prefixo em `bootstrapExternalStaticIP`. O endereço planejado é `192.168.10.8`, na rede `/24`. O marcador acima deve ser resolvido antes da execução real. Não considere esse fragmento um arquivo pronto para implantação.

## 15.3. Por que a Bootstrap VM precisa de configuração própria?

Observe que existem três configurações independentes de rede.

| Componente | Origem da configuração |
|---|---|
| Provisioner | NMState aplicado no RHEL |
| Bootstrap VM | `bootstrapExternalStatic*` |
| Servidores físicos | `hosts[].networkConfig` |

Essa separação é essencial.

Configurar um IP estático no provisioner não configura automaticamente o endereço da Bootstrap VM.

Da mesma forma, configurar os IPs dos servidores físicos não fornece conectividade à Bootstrap VM.

```mermaid
flowchart TB

    subgraph PROV["Provisioner"]
        NM1[baremetal-bridge.yaml]
        IP1[192.168.10.7]

        NM1 --> IP1
    end

    subgraph BOOT["Bootstrap VM"]
        NM2[bootstrapExternalStaticIP]
        IP2[192.168.10.8]

        NM2 --> IP2
    end

    subgraph MASTER["Servidor físico"]
        NM3[hosts.networkConfig]
        IP3[192.168.10.11]

        NM3 --> IP3
    end

    IP1 --> NET[Baremetal Network]
    IP2 --> NET
    IP3 --> NET
```

### Atenção ao DNS da Bootstrap VM

A documentação informa que, quando `bootstrapExternalStaticDNS` não é definido, o instalador pode utilizar o valor de `bootstrapExternalStaticGateway`.

No nosso ambiente:

```text
Gateway = 192.168.10.1
DNS     = 192.168.10.2
```

Como são endereços diferentes, a omissão do DNS pode ocasionar problemas de resolução de nomes.

---

# 16. Etapa 13 — Configuração dos bonds dos servidores físicos

Os bonds dos servidores físicos serão configurados individualmente por meio do `networkConfig`.

A documentação do OpenShift 4.22 informa que o OpenShift Virtualization suporta os seguintes modos de bonding:

| Modo | Nome |
|---|---|
| 1 | `active-backup` |
| 2 | `balance-xor` |
| 4 | `802.3ad` |

Neste laboratório, utilizaremos `active-backup`.

## 16.1. Arquitetura das interfaces físicas

```mermaid
flowchart TB

    subgraph HOST["master-0"]
        IP[192.168.10.11/24]
        BOND[bond0<br/>active-backup]
        NIC1[eno1<br/>Primary]
        NIC2[eno2<br/>Backup]

        IP --> BOND
        BOND --> NIC1
        BOND --> NIC2
    end

    NIC1 --> SW1[Switch A]
    NIC2 --> SW2[Switch B]

    SW1 --> VLAN[VLAN 10]
    SW2 --> VLAN
```

As duas portas físicas devem possuir conectividade compatível com a rede planejada para o servidor.

## 16.2. Exemplo de configuração do master-0

O trecho abaixo representa uma entrada dentro de `platform.baremetal.hosts`.

```yaml
hosts:
  - name: master-0
    role: master

    bmc:
      address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
      username: "<USUARIO_IDRAC>"
      password: "<SENHA_IDRAC>"
      disableCertificateVerification: false

    bootMACAddress: "00:11:22:33:44:01"

    bootMode: UEFI

    rootDeviceHints:
      wwnWithExtension: "<WWN_DO_DISCO_MASTER_0>"

    networkConfig:

      interfaces:
        - name: eno1
          type: ethernet
          state: up
          mtu: 1500

          ipv4:
            enabled: false

          ipv6:
            enabled: false

        - name: eno2
          type: ethernet
          state: up
          mtu: 1500

          ipv4:
            enabled: false

          ipv6:
            enabled: false

        - name: bond0
          type: bond
          state: up
          mtu: 1500

          link-aggregation:
            mode: active-backup

            options:
              primary: eno1
              miimon: "150"

            port:
              - eno1
              - eno2

          ipv4:
            enabled: true
            dhcp: false

            address:
              - ip: 192.168.10.11
                prefix-length: 24

          ipv6:
            enabled: false

      dns-resolver:
        config:
          server:
            - 192.168.10.2
            - 192.168.10.3

      routes:
        config:
          - destination: 0.0.0.0/0
            next-hop-address: 192.168.10.1
            next-hop-interface: bond0
```

Os endereços MAC e WWNs são ilustrativos e precisam ser substituídos pelos identificadores reais dos servidores.

## 16.3. O que precisa mudar em cada servidor?

| Host | Role | IP bond0 | IP iDRAC |
|---|---|---|---|
| master-0 | master | `.11` | `.11` |
| master-1 | master | `.12` | `.12` |
| master-2 | master | `.13` | `.13` |
| worker-0 | worker | `.31` | `.31` |
| worker-1 | worker | `.32` | `.32` |
| worker-2 | worker | `.33` | `.33` |

Além desses parâmetros, cada servidor deve possuir os valores correspondentes de:

- `bootMACAddress`.
- `rootDeviceHints`.
- Credenciais do BMC.
- Identificadores das interfaces.
- Endereço Redfish.

Não presuma que todos os servidores possuem exatamente os mesmos nomes de interfaces apenas porque pertencem ao mesmo modelo de hardware.

---

# 17. Etapa 14 — Validação das configurações NMState

Essa etapa merece destaque especial.

> **A documentação do OpenShift 4.22 alerta que o instalador não verifica a sintaxe NMState contida em `networkConfig`.**

Isso significa que um arquivo `install-config.yaml` pode avançar no processo de instalação e, posteriormente, apresentar falhas quando a configuração de rede for aplicada aos servidores.

## 17.1. Separar as configurações de rede para validação

Adote uma estrutura auxiliar:

```text
/home/kni/nmstate/
├── master-0.yaml
├── master-1.yaml
├── master-2.yaml
├── worker-0.yaml
├── worker-1.yaml
└── worker-2.yaml
```

Cada arquivo deverá conter somente o conteúdo interno do respectivo `networkConfig`.

Exemplo:

```yaml
interfaces:
  - name: eno1
    type: ethernet
    state: up

  - name: eno2
    type: ethernet
    state: up

  - name: bond0
    type: bond
    state: up

    link-aggregation:
      mode: active-backup
      options:
        primary: eno1
        miimon: "150"

      port:
        - eno1
        - eno2

    ipv4:
      enabled: true
      dhcp: false

      address:
        - ip: 192.168.10.11
          prefix-length: 24
```

Para a validação real, utilize a configuração completa, incluindo DNS, rotas e demais parâmetros.

## 17.2. Utilizar `nmstatectl gc`

O procedimento oficial recomenda considerar a utilização do comando `nmstatectl gc` antes de incluir a configuração no `install-config.yaml`.

Exemplo:

```bash
nmstatectl gc ~/nmstate/master-0.yaml
```

Repita para os demais arquivos.

```bash
nmstatectl gc ~/nmstate/master-1.yaml
```

```bash
nmstatectl gc ~/nmstate/master-2.yaml
```

```bash
nmstatectl gc ~/nmstate/worker-0.yaml
```

A finalidade é verificar se o NMState consegue processar a configuração e gerar os arquivos correspondentes.

## 17.3. Diferença entre `gc` e `apply`

| Comando | Finalidade |
|---|---|
| `nmstatectl show` | Consultar o estado da rede |
| `nmstatectl gc` | Gerar configurações a partir do estado declarado |
| `nmstatectl apply` | Aplicar a configuração ao sistema |

> **Atenção:** não execute `nmstatectl apply` no provisioner utilizando o arquivo de rede de um dos masters ou workers. Isso aplicaria a configuração destinada ao servidor físico à máquina administrativa.

## 17.4. O que essa validação não garante?

Mesmo que a configuração seja processada com sucesso, ainda precisamos confirmar:

- A existência das interfaces no hardware real.
- A correspondência entre MAC e interface.
- A configuração dos switches.
- A disponibilidade dos endereços IP.
- A conectividade do gateway.
- A resolução DNS.
- A disponibilidade da VLAN.
- A correspondência da MTU ao longo do caminho.

A validação sintática é apenas uma das etapas de validação da infraestrutura.

---

# 18. Etapa 15 — Backup do install-config.yaml

Quando o arquivo estiver completo, preserve uma cópia antes de iniciar a instalação.

```bash
cp ~/clusterconfigs/install-config.yaml \
   ~/backups/install-config.yaml
```

Restrinja as permissões.

```bash
chmod 600 ~/clusterconfigs/install-config.yaml
```

```bash
chmod 600 ~/backups/install-config.yaml
```

Uma prática operacional útil é manter a configuração original separada do diretório em que o instalador gerará seus artefatos.

Essa cópia será importante para:

- Auditoria da instalação.
- Revisão da configuração.
- Comparação entre ambientes.
- Investigação de falhas.
- Planejamento de novas instalações.

A cópia precisa receber proteção equivalente à do arquivo original.

---

# 19. Etapa 16 — Checklist final antes da instalação

Antes de executar o instalador, utilize uma lista de verificação formal.

## 19.1. Provisioner

- [ ] RHEL 9.8 instalado.
- [ ] Sistema registrado.
- [ ] Repositórios habilitados.
- [ ] Usuário administrativo configurado.
- [ ] Chave SSH gerada.
- [ ] Pacotes instalados.
- [ ] Libvirt configurado.
- [ ] Sockets modulares inicializados.
- [ ] Storage pool disponível.
- [ ] Bridge `baremetal` configurada.
- [ ] IP estático configurado.
- [ ] Gateway e DNS disponíveis.
- [ ] NTP sincronizado.
- [ ] Pull Secret disponível.
- [ ] Binário `oc` disponível.
- [ ] Binário `openshift-baremetal-install` disponível.

## 19.2. Infraestrutura

- [ ] DNS da API configurado.
- [ ] DNS interno da API configurado.
- [ ] Wildcard DNS de aplicações configurado.
- [ ] Registros PTR dos servidores configurados.
- [ ] VIPs reservados.
- [ ] IP da Bootstrap VM reservado.
- [ ] IPs dos servidores reservados.
- [ ] Portas dos switches configuradas.
- [ ] VLANs disponíveis.
- [ ] MTU validada.
- [ ] Comunicação Out-of-Band disponível.
- [ ] Comunicação de Virtual Media disponível.
- [ ] Acesso aos registries disponível.

## 19.3. Servidores físicos

- [ ] Redfish disponível.
- [ ] Virtual Media disponível.
- [ ] Certificados dos BMCs validados.
- [ ] Identificadores Redfish confirmados.
- [ ] MAC addresses conferidos.
- [ ] Interfaces de rede conferidas.
- [ ] Bonds planejados.
- [ ] Discos de instalação identificados.
- [ ] Dados existentes protegidos ou removidos conforme planejamento.
- [ ] Boot mode compatível.

## 19.4. Arquivo de instalação

- [ ] Nome do cluster correto.
- [ ] Domínio correto.
- [ ] Número de replicas correto.
- [ ] Machine Network correta.
- [ ] Cluster Network correta.
- [ ] Service Network correta.
- [ ] VIPs corretos.
- [ ] `provisioningNetwork: Disabled`.
- [ ] Configuração estática da Bootstrap VM validada.
- [ ] Configuração NMState validada para todos os hosts.
- [ ] Credenciais corretas.
- [ ] Pull Secret completo.
- [ ] Chave SSH pública correta.
- [ ] Backup realizado.

> **Alerta crítico:** o processo de provisionamento Bare Metal inclui uma etapa de limpeza de discos. Considere os servidores selecionados como sujeitos à perda de dados durante a instalação. Confirme o inventário físico e preserve previamente qualquer dado necessário.

---

# 20. Etapa 17 — Executando a instalação

Com todos os parâmetros reais preenchidos e as pendências de validação resolvidas, podemos iniciar a instalação.

O comando documentado para o OpenShift 4.22 é:

```bash
./openshift-baremetal-install \
  --dir ~/clusterconfigs \
  --log-level debug \
  create cluster
```

Execute a partir do diretório em que o binário foi extraído.

Como anteriormente copiamos o binário para `/usr/local/bin`, também podemos utilizar o caminho correspondente:

```bash
/usr/local/bin/openshift-baremetal-install \
  --dir ~/clusterconfigs \
  --log-level debug \
  create cluster
```

Execute apenas uma das formas.

## 20.1. Entendendo os parâmetros

| Parâmetro | Função |
|---|---|
| `openshift-baremetal-install` | Instalador Bare Metal |
| `--dir` | Diretório de trabalho da instalação |
| `~/clusterconfigs` | Local do arquivo de configuração e dos artefatos |
| `--log-level debug` | Nível detalhado de mensagens |
| `create cluster` | Inicia a criação do cluster |

## 20.2. Por que utilizar o nível debug?

Para uma primeira implantação Bare Metal, ele permite acompanhar mais detalhadamente as etapas do instalador.

Em especial, queremos identificar em qual ponto uma eventual falha aconteceu:

- Preparação dos recursos.
- Inicialização do bootstrap.
- Comunicação com os BMCs.
- Provisionamento dos servidores.
- Inicialização do control plane.
- Conclusão da instalação.

Os registros gerados durante o processo devem ser tratados como informações sensíveis de infraestrutura.

---

# 21. O que acontece internamente após `create cluster`?

Esta é a parte mais importante da aula do ponto de vista arquitetural.

O comando inicia uma sequência de operações que envolve múltiplas camadas de infraestrutura.

## 21.1. Fase A — Processamento da configuração

O instalador utiliza os dados do `install-config.yaml` para preparar os recursos necessários à instalação.

Entre as informações relevantes estão:

- Identidade do cluster.
- Hosts físicos.
- Credenciais dos BMCs.
- Configurações de rede.
- Parâmetros de bootstrap.
- Configurações de armazenamento.
- Parâmetros de autenticação.
- Configuração dos VIPs.

A documentação descreve a geração dos manifests e a verificação dos pré-requisitos como parte do fluxo de instalação.

Atenção à ressalva anterior sobre a validação específica de NMState.

## 21.2. Fase B — Inicialização da Bootstrap VM

O instalador utiliza o ambiente Libvirt preparado anteriormente.

```mermaid
sequenceDiagram
    participant U as Administrador
    participant I as Instalador
    participant L as Libvirt
    participant B as Bootstrap VM

    U->>I: create cluster
    I->>I: Processar configuração
    I->>L: Preparar Bootstrap VM
    L->>B: Inicializar máquina virtual
    B->>B: Configurar rede
    B->>B: Inicializar serviços de instalação
```

A Bootstrap VM deverá obter conectividade por meio da bridge `baremetal`.

No laboratório, utilizaremos o endereço:

```text
192.168.10.8
```

Ela precisará alcançar a infraestrutura necessária para iniciar o provisionamento.

## 21.3. Fase C — Inicialização dos componentes Bare Metal

A documentação descreve que os componentes da plataforma Bare Metal são iniciados como serviços systemd na Bootstrap VM, envolvendo containers relacionados ao Ironic.

Entre os componentes relevantes estão:

| Componente | Responsabilidade |
|---|---|
| Ironic | Gerenciamento do provisionamento físico |
| Ironic Inspector | Inspeção do hardware |
| Ironic Python Agent — IPA | Execução de operações no servidor físico |
| Ironic dnsmasq | Serviços de rede utilizados nos cenários de provisioning aplicáveis |

Como estamos utilizando Virtual Media e IPs estáticos, não planejamos uma dependência de PXE ou DHCP fornecido pela Provisioning Network.

## 21.4. Fase D — Registro e inicialização dos servidores físicos

O Ironic utiliza as informações fornecidas no arquivo de instalação para interagir com os equipamentos.

```mermaid
sequenceDiagram

    participant I as Ironic
    participant B as iDRAC
    participant H as Hardware físico
    participant A as IPA

    I->>B: Acessar API Redfish
    I->>B: Solicitar montagem da mídia
    B->>H: Disponibilizar mídia virtual
    I->>B: Solicitar inicialização
    B->>H: Ligar servidor
    H->>A: Inicializar ambiente de provisionamento
    A->>I: Enviar informações do hardware
    I->>A: Solicitar operações de provisionamento
```

Esse é um dos momentos em que a diferença em relação ao VMware se torna evidente.

No VMware, a infraestrutura virtual já fornece dispositivos virtuais para a máquina.

No Bare Metal, o processo precisa efetivamente trabalhar com o hardware instalado no servidor.

## 21.5. Fase E — Inspeção e limpeza dos equipamentos

A documentação apresenta uma sequência que inclui:

1. Recebimento das informações de hardware.
2. Entrada no estado de limpeza.
3. Preparação dos discos.
4. Transição para o estado disponível.
5. Início do deployment.

Uma representação simplificada dos estados internos do provisionamento é:

```mermaid
stateDiagram-v2
    [*] --> Inspection
    Inspection --> Cleaning
    Cleaning --> Available
    Available --> Deploying
    Deploying --> Active
    Active --> [*]
```

Esses estados representam o fluxo de provisionamento descrito para o Ironic. Os estados apresentados em recursos Kubernetes como `BareMetalHost` podem possuir nomenclaturas e transições próprias.

### Cleaning

É a etapa que deve receber maior atenção quanto à proteção de dados.

O processo documentado descreve a limpeza dos discos durante a preparação dos servidores.

Por isso, a existência de um `rootDeviceHints` não deve ser interpretada como garantia de preservação dos demais discos durante todas as etapas de provisionamento.

## 21.6. Fase F — Instalação do RHCOS

A documentação informa que o IPA executa o `coreos-installer` para instalar o RHCOS no disco definido por `rootDeviceHints`.

```mermaid
flowchart TD

    IPA[Ironic Python Agent]
    HINT[rootDeviceHints]
    DISK[Disco físico selecionado]
    COREOS[coreos-installer]
    RHCOS[RHCOS instalado]
    BOOT[Boot pelo disco local]

    HINT --> DISK
    IPA --> COREOS
    COREOS --> DISK
    DISK --> RHCOS
    RHCOS --> BOOT
```

No nosso exemplo:

```yaml
rootDeviceHints:
  wwnWithExtension: "<WWN_DO_DISCO_MASTER_0>"
```

Esse parâmetro orienta a seleção do disco de destino da instalação do sistema operacional.

### Por que isso é especialmente importante para OpenShift Virtualization?

Futuramente, os servidores poderão possuir discos com finalidades diferentes.

Exemplo de organização física planejada:

```text
Servidor físico
│
├── Disco de sistema operacional
│   └── RHCOS
│
├── Disco de dados 1
│   └── Storage planejado
│
├── Disco de dados 2
│   └── Storage planejado
│
└── Disco de dados 3
    └── Storage planejado
```

A instalação precisa utilizar o disco destinado ao sistema operacional.

A preparação e utilização dos demais discos deverá ser planejada de acordo com a solução de armazenamento escolhida.

## 21.7. Fase G — Inicialização do control plane

Após o provisionamento dos servidores de control plane, os componentes do OpenShift começam a assumir suas funções.

A infraestrutura evolui de:

```mermaid
flowchart TB

    B[Bootstrap VM]

    B --> M0[master-0]
    B --> M1[master-1]
    B --> M2[master-2]
```

Para:

```mermaid
flowchart TB

    subgraph CP["Control Plane OpenShift"]
        M0[master-0]
        M1[master-1]
        M2[master-2]
    end

    API[API VIP]
    BMO[Bare Metal Operator]

    API --> M0
    API --> M1
    API --> M2

    CP --> BMO
```

Como você já conhece a arquitetura tradicional do OpenShift, o diferencial aqui é acompanhar a transferência das responsabilidades de gerenciamento do hardware físico.

---

# 22. Fase H — Pivot e transferência do gerenciamento

O pivot é um dos principais marcos da instalação IPI Bare Metal.

## 22.1. Antes do pivot

```mermaid
flowchart TB

    subgraph PROV["Provisioner"]
        BOOT[Bootstrap VM]
        IRONIC[Ironic]

        BOOT --> IRONIC
    end

    IRONIC --> BMC1[iDRAC master-0]
    IRONIC --> BMC2[iDRAC master-1]
    IRONIC --> BMC3[iDRAC master-2]
    IRONIC --> BMC4[iDRAC workers]
```

O gerenciamento do provisionamento depende da infraestrutura temporária de bootstrap.

## 22.2. Depois do pivot

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]
        BMO[Bare Metal Operator]
        IRONIC[Ironic]
        HOSTS[BareMetalHost]

        BMO --> HOSTS
        BMO --> IRONIC
    end

    IRONIC --> BMC1[iDRAC master-0]
    IRONIC --> BMC2[iDRAC master-1]
    IRONIC --> BMC3[iDRAC master-2]
    IRONIC --> BMC4[iDRAC workers]
```

Após a configuração dos servidores de control plane, o instalador transfere o gerenciamento para o cluster e remove a Bootstrap VM.

O Bare Metal Operator continua as atividades de provisionamento dos demais servidores aplicáveis.

## 22.3. Implicação para a arquitetura de rede

Essa transferência explica por que o acesso aos BMCs não pode ser planejado exclusivamente a partir do provisioner.

Se somente o provisioner possuir conectividade com a rede Out-of-Band, poderemos ter uma situação em que as etapas iniciais funcionam, mas as operações posteriores de gerenciamento de hardware encontram problemas.

Essa dependência também será relevante durante:

- Adição de novos servidores físicos.
- Substituição de hardware.
- Expansão da capacidade do cluster.
- Reprovisionamento.
- Recuperação de equipamentos.

Para nossa arquitetura futura, isso terá impacto direto na capacidade física disponível para o OpenShift Virtualization.

---

# 23. Acompanhando a instalação em tempo real

É recomendável acompanhar a instalação utilizando sessões administrativas separadas.

| Sessão | Finalidade |
|---|---|
| Terminal 1 | Execução do instalador |
| Terminal 2 | Acompanhamento do Libvirt |
| Terminal 3 | Troubleshooting da Bootstrap VM |
| Console iDRAC | Acompanhamento do boot físico |
| Terminal adicional | Validação do cluster quando a API estiver disponível |

## 23.1. Verificar a Bootstrap VM

A documentação recomenda verificar seu funcionamento aproximadamente 10 a 15 minutos após iniciar o processo.

Execute:

```bash
sudo virsh list
```

Exemplo ilustrativo:

```text
 Id   Name                           State
------------------------------------------------
 12   mgmt-01-xf6fq-bootstrap        running
```

O nome possui a estrutura:

```text
<nome-cluster>-<identificador>-bootstrap
```

O identificador é gerado durante o processo.

### O que significa encontrar a VM em execução?

Significa que a infraestrutura local de virtualização conseguiu inicializar a máquina.

Isso ainda não comprova:

- A conectividade da VM.
- A resolução DNS.
- O funcionamento do Ironic.
- A autenticação nos BMCs.
- A conclusão do provisionamento.

São verificações independentes.

## 23.2. Acessar o console da Bootstrap VM

Utilize o nome real retornado pelo comando anterior.

```bash
sudo virsh console mgmt-01-xf6fq-bootstrap
```

O console poderá apresentar informações semelhantes a:

```text
Red Hat Enterprise Linux CoreOS

SSH host key:
...

ens3: 192.168.10.8
```

O nome da interface interna da VM poderá variar.

O objetivo é confirmar se o endereço esperado está presente.

## 23.3. Acessar a Bootstrap VM por SSH

No cenário do laboratório:

```bash
ssh core@192.168.10.8
```

Caso seja necessário especificar a chave:

```bash
ssh -i ~/.ssh/id_rsa core@192.168.10.8
```

A documentação apresenta exemplos utilizando o endereço `172.22.0.2` para a rede de provisioning.

Como não estamos utilizando essa rede, devemos utilizar o endereço acessível pela Baremetal Network.

No nosso laboratório, esse endereço é `192.168.10.8`.

## 23.4. Consultar os logs do Ironic

Dentro da Bootstrap VM:

```bash
sudo podman logs -f ironic
```

Acompanhe também os registros do componente de inspeção.

```bash
sudo podman logs -f ironic-inspector
```

Esses comandos fazem parte do procedimento de troubleshooting documentado para os componentes de provisionamento.

São especialmente úteis quando:

- O servidor físico não inicia.
- O BMC rejeita a autenticação.
- A mídia virtual não é montada.
- Há falhas na inspeção.
- O hardware não avança no provisionamento.

---

# 24. Como interpretar o progresso da instalação

Para desenvolver autonomia operacional, é importante relacionar as evidências observadas às etapas internas.

| Evidência | Interpretação |
|---|---|
| Instalador iniciou | Processamento inicial em andamento |
| Bootstrap VM aparece no Libvirt | Infraestrutura virtual inicializada |
| Bootstrap possui IP | Configuração de rede inicial aplicada |
| SSH na Bootstrap funciona | Há conectividade administrativa e autenticação |
| Ironic inicia operações | Serviços de provisionamento ativos |
| Virtual Media aparece no iDRAC | Operação de mídia virtual avançou |
| Servidor inicializa pela mídia | Boot remoto realizado |
| Hardware é identificado | Processo de inspeção avançou |
| Instalação no disco inicia | Provisionamento do RHCOS em andamento |
| Servidor inicializa pelo disco | Sistema operacional instalado |
| API torna-se acessível | Control plane em inicialização |
| Bootstrap VM é removida após o pivot | Gerenciamento transferido |
| Workers são registrados | Capacidade computacional sendo incorporada |
| Operators estabilizam | Cluster avançando para conclusão |

A ausência da Bootstrap VM possui interpretações diferentes dependendo da etapa da instalação.

- No início, pode indicar uma falha.
- Após o pivot concluído, representa o comportamento esperado.

---

# 25. Troubleshooting — Cenários reais de falha

Vamos utilizar situações práticas para desenvolver o raciocínio de diagnóstico.

## 25.1. Cenário 1 — Bootstrap VM não foi criada

### Sintoma

Após iniciar o instalador e aguardar o período inicial:

```bash
sudo virsh list
```

Resultado:

```text
 Id   Name   State
-------------------
```

### Camada a investigar

Provisioner e infraestrutura de virtualização.

### Verificações prioritárias

- Instalação do Libvirt.
- Disponibilidade dos sockets modulares.
- Associação do usuário ao grupo `libvirt`.
- Storage pool.
- Configuração da bridge `baremetal`.
- Mensagens do instalador.

Para verificar o socket relacionado ao QEMU, considerando a configuração modular utilizada na preparação:

```bash
sudo systemctl status virtqemud.socket
```

A página específica de troubleshooting também apresenta:

```bash
systemctl status libvirtd
```

Entretanto, o procedimento de preparação do RHEL 9.8 utiliza os sockets modulares do Libvirt. Portanto, a ausência isolada do serviço monolítico não deve ser tomada como diagnóstico conclusivo nesse ambiente.

---

## 25.2. Cenário 2 — Bootstrap VM executando, mas sem acesso SSH

### Sintoma

```bash
sudo virsh list
```

```text
mgmt-01-xf6fq-bootstrap    running
```

Entretanto:

```bash
ssh core@192.168.10.8
```

Resultado:

```text
Connection timed out
```

### Possíveis pontos de falha

- Bridge Linux.
- Interface física da bridge.
- VLAN incorreta.
- Endereço estático da Bootstrap VM.
- Gateway.
- Firewall.
- Conflito de IP.

### Procedimento inicial

```bash
sudo virsh console mgmt-01-xf6fq-bootstrap
```

No provisioner:

```bash
sudo nmstatectl show
```

Compare o estado da rede com o planejamento.

Se o erro apresentado for:

```text
Permission denied (publickey)
```

a investigação deve incluir a correspondência da chave pública informada em `sshKey` com a chave privada utilizada pelo administrador.

---

## 25.3. Cenário 3 — Bootstrap funciona, mas os servidores não ligam

### Sintomas

- Bootstrap VM operacional.
- SSH disponível.
- Servidores físicos desligados.
- Instalação sem progresso.

### Camada prioritária

Comunicação entre Ironic e BMC.

### Procedimento

```bash
ssh core@192.168.10.8
```

```bash
sudo podman logs -f ironic
```

Investigue:

- Endereço IP dos BMCs.
- Caminho Redfish.
- Credenciais.
- Permissões da conta.
- Certificado da autoridade certificadora.
- Acesso entre as redes.
- Driver `idrac-virtualmedia`.

Neste cenário, ainda não faz sentido concentrar a investigação em componentes como Ingress ou Cluster Operators.

O servidor físico sequer concluiu sua inicialização para provisionamento.

---

## 25.4. Cenário 4 — Servidor liga, mas não inicializa pela mídia virtual

### Sintomas

- iDRAC acessível.
- Controle de energia funcionando.
- Servidor inicia.
- Mídia virtual indisponível ou boot incorreto.

### Pontos de investigação

- Configuração de Virtual Media.
- Disponibilidade da funcionalidade no BMC.
- Configuração UEFI.
- Caminho Redfish.
- Comunicação do BMC com o serviço de mídia.
- Portas TCP 6180 e 6183.
- Certificados.

### Situação típica

```mermaid
flowchart LR

    I[Ironic]
    B[iDRAC]
    V[Serviço Virtual Media]

    I -->|Redfish funcionando| B
    B -. Acesso bloqueado .-> V
```

O gerenciamento de energia pode funcionar enquanto o acesso à mídia virtual falha.

Esse comportamento deve direcionar a análise para o segundo fluxo de comunicação.

---

## 25.5. Cenário 5 — Servidor inicializa, mas perde conectividade ao configurar o bond

### Sintomas

- Virtual Media funcionando.
- Servidor inicializou.
- Configuração de rede não funciona como esperado.
- Provisionamento deixa de avançar.

### Pontos de investigação

| Elemento | Verificação |
|---|---|
| `eno1` | Nome real e conexão física |
| `eno2` | Nome real e conexão física |
| `bond0` | Criação do bond |
| `primary` | Interface existente |
| `mode` | Modo de bonding planejado |
| VLAN | Configuração nas duas portas |
| Gateway | Associação ao bond |
| DNS | Endereços acessíveis |
| MTU | Consistência da infraestrutura |

O primeiro passo é recuperar a configuração original utilizada e verificar novamente sua interpretação pelo NMState.

```bash
nmstatectl gc ~/nmstate/master-0.yaml
```

Posteriormente, compare a configuração declarada com o hardware e o estado da rede observados no servidor.

---

## 25.6. Cenário 6 — Masters foram provisionados, mas os workers não avançam

Esse é um cenário particularmente interessante para compreender a arquitetura Bare Metal.

Imagine que:

- A Bootstrap VM foi removida.
- A API está disponível.
- Os três masters estão operacionais.
- Os workers ainda apresentam falhas de provisionamento.

Nesse momento, precisamos considerar que o gerenciamento do hardware pode já ter sido transferido para os componentes do cluster.

A investigação deve passar a incluir:

- Bare Metal Operator.
- Ironic executado na infraestrutura do cluster.
- Recursos `BareMetalHost`.
- Comunicação dos control plane nodes com os BMCs.
- Acesso dos BMCs aos serviços de Virtual Media.
- Informações de hardware dos workers.

A conectividade bem-sucedida durante o bootstrap não comprova automaticamente que os fluxos necessários após o pivot estejam disponíveis.

---

# 26. Etapa 18 — Validação inicial do Management Cluster

Após a conclusão do processo e a disponibilização das credenciais administrativas, utilize o `kubeconfig` produzido pela instalação.

Considerando o diretório adotado no laboratório:

```bash
export KUBECONFIG=~/clusterconfigs/auth/kubeconfig
```

Os comandos seguintes são verificações gerais da plataforma OpenShift 4.22.

## 26.1. Validar os nodes

```bash
oc get nodes
```

Resultado esperado, de forma ilustrativa:

```text
NAME                                STATUS   ROLES
master-0.mgmt-01.example.com        Ready    control-plane,master
master-1.mgmt-01.example.com        Ready    control-plane,master
master-2.mgmt-01.example.com        Ready    control-plane,master
worker-0.mgmt-01.example.com        Ready    worker
worker-1.mgmt-01.example.com        Ready    worker
worker-2.mgmt-01.example.com        Ready    worker
```

Esperamos encontrar os seis servidores físicos registrados e operacionais.

## 26.2. Validar a versão do cluster

```bash
oc get clusterversion
```

Exemplo ilustrativo:

```text
NAME      VERSION   AVAILABLE   PROGRESSING
version   4.22.z    True        False
```

O valor `4.22.z` representa a atualização específica instalada dentro da linha 4.22.

## 26.3. Validar os Cluster Operators

```bash
oc get clusteroperator
```

Uma condição saudável, após a estabilização, deverá ser avaliada considerando os seguintes campos:

| Campo | Estado esperado |
|---|---|
| AVAILABLE | `True` |
| PROGRESSING | `False` |
| DEGRADED | `False` |

Exemplo simplificado:

```text
NAME                                AVAILABLE   PROGRESSING   DEGRADED
authentication                      True        False         False
baremetal                           True        False         False
dns                                 True        False         False
etcd                                True        False         False
ingress                             True        False         False
kube-apiserver                      True        False         False
machine-api                         True        False         False
machine-config                      True        False         False
network                             True        False         False
```

Em comparação com a sua experiência no VMware, vale dedicar atenção especial aos componentes relacionados à administração dos servidores físicos.

## 26.4. Consultar os pods

```bash
oc get pods -A
```

Essa verificação ajuda a identificar componentes com problemas de inicialização e fornece uma visão geral da plataforma recém-instalada.

---

# 27. O que muda após a instalação em relação à administração de rede?

Existe uma observação importante na documentação oficial referente ao `networkConfig`.

Após o deployment do cluster, não é possível utilizar alterações em `networkConfig` do `install-config.yaml` para modificar as interfaces dos servidores já instalados.

A documentação orienta utilizar o **Kubernetes NMState Operator** para alterações de rede posteriores à implantação.

| Momento | Mecanismo |
|---|---|
| Antes da instalação | `install-config.yaml` |
| Durante o provisionamento | `hosts[].networkConfig` |
| Após a instalação | Kubernetes NMState Operator |

Isso será especialmente importante quando avançarmos para o OpenShift Virtualization.

Precisaremos tratar configurações como:

- Interfaces adicionais.
- Bonds.
- VLANs.
- Bridges.
- Redes destinadas às máquinas virtuais.
- Redes de armazenamento.
- Redes utilizadas em operações de migração.

Portanto, preserve a configuração NMState validada durante o processo de instalação.

Ela será uma referência importante para a evolução da infraestrutura.

---

# 28. Critérios de aceite antes de avançar para o OpenShift Virtualization

O fato de o instalador concluir a instalação não significa que a infraestrutura já tenha passado por todas as validações necessárias para hospedar máquinas virtuais em produção.

Para o nosso projeto, adotaremos os seguintes critérios operacionais de aceite.

## 28.1. Plataforma OpenShift

- [ ] Instalação concluída.
- [ ] API disponível.
- [ ] Console disponível.
- [ ] Autenticação operacional.
- [ ] Seis nodes registrados.
- [ ] Todos os nodes em `Ready`.
- [ ] Cluster Operators estabilizados.
- [ ] Versão do cluster confirmada.

## 28.2. Infraestrutura Bare Metal

- [ ] Servidores físicos corretamente identificados.
- [ ] Discos de sistema operacional conferidos.
- [ ] BMCs acessíveis pela infraestrutura definitiva.
- [ ] Gerenciamento Bare Metal operacional.
- [ ] Pivot concluído.
- [ ] Bootstrap VM removida pelo instalador.
- [ ] Correspondência entre inventário físico e nodes confirmada.

## 28.3. Rede

- [ ] Endereços IP correspondentes ao planejamento.
- [ ] DNS direto e reverso funcional.
- [ ] Configuração de bonds confirmada.
- [ ] Interfaces físicas identificadas.
- [ ] Redundância de rede testada em janela controlada.
- [ ] MTU consistente.
- [ ] API VIP operacional.
- [ ] Ingress VIP operacional.
- [ ] Sincronização NTP funcional.

## 28.4. Segurança e documentação

- [ ] Credenciais administrativas protegidas.
- [ ] Pull Secret protegido.
- [ ] Chaves privadas protegidas.
- [ ] Backup da configuração original disponível.
- [ ] Artefatos de instalação preservados.
- [ ] Inventário de hardware atualizado.
- [ ] Versão e digest da release registrados.

Esses critérios constituem uma proposta de aceite operacional para o laboratório e para a preparação da nossa arquitetura de produção.

A validação específica da capacidade de virtualização será aprofundada na Fase 3.

---

# 29. Resumo arquitetural da aula

A transformação completa do ambiente pode ser representada pelo diagrama abaixo.

```mermaid
flowchart TB

    subgraph ET1["1 — Preparação"]
        RHEL[RHEL 9.8]
        LIB[Libvirt e KVM]
        BR[Bridge baremetal]
        INST[Instalador 4.22]

        RHEL --> LIB
        RHEL --> BR
        RHEL --> INST
    end

    subgraph ET2["2 — Bootstrap"]
        BOOT[Bootstrap VM]
        IRONIC[Ironic]
        RED[Redfish Virtual Media]

        BOOT --> IRONIC
        IRONIC --> RED
    end

    subgraph ET3["3 — Provisionamento"]
        IPA[Ironic Python Agent]
        DISK[Instalação do RHCOS]
        BOND[Configuração de bonds e IPs]
        CP[Control Plane]

        IPA --> DISK
        IPA --> BOND
        DISK --> CP
        BOND --> CP
    end

    subgraph ET4["4 — Pivot"]
        BMO[Bare Metal Operator]
        REMOVE[Remoção do bootstrap]
        WORK[Provisionamento dos workers]

        BMO --> WORK
        BMO --> REMOVE
    end

    subgraph ET5["5 — Management Cluster"]
        MASTER[3 Control Plane Nodes]
        WORKERS[3 Worker Nodes]
        OCP[OpenShift 4.22 operacional]

        MASTER --> OCP
        WORKERS --> OCP
    end

    INST --> BOOT
    LIB --> BOOT
    BR --> BOOT

    RED --> IPA
    CP --> BMO

    WORK --> WORKERS
    CP --> MASTER
```

O conhecimento central desta aula é compreender que a instalação IPI Bare Metal possui uma infraestrutura temporária de gerenciamento, executada no provisioner, que posteriormente transfere suas responsabilidades para o próprio cluster.

Essa característica influencia diretamente o planejamento de rede, firewall, segurança, troubleshooting e expansão de capacidade.

Para um ambiente que hospedará múltiplos Hosted Clusters, a confiabilidade dessa camada física será uma das principais condições para a disponibilidade da arquitetura completa.

---

# Referências oficiais consultadas

**Red Hat OpenShift Container Platform 4.22**

### Requisitos e arquitetura de instalação

- [Node requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-node_requirements_verify_bare_metal_ipi_prerequisites)
- [Installation overview](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites)
- [Install a bare metal IPI cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-install_a_bare_metal_ipi_cluster_intro_install_a_bare_metal_ipi_cluster)

### Preparação do provisioner

- [Installations RHEL on the provisioner node](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installing_rhel_on_the_provisioner_node_install_a_bare_metal_ipi_cluster)
- [Preparing the provisioner node for OpenShift Container Platform installation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-preparing_the_provisioner_node_for_openshift_install_install_a_bare_metal_ipi_cluster)
- [Checking NTP server synchronization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-checking_ntp_sync_install_a_bare_metal_ipi_cluster)
- [Configuring networking](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_networking_install_a_bare_metal_ipi_cluster)

### Redfish Virtual Media e conectividade

- [Redfish virtual media for Dell iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_dell_idrac)
- [Port access for the out-of-band management IP address](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_out_of_band_verify_bare_metal_ipi_prerequisites)
- [Deploying with no provisioning network](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-modifying_install_config_for_no_provisioning_network_install_a_bare_metal_ipi_cluster)

### Configuração de instalação, IPs estáticos e bonds

- [Configuring the install-config.yaml file](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_the_install_config_file_install_a_bare_metal_ipi_cluster)
- [Additional installation configuration parameters](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-additional_install_config_parameters_install_a_bare_metal_ipi_cluster)
- [Configuring host network interfaces](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)
- [Configuring host network interfaces for dual-port NIC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_dual_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)

### Obtenção do instalador e deployment

- [Retrieving the OpenShift Container Platform installer](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-retrieving_the_openshift_installer_install_a_bare_metal_ipi_cluster)
- [Extracting the OpenShift Container Platform installer](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-extracting_the_openshift_installer_install_a_bare_metal_ipi_cluster)
- [Deploying the cluster via the OpenShift Container Platform installer](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-deploying_the_cluster_via_the_openshift_installer_install_a_bare_metal_ipi_cluster)

### Troubleshooting e validação

- [Troubleshooting bootstrap VM issues](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_troubleshooting_bootstrap_vm_troubleshoot_bare_metal_ipi_installation)
- [Bootstrap VM cannot boot up the cluster nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_troubleshooting_bootstrap_vm_cannot_boot_troubleshoot_bare_metal_ipi_installation)
- [Verifying cluster status — comandos gerais de validação do OpenShift 4.22, apresentados na seção de instalação OpenStack](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_osp_verifying_cluster_status_install_on_openstack_ipi)

---

# Fase 2 — Bare Metal e instalação do Management Cluster

## O que falta para concluirmos a Fase 2?

Já cobrimos grande parte dos conhecimentos necessários para planejar e instalar o Management Cluster Bare Metal. Estamos entrando na parte de administração da infraestrutura física após a instalação, que será fundamental para sustentar o ambiente de OpenShift Virtualization.

Considerando nosso roteiro original e o objetivo de adquirir autonomia operacional, proponho a seguinte evolução.

### Conteúdo já estudado

| Aula | Assunto | Situação |
|---|---|---|
| 1 | Requisitos de hardware e dimensionamento | ✅ Estudado |
| 2 | Arquitetura e fluxo de instalação IPI Bare Metal | ✅ Estudado |
| 3 | Provisioning Network, Baremetal Network, BMC, VLANs, bonds e MTU | ✅ Estudado |
| 4 | DNS, DHCP, API VIP, Ingress VIP e Load Balancing | ✅ Estudado |
| 5 | Elaboração do `install-config.yaml` | ✅ Estudado |
| 6 | Preparação do provisioner RHEL 9.8 e execução da instalação | ✅ Estudado |

### Conteúdo restante

| Aula | Assunto | Situação |
|---|---|---|
| 7 | Bare Metal Operator, Ironic, BareMetalHost, Machine e MachineSet | 📖 Aula atual |
| 8 | Adição, expansão, remoção e substituição de servidores físicos | ⏳ Pendente |
| 9 | Failure Domains, distribuição física e alta disponibilidade | ⏳ Pendente |
| 10 | Troubleshooting da instalação e do provisionamento Bare Metal | ⏳ Pendente |
| 11 | Validação pós-instalação e preparação para OpenShift Virtualization | ⏳ Pendente |

Essas quatro aulas restantes, após a atual, representam uma divisão didática proposta para completar a Fase 2.

Manteremos os assuntos de manutenção avançada, upgrades, disaster recovery e troubleshooting envolvendo múltiplas camadas nas fases 6 e 7.

Ao concluir a Fase 2, o objetivo será conseguir instalar, administrar, expandir e diagnosticar a infraestrutura física sobre a qual construiremos o restante da arquitetura.

---

# Aula 7 — Bare Metal Operator, Ironic, BareMetalHost, Machine e MachineSet

**Versão de referência:** OpenShift Container Platform 4.22.

Nesta aula, vamos compreender como o OpenShift continua administrando os servidores físicos após a conclusão da instalação IPI Bare Metal.

Esse conhecimento será fundamental quando precisarmos:

- Adicionar servidores físicos ao Management Cluster.
- Expandir a capacidade do OpenShift Virtualization.
- Substituir servidores com problemas.
- Investigar falhas de provisionamento.
- Diagnosticar problemas de comunicação com os BMCs.
- Compreender os riscos de operações sobre recursos da Machine API.
- Identificar dependências entre o gerenciamento do hardware e o funcionamento do cluster.

---

# 1. O que acontece com o gerenciamento do hardware após a instalação?

Na aula anterior, estudamos que a instalação IPI Bare Metal utiliza inicialmente uma Bootstrap VM executada no provisioner.

Essa Bootstrap VM executa os componentes responsáveis pelas primeiras operações de provisionamento dos servidores físicos.

Após a inicialização do control plane, ocorre o **pivot**, momento em que as responsabilidades de gerenciamento são transferidas para o próprio cluster.

## 1.1. Durante a instalação

```mermaid
flowchart TB

    subgraph PROV["Provisioner RHEL 9.8"]
        INSTALL[openshift-baremetal-install]

        subgraph BOOT["Bootstrap VM"]
            IRONIC[Ironic]
            INSPECT[Componentes de inspeção]
        end

        INSTALL --> BOOT
    end

    subgraph OOB["Rede Out-of-Band"]
        BMC1[iDRAC master-0]
        BMC2[iDRAC master-1]
        BMC3[iDRAC master-2]
        BMC4[iDRAC workers]
    end

    IRONIC --> BMC1
    IRONIC --> BMC2
    IRONIC --> BMC3
    IRONIC --> BMC4
```

## 1.2. Após a instalação

```mermaid
flowchart TB

    subgraph OCP["Management Cluster OpenShift 4.22"]

        CBO[Cluster Baremetal Operator]

        subgraph MACHINE["Machine API"]
            MS[MachineSet]
            M[Machine]
        end

        subgraph METAL["Metal3"]
            BMO[Bare Metal Operator]
            IRONIC[Ironic]
        end

        BMH[BareMetalHost]

        CBO --> METAL
        MS --> M
        M --> BMH
        BMO --> BMH
        BMO --> IRONIC
    end

    subgraph OOB["Rede Out-of-Band"]
        BMC1[iDRAC master-0]
        BMC2[iDRAC master-1]
        BMC3[iDRAC master-2]
        BMC4[iDRAC workers]
    end

    IRONIC --> BMC1
    IRONIC --> BMC2
    IRONIC --> BMC3
    IRONIC --> BMC4
```

A infraestrutura definitiva de gerenciamento passa a existir dentro do próprio OpenShift.

O provisioner deixa de ser responsável pela execução dos componentes temporários de instalação.

Uma consequência arquitetural importante é que o Management Cluster passa a participar diretamente da administração do hardware sobre o qual ele próprio está executando.

---

# 2. Visão geral dos componentes

Antes de aprofundarmos cada componente, precisamos compreender suas responsabilidades.

| Componente | Tipo | Responsabilidade |
|---|---|---|
| Cluster Baremetal Operator | Operator | Implantar e manter a infraestrutura Metal3 |
| Bare Metal Operator | Operator | Reconciliar e administrar servidores físicos |
| Ironic | Serviço de provisionamento | Executar operações de hardware |
| Ironic Python Agent | Agente | Executar operações de provisionamento no servidor |
| BareMetalHost | Custom Resource | Representar um servidor físico |
| Machine | Custom Resource | Representar a infraestrutura necessária para um node |
| MachineSet | Custom Resource | Gerenciar um conjunto de Machines |
| Node | Recurso Kubernetes | Representar um servidor registrado no Kubernetes |
| BMC | Hardware de gerenciamento | Controlar o servidor independentemente do sistema operacional |

Esses componentes trabalham em diferentes níveis de abstração.

```mermaid
flowchart TB

    ADMIN[Administrador]

    MS[MachineSet<br/>Quantidade desejada]
    M[Machine<br/>Instância de infraestrutura]
    BMH[BareMetalHost<br/>Servidor físico]
    BMO[Bare Metal Operator]
    IRONIC[Ironic]
    BMC[Baseboard Management Controller]
    HW[Hardware físico]
    OS[RHCOS]
    NODE[Node Kubernetes]

    ADMIN --> MS
    MS --> M
    M --> BMH
    BMO --> BMH
    BMO --> IRONIC
    IRONIC --> BMC
    BMC --> HW
    HW --> OS
    OS --> NODE
    M -. status.nodeRef .-> NODE
```

Uma forma prática de compreender essa organização é associar cada recurso à pergunta que ele responde.

| Recurso | Pergunta |
|---|---|
| MachineSet | Quantas máquinas devem existir? |
| Machine | Qual instância de infraestrutura deve existir? |
| BareMetalHost | Qual servidor físico está disponível ou sendo utilizado? |
| Bare Metal Operator | Como reconciliar o estado desejado desse servidor? |
| Ironic | Como executar as operações necessárias no hardware? |
| Node | Qual servidor está registrado no Kubernetes? |

Vamos aprofundar cada uma dessas responsabilidades.

---

# 3. Cluster Baremetal Operator — CBO

## 3.1. Qual problema ele resolve?

O Cluster Baremetal Operator é responsável por disponibilizar a infraestrutura de gerenciamento Bare Metal dentro do OpenShift.

A documentação do OpenShift 4.22 estabelece que o CBO implanta os componentes necessários para transformar um servidor Bare Metal em um worker operacional.

Ele garante que o deployment `metal3`, composto pelos componentes do Bare Metal Operator e do Ironic, execute em um dos control plane nodes do cluster.

## 3.2. Arquitetura

```mermaid
flowchart TB

    CBO[Cluster Baremetal Operator]

    subgraph CONTROL["Control Plane"]
        M0[master-0]
        M1[master-1]
        M2[master-2]

        subgraph METAL["Deployment metal3"]
            BMO[Bare Metal Operator]
            IRONIC[Ironic]
        end

        M1 -. Executando neste exemplo .-> METAL
    end

    CBO --> METAL

    IRONIC --> BMC[BMCs dos servidores físicos]
```

O diagrama representa uma distribuição ilustrativa. O deployment não precisa permanecer especificamente no `master-1`.

## 3.3. Diferença entre CBO e BMO

Essa distinção é importante para troubleshooting.

| Característica | Cluster Baremetal Operator | Bare Metal Operator |
|---|---|---|
| Abreviação | CBO | BMO |
| Responsabilidade principal | Gerenciar a infraestrutura Metal3 | Gerenciar hosts físicos |
| Objeto de gerenciamento | Componentes de gerenciamento Bare Metal | BareMetalHost e recursos relacionados |
| Interação com Ironic | Disponibiliza sua infraestrutura | Utiliza sua API |
| Escopo | Plataforma | Hardware físico |

Podemos representar a relação da seguinte forma:

```mermaid
flowchart LR

    CBO[CBO] -->|Mantém| METAL[Metal3]
    METAL --> BMO[BMO]
    METAL --> IRONIC[Ironic]
    BMO -->|Utiliza API| IRONIC
    IRONIC --> HW[Hardware]
```

## 3.4. Dependência com as capabilities do OpenShift

O OpenShift possui uma capability denominada `baremetal`.

A documentação estabelece que:

- A capability `baremetal` é necessária para instalações IPI Bare Metal.
- A capability `baremetal` depende da capability `MachineAPI`.
- Desabilitar `baremetal` impede o provisionamento e o gerenciamento dos servidores físicos pelo cluster.
- A Red Hat recomenda considerar sua desabilitação somente em ambientes UPI sem recursos `BareMetalHost`.

> **Cuidado em produção:** no nosso Management Cluster IPI Bare Metal, a infraestrutura de gerenciamento Bare Metal deve permanecer habilitada mesmo depois que todos os servidores estiverem instalados e operacionais.

## 3.5. Como verificar o CBO

Podemos começar verificando o Cluster Operator correspondente.

```bash
oc get clusteroperator baremetal
```

Resultado esperado, de forma ilustrativa:

```text
NAME        VERSION   AVAILABLE   PROGRESSING   DEGRADED
baremetal   4.22.z    True        False         False
```

Para obter mais informações:

```bash
oc describe clusteroperator baremetal
```

Observe especialmente as condições e respectivas mensagens.

Uma condição saudável do Cluster Operator é uma evidência sobre o funcionamento do componente. Ela não comprova individualmente a conectividade de todos os BMCs ou a integridade de todos os servidores físicos.

---

# 4. Bare Metal Operator — BMO

## 4.1. Qual problema ele resolve?

Imagine que precisamos administrar 50 servidores físicos.

Sem uma camada de gerenciamento declarativo, poderíamos ter de realizar individualmente operações como:

- Acessar o iDRAC.
- Consultar o hardware.
- Verificar o estado de energia.
- Montar imagens de instalação.
- Verificar discos.
- Alterar parâmetros de firmware.
- Iniciar um processo de instalação.

O Bare Metal Operator permite representar e administrar esses equipamentos por meio da API do OpenShift.

O principal recurso utilizado para isso é o `BareMetalHost`.

## 4.2. Responsabilidades do BMO

Segundo a documentação do OpenShift 4.22, o BMO pode executar operações como:

- Provisionar hosts físicos com uma imagem específica.
- Ligar servidores.
- Desligar servidores.
- Inspecionar componentes de hardware.
- Consultar e configurar parâmetros de BIOS.
- Atualizar ou realizar downgrade de firmware.
- Executar operações de limpeza de discos.
- Manter um inventário dos servidores físicos.

O BMO utiliza o serviço de API do Ironic para interagir com o hardware.

## 4.3. Funcionamento da reconciliação

Assim como outros Operators do OpenShift, o BMO trabalha com o modelo declarativo.

```mermaid
flowchart TD

    SPEC[BareMetalHost.spec]
    BMO[Bare Metal Operator]
    CURRENT[Estado observado do servidor]
    COMPARE{Estado corresponde<br/>ao desejado?}
    ACTION[Solicitar operação ao Ironic]
    HW[Executar operação no hardware]
    STATUS[Atualizar BareMetalHost.status]

    SPEC --> BMO
    CURRENT --> BMO
    BMO --> COMPARE

    COMPARE -->|Sim| STATUS
    COMPARE -->|Não| ACTION

    ACTION --> HW
    HW --> CURRENT

    STATUS --> BMO
```

Essa é uma representação conceitual do processo de reconciliação. A documentação consultada não especifica a implementação interna de cada loop, seus intervalos ou a ordem exata das chamadas de API.

### Exemplo de reconciliação de energia

Considere o seguinte estado desejado:

```yaml
spec:
  online: true
```

E o estado observado:

```yaml
status:
  poweredOn: false
```

Existe uma divergência entre a configuração desejada e o estado observado.

O BMO possui mecanismos para solicitar ao Ironic uma operação de gerenciamento de energia, conforme as condições do host e de seu ciclo de vida.

Quando a operação é concluída e observada, o status poderá apresentar:

```yaml
status:
  poweredOn: true
```

### Consequência operacional

Desligar manualmente um servidor pelo iDRAC pode gerar divergência em relação ao estado desejado registrado no OpenShift.

Por isso, uma atividade de manutenção precisa considerar os controllers responsáveis pelo gerenciamento do equipamento.

---

# 5. Ironic — A camada de execução das operações físicas

## 5.1. O que é o Ironic?

O Ironic é o componente utilizado para executar operações de provisionamento e gerenciamento dos servidores físicos.

O BMO utiliza sua API para solicitar operações.

O Ironic, por sua vez, interage com os mecanismos de gerenciamento disponibilizados pelo hardware, incluindo os BMCs.

```mermaid
flowchart LR

    BMO[Bare Metal Operator]

    subgraph IR["Ironic"]
        API[Ironic API]
        OPS[Operações de provisionamento]
    end

    BMC[Dell iDRAC]
    HW[Servidor físico]

    BMO --> API
    API --> OPS
    OPS -->|Redfish| BMC
    BMC --> HW
```

## 5.2. Responsabilidades do Ironic

Entre as operações descritas no fluxo de provisionamento estão:

| Operação | Finalidade |
|---|---|
| Registro | Estabelecer o gerenciamento do equipamento |
| Inspeção | Obter informações de hardware |
| Power Management | Controlar o estado de energia |
| Virtual Media | Disponibilizar mídia de inicialização |
| Cleaning | Preparar e limpar o equipamento |
| Provisioning | Instalar a imagem do sistema operacional |
| Deprovisioning | Remover a imagem provisionada |

O Ironic permite que o BMO utilize uma interface de gerenciamento comum, mesmo quando existem diferenças entre os mecanismos disponibilizados pelos fabricantes.

## 5.3. Comunicação com o Dell iDRAC

No nosso laboratório:

```yaml
bmc:
  address: idrac-virtualmedia://192.168.100.31/redfish/v1/Systems/System.Embedded.1
```

Essa configuração orienta a utilização do mecanismo Redfish Virtual Media específico para Dell.

O fluxo funcional será semelhante ao seguinte:

```mermaid
sequenceDiagram

    participant BMO as Bare Metal Operator
    participant I as Ironic
    participant B as Dell iDRAC
    participant H as Servidor
    participant IPA as Ironic Python Agent

    BMO->>I: Solicitar provisionamento
    I->>B: Consultar e controlar hardware
    I->>B: Solicitar montagem da mídia
    B->>H: Disponibilizar Virtual Media
    I->>B: Solicitar boot
    B->>H: Ligar servidor
    H->>IPA: Inicializar ambiente de provisionamento
    IPA->>I: Informar hardware
    I->>IPA: Solicitar instalação do sistema
    IPA->>H: Instalar RHCOS
    I-->>BMO: Informar progresso
```

O diagrama simplifica as operações internas e destaca os participantes mais importantes para diagnóstico.

## 5.4. Ironic Python Agent — IPA

O IPA atua no ambiente de provisionamento inicializado no próprio servidor físico.

Durante a instalação, ele participa de operações como:

- Obtenção de informações de hardware.
- Comunicação com o Ironic.
- Execução das operações de instalação.
- Execução do `coreos-installer`.
- Gravação do RHCOS no disco selecionado.

Observe a diferença entre os componentes.

| Componente | Local de execução |
|---|---|
| BMO | Infraestrutura Metal3 do cluster |
| Ironic | Infraestrutura Metal3 do cluster |
| IPA | Ambiente de provisionamento inicializado no servidor físico |
| BMC | Controladora de gerenciamento do servidor |
| Kubelet | RHCOS instalado no servidor |

O IPA participa do processo de provisionamento. O acompanhamento normal do servidor já registrado no Kubernetes envolve outros componentes, como o kubelet.

---

# 6. BareMetalHost — A representação do servidor físico

## 6.1. O que é um BareMetalHost?

O `BareMetalHost`, frequentemente abreviado como BMH, é o recurso utilizado para representar um equipamento físico dentro do OpenShift.

Sua API é:

```yaml
apiVersion: metal3.io/v1alpha1
kind: BareMetalHost
```

Na arquitetura IPI Bare Metal, esperamos encontrar os recursos de gerenciamento dos hosts no namespace:

```text
openshift-machine-api
```

O BMO mantém um inventário dos equipamentos associando cada servidor físico a uma instância de `BareMetalHost`.

## 6.2. Exemplo de inventário do nosso Management Cluster

```bash
oc get bmh -n openshift-machine-api
```

Exemplo ilustrativo:

```text
NAME       STATE                   CONSUMER             ONLINE   ERROR
master-0   externally provisioned  mgmt-master-0        true
master-1   externally provisioned  mgmt-master-1        true
master-2   externally provisioned  mgmt-master-2        true
worker-0   provisioned             mgmt-worker-x7k2p    true
worker-1   provisioned             mgmt-worker-r9m4q    true
worker-2   provisioned             mgmt-worker-z8t5s    true
```

Os nomes reais dependerão da instalação.

Os estados apresentados refletem possibilidades encontradas nos exemplos oficiais da documentação 4.22, incluindo hosts do control plane identificados como `externally provisioned`. O estado de cada servidor deve ser consultado no ambiente real.

## 6.3. O que significa cada coluna?

| Coluna | Significado |
|---|---|
| NAME | Nome do recurso BareMetalHost |
| STATE | Estado de provisionamento |
| CONSUMER | Recurso que utiliza o servidor |
| ONLINE | Estado de energia desejado |
| ERROR | Erro associado ao gerenciamento ou provisionamento |
| AGE | Tempo de existência do recurso |

Um detalhe especialmente importante é a diferença entre a coluna `ONLINE` e o campo `status.poweredOn`.

O primeiro representa a intenção declarada. O segundo representa o estado de energia observado.

---

# 7. Anatomia de um BareMetalHost

O recurso possui duas seções fundamentais:

```yaml
spec:
  # Estado desejado

status:
  # Estado observado
```

Vamos utilizar o `worker-0` como exemplo.

## 7.1. Exemplo de recurso

O YAML seguinte é uma representação didática simplificada de um host já associado a uma Machine. Não deve ser aplicado diretamente ao ambiente.

```yaml
apiVersion: metal3.io/v1alpha1
kind: BareMetalHost

metadata:
  name: worker-0
  namespace: openshift-machine-api

  labels:
    hardware-profile: virtualization
    rack: rack-a

spec:
  online: true

  architecture: x86_64

  bootMode: UEFI

  bootMACAddress: "00:11:22:33:44:31"

  automatedCleaningMode: metadata

  bmc:
    address: idrac-virtualmedia://192.168.100.31/redfish/v1/Systems/System.Embedded.1
    credentialsName: worker-0-bmc-secret
    disableCertificateVerification: false

  rootDeviceHints:
    wwnWithExtension: "<WWN_DO_DISCO>"

  consumerRef:
    apiVersion: machine.openshift.io/v1beta1
    kind: Machine
    name: mgmt-worker-x7k2p
    namespace: openshift-machine-api

status:
  operationalStatus: OK

  poweredOn: true

  provisioning:
    state: provisioned

  hardware:
    cpu:
      arch: x86_64
      count: 64

    ramMebibytes: 524288
```

Os labels `hardware-profile` e `rack` foram definidos como exemplo de organização do inventário do nosso laboratório.

---

# 8. Entendendo o BareMetalHost.spec

## 8.1. `online`

```yaml
online: true
```

Define o estado desejado de energia do equipamento.

| Valor | Estado desejado |
|---|---|
| `true` | Servidor ligado |
| `false` | Servidor desligado |

A alteração desse campo pode desencadear uma operação física de energia.

> **Alerta crítico:** alterar `online` em um servidor que executa workloads, máquinas virtuais ou componentes do control plane pode provocar indisponibilidade. Esse campo não deve ser utilizado isoladamente como procedimento de manutenção.

## 8.2. `bmc`

```yaml
bmc:
  address: idrac-virtualmedia://192.168.100.31/redfish/v1/Systems/System.Embedded.1
  credentialsName: worker-0-bmc-secret
  disableCertificateVerification: false
```

Define como o BMO e o Ironic poderão acessar o sistema de gerenciamento do servidor.

Observe uma diferença em relação ao `install-config.yaml`.

Durante a instalação, fornecemos as credenciais dentro da configuração do host.

No recurso `BareMetalHost`, o campo `credentialsName` referencia um Secret.

```mermaid
flowchart LR

    BMH[BareMetalHost]
    SECRET[Secret do BMC]
    BMO[Bare Metal Operator]
    I[Ironic]
    BMC[iDRAC]

    BMH -->|credentialsName| SECRET
    BMO --> BMH
    BMO --> SECRET
    BMO --> I
    I --> BMC
```

Para identificar o Secret associado:

```bash
oc get bmh worker-0 \
  -n openshift-machine-api \
  -o jsonpath='{.spec.bmc.credentialsName}{"\n"}'
```

Resultado ilustrativo:

```text
worker-0-bmc-secret
```

Verifique a existência do recurso sem expor seu conteúdo:

```bash
oc get secret worker-0-bmc-secret \
  -n openshift-machine-api
```

## 8.3. `bootMACAddress`

```yaml
bootMACAddress: "00:11:22:33:44:31"
```

Identifica a interface de rede utilizada no contexto de provisionamento do equipamento.

Em servidores com diversas NICs, essa informação deve corresponder ao inventário físico.

Mesmo utilizando bonds no sistema operacional, o processo de provisionamento precisa identificar corretamente as interfaces físicas envolvidas.

## 8.4. `bootMode`

```yaml
bootMode: UEFI
```

A documentação apresenta os seguintes modos:

| Valor | Descrição |
|---|---|
| `UEFI` | Inicialização UEFI |
| `legacy` | Inicialização BIOS tradicional |
| `UEFISecureBoot` | UEFI com Secure Boot |

O valor padrão documentado é `UEFI`.

## 8.5. `rootDeviceHints`

```yaml
rootDeviceHints:
  wwnWithExtension: "<WWN_DO_DISCO>"
```

Orienta a seleção do dispositivo que receberá a imagem do sistema operacional.

Para o nosso cenário, esse parâmetro é especialmente relevante porque os servidores poderão possuir discos dedicados a diferentes finalidades.

```text
worker-0
│
├── Disco 1 — Sistema operacional RHCOS
├── Disco 2 — Storage para virtualização
├── Disco 3 — Storage para virtualização
└── Disco 4 — Storage para virtualização
```

O `rootDeviceHints` orienta a escolha do destino da instalação.

Ele não representa uma política de proteção dos demais discos contra todas as operações possíveis de limpeza e provisionamento.

## 8.6. `networkData`

O campo `networkData` permite referenciar um Secret que contém os dados de configuração de rede utilizados durante a inicialização do host.

Exemplo estrutural:

```yaml
networkData:
  name: worker-0-network-data
  namespace: openshift-machine-api
```

Esse recurso é particularmente relevante em ambientes que utilizam:

- IPs estáticos.
- Bonds.
- VLANs.
- Rotas específicas.
- Servidores DNS definidos por host.

Convém distinguir os dois momentos da configuração.

| Momento | Recurso |
|---|---|
| Instalação inicial | `install-config.yaml` e `hosts[].networkConfig` |
| Representação dos dados de provisionamento do BMH | `spec.networkData` |
| Alterações de rede no sistema já implantado | Kubernetes NMState Operator |

## 8.7. `consumerRef`

```yaml
consumerRef:
  apiVersion: machine.openshift.io/v1beta1
  kind: Machine
  name: mgmt-worker-x7k2p
  namespace: openshift-machine-api
```

Esse é um dos campos mais importantes para compreender a arquitetura.

Ele identifica o recurso que utiliza aquele servidor físico.

Em um ambiente integrado à Machine API, esse consumidor pode ser uma `Machine`.

```mermaid
flowchart LR

    BMH["BareMetalHost<br/>worker-0"]

    MACHINE["Machine<br/>mgmt-worker-x7k2p"]

    BMH -->|spec.consumerRef| MACHINE
```

Para consultar:

```bash
oc get bmh worker-0 \
  -n openshift-machine-api \
  -o jsonpath='{.spec.consumerRef.name}{"\n"}'
```

Exemplo:

```text
mgmt-worker-x7k2p
```

Se não houver um consumidor, isso indica que outro recurso não está atualmente referenciado nesse campo.

Para determinar se o host pode ser utilizado, também precisamos avaliar seu estado de provisionamento, condições operacionais e critérios de seleção.

## 8.8. `automatedCleaningMode`

```yaml
automatedCleaningMode: metadata
```

Controla a realização de limpeza automática durante operações de provisionamento e desprovisionamento.

| Valor | Comportamento documentado |
|---|---|
| `metadata` | Habilita a limpeza automática |
| `disabled` | Ignora a limpeza automática |

O valor padrão é:

```yaml
automatedCleaningMode: metadata
```

> **Cuidado:** habilitar limpeza automática não deve ser interpretado como comprovação de sanitização completa e segura de todos os dados dos discos. Requisitos de descarte e segurança precisam ser avaliados separadamente.

## 8.9. `externallyProvisioned`

```yaml
externallyProvisioned: true
```

Indica que o provisionamento e o desprovisionamento da imagem do host são gerenciados externamente.

A documentação estabelece que, nessa condição:

- O estado de energia ainda pode ser administrado por `online`.
- O inventário de hardware continua sendo acompanhado.
- O Metal3 não executa operações de provisionamento ou desprovisionamento da imagem do sistema.

Essa distinção será importante quando analisarmos os servidores de control plane.

---

# 9. Entendendo o BareMetalHost.status

O `status` representa as informações observadas pelos componentes de gerenciamento.

É uma das primeiras fontes de diagnóstico quando um servidor físico apresenta problemas.

```bash
oc get bmh worker-0 \
  -n openshift-machine-api \
  -o yaml
```

## 9.1. `status.operationalStatus`

Representa a condição operacional do gerenciamento do servidor.

| Valor | Significado |
|---|---|
| `OK` | Informações conhecidas e gerenciamento operacional |
| `discovered` | Informações ausentes ou parcialmente funcionais |
| `error` | Erro que exige investigação |
| `delayed` | Provisionamento adiado para limitar operações simultâneas |
| `detached` | Host marcado como não gerenciado |

Exemplo:

```yaml
status:
  operationalStatus: OK
```

Consulta:

```bash
oc get bmh worker-0 \
  -n openshift-machine-api \
  -o jsonpath='{.status.operationalStatus}{"\n"}'
```

## 9.2. `status.poweredOn`

```yaml
status:
  poweredOn: true
```

Indica o estado observado de energia.

Podemos consultar o estado desejado e o observado simultaneamente.

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,DESIRED:.spec.online,OBSERVED:.status.poweredOn'
```

Exemplo:

```text
HOST       DESIRED   OBSERVED
master-0   true      true
master-1   true      true
master-2   true      true
worker-0   true      true
worker-1   true      false
worker-2   true      true
```

O `worker-1` apresenta uma divergência que merece investigação.

Esse resultado isolado ainda não identifica sua causa. Pode existir uma operação em andamento, falha de comunicação ou problema de energia.

## 9.3. `status.hardware`

Contém informações obtidas durante a identificação do hardware.

Entre os dados documentados estão:

- Arquitetura do processador.
- Modelo da CPU.
- Quantidade de CPUs.
- Flags da CPU.
- Memória.
- Interfaces de rede.
- MAC addresses.
- Informações de firmware.
- Dispositivos de armazenamento.
- Tamanho e número de série de discos.

Exemplo simplificado:

```yaml
status:
  hardware:

    cpu:
      arch: x86_64
      count: 64
      model: "<MODELO_CPU>"

    ramMebibytes: 524288

    nics:
      - name: eno1
        mac: "00:11:22:33:44:31"
        speedGbps: 25

      - name: eno2
        mac: "00:11:22:33:44:32"
        speedGbps: 25

    storage:
      - name: /dev/sda
        sizeBytes: 960000000000
        serialNumber: "<SERIAL>"
```

## 9.4. Consultando o inventário de hardware

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,CPU:.status.hardware.cpu.count,RAM_MIB:.status.hardware.ramMebibytes'
```

Exemplo ilustrativo:

```text
HOST       CPU   RAM_MIB
master-0   32    131072
master-1   32    131072
master-2   32    131072
worker-0   64    524288
worker-1   64    524288
worker-2   64    524288
```

Essas informações podem auxiliar no levantamento de capacidade física para o OpenShift Virtualization.

Entretanto, não devemos calcular a capacidade disponível para VMs utilizando exclusivamente esses valores.

A quantidade de recursos efetivamente disponibilizada pelo Kubernetes e os recursos consumidos pela plataforma precisarão ser considerados posteriormente.

## 9.5. Recurso HardwareData

A documentação do OpenShift 4.22 também disponibiliza informações de hardware por meio do recurso `HardwareData`.

```bash
oc get hardwaredata \
  -n openshift-machine-api
```

Para consultar um equipamento:

```bash
oc get hardwaredata worker-0 \
  -n openshift-machine-api \
  -o yaml
```

Esse recurso constitui uma fonte adicional para consultar o inventário físico obtido durante as operações de gerenciamento.

---

# 10. Estados do ciclo de vida de um BareMetalHost

O campo central para acompanhar o provisionamento é:

```yaml
status:
  provisioning:
    state: provisioned
```

Consulta:

```bash
oc get bmh worker-0 \
  -n openshift-machine-api \
  -o jsonpath='{.status.provisioning.state}{"\n"}'
```

## 10.1. Estados documentados no OpenShift 4.22

| Estado | Significado |
|---|---|
| Vazio | Nenhuma operação de provisionamento em andamento |
| `unmanaged` | Informações insuficientes para registro |
| `registering` | Validação das informações do BMC |
| `inspecting` | Coleta das informações de hardware |
| `match profile` | Comparação do hardware com perfis conhecidos |
| `available` | Host disponível para provisionamento |
| `preparing` | Preparação e aplicação de configurações |
| `provisioning` | Gravação da imagem no armazenamento |
| `provisioned` | Imagem gravada no armazenamento |
| `externally provisioned` | Imagem gerenciada externamente ao Metal3 |
| `deprovisioning` | Remoção da imagem provisionada |
| `deleting` | Remoção do recurso de gerenciamento |

## 10.2. Fluxo conceitual de provisionamento

```mermaid
stateDiagram-v2

    [*] --> Registering

    Registering --> Inspecting
    Inspecting --> MatchProfile
    MatchProfile --> Available

    Available --> Preparing
    Preparing --> Provisioning
    Provisioning --> Provisioned

    Provisioned --> Deprovisioning
    Deprovisioning --> Available

    Available --> Deleting
    Deleting --> [*]
```

Esse diagrama apresenta uma trajetória simplificada do ciclo de vida. Estados intermediários e transições podem variar conforme a configuração e as operações solicitadas.

## 10.3. Diferença entre `available` e `provisioned`

### Available

```yaml
status:
  provisioning:
    state: available
```

O servidor está disponível para receber uma operação de provisionamento.

Exemplo de utilização:

```text
Servidor físico instalado no rack
        ↓
BMC configurado
        ↓
BareMetalHost registrado
        ↓
Hardware inspecionado
        ↓
Available
```

Esse servidor poderá compor a capacidade física disponível para expansão.

### Provisioned

```yaml
status:
  provisioning:
    state: provisioned
```

O provisionador gravou uma imagem no armazenamento do servidor.

O próximo ponto de análise é determinar se o sistema operacional inicializou corretamente e se o servidor ingressou no cluster.

> **Conceito fundamental:** um `BareMetalHost` em `provisioned` ainda pode estar associado a um servidor que não conseguiu se registrar como `Node` ou que está `NotReady`.

---

# 11. Machine API — A camada de gerenciamento de máquinas

O OpenShift utiliza a Machine API para administrar o ciclo de vida da infraestrutura dos nodes após a instalação.

Essa API é baseada em recursos derivados do projeto Cluster API e em recursos específicos do OpenShift.

Os dois principais recursos são:

- `Machine`.
- `MachineSet`.

## 11.1. Comparação com o VMware

No VMware, você provavelmente já executou:

```bash
oc get machines \
  -n openshift-machine-api
```

E:

```bash
oc get machinesets \
  -n openshift-machine-api
```

Esses recursos continuam existindo no IPI Bare Metal.

O que muda é o mecanismo utilizado para disponibilizar a infraestrutura física.

```mermaid
flowchart TB

    MS[MachineSet]
    M[Machine]

    MS --> M

    M --> VSPHERE[vSphere Provider]
    M --> METAL[Bare Metal Provider]

    VSPHERE --> VC[vCenter]
    VC --> VM[Máquina virtual]

    METAL --> BMH[BareMetalHost]
    BMH --> BMO[Bare Metal Operator]
    BMO --> I[Ironic]
    I --> SERVER[Servidor físico]
```

| VMware IPI | Bare Metal IPI |
|---|---|
| Machine representa uma VM | Machine representa uma instância de infraestrutura física |
| Provider interage com vCenter | Provider integra-se ao gerenciamento Bare Metal |
| VM criada a partir da infraestrutura virtual | Servidor físico disponível é utilizado |
| Capacidade depende dos recursos do vSphere | Capacidade depende do inventário físico elegível |
| Remoção pode excluir a VM | Remoção pode desencadear desprovisionamento físico |

---

# 12. Machine — A instância de infraestrutura

## 12.1. O que é uma Machine?

Uma `Machine` descreve a infraestrutura necessária para fornecer um node ao cluster.

Sua API é:

```yaml
apiVersion: machine.openshift.io/v1beta1
kind: Machine
```

Ela inclui uma configuração específica da plataforma através de `providerSpec`.

Em Bare Metal, o provider utilizado no exemplo oficial é:

```yaml
kind: BareMetalMachineProviderSpec
```

## 12.2. Consultar as Machines

```bash
oc get machines \
  -n openshift-machine-api
```

Exemplo ilustrativo:

```text
NAME                  PHASE     NODE
mgmt-master-0         Running   master-0
mgmt-master-1         Running   master-1
mgmt-master-2         Running   master-2
mgmt-worker-x7k2p     Running   worker-0
mgmt-worker-r9m4q     Running   worker-1
mgmt-worker-z8t5s     Running   worker-2
```

Para consultar uma Machine específica:

```bash
oc get machine mgmt-worker-x7k2p \
  -n openshift-machine-api \
  -o yaml
```

## 12.3. Estrutura simplificada

```yaml
apiVersion: machine.openshift.io/v1beta1
kind: Machine

metadata:
  name: mgmt-worker-x7k2p
  namespace: openshift-machine-api

spec:
  providerSpec:
    value:
      apiVersion: baremetal.cluster.k8s.io/v1alpha1
      kind: BareMetalMachineProviderSpec

      hostSelector: {}

      image:
        url: "<URL_DA_IMAGEM_RHCOS>"
        checksum: "<URL_DO_CHECKSUM>"

      userData:
        name: worker-user-data-managed

status:
  phase: Running

  nodeRef:
    kind: Node
    name: worker-0
```

Esse exemplo omite campos adicionais gerenciados pelos controllers.

## 12.4. `providerSpec`

```yaml
providerSpec:
  value:
    kind: BareMetalMachineProviderSpec
```

Contém as informações específicas da infraestrutura Bare Metal.

Entre os parâmetros apresentados no exemplo oficial estão:

| Campo | Função |
|---|---|
| `hostSelector` | Critérios de seleção do host |
| `image.url` | Localização da imagem do sistema operacional |
| `image.checksum` | Referência de verificação da imagem |
| `userData.name` | Referência aos dados de inicialização |

## 12.5. `status.nodeRef`

```yaml
status:
  nodeRef:
    kind: Node
    name: worker-0
```

Estabelece a associação entre a `Machine` e o `Node` registrado no Kubernetes.

Para consultar:

```bash
oc get machine mgmt-worker-x7k2p \
  -n openshift-machine-api \
  -o jsonpath='{.status.nodeRef.name}{"\n"}'
```

Resultado ilustrativo:

```text
worker-0
```

Agora temos duas referências fundamentais:

```mermaid
flowchart LR

    BMH["BareMetalHost<br/>worker-0"]

    M["Machine<br/>mgmt-worker-x7k2p"]

    N["Node<br/>worker-0"]

    BMH -->|spec.consumerRef| M
    M -->|status.nodeRef| N
```

Essas referências permitem percorrer a infraestrutura desde o equipamento físico até o node Kubernetes.

---

# 13. Ciclo de vida de uma Machine

A documentação do OpenShift 4.22 apresenta as seguintes fases para uma `Machine`.

| Fase | Significado |
|---|---|
| `Provisioning` | Existe uma solicitação de criação, ainda sem instância identificada |
| `Provisioned` | A infraestrutura existe e possui identificação ou endereço |
| `Running` | A máquina ingressou como node e possui `nodeRef` |
| `Deleting` | Existe uma solicitação de exclusão |
| `Failed` | Ocorreu um problema considerado irrecuperável |

## 13.1. Fluxo normal

```mermaid
stateDiagram-v2

    [*] --> Provisioning

    Provisioning --> Provisioned
    Provisioned --> Running

    Provisioning --> Failed
    Provisioned --> Failed

    Running --> Deleting
    Failed --> Deleting

    Deleting --> [*]
```

## 13.2. Machine em Provisioning

```yaml
status:
  phase: Provisioning
```

A Machine foi solicitada, mas ainda não possui a infraestrutura necessária identificada conforme os critérios da Machine API.

Em Bare Metal, devemos verificar a disponibilidade de hosts físicos compatíveis e o progresso da camada Metal3.

## 13.3. Machine em Provisioned

```yaml
status:
  phase: Provisioned
```

A infraestrutura foi identificada e possui um provider ID ou endereço.

Entretanto, a Machine ainda não se tornou um Node.

Nessa etapa, `status.nodeRef` ainda não estará preenchido.

Isso direciona a investigação para operações como:

- Inicialização do RHCOS.
- Configuração de rede.
- Processamento do Ignition.
- Comunicação com a API.
- Registro do kubelet.
- Emissão e aprovação de CSR.

## 13.4. Machine em Running

```yaml
status:
  phase: Running

  nodeRef:
    name: worker-0
```

A documentação indica que o Ignition foi processado, a solicitação de certificado foi aprovada e a máquina se tornou um node.

Ainda precisamos verificar a condição atual do `Node`.

```bash
oc get node worker-0
```

Exemplo:

```text
NAME       STATUS   ROLES
worker-0   Ready    worker
```

Uma Machine pode ter alcançado a fase `Running` e, posteriormente, seu Node apresentar problemas operacionais.

---

# 14. MachineSet — Gerenciamento da quantidade de máquinas

O `MachineSet` mantém uma quantidade desejada de Machines de computação.

A documentação da Red Hat estabelece uma analogia bastante útil entre esses recursos.

| Workloads Kubernetes | Infraestrutura |
|---|---|
| ReplicaSet | MachineSet |
| Pod | Machine |
| Número desejado de Pods | Número desejado de Machines |

## 14.1. Exemplo do nosso ambiente

```mermaid
flowchart TB

    MS["MachineSet mgmt-worker<br/>replicas: 3"]

    M0[Machine A]
    M1[Machine B]
    M2[Machine C]

    H0[BareMetalHost worker-0]
    H1[BareMetalHost worker-1]
    H2[BareMetalHost worker-2]

    N0[Node worker-0]
    N1[Node worker-1]
    N2[Node worker-2]

    MS --> M0
    MS --> M1
    MS --> M2

    M0 --> H0
    M1 --> H1
    M2 --> H2

    M0 --> N0
    M1 --> N1
    M2 --> N2
```

## 14.2. Consultar MachineSets

```bash
oc get machinesets \
  -n openshift-machine-api
```

Exemplo ilustrativo:

```text
NAME                DESIRED   CURRENT   READY   AVAILABLE
mgmt-01-abc12-worker   3         3         3       3
```

## 14.3. Estrutura de um MachineSet Bare Metal

O exemplo abaixo é adaptado da estrutura oficial do OpenShift 4.22.

```yaml
apiVersion: machine.openshift.io/v1beta1
kind: MachineSet

metadata:
  name: mgmt-01-abc12-worker
  namespace: openshift-machine-api

  labels:
    machine.openshift.io/cluster-api-cluster: mgmt-01-abc12

spec:
  replicas: 3

  selector:
    matchLabels:
      machine.openshift.io/cluster-api-cluster: mgmt-01-abc12
      machine.openshift.io/cluster-api-machineset: mgmt-01-abc12-worker

  template:
    metadata:
      labels:
        machine.openshift.io/cluster-api-cluster: mgmt-01-abc12
        machine.openshift.io/cluster-api-machine-role: worker
        machine.openshift.io/cluster-api-machine-type: worker
        machine.openshift.io/cluster-api-machineset: mgmt-01-abc12-worker

    spec:
      metadata:
        labels:
          node-role.kubernetes.io/worker: ""

      providerSpec:
        value:
          apiVersion: baremetal.cluster.k8s.io/v1alpha1

          kind: BareMetalMachineProviderSpec

          hostSelector: {}

          image:
            url: "<URL_DA_IMAGEM_RHCOS>"
            checksum: "<URL_DO_CHECKSUM>"

          userData:
            name: worker-user-data-managed
```

Os valores de imagem e checksum precisam corresponder à infraestrutura real. A documentação orienta utilizar a imagem mais recente ao adicionar um novo MachineSet.

Para obter o identificador de infraestrutura do cluster:

```bash
oc get infrastructure cluster \
  -o jsonpath='{.status.infrastructureName}{"\n"}'
```

Exemplo:

```text
mgmt-01-abc12
```

## 14.4. `spec.replicas`

```yaml
replicas: 3
```

Representa a quantidade desejada de Machines.

Se o número de Machines estiver abaixo desse valor, o controller do MachineSet buscará criar novas Machines para atingir a quantidade configurada.

Em Bare Metal, a criação do objeto `Machine` depende da existência de infraestrutura física adequada para que o provisionamento seja concluído.

## 14.5. Diferença entre `selector` e `hostSelector`

Essa é uma distinção particularmente importante.

### Selector do MachineSet

```yaml
selector:
  matchLabels:
    machine.openshift.io/cluster-api-machineset: mgmt-01-abc12-worker
```

Determina quais Machines pertencem ao conjunto gerenciado pelo MachineSet.

### HostSelector do provider Bare Metal

```yaml
hostSelector: {}
```

Pertence à configuração específica do provedor Bare Metal e participa da seleção dos equipamentos físicos.

```mermaid
flowchart TB

    MS[MachineSet]

    SELECTOR[spec.selector]
    HOSTSELECTOR[providerSpec.hostSelector]

    MACHINES[Conjunto de Machines]
    HOSTS[Inventário de BareMetalHosts]

    MS --> SELECTOR
    MS --> HOSTSELECTOR

    SELECTOR --> MACHINES
    HOSTSELECTOR --> HOSTS
```

A documentação consultada apresenta o exemplo com `hostSelector: {}`. Os detalhes de critérios avançados de seleção e distribuição física deverão ser validados antes de utilizarmos essa configuração na aula de Failure Domains.

---

# 15. O que acontece quando aumentamos um MachineSet?

Considere o seguinte cenário.

Temos três workers instalados e um quarto servidor físico já registrado e disponível.

## 15.1. Estado inicial

| BareMetalHost | Estado | Consumer |
|---|---|---|
| worker-0 | provisioned | Machine A |
| worker-1 | provisioned | Machine B |
| worker-2 | provisioned | Machine C |
| worker-3 | available | — |

MachineSet:

```yaml
spec:
  replicas: 3
```

Queremos aumentar para quatro workers.

## 15.2. Alteração da quantidade desejada

O exemplo de operação seria:

```bash
oc scale machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  --replicas=4
```

> Esse comando é apresentado para compreender o fluxo de reconciliação. A execução real de expansão será tratada na próxima aula, incluindo os pré-requisitos do novo servidor.

## 15.3. Fluxo de reconciliação

```mermaid
sequenceDiagram

    participant ADM as Administrador
    participant MS as MachineSet Controller
    participant MC as Machine Controller
    participant BMH as BareMetalHost
    participant BMO as Bare Metal Operator
    participant I as Ironic
    participant BMC as iDRAC
    participant OS as RHCOS
    participant API as Kubernetes API

    ADM->>MS: Alterar replicas de 3 para 4

    MS->>MC: Criar nova Machine

    MC->>BMH: Associar host físico elegível

    BMO->>BMH: Observar estado desejado

    BMO->>I: Solicitar provisionamento

    I->>BMC: Operações Redfish e Virtual Media

    I->>OS: Provisionar RHCOS por meio do IPA

    OS->>API: Inicialização e registro do kubelet

    API-->>MC: Node registrado

    MC->>MC: Atualizar status.nodeRef e fase
```

Esse fluxo representa a relação funcional entre os recursos. A documentação consultada não detalha todas as operações internas do provider Bare Metal ou os mecanismos de sincronização entre controllers.

## 15.4. Acompanhando o progresso

Em uma sessão:

```bash
oc get machinesets \
  -n openshift-machine-api \
  -w
```

Em outra:

```bash
oc get machines \
  -n openshift-machine-api \
  -w
```

Em uma terceira:

```bash
oc get bmh \
  -n openshift-machine-api \
  -w
```

Finalmente:

```bash
oc get nodes -w
```

Esses quatro comandos permitem acompanhar diferentes níveis do mesmo processo.

| Recurso observado | Informação obtida |
|---|---|
| MachineSet | Quantidade desejada e disponível |
| Machine | Ciclo de vida da instância |
| BareMetalHost | Progresso do hardware |
| Node | Registro e disponibilidade no Kubernetes |

## 15.5. E se não existir um servidor físico disponível?

Considere:

```text
MachineSet replicas desejadas: 4
Servidores físicos existentes: 3
Servidores físicos disponíveis: 0
```

O aumento de `replicas` não cria capacidade física adicional.

O provisionamento da Machine adicional não poderá ser concluído enquanto não houver infraestrutura elegível disponível.

Essa é uma das diferenças mais importantes entre a expansão lógica de um MachineSet e a expansão real de um ambiente Bare Metal.

---

# 16. Escalabilidade automática baseada na quantidade de BareMetalHosts

A documentação do OpenShift 4.22 apresenta uma funcionalidade específica para ajustar automaticamente a quantidade de Machines ao inventário de hosts físicos disponíveis.

Ela utiliza a annotation:

```yaml
metal3.io/autoscale-to-hosts: "true"
```

Exemplo:

```bash
oc annotate machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  'metal3.io/autoscale-to-hosts=true'
```

Essa configuração altera o comportamento de escalabilidade do MachineSet e deve ser planejada antes de sua aplicação.

## 16.1. Funcionamento conceitual

```mermaid
flowchart LR

    H1[Hosts físicos disponíveis]

    H2[Novos BareMetalHosts]

    AUTO[autoscale-to-hosts]

    MS[MachineSet]

    M[Machines]

    H1 --> AUTO
    H2 --> AUTO
    AUTO --> MS
    MS --> M
```

A finalidade é ajustar a quantidade de Machines de acordo com a disponibilidade dos hosts físicos.

## 16.2. Diferença em relação ao Cluster Autoscaler

| Mecanismo | Base da decisão |
|---|---|
| MachineSet com replicas fixas | Quantidade definida pelo administrador |
| `metal3.io/autoscale-to-hosts` | Inventário de hosts físicos disponíveis |
| Cluster Autoscaler | Necessidades de capacidade do cluster, conforme políticas configuradas |

A documentação também destaca que um BareMetalHost já utilizado por uma Machine pode continuar sendo contabilizado pelo MachineSet original mesmo após determinadas alterações posteriores de labels ou seletores.

Isso exige cuidado ao reorganizar o inventário físico.

Para nosso laboratório, inicialmente utilizaremos o gerenciamento manual de replicas, facilitando a compreensão e o controle das operações.

---

# 17. O que acontece quando uma Machine é removida?

Esta é uma das operações que mais exige atenção em ambientes Bare Metal.

Considere:

```text
MachineSet replicas: 3

Machine A → worker-0
Machine B → worker-1
Machine C → worker-2
```

Se uma Machine gerenciada pelo MachineSet for removida, o MachineSet continuará desejando três Machines.

Consequentemente, poderá solicitar uma substituição.

## 17.1. Fluxo conceitual

```mermaid
flowchart TD

    DELETE[Solicitação de remoção da Machine]

    PHASE[Machine em Deleting]

    INFRA[Remoção da instância pelo provider]

    DEPROV[Desprovisionamento físico quando aplicável]

    NODE[Remoção do Node]

    MS{MachineSet ainda<br/>deseja esta capacidade?}

    NEW[Criar Machine de substituição]

    END[Concluir redução]

    DELETE --> PHASE
    PHASE --> INFRA
    INFRA --> DEPROV
    INFRA --> NODE

    NODE --> MS

    MS -->|Sim| NEW
    MS -->|Não| END
```

O comportamento efetivo depende da configuração do host, do gerenciamento da imagem, dos recursos envolvidos e de eventuais mecanismos de proteção do ciclo de vida.

## 17.2. Diferença entre as operações

| Operação | Intenção |
|---|---|
| Cordon do Node | Impedir novos agendamentos |
| Drain do Node | Evacuar workloads conforme as políticas aplicáveis |
| Alterar `BareMetalHost.spec.online` | Solicitar mudança de energia |
| Remover uma Machine | Retirar uma instância de infraestrutura |
| Reduzir um MachineSet | Reduzir a capacidade desejada |
| Remover um BareMetalHost | Retirar a representação de gerenciamento do equipamento |

Essas operações possuem consequências completamente diferentes.

> **Alerta crítico:** `oc delete machine` pode iniciar operações de remoção e desprovisionamento da infraestrutura física. Em um ambiente que executa máquinas virtuais, essa ação deve ser tratada como uma operação potencialmente destrutiva.

A sequência segura de remoção e substituição de servidores será aprofundada na próxima aula.

---

# 18. Como os servidores de control plane são gerenciados?

Esse assunto merece uma seção específica.

Até agora, concentramos os exemplos nos workers.

Entretanto, o Management Cluster também possui três servidores físicos de control plane.

## 18.1. Diferença entre masters e workers

A documentação da Machine API estabelece que Machines de control plane não podem ser administradas por MachineSets de computação.

A documentação específica de substituição de control plane Bare Metal no OpenShift 4.22 também informa que não existem MachineSets de computação responsáveis por esses servidores.

A arquitetura conceitual do nosso ambiente será:

```mermaid
flowchart TB

    subgraph CP["Control Plane"]
        CM0[Machine master-0]
        CM1[Machine master-1]
        CM2[Machine master-2]

        BH0[BareMetalHost master-0]
        BH1[BareMetalHost master-1]
        BH2[BareMetalHost master-2]

        CM0 --> BH0
        CM1 --> BH1
        CM2 --> BH2
    end

    subgraph WORKERS["Compute"]
        MS[MachineSet worker]

        WM0[Machine worker-0]
        WM1[Machine worker-1]
        WM2[Machine worker-2]

        WH0[BareMetalHost worker-0]
        WH1[BareMetalHost worker-1]
        WH2[BareMetalHost worker-2]

        MS --> WM0
        MS --> WM1
        MS --> WM2

        WM0 --> WH0
        WM1 --> WH1
        WM2 --> WH2
    end
```

## 18.2. Por que a substituição de um master exige maior cuidado?

Um servidor físico de control plane participa de funções críticas da plataforma.

Sua substituição precisa considerar:

- Disponibilidade da API.
- Integridade do etcd.
- Quórum do control plane.
- Estado das Machines remanescentes.
- Infraestrutura de gerenciamento Bare Metal.
- Disponibilidade dos componentes responsáveis pelo provisionamento.

Não devemos aplicar aos masters, indiscriminadamente, os mesmos procedimentos de expansão e substituição utilizados para workers.

A documentação oficial possui um procedimento específico para substituição de um control plane node Bare Metal.

---

# 19. Recursos adicionais gerenciados pelo Bare Metal Operator

No OpenShift 4.22, o gerenciamento do hardware pelo BMO também contempla recursos relacionados ao firmware e às configurações dos servidores.

## 19.1. Visão geral

| Recurso | Finalidade |
|---|---|
| `BareMetalHost` | Representação e gerenciamento do servidor |
| `HardwareData` | Informações de inventário físico |
| `HostFirmwareSettings` | Consulta e configuração de parâmetros de firmware |
| `FirmwareSchema` | Definição dos parâmetros aceitos pelo fabricante |
| `HostFirmwareComponents` | Gerenciamento de componentes de firmware |
| `HostUpdatePolicy` | Controle das atualizações permitidas após provisionamento |

## 19.2. HostFirmwareSettings

Quando o host chega ao estado disponível, o Ironic pode obter as configurações de firmware do equipamento e criar o recurso `HostFirmwareSettings`.

A documentação estabelece uma associação de um para um entre `BareMetalHost` e `HostFirmwareSettings`.

```mermaid
flowchart LR

    BMH[BareMetalHost]
    HFS[HostFirmwareSettings]
    FS[FirmwareSchema]
    BMC[BMC]
    BIOS[BIOS / Firmware]

    BMH --> HFS
    HFS --> FS
    HFS --> BMC
    BMC --> BIOS
```

Para consultar os recursos existentes:

```bash
oc get hostfirmwaresettings \
  -n openshift-machine-api
```

A disponibilidade dos dados e das operações depende das funcionalidades suportadas pelo hardware.

## 19.3. FirmwareSchema

Os parâmetros de BIOS e firmware variam entre fabricantes e modelos de servidor.

O recurso `FirmwareSchema` apresenta as configurações aceitas pelo equipamento.

A documentação informa que esse recurso é somente leitura.

Ao modificar configurações de firmware, os valores utilizados precisam respeitar o schema específico do fabricante.

## 19.4. HostUpdatePolicy

O `HostUpdatePolicy` permite controlar atualizações de configurações de firmware, BMC e BIOS após o provisionamento do servidor.

Segundo a documentação do OpenShift 4.22, o BMO desabilita essas atualizações em funcionamento por padrão.

### Relevância para o OpenShift Virtualization

Em um ambiente de virtualização, precisaremos garantir consistência entre os servidores físicos.

Entre os aspectos que deverão ser considerados futuramente estão:

- Configurações de processador.
- Recursos de virtualização assistida por hardware.
- Configurações de BIOS.
- Versões de firmware.
- Compatibilidade entre servidores.

A existência desses recursos no BMO oferece uma camada adicional de gerenciamento e inventário. A possibilidade de modificar cada parâmetro deve ser confirmada no schema e na documentação do hardware correspondente.

---

# 20. Como correlacionar BareMetalHost, Machine e Node na prática

Essa é uma das habilidades mais importantes da aula.

Imagine que recebemos um chamado informando que o servidor Kubernetes `worker-1` apresenta problemas.

Precisamos identificar:

- Qual Machine representa esse Node?
- Qual servidor físico está associado?
- Qual BMC devemos investigar?
- Qual é o estado observado do equipamento?

## 20.1. Passo 1 — Consultar os Nodes

```bash
oc get nodes -o wide
```

Exemplo:

```text
NAME       STATUS     INTERNAL-IP
worker-0   Ready      192.168.10.31
worker-1   NotReady   192.168.10.32
worker-2   Ready      192.168.10.33
```

## 20.2. Passo 2 — Identificar a Machine

```bash
oc get machines \
  -n openshift-machine-api \
  -o custom-columns='MACHINE:.metadata.name,PHASE:.status.phase,NODE:.status.nodeRef.name'
```

Exemplo:

```text
MACHINE              PHASE     NODE
mgmt-worker-x7k2p    Running   worker-0
mgmt-worker-r9m4q    Running   worker-1
mgmt-worker-z8t5s    Running   worker-2
```

Identificamos:

```text
Node:    worker-1
Machine: mgmt-worker-r9m4q
```

## 20.3. Passo 3 — Identificar o BareMetalHost

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,CONSUMER:.spec.consumerRef.name,STATE:.status.provisioning.state'
```

Exemplo:

```text
HOST       CONSUMER             STATE
worker-0   mgmt-worker-x7k2p    provisioned
worker-1   mgmt-worker-r9m4q    provisioned
worker-2   mgmt-worker-z8t5s    provisioned
```

## 20.4. Passo 4 — Verificar o estado físico

```bash
oc get bmh worker-1 \
  -n openshift-machine-api \
  -o yaml
```

Para obter apenas os campos mais relevantes:

```bash
oc get bmh worker-1 \
  -n openshift-machine-api \
  -o json | jq '{
    host: .metadata.name,
    bmc: .spec.bmc.address,
    desiredPower: .spec.online,
    observedPower: .status.poweredOn,
    operationalStatus: .status.operationalStatus,
    provisioningState: .status.provisioning.state,
    errorType: .status.errorType,
    errorMessage: .status.errorMessage
  }'
```

Exemplo ilustrativo:

```json
{
  "host": "worker-1",
  "bmc": "idrac-virtualmedia://192.168.100.32/redfish/v1/Systems/System.Embedded.1",
  "desiredPower": true,
  "observedPower": false,
  "operationalStatus": "error",
  "provisioningState": "provisioned",
  "errorType": "power management error",
  "errorMessage": "..."
}
```

Agora conhecemos o equipamento físico associado ao problema e a camada que requer investigação prioritária.

Os comandos com `custom-columns`, JSONPath e `jq` são exemplos de consultas construídas a partir dos campos documentados dos recursos. Os resultados apresentados são ilustrativos.

---

# 21. Troubleshooting por camada

Precisamos evitar o erro de analisar todas as falhas de infraestrutura como se fossem problemas do Kubernetes.

## 21.1. Principais erros do BareMetalHost

A documentação oficial descreve diferentes classes de erros no campo `status.errorType`.

| Error type | Interpretação |
|---|---|
| `registration error` | Falha ao conectar ou registrar o BMC |
| `provisioned registration error` | Falha ao registrar novamente um servidor já provisionado |
| `inspection error` | Falha na obtenção dos detalhes de hardware |
| `preparation error` | Falha na preparação ou limpeza |
| `provisioning error` | Falha no provisionamento ou desprovisionamento |
| `power management error` | Falha no controle de energia |
| `detach error` | Falha ao desvincular o host do gerenciamento |

Consulte todos os hosts simultaneamente.

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,STATUS:.status.operationalStatus,ERROR:.status.errorType,MESSAGE:.status.errorMessage'
```

Essa consulta ajuda a identificar problemas individuais ou generalizados.

## 21.2. Matriz de diagnóstico

| BareMetalHost | Machine | Node | Investigação prioritária |
|---|---|---|---|
| `available` | Ausente | Ausente | Host disponível e sem consumidor |
| `registering` | Provisioning | Ausente | BMC, credenciais, certificados e rede |
| `inspecting` | Provisioning | Ausente | Inspeção, mídia virtual e IPA |
| `preparing` | Provisioning | Ausente | Preparação do equipamento e discos |
| `provisioning` | Provisioning | Ausente | Imagem RHCOS, storage e provisionamento |
| `provisioned` | Provisioned | Ausente | Boot, Ignition, DNS, API e CSR |
| `provisioned` | Running | NotReady | RHCOS, kubelet, rede e disponibilidade física |
| `provisioned` | Running | Ready | Node operacional, sujeito às demais verificações |
| `deprovisioning` | Deleting | Variável | Remoção e limpeza do equipamento |

Essa matriz é uma orientação de diagnóstico baseada na relação entre os estados documentados. Ela não representa uma exigência de sincronização exata entre todos os controllers.

---

# 22. Cenários reais de falha

## 22.1. Cenário 1 — iDRAC indisponível, mas Node continua Ready

Considere:

```text
BareMetalHost:
  operationalStatus: error

Machine:
  phase: Running

Node:
  Ready: True
```

O servidor físico continua executando o RHCOS, mas o sistema de gerenciamento Out-of-Band apresenta problemas.

```mermaid
flowchart TB

    BMO[Bare Metal Operator]
    I[Ironic]
    BMC[iDRAC indisponível]

    SERVER[Servidor físico]
    OS[RHCOS]
    NODE[Node Ready]
    APP[Workloads]

    BMO --> I
    I -. Falha .-> BMC

    SERVER --> OS
    OS --> NODE
    NODE --> APP
```

A independência entre os caminhos de gerenciamento permite que essa situação ocorra.

### Impacto possível

- Workloads existentes podem continuar executando.
- Operações remotas de energia podem falhar.
- Inspeção de hardware pode ser prejudicada.
- Reprovisionamento pode ficar indisponível.
- Procedimentos de recuperação podem ser comprometidos.

Em um futuro servidor de virtualização, as VMs existentes poderão continuar executando enquanto o sistema operacional e seus recursos permanecerem disponíveis. A capacidade de gerenciamento e recuperação do hardware estará prejudicada.

---

## 22.2. Cenário 2 — Ironic indisponível

Imagine que o deployment `metal3` apresenta problemas.

```mermaid
flowchart TB

    BMO[Bare Metal Operator]
    IRONIC[Ironic indisponível]

    H1[Servidor físico 1]
    H2[Servidor físico 2]
    H3[Servidor físico 3]

    BMO -. Falha .-> IRONIC

    H1 --> N1[Node Ready]
    H2 --> N2[Node Ready]
    H3 --> N3[Node Ready]
```

As operações de provisionamento e gerenciamento físico dependentes do Ironic podem ser interrompidas.

A indisponibilidade desse serviço, isoladamente, não implica que os sistemas operacionais já instalados deixarão imediatamente de funcionar.

Esse é um efeito arquitetural decorrente da separação entre a camada de gerenciamento físico e a execução dos sistemas já provisionados.

### Diagnóstico inicial

```bash
oc get clusteroperator baremetal
```

```bash
oc get deployments \
  -n openshift-machine-api
```

```bash
oc get pods \
  -n openshift-machine-api \
  -o wide
```

Identifique o pod do `metal3`.

Para descobrir os nomes dos containers efetivamente presentes:

```bash
oc get pod <POD_METAL3> \
  -n openshift-machine-api \
  -o jsonpath='{.spec.containers[*].name}{"\n"}'
```

Consulte os logs do componente identificado:

```bash
oc logs \
  -n openshift-machine-api \
  <POD_METAL3> \
  -c <CONTAINER>
```

Essa abordagem permite utilizar os nomes reais implantados no cluster, evitando assumir nomes de containers que possam variar.

---

## 22.3. Cenário 3 — BareMetalHost provisioned, mas Node não aparece

```text
BareMetalHost: provisioned
Machine:      Provisioned
Node:         Ausente
```

Nesse cenário, o provisionador informou a gravação da imagem, mas a integração da máquina ao Kubernetes ainda não ocorreu.

A investigação deve avançar para:

1. Inicialização pelo disco correto.
2. Configuração do bond.
3. Endereço IP estático.
4. Gateway.
5. DNS.
6. Comunicação com a API.
7. Processamento do Ignition.
8. Inicialização do kubelet.
9. Solicitações de certificado.

Consulte:

```bash
oc get csr
```

A existência de uma CSR pendente deve ser investigada antes de qualquer aprovação.

O diagnóstico precisa confirmar a identidade da solicitação e sua relação com o servidor que está sendo provisionado.

---

## 22.4. Cenário 4 — MachineSet deseja quatro workers, mas existem apenas três

```text
MachineSet:

DESIRED   CURRENT   READY   AVAILABLE
4         4         3       3
```

Máquinas:

```text
Machine A   Running
Machine B   Running
Machine C   Running
Machine D   Provisioning
```

Hosts físicos:

```text
worker-0    provisioned
worker-1    provisioned
worker-2    provisioned
```

Uma hipótese prioritária é a ausência de hardware físico disponível para a nova Machine.

Outras possibilidades incluem critérios de seleção incompatíveis ou problemas de gerenciamento dos hosts.

O diagnóstico deve começar pelo inventário de `BareMetalHosts` e pelas informações da Machine pendente.

```bash
oc describe machine <MACHINE_PENDENTE> \
  -n openshift-machine-api
```

```bash
oc get bmh \
  -n openshift-machine-api
```

---

# 23. Relação com a futura arquitetura de OpenShift Virtualization e HCP

Essa é uma das razões pelas quais estamos estudando Bare Metal em profundidade antes de iniciar a Fase 3.

No ambiente final, teremos diferentes camadas de provisionamento.

```mermaid
flowchart TB

    subgraph PHYSICAL["Camada física — Management Cluster"]
        MS[MachineSet]
        M[Machine]
        BMH[BareMetalHost]
        HW[Servidor físico]
        NODE[Node físico OpenShift]

        MS --> M
        M --> BMH
        BMH --> HW
        HW --> NODE
    end

    subgraph VIRT["Camada de virtualização"]
        VIRT1[OpenShift Virtualization]
        VM1[VM worker Hosted Cluster A]
        VM2[VM worker Hosted Cluster B]
        VM3[VM worker Hosted Cluster C]

        VIRT1 --> VM1
        VIRT1 --> VM2
        VIRT1 --> VM3
    end

    NODE --> VIRT1

    subgraph GUEST["Hosted Clusters"]
        N1[Worker Cluster A]
        N2[Worker Cluster B]
        N3[Worker Cluster C]
    end

    VM1 --> N1
    VM2 --> N2
    VM3 --> N3
```

O diagrama representa a relação entre as camadas da arquitetura que estamos construindo ao longo do curso. O detalhamento dos controllers de virtualização e HyperShift será retomado nas respectivas fases.

## 23.1. Diferentes níveis de capacidade

| Necessidade | Camada de administração |
|---|---|
| Adicionar servidor físico | BareMetalHost e Machine API |
| Aumentar a quantidade de workers físicos | MachineSet do Management Cluster |
| Disponibilizar capacidade de virtualização | OpenShift Virtualization sobre os nodes físicos |
| Criar workers virtuais de um Hosted Cluster | NodePool e infraestrutura KubeVirt |

Considere que o Management Cluster possua seis servidores físicos de virtualização.

Um Hosted Cluster que necessite de novos workers virtuais poderá consumir a capacidade existente nesses servidores.

Quando a infraestrutura física deixar de possuir capacidade suficiente, será necessário considerar a expansão do Management Cluster.

Essa expansão poderá envolver um novo servidor físico, seu registro como `BareMetalHost` e seu provisionamento por meio da Machine API.

## 23.2. Impacto potencial da remoção de um servidor físico

Imagine um servidor físico executando:

```text
worker-0 do Management Cluster
│
├── VM worker-0 do Hosted Cluster A
├── VM worker-2 do Hosted Cluster A
├── VM worker-1 do Hosted Cluster B
├── VM worker-3 do Hosted Cluster C
└── Outros componentes da plataforma
```

Uma operação sobre a Machine física desse servidor possui potencial de afetar múltiplos Hosted Clusters.

A possibilidade de preservar as VMs por migração, evacuação ou recuperação dependerá das configurações de virtualização, armazenamento, rede e capacidade disponível.

Essas dependências serão aprofundadas durante a Fase 3.

---

# 24. Comparação consolidada com o OpenShift IPI VMware

| Característica | VMware vSphere | Bare Metal |
|---|---|---|
| Infraestrutura administrada | Máquinas virtuais | Servidores físicos |
| Interface de gerenciamento | vCenter | BMC e Ironic |
| Recurso Machine | Representa infraestrutura virtual | Representa infraestrutura física |
| MachineSet | Gerencia Machines | Gerencia Machines |
| BareMetalHost | Não utilizado nesse fluxo | Representa o equipamento físico |
| Inspeção de hardware | Gerenciamento da infraestrutura VMware | BMO, Ironic e inventário físico |
| Provisionamento | Criação de VM | Instalação direta do RHCOS |
| Gerenciamento de energia | API do vSphere | BMC |
| Seleção de infraestrutura | Recursos do ambiente virtual | Hardware físico elegível |
| Expansão | Capacidade virtual disponível | Servidores físicos disponíveis |
| Desprovisionamento | Remoção da infraestrutura virtual | Possível remoção da imagem e limpeza física |
| Falha de gerenciamento | Dependência de vCenter | Dependência de BMC e Metal3 |

A maior mudança de mentalidade para um administrador experiente em VMware é compreender que a abstração da Machine API continua existindo, enquanto suas operações passam a ter consequências diretas sobre equipamentos físicos.

---

# 25. Comandos essenciais para administração diária

A tabela abaixo reúne um conjunto de consultas que vale incorporar à rotina de administração.

| Objetivo | Comando |
|---|---|
| Verificar Cluster Baremetal Operator | `oc get co baremetal` |
| Verificar Machine API | `oc get co machine-api` |
| Listar BareMetalHosts | `oc get bmh -n openshift-machine-api` |
| Consultar detalhes do hardware | `oc get bmh <host> -n openshift-machine-api -o yaml` |
| Consultar eventos do host | `oc describe bmh <host> -n openshift-machine-api` |
| Listar Machines | `oc get machines -n openshift-machine-api` |
| Listar MachineSets | `oc get machinesets -n openshift-machine-api` |
| Consultar uma Machine | `oc describe machine <machine> -n openshift-machine-api` |
| Listar HardwareData | `oc get hardwaredata -n openshift-machine-api` |
| Consultar firmware | `oc get hostfirmwaresettings -n openshift-machine-api` |
| Consultar componentes Metal3 | `oc get pods -n openshift-machine-api -o wide` |
| Consultar Nodes | `oc get nodes -o wide` |
| Verificar CSRs | `oc get csr` |

Esses comandos são predominantemente de leitura e permitem investigar diferentes camadas sem iniciar operações de provisionamento ou alterações físicas.

---

# 26. Conhecimentos que você precisa dominar antes de avançar

Ao concluir o estudo desta aula, você deverá conseguir responder às seguintes questões.

### Arquitetura

- Qual é a diferença entre Cluster Baremetal Operator e Bare Metal Operator?
- Qual é a responsabilidade do Ironic?
- Onde os componentes Metal3 executam após o pivot?
- Por que os control plane nodes precisam de conectividade com a rede dos BMCs?

### Recursos Kubernetes

- Qual é a diferença entre BareMetalHost, Machine e Node?
- Como localizar a Machine associada a um servidor físico?
- Como localizar o Node associado a uma Machine?
- Qual é a finalidade do `consumerRef`?
- Qual é a finalidade do `nodeRef`?

### Provisionamento

- Qual é a diferença entre `available`, `provisioned` e `externally provisioned`?
- Qual é a diferença entre uma Machine `Provisioned` e `Running`?
- Por que um BareMetalHost provisionado pode não possuir um Node operacional?
- O que acontece quando aumentamos um MachineSet sem hardware disponível?

### Operação

- Qual é o impacto de uma indisponibilidade do Ironic?
- O que acontece quando um BMC fica inacessível?
- Quais são os riscos de remover uma Machine?
- Por que o gerenciamento dos masters exige procedimentos específicos?
- Como uma operação sobre um servidor físico pode afetar diferentes Hosted Clusters?

O principal conhecimento desta aula é a capacidade de percorrer toda a cadeia de gerenciamento e diagnosticar individualmente cada camada.

```mermaid
flowchart LR

    MS[MachineSet]
    M[Machine]
    BMH[BareMetalHost]
    BMO[BMO]
    I[Ironic]
    BMC[BMC]
    HW[Hardware]
    OS[RHCOS]
    N[Node]

    MS --> M
    M --> BMH
    BMH --> BMO
    BMO --> I
    I --> BMC
    BMC --> HW
    HW --> OS
    OS --> N
```

Essa será a base para a próxima aula, na qual aplicaremos esses conhecimentos às operações de expansão, remoção e substituição de servidores físicos do Management Cluster.

---

# Referências oficiais consultadas

**Red Hat OpenShift Container Platform 4.22**

### Cluster Baremetal Operator e Bare Metal Operator

- [Cluster Baremetal Operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-cluster_bare_metal_operator_capability)
- [Configuration using the Bare Metal Operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-bmo_config_using_bare_metal_operator_configure_bare_metal_post_installation)
- [Bare Metal Operator architecture](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-bmo_bare_metal_operator_architecture_configure_bare_metal_post_installation)

### BareMetalHost e gerenciamento de hardware

- [About the BareMetalHost resource](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-bmo_about_the_baremetalhost_resource_configure_bare_metal_post_installation)
- [The BareMetalHost spec](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-the_baremetalhost_spec)
- [The BareMetalHost status](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-the_baremetalhost_status)

### Ironic e provisionamento físico

- [Installation overview — Bare Metal IPI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites)
- [Redfish virtual media for Dell iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_dell_idrac)
- [Port access for the out-of-band management IP address](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_out_of_band_verify_bare_metal_ipi_prerequisites)

### Machine API e ciclo de vida das Machines

- [Machine API overview](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-machine_api_overview)
- [Machine phases](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-machine_about_phases)
- [The machine lifecycle](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-machine_about_lifecycle)
- [Sample YAML for a compute machine set custom resource on bare metal](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-machineset_yaml_baremetal)

### Expansão e gerenciamento pós-instalação

- [Adding worker nodes to installer-provisioned infrastructure clusters](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-post_install_adding_nodes_ipi)
- [Automatically scaling machines to the number of available bare-metal hosts](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-automatically_scaling_machines_to_available_bare_metal_hosts)
- [Removing bare-metal hosts from the provisioner node](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-removing_bare_metal_hosts_from_provisioner)
- [Replacing a bare-metal control plane node](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-ipi_install_replacing_a_bare_metal_control_plane_node)

---


