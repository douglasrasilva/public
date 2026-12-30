# Fase 1 — Arquitetura e fundamentos de Hosted Control Planes

## Aula 1 — Arquitetura completa de HCP sobre OpenShift Virtualization

> **Status da consulta à documentação**
>
> - **MCP:** `red-hat-documentation` ✅ Conectado e operacional.
> - **Ferramenta utilizada:** `redhat_docs_search`.
> - **Documentação:** Red Hat OpenShift Container Platform 4.22.
> - **MCE:** versão 2.17, conforme a matriz de compatibilidade consultada.
> - **Pesquisa web:** nenhuma.
>
> Nesta aula, utilizei os conteúdos retornados pela ferramenta de pesquisa do MCP. Os diagramas são representações didáticas elaboradas a partir desses conteúdos. Quando uma conclusão representar uma análise operacional da arquitetura, vou identificá-la como tal.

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

> **Limitação desta consulta:** os resultados recuperados não detalham suficientemente os fluxos internos de Konnectivity ou o mecanismo de espelhamento de Services. Esses comportamentos precisarão de consultas específicas ao MCP antes de apresentarmos diagramas de comunicação em nível de portas, endpoints e recursos intermediários.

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

Todas as referências abaixo foram identificadas pelo MCP `red-hat-documentation` e correspondem ao **OpenShift Container Platform 4.22**.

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
