# Fase 4 — HyperShift e provisionamento de Hosted Clusters

**Versões de referência — OpenShift Container Platform 4.22, OpenShift Virtualization 4.22 e Multicluster Engine 2.17**

---

## Objetivo da Fase 4

Após concluirmos o estudo da infraestrutura bare metal e do OpenShift Virtualization, iniciaremos a implantação da camada responsável por provisionar e administrar os Hosted Clusters.

Esta é a fase central do nosso treinamento.

Ao final, o objetivo é que você consiga, de maneira autônoma:

- Preparar um Management Cluster para Hosted Control Planes.
- Validar a compatibilidade entre as versões dos produtos.
- Instalar e configurar o Multicluster Engine (MCE).
- Validar o funcionamento do HyperShift Operator.
- Preparar os requisitos mínimos de networking e Load Balancing.
- Utilizar a CLI `hcp`.
- Provisionar Hosted Clusters utilizando CLI e YAML.
- Configurar os discos, recursos computacionais e redes dos workers virtuais.
- Acompanhar o provisionamento dos componentes.
- Administrar múltiplos NodePools.
- Expandir e reduzir a capacidade dos Hosted Clusters.
- Diagnosticar falhas de provisionamento.

Manteremos a abordagem adotada na Fase 3, concentrando a profundidade técnica nas operações que serão efetivamente necessárias para implantação e sustentação do ambiente.

Os assuntos arquiteturais já estudados na Fase 1 serão retomados somente quando necessários para compreender um procedimento ou diagnosticar uma falha.

---

<a name="indice"></a>

## Índice — Fase 4

| Aula | Conteúdo |
|---|---|
| 01 | [Pré-requisitos e compatibilidade de versões para Hosted Control Planes](#aula-01) |
| 02 | [Instalação e configuração do Multicluster Engine e HyperShift Operator](#aula-02) |
| 03 | [Preparação de DNS, wildcard routes, MetalLB e Load Balancing para HCP](#aula-03) |
| 04 | [Instalação da CLI hcp, autenticação, release images e preparação dos recursos](#aula-04) |
| 05 | [Provisionamento do primeiro Hosted Cluster KubeVirt utilizando a CLI hcp](#aula-05) |
| 06 | [Análise dos manifests HostedCluster e NodePool e provisionamento declarativo](#aula-06) |
| 07 | [Acompanhamento do provisionamento do Hosted Control Plane e dos workers RHCOS](#aula-07) |
| 08 | [Configuração de storage, redes e recursos computacionais dos NodePools](#aula-08) |
| 09 | [Administração de múltiplos NodePools, expansão, redução e distribuição dos workers](#aula-09) |
| 10 | [Acesso, validação pós-instalação e homologação dos Hosted Clusters](#aula-10) |
| 11 | [Troubleshooting do provisionamento e coleta de evidências do HyperShift](#aula-11) |

### Organização das aulas

| Bloco | Aulas | Resultado esperado |
|---|---|---|
| Preparação da plataforma | 01 a 04 | Management Cluster preparado para provisionar Hosted Clusters |
| Provisionamento | 05 a 07 | Primeiro Hosted Cluster operacional e processo de criação compreendido |
| Configuração e administração | 08 e 09 | Capacidade de administrar e dimensionar múltiplos NodePools |
| Homologação e diagnóstico | 10 e 11 | Capacidade de validar e solucionar problemas de provisionamento |

### Limites do escopo desta fase

Para evitar sobreposição de conteúdo e preservar o orçamento das próximas etapas, os seguintes assuntos serão aprofundados posteriormente.

| Assunto | Fase |
|---|---|
| Fluxos completos de comunicação entre control plane e workers | Fase 5 |
| Arquitetura avançada de DNS, Ingress e Load Balancing | Fase 5 |
| Serviços espelhados e comunicação entre clusters | Fase 5 |
| Monitoramento e observabilidade da plataforma | Fase 6 |
| Troubleshooting de incidentes em produção | Fase 6 |
| Falhas físicas e recuperação dos workers | Fase 6 |
| Atualização do Management Cluster, MCE e Hosted Clusters | Fase 7 |
| Backup, restore e Disaster Recovery | Fase 7 |

Na Fase 4, networking e troubleshooting serão abordados com a profundidade necessária para realizar o provisionamento e validar o funcionamento inicial da arquitetura.

---

<a name="aula-01"></a>

## Aula 01 — Pré-requisitos e compatibilidade de versões para Hosted Control Planes

[↑ Voltar ao índice](#indice)

---

## 1. Objetivo da aula

Antes de instalar o Multicluster Engine e iniciar o provisionamento de Hosted Clusters, precisamos confirmar que a arquitetura planejada possui uma combinação suportada de produtos, versões, recursos computacionais, armazenamento e networking.

Diferentemente de uma instalação tradicional do OpenShift sobre VMware, estamos trabalhando com diversos componentes que possuem ciclos de vida e políticas de compatibilidade próprios.

Entre eles:

- OpenShift Container Platform.
- OpenShift Virtualization.
- Multicluster Engine.
- HyperShift Operator.
- Control Plane Operator.
- CLI `hcp`.
- Hosted Clusters.
- NodePools.

Uma combinação inadequada pode permitir que alguns componentes sejam instalados e, ainda assim, resultar em uma arquitetura sem suporte ou em limitações durante o provisionamento e as atualizações.

Ao final desta aula, teremos uma matriz de compatibilidade e um checklist de preparação para iniciar a instalação do MCE.

---

## 2. Arquitetura de referência da Fase 4

Vamos manter a infraestrutura que construímos durante as fases anteriores.

### 2.1. Management Cluster

| Característica | Configuração planejada |
|---|---|
| Nome | `mgmt-01` |
| Base Domain | `example.com` |
| Plataforma | Bare Metal |
| Método de instalação | IPI |
| OpenShift Container Platform | 4.22 |
| OpenShift Virtualization | 4.22 |
| Multicluster Engine | 2.17 |
| Arquitetura de CPU | x86_64 |
| Control Plane Nodes | 3 |
| Infra Nodes | 3 |
| Workers físicos de virtualização | 6 |
| Failure Domains | 3 racks |
| CNI | OVN-Kubernetes |
| Storage das VMs | Preferencialmente RWX Block |
| Load Balancing | MetalLB |
| Networking adicional | NMState, Multus, bridges e VLANs conforme necessidade |

### 2.2. Hosted Clusters planejados

| Hosted Cluster | Finalidade | Versão | Workers iniciais |
|---|---|---|---:|
| hc-prod-01 | Produção | 4.22 | 6 |
| hc-prod-02 | Produção | 4.22 | 6 |
| hc-hml-01 | Homologação | 4.22 | 3 |
| hc-dev-01 | Desenvolvimento | 4.22 | 3 |

A implantação começará com um Hosted Cluster de laboratório e três workers virtuais.

Somente após sua homologação avançaremos para os demais cenários.

### 2.3. Arquitetura lógica

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster — OpenShift 4.22"]

        subgraph MANAGEMENT["Gerenciamento"]
            MCE["Multicluster Engine 2.17"]
            HS["HyperShift Operator"]
            HCO["HyperConverged Operator"]
            KV["OpenShift Virtualization 4.22"]

            MCE --> HS
            HCO --> KV
        end

        subgraph HCP1["Hosted Control Plane — hc-prod-01"]
            CPO1["Control Plane Operator"]
            API1["kube-apiserver"]
            ETCD1["etcd"]

            CPO1 --> API1
            CPO1 --> ETCD1
        end

        subgraph HCP2["Hosted Control Plane — hc-dev-01"]
            CPO2["Control Plane Operator"]
            API2["kube-apiserver"]
            ETCD2["etcd"]

            CPO2 --> API2
            CPO2 --> ETCD2
        end

        HS --> HCP1
        HS --> HCP2

        subgraph COMPUTE["Workers virtuais KubeVirt"]
            VM1["Worker RHCOS<br/>hc-prod-01"]
            VM2["Worker RHCOS<br/>hc-prod-01"]
            VM3["Worker RHCOS<br/>hc-dev-01"]
        end

        KV --> COMPUTE

        API1 --- VM1
        API1 --- VM2
        API2 --- VM3

        STORAGE["Storage compartilhado"]
        LB["MetalLB"]
        NET["OVN-Kubernetes"]

        COMPUTE --- STORAGE
        COMPUTE --- NET

        LB --- HCP1
        LB --- HCP2
    end
```

O diagrama simplifica os recursos intermediários de provisionamento e os mecanismos de publicação de serviços.

A principal característica dessa arquitetura é a existência de um Management Cluster capaz de sustentar Hosted Clusters com ciclos de vida próprios.

---

## 3. Matriz oficial de compatibilidade de versões

Este é um dos pontos mais importantes desta aula.

A documentação do OpenShift Container Platform 4.22 apresenta uma matriz específica de suporte para Hosted Control Planes.

Precisamos avaliar três relações de compatibilidade separadamente.

```mermaid
flowchart LR
    OCP["Management Cluster<br/>OpenShift 4.22"]

    VIRT["OpenShift Virtualization<br/>4.22"]

    MCE["Multicluster Engine<br/>2.17"]

    HS["HyperShift Operator<br/>incluído no MCE"]

    HC["Hosted Clusters<br/>4.20, 4.21 ou 4.22"]

    OCP --> VIRT
    OCP --> MCE
    MCE --> HS
    HS --> HC

    style OCP fill:#dbeafe,stroke:#2563eb,color:#000
    style MCE fill:#fef3c7,stroke:#d97706,color:#000
    style HC fill:#dcfce7,stroke:#16a34a,color:#000
```

### 3.1. OpenShift Container Platform versus OpenShift Virtualization

A documentação do OpenShift Virtualization estabelece que cada versão minor da virtualização é suportada somente com a correspondente versão minor do OpenShift Container Platform.

| OpenShift Container Platform | OpenShift Virtualization | Compatibilidade |
|---|---|---|
| 4.20 | 4.20 | Compatível |
| 4.21 | 4.21 | Compatível |
| 4.22 | 4.22 | Compatível |
| 4.22 | 4.21 | Não corresponde à combinação suportada |
| 4.21 | 4.22 | Não corresponde à combinação suportada |

Para nosso projeto:

```text
OpenShift Container Platform 4.22
OpenShift Virtualization    4.22
```

A correspondência se refere à versão minor.

Os números de correção ou errata dos dois produtos não precisam ser numericamente idênticos apenas por esse requisito.

A documentação recomenda utilizar o canal `stable` e a aprovação `Automatic` para manter a compatibilidade durante o ciclo de atualização.

---

### 3.2. Management Cluster versus Multicluster Engine

A matriz oficial de Hosted Control Planes do OpenShift 4.22 apresenta as seguintes combinações.

| Multicluster Engine | Versões suportadas do Management Cluster |
|---|---|
| 2.6 | 4.14 e 4.16 |
| 2.7 | 4.16 |
| 2.8 | 4.16 e 4.18 |
| 2.9 | 4.18 até 4.19 |
| 2.10 | 4.18 até 4.20 |
| 2.11 | 4.19 até 4.21 |
| **2.17** | **4.20 até 4.22** |

As versões anteriores foram incluídas exclusivamente para demonstrar as relações de compatibilidade apresentadas na documentação 4.22.

Para nosso Management Cluster 4.22, a versão indicada pela matriz é:

**Multicluster Engine 2.17.**

Esse detalhe merece atenção especial porque a sequência de versões apresentada na matriz passa de MCE 2.11 para MCE 2.17.

Não devemos inferir que a próxima versão compatível seria 2.12 apenas seguindo a sequência numérica.

A referência correta para este treinamento será a matriz oficial do OpenShift 4.22.

### 3.3. Multicluster Engine versus versões dos Hosted Clusters

O MCE inclui uma distribuição suportada do HyperShift Operator.

A versão desse HyperShift Operator determina quais versões de Hosted Clusters podem ser provisionadas.

A tabela abaixo apresenta o subconjunto mais relevante da matriz oficial.

| Versão do Hosted Cluster | MCE 2.10 | MCE 2.11 | MCE 2.17 |
|---|---:|---:|---:|
| 4.18 | Sim | Não | Não |
| 4.19 | Sim | Sim | Não |
| 4.20 | Sim | Sim | Sim |
| 4.21 | Não | Sim | Sim |
| 4.22 | Não | Não | Sim |

Portanto, para a combinação planejada:

```text
Management Cluster:        OCP 4.22
OpenShift Virtualization:  4.22
Multicluster Engine:       2.17
HyperShift Operator:       Distribuído pelo MCE 2.17
```

As versões de Hosted Clusters apresentadas como suportadas pelo HyperShift dessa distribuição são:

- OpenShift 4.20.
- OpenShift 4.21.
- OpenShift 4.22.

A matriz também alerta que o suporte de gerenciamento do MCE alcança no máximo duas versões anteriores à versão atual de referência. O ciclo de suporte individual de cada release continua precisando ser observado.

---

## 4. Management Cluster e Hosted Clusters precisam ter a mesma versão?

Não.

A documentação de Hosted Control Planes estabelece que não existe uma relação direta obrigatória de igualdade entre a versão do Management Cluster e a versão dos Hosted Clusters.

A compatibilidade é determinada principalmente pela versão do HyperShift Operator fornecida pelo MCE e pelos requisitos da plataforma.

Isso permite uma arquitetura semelhante à seguinte.

```mermaid
flowchart TB
    MGMT["Management Cluster<br/>OCP 4.22 + Virtualization 4.22"]

    MCE["MCE 2.17"]
    HS["HyperShift Operator"]

    HC1["Hosted Cluster A<br/>OCP 4.20"]
    HC2["Hosted Cluster B<br/>OCP 4.21"]
    HC3["Hosted Cluster C<br/>OCP 4.22"]

    MGMT --> MCE
    MCE --> HS

    HS --> HC1
    HS --> HC2
    HS --> HC3

    style HC1 fill:#dbeafe,stroke:#2563eb,color:#000
    style HC2 fill:#fef3c7,stroke:#d97706,color:#000
    style HC3 fill:#dcfce7,stroke:#16a34a,color:#000
```

### 4.1. Exemplo de utilização em produção

Imagine uma empresa que administra três ambientes.

| Cluster | Versão | Justificativa |
|---|---|---|
| hc-prod-01 | 4.20 | Aplicações ainda em processo de homologação de versões mais recentes |
| hc-hml-01 | 4.21 | Ambiente de transição |
| hc-dev-01 | 4.22 | Validação de funcionalidades mais recentes |

Essa possibilidade permite administrar ciclos independentes de evolução dos clusters consumidores, respeitando a matriz de suporte e o ciclo de vida das versões.

### 4.2. Implicação para upgrades

Quando estivermos planejando a atualização do Management Cluster ou do MCE, precisaremos verificar se todos os Hosted Clusters existentes permanecem suportados pela versão de destino.

Uma atualização da infraestrutura compartilhada pode alterar a janela de versões suportadas pelo HyperShift Operator.

Por isso, na Fase 7, estudaremos a sequência de atualização considerando simultaneamente:

- Management Cluster.
- OpenShift Virtualization.
- MCE.
- HyperShift Operator.
- Hosted Clusters.
- NodePools.

---

## 5. Como o HyperShift administra diferentes versões do OpenShift

Na Fase 1, estudamos a diferença entre o HyperShift Operator e o Control Plane Operator.

Agora precisamos relacionar essa arquitetura à compatibilidade de versões.

### 5.1. HyperShift Operator

O HyperShift Operator administra o ciclo de vida dos Hosted Clusters representados pelos recursos da API `hypershift.openshift.io`.

Para um Management Cluster de produção, a documentação estabelece a utilização do MCE, que inclui um build suportado do HyperShift Operator.

Esse Operator possui conhecimento das versões que consegue provisionar e administrar.

### 5.2. Control Plane Operator

O Control Plane Operator é distribuído como parte do payload de cada release do OpenShift Container Platform.

Essa arquitetura permite que diferentes Hosted Clusters utilizem componentes de control plane correspondentes às suas releases.

```mermaid
flowchart TB
    HS["HyperShift Operator<br/>Distribuído pelo MCE"]

    R1["Release Image 4.20"]
    R2["Release Image 4.21"]
    R3["Release Image 4.22"]

    subgraph HC1["Hosted Cluster A"]
        CPO1["Control Plane Operator<br/>Release 4.20"]
        CP1["Componentes OCP 4.20"]
        CPO1 --> CP1
    end

    subgraph HC2["Hosted Cluster B"]
        CPO2["Control Plane Operator<br/>Release 4.21"]
        CP2["Componentes OCP 4.21"]
        CPO2 --> CP2
    end

    subgraph HC3["Hosted Cluster C"]
        CPO3["Control Plane Operator<br/>Release 4.22"]
        CP3["Componentes OCP 4.22"]
        CPO3 --> CP3
    end

    HS --> HC1
    HS --> HC2
    HS --> HC3

    R1 --> CPO1
    R2 --> CPO2
    R3 --> CPO3
```

### 5.3. Responsabilidade de versionamento

| Componente | Origem da versão |
|---|---|
| Management Cluster | Release instalada do OpenShift |
| OpenShift Virtualization | Operator compatível com o Management Cluster |
| Multicluster Engine | Versão instalada pelo catálogo de Operators |
| HyperShift Operator | Build distribuído pelo MCE |
| Control Plane Operator | Payload da release do OpenShift correspondente |
| Hosted Cluster | Release selecionada durante o provisionamento |
| CLI `hcp` | Distribuição disponibilizada pelo MCE |
| NodePool | Configuração de release dos workers, respeitando a compatibilidade aplicável |

A documentação consultada não estabelece, nessa matriz, um único número independente de versão do HyperShift Operator que devamos instalar manualmente para o MCE 2.17.

Para nossa implantação, utilizaremos o componente fornecido e administrado pelo MCE.

---

## 6. Como verificar as versões suportadas pelo HyperShift instalado

Além da matriz de documentação, o próprio HyperShift Operator disponibiliza informações de compatibilidade no Management Cluster.

Ele cria um ConfigMap chamado:

```text
supported-versions
```

No namespace:

```text
hypershift
```

### 6.1. Consultando o ConfigMap

Após a instalação do MCE e a disponibilização do HyperShift Operator:

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o yaml
```

A estrutura documentada é semelhante à seguinte.

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: supported-versions
  namespace: hypershift

  labels:
    hypershift.openshift.io/supported-versions: "true"

data:
  supported-versions: '{"versions":["4.22"]}'
```

O conteúdo apresentado é um exemplo da estrutura do ConfigMap. A lista efetiva deve ser consultada no ambiente instalado.

### 6.2. Listando somente as versões

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o json | jq -r '
    .data["supported-versions"]
    | fromjson
    | .versions[]
  '
```

Esse comando:

1. Recupera o ConfigMap.
2. Seleciona a chave `supported-versions`.
3. Converte o conteúdo armazenado como string JSON.
4. Exibe individualmente as versões informadas.

### 6.3. Como utilizar essa informação operacionalmente

Antes de provisionar uma nova release, recomendo utilizar três verificações.

| Verificação | Pergunta respondida |
|---|---|
| Matriz oficial de suporte | A combinação de produtos e versões é suportada? |
| ConfigMap `supported-versions` | O HyperShift instalado anuncia suporte à versão pretendida? |
| Release selecionada | A imagem correspondente está disponível e acessível? |

A existência de uma versão no ConfigMap não substitui a avaliação do ciclo de vida e da matriz de suporte do produto.

### 6.4. Versão da CLI hcp

A documentação informa que a CLI pode ser obtida por meio do Multicluster Engine.

Após sua instalação:

```bash
hcp version
```

O comando apresenta informações relacionadas à versão do OpenShift suportada pela CLI considerando o kubeconfig utilizado.

Na Aula 04, realizaremos a instalação e a validação completa dessa ferramenta.

---

## 7. Preciso instalar o Red Hat Advanced Cluster Management?

**Não é obrigatório instalar o RHACM completo para utilizar Hosted Control Planes.**

A documentação oficial estabelece que o Multicluster Engine é parte integrante do Red Hat Advanced Cluster Management e está habilitado por padrão quando o RHACM é utilizado.

Também é possível utilizar o MCE independentemente para o gerenciamento de Hosted Control Planes.

### 7.1. Opção A — MCE independente

```mermaid
flowchart TB
    OCP["Management Cluster"]
    MCE["Multicluster Engine"]
    HS["HyperShift Operator"]

    HC1["Hosted Cluster 01"]
    HC2["Hosted Cluster 02"]

    OCP --> MCE
    MCE --> HS
    HS --> HC1
    HS --> HC2
```

### 7.2. Opção B — RHACM com MCE integrado

```mermaid
flowchart TB
    OCP["Management Cluster"]

    subgraph ACM["Red Hat Advanced Cluster Management"]
        MCE["Multicluster Engine"]
        HS["HyperShift Operator"]
        GOV["Governança e políticas"]
        OTHER["Demais recursos de gerenciamento"]

        MCE --> HS
    end

    HC1["Hosted Cluster 01"]
    HC2["Hosted Cluster 02"]

    OCP --> ACM

    HS --> HC1
    HS --> HC2
```

### 7.3. Recomendação para nosso treinamento

Como o objetivo principal é compreender a implantação e a sustentação de HCP, proponho iniciar utilizando o MCE independente.

Isso permite estudar diretamente:

- Instalação do MCE.
- Componentes gerenciados.
- Disponibilização do HyperShift.
- Provisionamento de Hosted Clusters.
- Gerenciamento dos recursos de infraestrutura.

Como você já possui experiência com ACM, posteriormente poderá relacionar esse modelo ao gerenciamento integrado de uma infraestrutura corporativa.

Se o ambiente de produção já possuir RHACM, devemos avaliar a instalação existente e a versão do MCE integrado antes de decidir qualquer instalação adicional.

---

## 8. Compatibilidade da plataforma e da arquitetura de hardware

A matriz oficial também estabelece restrições relacionadas à infraestrutura utilizada.

### 8.1. Management Cluster

Um Management Cluster de produção pode utilizar uma versão suportada do OpenShift compatível com o MCE.

Entretanto, existem requisitos específicos para nossa plataforma.

| Característica | Requisito ou decisão |
|---|---|
| Single Node OpenShift como Management Cluster | Não suportado pela matriz de HCP |
| Management Cluster on-premises bare metal | Requisito do cenário KubeVirt estudado |
| OpenShift Virtualization | Instalado e operacional |
| OVN-Kubernetes | CNI padrão exigido |
| Storage compartilhado | Necessário para a mobilidade planejada dos workers |
| Arquitetura do laboratório | x86_64 |

### 8.2. Arquiteturas de CPU suportadas para HCP sobre OpenShift Virtualization

A matriz 4.22 apresenta as seguintes combinações.

| Control Plane | Compute Nodes | Suporte apresentado na matriz |
|---|---|---|
| x86_64 | x86_64 | Inclui OCP 4.22 |
| s390x | s390x | OCP 4.22 |

Nosso projeto utilizará x86_64 para ambos.

Não devemos inferir que todas as combinações multiarchitecture suportadas por outras plataformas do HyperShift também estejam disponíveis para KubeVirt.

### 8.3. Um Hosted Cluster pode utilizar múltiplas plataformas?

A matriz estabelece que um Hosted Cluster suporta uma única plataforma de infraestrutura.

Portanto, podemos ter:

```mermaid
flowchart TB
    HC["Hosted Cluster<br/>KubeVirt"]

    NP1["NodePool geral"]
    NP2["NodePool memória"]
    NP3["NodePool CPU"]

    HC --> NP1
    HC --> NP2
    HC --> NP3

    NP1 --> K1["VMs KubeVirt"]
    NP2 --> K2["VMs KubeVirt"]
    NP3 --> K3["VMs KubeVirt"]
```

Entretanto, não podemos projetar um mesmo Hosted Cluster com NodePools pertencentes a diferentes plataformas, como KubeVirt, AWS e Agent Bare Metal.

Esse requisito deve ser considerado no desenho de clusters especializados.

---

## 9. Pré-requisitos de capacidade computacional

A infraestrutura que hospeda Hosted Clusters precisa acomodar simultaneamente dois conjuntos de workloads.

### 9.1. Componentes de gerenciamento e control plane

- Multicluster Engine.
- HyperShift Operator.
- Control Plane Operators.
- API Servers dos Hosted Clusters.
- Instâncias de etcd.
- Controllers e schedulers.
- Componentes de autenticação.
- Serviços de conectividade.
- Componentes auxiliares.

### 9.2. Workloads de virtualização

- Workers RHCOS.
- Pods virt-launcher.
- Overhead de virtualização.
- Componentes do CDI.
- Recursos temporários de importação.
- Recursos temporários de Live Migration.

```mermaid
flowchart TB
    CAP["Capacidade física do Management Cluster"]

    BASE["OpenShift e serviços básicos"]
    VIRT["OpenShift Virtualization"]
    MCE["MCE e HyperShift"]
    HCP["Control planes hospedados"]
    VM["Workers virtuais"]
    RES["Reserva de contingência"]

    CAP --> BASE
    CAP --> VIRT
    CAP --> MCE
    CAP --> HCP
    CAP --> VM
    CAP --> RES
```

### 9.3. Aplicação ao nosso laboratório

Conforme o dimensionamento utilizado na Fase 3, consideraremos inicialmente:

| Recurso | Por worker virtual |
|---|---:|
| vCPU | 8 |
| Memória | 32 GiB |
| Root disk | 120 GiB |

Para o primeiro Hosted Cluster de três workers:

| Recurso | Total solicitado logicamente |
|---|---:|
| vCPUs | 24 |
| Memória guest | 96 GiB |
| Root disks | 360 GiB |

Ainda devemos acrescentar:

- Overhead das VMs.
- Recursos do Hosted Control Plane.
- Armazenamento do etcd.
- Recursos auxiliares.
- Capacidade de contingência.

Esses valores são premissas do laboratório e não representam uma configuração mínima oficial para todos os Hosted Clusters.

### 9.4. Validação inicial

```bash
oc get nodes \
  -L topology.kubernetes.io/zone \
  -L workload-profile
```

```bash
oc adm top nodes
```

```bash
oc get nodes \
  -o custom-columns='NODE:.metadata.name,CPU:.status.allocatable.cpu,MEMORY:.status.allocatable.memory'
```

Uma das atividades posteriores será comparar os recursos efetivamente solicitados pelos componentes do primeiro Hosted Cluster com o dimensionamento planejado.

Isso permitirá construir uma referência realista para a expansão da plataforma.

---

## 10. Pré-requisitos de armazenamento

Na Fase 3, estudamos detalhadamente o funcionamento de storage para virtualização.

Agora precisamos transformar esse conhecimento em decisões específicas de provisionamento de Hosted Clusters.

### 10.1. Os três consumidores de armazenamento

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        ETCD["etcd do Hosted Cluster"]
        ROOT["Root disks dos workers RHCOS"]
        CSI["KubeVirt CSI<br/>Volumes das aplicações"]

        SC1["storage-etcd"]
        SC2["storage-virt"]
        SC3["storage-hcp-apps"]

        ETCD --> SC1
        ROOT --> SC2
        CSI --> SC3
    end

    SC1 --> BACKEND["Infraestrutura de armazenamento"]
    SC2 --> BACKEND
    SC3 --> BACKEND
```

A documentação estabelece que, quando não são fornecidas configurações avançadas, a StorageClass padrão é utilizada para essas finalidades.

Para produção, considero preferível definir explicitamente quais classes serão utilizadas.

### 10.2. StorageClass padrão do Management Cluster

Verifique:

```bash
oc get sc
```

Para identificar a classe padrão:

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

O Management Cluster deve possuir uma StorageClass padrão.

A existência exclusiva de uma `virt-default` não comprova o cumprimento desse requisito específico de HCP.

### 10.3. Armazenamento dos workers RHCOS

Para os root disks das VMs:

```yaml
accessModes:
  - ReadWriteMany

volumeMode: Block
```

A combinação é preferencial para nosso projeto devido à relação entre desempenho e Live Migration.

O parâmetro correspondente da CLI é:

```bash
--root-volume-storage-class=storage-virt
```

### 10.4. Armazenamento das aplicações

O KubeVirt CSI permite mapear StorageClasses do Management Cluster para StorageClasses disponibilizadas dentro do Hosted Cluster.

Exemplo:

```bash
--infra-storage-class-mapping=storage-hcp-apps/storage-prod
```

A classe de infraestrutura utilizada para esse mapeamento deve possuir capacidade RWX.

Isso permite preservar a possibilidade de migração dos workers virtuais mesmo quando eles possuem discos adicionais vinculados às aplicações.

### 10.5. Armazenamento do etcd

O etcd representa uma dependência particularmente crítica.

A documentação específica de HCP recomenda dedicar dispositivos de armazenamento rápidos às instâncias de etcd dos Hosted Control Planes executadas em cada node de control plane.

Também apresenta a possibilidade de utilizar uma StorageClass local configurada com LVM.

O parâmetro correspondente é:

```bash
--etcd-storage-class=storage-etcd
```

Os requisitos desse armazenamento precisam ser avaliados separadamente daqueles utilizados pelos discos das VMs.

| Característica | Discos das VMs | etcd dos Hosted Clusters |
|---|---|---|
| Prioridade | Desempenho e mobilidade | Latência e estabilidade |
| RWX | Requisito para Live Migration compartilhada | Não decorre do requisito de migração das VMs |
| Clonagem | Importante para provisionamento | Não é a finalidade principal |
| Impacto de indisponibilidade | Worker virtual | Control plane do Hosted Cluster |
| Crescimento | Quantidade de workers | Quantidade de Hosted Clusters e dados do etcd |

### 10.6. Validação operacional

```bash
oc get storageprofile

oc get volumesnapshotclass

oc get pvc -A
```

Verifique se o ambiente foi homologado para:

- Provisionamento dinâmico.
- RWX Block.
- Importação de imagens.
- Smart cloning, quando utilizar cache.
- Live Migration.
- Latência adequada para os volumes de etcd.

As configurações definitivas das classes permanecerão como decisão de projeto até conhecermos o backend de armazenamento efetivamente utilizado.

---

## 11. Pré-requisitos de networking

A documentação estabelece que o Management Cluster utilizado para esse cenário precisa possuir OVN-Kubernetes como CNI padrão.

### 11.1. Validando o CNI

```bash
oc get network.config.openshift.io cluster \
  -o jsonpath='{.status.networkType}{"\n"}'
```

Resultado esperado:

```text
OVNKubernetes
```

Para consultar a configuração completa das redes:

```bash
oc get network.config.openshift.io cluster \
  -o json | jq '{
    networkType: .status.networkType,
    clusterNetwork: .status.clusterNetwork,
    serviceNetwork: .status.serviceNetwork,
    clusterNetworkMTU: .status.clusterNetworkMTU
  }'
```

### 11.2. Redes do laboratório

Manteremos como referência inicial:

| Rede | CIDR |
|---|---|
| Management Machine Network | `192.168.10.0/24` |
| Management Cluster Network | `10.128.0.0/14` |
| Management Service Network | `172.30.0.0/16` |
| BMC | `192.168.100.0/24` |
| Rede adicional das VMs | `192.168.120.0/24` |
| Rede adicional de serviços | `192.168.130.0/24` |

As redes internas dos Hosted Clusters serão definidas durante o provisionamento, considerando os requisitos específicos de roteamento e conectividade.

Para o primeiro Hosted Cluster, utilizaremos preferencialmente a Pod Network padrão do Management Cluster para os workers KubeVirt.

### 11.3. Latência entre Management Cluster e Hosted Clusters

A matriz oficial de suporte estabelece uma latência máxima de **200 ms** entre o Management Cluster e os Hosted Clusters.

Essa orientação é particularmente relevante em implantações que utilizam infraestruturas fisicamente separadas.

No nosso cenário, os workers virtuais e os control planes estarão hospedados na mesma infraestrutura de Management Cluster.

Ainda assim, os 200 ms representam um limite documentado, e não uma meta de desempenho desejável para um ambiente local de produção.

---

## 12. MTU e desempenho de rede

Esse é um ponto que merece atenção antes de avançarmos para o provisionamento.

A documentação de pré-requisitos de HCP sobre OpenShift Virtualization 4.22 recomenda a utilização de MTU de 9000 ou superior para obter desempenho ideal.

Também informa que valores inferiores podem afetar a latência e o throughput dos Pods hospedados.

### 12.1. Por que o MTU é relevante nessa arquitetura?

Conforme estudamos na Aula 06 da Fase 3, podemos encontrar duas camadas de overlay.

```mermaid
flowchart TB
    APP["Pacote da aplicação"]

    OVN1["OVN-Kubernetes<br/>Hosted Cluster"]

    VM["Interface do worker RHCOS"]

    POD["virt-launcher"]

    OVN2["OVN-Kubernetes<br/>Management Cluster"]

    PHYSICAL["Rede física"]

    APP --> OVN1
    OVN1 --> VM
    VM --> POD
    POD --> OVN2
    OVN2 --> PHYSICAL
```

A infraestrutura precisa transportar os dados das aplicações juntamente com as informações adicionais introduzidas pelas camadas de virtualização e encapsulamento.

### 12.2. Orientações documentadas

| Configuração | Orientação |
|---|---|
| MTU de 9000 ou superior | Recomendação para desempenho ideal |
| MTU inferior a 9000 | Pode afetar latência e throughput |
| Multiqueue nos NodePools | Habilitar somente quando o MTU for 9000 ou superior |
| Alteração posterior de MTU | O procedimento específico alerta que essa alteração não pode ser realizada como tarefa de pós-instalação do cluster no cenário descrito |

### 12.3. Decisão para nosso projeto

Até a Fase 3 utilizamos MTU 1500 como referência didática.

Para o projeto definitivo de produção, minha recomendação é avaliar uma infraestrutura preparada para jumbo frames desde o planejamento inicial.

Isso inclui:

- Interfaces físicas.
- Bonds.
- Switches.
- Uplinks entre racks.
- Caminhos utilizados pela virtualização.
- Configuração do Management Cluster.
- Redes dos Hosted Clusters.

Não devemos simplesmente definir MTU 9000 em todas as interfaces lógicas. Os valores efetivos precisam considerar os encapsulamentos envolvidos.

> **Importante:** a documentação consultada recomenda MTU 9000 ou superior para desempenho ideal. Ela não estabelece que todo ambiente com MTU 1500 seja automaticamente uma combinação sem suporte.

Se o Management Cluster existente já utiliza MTU 1500, essa condição deve ser registrada e avaliada antes de habilitar funcionalidades dependentes de jumbo frames.

---

## 13. DNS e wildcard routes

O Management Cluster precisa estar preparado para publicar os endpoints necessários aos Hosted Clusters.

Um dos pré-requisitos explícitos da documentação é a habilitação de wildcard routes.

### 13.1. Configuração de DNS existente

No Management Cluster planejado, temos:

| Registro | Endereço IP |
|---|---|
| `api.mgmt-01.example.com` | 192.168.10.5 |
| `api-int.mgmt-01.example.com` | 192.168.10.5 |
| `*.apps.mgmt-01.example.com` | 192.168.10.6 |

Esses registros pertencem ao próprio Management Cluster.

Precisaremos definir também como os endpoints adicionais dos Hosted Clusters serão publicados.

### 13.2. Wildcard DNS versus wildcard routes

Esses dois conceitos precisam ser distinguidos.

| Componente | Responsabilidade |
|---|---|
| Wildcard DNS | Resolver nomes correspondentes a um domínio e seus subdomínios |
| Wildcard route | Permitir que o IngressController admita Routes com o comportamento wildcard |

Ter um registro DNS como:

```text
*.apps.mgmt-01.example.com
```

não comprova que o IngressController esteja configurado para admitir wildcard routes.

### 13.3. Consultando a configuração atual

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o json | jq '.spec.routeAdmission'
```

O estado desejado inclui:

```yaml
routeAdmission:
  wildcardPolicy: WildcardsAllowed
```

### 13.4. Configuração necessária

O procedimento documentado estabelece a configuração de `WildcardsAllowed` no IngressController padrão.

Uma forma de aplicar somente o campo necessário, preservando outras propriedades de `routeAdmission`, é:

```bash
oc patch ingresscontroller default \
  -n openshift-ingress-operator \
  --type=merge \
  -p '{
    "spec": {
      "routeAdmission": {
        "wildcardPolicy": "WildcardsAllowed"
      }
    }
  }'
```

Esse comando é uma adaptação do procedimento oficial utilizando merge patch.

Validação:

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o jsonpath='{.spec.routeAdmission.wildcardPolicy}{"\n"}'
```

Resultado esperado:

```text
WildcardsAllowed
```

> **Cuidado em produção:** essa configuração modifica a política de admissão do IngressController compartilhado. Analise previamente os requisitos de isolamento entre namespaces e os efeitos sobre outros consumidores dessa infraestrutura.

A implementação e os testes de resolução DNS serão realizados na Aula 03.

---

## 14. Load Balancing e MetalLB

A implantação de Hosted Control Planes sobre OpenShift Virtualization exige a preparação de um mecanismo de Load Balancing.

A documentação de implantação do cenário KubeVirt orienta configurar o MetalLB antes da criação do Hosted Cluster.

### 14.1. Por que precisamos de MetalLB?

Em uma instalação IPI sobre VMware ou em um ambiente de nuvem, determinados mecanismos de infraestrutura podem disponibilizar Load Balancers por meio de integrações específicas.

Em nosso Management Cluster bare metal, precisamos planejar como determinados Services serão disponibilizados por endereços IP acessíveis.

O MetalLB será utilizado para fornecer essa integração no cenário estudado.

```mermaid
flowchart TB
    CLIENT["Clientes e administradores"]
    DNS["DNS corporativo"]

    subgraph MGMT["Management Cluster"]

        METAL["MetalLB"]
        POOL["IPAddressPool"]

        SVC1["Service LoadBalancer<br/>Hosted Cluster 01"]
        SVC2["Service LoadBalancer<br/>Hosted Cluster 02"]

        HCP1["Hosted Control Plane 01"]
        HCP2["Hosted Control Plane 02"]

        POOL --> METAL

        METAL --> SVC1
        METAL --> SVC2

        SVC1 --> HCP1
        SVC2 --> HCP2
    end

    CLIENT --> DNS
    DNS -.-> SVC1
    DNS -.-> SVC2
```

O diagrama representa uma publicação utilizando Services do tipo LoadBalancer. A arquitetura exata dependerá da estratégia selecionada para cada endpoint.

### 14.2. Planejamento inicial de endereços

Como exemplo de laboratório, poderíamos reservar uma faixa da rede física de gerenciamento.

| Finalidade | Endereçamento ilustrativo |
|---|---|
| Gateway | 192.168.10.1 |
| DNS | 192.168.10.2 e 192.168.10.3 |
| API VIP Management | 192.168.10.5 |
| Ingress VIP Management | 192.168.10.6 |
| Nodes físicos | 192.168.10.11 até 192.168.10.36 |
| Faixa candidata para MetalLB | 192.168.10.200 até 192.168.10.229 |

Essa faixa representa uma proposta didática. Sua utilização depende da disponibilidade real dos endereços e do modelo de anúncio selecionado.

Antes de utilizá-la, precisaremos confirmar:

- Ausência de conflitos.
- Exclusão das faixas DHCP.
- Compatibilidade com a topologia de rede.
- Roteamento adequado.
- Acessibilidade pelos clientes e workers.
- Capacidade para provisionamento de novos Hosted Clusters.

Não assumiremos antecipadamente uma quantidade fixa de IPs por Hosted Cluster. Esse consumo depende da estratégia de publicação e das configurações selecionadas.

---

## 15. Requisitos de firewall e conectividade

A documentação específica de Hosted Control Planes sobre OpenShift Virtualization estabelece requisitos para a comunicação entre Management Cluster, control planes hospedados e workers.

### 15.1. Endpoints principais

```mermaid
flowchart LR
    subgraph WORKER["Worker KubeVirt"]
        IGNCLIENT["Inicialização RHCOS"]
        KUBELET["kubelet"]
        KON["Konnectivity Agent"]
    end

    subgraph MGMT["Hosted Control Plane"]
        IGN["Ignition Server"]
        API["Kubernetes API"]
        OAUTH["OAuth Server"]
        KONS["Konnectivity"]
    end

    IGNCLIENT --> IGN
    KUBELET --> API
    KON --> API
    KON -.-> KONS

    USER["Administrador"] --> API
    USER --> OAUTH
```

### 15.2. Matriz inicial de comunicação

| Origem | Destino | Porta ou requisito |
|---|---|---|
| Workers RHCOS | Kubernetes API | TCP 6443 por padrão ou porta publicada |
| Konnectivity Agent | Endereço da API | Saída TCP 6443 por padrão |
| Clientes administrativos | Endpoint da API | Porta configurada para publicação |
| Nodes durante inicialização | Ignition Server | Porta correspondente à estratégia utilizada |
| Clientes de autenticação | OAuth Server | Porta correspondente à estratégia utilizada |
| Clientes e workers | IPs publicados pelo MetalLB | Acesso permitido conforme serviços |
| Aplicações | Serviços externos necessários | Conforme os requisitos dos workloads |

Quando utilizarmos a estratégia de publicação por NodePort, precisaremos liberar as portas efetivamente atribuídas aos respectivos Services.

A documentação também orienta considerar:

- Se o endereço da API é interno ou externo.
- A origem das sub-redes dos workloads.
- As regras para o intervalo utilizado pelos Load Balancers.
- Alterações na porta padrão da API.

### 15.3. Cuidados com o Konnectivity

O Konnectivity Agent estabelece uma conexão de saída que permite a comunicação bidirecional necessária ao funcionamento do Hosted Cluster.

Uma falha nessa comunicação pode comprometer determinadas operações administrativas e fluxos entre o control plane e os workers.

Na Fase 5, estudaremos detalhadamente esse comportamento utilizando os fluxos de:

```bash
oc logs
oc exec
oc port-forward
```

Nesta etapa, o objetivo é garantir que a arquitetura de firewall permita estabelecer as conexões necessárias desde o início do provisionamento.

---

## 16. Pull secrets, registries e release images

Para criar Hosted Clusters, precisamos garantir que os componentes envolvidos consigam acessar as imagens correspondentes às releases do OpenShift.

A documentação estabelece como pré-requisito um pull secret válido para:

```text
quay.io/openshift-release-dev
```

### 16.1. Consumidores de imagens

```mermaid
flowchart TB
    REG["Registries de imagens"]

    RELEASE["OpenShift Release Image"]
    VIRT["Imagens de virtualização"]
    OPERATORS["Imagens de Operators"]

    REG --> RELEASE
    REG --> VIRT
    REG --> OPERATORS

    RELEASE --> CPO["Control Plane Operator"]
    RELEASE --> CP["Componentes do Hosted Control Plane"]
    RELEASE --> WORKERS["Provisionamento dos workers"]

    OPERATORS --> MCE["MCE e componentes relacionados"]
```

### 16.2. Ambientes conectados

Considere os seguintes requisitos:

- Resolução DNS dos registries.
- Conectividade HTTPS.
- Pull secrets válidos.
- Configuração de proxy, quando aplicável.
- Cadeia de certificados confiável.
- Acesso às releases que serão provisionadas.

### 16.3. Ambientes disconnected

Em um ambiente disconnected, será necessário planejar adicionalmente a disponibilização das imagens necessárias em um registry espelhado.

Esse planejamento precisa considerar os diferentes consumidores e as versões dos Hosted Clusters pretendidos.

O procedimento completo de espelhamento e utilização das release images será tratado separadamente caso o ambiente definitivo exija instalação desconectada.

Para o nosso primeiro laboratório, adotarei como premissa um ambiente conectado, sem proxy obrigatório, até que seja definida outra necessidade.

---

## 17. Convenções de nomes e namespaces

Antes de criar o primeiro Hosted Cluster, precisamos estabelecer uma organização consistente dos recursos.

A documentação 4.22 estabelece três regras importantes.

- Cada Hosted Cluster deve possuir um nome único no Management Cluster.
- O nome `clusters` não deve ser utilizado como nome de um Hosted Cluster.
- Um Hosted Cluster não deve ser criado no namespace de um cluster gerenciado pelo MCE.

### 17.1. Convenção proposta

| Ambiente | Nome do Hosted Cluster |
|---|---|
| Laboratório | `hc-lab-01` |
| Desenvolvimento | `hc-dev-01` |
| Homologação | `hc-hml-01` |
| Produção | `hc-prod-01` |
| Produção | `hc-prod-02` |

### 17.2. Namespaces da plataforma

Durante as próximas aulas, passaremos a trabalhar com namespaces de diferentes finalidades.

| Namespace | Finalidade |
|---|---|
| `openshift-cnv` | Componentes do OpenShift Virtualization |
| `openshift-nmstate` | Administração de rede física |
| `openshift-ingress-operator` | Gerenciamento do IngressController |
| `hypershift` | Componentes e configurações do HyperShift Operator |
| Namespace do MCE | Gerenciamento do Multicluster Engine |
| Namespace dos recursos HostedCluster | Definições administrativas dos clusters |
| Namespaces dos Hosted Control Planes | Componentes hospedados de cada control plane |
| Namespaces de infraestrutura KubeVirt | Recursos relacionados às VMs dos workers |

Os namespaces efetivamente gerados e suas relações serão examinados durante o provisionamento.

É importante distinguir o namespace que contém a definição administrativa do Hosted Cluster dos namespaces utilizados pelos controllers para materializar sua infraestrutura.

Essa separação será especialmente relevante quando começarmos a administrar os recursos pelo GitOps.

---

## 18. Procedimento de validação pré-instalação

Vamos consolidar as verificações que podem ser realizadas antes da instalação do Multicluster Engine.

Os comandos desta seção são consultas administrativas e podem ser utilizados como base para um preflight do Management Cluster.

### 18.1. Confirmar contexto e acesso administrativo

```bash
oc whoami
```

```bash
oc whoami --show-server
```

Resultado esperado para nosso laboratório:

```text
https://api.mgmt-01.example.com:6443
```

Verifique as permissões administrativas necessárias:

```bash
oc auth can-i create subscriptions.operators.coreos.com \
  --all-namespaces
```

### 18.2. Validar versão do OpenShift

```bash
oc get clusterversion version
```

```bash
oc get clusterversion version \
  -o jsonpath='{.status.desired.version}{"\n"}'
```

Resultado esperado:

```text
4.22.z
```

### 18.3. Validar saúde do Management Cluster

```bash
oc get nodes
```

```bash
oc get clusteroperators
```

```bash
oc get mcp
```

Confirme:

- Nodes necessários em estado Ready.
- Ausência de degradações relevantes.
- MachineConfigPools estáveis.
- Nenhuma atualização incompatível em andamento.

### 18.4. Confirmar a versão do OpenShift Virtualization

```bash
oc get csv -n openshift-cnv
```

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '.status.versions'
```

Verifique as condições:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq -r '
    .status.conditions[]
    | [
        .type,
        .status
      ]
    | @tsv
  '
```

### 18.5. Identificar instalações existentes de MCE ou RHACM

```bash
oc get csv -A | grep -Ei \
  'multicluster-engine|advanced-cluster-management'
```

```bash
oc get subscription -A | grep -Ei \
  'multicluster-engine|advanced-cluster-management'
```

Consulte os recursos registrados na API:

```bash
oc api-resources | grep -Ei \
  'multiclusterengine|multiclusterhub|hostedcluster|nodepool'
```

Essa verificação ajuda a identificar se já existe uma solução de gerenciamento instalada que precise ser considerada no planejamento.

### 18.6. Verificar disponibilidade dos catálogos

```bash
oc get catalogsource -n openshift-marketplace
```

```bash
oc get packagemanifests \
  -n openshift-marketplace | grep -Ei \
  'multicluster-engine|metallb'
```

A instalação definitiva do MCE e a seleção do canal correto serão realizadas na Aula 02, depois de confirmar os detalhes do catálogo e do procedimento correspondente à versão suportada.

### 18.7. Validar networking

```bash
oc get network.config.openshift.io cluster \
  -o json | jq '.status'
```

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o json | jq '.spec.routeAdmission'
```

```bash
oc get nodes \
  -L topology.kubernetes.io/zone \
  -L workload-profile
```

### 18.8. Validar storage

```bash
oc get storageclass

oc get storageprofile

oc get volumesnapshotclass
```

### 18.9. Validar virtualização e capacidade

```bash
oc get pods -n openshift-cnv

oc get vmi -A -o wide

oc get vmim -A

oc adm top nodes
```

### 18.10. Verificar o local-cluster após instalar o MCE

Esta verificação será realizada somente depois da instalação do Multicluster Engine.

```bash
oc get managedclusters local-cluster
```

A documentação estabelece que o MCE deve possuir pelo menos um cluster OpenShift gerenciado e informa que o `local-cluster` é importado automaticamente.

---

## 19. Checklist de preparação para Hosted Control Planes

A partir desta fase, utilizaremos três classificações para os requisitos.

| Classificação | Significado |
|---|---|
| Obrigatório | Requisito documentado para a arquitetura ou para a operação pretendida |
| Recomendado | Orientação de desempenho, segurança operacional ou disponibilidade |
| Condicional | Necessário dependendo das funcionalidades selecionadas |

### 19.1. Compatibilidade de versões

| Verificação | Classificação | Estado |
|---|---|---|
| Management Cluster 4.22 | Obrigatório para nosso projeto | ☐ |
| OpenShift Virtualization 4.22 | Obrigatório | ☐ |
| MCE 2.17 | Obrigatório para a combinação selecionada | ☐ |
| HyperShift distribuído pelo MCE | Obrigatório para produção | ☐ |
| Release do Hosted Cluster compatível | Obrigatório | ☐ |
| Arquitetura x86_64 compatível | Obrigatório para nosso laboratório | ☐ |
| Verificação do ConfigMap supported-versions | Recomendado após instalação | ☐ |

### 19.2. Infraestrutura do Management Cluster

| Verificação | Classificação | Estado |
|---|---|---|
| Management Cluster bare metal multinode | Obrigatório | ☐ |
| Acesso administrativo | Obrigatório | ☐ |
| OpenShift Virtualization operacional | Obrigatório | ☐ |
| Capacidade computacional suficiente | Obrigatório | ☐ |
| Distribuição entre failure domains | Recomendado | ☐ |
| Capacidade de manutenção N+1 | Recomendado | ☐ |
| Capacidade para perda de rack | Conforme requisito de disponibilidade | ☐ |

### 19.3. Networking

| Verificação | Classificação | Estado |
|---|---|---|
| OVN-Kubernetes como CNI padrão | Obrigatório | ☐ |
| Wildcard routes habilitadas | Obrigatório | ☐ |
| DNS configurado para os endpoints necessários | Obrigatório | ☐ |
| Load Balancing configurado | Obrigatório | ☐ |
| MetalLB preparado para o cenário KubeVirt | Obrigatório no roteiro adotado | ☐ |
| Firewall liberado conforme publicação | Obrigatório | ☐ |
| Latência máxima documentada de 200 ms atendida | Obrigatório | ☐ |
| MTU 9000 ou superior | Recomendado para desempenho ideal | ☐ |
| MTU 9000 ou superior para multiqueue | Condicional obrigatório | ☐ |
| Redes adicionais e NADs | Condicional | ☐ |

### 19.4. Storage

| Verificação | Classificação | Estado |
|---|---|---|
| StorageClass padrão no Management Cluster | Obrigatório | ☐ |
| Storage funcional para root disks | Obrigatório | ☐ |
| RWX para workers migráveis | Obrigatório para Live Migration | ☐ |
| VolumeMode Block | Recomendado | ☐ |
| Storage rápido para etcd hospedado | Recomendado pela documentação | ☐ |
| Mapeamento CSI compatível | Condicional | ☐ |
| Smart cloning para cache de imagens | Condicional obrigatório | ☐ |
| Migração real entre servidores homologada | Recomendado para produção | ☐ |

### 19.5. Gerenciamento e provisionamento

| Verificação | Classificação | Estado |
|---|---|---|
| Pull secret válido | Obrigatório | ☐ |
| Acesso às imagens de release | Obrigatório | ☐ |
| CLI hcp instalada | Obrigatório para nosso procedimento CLI | ☐ |
| Local-cluster registrado no MCE | Obrigatório | ☐ |
| Nome único do Hosted Cluster | Obrigatório | ☐ |
| Namespace administrativo adequado | Obrigatório | ☐ |
| Estratégia para ambientes disconnected | Condicional | ☐ |

---

## 20. Decisões de arquitetura para nosso treinamento

Com base nos requisitos estudados, proponho utilizar a seguinte configuração inicial durante as próximas aulas.

| Componente | Decisão |
|---|---|
| Management Cluster | OpenShift 4.22 Bare Metal |
| OpenShift Virtualization | 4.22 |
| Multicluster Engine | 2.17 independente |
| HyperShift Operator | Distribuído pelo MCE |
| Hosted Cluster inicial | hc-lab-01 |
| Release inicial | OpenShift 4.22 |
| Arquitetura | x86_64 |
| Workers iniciais | 3 |
| CPU por worker | 8 vCPUs, como referência de laboratório |
| Memória por worker | 32 GiB, como referência de laboratório |
| Root disk | 120 GiB, como referência de laboratório |
| Networking inicial dos workers | Pod Network padrão |
| Redes secundárias | Introduzidas após validação inicial |
| Provisionamento dos discos | StorageClass compatível com RWX Block |
| Cache de imagens | Avaliar conforme suporte a smart cloning |
| Load Balancer | MetalLB |
| Estratégia inicial de implantação | CLI hcp |
| Estratégia posterior | Manifests declarativos e GitOps |
| Acesso aos registries | Ambiente conectado como premissa inicial |

Essas decisões representam o desenho do laboratório. Os valores de recursos computacionais, endereçamento, nomes das StorageClasses e estratégia de conectividade ainda deverão ser adequados à infraestrutura real.

Os comandos apresentados nesta aula não foram executados em um Management Cluster real. A confirmação da compatibilidade documental 4.22 com MCE 2.17 também não substitui a validação da versão de manutenção e dos canais efetivamente disponibilizados no ambiente.

---

## 21. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

- [ ] Qual versão do MCE é indicada pela matriz oficial para um Management Cluster 4.22?
- [ ] Por que OpenShift Virtualization 4.22 deve utilizar OpenShift Container Platform 4.22?
- [ ] Quais versões de Hosted Clusters são suportadas pelo HyperShift distribuído pelo MCE 2.17?
- [ ] Por que Management Cluster e Hosted Clusters podem possuir versões diferentes?
- [ ] Qual é a origem da versão do Control Plane Operator?
- [ ] Qual é a finalidade do ConfigMap `supported-versions`?
- [ ] Preciso instalar o RHACM completo para utilizar Hosted Control Planes?
- [ ] Posso combinar NodePools KubeVirt e Agent Bare Metal no mesmo Hosted Cluster?
- [ ] Quais são os três consumidores principais de armazenamento dessa arquitetura?
- [ ] Por que precisamos diferenciar wildcard DNS de wildcard routes?
- [ ] Qual é o papel do MetalLB no Management Cluster?
- [ ] Quais são as recomendações de MTU para HCP sobre KubeVirt?
- [ ] Quais comunicações precisam ser consideradas no planejamento de firewall?
- [ ] Quais verificações devem ser realizadas antes da instalação do MCE?

O conhecimento mais importante desta aula é compreender que a compatibilidade de Hosted Control Planes envolve diferentes produtos e ciclos de vida.

Para nosso projeto, a combinação de referência está estabelecida em **OpenShift 4.22 + OpenShift Virtualization 4.22 + Multicluster Engine 2.17 + Hosted Clusters 4.22**.

---

## 22. Próxima aula

Na **Aula 02 — Instalação e configuração do Multicluster Engine e HyperShift Operator**, iniciaremos a implantação efetiva dos componentes de gerenciamento.

Estudaremos:

- Arquitetura operacional do MCE.
- Diferenças entre MCE independente e integrado ao RHACM.
- Validação dos canais e versões disponíveis.
- Instalação pelo console.
- Instalação pela CLI.
- Recursos Subscription, OperatorGroup e MultiClusterEngine.
- Configuração inicial do MCE.
- Registro do local-cluster.
- Habilitação e validação do HyperShift Operator.
- Namespaces e componentes instalados.
- Verificação do ConfigMap `supported-versions`.
- Troubleshooting inicial da instalação.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Container Platform 4.22 — Arquitetura e compatibilidade

1. [Support matrix for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_support_matrix_3)  
   Matriz oficial de compatibilidade entre Management Cluster, Multicluster Engine, HyperShift Operator, Hosted Clusters, plataformas e arquiteturas de CPU.

2. [Versioning for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)  
   Versionamento independente dos componentes, HyperShift Operator, CLI hcp, ConfigMap supported-versions e distribuição do Control Plane Operator.

3. [Introduction to hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_overview_4)  
   Plataformas suportadas, relacionamento entre Multicluster Engine e Red Hat Advanced Cluster Management e disponibilidade de Hosted Control Planes.

4. [Deploy hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-deploy_hosted_control_planes_intro)  
   Introdução à implantação de control planes hospedados em Management Clusters.

### Red Hat OpenShift Container Platform 4.22 — HCP sobre OpenShift Virtualization

5. [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)  
   Pré-requisitos de instalação, OVN-Kubernetes, wildcard routes, armazenamento, MTU, multiqueue, pull secrets, MCE e nomenclatura dos Hosted Clusters.

6. [Deploying hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)  
   Sequência geral de implantação, MetalLB, provisionamento de Hosted Clusters e configuração dos NodePools.

7. [OpenShift Virtualization firewall and port requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_virt_firewall_port_4)  
   Requisitos de comunicação para API, Ignition, OAuth, Konnectivity e publicação por NodePort e MetalLB.

8. [Storage for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2)  
   Seleção de StorageClasses para root disks, volumes de etcd e armazenamento das aplicações.

9. [Mapping KubeVirt CSI storage classes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_virt_map_storage)  
   Mapeamentos entre StorageClasses do Management Cluster e Hosted Clusters e requisitos de acesso RWX.

10. [Enabling KubeVirt VM image caching](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_image_caching_2)  
    Requisitos de armazenamento e clonagem para o cache de imagens dos workers KubeVirt.

11. [Live migration for compute nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_live_migration)  
    Requisitos de armazenamento compartilhado, migração dos workers e impactos da manutenção do Management Cluster.

### Red Hat OpenShift Virtualization 4.22

12. [OpenShift Virtualization update behavior](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/upgrade-conditional_virt_about_upgrading_virt)  
    Correspondência obrigatória entre versões minor do OpenShift Virtualization e OpenShift Container Platform, canais e estratégias de atualização.

13. [Volume and access modes for VM disks](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_about_storage_volumes_for_vm_disks)  
    Recomendação de RWX Block para armazenamento de máquinas virtuais e requisitos relacionados à Live Migration.

---

# Fase 4 — HyperShift e provisionamento de Hosted Clusters

**Versões de referência — OpenShift Container Platform 4.22, OpenShift Virtualization 4.22 e Multicluster Engine 2.17**

---

## Objetivo da Fase 4

Após concluirmos o estudo da infraestrutura bare metal e do OpenShift Virtualization, iniciaremos a implantação da camada responsável por provisionar e administrar os Hosted Clusters.

Esta é a fase central do nosso treinamento.

Ao final, o objetivo é que você consiga, de maneira autônoma:

- Preparar um Management Cluster para Hosted Control Planes.
- Validar a compatibilidade entre as versões dos produtos.
- Instalar e configurar o Multicluster Engine (MCE).
- Validar o funcionamento do HyperShift Operator.
- Preparar os requisitos mínimos de networking e Load Balancing.
- Utilizar a CLI `hcp`.
- Provisionar Hosted Clusters utilizando CLI e YAML.
- Configurar os discos, recursos computacionais e redes dos workers virtuais.
- Acompanhar o provisionamento dos componentes.
- Administrar múltiplos NodePools.
- Expandir e reduzir a capacidade dos Hosted Clusters.
- Diagnosticar falhas de provisionamento.

Manteremos a abordagem adotada na Fase 3, concentrando a profundidade técnica nas operações que serão efetivamente necessárias para implantação e sustentação do ambiente.

Os assuntos arquiteturais já estudados na Fase 1 serão retomados somente quando necessários para compreender um procedimento ou diagnosticar uma falha.

---

<a name="indice"></a>

## Índice — Fase 4

| Aula | Conteúdo |
|---|---|
| 01 | [Pré-requisitos e compatibilidade de versões para Hosted Control Planes](#aula-01) |
| 02 | [Instalação e configuração do Multicluster Engine e HyperShift Operator](#aula-02) |
| 03 | [Preparação de DNS, wildcard routes, MetalLB e Load Balancing para HCP](#aula-03) |
| 04 | [Instalação da CLI hcp, autenticação, release images e preparação dos recursos](#aula-04) |
| 05 | [Provisionamento do primeiro Hosted Cluster KubeVirt utilizando a CLI hcp](#aula-05) |
| 06 | [Análise dos manifests HostedCluster e NodePool e provisionamento declarativo](#aula-06) |
| 07 | [Acompanhamento do provisionamento do Hosted Control Plane e dos workers RHCOS](#aula-07) |
| 08 | [Configuração de storage, redes e recursos computacionais dos NodePools](#aula-08) |
| 09 | [Administração de múltiplos NodePools, expansão, redução e distribuição dos workers](#aula-09) |
| 10 | [Acesso, validação pós-instalação e homologação dos Hosted Clusters](#aula-10) |
| 11 | [Troubleshooting do provisionamento e coleta de evidências do HyperShift](#aula-11) |

### Organização das aulas

| Bloco | Aulas | Resultado esperado |
|---|---|---|
| Preparação da plataforma | 01 a 04 | Management Cluster preparado para provisionar Hosted Clusters |
| Provisionamento | 05 a 07 | Primeiro Hosted Cluster operacional e processo de criação compreendido |
| Configuração e administração | 08 e 09 | Capacidade de administrar e dimensionar múltiplos NodePools |
| Homologação e diagnóstico | 10 e 11 | Capacidade de validar e solucionar problemas de provisionamento |

### Limites do escopo desta fase

Para evitar sobreposição de conteúdo e preservar o orçamento das próximas etapas, os seguintes assuntos serão aprofundados posteriormente.

| Assunto | Fase |
|---|---|
| Fluxos completos de comunicação entre control plane e workers | Fase 5 |
| Arquitetura avançada de DNS, Ingress e Load Balancing | Fase 5 |
| Serviços espelhados e comunicação entre clusters | Fase 5 |
| Monitoramento e observabilidade da plataforma | Fase 6 |
| Troubleshooting de incidentes em produção | Fase 6 |
| Falhas físicas e recuperação dos workers | Fase 6 |
| Atualização do Management Cluster, MCE e Hosted Clusters | Fase 7 |
| Backup, restore e Disaster Recovery | Fase 7 |

Na Fase 4, networking e troubleshooting serão abordados com a profundidade necessária para realizar o provisionamento e validar o funcionamento inicial da arquitetura.

---

<a name="aula-01"></a>

## Aula 01 — Pré-requisitos e compatibilidade de versões para Hosted Control Planes

[↑ Voltar ao índice](#indice)

---

## 1. Objetivo da aula

Antes de instalar o Multicluster Engine e iniciar o provisionamento de Hosted Clusters, precisamos confirmar que a arquitetura planejada possui uma combinação suportada de produtos, versões, recursos computacionais, armazenamento e networking.

Diferentemente de uma instalação tradicional do OpenShift sobre VMware, estamos trabalhando com diversos componentes que possuem ciclos de vida e políticas de compatibilidade próprios.

Entre eles:

- OpenShift Container Platform.
- OpenShift Virtualization.
- Multicluster Engine.
- HyperShift Operator.
- Control Plane Operator.
- CLI `hcp`.
- Hosted Clusters.
- NodePools.

Uma combinação inadequada pode permitir que alguns componentes sejam instalados e, ainda assim, resultar em uma arquitetura sem suporte ou em limitações durante o provisionamento e as atualizações.

Ao final desta aula, teremos uma matriz de compatibilidade e um checklist de preparação para iniciar a instalação do MCE.

---

## 2. Arquitetura de referência da Fase 4

Vamos manter a infraestrutura que construímos durante as fases anteriores.

### 2.1. Management Cluster

| Característica | Configuração planejada |
|---|---|
| Nome | `mgmt-01` |
| Base Domain | `example.com` |
| Plataforma | Bare Metal |
| Método de instalação | IPI |
| OpenShift Container Platform | 4.22 |
| OpenShift Virtualization | 4.22 |
| Multicluster Engine | 2.17 |
| Arquitetura de CPU | x86_64 |
| Control Plane Nodes | 3 |
| Infra Nodes | 3 |
| Workers físicos de virtualização | 6 |
| Failure Domains | 3 racks |
| CNI | OVN-Kubernetes |
| Storage das VMs | Preferencialmente RWX Block |
| Load Balancing | MetalLB |
| Networking adicional | NMState, Multus, bridges e VLANs conforme necessidade |

### 2.2. Hosted Clusters planejados

| Hosted Cluster | Finalidade | Versão | Workers iniciais |
|---|---|---|---:|
| hc-prod-01 | Produção | 4.22 | 6 |
| hc-prod-02 | Produção | 4.22 | 6 |
| hc-hml-01 | Homologação | 4.22 | 3 |
| hc-dev-01 | Desenvolvimento | 4.22 | 3 |

A implantação começará com um Hosted Cluster de laboratório e três workers virtuais.

Somente após sua homologação avançaremos para os demais cenários.

### 2.3. Arquitetura lógica

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster — OpenShift 4.22"]

        subgraph MANAGEMENT["Gerenciamento"]
            MCE["Multicluster Engine 2.17"]
            HS["HyperShift Operator"]
            HCO["HyperConverged Operator"]
            KV["OpenShift Virtualization 4.22"]

            MCE --> HS
            HCO --> KV
        end

        subgraph HCP1["Hosted Control Plane — hc-prod-01"]
            CPO1["Control Plane Operator"]
            API1["kube-apiserver"]
            ETCD1["etcd"]

            CPO1 --> API1
            CPO1 --> ETCD1
        end

        subgraph HCP2["Hosted Control Plane — hc-dev-01"]
            CPO2["Control Plane Operator"]
            API2["kube-apiserver"]
            ETCD2["etcd"]

            CPO2 --> API2
            CPO2 --> ETCD2
        end

        HS --> HCP1
        HS --> HCP2

        subgraph COMPUTE["Workers virtuais KubeVirt"]
            VM1["Worker RHCOS<br/>hc-prod-01"]
            VM2["Worker RHCOS<br/>hc-prod-01"]
            VM3["Worker RHCOS<br/>hc-dev-01"]
        end

        KV --> COMPUTE

        API1 --- VM1
        API1 --- VM2
        API2 --- VM3

        STORAGE["Storage compartilhado"]
        LB["MetalLB"]
        NET["OVN-Kubernetes"]

        COMPUTE --- STORAGE
        COMPUTE --- NET

        LB --- HCP1
        LB --- HCP2
    end
```

O diagrama simplifica os recursos intermediários de provisionamento e os mecanismos de publicação de serviços.

A principal característica dessa arquitetura é a existência de um Management Cluster capaz de sustentar Hosted Clusters com ciclos de vida próprios.

---

## 3. Matriz oficial de compatibilidade de versões

Este é um dos pontos mais importantes desta aula.

A documentação do OpenShift Container Platform 4.22 apresenta uma matriz específica de suporte para Hosted Control Planes.

Precisamos avaliar três relações de compatibilidade separadamente.

```mermaid
flowchart LR
    OCP["Management Cluster<br/>OpenShift 4.22"]

    VIRT["OpenShift Virtualization<br/>4.22"]

    MCE["Multicluster Engine<br/>2.17"]

    HS["HyperShift Operator<br/>incluído no MCE"]

    HC["Hosted Clusters<br/>4.20, 4.21 ou 4.22"]

    OCP --> VIRT
    OCP --> MCE
    MCE --> HS
    HS --> HC

    style OCP fill:#dbeafe,stroke:#2563eb,color:#000
    style MCE fill:#fef3c7,stroke:#d97706,color:#000
    style HC fill:#dcfce7,stroke:#16a34a,color:#000
```

### 3.1. OpenShift Container Platform versus OpenShift Virtualization

A documentação do OpenShift Virtualization estabelece que cada versão minor da virtualização é suportada somente com a correspondente versão minor do OpenShift Container Platform.

| OpenShift Container Platform | OpenShift Virtualization | Compatibilidade |
|---|---|---|
| 4.20 | 4.20 | Compatível |
| 4.21 | 4.21 | Compatível |
| 4.22 | 4.22 | Compatível |
| 4.22 | 4.21 | Não corresponde à combinação suportada |
| 4.21 | 4.22 | Não corresponde à combinação suportada |

Para nosso projeto:

```text
OpenShift Container Platform 4.22
OpenShift Virtualization    4.22
```

A correspondência se refere à versão minor.

Os números de correção ou errata dos dois produtos não precisam ser numericamente idênticos apenas por esse requisito.

A documentação recomenda utilizar o canal `stable` e a aprovação `Automatic` para manter a compatibilidade durante o ciclo de atualização.

---

### 3.2. Management Cluster versus Multicluster Engine

A matriz oficial de Hosted Control Planes do OpenShift 4.22 apresenta as seguintes combinações.

| Multicluster Engine | Versões suportadas do Management Cluster |
|---|---|
| 2.6 | 4.14 e 4.16 |
| 2.7 | 4.16 |
| 2.8 | 4.16 e 4.18 |
| 2.9 | 4.18 até 4.19 |
| 2.10 | 4.18 até 4.20 |
| 2.11 | 4.19 até 4.21 |
| **2.17** | **4.20 até 4.22** |

As versões anteriores foram incluídas exclusivamente para demonstrar as relações de compatibilidade apresentadas na documentação 4.22.

Para nosso Management Cluster 4.22, a versão indicada pela matriz é:

**Multicluster Engine 2.17.**

Esse detalhe merece atenção especial porque a sequência de versões apresentada na matriz passa de MCE 2.11 para MCE 2.17.

Não devemos inferir que a próxima versão compatível seria 2.12 apenas seguindo a sequência numérica.

A referência correta para este treinamento será a matriz oficial do OpenShift 4.22.

### 3.3. Multicluster Engine versus versões dos Hosted Clusters

O MCE inclui uma distribuição suportada do HyperShift Operator.

A versão desse HyperShift Operator determina quais versões de Hosted Clusters podem ser provisionadas.

A tabela abaixo apresenta o subconjunto mais relevante da matriz oficial.

| Versão do Hosted Cluster | MCE 2.10 | MCE 2.11 | MCE 2.17 |
|---|---:|---:|---:|
| 4.18 | Sim | Não | Não |
| 4.19 | Sim | Sim | Não |
| 4.20 | Sim | Sim | Sim |
| 4.21 | Não | Sim | Sim |
| 4.22 | Não | Não | Sim |

Portanto, para a combinação planejada:

```text
Management Cluster:        OCP 4.22
OpenShift Virtualization:  4.22
Multicluster Engine:       2.17
HyperShift Operator:       Distribuído pelo MCE 2.17
```

As versões de Hosted Clusters apresentadas como suportadas pelo HyperShift dessa distribuição são:

- OpenShift 4.20.
- OpenShift 4.21.
- OpenShift 4.22.

A matriz também alerta que o suporte de gerenciamento do MCE alcança no máximo duas versões anteriores à versão atual de referência. O ciclo de suporte individual de cada release continua precisando ser observado.

---

## 4. Management Cluster e Hosted Clusters precisam ter a mesma versão?

Não.

A documentação de Hosted Control Planes estabelece que não existe uma relação direta obrigatória de igualdade entre a versão do Management Cluster e a versão dos Hosted Clusters.

A compatibilidade é determinada principalmente pela versão do HyperShift Operator fornecida pelo MCE e pelos requisitos da plataforma.

Isso permite uma arquitetura semelhante à seguinte.

```mermaid
flowchart TB
    MGMT["Management Cluster<br/>OCP 4.22 + Virtualization 4.22"]

    MCE["MCE 2.17"]
    HS["HyperShift Operator"]

    HC1["Hosted Cluster A<br/>OCP 4.20"]
    HC2["Hosted Cluster B<br/>OCP 4.21"]
    HC3["Hosted Cluster C<br/>OCP 4.22"]

    MGMT --> MCE
    MCE --> HS

    HS --> HC1
    HS --> HC2
    HS --> HC3

    style HC1 fill:#dbeafe,stroke:#2563eb,color:#000
    style HC2 fill:#fef3c7,stroke:#d97706,color:#000
    style HC3 fill:#dcfce7,stroke:#16a34a,color:#000
```

### 4.1. Exemplo de utilização em produção

Imagine uma empresa que administra três ambientes.

| Cluster | Versão | Justificativa |
|---|---|---|
| hc-prod-01 | 4.20 | Aplicações ainda em processo de homologação de versões mais recentes |
| hc-hml-01 | 4.21 | Ambiente de transição |
| hc-dev-01 | 4.22 | Validação de funcionalidades mais recentes |

Essa possibilidade permite administrar ciclos independentes de evolução dos clusters consumidores, respeitando a matriz de suporte e o ciclo de vida das versões.

### 4.2. Implicação para upgrades

Quando estivermos planejando a atualização do Management Cluster ou do MCE, precisaremos verificar se todos os Hosted Clusters existentes permanecem suportados pela versão de destino.

Uma atualização da infraestrutura compartilhada pode alterar a janela de versões suportadas pelo HyperShift Operator.

Por isso, na Fase 7, estudaremos a sequência de atualização considerando simultaneamente:

- Management Cluster.
- OpenShift Virtualization.
- MCE.
- HyperShift Operator.
- Hosted Clusters.
- NodePools.

---

## 5. Como o HyperShift administra diferentes versões do OpenShift

Na Fase 1, estudamos a diferença entre o HyperShift Operator e o Control Plane Operator.

Agora precisamos relacionar essa arquitetura à compatibilidade de versões.

### 5.1. HyperShift Operator

O HyperShift Operator administra o ciclo de vida dos Hosted Clusters representados pelos recursos da API `hypershift.openshift.io`.

Para um Management Cluster de produção, a documentação estabelece a utilização do MCE, que inclui um build suportado do HyperShift Operator.

Esse Operator possui conhecimento das versões que consegue provisionar e administrar.

### 5.2. Control Plane Operator

O Control Plane Operator é distribuído como parte do payload de cada release do OpenShift Container Platform.

Essa arquitetura permite que diferentes Hosted Clusters utilizem componentes de control plane correspondentes às suas releases.

```mermaid
flowchart TB
    HS["HyperShift Operator<br/>Distribuído pelo MCE"]

    R1["Release Image 4.20"]
    R2["Release Image 4.21"]
    R3["Release Image 4.22"]

    subgraph HC1["Hosted Cluster A"]
        CPO1["Control Plane Operator<br/>Release 4.20"]
        CP1["Componentes OCP 4.20"]
        CPO1 --> CP1
    end

    subgraph HC2["Hosted Cluster B"]
        CPO2["Control Plane Operator<br/>Release 4.21"]
        CP2["Componentes OCP 4.21"]
        CPO2 --> CP2
    end

    subgraph HC3["Hosted Cluster C"]
        CPO3["Control Plane Operator<br/>Release 4.22"]
        CP3["Componentes OCP 4.22"]
        CPO3 --> CP3
    end

    HS --> HC1
    HS --> HC2
    HS --> HC3

    R1 --> CPO1
    R2 --> CPO2
    R3 --> CPO3
```

### 5.3. Responsabilidade de versionamento

| Componente | Origem da versão |
|---|---|
| Management Cluster | Release instalada do OpenShift |
| OpenShift Virtualization | Operator compatível com o Management Cluster |
| Multicluster Engine | Versão instalada pelo catálogo de Operators |
| HyperShift Operator | Build distribuído pelo MCE |
| Control Plane Operator | Payload da release do OpenShift correspondente |
| Hosted Cluster | Release selecionada durante o provisionamento |
| CLI `hcp` | Distribuição disponibilizada pelo MCE |
| NodePool | Configuração de release dos workers, respeitando a compatibilidade aplicável |

A documentação consultada não estabelece, nessa matriz, um único número independente de versão do HyperShift Operator que devamos instalar manualmente para o MCE 2.17.

Para nossa implantação, utilizaremos o componente fornecido e administrado pelo MCE.

---

## 6. Como verificar as versões suportadas pelo HyperShift instalado

Além da matriz de documentação, o próprio HyperShift Operator disponibiliza informações de compatibilidade no Management Cluster.

Ele cria um ConfigMap chamado:

```text
supported-versions
```

No namespace:

```text
hypershift
```

### 6.1. Consultando o ConfigMap

Após a instalação do MCE e a disponibilização do HyperShift Operator:

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o yaml
```

A estrutura documentada é semelhante à seguinte.

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: supported-versions
  namespace: hypershift

  labels:
    hypershift.openshift.io/supported-versions: "true"

data:
  supported-versions: '{"versions":["4.22"]}'
```

O conteúdo apresentado é um exemplo da estrutura do ConfigMap. A lista efetiva deve ser consultada no ambiente instalado.

### 6.2. Listando somente as versões

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o json | jq -r '
    .data["supported-versions"]
    | fromjson
    | .versions[]
  '
```

Esse comando:

1. Recupera o ConfigMap.
2. Seleciona a chave `supported-versions`.
3. Converte o conteúdo armazenado como string JSON.
4. Exibe individualmente as versões informadas.

### 6.3. Como utilizar essa informação operacionalmente

Antes de provisionar uma nova release, recomendo utilizar três verificações.

| Verificação | Pergunta respondida |
|---|---|
| Matriz oficial de suporte | A combinação de produtos e versões é suportada? |
| ConfigMap `supported-versions` | O HyperShift instalado anuncia suporte à versão pretendida? |
| Release selecionada | A imagem correspondente está disponível e acessível? |

A existência de uma versão no ConfigMap não substitui a avaliação do ciclo de vida e da matriz de suporte do produto.

### 6.4. Versão da CLI hcp

A documentação informa que a CLI pode ser obtida por meio do Multicluster Engine.

Após sua instalação:

```bash
hcp version
```

O comando apresenta informações relacionadas à versão do OpenShift suportada pela CLI considerando o kubeconfig utilizado.

Na Aula 04, realizaremos a instalação e a validação completa dessa ferramenta.

---

## 7. Preciso instalar o Red Hat Advanced Cluster Management?

**Não é obrigatório instalar o RHACM completo para utilizar Hosted Control Planes.**

A documentação oficial estabelece que o Multicluster Engine é parte integrante do Red Hat Advanced Cluster Management e está habilitado por padrão quando o RHACM é utilizado.

Também é possível utilizar o MCE independentemente para o gerenciamento de Hosted Control Planes.

### 7.1. Opção A — MCE independente

```mermaid
flowchart TB
    OCP["Management Cluster"]
    MCE["Multicluster Engine"]
    HS["HyperShift Operator"]

    HC1["Hosted Cluster 01"]
    HC2["Hosted Cluster 02"]

    OCP --> MCE
    MCE --> HS
    HS --> HC1
    HS --> HC2
```

### 7.2. Opção B — RHACM com MCE integrado

```mermaid
flowchart TB
    OCP["Management Cluster"]

    subgraph ACM["Red Hat Advanced Cluster Management"]
        MCE["Multicluster Engine"]
        HS["HyperShift Operator"]
        GOV["Governança e políticas"]
        OTHER["Demais recursos de gerenciamento"]

        MCE --> HS
    end

    HC1["Hosted Cluster 01"]
    HC2["Hosted Cluster 02"]

    OCP --> ACM

    HS --> HC1
    HS --> HC2
```

### 7.3. Recomendação para nosso treinamento

Como o objetivo principal é compreender a implantação e a sustentação de HCP, proponho iniciar utilizando o MCE independente.

Isso permite estudar diretamente:

- Instalação do MCE.
- Componentes gerenciados.
- Disponibilização do HyperShift.
- Provisionamento de Hosted Clusters.
- Gerenciamento dos recursos de infraestrutura.

Como você já possui experiência com ACM, posteriormente poderá relacionar esse modelo ao gerenciamento integrado de uma infraestrutura corporativa.

Se o ambiente de produção já possuir RHACM, devemos avaliar a instalação existente e a versão do MCE integrado antes de decidir qualquer instalação adicional.

---

## 8. Compatibilidade da plataforma e da arquitetura de hardware

A matriz oficial também estabelece restrições relacionadas à infraestrutura utilizada.

### 8.1. Management Cluster

Um Management Cluster de produção pode utilizar uma versão suportada do OpenShift compatível com o MCE.

Entretanto, existem requisitos específicos para nossa plataforma.

| Característica | Requisito ou decisão |
|---|---|
| Single Node OpenShift como Management Cluster | Não suportado pela matriz de HCP |
| Management Cluster on-premises bare metal | Requisito do cenário KubeVirt estudado |
| OpenShift Virtualization | Instalado e operacional |
| OVN-Kubernetes | CNI padrão exigido |
| Storage compartilhado | Necessário para a mobilidade planejada dos workers |
| Arquitetura do laboratório | x86_64 |

### 8.2. Arquiteturas de CPU suportadas para HCP sobre OpenShift Virtualization

A matriz 4.22 apresenta as seguintes combinações.

| Control Plane | Compute Nodes | Suporte apresentado na matriz |
|---|---|---|
| x86_64 | x86_64 | Inclui OCP 4.22 |
| s390x | s390x | OCP 4.22 |

Nosso projeto utilizará x86_64 para ambos.

Não devemos inferir que todas as combinações multiarchitecture suportadas por outras plataformas do HyperShift também estejam disponíveis para KubeVirt.

### 8.3. Um Hosted Cluster pode utilizar múltiplas plataformas?

A matriz estabelece que um Hosted Cluster suporta uma única plataforma de infraestrutura.

Portanto, podemos ter:

```mermaid
flowchart TB
    HC["Hosted Cluster<br/>KubeVirt"]

    NP1["NodePool geral"]
    NP2["NodePool memória"]
    NP3["NodePool CPU"]

    HC --> NP1
    HC --> NP2
    HC --> NP3

    NP1 --> K1["VMs KubeVirt"]
    NP2 --> K2["VMs KubeVirt"]
    NP3 --> K3["VMs KubeVirt"]
```

Entretanto, não podemos projetar um mesmo Hosted Cluster com NodePools pertencentes a diferentes plataformas, como KubeVirt, AWS e Agent Bare Metal.

Esse requisito deve ser considerado no desenho de clusters especializados.

---

## 9. Pré-requisitos de capacidade computacional

A infraestrutura que hospeda Hosted Clusters precisa acomodar simultaneamente dois conjuntos de workloads.

### 9.1. Componentes de gerenciamento e control plane

- Multicluster Engine.
- HyperShift Operator.
- Control Plane Operators.
- API Servers dos Hosted Clusters.
- Instâncias de etcd.
- Controllers e schedulers.
- Componentes de autenticação.
- Serviços de conectividade.
- Componentes auxiliares.

### 9.2. Workloads de virtualização

- Workers RHCOS.
- Pods virt-launcher.
- Overhead de virtualização.
- Componentes do CDI.
- Recursos temporários de importação.
- Recursos temporários de Live Migration.

```mermaid
flowchart TB
    CAP["Capacidade física do Management Cluster"]

    BASE["OpenShift e serviços básicos"]
    VIRT["OpenShift Virtualization"]
    MCE["MCE e HyperShift"]
    HCP["Control planes hospedados"]
    VM["Workers virtuais"]
    RES["Reserva de contingência"]

    CAP --> BASE
    CAP --> VIRT
    CAP --> MCE
    CAP --> HCP
    CAP --> VM
    CAP --> RES
```

### 9.3. Aplicação ao nosso laboratório

Conforme o dimensionamento utilizado na Fase 3, consideraremos inicialmente:

| Recurso | Por worker virtual |
|---|---:|
| vCPU | 8 |
| Memória | 32 GiB |
| Root disk | 120 GiB |

Para o primeiro Hosted Cluster de três workers:

| Recurso | Total solicitado logicamente |
|---|---:|
| vCPUs | 24 |
| Memória guest | 96 GiB |
| Root disks | 360 GiB |

Ainda devemos acrescentar:

- Overhead das VMs.
- Recursos do Hosted Control Plane.
- Armazenamento do etcd.
- Recursos auxiliares.
- Capacidade de contingência.

Esses valores são premissas do laboratório e não representam uma configuração mínima oficial para todos os Hosted Clusters.

### 9.4. Validação inicial

```bash
oc get nodes \
  -L topology.kubernetes.io/zone \
  -L workload-profile
```

```bash
oc adm top nodes
```

```bash
oc get nodes \
  -o custom-columns='NODE:.metadata.name,CPU:.status.allocatable.cpu,MEMORY:.status.allocatable.memory'
```

Uma das atividades posteriores será comparar os recursos efetivamente solicitados pelos componentes do primeiro Hosted Cluster com o dimensionamento planejado.

Isso permitirá construir uma referência realista para a expansão da plataforma.

---

## 10. Pré-requisitos de armazenamento

Na Fase 3, estudamos detalhadamente o funcionamento de storage para virtualização.

Agora precisamos transformar esse conhecimento em decisões específicas de provisionamento de Hosted Clusters.

### 10.1. Os três consumidores de armazenamento

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        ETCD["etcd do Hosted Cluster"]
        ROOT["Root disks dos workers RHCOS"]
        CSI["KubeVirt CSI<br/>Volumes das aplicações"]

        SC1["storage-etcd"]
        SC2["storage-virt"]
        SC3["storage-hcp-apps"]

        ETCD --> SC1
        ROOT --> SC2
        CSI --> SC3
    end

    SC1 --> BACKEND["Infraestrutura de armazenamento"]
    SC2 --> BACKEND
    SC3 --> BACKEND
```

A documentação estabelece que, quando não são fornecidas configurações avançadas, a StorageClass padrão é utilizada para essas finalidades.

Para produção, considero preferível definir explicitamente quais classes serão utilizadas.

### 10.2. StorageClass padrão do Management Cluster

Verifique:

```bash
oc get sc
```

Para identificar a classe padrão:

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

O Management Cluster deve possuir uma StorageClass padrão.

A existência exclusiva de uma `virt-default` não comprova o cumprimento desse requisito específico de HCP.

### 10.3. Armazenamento dos workers RHCOS

Para os root disks das VMs:

```yaml
accessModes:
  - ReadWriteMany

volumeMode: Block
```

A combinação é preferencial para nosso projeto devido à relação entre desempenho e Live Migration.

O parâmetro correspondente da CLI é:

```bash
--root-volume-storage-class=storage-virt
```

### 10.4. Armazenamento das aplicações

O KubeVirt CSI permite mapear StorageClasses do Management Cluster para StorageClasses disponibilizadas dentro do Hosted Cluster.

Exemplo:

```bash
--infra-storage-class-mapping=storage-hcp-apps/storage-prod
```

A classe de infraestrutura utilizada para esse mapeamento deve possuir capacidade RWX.

Isso permite preservar a possibilidade de migração dos workers virtuais mesmo quando eles possuem discos adicionais vinculados às aplicações.

### 10.5. Armazenamento do etcd

O etcd representa uma dependência particularmente crítica.

A documentação específica de HCP recomenda dedicar dispositivos de armazenamento rápidos às instâncias de etcd dos Hosted Control Planes executadas em cada node de control plane.

Também apresenta a possibilidade de utilizar uma StorageClass local configurada com LVM.

O parâmetro correspondente é:

```bash
--etcd-storage-class=storage-etcd
```

Os requisitos desse armazenamento precisam ser avaliados separadamente daqueles utilizados pelos discos das VMs.

| Característica | Discos das VMs | etcd dos Hosted Clusters |
|---|---|---|
| Prioridade | Desempenho e mobilidade | Latência e estabilidade |
| RWX | Requisito para Live Migration compartilhada | Não decorre do requisito de migração das VMs |
| Clonagem | Importante para provisionamento | Não é a finalidade principal |
| Impacto de indisponibilidade | Worker virtual | Control plane do Hosted Cluster |
| Crescimento | Quantidade de workers | Quantidade de Hosted Clusters e dados do etcd |

### 10.6. Validação operacional

```bash
oc get storageprofile

oc get volumesnapshotclass

oc get pvc -A
```

Verifique se o ambiente foi homologado para:

- Provisionamento dinâmico.
- RWX Block.
- Importação de imagens.
- Smart cloning, quando utilizar cache.
- Live Migration.
- Latência adequada para os volumes de etcd.

As configurações definitivas das classes permanecerão como decisão de projeto até conhecermos o backend de armazenamento efetivamente utilizado.

---

## 11. Pré-requisitos de networking

A documentação estabelece que o Management Cluster utilizado para esse cenário precisa possuir OVN-Kubernetes como CNI padrão.

### 11.1. Validando o CNI

```bash
oc get network.config.openshift.io cluster \
  -o jsonpath='{.status.networkType}{"\n"}'
```

Resultado esperado:

```text
OVNKubernetes
```

Para consultar a configuração completa das redes:

```bash
oc get network.config.openshift.io cluster \
  -o json | jq '{
    networkType: .status.networkType,
    clusterNetwork: .status.clusterNetwork,
    serviceNetwork: .status.serviceNetwork,
    clusterNetworkMTU: .status.clusterNetworkMTU
  }'
```

### 11.2. Redes do laboratório

Manteremos como referência inicial:

| Rede | CIDR |
|---|---|
| Management Machine Network | `192.168.10.0/24` |
| Management Cluster Network | `10.128.0.0/14` |
| Management Service Network | `172.30.0.0/16` |
| BMC | `192.168.100.0/24` |
| Rede adicional das VMs | `192.168.120.0/24` |
| Rede adicional de serviços | `192.168.130.0/24` |

As redes internas dos Hosted Clusters serão definidas durante o provisionamento, considerando os requisitos específicos de roteamento e conectividade.

Para o primeiro Hosted Cluster, utilizaremos preferencialmente a Pod Network padrão do Management Cluster para os workers KubeVirt.

### 11.3. Latência entre Management Cluster e Hosted Clusters

A matriz oficial de suporte estabelece uma latência máxima de **200 ms** entre o Management Cluster e os Hosted Clusters.

Essa orientação é particularmente relevante em implantações que utilizam infraestruturas fisicamente separadas.

No nosso cenário, os workers virtuais e os control planes estarão hospedados na mesma infraestrutura de Management Cluster.

Ainda assim, os 200 ms representam um limite documentado, e não uma meta de desempenho desejável para um ambiente local de produção.

---

## 12. MTU e desempenho de rede

Esse é um ponto que merece atenção antes de avançarmos para o provisionamento.

A documentação de pré-requisitos de HCP sobre OpenShift Virtualization 4.22 recomenda a utilização de MTU de 9000 ou superior para obter desempenho ideal.

Também informa que valores inferiores podem afetar a latência e o throughput dos Pods hospedados.

### 12.1. Por que o MTU é relevante nessa arquitetura?

Conforme estudamos na Aula 06 da Fase 3, podemos encontrar duas camadas de overlay.

```mermaid
flowchart TB
    APP["Pacote da aplicação"]

    OVN1["OVN-Kubernetes<br/>Hosted Cluster"]

    VM["Interface do worker RHCOS"]

    POD["virt-launcher"]

    OVN2["OVN-Kubernetes<br/>Management Cluster"]

    PHYSICAL["Rede física"]

    APP --> OVN1
    OVN1 --> VM
    VM --> POD
    POD --> OVN2
    OVN2 --> PHYSICAL
```

A infraestrutura precisa transportar os dados das aplicações juntamente com as informações adicionais introduzidas pelas camadas de virtualização e encapsulamento.

### 12.2. Orientações documentadas

| Configuração | Orientação |
|---|---|
| MTU de 9000 ou superior | Recomendação para desempenho ideal |
| MTU inferior a 9000 | Pode afetar latência e throughput |
| Multiqueue nos NodePools | Habilitar somente quando o MTU for 9000 ou superior |
| Alteração posterior de MTU | O procedimento específico alerta que essa alteração não pode ser realizada como tarefa de pós-instalação do cluster no cenário descrito |

### 12.3. Decisão para nosso projeto

Até a Fase 3 utilizamos MTU 1500 como referência didática.

Para o projeto definitivo de produção, minha recomendação é avaliar uma infraestrutura preparada para jumbo frames desde o planejamento inicial.

Isso inclui:

- Interfaces físicas.
- Bonds.
- Switches.
- Uplinks entre racks.
- Caminhos utilizados pela virtualização.
- Configuração do Management Cluster.
- Redes dos Hosted Clusters.

Não devemos simplesmente definir MTU 9000 em todas as interfaces lógicas. Os valores efetivos precisam considerar os encapsulamentos envolvidos.

> **Importante:** a documentação consultada recomenda MTU 9000 ou superior para desempenho ideal. Ela não estabelece que todo ambiente com MTU 1500 seja automaticamente uma combinação sem suporte.

Se o Management Cluster existente já utiliza MTU 1500, essa condição deve ser registrada e avaliada antes de habilitar funcionalidades dependentes de jumbo frames.

---

## 13. DNS e wildcard routes

O Management Cluster precisa estar preparado para publicar os endpoints necessários aos Hosted Clusters.

Um dos pré-requisitos explícitos da documentação é a habilitação de wildcard routes.

### 13.1. Configuração de DNS existente

No Management Cluster planejado, temos:

| Registro | Endereço IP |
|---|---|
| `api.mgmt-01.example.com` | 192.168.10.5 |
| `api-int.mgmt-01.example.com` | 192.168.10.5 |
| `*.apps.mgmt-01.example.com` | 192.168.10.6 |

Esses registros pertencem ao próprio Management Cluster.

Precisaremos definir também como os endpoints adicionais dos Hosted Clusters serão publicados.

### 13.2. Wildcard DNS versus wildcard routes

Esses dois conceitos precisam ser distinguidos.

| Componente | Responsabilidade |
|---|---|
| Wildcard DNS | Resolver nomes correspondentes a um domínio e seus subdomínios |
| Wildcard route | Permitir que o IngressController admita Routes com o comportamento wildcard |

Ter um registro DNS como:

```text
*.apps.mgmt-01.example.com
```

não comprova que o IngressController esteja configurado para admitir wildcard routes.

### 13.3. Consultando a configuração atual

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o json | jq '.spec.routeAdmission'
```

O estado desejado inclui:

```yaml
routeAdmission:
  wildcardPolicy: WildcardsAllowed
```

### 13.4. Configuração necessária

O procedimento documentado estabelece a configuração de `WildcardsAllowed` no IngressController padrão.

Uma forma de aplicar somente o campo necessário, preservando outras propriedades de `routeAdmission`, é:

```bash
oc patch ingresscontroller default \
  -n openshift-ingress-operator \
  --type=merge \
  -p '{
    "spec": {
      "routeAdmission": {
        "wildcardPolicy": "WildcardsAllowed"
      }
    }
  }'
```

Esse comando é uma adaptação do procedimento oficial utilizando merge patch.

Validação:

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o jsonpath='{.spec.routeAdmission.wildcardPolicy}{"\n"}'
```

Resultado esperado:

```text
WildcardsAllowed
```

> **Cuidado em produção:** essa configuração modifica a política de admissão do IngressController compartilhado. Analise previamente os requisitos de isolamento entre namespaces e os efeitos sobre outros consumidores dessa infraestrutura.

A implementação e os testes de resolução DNS serão realizados na Aula 03.

---

## 14. Load Balancing e MetalLB

A implantação de Hosted Control Planes sobre OpenShift Virtualization exige a preparação de um mecanismo de Load Balancing.

A documentação de implantação do cenário KubeVirt orienta configurar o MetalLB antes da criação do Hosted Cluster.

### 14.1. Por que precisamos de MetalLB?

Em uma instalação IPI sobre VMware ou em um ambiente de nuvem, determinados mecanismos de infraestrutura podem disponibilizar Load Balancers por meio de integrações específicas.

Em nosso Management Cluster bare metal, precisamos planejar como determinados Services serão disponibilizados por endereços IP acessíveis.

O MetalLB será utilizado para fornecer essa integração no cenário estudado.

```mermaid
flowchart TB
    CLIENT["Clientes e administradores"]
    DNS["DNS corporativo"]

    subgraph MGMT["Management Cluster"]

        METAL["MetalLB"]
        POOL["IPAddressPool"]

        SVC1["Service LoadBalancer<br/>Hosted Cluster 01"]
        SVC2["Service LoadBalancer<br/>Hosted Cluster 02"]

        HCP1["Hosted Control Plane 01"]
        HCP2["Hosted Control Plane 02"]

        POOL --> METAL

        METAL --> SVC1
        METAL --> SVC2

        SVC1 --> HCP1
        SVC2 --> HCP2
    end

    CLIENT --> DNS
    DNS -.-> SVC1
    DNS -.-> SVC2
```

O diagrama representa uma publicação utilizando Services do tipo LoadBalancer. A arquitetura exata dependerá da estratégia selecionada para cada endpoint.

### 14.2. Planejamento inicial de endereços

Como exemplo de laboratório, poderíamos reservar uma faixa da rede física de gerenciamento.

| Finalidade | Endereçamento ilustrativo |
|---|---|
| Gateway | 192.168.10.1 |
| DNS | 192.168.10.2 e 192.168.10.3 |
| API VIP Management | 192.168.10.5 |
| Ingress VIP Management | 192.168.10.6 |
| Nodes físicos | 192.168.10.11 até 192.168.10.36 |
| Faixa candidata para MetalLB | 192.168.10.200 até 192.168.10.229 |

Essa faixa representa uma proposta didática. Sua utilização depende da disponibilidade real dos endereços e do modelo de anúncio selecionado.

Antes de utilizá-la, precisaremos confirmar:

- Ausência de conflitos.
- Exclusão das faixas DHCP.
- Compatibilidade com a topologia de rede.
- Roteamento adequado.
- Acessibilidade pelos clientes e workers.
- Capacidade para provisionamento de novos Hosted Clusters.

Não assumiremos antecipadamente uma quantidade fixa de IPs por Hosted Cluster. Esse consumo depende da estratégia de publicação e das configurações selecionadas.

---

## 15. Requisitos de firewall e conectividade

A documentação específica de Hosted Control Planes sobre OpenShift Virtualization estabelece requisitos para a comunicação entre Management Cluster, control planes hospedados e workers.

### 15.1. Endpoints principais

```mermaid
flowchart LR
    subgraph WORKER["Worker KubeVirt"]
        IGNCLIENT["Inicialização RHCOS"]
        KUBELET["kubelet"]
        KON["Konnectivity Agent"]
    end

    subgraph MGMT["Hosted Control Plane"]
        IGN["Ignition Server"]
        API["Kubernetes API"]
        OAUTH["OAuth Server"]
        KONS["Konnectivity"]
    end

    IGNCLIENT --> IGN
    KUBELET --> API
    KON --> API
    KON -.-> KONS

    USER["Administrador"] --> API
    USER --> OAUTH
```

### 15.2. Matriz inicial de comunicação

| Origem | Destino | Porta ou requisito |
|---|---|---|
| Workers RHCOS | Kubernetes API | TCP 6443 por padrão ou porta publicada |
| Konnectivity Agent | Endereço da API | Saída TCP 6443 por padrão |
| Clientes administrativos | Endpoint da API | Porta configurada para publicação |
| Nodes durante inicialização | Ignition Server | Porta correspondente à estratégia utilizada |
| Clientes de autenticação | OAuth Server | Porta correspondente à estratégia utilizada |
| Clientes e workers | IPs publicados pelo MetalLB | Acesso permitido conforme serviços |
| Aplicações | Serviços externos necessários | Conforme os requisitos dos workloads |

Quando utilizarmos a estratégia de publicação por NodePort, precisaremos liberar as portas efetivamente atribuídas aos respectivos Services.

A documentação também orienta considerar:

- Se o endereço da API é interno ou externo.
- A origem das sub-redes dos workloads.
- As regras para o intervalo utilizado pelos Load Balancers.
- Alterações na porta padrão da API.

### 15.3. Cuidados com o Konnectivity

O Konnectivity Agent estabelece uma conexão de saída que permite a comunicação bidirecional necessária ao funcionamento do Hosted Cluster.

Uma falha nessa comunicação pode comprometer determinadas operações administrativas e fluxos entre o control plane e os workers.

Na Fase 5, estudaremos detalhadamente esse comportamento utilizando os fluxos de:

```bash
oc logs
oc exec
oc port-forward
```

Nesta etapa, o objetivo é garantir que a arquitetura de firewall permita estabelecer as conexões necessárias desde o início do provisionamento.

---

## 16. Pull secrets, registries e release images

Para criar Hosted Clusters, precisamos garantir que os componentes envolvidos consigam acessar as imagens correspondentes às releases do OpenShift.

A documentação estabelece como pré-requisito um pull secret válido para:

```text
quay.io/openshift-release-dev
```

### 16.1. Consumidores de imagens

```mermaid
flowchart TB
    REG["Registries de imagens"]

    RELEASE["OpenShift Release Image"]
    VIRT["Imagens de virtualização"]
    OPERATORS["Imagens de Operators"]

    REG --> RELEASE
    REG --> VIRT
    REG --> OPERATORS

    RELEASE --> CPO["Control Plane Operator"]
    RELEASE --> CP["Componentes do Hosted Control Plane"]
    RELEASE --> WORKERS["Provisionamento dos workers"]

    OPERATORS --> MCE["MCE e componentes relacionados"]
```

### 16.2. Ambientes conectados

Considere os seguintes requisitos:

- Resolução DNS dos registries.
- Conectividade HTTPS.
- Pull secrets válidos.
- Configuração de proxy, quando aplicável.
- Cadeia de certificados confiável.
- Acesso às releases que serão provisionadas.

### 16.3. Ambientes disconnected

Em um ambiente disconnected, será necessário planejar adicionalmente a disponibilização das imagens necessárias em um registry espelhado.

Esse planejamento precisa considerar os diferentes consumidores e as versões dos Hosted Clusters pretendidos.

O procedimento completo de espelhamento e utilização das release images será tratado separadamente caso o ambiente definitivo exija instalação desconectada.

Para o nosso primeiro laboratório, adotarei como premissa um ambiente conectado, sem proxy obrigatório, até que seja definida outra necessidade.

---

## 17. Convenções de nomes e namespaces

Antes de criar o primeiro Hosted Cluster, precisamos estabelecer uma organização consistente dos recursos.

A documentação 4.22 estabelece três regras importantes.

- Cada Hosted Cluster deve possuir um nome único no Management Cluster.
- O nome `clusters` não deve ser utilizado como nome de um Hosted Cluster.
- Um Hosted Cluster não deve ser criado no namespace de um cluster gerenciado pelo MCE.

### 17.1. Convenção proposta

| Ambiente | Nome do Hosted Cluster |
|---|---|
| Laboratório | `hc-lab-01` |
| Desenvolvimento | `hc-dev-01` |
| Homologação | `hc-hml-01` |
| Produção | `hc-prod-01` |
| Produção | `hc-prod-02` |

### 17.2. Namespaces da plataforma

Durante as próximas aulas, passaremos a trabalhar com namespaces de diferentes finalidades.

| Namespace | Finalidade |
|---|---|
| `openshift-cnv` | Componentes do OpenShift Virtualization |
| `openshift-nmstate` | Administração de rede física |
| `openshift-ingress-operator` | Gerenciamento do IngressController |
| `hypershift` | Componentes e configurações do HyperShift Operator |
| Namespace do MCE | Gerenciamento do Multicluster Engine |
| Namespace dos recursos HostedCluster | Definições administrativas dos clusters |
| Namespaces dos Hosted Control Planes | Componentes hospedados de cada control plane |
| Namespaces de infraestrutura KubeVirt | Recursos relacionados às VMs dos workers |

Os namespaces efetivamente gerados e suas relações serão examinados durante o provisionamento.

É importante distinguir o namespace que contém a definição administrativa do Hosted Cluster dos namespaces utilizados pelos controllers para materializar sua infraestrutura.

Essa separação será especialmente relevante quando começarmos a administrar os recursos pelo GitOps.

---

## 18. Procedimento de validação pré-instalação

Vamos consolidar as verificações que podem ser realizadas antes da instalação do Multicluster Engine.

Os comandos desta seção são consultas administrativas e podem ser utilizados como base para um preflight do Management Cluster.

### 18.1. Confirmar contexto e acesso administrativo

```bash
oc whoami
```

```bash
oc whoami --show-server
```

Resultado esperado para nosso laboratório:

```text
https://api.mgmt-01.example.com:6443
```

Verifique as permissões administrativas necessárias:

```bash
oc auth can-i create subscriptions.operators.coreos.com \
  --all-namespaces
```

### 18.2. Validar versão do OpenShift

```bash
oc get clusterversion version
```

```bash
oc get clusterversion version \
  -o jsonpath='{.status.desired.version}{"\n"}'
```

Resultado esperado:

```text
4.22.z
```

### 18.3. Validar saúde do Management Cluster

```bash
oc get nodes
```

```bash
oc get clusteroperators
```

```bash
oc get mcp
```

Confirme:

- Nodes necessários em estado Ready.
- Ausência de degradações relevantes.
- MachineConfigPools estáveis.
- Nenhuma atualização incompatível em andamento.

### 18.4. Confirmar a versão do OpenShift Virtualization

```bash
oc get csv -n openshift-cnv
```

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq '.status.versions'
```

Verifique as condições:

```bash
oc get hyperconverged kubevirt-hyperconverged \
  -n openshift-cnv \
  -o json | jq -r '
    .status.conditions[]
    | [
        .type,
        .status
      ]
    | @tsv
  '
```

### 18.5. Identificar instalações existentes de MCE ou RHACM

```bash
oc get csv -A | grep -Ei \
  'multicluster-engine|advanced-cluster-management'
```

```bash
oc get subscription -A | grep -Ei \
  'multicluster-engine|advanced-cluster-management'
```

Consulte os recursos registrados na API:

```bash
oc api-resources | grep -Ei \
  'multiclusterengine|multiclusterhub|hostedcluster|nodepool'
```

Essa verificação ajuda a identificar se já existe uma solução de gerenciamento instalada que precise ser considerada no planejamento.

### 18.6. Verificar disponibilidade dos catálogos

```bash
oc get catalogsource -n openshift-marketplace
```

```bash
oc get packagemanifests \
  -n openshift-marketplace | grep -Ei \
  'multicluster-engine|metallb'
```

A instalação definitiva do MCE e a seleção do canal correto serão realizadas na Aula 02, depois de confirmar os detalhes do catálogo e do procedimento correspondente à versão suportada.

### 18.7. Validar networking

```bash
oc get network.config.openshift.io cluster \
  -o json | jq '.status'
```

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o json | jq '.spec.routeAdmission'
```

```bash
oc get nodes \
  -L topology.kubernetes.io/zone \
  -L workload-profile
```

### 18.8. Validar storage

```bash
oc get storageclass

oc get storageprofile

oc get volumesnapshotclass
```

### 18.9. Validar virtualização e capacidade

```bash
oc get pods -n openshift-cnv

oc get vmi -A -o wide

oc get vmim -A

oc adm top nodes
```

### 18.10. Verificar o local-cluster após instalar o MCE

Esta verificação será realizada somente depois da instalação do Multicluster Engine.

```bash
oc get managedclusters local-cluster
```

A documentação estabelece que o MCE deve possuir pelo menos um cluster OpenShift gerenciado e informa que o `local-cluster` é importado automaticamente.

---

## 19. Checklist de preparação para Hosted Control Planes

A partir desta fase, utilizaremos três classificações para os requisitos.

| Classificação | Significado |
|---|---|
| Obrigatório | Requisito documentado para a arquitetura ou para a operação pretendida |
| Recomendado | Orientação de desempenho, segurança operacional ou disponibilidade |
| Condicional | Necessário dependendo das funcionalidades selecionadas |

### 19.1. Compatibilidade de versões

| Verificação | Classificação | Estado |
|---|---|---|
| Management Cluster 4.22 | Obrigatório para nosso projeto | ☐ |
| OpenShift Virtualization 4.22 | Obrigatório | ☐ |
| MCE 2.17 | Obrigatório para a combinação selecionada | ☐ |
| HyperShift distribuído pelo MCE | Obrigatório para produção | ☐ |
| Release do Hosted Cluster compatível | Obrigatório | ☐ |
| Arquitetura x86_64 compatível | Obrigatório para nosso laboratório | ☐ |
| Verificação do ConfigMap supported-versions | Recomendado após instalação | ☐ |

### 19.2. Infraestrutura do Management Cluster

| Verificação | Classificação | Estado |
|---|---|---|
| Management Cluster bare metal multinode | Obrigatório | ☐ |
| Acesso administrativo | Obrigatório | ☐ |
| OpenShift Virtualization operacional | Obrigatório | ☐ |
| Capacidade computacional suficiente | Obrigatório | ☐ |
| Distribuição entre failure domains | Recomendado | ☐ |
| Capacidade de manutenção N+1 | Recomendado | ☐ |
| Capacidade para perda de rack | Conforme requisito de disponibilidade | ☐ |

### 19.3. Networking

| Verificação | Classificação | Estado |
|---|---|---|
| OVN-Kubernetes como CNI padrão | Obrigatório | ☐ |
| Wildcard routes habilitadas | Obrigatório | ☐ |
| DNS configurado para os endpoints necessários | Obrigatório | ☐ |
| Load Balancing configurado | Obrigatório | ☐ |
| MetalLB preparado para o cenário KubeVirt | Obrigatório no roteiro adotado | ☐ |
| Firewall liberado conforme publicação | Obrigatório | ☐ |
| Latência máxima documentada de 200 ms atendida | Obrigatório | ☐ |
| MTU 9000 ou superior | Recomendado para desempenho ideal | ☐ |
| MTU 9000 ou superior para multiqueue | Condicional obrigatório | ☐ |
| Redes adicionais e NADs | Condicional | ☐ |

### 19.4. Storage

| Verificação | Classificação | Estado |
|---|---|---|
| StorageClass padrão no Management Cluster | Obrigatório | ☐ |
| Storage funcional para root disks | Obrigatório | ☐ |
| RWX para workers migráveis | Obrigatório para Live Migration | ☐ |
| VolumeMode Block | Recomendado | ☐ |
| Storage rápido para etcd hospedado | Recomendado pela documentação | ☐ |
| Mapeamento CSI compatível | Condicional | ☐ |
| Smart cloning para cache de imagens | Condicional obrigatório | ☐ |
| Migração real entre servidores homologada | Recomendado para produção | ☐ |

### 19.5. Gerenciamento e provisionamento

| Verificação | Classificação | Estado |
|---|---|---|
| Pull secret válido | Obrigatório | ☐ |
| Acesso às imagens de release | Obrigatório | ☐ |
| CLI hcp instalada | Obrigatório para nosso procedimento CLI | ☐ |
| Local-cluster registrado no MCE | Obrigatório | ☐ |
| Nome único do Hosted Cluster | Obrigatório | ☐ |
| Namespace administrativo adequado | Obrigatório | ☐ |
| Estratégia para ambientes disconnected | Condicional | ☐ |

---

## 20. Decisões de arquitetura para nosso treinamento

Com base nos requisitos estudados, proponho utilizar a seguinte configuração inicial durante as próximas aulas.

| Componente | Decisão |
|---|---|
| Management Cluster | OpenShift 4.22 Bare Metal |
| OpenShift Virtualization | 4.22 |
| Multicluster Engine | 2.17 independente |
| HyperShift Operator | Distribuído pelo MCE |
| Hosted Cluster inicial | hc-lab-01 |
| Release inicial | OpenShift 4.22 |
| Arquitetura | x86_64 |
| Workers iniciais | 3 |
| CPU por worker | 8 vCPUs, como referência de laboratório |
| Memória por worker | 32 GiB, como referência de laboratório |
| Root disk | 120 GiB, como referência de laboratório |
| Networking inicial dos workers | Pod Network padrão |
| Redes secundárias | Introduzidas após validação inicial |
| Provisionamento dos discos | StorageClass compatível com RWX Block |
| Cache de imagens | Avaliar conforme suporte a smart cloning |
| Load Balancer | MetalLB |
| Estratégia inicial de implantação | CLI hcp |
| Estratégia posterior | Manifests declarativos e GitOps |
| Acesso aos registries | Ambiente conectado como premissa inicial |

Essas decisões representam o desenho do laboratório. Os valores de recursos computacionais, endereçamento, nomes das StorageClasses e estratégia de conectividade ainda deverão ser adequados à infraestrutura real.

Os comandos apresentados nesta aula não foram executados em um Management Cluster real. A confirmação da compatibilidade documental 4.22 com MCE 2.17 também não substitui a validação da versão de manutenção e dos canais efetivamente disponibilizados no ambiente.

---

## 21. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

- [ ] Qual versão do MCE é indicada pela matriz oficial para um Management Cluster 4.22?
- [ ] Por que OpenShift Virtualization 4.22 deve utilizar OpenShift Container Platform 4.22?
- [ ] Quais versões de Hosted Clusters são suportadas pelo HyperShift distribuído pelo MCE 2.17?
- [ ] Por que Management Cluster e Hosted Clusters podem possuir versões diferentes?
- [ ] Qual é a origem da versão do Control Plane Operator?
- [ ] Qual é a finalidade do ConfigMap `supported-versions`?
- [ ] Preciso instalar o RHACM completo para utilizar Hosted Control Planes?
- [ ] Posso combinar NodePools KubeVirt e Agent Bare Metal no mesmo Hosted Cluster?
- [ ] Quais são os três consumidores principais de armazenamento dessa arquitetura?
- [ ] Por que precisamos diferenciar wildcard DNS de wildcard routes?
- [ ] Qual é o papel do MetalLB no Management Cluster?
- [ ] Quais são as recomendações de MTU para HCP sobre KubeVirt?
- [ ] Quais comunicações precisam ser consideradas no planejamento de firewall?
- [ ] Quais verificações devem ser realizadas antes da instalação do MCE?

O conhecimento mais importante desta aula é compreender que a compatibilidade de Hosted Control Planes envolve diferentes produtos e ciclos de vida.

Para nosso projeto, a combinação de referência está estabelecida em **OpenShift 4.22 + OpenShift Virtualization 4.22 + Multicluster Engine 2.17 + Hosted Clusters 4.22**.

---

## 22. Próxima aula

Na **Aula 02 — Instalação e configuração do Multicluster Engine e HyperShift Operator**, iniciaremos a implantação efetiva dos componentes de gerenciamento.

Estudaremos:

- Arquitetura operacional do MCE.
- Diferenças entre MCE independente e integrado ao RHACM.
- Validação dos canais e versões disponíveis.
- Instalação pelo console.
- Instalação pela CLI.
- Recursos Subscription, OperatorGroup e MultiClusterEngine.
- Configuração inicial do MCE.
- Registro do local-cluster.
- Habilitação e validação do HyperShift Operator.
- Namespaces e componentes instalados.
- Verificação do ConfigMap `supported-versions`.
- Troubleshooting inicial da instalação.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Container Platform 4.22 — Arquitetura e compatibilidade

1. [Support matrix for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_support_matrix_3)  
   Matriz oficial de compatibilidade entre Management Cluster, Multicluster Engine, HyperShift Operator, Hosted Clusters, plataformas e arquiteturas de CPU.

2. [Versioning for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)  
   Versionamento independente dos componentes, HyperShift Operator, CLI hcp, ConfigMap supported-versions e distribuição do Control Plane Operator.

3. [Introduction to hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_overview_4)  
   Plataformas suportadas, relacionamento entre Multicluster Engine e Red Hat Advanced Cluster Management e disponibilidade de Hosted Control Planes.

4. [Deploy hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-deploy_hosted_control_planes_intro)  
   Introdução à implantação de control planes hospedados em Management Clusters.

### Red Hat OpenShift Container Platform 4.22 — HCP sobre OpenShift Virtualization

5. [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)  
   Pré-requisitos de instalação, OVN-Kubernetes, wildcard routes, armazenamento, MTU, multiqueue, pull secrets, MCE e nomenclatura dos Hosted Clusters.

6. [Deploying hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)  
   Sequência geral de implantação, MetalLB, provisionamento de Hosted Clusters e configuração dos NodePools.

7. [OpenShift Virtualization firewall and port requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_virt_firewall_port_4)  
   Requisitos de comunicação para API, Ignition, OAuth, Konnectivity e publicação por NodePort e MetalLB.

8. [Storage for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2)  
   Seleção de StorageClasses para root disks, volumes de etcd e armazenamento das aplicações.

9. [Mapping KubeVirt CSI storage classes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_virt_map_storage)  
   Mapeamentos entre StorageClasses do Management Cluster e Hosted Clusters e requisitos de acesso RWX.

10. [Enabling KubeVirt VM image caching](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_image_caching_2)  
    Requisitos de armazenamento e clonagem para o cache de imagens dos workers KubeVirt.

11. [Live migration for compute nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_live_migration)  
    Requisitos de armazenamento compartilhado, migração dos workers e impactos da manutenção do Management Cluster.

### Red Hat OpenShift Virtualization 4.22

12. [OpenShift Virtualization update behavior](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/upgrade-conditional_virt_about_upgrading_virt)  
    Correspondência obrigatória entre versões minor do OpenShift Virtualization e OpenShift Container Platform, canais e estratégias de atualização.

13. [Volume and access modes for VM disks](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_about_storage_volumes_for_vm_disks)  
    Recomendação de RWX Block para armazenamento de máquinas virtuais e requisitos relacionados à Live Migration.

---

<a name="aula-02"></a>

## Aula 02 — Instalação e configuração do Multicluster Engine e HyperShift Operator

[↑ Voltar ao índice](#indice)

**Fase 4 — HyperShift e provisionamento de Hosted Clusters**  
**Versões de referência — OpenShift Container Platform 4.22 e Multicluster Engine 2.17**

---

## 1. Objetivo da aula

Na aula anterior, validamos a matriz de compatibilidade dos componentes necessários para implementar Hosted Control Planes sobre OpenShift Virtualization.

Estabelecemos a seguinte combinação para nosso ambiente.

| Componente | Versão |
|---|---|
| OpenShift Container Platform | 4.22 |
| OpenShift Virtualization | 4.22 |
| Multicluster Engine | 2.17 |
| HyperShift Operator | Distribuição incluída no MCE 2.17 |
| Hosted Clusters | 4.22 |

Nesta aula, iniciaremos a implantação da camada de gerenciamento responsável por provisionar os Hosted Clusters.

Ao final, você deverá conseguir:

- Compreender a arquitetura operacional do Multicluster Engine.
- Instalar o MCE 2.17 independentemente do RHACM.
- Realizar a instalação pelo console e pela CLI.
- Configurar o recurso `MultiClusterEngine`.
- Configurar o placement dos componentes nos nodes de infraestrutura.
- Compreender o registro do `local-cluster`.
- Validar a habilitação do HyperShift.
- Identificar os componentes responsáveis pela reconciliação.
- Verificar as versões de Hosted Clusters suportadas.
- Diagnosticar problemas iniciais da instalação.

> **Informação importante:** o HyperShift está habilitado por padrão no Multicluster Engine. Durante a instalação, vamos verificar sua configuração e confirmar se o Operator foi efetivamente implantado.

---

## 2. O papel do Multicluster Engine na arquitetura

O Multicluster Engine for Kubernetes é um componente responsável pelo gerenciamento do ciclo de vida de clusters Kubernetes e OpenShift.

Ele também faz parte da arquitetura do Red Hat Advanced Cluster Management (RHACM), mas pode ser instalado independentemente.

Para nossa infraestrutura, sua principal finalidade será disponibilizar e administrar os componentes necessários à utilização de Hosted Control Planes.

### 2.1. Arquitetura lógica

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster — OpenShift 4.22"]

        subgraph OLM["Operator Lifecycle Manager"]
            SUB["Subscription"]
            CSV["ClusterServiceVersion"]
        end

        MCEOP["Multicluster Engine Operator"]
        MCE["MultiClusterEngine CR"]

        subgraph MULTI["Gerenciamento multicluster"]
            LOCAL["ManagedCluster<br/>local-cluster"]
            ADDON["ManagedClusterAddOn<br/>hypershift-addon"]
        end

        subgraph HS["HyperShift"]
            HSO["HyperShift Operator"]
            SUP["ConfigMap supported-versions"]
        end

        subgraph FUTURE["Recursos dos futuros Hosted Clusters"]
            HC["HostedCluster"]
            NP["NodePool"]
            CPO["Control Plane Operator"]
        end

        SUB --> CSV
        CSV --> MCEOP

        MCE --> MCEOP

        MCEOP --> LOCAL
        MCEOP --> ADDON

        LOCAL --- ADDON

        ADDON --> HSO

        HSO --> SUP
        HSO --> HC
        HSO --> NP
        HSO --> CPO
    end
```

O diagrama apresenta as relações funcionais de gerenciamento e simplifica os mecanismos internos de reconciliação.

A instalação envolve três etapas principais:

1. O OLM instala o Multicluster Engine Operator.
2. O recurso `MultiClusterEngine` inicializa e configura a plataforma de gerenciamento.
3. O mecanismo de add-ons disponibiliza o HyperShift Operator no Management Cluster.

Essa separação será fundamental durante o troubleshooting.

---

## 3. MCE independente versus MCE integrado ao RHACM

Como você já possui experiência com ACM, é importante compreender o que será diferente em nossa instalação.

| Característica | MCE independente | RHACM |
|---|---|---|
| Gerenciamento do ciclo de vida de clusters | Sim | Sim |
| Multicluster Engine | Instalado diretamente | Integrado ao RHACM |
| HyperShift | Disponível | Disponível pelo MCE |
| Recurso `MultiClusterEngine` | Sim | Sim |
| Recurso `MultiClusterHub` | Não necessário | Parte da instalação do RHACM |
| Funcionalidades adicionais do RHACM | Fora do escopo da instalação independente | Disponíveis conforme configuração |

### 3.1. Instalação independente

```mermaid
flowchart TD
    OCP["OpenShift Container Platform"]
    OLM["OLM"]
    MCE["Multicluster Engine"]
    HS["HyperShift Operator"]

    HC1["Hosted Cluster 01"]
    HC2["Hosted Cluster 02"]

    OCP --> OLM
    OLM --> MCE
    MCE --> HS

    HS --> HC1
    HS --> HC2
```

### 3.2. Instalação integrada ao RHACM

```mermaid
flowchart TD
    OCP["OpenShift Container Platform"]
    OLM["OLM"]
    ACM["Red Hat Advanced Cluster Management"]
    MCH["MultiClusterHub"]
    MCE["Multicluster Engine"]
    HS["HyperShift Operator"]

    OCP --> OLM
    OLM --> ACM
    ACM --> MCH
    MCH --> MCE
    MCE --> HS
```

Para nosso treinamento, adotaremos o primeiro modelo.

Não instalaremos o RHACM completo nem criaremos um recurso `MultiClusterHub`.

### 3.3. Por que a documentação de MCE está dentro do RHACM?

A documentação do ciclo de vida de clusters com Multicluster Engine 2.17 está organizada dentro do conjunto documental do Red Hat Advanced Cluster Management for Kubernetes 2.17.

Consequentemente, algumas referências oficiais desta aula apontarão para a documentação do RHACM.

Os procedimentos utilizados correspondem à instalação independente do MCE.

---

## 4. Recursos e namespaces envolvidos

Antes de realizar a instalação, precisamos conhecer os recursos que encontraremos durante o processo.

### 4.1. Principais recursos Kubernetes

| Recurso | Finalidade |
|---|---|
| `Namespace` | Disponibilizar um projeto dedicado ao Operator |
| `OperatorGroup` | Definir o escopo de instalação do Operator |
| `Subscription` | Selecionar catálogo, pacote, canal e estratégia de atualização |
| `InstallPlan` | Representar as operações de instalação realizadas pelo OLM |
| `ClusterServiceVersion` | Representar a versão instalada do Operator |
| `MultiClusterEngine` | Configurar os componentes administrados pelo MCE |
| `ManagedCluster` | Representar um cluster registrado na plataforma |
| `ManagedClusterAddOn` | Representar um componente adicional associado a um cluster gerenciado |
| `HostedCluster` | Declarar um Hosted Cluster |
| `NodePool` | Declarar um conjunto de workers de um Hosted Cluster |
| `HostedControlPlane` | Representar a configuração do control plane hospedado |

### 4.2. Namespaces principais

| Namespace | Responsabilidade |
|---|---|
| `openshift-marketplace` | Catálogos utilizados pelo OLM |
| `multicluster-engine` | Instalação e componentes do MCE |
| `local-cluster` | Recursos associados ao gerenciamento do cluster local |
| `hypershift` | HyperShift Operator e configurações relacionadas |
| `openshift-cnv` | OpenShift Virtualization, instalado anteriormente |

Outros namespaces poderão ser criados pelos componentes habilitados no MCE.

O inventário efetivo deve ser realizado após a instalação.

### 4.3. Recursos com escopo de cluster

Observe que o recurso:

```yaml
apiVersion: multicluster.openshift.io/v1
kind: MultiClusterEngine
```

é administrado com escopo de cluster.

Por isso, sua definição não precisa de `metadata.namespace`.

A Subscription e o OperatorGroup, por outro lado, são recursos associados ao namespace de instalação.

Essa diferença é importante para organizar os manifests e o futuro gerenciamento por GitOps.

---

## 5. Pré-requisitos e verificações antes da instalação

A documentação do MCE 2.17 estabelece alguns requisitos específicos para instalação em um ambiente conectado.

### 5.1. Pré-requisitos gerais

- OpenShift Container Platform em versão suportada.
- Acesso administrativo ao cluster.
- CLI `oc` configurada.
- Permissão para criar namespaces.
- Acesso ao Red Hat OpenShift Software Catalog.
- Conectividade com `catalog.redhat.com`.
- Acesso às dependências e imagens necessárias ao Operator.
- Ausência de outra instalação do MCE no mesmo cluster.

### 5.2. Restrição importante — Management Cluster registrado em outro ACM

A documentação apresenta uma restrição que merece atenção especial em nosso cenário.

**Não é possível instalar o MCE em um cluster que possua um recurso ManagedCluster configurado em um cluster externo.**

Considere a seguinte arquitetura.

```mermaid
flowchart TB
    HUB["RHACM corporativo<br/>Hub Cluster"]

    MC["ManagedCluster<br/>mgmt-01"]

    MGMT["Management Cluster mgmt-01"]

    MCE["Nova instalação do MCE"]

    HUB --> MC
    MC --> MGMT

    MCE -.->|"Conflito de instalação"| MGMT

    style MCE fill:#fee2e2,stroke:#dc2626,color:#000
```

Se o Management Cluster que estamos preparando já estiver importado em um RHACM corporativo, essa condição precisa ser tratada antes da instalação independente do MCE.

A documentação orienta remover o recurso ManagedCluster correspondente do cluster externo antes de prosseguir.

Isso deverá ser planejado de acordo com os procedimentos de gerenciamento existentes, considerando políticas, automações e outras dependências desse registro.

Para uma verificação inicial, no contexto do hub corporativo:

```bash
oc get managedclusters
```

```bash
oc get managedcluster mgmt-01
```

O nome utilizado no ACM pode ser diferente do nome de instalação do cluster. Confirme a identidade do recurso antes de qualquer intervenção.

> **Atenção:** não remova o registro de um cluster corporativo automaticamente durante uma instalação. A desvinculação pode afetar funcionalidades de gerenciamento existentes e precisa ser tratada como uma mudança específica da infraestrutura.

---

### 5.3. Confirmando o contexto do Management Cluster

```bash
oc whoami
```

```bash
oc whoami --show-server
```

Resultado esperado no laboratório:

```text
https://api.mgmt-01.example.com:6443
```

Verifique a versão:

```bash
oc get clusterversion version
```

```bash
oc get clusterversion version \
  -o jsonpath='{.status.desired.version}{"\n"}'
```

Resultado esperado:

```text
4.22.z
```

### 5.4. Verificando se o MCE já está instalado

```bash
oc get csv -A | grep -Ei \
  'multicluster-engine|advanced-cluster-management'
```

```bash
oc get subscription -A | grep -Ei \
  'multicluster-engine|advanced-cluster-management'
```

```bash
oc api-resources | grep -Ei \
  'multiclusterengine|multiclusterhub'
```

Caso a API esteja disponível:

```bash
oc get multiclusterengine
```

```bash
oc get multiclusterhub
```

Se o último recurso não estiver registrado na API de uma instalação independente, isso pode ser esperado.

A documentação informa que somente uma instalação do MCE é permitida em cada cluster OpenShift.

### 5.5. Verificando o namespace de instalação

```bash
oc get namespace multicluster-engine
```

Se o namespace não existir, poderemos criá-lo durante a instalação.

Se já existir:

```bash
oc get all -n multicluster-engine
```

```bash
oc get operatorgroup,subscription,csv \
  -n multicluster-engine
```

Investigue a origem desse namespace.

A documentação orienta utilizar um namespace dedicado e selecionar outro nome quando `multicluster-engine` já estiver ocupado por uma instalação ou finalidade anterior.

Neste laboratório, utilizaremos:

```text
multicluster-engine
```

---

## 6. Validando o catálogo e o canal de instalação

Na Aula 01, confirmamos que a versão compatível com nosso Management Cluster é o MCE 2.17.

Agora precisamos verificar se essa versão está disponível no catálogo do próprio OpenShift.

### 6.1. Consultando o CatalogSource

```bash
oc get catalogsource -n openshift-marketplace
```

Exemplo ilustrativo:

```text
NAME                  DISPLAY                TYPE
redhat-operators      Red Hat Operators      grpc
certified-operators   Certified Operators    grpc
community-operators   Community Operators    grpc
```

Para consultar os detalhes:

```bash
oc get catalogsource redhat-operators \
  -n openshift-marketplace \
  -o yaml
```

### 6.2. Consultando o PackageManifest do MCE

O nome do pacote é:

```text
multicluster-engine
```

Execute:

```bash
oc get packagemanifests \
  -n openshift-marketplace \
  -l catalog=redhat-operators \
  -o jsonpath='{.items[?(@.metadata.name=="multicluster-engine")].status.channels[*].name}{"\n"}'
```

O canal que procuramos para nossa implantação é:

```text
stable-2.17
```

### 6.3. Consultando as versões disponíveis em cada canal

```bash
oc get packagemanifest multicluster-engine \
  -n openshift-marketplace \
  -o json | jq -r '
    .status.channels[]
    | [
        .name,
        .currentCSV
      ]
    | @tsv
  '
```

Exemplo ilustrativo:

```text
stable-2.17    multicluster-engine.v2.17.x
```

O valor exato da versão de manutenção dependerá das erratas disponibilizadas pelo catálogo.

### 6.4. O que fazer se stable-2.17 não estiver disponível?

Não selecione automaticamente um canal anterior.

Verifique:

- Saúde do CatalogSource `redhat-operators`.
- Versão efetiva do OpenShift.
- Disponibilidade do pacote `multicluster-engine`.
- Atualização do catálogo.
- Configuração do registry espelhado, em ambientes disconnected.
- Matriz de compatibilidade do MCE.

Como nosso objetivo é instalar o MCE 2.17 no OpenShift 4.22, a ausência do canal precisa ser investigada antes de continuar.

---

## 7. Planejamento de placement do MCE

Na Fase 2, definimos uma arquitetura contendo três servidores de infraestrutura e seis servidores dedicados à virtualização.

| Servidor | Função |
|---|---|
| infra-0 | Infraestrutura |
| infra-1 | Infraestrutura |
| infra-2 | Infraestrutura |
| worker-0 até worker-5 | Virtualização |

A documentação informa que, por padrão, os componentes do MCE são instalados nos workers do OpenShift sem configuração adicional.

Também existe um procedimento documentado para utilizar nodes de infraestrutura.

### 7.1. Arquitetura desejada

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster"]

        subgraph INFRA["Nodes de infraestrutura"]
            I0["infra-0"]
            I1["infra-1"]
            I2["infra-2"]

            MCE["MCE Operator e componentes"]
            HS["HyperShift Operator"]

            MCE --> I0
            MCE --> I1

            HS --> I2
        end

        subgraph WORKERS["Nodes de virtualização"]
            W0["worker-0"]
            W1["worker-1"]
            W2["worker-2"]
            W3["worker-3"]
            W4["worker-4"]
            W5["worker-5"]

            VMS["Workers virtuais dos Hosted Clusters"]

            VMS --> W0
            VMS --> W1
            VMS --> W2
            VMS --> W3
            VMS --> W4
            VMS --> W5
        end
    end
```

A separação apresentada representa o objetivo de placement dos componentes de gerenciamento. A distribuição dos control planes hospedados será tratada separadamente durante o provisionamento.

### 7.2. Verificando as labels de infraestrutura

```bash
oc get nodes \
  -l node-role.kubernetes.io/infra \
  -L topology.kubernetes.io/zone
```

Resultado esperado:

```text
NAME      STATUS   ROLES   ZONE
infra-0   Ready    infra   rack-a
infra-1   Ready    infra   rack-b
infra-2   Ready    infra   rack-c
```

### 7.3. Verificando os taints

```bash
oc get nodes \
  -l node-role.kubernetes.io/infra \
  -o json | jq '
    .items[]
    | {
        node: .metadata.name,
        taints: .spec.taints
      }
  '
```

A configuração utilizada no procedimento oficial de infraestrutura é:

```yaml
metadata:
  labels:
    node-role.kubernetes.io/infra: ""

spec:
  taints:
    - key: node-role.kubernetes.io/infra
      effect: NoSchedule
```

Nosso exemplo utilizará essa convenção.

Se os nodes do ambiente possuírem taints diferentes, a configuração deverá ser ajustada de acordo com os recursos efetivamente encontrados.

---

## 8. Instalação do MCE pelo console

Existem dois caminhos para realizar a instalação:

- Console do OpenShift.
- CLI utilizando manifests declarativos.

Eles são alternativas. Execute apenas um dos procedimentos de instalação.

Para nosso laboratório com servidores de infraestrutura dedicados, recomendo a CLI, pois permite declarar o placement antecipadamente.

Ainda assim, é importante conhecer o procedimento completo pelo console.

### 8.1. Acessando o Software Catalog

No console do Management Cluster, utilizando a perspectiva de administrador:

```text
Ecosystem
  └── Software Catalog
```

Pesquise por:

```text
multicluster engine
```

Selecione o Operator:

```text
multicluster engine for Kubernetes
```

Confirme que o Operator é disponibilizado pela Red Hat.

### 8.2. Configurando a instalação

Selecione **Install**.

Utilize os seguintes parâmetros:

| Parâmetro | Valor |
|---|---|
| Operator | multicluster engine for Kubernetes |
| Update channel | `stable-2.17` |
| Installed Namespace | `multicluster-engine` |
| Approval Strategy | Automatic ou Manual |
| Fonte | Red Hat Operators |

### 8.3. Automatic versus Manual

| Estratégia | Comportamento |
|---|---|
| Automatic | Aprova automaticamente as atualizações disponibilizadas dentro do canal selecionado |
| Manual | Exige aprovação dos InstallPlans correspondentes |

A documentação apresenta `Automatic` como opção padrão e permite selecionar `Manual` quando há necessidade de controlar o momento de aplicação das atualizações.

Uma atualização para outra versão minor exige a seleção do novo canal correspondente.

Para manter o exemplo alinhado ao procedimento oficial, utilizaremos `Automatic`.

Em produção, avalie a utilização de aprovação manual conforme o processo corporativo de gerenciamento de mudanças.

### 8.4. Criando a instância MultiClusterEngine

Depois da instalação do Operator:

```text
Installed Operators
  └── multicluster engine for Kubernetes
       └── MultiCluster Engine
            └── Create MultiClusterEngine
```

O template padrão apresentado na documentação é:

```yaml
apiVersion: multicluster.openshift.io/v1
kind: MultiClusterEngine
metadata:
  name: multiclusterengine
spec: {}
```

Para padronizar os comandos do nosso treinamento, utilizaremos o nome `mce`, também empregado no procedimento oficial de instalação do OpenShift 4.22.

Podemos utilizar a seguinte configuração:

```yaml
apiVersion: multicluster.openshift.io/v1
kind: MultiClusterEngine
metadata:
  name: mce

spec:
  overrides:
    components:
      - name: hypershift
        enabled: true
```

Clique em **Create**.

A documentação informa que a inicialização dos componentes pode levar até aproximadamente dez minutos.

Ao final, o recurso deve apresentar:

```text
Available
```

### 8.5. O que ainda precisa ser verificado?

Mesmo com a instância disponível, precisamos confirmar:

- Registro do `local-cluster`.
- Instalação do `hypershift-addon`.
- Deployment do HyperShift Operator.
- Disponibilidade das APIs.
- Placement dos componentes.
- ConfigMap de versões suportadas.

O restante da aula apresenta essas verificações.

---

## 9. Instalação do MCE pela CLI

Este será o procedimento de referência para nosso laboratório.

A instalação será dividida em dois manifests principais:

| Manifesto | Conteúdo |
|---|---|
| `01-mce-operator.yaml` | Namespace, OperatorGroup e Subscription |
| `02-mce-instance.yaml` | MultiClusterEngine |

Essa divisão permite aguardar a instalação do Operator e o registro da CRD antes de criar a instância.

---

### 9.1. Manifesto 01 — Instalação do Operator

O exemplo abaixo combina o procedimento oficial de instalação do MCE 2.17 com a configuração documentada para nodes de infraestrutura.

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: multicluster-engine

---

apiVersion: operators.coreos.com/v1
kind: OperatorGroup

metadata:
  name: multicluster-engine
  namespace: multicluster-engine

spec:
  targetNamespaces:
    - multicluster-engine

---

apiVersion: operators.coreos.com/v1alpha1
kind: Subscription

metadata:
  name: multicluster-engine
  namespace: multicluster-engine

spec:
  channel: stable-2.17

  name: multicluster-engine

  source: redhat-operators

  sourceNamespace: openshift-marketplace

  installPlanApproval: Automatic

  config:
    nodeSelector:
      node-role.kubernetes.io/infra: ""

    tolerations:
      - key: node-role.kubernetes.io/infra
        operator: Exists
        effect: NoSchedule
```

### 9.2. Entendendo o OperatorGroup

```yaml
spec:
  targetNamespaces:
    - multicluster-engine
```

O OperatorGroup estabelece o escopo de instalação utilizado pelo OLM para esse Operator.

A documentação orienta que cada namespace possua somente um OperatorGroup.

Mesmo com esse escopo de instalação, o MCE administra recursos de gerenciamento que podem possuir abrangência de cluster.

### 9.3. Entendendo a Subscription

```yaml
channel: stable-2.17
```

Seleciona o canal correspondente à versão minor 2.17.

```yaml
name: multicluster-engine
```

Identifica o pacote do catálogo.

```yaml
source: redhat-operators
sourceNamespace: openshift-marketplace
```

Identifica o CatalogSource responsável pela distribuição.

```yaml
installPlanApproval: Automatic
```

Permite a aprovação automática dos InstallPlans do canal selecionado.

### 9.4. Entendendo o placement da Subscription

```yaml
config:
  nodeSelector:
    node-role.kubernetes.io/infra: ""
```

Essa configuração direciona o Deployment do Operator administrado pelo OLM para os nodes de infraestrutura.

As tolerations permitem o agendamento nos nodes que possuem o taint correspondente.

Isso controla o placement do Operator instalado pela Subscription. Os componentes criados posteriormente ainda precisam de suas próprias configurações de placement.

---

### 9.5. Aplicando o manifesto

```bash
oc apply -f 01-mce-operator.yaml
```

Resultado esperado:

```text
namespace/multicluster-engine created
operatorgroup.operators.coreos.com/multicluster-engine created
subscription.operators.coreos.com/multicluster-engine created
```

### 9.6. Acompanhando o InstallPlan

```bash
oc get installplan -n multicluster-engine
```

```bash
oc get subscription -n multicluster-engine
```

```bash
oc get csv -n multicluster-engine -w
```

O resultado esperado é semelhante a:

```text
NAME                              DISPLAY                       PHASE
multicluster-engine.v2.17.x       multicluster engine           Succeeded
```

O sufixo `x` representa a versão de manutenção disponibilizada no catálogo.

Para obter informações detalhadas da Subscription:

```bash
oc get subscription multicluster-engine \
  -n multicluster-engine \
  -o json | jq '{
    channel: .spec.channel,
    currentCSV: .status.currentCSV,
    installedCSV: .status.installedCSV,
    state: .status.state,
    conditions: .status.conditions
  }'
```

### 9.7. Aguardando o registro da CRD

Antes de criar o recurso `MultiClusterEngine`, confirme que sua definição foi registrada na API.

```bash
oc wait \
  crd/multiclusterengines.multicluster.openshift.io \
  --for=create \
  --timeout=10m
```

Depois:

```bash
oc wait \
  crd/multiclusterengines.multicluster.openshift.io \
  --for=condition=Established \
  --timeout=5m
```

Confirme também o CSV:

```bash
oc get csv -n multicluster-engine
```

Somente prossiga quando o CSV estiver em `Succeeded` e a CRD estiver estabelecida.

---

## 10. Criando e configurando o MultiClusterEngine

A instalação pelo OLM disponibiliza o Operator e suas APIs.

Precisamos agora criar a instância que representa a configuração desejada da plataforma.

### 10.1. Manifesto 02 — Instância do MCE

```yaml
apiVersion: multicluster.openshift.io/v1
kind: MultiClusterEngine

metadata:
  name: mce

spec:
  nodeSelector:
    node-role.kubernetes.io/infra: ""

  overrides:
    components:
      - name: hypershift
        enabled: true
```

### 10.2. Entendendo o nodeSelector do MCE

```yaml
spec:
  nodeSelector:
    node-role.kubernetes.io/infra: ""
```

Esse campo segue o procedimento oficial de configuração de infraestrutura do MCE 2.17.

Compare com o seletor configurado anteriormente.

| Configuração | Responsabilidade |
|---|---|
| `Subscription.spec.config.nodeSelector` | Placement do Operator instalado pelo OLM |
| `MultiClusterEngine.spec.nodeSelector` | Placement dos componentes gerenciados pelo MCE que utilizam essa configuração |
| `AddOnDeploymentConfig` | Configurações específicas dos add-ons compatíveis |
| Deployment do HyperShift Operator | Deve ser verificado individualmente devido a uma limitação conhecida do MCE 2.17 |

A documentação também orienta configurar os seletores e tolerations dos add-ons conforme os procedimentos específicos de `AddOnDeploymentConfig`.

Portanto, os dois manifests apresentados constituem a configuração inicial de infraestrutura. A homologação precisa confirmar onde os add-ons realmente foram executados.

### 10.3. Entendendo o componente hypershift

```yaml
overrides:
  components:
    - name: hypershift
      enabled: true
```

Esse parâmetro declara explicitamente que a funcionalidade de Hosted Control Planes deve estar habilitada.

Mesmo sendo uma funcionalidade habilitada por padrão, mantemos a configuração explícita neste laboratório pelos seguintes motivos:

- Facilitar a leitura dos manifests.
- Documentar a finalidade do Management Cluster.
- Facilitar o gerenciamento declarativo futuro.

### 10.4. Aplicando o recurso

```bash
oc apply -f 02-mce-instance.yaml
```

Resultado esperado:

```text
multiclusterengine.multicluster.openshift.io/mce created
```

### 10.5. Acompanhando a inicialização

```bash
oc get mce -w
```

Para consultar especificamente a fase:

```bash
oc get multiclusterengine mce \
  -o jsonpath='{.status.phase}{"\n"}'
```

Estado final esperado:

```text
Available
```

O procedimento oficial do OpenShift 4.22 apresenta também uma espera automatizada.

```bash
oc wait multiclusterengine/mce \
  --for=jsonpath='{.status.phase}'=Available \
  --timeout=15m
```

### 10.6. Consultando os detalhes da reconciliação

```bash
oc describe multiclusterengine mce
```

```bash
oc get multiclusterengine mce \
  -o json | jq '.status'
```

```bash
oc get pods -n multicluster-engine -o wide
```

```bash
oc get events -n multicluster-engine \
  --sort-by=.metadata.creationTimestamp
```

O tempo de inicialização depende da disponibilidade das imagens, da capacidade do cluster e das condições dos componentes envolvidos.

---

## 11. Fluxo de reconciliação após a criação do MCE

Vamos acompanhar conceitualmente o que acontece depois da aplicação dos dois manifests.

```mermaid
sequenceDiagram
    participant ADM as Administrador
    participant API as OpenShift API
    participant OLM as OLM
    participant MCEO as MCE Operator
    participant LOCAL as local-cluster
    participant ADDON as hypershift-addon
    participant HS as HyperShift Operator

    ADM->>API: Cria Subscription
    OLM->>API: Resolve e instala o Operator
    OLM->>MCEO: Inicializa MCE Operator

    ADM->>API: Cria MultiClusterEngine

    MCEO->>API: Reconcilia componentes
    MCEO->>LOCAL: Disponibiliza gerenciamento local

    MCEO->>ADDON: Habilita funcionalidade HyperShift
    ADDON->>HS: Instala HyperShift Operator

    HS->>API: Disponibiliza APIs e informações de suporte

    ADM->>API: Valida recursos e condições
```

O fluxo apresenta as principais dependências funcionais e não representa rigorosamente a ordem temporal de todas as reconciliações internas.

### 11.1. Marcos que precisam ser verificados

| Etapa | Evidência |
|---|---|
| Operator instalado | CSV em Succeeded |
| API do MCE registrada | CRD estabelecida |
| Engine inicializado | `MultiClusterEngine.status.phase=Available` |
| Gerenciamento local disponível | ManagedCluster local-cluster |
| Add-on de HyperShift instalado | hypershift-addon Available |
| HyperShift operacional | Deployment disponível no namespace hypershift |
| Informações de compatibilidade disponíveis | ConfigMap supported-versions |

Essa sequência constitui nossa primeira metodologia de troubleshooting da instalação.

---

## 12. O que é o local-cluster?

Quando utilizamos MCE, o próprio cluster onde o mecanismo de gerenciamento está instalado pode ser representado como um cluster gerenciado.

Essa representação recebe, por padrão, o nome:

```text
local-cluster
```

### 12.1. Representação arquitetural

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster mgmt-01"]

        MCE["Multicluster Engine"]

        LOCAL["ManagedCluster<br/>local-cluster"]

        ADDON["ManagedClusterAddOn<br/>hypershift-addon"]

        HSO["HyperShift Operator"]

        MCE --> LOCAL
        LOCAL --> ADDON
        ADDON --> HSO
    end
```

O `local-cluster` representa o próprio Management Cluster dentro do modelo de gerenciamento multicluster.

Isso permite que o MCE utilize mecanismos de add-ons para disponibilizar o HyperShift Operator no próprio hub.

Durante as próximas aulas, também encontraremos recursos ManagedCluster associados aos Hosted Clusters gerenciados.

### 12.2. Validando o registro

```bash
oc get managedclusters
```

Exemplo ilustrativo:

```text
NAME            HUB ACCEPTED   MANAGED CLUSTER URL   JOINED   AVAILABLE
local-cluster   true           ...                   True     True
```

Para consultar especificamente:

```bash
oc get managedcluster local-cluster
```

### 12.3. Consultando as condições

```bash
oc get managedcluster local-cluster \
  -o json | jq -r '
    .status.conditions[]?
    | [
        .type,
        .status,
        (.reason // "-")
      ]
    | @tsv
  '
```

Em uma instalação saudável, esperamos encontrar indicações de que o cluster foi aceito, ingressou no gerenciamento e está disponível.

Para investigar problemas:

```bash
oc describe managedcluster local-cluster
```

```bash
oc get events -n local-cluster \
  --sort-by=.metadata.creationTimestamp
```

> **Importante:** um MCE em estado `Available` ainda exige a verificação do registro do cluster local e dos add-ons necessários à funcionalidade de HCP.

---

## 13. Habilitação e validação do HyperShift

O HyperShift é disponibilizado por meio dos mecanismos administrados pelo MCE.

A documentação 4.22 informa que a funcionalidade está habilitada por padrão.

Na versão 2.17, os componentes `hypershift` e `hypershift-local-hosting` também são documentados como habilitados por padrão.

### 13.1. Verificando a configuração declarada

```bash
oc get multiclusterengine mce \
  -o json | jq '
    .spec.overrides.components
  '
```

Para consultar somente os componentes relacionados ao HyperShift:

```bash
oc get multiclusterengine mce \
  -o json | jq '
    .spec.overrides.components[]?
    | select(
        .name == "hypershift"
        or .name == "hypershift-local-hosting"
      )
  '
```

No exemplo de instalação desta aula, esperamos encontrar:

```json
{
  "name": "hypershift",
  "enabled": true
}
```

Também podemos utilizar o JSONPath apresentado no procedimento oficial.

```bash
oc get multiclusterengine mce \
  -o jsonpath='{.spec.overrides.components[?(@.name=="hypershift")].enabled}{"\n"}'
```

Resultado esperado para nosso manifesto:

```text
true
```

A ausência de uma configuração explícita no array de overrides não significa necessariamente que o componente padrão esteja desabilitado.

A confirmação operacional deve ser realizada verificando o add-on e o Deployment correspondente.

---

### 13.2. Habilitando o HyperShift quando estiver desabilitado

O procedimento oficial apresenta um merge patch semelhante ao seguinte.

```bash
oc patch mce mce \
  --type=merge \
  -p '{
    "spec": {
      "overrides": {
        "components": [
          {
            "name": "hypershift",
            "enabled": true
          }
        ]
      }
    }
  }'
```

Nesse comando:

- O primeiro `mce` identifica o tipo de recurso.
- O segundo `mce` identifica o nome da nossa instância.

> **Cuidado:** um JSON merge patch substitui o conteúdo de arrays. Se `spec.overrides.components` já contiver outras personalizações, aplicar diretamente esse exemplo poderá remover as entradas existentes.

Para ambientes que já possuem personalizações, prefira examinar e editar o recurso preservando os demais componentes.

```bash
oc edit multiclusterengine mce
```

Localize ou acrescente a entrada correspondente:

```yaml
spec:
  overrides:
    components:
      - name: hypershift
        enabled: true
```

Mantenha as demais entradas já configuradas.

---

## 14. O hypershift-addon

Este é um dos componentes mais importantes para entender a relação entre MCE e HyperShift.

Quando a funcionalidade é habilitada, o MCE disponibiliza um ManagedClusterAddOn denominado:

```text
hypershift-addon
```

Esse add-on é associado ao `local-cluster`.

Seu agente participa da instalação do HyperShift Operator no hub de gerenciamento.

### 14.1. Verificando o add-on

```bash
oc get managedclusteraddons \
  -n local-cluster
```

Para consultar exclusivamente o HyperShift:

```bash
oc get managedclusteraddons \
  -n local-cluster \
  hypershift-addon
```

Exemplo de resultado saudável:

```text
NAME               AVAILABLE   DEGRADED   PROGRESSING
hypershift-addon   True        False      False
```

A apresentação das colunas pode variar conforme o estado e a versão instalada.

### 14.2. Aguardando a disponibilidade

```bash
oc wait \
  --for=condition=Available=True \
  managedclusteraddons/hypershift-addon \
  -n local-cluster \
  --timeout=5m
```

### 14.3. Inspecionando as condições

```bash
oc get managedclusteraddon hypershift-addon \
  -n local-cluster \
  -o json | jq '.status.conditions'
```

Para obter eventos e mensagens adicionais:

```bash
oc describe managedclusteraddon hypershift-addon \
  -n local-cluster
```

### 14.4. Interpretando os resultados

| Situação | Investigação prioritária |
|---|---|
| ManagedClusterAddOn inexistente | Configuração do MCE e registro do local-cluster |
| Available=False | Instalação do add-on ou seus componentes |
| Degraded=True | Mensagens de erro e condições reportadas |
| Progressing=True por período excessivo | Dependências de instalação, recursos e imagens |
| Available=True, mas Operator indisponível | Deployment e Pods no namespace hypershift |

A validação do add-on é uma etapa intermediária entre a configuração declarativa do MCE e o funcionamento efetivo do HyperShift.

---

## 15. Validando o HyperShift Operator

Depois que o `hypershift-addon` estiver disponível, devemos confirmar a instalação do Operator.

### 15.1. Verificando o namespace

```bash
oc get namespace hypershift
```

### 15.2. Verificando os Deployments

```bash
oc get deployments -n hypershift
```

A documentação do MCE 2.17 identifica o Deployment do HyperShift Operator com o nome:

```text
operator
```

Consulte:

```bash
oc get deployment operator -n hypershift
```

Acompanhe sua disponibilidade:

```bash
oc rollout status deployment/operator \
  -n hypershift \
  --timeout=5m
```

### 15.3. Verificando os Pods

```bash
oc get pods -n hypershift -o wide
```

Exemplo ilustrativo:

```text
NAME                        READY   STATUS    NODE
operator-xxxxxxxxxx-xxxxx   1/1     Running   infra-0
```

O número de réplicas e containers deve ser avaliado conforme a configuração efetivamente instalada.

### 15.4. Verificando a imagem utilizada

```bash
oc get deployment operator \
  -n hypershift \
  -o json | jq -r '
    .spec.template.spec.containers[]
    | [
        .name,
        .image
      ]
    | @tsv
  '
```

Essa consulta será útil para:

- Inventário da versão instalada.
- Correlação com a versão do MCE.
- Diagnóstico de problemas de acesso às imagens.
- Coleta de evidências.
- Análise futura de upgrades.

### 15.5. Consultando os logs

```bash
oc logs deployment/operator \
  -n hypershift \
  --all-containers=true \
  --since=30m \
  --timestamps
```

Procure por mensagens relacionadas a:

- Inicialização dos controllers.
- Registro de recursos.
- Falhas de reconciliação.
- Permissões.
- Erros de acesso à API.
- Recursos ou dependências indisponíveis.

---

## 16. Problema conhecido do MCE 2.17 — HyperShift em nodes incorretos

Esse assunto merece atenção especial para nossa arquitetura dedicada de infraestrutura.

A documentação de problemas conhecidos do Multicluster Engine 2.17 registra o seguinte comportamento:

Quando o MCE ou RHACM é instalado com configurações de seleção de nodes de infraestrutura, o Deployment do HyperShift Operator pode não receber automaticamente os `nodeSelector` e `tolerations` especificados.

Como consequência, os Pods do HyperShift Operator podem ser executados nos workers convencionais.

### 16.1. Cenário esperado versus cenário encontrado

```mermaid
flowchart TB
    subgraph INFRA["Nodes de infraestrutura"]
        MCE["MCE Operator"]
        EXPECTED["HyperShift Operator<br/>Local desejado"]
    end

    subgraph WORKERS["Workers de virtualização"]
        VMS["VMs dos Hosted Clusters"]
        ACTUAL["HyperShift Operator<br/>Possível localização incorreta"]
    end

    MCE -->|"Instalação pelo add-on"| ACTUAL

    ACTUAL -.->|"Correção de placement"| EXPECTED

    style ACTUAL fill:#fee2e2,stroke:#dc2626,color:#000
    style EXPECTED fill:#dcfce7,stroke:#16a34a,color:#000
```

### 16.2. Verificando a localização dos Pods

```bash
oc get pods -n hypershift -o wide
```

Considere o seguinte resultado ilustrativo:

```text
NAME                        READY   STATUS    NODE
operator-xxxxxxxxxx-xxxxx   1/1     Running   worker-3
```

Embora o Pod esteja saudável, ele não atende ao placement pretendido para nosso projeto.

Inspecione o Deployment:

```bash
oc get deployment operator \
  -n hypershift \
  -o json | jq '{
    nodeSelector: .spec.template.spec.nodeSelector,
    tolerations: .spec.template.spec.tolerations
  }'
```

### 16.3. Correção documentada pela Red Hat

A documentação do MCE 2.17 orienta realizar um patch manual no Deployment do HyperShift Operator após a instalação do add-on.

O exemplo oficial corresponde ao seguinte:

```bash
oc patch deployment operator \
  -n hypershift \
  --type=merge \
  -p '{
    "spec": {
      "template": {
        "spec": {
          "nodeSelector": {
            "node-role.kubernetes.io/infra": ""
          },
          "tolerations": [
            {
              "key": "node-role.kubernetes.io/infra",
              "operator": "Exists",
              "effect": "NoSchedule"
            }
          ]
        }
      }
    }
  }'
```

Essa correção está relacionada ao problema conhecido **ACM-24191**.

Antes de executar o patch, examine as tolerations existentes. O merge patch apresentado substitui o array de tolerations e precisa ser adaptado se houver configurações adicionais que devam ser preservadas.

### 16.4. Validando a correção

```bash
oc rollout status deployment/operator \
  -n hypershift \
  --timeout=5m
```

```bash
oc get pods -n hypershift -o wide
```

Resultado esperado para nosso desenho:

```text
NAME                        READY   STATUS    NODE
operator-xxxxxxxxxx-xxxxx   1/1     Running   infra-1
```

### 16.5. Implicações para operações futuras

Como esse ajuste é realizado diretamente em um Deployment administrado pela plataforma, recomendo incluir a verificação de placement nos procedimentos posteriores de atualização e reconciliação.

A documentação consultada fornece o workaround manual, mas não estabelece nesse procedimento uma garantia de persistência da alteração após todas as futuras atualizações.

Portanto, devemos verificar o resultado novamente após alterações relevantes do MCE.

> **Importante:** a localização do HyperShift Operator nos nodes de infraestrutura não determina automaticamente a localização dos futuros Hosted Control Planes ou dos workers virtuais. Esses recursos possuem mecanismos próprios de placement.

---

## 17. Validando as APIs do HyperShift

Após a instalação do Operator, precisamos verificar se as APIs necessárias à criação dos Hosted Clusters estão disponíveis.

### 17.1. Listando os recursos do API Group

```bash
oc api-resources \
  --api-group=hypershift.openshift.io
```

Entre os recursos fundamentais para esta arquitetura, devemos procurar:

```text
hostedclusters
hostedcontrolplanes
nodepools
```

### 17.2. Validando as CRDs

```bash
oc get crd | grep hypershift
```

Para consultar os recursos específicos:

```bash
oc get crd hostedclusters.hypershift.openshift.io
```

```bash
oc get crd hostedcontrolplanes.hypershift.openshift.io
```

```bash
oc get crd nodepools.hypershift.openshift.io
```

### 17.3. Consultando as versões das APIs

```bash
oc get crd hostedclusters.hypershift.openshift.io \
  -o json | jq '
    .spec.versions[]
    | {
        name: .name,
        served: .served,
        storage: .storage
      }
  '
```

Repita para o NodePool:

```bash
oc get crd nodepools.hypershift.openshift.io \
  -o json | jq '
    .spec.versions[]
    | {
        name: .name,
        served: .served,
        storage: .storage
      }
  '
```

Essa verificação será especialmente útil na Aula 06, quando estudaremos os manifests declarativos.

### 17.4. Explorando os recursos pelo oc explain

```bash
oc explain hostedcluster
```

```bash
oc explain hostedcluster.spec
```

```bash
oc explain nodepool.spec
```

```bash
oc explain nodepool.spec.platform.kubevirt
```

```bash
oc explain hostedcontrolplane.spec
```

O `oc explain` permite consultar os campos correspondentes às APIs disponíveis no cluster efetivamente instalado.

Essa é uma ferramenta importante para evitar a aplicação de manifests que utilizem parâmetros incompatíveis com o schema registrado.

### 17.5. Verificando a ausência de Hosted Clusters

```bash
oc get hostedclusters -A
```

```bash
oc get nodepools -A
```

```bash
oc get hostedcontrolplanes -A
```

Em uma instalação nova, antes de realizar qualquer provisionamento, o resultado esperado é:

```text
No resources found
```

Isso é perfeitamente normal.

Neste momento, instalamos a plataforma responsável por gerenciar esses recursos. Ainda não solicitamos a criação de nenhum Hosted Cluster.

---

## 18. Validando as versões suportadas pelo HyperShift

Conforme estudamos na Aula 01, o HyperShift Operator cria um ConfigMap que informa as versões de Hosted Clusters suportadas pelo componente instalado.

### 18.1. Consultando o ConfigMap

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o yaml
```

A estrutura apresentada na documentação é semelhante à seguinte:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: supported-versions
  namespace: hypershift

  labels:
    hypershift.openshift.io/supported-versions: "true"

data:
  supported-versions: '{"versions":["4.22"]}'
```

Esse é um exemplo de estrutura. A lista efetiva deve ser consultada no ambiente.

### 18.2. Listando somente as versões

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o json | jq -r '
    .data["supported-versions"]
    | fromjson
    | .versions[]
  '
```

Precisamos confirmar principalmente a presença de:

```text
4.22
```

A matriz oficial do MCE 2.17 também contempla Hosted Clusters 4.20 e 4.21.

### 18.3. Validação automatizada da versão desejada

Podemos transformar a consulta em uma verificação de preflight.

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o json | jq -e '
    .data["supported-versions"]
    | fromjson
    | .versions
    | index("4.22") != null
  '
```

Resultado esperado:

```text
true
```

Se o resultado for `false`, precisamos verificar:

- Versão instalada do MCE.
- Canal selecionado.
- Imagem do HyperShift Operator.
- Estado da reconciliação.
- Matriz de suporte.

> **Não edite manualmente o ConfigMap para acrescentar uma versão ausente.** Ele representa informações produzidas pelo HyperShift Operator. Alterar seu conteúdo não adiciona suporte à release desejada.

---

## 19. Segurança e controle de acesso ao MCE

A documentação de instalação do MCE 2.17 apresenta um alerta relevante sobre privilégios.

O Operator utiliza uma ServiceAccount associada a determinados privilégios administrativos de cluster. A documentação alerta que credenciais com acesso ao namespace de instalação podem obter privilégios administrativos por meio dessa estrutura.

Por isso, o namespace `multicluster-engine` deve ser considerado crítico para a segurança da plataforma.

### 19.1. Recursos que devem ser auditados

```bash
oc get rolebindings -n multicluster-engine
```

```bash
oc get serviceaccounts -n multicluster-engine
```

```bash
oc get rolebindings -n hypershift
```

```bash
oc get serviceaccounts -n hypershift
```

Para identificar ClusterRoleBindings que referenciam ServiceAccounts do namespace do MCE:

```bash
oc get clusterrolebindings -o json | jq -r '
  .items[]
  | . as $binding
  | .subjects[]?
  | select(
      .kind == "ServiceAccount"
      and .namespace == "multicluster-engine"
    )
  | [
      $binding.metadata.name,
      $binding.roleRef.name,
      .name
    ]
  | @tsv
'
```

### 19.2. Recomendações operacionais

Para nossa arquitetura, recomendo:

- Restringir a administração do namespace do MCE.
- Controlar permissões de alteração das Subscriptions.
- Restringir alterações no recurso MultiClusterEngine.
- Controlar acesso aos Secrets e kubeconfigs.
- Auditar permissões do namespace `hypershift`.
- Separar as responsabilidades dos administradores de infraestrutura e dos administradores dos Hosted Clusters.

Esse cuidado será ainda mais importante quando o Management Cluster começar a armazenar credenciais e recursos administrativos de diversos Hosted Clusters.

---

## 20. Troubleshooting da instalação

A principal estratégia de diagnóstico será identificar em qual etapa a instalação deixou de avançar.

### 20.1. Fluxograma de investigação

```mermaid
flowchart TD
    START["HyperShift indisponível"]

    SUB{"Subscription instalada?"}
    CSV{"CSV Succeeded?"}
    CRD{"CRD do MCE disponível?"}
    MCE{"MCE Available?"}
    LOCAL{"local-cluster disponível?"}
    ADDON{"hypershift-addon disponível?"}
    DEP{"Deployment operator saudável?"}
    API{"APIs do HyperShift disponíveis?"}

    A["Investigar catálogo e canal"]
    B["Investigar InstallPlan e OLM"]
    C["Investigar instalação do Operator"]
    D["Investigar reconciliação do MCE"]
    E["Investigar gerenciamento local"]
    F["Investigar configuração do add-on"]
    G["Investigar Pods, imagens e scheduling"]
    H["Investigar CRDs e reconciliação"]

    OK["Plataforma HyperShift operacional"]

    START --> SUB

    SUB -->|Não| A
    SUB -->|Sim| CSV

    CSV -->|Não| B
    CSV -->|Sim| CRD

    CRD -->|Não| C
    CRD -->|Sim| MCE

    MCE -->|Não| D
    MCE -->|Sim| LOCAL

    LOCAL -->|Não| E
    LOCAL -->|Sim| ADDON

    ADDON -->|Não| F
    ADDON -->|Sim| DEP

    DEP -->|Não| G
    DEP -->|Sim| API

    API -->|Não| H
    API -->|Sim| OK
```

---

### 20.2. Cenário 1 — Subscription não instala o Operator

Sintomas:

```text
Subscription    Existente
InstallPlan     Ausente ou pendente
CSV             Ausente
```

Investigue:

```bash
oc describe subscription multicluster-engine \
  -n multicluster-engine
```

```bash
oc get installplan -n multicluster-engine
```

```bash
oc get catalogsource -n openshift-marketplace
```

```bash
oc get events -n multicluster-engine \
  --sort-by=.metadata.creationTimestamp
```

Verifique:

- Existência do canal `stable-2.17`.
- Disponibilidade do pacote.
- Condições da Subscription.
- Aprovação do InstallPlan.
- Erros de resolução das dependências.
- Saúde do catálogo.
- Existência de outro OperatorGroup no namespace.

---

### 20.3. Cenário 2 — Erro ao criar o MultiClusterEngine

Exemplo de erro:

```text
no matches for kind "MultiClusterEngine"
in version "multicluster.openshift.io/v1"
```

Esse problema pode ocorrer quando o manifesto da instância é aplicado antes de o OLM concluir a instalação e estabelecer a API.

Valide:

```bash
oc get csv -n multicluster-engine
```

```bash
oc get crd multiclusterengines.multicluster.openshift.io
```

```bash
oc api-resources \
  --api-group=multicluster.openshift.io
```

Aguarde o estabelecimento da CRD:

```bash
oc wait \
  crd/multiclusterengines.multicluster.openshift.io \
  --for=condition=Established \
  --timeout=5m
```

Depois reaplique o recurso.

Esse é um dos motivos pelos quais separamos a instalação do Operator da criação do CR em arquivos distintos.

---

### 20.4. Cenário 3 — CSV Succeeded, mas MCE não fica Available

```bash
oc get mce
```

```bash
oc describe mce mce
```

```bash
oc get mce mce -o json | jq '.status'
```

Examine os componentes instalados:

```bash
oc get deployments -n multicluster-engine
```

```bash
oc get pods -n multicluster-engine -o wide
```

```bash
oc get events -n multicluster-engine \
  --sort-by=.metadata.creationTimestamp
```

Se algum Pod estiver em `Pending`:

```bash
oc describe pod <nome-do-pod> \
  -n multicluster-engine
```

Investigue especialmente:

- Labels dos nodes de infraestrutura.
- Taints e tolerations.
- CPU e memória disponíveis.
- Falhas de ImagePull.
- Configuração de proxy.
- Recursos remanescentes de instalações anteriores.

A documentação aborda procedimentos de limpeza para cenários de reinstalação. Eles envolvem APIs e webhooks de abrangência global e não devem ser executados como tentativa genérica de recuperação.

---

### 20.5. Cenário 4 — MCE disponível, mas local-cluster ausente

```bash
oc get managedclusters
```

```bash
oc get namespace local-cluster
```

```bash
oc get mce mce -o yaml
```

```bash
oc get events -A \
  --field-selector type=Warning \
  --sort-by=.metadata.creationTimestamp
```

Verifique:

- Estado dos componentes de gerenciamento.
- Configuração de importação local.
- Histórico de registro do cluster em outro hub.
- Condições e mensagens do MCE.
- Recursos remanescentes.

A ausência do `local-cluster` em nosso modelo pode impedir a conclusão do mecanismo de disponibilização do HyperShift.

---

### 20.6. Cenário 5 — local-cluster disponível, mas hypershift-addon ausente

```bash
oc get mce mce \
  -o json | jq '.spec.overrides.components'
```

```bash
oc get managedclusteraddons \
  -n local-cluster
```

```bash
oc get events -n local-cluster \
  --sort-by=.metadata.creationTimestamp
```

Verifique se a funcionalidade HyperShift foi desabilitada explicitamente.

Confirme também se existem personalizações anteriores de `hypershift-local-hosting`.

Se o componente estiver desabilitado, habilite-o preservando as demais configurações existentes.

---

### 20.7. Cenário 6 — HyperShift Operator em Pending

```bash
oc get pods -n hypershift -o wide
```

```bash
oc describe pod <operator-pod> -n hypershift
```

Consulte as restrições efetivas:

```bash
oc get deployment operator \
  -n hypershift \
  -o json | jq '{
    nodeSelector: .spec.template.spec.nodeSelector,
    tolerations: .spec.template.spec.tolerations,
    affinity: .spec.template.spec.affinity
  }'
```

Verifique os nodes de destino:

```bash
oc get nodes -l node-role.kubernetes.io/infra
```

Se o problema apareceu após a aplicação do workaround de placement, confirme se os nodes possuem exatamente as labels e os taints esperados.

---

### 20.8. Cenário 7 — Conflito com componentes Cluster API

O MCE 2.17 possui um problema conhecido relacionado aos seguintes componentes:

```text
hypershift
hypershift-local-hosting
cluster-api
cluster-api-provider-aws
```

A documentação alerta que a habilitação e posterior desabilitação de componentes Cluster API pode deixar CRDs de versões superiores no cluster, provocando conflitos durante a reativação do HyperShift local hosting.

Para verificar as personalizações existentes:

```bash
oc get mce mce -o json | jq '
  .spec.overrides.components[]?
  | select(
      .name == "hypershift"
      or .name == "hypershift-local-hosting"
      or .name == "cluster-api"
      or .name == "cluster-api-provider-aws"
    )
'
```

Esse cenário é particularmente relevante em ambientes reutilizados para diferentes modalidades de gerenciamento de clusters.

Para nosso laboratório KubeVirt, não habilitaremos componentes adicionais de gerenciamento AWS sem uma necessidade específica.

> **Atenção:** essa incompatibilidade documentada não deve ser interpretada como autorização para remover indiscriminadamente CRDs de Cluster API. Uma CRD pode possuir recursos dependentes e sua exclusão pode eliminar objetos existentes. Caso o cenário seja identificado, investigue a dependência e o procedimento de recuperação correspondente antes de qualquer remoção.

---

## 21. Checklist final de homologação do MCE e HyperShift

### 21.1. Operator Lifecycle Manager

- [ ] CatalogSource `redhat-operators` operacional.
- [ ] Pacote `multicluster-engine` disponível.
- [ ] Canal `stable-2.17` confirmado.
- [ ] Namespace dedicado criado.
- [ ] OperatorGroup configurado.
- [ ] Subscription instalada.
- [ ] InstallPlan concluído.
- [ ] CSV em Succeeded.
- [ ] CRD `MultiClusterEngine` estabelecida.

### 21.2. Multicluster Engine

- [ ] Ausência de outra instalação concorrente.
- [ ] Ausência de registro incompatível em hub externo.
- [ ] Recurso `MultiClusterEngine` criado.
- [ ] Versão 2.17 confirmada.
- [ ] `status.phase=Available`.
- [ ] Componentes necessários operacionais.
- [ ] Configurações de placement revisadas.
- [ ] Acesso administrativo aos namespaces controlado.

### 21.3. Local-cluster

- [ ] Recurso `ManagedCluster` local-cluster existente.
- [ ] Registro aceito.
- [ ] Cluster local disponível.
- [ ] Namespace local-cluster criado.
- [ ] ManagedClusterAddOns verificados.

### 21.4. HyperShift

- [ ] Funcionalidade HyperShift habilitada.
- [ ] Hypershift local hosting disponível.
- [ ] `hypershift-addon` instalado.
- [ ] Add-on disponível e sem degradação.
- [ ] Namespace `hypershift` existente.
- [ ] Deployment `operator` disponível.
- [ ] Pods do HyperShift em execução.
- [ ] Placement do HyperShift validado individualmente.
- [ ] Problema conhecido ACM-24191 avaliado.
- [ ] CRDs de HostedCluster disponíveis.
- [ ] CRDs de HostedControlPlane disponíveis.
- [ ] CRDs de NodePool disponíveis.
- [ ] ConfigMap `supported-versions` criado.
- [ ] Suporte à versão 4.22 confirmado.

---

## 22. Comandos essenciais para consulta rápida

### Instalação do MCE

```bash
oc get subscription -n multicluster-engine

oc get installplan -n multicluster-engine

oc get csv -n multicluster-engine

oc get pods -n multicluster-engine -o wide
```

### Estado do engine

```bash
oc get mce

oc describe mce mce

oc get mce mce -o json | jq '.status'
```

### Componentes habilitados

```bash
oc get mce mce \
  -o json | jq '.spec.overrides.components'
```

### Gerenciamento local

```bash
oc get managedclusters

oc describe managedcluster local-cluster

oc get managedclusteraddons -n local-cluster
```

### HyperShift add-on

```bash
oc get managedclusteraddon hypershift-addon \
  -n local-cluster
```

```bash
oc describe managedclusteraddon hypershift-addon \
  -n local-cluster
```

### HyperShift Operator

```bash
oc get deployment -n hypershift

oc get pods -n hypershift -o wide

oc logs deployment/operator \
  -n hypershift \
  --since=30m
```

### APIs

```bash
oc api-resources \
  --api-group=hypershift.openshift.io
```

```bash
oc get hostedclusters -A

oc get hostedcontrolplanes -A

oc get nodepools -A
```

### Versões suportadas

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o json | jq -r '
    .data["supported-versions"]
    | fromjson
    | .versions[]
  '
```

---

## 23. Estado esperado da arquitetura ao concluir a aula

Após executar e homologar os procedimentos apresentados, teremos a seguinte infraestrutura.

```mermaid
flowchart TB
    subgraph MGMT["Management Cluster — OpenShift 4.22"]

        subgraph VIRT["Virtualização — Fase 3"]
            HCO["HyperConverged"]
            KV["KubeVirt"]
            CDI["CDI"]
            NET["OVN / Multus / NMState"]
            STG["Storage CSI"]

            HCO --> KV
            HCO --> CDI
        end

        subgraph MCE["Multicluster Engine 2.17"]
            MCEO["MCE Operator"]
            CR["MultiClusterEngine"]
            LOCAL["local-cluster"]
            ADDON["hypershift-addon"]

            CR --> MCEO
            MCEO --> LOCAL
            LOCAL --> ADDON
        end

        subgraph HS["HyperShift"]
            HSO["HyperShift Operator"]
            API["APIs hypershift.openshift.io"]
            SUP["ConfigMap supported-versions"]

            HSO --> API
            HSO --> SUP
        end

        ADDON --> HSO

        subgraph NEXT["Próximas etapas"]
            METAL["MetalLB"]
            DNS["DNS e wildcard routes"]
            CLI["CLI hcp"]
            FIRST["Primeiro Hosted Cluster"]
        end

        HSO -.-> FIRST
        METAL -.-> FIRST
        DNS -.-> FIRST
        CLI -.-> FIRST
        KV -.-> FIRST
    end

    style VIRT fill:#dcfce7,stroke:#16a34a,color:#000
    style MCE fill:#dcfce7,stroke:#16a34a,color:#000
    style HS fill:#dcfce7,stroke:#16a34a,color:#000
    style NEXT fill:#fef3c7,stroke:#d97706,color:#000
```

Nesse momento, ainda não teremos:

- Hosted Clusters criados.
- Hosted Control Planes em execução.
- NodePools provisionados.
- Workers virtuais RHCOS criados pelo HyperShift.
- Aplicações executando dentro de Hosted Clusters.

Esses recursos serão criados somente após a preparação dos requisitos adicionais de publicação e provisionamento.

Os comandos e resultados apresentados nesta aula são exemplos administrativos para o laboratório. Nenhuma instalação foi executada em um cluster real.

---

## 24. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

- [ ] Qual é a diferença entre instalar o MCE independentemente e utilizar o RHACM?
- [ ] Por que não precisamos criar um MultiClusterHub?
- [ ] Qual é o canal de instalação do MCE 2.17?
- [ ] Qual é a diferença entre instalar o Operator e criar o recurso MultiClusterEngine?
- [ ] Por que precisamos aguardar a CRD antes de criar a instância do MCE?
- [ ] Qual é o impacto de um registro prévio do Management Cluster em um RHACM externo?
- [ ] Qual é a finalidade do local-cluster?
- [ ] Qual é a responsabilidade do hypershift-addon?
- [ ] Como o HyperShift Operator é instalado no Management Cluster?
- [ ] Como verificar se a funcionalidade HyperShift está habilitada?
- [ ] Qual é a diferença entre configurar o placement da Subscription e do MultiClusterEngine?
- [ ] Qual é o problema conhecido de placement do HyperShift no MCE 2.17?
- [ ] Como identificar as versões suportadas pelo HyperShift instalado?
- [ ] Como diagnosticar uma instalação na qual o MCE está disponível, mas o HyperShift não foi implantado?

Não precisamos aprofundar neste momento todos os componentes internos de gerenciamento multicluster disponíveis no MCE.

Para o nosso objetivo, é fundamental compreender a cadeia de dependências entre **OLM, MCE, local-cluster, hypershift-addon e HyperShift Operator**.

Essa cadeia será nossa referência sempre que ocorrer um problema na camada de gerenciamento dos Hosted Clusters.

---

## 25. Próxima aula

Na **Aula 03 — Preparação de DNS, wildcard routes, MetalLB e Load Balancing para HCP**, prepararemos os mecanismos de publicação necessários para provisionar nosso primeiro Hosted Cluster.

Estudaremos:

- Arquitetura de exposição dos endpoints de HCP.
- Papel do MetalLB no Management Cluster bare metal.
- Instalação e configuração do MetalLB Operator.
- IPAddressPool.
- L2Advertisement.
- Considerações sobre BGP.
- Planejamento dos endereços IP.
- DNS do Management Cluster e dos Hosted Clusters.
- Wildcard DNS e wildcard routes.
- Configuração do IngressController.
- Requisitos de firewall.
- Testes de funcionamento antes do provisionamento.

Manteremos o foco na configuração necessária para criar o primeiro Hosted Cluster. Os fluxos avançados de networking continuarão reservados para a Fase 5.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Multicluster Engine 2.17 — Documentação de gerenciamento de clusters

1. [Prepare to install multicluster engine operator](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.17/install-prepare_install_mce_connected_2)  
   Pré-requisitos de instalação independente, acesso ao catálogo, restrição de registro em clusters externos e limitação de uma instalação por cluster.

2. [Install while connected online](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.17/deploy-install_connected_2)  
   Procedimentos de instalação pelo Software Catalog e pela CLI, OperatorGroup, Subscription, aprovação de atualizações, criação do recurso MultiClusterEngine e considerações de segurança.

3. [Configure infrastructure nodes for multicluster engine operator](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.17/deploy-config_infra_nodes_mce_2)  
   Placement dos componentes em nodes de infraestrutura, labels, taints, tolerations e configuração da Subscription e da instância do MCE.

4. [HyperShift operator does not receive infrastructure node configuration](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.17/whats_new-mce_hypershift_infra_node)  
   Problema conhecido ACM-24191, ausência de propagação automática das configurações de infraestrutura e workaround por patch do Deployment do HyperShift Operator.

5. [HyperShift operator and Cluster API components conflict](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.17/whats_new-mce_hypershift_capi_conflict)  
   Componentes HyperShift habilitados por padrão e conflito documentado com componentes adicionais de Cluster API.

### Red Hat OpenShift Container Platform 4.22 — Hosted Control Planes

6. [Install the multicluster engine Operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-nw_dpf_installing_mce_operator)  
   Exemplo completo de instalação independente pela CLI, consulta aos canais disponíveis, Subscription `stable-2.17`, espera da CRD e habilitação explícita de HyperShift. O procedimento integra uma seção de implantação específica da plataforma e foi utilizado para complementar a documentação geral do MCE 2.17.

7. [Verifying the status of the hosted control plane feature](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_dc_verify_2)  
   Habilitação da funcionalidade Hosted Control Planes, instalação do hypershift-addon no local-cluster e validação das condições do add-on.

8. [Introduction to hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_overview_4)  
   Integração entre MCE e RHACM, utilização independente do Multicluster Engine e disponibilidade padrão de Hosted Control Planes.

9. [Versioning for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)  
   Distribuição do HyperShift Operator pelo MCE, APIs de gerenciamento e ConfigMap supported-versions.

10. [Support matrix for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_support_matrix_3)  
    Compatibilidade entre o Management Cluster OpenShift 4.22, MCE 2.17 e as versões suportadas de Hosted Clusters.

11. [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)  
    Requisitos específicos da plataforma KubeVirt, registro do local-cluster e preparação do Management Cluster.

---

<a name="aula-03"></a>

# Aula 03 — Preparação de DNS, Wildcard Routes, MetalLB e Load Balancing para HCP

[↑ Voltar ao índice](#indice)

**Fase 4 — HyperShift e provisionamento de Hosted Clusters**  
**Versões de referência — OpenShift Container Platform 4.22, OpenShift Virtualization 4.22 e MCE 2.17**

---

## 1. Objetivo da aula

Na aula anterior, instalamos o Multicluster Engine (MCE) e habilitamos o HyperShift Operator no Management Cluster.

Antes de provisionarmos nosso primeiro Hosted Cluster, precisamos preparar a infraestrutura responsável pela exposição dos serviços de rede.

Essa preparação envolve quatro elementos fundamentais.

- DNS dos Hosted Clusters.
- Configuração de Wildcard Routes no Management Cluster.
- Disponibilização de serviços do tipo `LoadBalancer` utilizando MetalLB.
- Comunicação entre clientes, Hosted Control Planes e workers KubeVirt.

Esses elementos possuem relação direta com a disponibilidade dos clusters hospedados, especialmente quando diversos Hosted Clusters compartilham a mesma infraestrutura física.

Ao final desta aula, você deverá ser capaz de:

- Planejar os endereços IP necessários para múltiplos Hosted Clusters.
- Compreender o comportamento padrão de DNS e Ingress do HyperShift sobre KubeVirt.
- Identificar quando utilizar domínios personalizados.
- Instalar e configurar o MetalLB.
- Configurar `IPAddressPool` e `L2Advertisement`.
- Habilitar Wildcard Routes.
- Compreender os requisitos de firewall.
- Validar a infraestrutura de Load Balancing antes do provisionamento.
- Diagnosticar problemas iniciais de alocação e conectividade.

Nesta aula, vamos concentrar nossos esforços na **preparação operacional da infraestrutura**. Os fluxos internos de networking, serviços espelhados, Konnectivity e publicação dos endpoints serão aprofundados na Fase 5.

---

## 2. Relembrando nossa arquitetura

Continuaremos utilizando o ambiente de referência das fases anteriores.

### 2.1. Management Cluster

| Componente | Configuração |
|---|---|
| Nome | `mgmt-01` |
| Base Domain | `example.com` |
| Plataforma | IPI Bare Metal |
| OpenShift | 4.22 |
| OpenShift Virtualization | 4.22 |
| MCE | 2.17 |
| RHACM | Não instalado |
| Control planes | 3 servidores físicos |
| Infra nodes | 3 servidores físicos |
| Workers de virtualização | 6 servidores físicos |
| CNI | OVN-Kubernetes |
| Machine Network | `192.168.10.0/24` |
| Pod Network | `10.128.0.0/14` |
| Service Network | `172.30.0.0/16` |

### 2.2. Endereçamento existente

| Componente | Endereço IP |
|---|---|
| Gateway | `192.168.10.1` |
| DNS primário | `192.168.10.2` |
| DNS secundário | `192.168.10.3` |
| NTP | `192.168.10.4` |
| API VIP | `192.168.10.5` |
| Ingress VIP | `192.168.10.6` |
| Provisioner | `192.168.10.7` |
| Bootstrap | `192.168.10.8` |
| Masters | `192.168.10.11-13` |
| Infra nodes | `192.168.10.21-23` |
| Workers | `192.168.10.31-36` |
| **Pool reservado para MetalLB** | **`192.168.10.200-229`** |

### 2.3. Hosted Clusters planejados

| Hosted Cluster | Finalidade | Workers virtuais |
|---|---|---:|
| `hc-lab-01` | Laboratório | 3 |
| `hc-dev-01` | Desenvolvimento | 3 |
| `hc-hml-01` | Homologação | 3 |
| `hc-prod-01` | Produção | 6 |
| `hc-prod-02` | Produção | 6 |
| **Total** | | **21** |

O primeiro cluster que provisionaremos será o `hc-lab-01`.

Os endereços IP, nomes e quantitativos apresentados nesta aula são exemplos de planejamento. Os comandos e resultados esperados precisam ser validados no ambiente real.

---

## 3. Por que precisamos de uma infraestrutura adicional de Load Balancing?

Em seu ambiente tradicional de OpenShift instalado via IPI no VMware, cada cluster possui sua própria infraestrutura de exposição de serviços.

Normalmente, você se preocupa com:

- Endpoint da API.
- Endpoint interno da API.
- Ingress das aplicações.
- Resolução DNS.
- Distribuição das requisições entre os nodes.
- Disponibilidade dos respectivos VIPs.

Quando utilizamos Hosted Control Planes, os mesmos requisitos funcionais continuam existindo.

A diferença está em onde os componentes são executados e como os endpoints são publicados.

### 3.1. Arquitetura tradicional

```mermaid
flowchart TB
    CLIENT[Administradores e aplicações]

    CLIENT --> API[API VIP]
    CLIENT --> ING[Ingress VIP]

    subgraph OCP[OpenShift tradicional]
        API --> M1[Master 01]
        API --> M2[Master 02]
        API --> M3[Master 03]

        ING --> R1[Router 01]
        ING --> R2[Router 02]

        R1 --> APP[Aplicações]
        R2 --> APP
    end
```

Cada cluster possui seus próprios nodes de control plane e sua própria infraestrutura de exposição.

### 3.2. Arquitetura com Hosted Control Planes

```mermaid
flowchart TB
    ADMIN[Administradores]
    USER[Usuários das aplicações]

    subgraph MGMT[Management Cluster Bare Metal]
        LB[MetalLB]
        ROUTER[Ingress Controller do Management Cluster]

        subgraph HCP1[Hosted Control Plane 01]
            API1[kube-apiserver]
            OAUTH1[OAuth]
            IGN1[Ignition]
        end

        subgraph HCP2[Hosted Control Plane 02]
            API2[kube-apiserver]
            OAUTH2[OAuth]
            IGN2[Ignition]
        end

        subgraph VIRT[OpenShift Virtualization]
            VM1[Workers virtuais HC01]
            VM2[Workers virtuais HC02]
        end

        LB --> API1
        LB --> API2

        ROUTER --> VM1
        ROUTER --> VM2

        VM1 --> API1
        VM2 --> API2
    end

    ADMIN --> LB
    USER --> ROUTER
```

O diagrama representa uma configuração com publicação de API por LoadBalancer e Ingress padrão dos Hosted Clusters. Outros serviços podem utilizar estratégias de publicação diferentes.

Observe que o Management Cluster passa a fornecer infraestrutura compartilhada para múltiplos clusters.

Isso inclui:

- Capacidade computacional.
- Storage.
- Rede das VMs.
- Serviços de Load Balancing.
- Infraestrutura de Ingress compartilhada, quando utilizado o comportamento padrão.
- Publicação dos endpoints dos Hosted Control Planes.

Consequentemente, falhas nessa infraestrutura podem afetar diversos Hosted Clusters simultaneamente.

> **Ponto importante**
>
> A documentação do OpenShift 4.22 estabelece que o MetalLB deve estar configurado antes da criação de Hosted Clusters na plataforma KubeVirt.

---

## 4. Quais endpoints precisamos disponibilizar?

Antes de configurar DNS ou MetalLB, precisamos distinguir os diferentes tipos de tráfego da arquitetura.

| Endpoint | Finalidade | Principais consumidores |
|---|---|---|
| Kubernetes API | Administração e comunicação com o control plane | `oc`, controllers, kubelets |
| OAuth | Autenticação | Administradores e usuários |
| Ignition | Inicialização dos workers | Máquinas virtuais RHCOS |
| Konnectivity | Comunicação entre control plane e rede dos workers | Componentes do Hosted Cluster |
| Ingress | Publicação das aplicações | Usuários e sistemas externos |
| Services LoadBalancer | Exposição direta de serviços | Aplicações e integrações externas |

Esses endpoints podem utilizar diferentes estratégias de publicação, dependendo da configuração do Hosted Cluster.

Entre elas estão:

- `LoadBalancer`.
- `NodePort`.
- `Route`.

Não devemos assumir que todos os componentes necessitam de um endereço IP externo individual.

Essa distinção será particularmente importante no dimensionamento do pool do MetalLB.

### 4.1. Separação entre API e Ingress

Existem duas necessidades arquiteturais diferentes.

**Acesso ao control plane**

```text
Administrador
     |
     v
Endpoint da API
     |
     v
kube-apiserver do Hosted Control Plane
```

**Acesso às aplicações**

```text
Usuário
     |
     v
Endpoint de Ingress
     |
     v
Ingress Controller do Hosted Cluster
     |
     v
Service
     |
     v
Pods das aplicações
```

Uma falha no acesso à API não significa automaticamente indisponibilidade das aplicações.

Da mesma maneira, uma falha na publicação do Ingress pode impedir o acesso às aplicações enquanto a API permanece disponível.

Essa separação é fundamental durante o troubleshooting.

---

## 5. Comportamento padrão de DNS dos Hosted Clusters KubeVirt

Uma característica interessante do HyperShift sobre OpenShift Virtualization é a possibilidade de aproveitar a infraestrutura de DNS e Ingress existente no Management Cluster.

A documentação do OpenShift 4.22 estabelece que, por padrão, os Hosted Clusters KubeVirt tornam-se subdomínios do domínio de aplicações do cluster que hospeda as máquinas virtuais.

### 5.1. DNS existente no Management Cluster

Durante a instalação IPI Bare Metal, configuramos os seguintes registros.

| Registro DNS | Destino |
|---|---|
| `api.mgmt-01.example.com` | `192.168.10.5` |
| `api-int.mgmt-01.example.com` | `192.168.10.5` |
| `*.apps.mgmt-01.example.com` | `192.168.10.6` |

O domínio de aplicações é:

```text
apps.mgmt-01.example.com
```

Podemos consultar essa configuração diretamente no cluster.

```bash
oc get ingresses.config.openshift.io cluster \
  -o jsonpath='{.spec.domain}{"\n"}'
```

Resultado esperado:

```text
apps.mgmt-01.example.com
```

Também podemos consultar o domínio do IngressController padrão.

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o jsonpath='{.status.domain}{"\n"}'
```

### 5.2. DNS padrão do Hosted Cluster

Ao criarmos o Hosted Cluster `hc-lab-01`, utilizando o comportamento padrão, seu domínio de aplicações será:

```text
*.apps.hc-lab-01.apps.mgmt-01.example.com
```

A composição segue o formato:

```text
*.apps.<hosted-cluster>.<domínio-de-ingress-do-management>
```

Para nossos cinco Hosted Clusters, teremos o seguinte planejamento.

| Hosted Cluster | Wildcard de aplicações |
|---|---|
| `hc-lab-01` | `*.apps.hc-lab-01.apps.mgmt-01.example.com` |
| `hc-dev-01` | `*.apps.hc-dev-01.apps.mgmt-01.example.com` |
| `hc-hml-01` | `*.apps.hc-hml-01.apps.mgmt-01.example.com` |
| `hc-prod-01` | `*.apps.hc-prod-01.apps.mgmt-01.example.com` |
| `hc-prod-02` | `*.apps.hc-prod-02.apps.mgmt-01.example.com` |

Por exemplo, uma aplicação chamada `financeiro`, publicada no cluster `hc-prod-01`, poderia utilizar o endereço:

```text
financeiro.apps.hc-prod-01.apps.mgmt-01.example.com
```

O acesso utilizaria HTTPS.

```text
https://financeiro.apps.hc-prod-01.apps.mgmt-01.example.com
```

### 5.3. Como o tráfego chega ao Hosted Cluster?

```mermaid
flowchart TB
    CLIENT[Cliente externo]

    DNS[DNS corporativo]

    VIP[Ingress VIP do Management Cluster<br/>192.168.10.6]

    subgraph MGMT[Management Cluster]
        ROUTER[Ingress Controller do Management]

        WR1[Wildcard Route HC-LAB]
        WR2[Wildcard Route HC-PROD]

        subgraph HC1[Hosted Cluster LAB]
            IR1[Ingress Controller LAB]
            APP1[Aplicações LAB]
        end

        subgraph HC2[Hosted Cluster PROD]
            IR2[Ingress Controller PROD]
            APP2[Aplicações PROD]
        end

        ROUTER --> WR1
        ROUTER --> WR2

        WR1 --> IR1
        WR2 --> IR2

        IR1 --> APP1
        IR2 --> APP2
    end

    CLIENT --> DNS
    DNS -. Resolução .-> VIP
    CLIENT --> VIP
    VIP --> ROUTER
```

Nesse modelo, o domínio solicitado permite selecionar o encaminhamento correspondente ao Hosted Cluster.

A infraestrutura de Ingress do Management Cluster participa da publicação das aplicações dos clusters hospedados.

Isso reduz a necessidade de criar um balanceador de Ingress dedicado para cada Hosted Cluster.

Também cria uma dependência compartilhada que deve ser considerada no planejamento de alta disponibilidade.

### 5.4. Limitação importante do comportamento padrão

A documentação do OpenShift 4.22 apresenta uma restrição explícita.

> **O Ingress padrão de Hosted Clusters sobre OpenShift Virtualization aceita somente tráfego HTTPS na porta 443. O tráfego HTTP sem criptografia na porta 80 é rejeitado.**

| Protocolo | Porta | Ingress padrão |
|---|---:|---|
| HTTPS | 443 | Permitido |
| HTTP | 80 | Rejeitado |

Essa limitação aplica-se ao comportamento padrão de Ingress dos Hosted Clusters KubeVirt.

É um aspecto que deve ser identificado antes de migrar aplicações existentes.

Considere, por exemplo:

- Aplicações legadas que utilizam apenas HTTP.
- Integrações com sistemas que não suportam TLS.
- Soluções que dependem de acesso direto à porta 80.
- Aplicações que exigem uma infraestrutura dedicada de Load Balancing.

Nesses casos, devemos avaliar a configuração personalizada de Ingress e DNS.

---

## 6. Wildcard DNS e Wildcard Route

Apesar de possuírem nomes semelhantes, são configurações realizadas em camadas diferentes.

Essa distinção é essencial para compreender o comportamento do HCP.

### 6.1. Wildcard DNS

O Wildcard DNS pertence à infraestrutura de resolução de nomes.

Exemplo:

```dns
*.apps.mgmt-01.example.com. 300 IN A 192.168.10.6
```

Quando um cliente consulta determinado nome de aplicação, o servidor DNS precisa retornar um endereço IP alcançável.

Exemplo:

```bash
dig +short console-openshift-console.apps.mgmt-01.example.com
```

Resultado esperado:

```text
192.168.10.6
```

Para o Hosted Cluster, devemos validar também a resolução de nomes com os níveis adicionais de subdomínio.

```bash
dig +short teste.apps.hc-lab-01.apps.mgmt-01.example.com
```

No cenário planejado, esperamos:

```text
192.168.10.6
```

Essa validação deve ser realizada efetivamente na infraestrutura DNS corporativa, especialmente quando existem delegações, zonas intermediárias ou configurações específicas de resolução.

### 6.2. Wildcard Route

A Wildcard Route pertence à camada de Ingress do OpenShift.

Ela permite que uma Route corresponda a múltiplos nomes pertencentes a determinado subdomínio.

Uma Route convencional utiliza um hostname específico.

```yaml
spec:
  host: financeiro.apps.mgmt-01.example.com
```

Uma Route com comportamento wildcard utiliza a política:

```yaml
spec:
  wildcardPolicy: Subdomain
```

No contexto do HyperShift, essa funcionalidade permite que o Ingress compartilhado encaminhe requisições destinadas aos domínios dos Hosted Clusters.

Para isso, o IngressController do Management Cluster precisa aceitar Wildcard Routes.

### 6.3. Comparação entre as duas configurações

| Característica | Wildcard DNS | Wildcard Route |
|---|---|---|
| Camada | DNS | Ingress |
| Responsável | Servidor DNS | OpenShift Ingress Controller |
| Função | Resolver nomes para endereços | Encaminhar requisições |
| Configuração | Zona DNS | Recursos do OpenShift |
| Problema típico | Nome não resolve | Requisição não encontra encaminhamento |
| Dependência para Ingress padrão do HCP | Sim | Sim |

É possível ter DNS funcionando corretamente e ainda assim não conseguir acessar uma aplicação.

Também é possível ter uma Route corretamente admitida pelo router e o cliente não conseguir resolver seu endereço.

---

## 7. Habilitando Wildcard Routes no Management Cluster

A habilitação de Wildcard Routes é um pré-requisito documentado para a implantação de Hosted Control Planes sobre OpenShift Virtualization.

### 7.1. Consultando os IngressControllers existentes

No Management Cluster:

```bash
oc get ingresscontroller \
  -n openshift-ingress-operator
```

Exemplo de resultado:

```text
NAME      AGE
default   30d
```

Consultar a configuração completa:

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o yaml
```

Consultar especificamente a política de admissão:

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o jsonpath='{.spec.routeAdmission}{"\n"}'
```

O campo que nos interessa é:

```yaml
spec:
  routeAdmission:
    wildcardPolicy: WildcardsAllowed
```

### 7.2. Salvando a configuração atual

Antes de alterar um recurso compartilhado por todas as aplicações do Management Cluster, recomendo registrar a configuração existente.

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o yaml > ingresscontroller-default-before-hcp.yaml
```

Esse arquivo poderá ser utilizado como referência durante uma análise de mudança ou eventual reversão.

### 7.3. Aplicando a configuração

A documentação apresenta a alteração do campo `routeAdmission` utilizando JSON Patch.

Para nosso procedimento, utilizaremos um Merge Patch equivalente, preservando outras propriedades eventualmente existentes dentro de `routeAdmission`.

```bash
oc patch ingresscontroller default \
  -n openshift-ingress-operator \
  --type=merge \
  -p '{
    "spec": {
      "routeAdmission": {
        "wildcardPolicy": "WildcardsAllowed"
      }
    }
  }'
```

Resultado esperado:

```text
ingresscontroller.operator.openshift.io/default patched
```

Essa alteração autoriza a admissão de Wildcard Routes pelo IngressController padrão.

Ela não cria registros DNS e também não provisiona os Hosted Clusters.

### 7.4. Validando a alteração

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o jsonpath='{.spec.routeAdmission.wildcardPolicy}{"\n"}'
```

Resultado esperado:

```text
WildcardsAllowed
```

Verifique as condições do IngressController.

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o jsonpath='{range .status.conditions[*]}{.type}{" = "}{.status}{"\n"}{end}'
```

Verifique também o ClusterOperator.

```bash
oc get clusteroperator ingress
```

Resultado esperado após a estabilização:

```text
NAME      VERSION   AVAILABLE   PROGRESSING   DEGRADED
ingress   4.22.x    True        False         False
```

Por fim, acompanhe os pods dos routers.

```bash
oc get pods -n openshift-ingress -o wide
```

### 7.5. Cuidados em produção

A alteração é realizada no IngressController do Management Cluster.

Portanto, possui alcance maior que um único Hosted Cluster.

Antes de aplicá-la em produção, recomendo avaliar:

- Quais equipes podem criar Routes no Management Cluster.
- Quais namespaces possuem autonomia para publicar aplicações.
- Políticas de admissão de Routes já existentes.
- Existência de outros IngressControllers.
- Capacidade e distribuição dos routers.
- Impacto potencial sobre aplicações compartilhadas.

A habilitação de Wildcard Routes aumenta a importância da governança dos recursos de Ingress.

---

## 8. Alternativa ao DNS padrão — Domínios personalizados

O comportamento padrão é conveniente para laboratórios e ambientes que aceitam a hierarquia DNS do Management Cluster.

Entretanto, muitas organizações possuem padrões próprios de nomenclatura.

Considere os seguintes endereços.

### Comportamento padrão

```text
financeiro.apps.hc-prod-01.apps.mgmt-01.example.com
```

### Domínio personalizado

```text
financeiro.apps.hc-prod-01.example.com
```

A documentação do OpenShift 4.22 permite definir um domínio base personalizado durante a criação do Hosted Cluster KubeVirt.

Esse procedimento envolve três etapas principais.

1. Criar o Hosted Cluster especificando o domínio base.
2. Criar o serviço de Load Balancing para o Ingress.
3. Configurar o Wildcard DNS correspondente.

### 8.1. Definição do domínio base

Durante o provisionamento, podemos utilizar o parâmetro:

```bash
--base-domain example.com
```

Exemplo conceitual do comando:

```bash
hcp create cluster kubevirt \
  --name hc-prod-01 \
  --base-domain example.com \
  ...
```

O comando está propositalmente incompleto. Estudaremos os demais parâmetros nas próximas aulas.

Nesse cenário, o domínio de aplicações planejado será:

```text
*.apps.hc-prod-01.example.com
```

### 8.2. Arquitetura com Ingress dedicado

```mermaid
flowchart TB
    USER[Clientes externos]

    DNS[DNS corporativo]

    subgraph MGMT[Management Cluster]
        MLB[MetalLB]

        LB1[LoadBalancer HC-PROD-01<br/>192.168.10.210]
        LB2[LoadBalancer HC-PROD-02<br/>192.168.10.211]

        subgraph VM1[Workers KubeVirt PROD-01]
            R1[Ingress Controller]
            APP1[Aplicações]
        end

        subgraph VM2[Workers KubeVirt PROD-02]
            R2[Ingress Controller]
            APP2[Aplicações]
        end

        MLB -. Alocação .-> LB1
        MLB -. Alocação .-> LB2

        LB1 --> R1
        LB2 --> R2

        R1 --> APP1
        R2 --> APP2
    end

    USER --> DNS
    USER --> LB1
    USER --> LB2
```

Nesse exemplo, os endereços `.210` e `.211` são ilustrativos. A criação dos registros deve considerar os IPs efetivamente atribuídos aos serviços.

### 8.3. Como o LoadBalancer alcança os workers?

A documentação descreve um Service do tipo `NodePort`, existente dentro do Hosted Cluster, responsável pela exposição do Ingress.

Seu nome é:

```text
router-nodeport-default
```

Namespace:

```text
openshift-ingress
```

Depois que o Hosted Cluster estiver provisionado, poderemos consultar as portas atribuídas.

```bash
oc --kubeconfig=hc-prod-01-kubeconfig \
  get service router-nodeport-default \
  -n openshift-ingress
```

Recuperar a porta HTTP:

```bash
oc --kubeconfig=hc-prod-01-kubeconfig \
  get service router-nodeport-default \
  -n openshift-ingress \
  -o jsonpath='{.spec.ports[?(@.name=="http")].nodePort}'
```

Recuperar a porta HTTPS:

```bash
oc --kubeconfig=hc-prod-01-kubeconfig \
  get service router-nodeport-default \
  -n openshift-ingress \
  -o jsonpath='{.spec.ports[?(@.name=="https")].nodePort}'
```

Suponha que tenhamos os seguintes resultados.

| Protocolo | NodePort ilustrativo |
|---|---:|
| HTTP | 31080 |
| HTTPS | 31443 |

Poderíamos criar o seguinte Service no **Management Cluster**, adaptando o exemplo da documentação.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hc-prod-01-apps
  namespace: clusters-hc-prod-01
spec:
  type: LoadBalancer

  selector:
    kubevirt.io: virt-launcher

  ports:
    - name: https-443
      protocol: TCP
      port: 443
      targetPort: 31443

    - name: http-80
      protocol: TCP
      port: 80
      targetPort: 31080
```

> **Atenção**
>
> Esse manifesto é um exemplo para utilização futura. O namespace, o seletor e os NodePorts precisam ser validados após o provisionamento do Hosted Cluster. Não devemos aplicar esse YAML agora.

O fluxo resultante seria:

```text
Cliente HTTPS
     |
     | TCP 443
     v
Service LoadBalancer no Management Cluster
     |
     | TCP 31443
     v
virt-launcher / VM Worker
     |
     v
NodePort do Hosted Cluster
     |
     v
Ingress Controller do Hosted Cluster
     |
     v
Aplicação
```

Depois de obter o endereço externo do LoadBalancer:

```bash
oc get service hc-prod-01-apps \
  -n clusters-hc-prod-01 \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}{"\n"}'
```

Supondo o resultado:

```text
192.168.10.210
```

Configuramos o DNS correspondente:

```dns
*.apps.hc-prod-01.example.com. 300 IN A 192.168.10.210
```

A documentação exige que essa resolução esteja disponível interna e externamente ao cluster.

### 8.4. Comparação entre os modelos

| Característica | Ingress padrão | Ingress personalizado |
|---|---|---|
| Domínio derivado do Management | Sim | Não obrigatório |
| Domínio próprio | Não | Sim |
| Wildcard Route compartilhada | Utilizada | Fluxo dedicado documentado |
| HTTP na porta 80 | Rejeitado | Pode ser publicado |
| HTTPS na porta 443 | Sim | Sim |
| LoadBalancer dedicado ao Ingress | Dispensado no fluxo padrão | Necessário no procedimento apresentado |
| Consumo adicional de IP | Menor | Maior |
| Configuração manual | Menor | Maior |
| Dependência do router do Management para aplicações | Sim | Evitada no fluxo dedicado |

### 8.5. Qual modelo utilizaremos?

Para nosso primeiro Hosted Cluster, utilizaremos o comportamento padrão.

Para os clusters de produção, minha recomendação é avaliar o uso de domínios personalizados, especialmente quando houver:

- Requisitos corporativos de nomenclatura.
- Necessidade de exposição HTTP.
- Necessidade de segregação do tráfego de Ingress.
- Requisitos específicos de certificados.
- Balanceadores dedicados.
- Requisitos de capacidade distintos entre ambientes.

Essa é uma recomendação de arquitetura para nosso cenário, e não uma exigência geral do produto.

---

## 9. DNS da API dos Hosted Clusters

Até aqui discutimos principalmente o domínio das aplicações.

Precisamos separar esse assunto do endereço utilizado para acessar a API Kubernetes.

O OpenShift 4.22 permite configurar um nome DNS externo para a API do Hosted Cluster diferente do endpoint interno utilizado durante o bootstrap dos nodes e na comunicação do control plane.

O campo utilizado no recurso `HostedCluster` é:

```yaml
spec:
  kubeAPIServerDNSName: api.hc-prod-01.example.com
```

O fragmento acima demonstra somente o campo de configuração do nome.

A utilização desse recurso exige:

- Um nome DNS resolvível.
- Um endereço de destino alcançável.
- Um certificado TLS válido que cubra o nome configurado.
- A configuração correspondente do certificado no HostedCluster.

Essa possibilidade é particularmente útil em ambientes com:

- DNS interno e externo diferentes.
- Split-horizon DNS.
- NAT.
- Certificados emitidos por autoridades certificadoras corporativas.
- Padronização dos endpoints administrativos.

Para nosso planejamento futuro, poderíamos desejar a seguinte nomenclatura.

| Hosted Cluster | DNS externo desejado para API |
|---|---|
| `hc-lab-01` | `api.hc-lab-01.example.com` |
| `hc-dev-01` | `api.hc-dev-01.example.com` |
| `hc-hml-01` | `api.hc-hml-01.example.com` |
| `hc-prod-01` | `api.hc-prod-01.example.com` |
| `hc-prod-02` | `api.hc-prod-02.example.com` |

> **Importante**
>
> Esses nomes são uma proposta de personalização. Não devemos presumir que serão criados automaticamente, nem associá-los antecipadamente a endereços arbitrários do MetalLB.

Na criação do primeiro Hosted Cluster, utilizaremos os endpoints fornecidos pelo provisionamento e analisaremos os valores efetivamente configurados.

---

## 10. O papel do MetalLB na arquitetura

Em ambientes Bare Metal, precisamos disponibilizar uma implementação capaz de atender aos Services do tipo `LoadBalancer`.

No nosso ambiente, essa responsabilidade será do MetalLB.

### 10.1. O problema que o MetalLB resolve

Considere o seguinte Service.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: minha-aplicacao
spec:
  type: LoadBalancer
  selector:
    app: minha-aplicacao
  ports:
    - port: 443
      targetPort: 8443
```

Ao criar esse recurso, esperamos que algum componente disponibilize um endereço externo para o serviço.

```bash
oc get service minha-aplicacao
```

Sem uma implementação capaz de atender ao LoadBalancer, podemos encontrar a seguinte situação:

```text
NAME              TYPE           CLUSTER-IP      EXTERNAL-IP
minha-aplicacao   LoadBalancer   172.30.20.10    <pending>
```

Com o MetalLB devidamente configurado, o Service pode receber um endereço externo.

```text
NAME              TYPE           CLUSTER-IP      EXTERNAL-IP
minha-aplicacao   LoadBalancer   172.30.20.10    192.168.10.200
```

A partir desse momento, precisamos garantir que o endereço seja anunciado e alcançável pelos clientes.

### 10.2. Componentes principais

| Componente | Responsabilidade |
|---|---|
| MetalLB Operator | Instalação e gerenciamento dos componentes do MetalLB |
| MetalLB CR | Declara a instância do MetalLB |
| Controller | Gerencia a atribuição de IPs aos Services |
| Speaker | Anuncia os endereços IP na rede |
| IPAddressPool | Define os endereços disponíveis |
| L2Advertisement | Define os pools anunciados em camada 2 |
| Service LoadBalancer | Solicita a exposição de um serviço |

### 10.3. Relacionamento entre os componentes

```mermaid
flowchart TB
    OP[MetalLB Operator]

    CR[MetalLB CR]

    CTRL[MetalLB Controller]

    POOL[IPAddressPool<br/>192.168.10.200-229]

    SVC[Service LoadBalancer]

    ADV[L2Advertisement]

    SP1[Speaker Node 01]
    SP2[Speaker Node 02]
    SP3[Speaker Node 03]

    NET[Rede física VLAN 10]

    OP --> CR
    CR --> CTRL
    CR --> SP1
    CR --> SP2
    CR --> SP3

    POOL --> CTRL
    SVC --> CTRL

    CTRL -. Atribui IP .-> SVC

    ADV --> SP1
    ADV --> SP2
    ADV --> SP3

    SP1 -. Anúncio do VIP .-> NET
```

Existem duas funções que devemos distinguir durante a administração.

**Alocação**

O controller seleciona um endereço disponível e o atribui ao Service.

**Anúncio**

O speaker torna esse endereço alcançável pela rede utilizando o mecanismo de anúncio configurado.

Essa distinção explica por que podemos encontrar um Service com `EXTERNAL-IP` atribuído e, mesmo assim, não conseguir acessá-lo.

---

## 11. Funcionamento do MetalLB em Layer 2

Utilizaremos o MetalLB em modo Layer 2, seguindo o procedimento apresentado pela documentação de implantação do HCP sobre OpenShift Virtualization.

Nesse modo, o MetalLB utiliza:

- ARP para IPv4.
- NDP para IPv6.

Para cada IP de serviço, um node assume a responsabilidade de responder pela resolução daquele endereço.

### 11.1. Exemplo de funcionamento

Considere três servidores físicos.

| Node | Endereço IP |
|---|---|
| `worker-0` | `192.168.10.31` |
| `worker-1` | `192.168.10.32` |
| `worker-2` | `192.168.10.33` |

Um Service recebe o endereço:

```text
192.168.10.200
```

Suponha que o speaker do `worker-1` seja responsável por anunciar esse endereço.

```mermaid
flowchart TB
    CLIENT[Cliente ou Gateway]

    SWITCH[Switch VLAN 10]

    subgraph N1[Worker 0]
        SP1[Speaker]
    end

    subgraph N2[Worker 1]
        SP2[Speaker responsável<br/>192.168.10.200]
    end

    subgraph N3[Worker 2]
        SP3[Speaker]
    end

    CLIENT --> SWITCH

    SWITCH --> N1
    SWITCH --> N2
    SWITCH --> N3

    SP2 -. Resposta ARP .-> CLIENT
```

Quando ocorre uma consulta ARP para `192.168.10.200`, o speaker responsável responde utilizando o endereço MAC correspondente ao node anunciante.

O tráfego destinado ao VIP é encaminhado para esse servidor.

A infraestrutura de Services do cluster realiza o encaminhamento aos endpoints correspondentes.

### 11.2. O IP precisa estar configurado na interface física?

No planejamento apresentado pela documentação para Layer 2, os endereços são disponibilizados pelo pool e anunciados pelos speakers.

Não devemos configurar previamente os IPs do pool como endereços estáticos individuais nos servidores físicos.

Também não precisamos criar uma interface dedicada para cada Hosted Cluster.

O requisito fundamental é que o pool pertença à rede apropriada dos nodes anunciantes e exista conectividade entre os clientes e essa rede.

### 11.3. O que acontece quando o servidor anunciante falha?

Considere uma falha física no `worker-1`.

```mermaid
flowchart TB
    CLIENT[Cliente ou Gateway]

    SWITCH[Switch VLAN 10]

    W1[Worker 0<br/>Novo anunciante]
    W2[Worker 1<br/>Indisponível]
    W3[Worker 2]

    CLIENT --> SWITCH

    SWITCH --> W1
    SWITCH -. Falha .-> W2
    SWITCH --> W3

    W1 -. Novo anúncio do VIP .-> CLIENT

    style W2 fill:#f8d7da,stroke:#dc3545,color:#000
    style W1 fill:#d4edda,stroke:#28a745,color:#000
```

A documentação estabelece que, no modo Layer 2, o failover ocorre automaticamente para outro node quando o anunciante se torna indisponível.

O endereço externo do Service permanece o mesmo.

Entretanto, devemos considerar a convergência da rede e a possibilidade de interrupção temporária das conexões durante a falha.

### 11.4. Limitação de capacidade do Layer 2

Um aspecto particularmente importante para produção é que, no modo Layer 2, o tráfego destinado a um IP de serviço passa por um único node anunciante em determinado momento.

Isso significa que possuir seis servidores físicos não implica que o tráfego de um único VIP utilizará simultaneamente as seis interfaces físicas.

| Característica | MetalLB Layer 2 |
|---|---|
| Configuração de roteadores BGP | Dispensada |
| Protocolo IPv4 | ARP |
| Protocolo IPv6 | NDP |
| Anunciantes simultâneos por IP | Um |
| Failover automático | Sim |
| Dependência de conectividade Layer 2 | Sim |
| Possível concentração de tráfego | Sim |

Para nosso laboratório, Layer 2 é uma escolha adequada.

Para ambientes com grandes volumes de tráfego, será importante avaliar posteriormente BGP e outras alternativas de distribuição de tráfego, considerando a infraestrutura de rede disponível.

---

## 12. Planejamento do pool de endereços IP

Reservaremos o seguinte intervalo:

```text
192.168.10.200 - 192.168.10.229
```

Total:

```text
30 endereços IPv4
```

### 12.1. Requisitos para o intervalo

Antes de configurar o pool, devemos garantir que os endereços:

- Estejam disponíveis.
- Pertençam à rede apropriada dos nodes anunciantes.
- Não estejam atribuídos a servidores físicos.
- Não estejam atribuídos a outros balanceadores.
- Estejam excluídos do escopo DHCP.
- Não sejam utilizados pelos VIPs existentes do Management Cluster.
- Sejam alcançáveis pelas redes consumidoras.
- Estejam registrados no inventário de endereçamento da organização.

### 12.2. Rede física proposta

```mermaid
flowchart TB
    GW[Gateway<br/>192.168.10.1]

    VLAN[VLAN 10<br/>192.168.10.0/24]

    MASTER[Masters<br/>.11 até .13]

    INFRA[Infra nodes<br/>.21 até .23]

    WORKER[Workers<br/>.31 até .36]

    APIVIP[API VIP Management<br/>.5]

    INGVIP[Ingress VIP Management<br/>.6]

    POOL[MetalLB IPAddressPool<br/>.200 até .229]

    GW --> VLAN

    VLAN --> MASTER
    VLAN --> INFRA
    VLAN --> WORKER
    VLAN --> APIVIP
    VLAN --> INGVIP
    VLAN --> POOL
```

Observe que estamos utilizando a Machine Network para o pool do MetalLB.

Não estamos utilizando:

```text
10.128.0.0/14
```

Nem:

```text
172.30.0.0/16
```

Essas redes possuem outras finalidades dentro da arquitetura do OpenShift.

### 12.3. Quantos endereços IP cada Hosted Cluster consome?

Não existe um valor único que possamos aplicar indiscriminadamente a todos os Hosted Clusters.

O consumo depende de:

- Estratégia de publicação da API.
- Estratégia de publicação dos demais serviços do control plane.
- Utilização de Ingress padrão ou dedicado.
- Quantidade de Services do tipo LoadBalancer criados pelas aplicações.
- Configurações específicas de exposição dos serviços.

Para planejamento, podemos elaborar uma estimativa inicial.

| Finalidade | Quantidade estimada |
|---|---:|
| APIs de cinco Hosted Clusters usando LoadBalancer | 5 |
| Ingress dedicado para dois clusters de produção | 2 |
| Services adicionais de aplicações | 10 |
| Reserva operacional e crescimento | 13 |
| **Total** | **30** |

Essa tabela representa um exercício de dimensionamento. Ela não estabelece a quantidade oficial de endereços exigida pelo HyperShift.

Precisaremos conferir o consumo real após o provisionamento do primeiro cluster.

### 12.4. O risco dos Services LoadBalancer criados nos Hosted Clusters

Esse é um dos pontos mais importantes da aula.

A documentação do OpenShift 4.22 informa que, quando um Service do tipo `LoadBalancer` é criado em um Hosted Cluster sobre OpenShift Virtualization, um Service LoadBalancer espelhado é criado e configurado automaticamente no Management Cluster.

Consequentemente, os Hosted Clusters podem utilizar a mesma infraestrutura de Load Balancing configurada no Management Cluster.

```mermaid
flowchart TB
    subgraph HC1[Hosted Cluster 01]
        S1[Service LoadBalancer<br/>Aplicação A]
    end

    subgraph HC2[Hosted Cluster 02]
        S2[Service LoadBalancer<br/>Aplicação B]
    end

    subgraph MGMT[Management Cluster]
        MS1[Service espelhado A]
        MS2[Service espelhado B]

        MLB[MetalLB Controller]

        POOL[Pool compartilhado<br/>30 IPs]

        MS1 --> MLB
        MS2 --> MLB

        MLB --> POOL
    end

    S1 -. Espelhamento .-> MS1
    S2 -. Espelhamento .-> MS2
```

Imagine que uma equipe de desenvolvimento crie 20 Services do tipo LoadBalancer dentro do `hc-dev-01`.

Se esses serviços consumirem endereços do mesmo pool utilizado pelos demais clusters, poderemos comprometer a capacidade de provisionar novos serviços ou Hosted Clusters.

> **Risco de produção**
>
> O esgotamento de um pool compartilhado pode produzir impacto entre ambientes administrativamente independentes.

Portanto, recomendo estabelecer desde o início:

- Monitoramento da utilização do pool.
- Inventário dos LoadBalancers.
- Governança sobre a criação de Services externos.
- Reserva de capacidade para novos Hosted Clusters.
- Avaliação futura de pools separados e políticas de alocação.

A configuração avançada de segregação precisa considerar como os Services são efetivamente criados e espelhados pelo HyperShift.

---

## 13. Verificações antes da instalação do MetalLB

Todos os comandos desta seção devem ser executados no Management Cluster.

### 13.1. Confirmar o contexto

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

### 13.2. Confirmar a versão

```bash
oc get clusterversion
```

```bash
oc version
```

### 13.3. Verificar a saúde do cluster

```bash
oc get clusteroperators
```

```bash
oc get nodes -o wide
```

Os componentes relevantes devem estar disponíveis e os nodes devem estar `Ready`.

### 13.4. Verificar se o MetalLB já está instalado

```bash
oc get csv -A | grep -i metallb
```

```bash
oc get subscription -A | grep -i metallb
```

```bash
oc get namespace metallb-system
```

Se o MetalLB já estiver instalado, devemos analisar a configuração existente antes de criar novos recursos.

### 13.5. Verificar o catálogo de Operators

```bash
oc get packagemanifest metallb-operator \
  -n openshift-marketplace
```

Consultar o canal disponível:

```bash
oc get packagemanifest metallb-operator \
  -n openshift-marketplace \
  -o jsonpath='{.status.defaultChannel}{"\n"}'
```

O procedimento documentado utiliza o canal:

```text
stable
```

---

## 14. Instalando o MetalLB Operator pela console

A documentação do OpenShift 4.22 disponibiliza procedimentos de instalação pela console e pela CLI.

Utilize apenas um dos métodos.

### Passo 1 — Acessar o catálogo

Na console do Management Cluster:

```text
Ecosystem
  └── Software Catalog
```

### Passo 2 — Pesquisar o Operator

Pesquisar por:

```text
MetalLB
```

Selecionar o MetalLB Operator disponibilizado pela Red Hat.

### Passo 3 — Instalar

Clique em:

```text
Install
```

O procedimento oficial orienta aceitar as configurações padrão.

A instalação deverá ocorrer no namespace:

```text
metallb-system
```

### Passo 4 — Validar

Acesse:

```text
Ecosystem
  └── Installed Operators
```

Selecione o namespace:

```text
metallb-system
```

Resultado esperado:

```text
MetalLB Operator    Succeeded
```

> **Importante**
>
> A instalação do Operator representa apenas a primeira etapa. Ainda precisamos criar a instância do MetalLB, o pool de endereços e a configuração de anúncio.

---

## 15. Instalando o MetalLB Operator pela CLI

Este será o método utilizado em nosso laboratório por permitir maior facilidade de reprodução e futura integração com GitOps.

### 15.1. Criar o namespace

Arquivo sugerido:

```text
01-metallb-namespace.yaml
```

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: metallb-system
```

Aplicar:

```bash
oc apply -f 01-metallb-namespace.yaml
```

Validar:

```bash
oc get namespace metallb-system
```

### 15.2. Criar o OperatorGroup

Arquivo:

```text
02-metallb-operatorgroup.yaml
```

```yaml
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: metallb-operator
  namespace: metallb-system
```

Aplicar:

```bash
oc apply -f 02-metallb-operatorgroup.yaml
```

Validar:

```bash
oc get operatorgroup -n metallb-system
```

Resultado esperado:

```text
NAME                AGE
metallb-operator    10s
```

Estamos seguindo o exemplo oficial de instalação do MetalLB Operator pela CLI.

### 15.3. Criar a Subscription

Arquivo:

```text
03-metallb-subscription.yaml
```

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: metallb-operator-sub
  namespace: metallb-system
spec:
  channel: stable
  name: metallb-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  installPlanApproval: Automatic
```

| Campo | Finalidade |
|---|---|
| `channel` | Canal de atualização do Operator |
| `name` | Pacote instalado pelo OLM |
| `source` | Catálogo oficial da Red Hat |
| `sourceNamespace` | Namespace do catálogo |
| `installPlanApproval` | Política de aprovação dos InstallPlans |

Utilizaremos aprovação automática no laboratório. Em produção, essa escolha deve seguir a política de mudanças da organização.

Aplicar:

```bash
oc apply -f 03-metallb-subscription.yaml
```

### 15.4. Acompanhar a instalação

```bash
oc get subscription -n metallb-system
```

```bash
oc get installplan -n metallb-system
```

```bash
oc get csv -n metallb-system -w
```

Ou consultar diretamente a fase do CSV:

```bash
oc get clusterserviceversion \
  -n metallb-system \
  -o custom-columns=NAME:.metadata.name,PHASE:.status.phase
```

Resultado esperado:

```text
NAME                             PHASE
metallb-operator.<versão>        Succeeded
```

### 15.5. Validar os CRDs

```bash
oc get crd | grep metallb.io
```

Entre os recursos esperados para nossa configuração, devemos encontrar:

```text
metallbs.metallb.io
ipaddresspools.metallb.io
l2advertisements.metallb.io
```

Podemos aguardar explicitamente o estabelecimento dos CRDs.

```bash
oc wait \
  --for=condition=Established \
  crd/metallbs.metallb.io \
  --timeout=300s
```

```bash
oc wait \
  --for=condition=Established \
  crd/ipaddresspools.metallb.io \
  --timeout=300s
```

```bash
oc wait \
  --for=condition=Established \
  crd/l2advertisements.metallb.io \
  --timeout=300s
```

---

## 16. Criando a instância do MetalLB

Agora precisamos solicitar ao Operator a implantação dos componentes funcionais do MetalLB.

### 16.1. Criar o recurso MetalLB

Arquivo:

```text
04-metallb-instance.yaml
```

```yaml
apiVersion: metallb.io/v1beta1
kind: MetalLB
metadata:
  name: metallb
  namespace: metallb-system
```

Aplicar:

```bash
oc apply -f 04-metallb-instance.yaml
```

Resultado esperado:

```text
metallb.metallb.io/metallb created
```

Esse recurso segue o exemplo apresentado especificamente na documentação de implantação do Hosted Control Planes sobre OpenShift Virtualization 4.22.

### 16.2. Acompanhar a reconciliação

```bash
oc get metallb -n metallb-system
```

```bash
oc get pods -n metallb-system -o wide
```

```bash
oc get deployment -n metallb-system
```

```bash
oc get daemonset -n metallb-system
```

Devemos identificar os componentes responsáveis pelo gerenciamento e anúncio dos endereços.

Exemplo simplificado:

```text
NAME                                   READY   STATUS
metallb-operator-controller-manager    1/1     Running
controller-xxxxxxxxxx-xxxxx            1/1     Running
speaker-xxxxx                          1/1     Running
speaker-yyyyy                          1/1     Running
speaker-zzzzz                          1/1     Running
```

Os nomes e a quantidade de containers por pod podem variar conforme a versão e a configuração instalada.

### 16.3. Verificar a distribuição dos speakers

```bash
oc get pods \
  -n metallb-system \
  -o wide
```

Essa verificação é importante porque nosso Management Cluster possui grupos diferentes de servidores.

- Masters.
- Infra nodes.
- Workers de virtualização.

Precisamos identificar em quais nodes os speakers estão efetivamente executando e se esses nodes possuem conectividade com a VLAN utilizada pelo pool.

Não devemos presumir que os speakers estarão automaticamente restritos aos servidores destinados à virtualização ou aos infra nodes.

---

## 17. Configurando o IPAddressPool

O `IPAddressPool` define os endereços IP que o MetalLB poderá atribuir aos Services.

### 17.1. Manifesto

Arquivo:

```text
05-metallb-ipaddresspool.yaml
```

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: hcp-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.168.10.200-192.168.10.229
  autoAssign: true
```

### 17.2. Explicação dos parâmetros

| Campo | Descrição |
|---|---|
| `metadata.name` | Identificador do pool |
| `metadata.namespace` | Namespace do MetalLB |
| `spec.addresses` | Intervalo de endereços disponíveis |
| `spec.autoAssign` | Permite alocação automática para Services elegíveis |

O campo:

```yaml
autoAssign: true
```

permite que Services que não especificam explicitamente um pool recebam endereços desse intervalo.

Essa configuração simplifica o laboratório, inclusive para recursos criados automaticamente por outros Operators.

Entretanto, o nome `hcp-pool` possui finalidade organizacional. Ele não restringe automaticamente a utilização do pool aos Hosted Clusters.

### 17.3. Aplicar

```bash
oc apply -f 05-metallb-ipaddresspool.yaml
```

### 17.4. Validar

```bash
oc get ipaddresspool -n metallb-system
```

```bash
oc describe ipaddresspool hcp-pool \
  -n metallb-system
```

```bash
oc get ipaddresspool hcp-pool \
  -n metallb-system \
  -o yaml
```

A documentação do OpenShift 4.22 também permite acompanhar a quantidade de endereços atribuídos e disponíveis pelo status do `IPAddressPool`.

```bash
oc get ipaddresspool hcp-pool \
  -n metallb-system \
  -o jsonpath='{.status}{"\n"}'
```

Essa informação será importante para acompanhar o crescimento do ambiente.

---

## 18. Configurando o L2Advertisement

A criação do pool define quais endereços podem ser atribuídos.

Precisamos configurar também como esses endereços serão anunciados na rede.

### 18.1. Manifesto

Arquivo:

```text
06-metallb-l2advertisement.yaml
```

```yaml
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: hcp-l2-advertisement
  namespace: metallb-system
spec:
  ipAddressPools:
    - hcp-pool
```

### 18.2. Explicação

O campo:

```yaml
ipAddressPools:
  - hcp-pool
```

associa o anúncio Layer 2 ao pool criado anteriormente.

Dessa forma, os endereços atribuídos a partir de `hcp-pool` poderão ser anunciados pelos speakers elegíveis.

### 18.3. Aplicar

```bash
oc apply -f 06-metallb-l2advertisement.yaml
```

### 18.4. Validar

```bash
oc get l2advertisement -n metallb-system
```

```bash
oc describe l2advertisement hcp-l2-advertisement \
  -n metallb-system
```

### 18.5. Estado esperado da configuração

```bash
oc get metallb,ipaddresspool,l2advertisement \
  -n metallb-system
```

Resultado ilustrativo:

```text
NAME                           AGE
metallb.metallb.io/metallb     10m

NAME                                      AGE
ipaddresspool.metallb.io/hcp-pool         5m

NAME                                                   AGE
l2advertisement.metallb.io/hcp-l2-advertisement         2m
```

Neste momento, o MetalLB possui a configuração necessária para iniciarmos os testes de alocação e anúncio.

---

## 19. Requisitos de firewall e conectividade

A documentação do OpenShift 4.22 possui uma seção específica sobre requisitos de firewall para Hosted Control Planes sobre OpenShift Virtualization.

Devemos considerar tanto a comunicação administrativa quanto os fluxos iniciados pelos workers.

### 19.1. Kubernetes API

A porta padrão da API é:

```text
TCP 6443
```

Quando utilizada a publicação por LoadBalancer, é necessário permitir acesso aos endereços correspondentes do pool do MetalLB.

Se a estratégia de publicação for NodePort, a porta efetivamente atribuída ao Service deverá ser liberada.

### 19.2. Konnectivity

O Konnectivity Agent estabelece um túnel reverso que possibilita a comunicação bidirecional necessária entre os componentes.

A documentação especifica a necessidade de acesso de saída ao endereço da API do cluster na porta 6443, considerando a configuração padrão.

Se o endereço for interno, a comunicação deverá ser permitida a partir das redes dos workloads.

Se for externo, os nodes precisam conseguir alcançar esse destino.

Uma falha nesse fluxo pode comprometer operações administrativas que dependem da comunicação entre o control plane e os workers.

### 19.3. Ignition e OAuth

Quando esses componentes utilizarem a estratégia de publicação NodePort, será necessário liberar as portas efetivamente configuradas para:

- `ignition-server`.
- `oauth-server`.

Esses valores deverão ser identificados após a definição da estratégia de publicação.

### 19.4. Matriz inicial de conectividade

| Origem | Destino | Porta ou protocolo | Finalidade |
|---|---|---|---|
| Administradores | API do Management Cluster | TCP 6443 | Administração |
| Administradores | API dos Hosted Clusters | TCP 6443 por padrão | Administração |
| Workers KubeVirt | API do Hosted Cluster | TCP 6443 por padrão | Comunicação com a API |
| Konnectivity Agent | Endereço da API | TCP 6443 por padrão | Túnel reverso |
| Clientes | Ingress padrão | TCP 443 | Aplicações HTTPS |
| Clientes | Ingress personalizado | TCP 80/443, conforme exposição | Aplicações |
| Workers em bootstrap | Ignition | Conforme publicação | Inicialização |
| Usuários | OAuth | Conforme publicação | Autenticação |
| Clientes autorizados | Pool MetalLB | Portas dos Services publicados | Acesso aos serviços |
| Rede local IPv4 | Nodes anunciantes | ARP | Resolução dos VIPs |
| Rede local IPv6 | Nodes anunciantes | NDP | Resolução dos VIPs |

> **Limitação documental**
>
> Não foi possível confirmar, nas seções consultadas da documentação 4.22, uma matriz completa das portas internas de comunicação entre os speakers do MetalLB. Portanto, não vou estabelecer uma regra adicional específica para essa comunicação sem confirmação documental.

### 19.5. Cuidados durante a implementação

Evite criar regras excessivamente permissivas para todo o intervalo do MetalLB.

Por exemplo, reservar:

```text
192.168.10.200-192.168.10.229
```

não significa que todas as redes devam possuir acesso irrestrito a todas as portas desse intervalo.

A documentação recomenda restringir o acesso às origens necessárias e evitar exposição pública desnecessária.

---

## 20. Validando o MetalLB antes de instalar o primeiro Hosted Cluster

Este é o teste mais importante da aula.

Não recomendo utilizar o provisionamento do primeiro Hosted Cluster como teste inicial do MetalLB.

Se houver uma falha de conectividade, teremos vários componentes envolvidos simultaneamente:

- HyperShift.
- KubeVirt.
- MetalLB.
- DNS.
- Ignition.
- Control Plane Operator.
- OVN-Kubernetes.

É preferível validar a infraestrutura de Load Balancing isoladamente.

Utilizaremos uma aplicação HTTP simples, adaptando o exemplo oficial do MetalLB para o OpenShift 4.22.

### 20.1. Criar uma aplicação de teste

Arquivo:

```text
07-metallb-test.yaml
```

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: test-metallb

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-httpd
  namespace: test-metallb
spec:
  replicas: 1

  selector:
    matchLabels:
      app: test-httpd

  template:
    metadata:
      labels:
        app: test-httpd

    spec:
      containers:
        - name: httpd
          image: registry.access.redhat.com/ubi9/httpd-24:latest

          ports:
            - name: http
              containerPort: 8080

---
apiVersion: v1
kind: Service
metadata:
  name: test-httpd-lb
  namespace: test-metallb

  annotations:
    metallb.io/address-pool: hcp-pool

spec:
  type: LoadBalancer

  selector:
    app: test-httpd

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

### 20.2. Entendendo a configuração

A annotation:

```yaml
metallb.io/address-pool: hcp-pool
```

solicita explicitamente um endereço do pool que acabamos de configurar.

O Service expõe:

```text
TCP 80
```

E encaminha a comunicação para:

```text
TCP 8080
```

no container da aplicação.

O teste utiliza um Service LoadBalancer diretamente. Portanto, a restrição de HTTP do Ingress padrão dos Hosted Clusters não se aplica a esse teste.

### 20.3. Aplicar

```bash
oc apply -f 07-metallb-test.yaml
```

### 20.4. Confirmar a disponibilidade do Deployment

```bash
oc rollout status deployment/test-httpd \
  -n test-metallb \
  --timeout=180s
```

```bash
oc get pods -n test-metallb -o wide
```

Resultado esperado:

```text
NAME                          READY   STATUS
test-httpd-xxxxxxxxxx-xxxxx   1/1     Running
```

### 20.5. Confirmar a alocação do endereço externo

```bash
oc get service -n test-metallb -w
```

Resultado ilustrativo:

```text
NAME            TYPE           CLUSTER-IP      EXTERNAL-IP       PORT(S)
test-httpd-lb   LoadBalancer   172.30.40.12     192.168.10.200    80:30550/TCP
```

O campo mais importante é:

```text
EXTERNAL-IP
```

Ele deverá apresentar um endereço pertencente ao nosso intervalo.

### 20.6. Analisar os eventos do Service

```bash
oc describe service test-httpd-lb \
  -n test-metallb
```

A documentação apresenta eventos semelhantes aos seguintes:

```text
Events:

  Type     Reason         From
  ----     ------         ----

  Normal   IPAllocated    metallb-controller
  Normal   nodeAssigned   metallb-speaker
```

O evento `IPAllocated` indica que o controller realizou a atribuição do endereço.

O evento `nodeAssigned` indica a seleção do node responsável pelo anúncio.

Essas duas informações são extremamente úteis para separar problemas de alocação de problemas de anúncio.

### 20.7. Recuperar o IP automaticamente

```bash
LB_IP=$(oc get service test-httpd-lb \
  -n test-metallb \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
```

```bash
echo "$LB_IP"
```

Resultado ilustrativo:

```text
192.168.10.200
```

### 20.8. Testar o acesso externo

A partir do provisioner ou de uma estação administrativa com acesso à rede:

```bash
curl -v --connect-timeout 5 "http://${LB_IP}"
```

Também podemos testar somente o estabelecimento da conexão TCP.

```bash
nc -vz "$LB_IP" 80
```

O resultado esperado é o estabelecimento da conexão e uma resposta HTTP da aplicação.

O código HTTP dependerá do conteúdo disponibilizado pela imagem.

### 20.9. Testar a partir de redes diferentes

Recomendo realizar a validação a partir de pelo menos três localidades.

| Origem | Objetivo |
|---|---|
| Provisioner na VLAN 10 | Validar conectividade local |
| Estação administrativa em outra VLAN | Validar roteamento e firewall |
| Rede representativa dos usuários | Validar acesso real dos consumidores |

Se o acesso funcionar apenas na VLAN do cluster, ainda precisamos investigar roteamento, ACLs e firewall antes de considerar a infraestrutura homologada.

### 20.10. Validar a capacidade restante do pool

```bash
oc get ipaddresspool hcp-pool \
  -n metallb-system \
  -o yaml
```

Considerando que o pool possuía 30 endereços e apenas o Service de teste recebeu um IP, esperamos uma capacidade restante de 29 endereços.

### 20.11. Remover a aplicação de teste

Após concluir os testes:

```bash
oc delete namespace test-metallb
```

Acompanhe a remoção:

```bash
oc get namespace test-metallb
```

Depois, confira novamente o status do pool.

```bash
oc get ipaddresspool hcp-pool \
  -n metallb-system \
  -o jsonpath='{.status}{"\n"}'
```

A capacidade deverá ser recuperada após a remoção do Service e a reconciliação do MetalLB.

---

## 21. Validando o DNS antes do provisionamento

### 21.1. Validar os registros existentes

```bash
dig +short api.mgmt-01.example.com
```

Esperado:

```text
192.168.10.5
```

```bash
dig +short api-int.mgmt-01.example.com
```

Esperado:

```text
192.168.10.5
```

```bash
dig +short teste.apps.mgmt-01.example.com
```

Esperado:

```text
192.168.10.6
```

### 21.2. Validar os futuros subdomínios

```bash
dig +short teste.apps.hc-lab-01.apps.mgmt-01.example.com
```

```bash
dig +short teste.apps.hc-dev-01.apps.mgmt-01.example.com
```

```bash
dig +short teste.apps.hc-prod-01.apps.mgmt-01.example.com
```

No modelo padrão planejado, esperamos que esses nomes resolvam para o Ingress VIP do Management Cluster.

```text
192.168.10.6
```

### 21.3. Testar os dois servidores DNS

```bash
dig @192.168.10.2 \
  teste.apps.hc-lab-01.apps.mgmt-01.example.com \
  +short
```

```bash
dig @192.168.10.3 \
  teste.apps.hc-lab-01.apps.mgmt-01.example.com \
  +short
```

Ambos devem apresentar resultados consistentes.

### 21.4. Automatizar a verificação dos Hosted Clusters

```bash
for cluster in \
  hc-lab-01 \
  hc-dev-01 \
  hc-hml-01 \
  hc-prod-01 \
  hc-prod-02
do
  hostname="teste.apps.${cluster}.apps.mgmt-01.example.com"

  echo "Consultando ${hostname}"

  dig +short "${hostname}"

  echo
done
```

Resultado esperado no ambiente planejado:

```text
Consultando teste.apps.hc-lab-01.apps.mgmt-01.example.com
192.168.10.6

Consultando teste.apps.hc-dev-01.apps.mgmt-01.example.com
192.168.10.6

Consultando teste.apps.hc-hml-01.apps.mgmt-01.example.com
192.168.10.6

Consultando teste.apps.hc-prod-01.apps.mgmt-01.example.com
192.168.10.6

Consultando teste.apps.hc-prod-02.apps.mgmt-01.example.com
192.168.10.6
```

> **Atenção**
>
> Neste momento estamos validando exclusivamente a resolução DNS. Os Hosted Clusters ainda não existem e suas Wildcard Routes ainda não foram provisionadas. Portanto, não esperamos conseguir acessar suas aplicações.

---

## 22. Troubleshooting inicial

Vamos analisar os principais cenários de falha que podem ocorrer durante essa preparação.

### 22.1. Service LoadBalancer permanece em Pending

Sintoma:

```text
EXTERNAL-IP
<pending>
```

Primeiro comando:

```bash
oc describe service test-httpd-lb \
  -n test-metallb
```

Em seguida:

```bash
oc get pods -n metallb-system
```

```bash
oc get ipaddresspool -n metallb-system
```

```bash
oc describe ipaddresspool hcp-pool \
  -n metallb-system
```

```bash
oc get events -n metallb-system \
  --sort-by=.lastTimestamp
```

Possíveis causas a investigar:

- Instância do MetalLB ausente.
- Controller indisponível.
- Pool inexistente.
- Pool esgotado.
- Annotation apontando para um pool incorreto.
- Configuração de alocação incompatível.

Nesse cenário, concentre a investigação inicialmente na atribuição do endereço.

---

### 22.2. Service recebe um IP, mas não responde

Sintoma:

```text
EXTERNAL-IP
192.168.10.200
```

Entretanto:

```bash
curl --connect-timeout 5 http://192.168.10.200
```

Retorna timeout.

Verificações:

```bash
oc describe service test-httpd-lb \
  -n test-metallb
```

```bash
oc get l2advertisement -n metallb-system -o yaml
```

```bash
oc get pods -n metallb-system -o wide
```

```bash
oc get endpointslice -n test-metallb
```

```bash
oc get pods -n test-metallb -o wide
```

Verificar no sistema operacional de uma máquina pertencente à mesma rede Layer 2:

```bash
ip neigh show 192.168.10.200
```

Investigar:

- Ausência de anúncio Layer 2.
- Speakers indisponíveis.
- VLAN incorreta.
- Falha de resolução ARP.
- Endereço IP em conflito.
- ACLs de rede.
- Firewall.
- Ausência de endpoints no Service.
- Falha da aplicação.

O fato de o Service possuir um `EXTERNAL-IP` comprova somente a etapa de alocação.

---

### 22.3. Funciona na VLAN local, mas falha em outras redes

Nesse cenário, já existem evidências de que o anúncio Layer 2 e o acesso local estão funcionando.

Devemos concentrar a investigação em:

- Roteamento entre VLANs.
- Gateway.
- ACLs.
- Firewall.
- Caminho de retorno.
- Políticas de segurança da rede física.

Comandos úteis a partir de um cliente Linux:

```bash
ip route get 192.168.10.200
```

```bash
curl -v --connect-timeout 5 http://192.168.10.200
```

```bash
nc -vz 192.168.10.200 80
```

Evite alterar configurações do HyperShift enquanto o problema básico de conectividade do MetalLB não estiver resolvido.

---

### 22.4. DNS resolve, mas as aplicações do Hosted Cluster não funcionam

Depois que os Hosted Clusters estiverem provisionados, devemos separar as verificações.

Primeiro, confirmar a resolução:

```bash
dig +short \
  financeiro.apps.hc-prod-01.apps.mgmt-01.example.com
```

Segundo, verificar a política de Wildcard Routes:

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o jsonpath='{.spec.routeAdmission.wildcardPolicy}{"\n"}'
```

Terceiro, verificar os routers do Management Cluster:

```bash
oc get pods -n openshift-ingress -o wide
```

Quarto, identificar as Routes com política wildcard.

```bash
oc get routes -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,HOST:.spec.host,WILDCARD:.spec.wildcardPolicy'
```

Depois, investigar a camada interna do Hosted Cluster com seu próprio kubeconfig.

```bash
oc --kubeconfig=hc-prod-01-kubeconfig \
  get pods -n openshift-ingress
```

```bash
oc --kubeconfig=hc-prod-01-kubeconfig \
  get routes -A
```

A investigação deve seguir o caminho completo da requisição.

```text
DNS
  |
  v
Ingress VIP do Management
  |
  v
Router do Management
  |
  v
Wildcard Route
  |
  v
Workers KubeVirt
  |
  v
Router do Hosted Cluster
  |
  v
Service
  |
  v
Pods
```

---

### 22.5. HTTPS funciona, mas HTTP não funciona

Se estivermos utilizando o Ingress padrão do Hosted Cluster KubeVirt, esse comportamento pode estar correto.

A documentação do OpenShift 4.22 estabelece que o modelo padrão rejeita tráfego HTTP na porta 80.

Antes de investigar firewall ou abrir incidentes, confirme o modelo de publicação utilizado.

---

### 22.6. Novos Hosted Clusters não conseguem obter IPs

Investigar o consumo global do pool.

```bash
oc get services -A \
  --field-selector spec.type=LoadBalancer
```

Uma alternativa para visualizar os serviços é:

```bash
oc get services -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,TYPE:.spec.type,EXTERNAL-IP:.status.loadBalancer.ingress[*].ip'
```

Se a ferramenta `jq` estiver disponível:

```bash
oc get services -A -o json | jq -r '
  .items[]
  | select(.spec.type == "LoadBalancer")
  | [
      .metadata.namespace,
      .metadata.name,
      (.status.loadBalancer.ingress[0].ip // "PENDING")
    ]
  | @tsv
'
```

Consultar a capacidade:

```bash
oc get ipaddresspool \
  -n metallb-system \
  -o yaml
```

Lembre-se de considerar os Services espelhados originados pelos Hosted Clusters.

---

## 23. Impactos de falhas em uma arquitetura com múltiplos Hosted Clusters

Uma das responsabilidades mais importantes do administrador dessa arquitetura é compreender o alcance de cada falha.

A tabela abaixo apresenta uma análise operacional derivada das dependências estudadas.

| Falha | Impacto potencial |
|---|---|
| DNS corporativo indisponível | Falha de resolução de APIs e aplicações |
| Ingress VIP do Management indisponível | Aplicações dos Hosted Clusters que utilizam Ingress padrão podem ficar inacessíveis |
| Routers do Management indisponíveis | Interrupção do encaminhamento compartilhado |
| Wildcard Routes desabilitadas | Comprometimento da admissão das rotas necessárias |
| MetalLB Controller indisponível | Novas alocações de IP podem falhar |
| Falha de um speaker anunciante | Failover do anúncio para outro node elegível |
| Indisponibilidade dos speakers elegíveis | VIPs podem ficar inalcançáveis |
| Esgotamento do IPAddressPool | Novos LoadBalancers podem permanecer em Pending |
| Falha da VLAN dos VIPs | Múltiplos serviços externos podem ficar inacessíveis |
| Falha do Ingress dedicado de um Hosted Cluster | Aplicações daquele cluster podem ficar inacessíveis |
| Falha de acesso à API de um Hosted Cluster | Administração e comunicação com seu control plane comprometidas |

### 23.1. Exemplo de incidente compartilhado

Imagine que os seguintes clusters estejam funcionando normalmente.

```text
hc-dev-01
hc-hml-01
hc-prod-01
hc-prod-02
```

Todos utilizam o modelo padrão de Ingress.

Uma falha na infraestrutura dos routers do Management Cluster pode produzir a seguinte situação.

```mermaid
flowchart TB
    USERS[Usuários externos]

    ROUTER[Ingress Management<br/>Indisponível]

    HC1[HC-DEV-01]
    HC2[HC-HML-01]
    HC3[HC-PROD-01]
    HC4[HC-PROD-02]

    USERS --> ROUTER

    ROUTER -. Falha .-> HC1
    ROUTER -. Falha .-> HC2
    ROUTER -. Falha .-> HC3
    ROUTER -. Falha .-> HC4

    style ROUTER fill:#f8d7da,stroke:#dc3545,color:#000
```

Os workers virtuais podem continuar executando.

Os pods das aplicações podem continuar saudáveis.

Os Services internos podem continuar respondendo.

Mesmo assim, os usuários externos podem estar impossibilitados de acessar as aplicações.

Essa é uma diferença operacional importante em relação a um conjunto de clusters tradicionais com infraestruturas de Ingress independentes.

---

## 24. Recomendações para nosso ambiente de produção

Considerando o objetivo de hospedar múltiplos Hosted Clusters, adotaria inicialmente as seguintes decisões de arquitetura.

| Assunto | Recomendação |
|---|---|
| MetalLB | Implantar no Management Cluster |
| Modo inicial | Layer 2 |
| Rede inicial | VLAN 10 |
| Pool inicial | `192.168.10.200-229` |
| Wildcard Routes | Habilitadas |
| DNS de laboratório | Padrão do HyperShift |
| DNS de desenvolvimento | Avaliar comportamento padrão |
| DNS de produção | Avaliar domínio personalizado |
| Ingress de produção | Avaliar balanceador dedicado |
| Consumo de IPs | Monitoramento contínuo |
| Firewall | Liberação por serviço e origem |
| Alta disponibilidade | Validar failover dos anúncios e disponibilidade dos routers |
| Governança | Controlar criação de Services LoadBalancer |

Essas decisões são propostas para o cenário estudado. O dimensionamento definitivo dependerá dos testes, dos requisitos das aplicações e da infraestrutura de rede disponível.

### 24.1. O que deixaremos para a Fase 5?

Alguns assuntos possuem importância operacional suficiente para receber uma abordagem específica posteriormente.

- MetalLB em modo BGP.
- Distribuição de tráfego entre racks.
- Seleção de interfaces de anúncio.
- Restrições de anúncio por node.
- Estratégias de publicação dos serviços do HyperShift.
- Configuração detalhada de API, OAuth e Ignition.
- Funcionamento interno dos serviços espelhados.
- Konnectivity.
- DNS personalizado da API e certificados.
- Troubleshooting avançado de fluxos de rede.

Não precisamos dominar todos esses mecanismos para realizar o primeiro provisionamento.

---

## 25. Checklist de homologação antes do primeiro Hosted Cluster

### 25.1. Management Cluster

- [ ] OpenShift 4.22 operacional.
- [ ] Nodes necessários em estado `Ready`.
- [ ] ClusterOperators saudáveis.
- [ ] OVN-Kubernetes operacional.
- [ ] OpenShift Virtualization instalado.
- [ ] MCE 2.17 instalado.
- [ ] HyperShift Operator operacional.

### 25.2. DNS

- [ ] `api.mgmt-01.example.com` resolve corretamente.
- [ ] `api-int.mgmt-01.example.com` resolve corretamente.
- [ ] `*.apps.mgmt-01.example.com` resolve corretamente.
- [ ] Resolução dos futuros subdomínios validada.
- [ ] DNS primário e secundário apresentam respostas consistentes.
- [ ] Modelo de DNS dos Hosted Clusters definido.

### 25.3. Ingress

- [ ] IngressController padrão disponível.
- [ ] `wildcardPolicy: WildcardsAllowed` configurado.
- [ ] ClusterOperator Ingress disponível.
- [ ] Routers operacionais.
- [ ] Restrição de HTTPS do modelo padrão compreendida.

### 25.4. MetalLB

- [ ] Operator instalado.
- [ ] CSV em `Succeeded`.
- [ ] Instância MetalLB criada.
- [ ] Controller operacional.
- [ ] Speakers operacionais.
- [ ] Distribuição dos speakers verificada.
- [ ] IPAddressPool criado.
- [ ] L2Advertisement criado.
- [ ] Intervalo excluído do DHCP.
- [ ] Ausência de conflitos de IP confirmada.
- [ ] Capacidade disponível verificada.

### 25.5. Testes funcionais

- [ ] Service LoadBalancer de teste criado.
- [ ] Endereço externo atribuído.
- [ ] Evento de alocação identificado.
- [ ] Evento de anúncio identificado.
- [ ] Acesso validado a partir da VLAN local.
- [ ] Acesso validado a partir de redes externas autorizadas.
- [ ] Comunicação HTTP de teste funcional.
- [ ] Aplicação de teste removida.
- [ ] Endereço devolvido ao pool.

### 25.6. Firewall

- [ ] Comunicação com a API na porta 6443 planejada.
- [ ] Acesso ao pool do MetalLB planejado.
- [ ] Requisitos de Ignition e OAuth identificados.
- [ ] Comunicação do Konnectivity considerada.
- [ ] Portas dinâmicas serão conferidas após o provisionamento.

---

## 26. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deve conseguir responder às seguintes perguntas.

1. Por que o MetalLB é necessário na arquitetura de HCP sobre OpenShift Virtualization?

2. Qual é a diferença entre Wildcard DNS e Wildcard Route?

3. Como é formado o domínio padrão de aplicações de um Hosted Cluster KubeVirt?

4. Por que uma aplicação publicada no Ingress padrão pode funcionar em HTTPS e falhar em HTTP?

5. Qual é a diferença entre o MetalLB Controller e o Speaker?

6. Qual é a responsabilidade do IPAddressPool e do L2Advertisement?

7. Por que um Service pode possuir um endereço externo e continuar inacessível?

8. Como a falha de um servidor físico anunciante afeta um VIP em Layer 2?

9. Como um Service criado dentro de um Hosted Cluster pode consumir endereços do Management Cluster?

10. Como a indisponibilidade do Ingress do Management Cluster pode afetar aplicações de diferentes Hosted Clusters?

Se você compreender esses pontos e conseguir executar os testes funcionais apresentados, terá uma base suficiente para avançarmos ao primeiro provisionamento.

---

## 27. Estado atual da nossa infraestrutura

Considerando a execução bem-sucedida dos procedimentos realizados até esta aula, teremos a seguinte arquitetura preparada.

```mermaid
flowchart TB
    DNS[DNS corporativo]

    subgraph MGMT[Management Cluster OCP 4.22]
        subgraph INFRA[Infraestrutura compartilhada]
            OVN[OVN-Kubernetes]
            ING[Ingress Controller<br/>WildcardsAllowed]
            STORAGE[StorageClasses]
            MLB[MetalLB]
            POOL[IPAddressPool<br/>30 endereços]
            L2[L2Advertisement]
        end

        subgraph VIRT[OpenShift Virtualization 4.22]
            HCO[HCO]
            KV[KubeVirt]
            CDI[CDI]
        end

        subgraph HYPER[Gerenciamento de Hosted Clusters]
            MCE[MCE 2.17]
            HO[HyperShift Operator]
        end

        MLB --> POOL
        MLB --> L2

        HCO --> KV
        HCO --> CDI

        MCE --> HO
    end

    DNS --> ING

    HO -. Próxima etapa .-> HC[Primeiro Hosted Cluster<br/>hc-lab-01]

    style HC fill:#fff3cd,stroke:#d39e00,color:#000
```

| Componente | Estado esperado |
|---|---|
| Management Cluster | Preparado |
| OpenShift Virtualization | Preparado |
| MCE | Preparado |
| HyperShift Operator | Preparado |
| DNS | Preparado |
| Wildcard Routes | Habilitadas |
| MetalLB | Configurado |
| Load Balancing | Validado |
| CLI `hcp` | Próxima etapa |
| Primeiro Hosted Cluster | Ainda não provisionado |

---

## 28. Próxima aula

Na próxima aula, prepararemos as ferramentas e os artefatos necessários para executar o provisionamento do primeiro Hosted Cluster.

Estudaremos:

- Instalação da CLI `hcp`.
- Obtenção da CLI compatível com o ambiente.
- Autenticação no Management Cluster.
- Permissões necessárias.
- Pull Secret.
- Chaves SSH.
- Release Images.
- Identificação das versões suportadas.
- Preparação das variáveis de ambiente.
- Organização dos arquivos de provisionamento.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Container Platform 4.22 — Hosted Control Planes

1. [Deploying hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)  
   Implantação de Hosted Control Planes utilizando máquinas virtuais KubeVirt.

2. [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)  
   Pré-requisitos de rede, Wildcard Routes, virtualização e infraestrutura.

3. [Configuring MetalLB](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_metallb)  
   Configuração do MetalLB, IPAddressPool e L2Advertisement para Hosted Clusters KubeVirt.

4. [Configuring the default ingress and DNS for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_ingress_dns)  
   Formação dos subdomínios, habilitação de Wildcard Routes e limitação de HTTPS.

5. [Customized ingress and DNS behavior](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_ingress_dns_custom)  
   Configuração personalizada de domínios e Ingress.

6. [Setting up the load balancer](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-hcp_virt_load_balancer_deploying_hosted_control_planes_on_openshift_virtualization)  
   Exposição do Ingress por NodePort, criação de LoadBalancers e serviços espelhados.

7. [Setting up a wildcard DNS](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_wildcard_dns)  
   Configuração do Wildcard DNS associado ao endereço externo do LoadBalancer.

8. [Defining a custom DNS name](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_custom_dns)  
   Personalização do endereço DNS externo da API e requisitos de certificados.

9. [OpenShift Virtualization firewall and port requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-hcp_virt_firewall_port_4)  
   Requisitos de comunicação da API, Konnectivity, Ignition, OAuth e MetalLB.

### Red Hat OpenShift Container Platform 4.22 — Networking and MetalLB

10. [Install the MetalLB Operator from the software catalog by using the web console](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-metallb_installing_using_web_console)  
    Instalação e validação do MetalLB Operator pela console.

11. [Install from the software catalog using the CLI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-nw_metallb_installing_operator_cli)  
    Instalação declarativa utilizando Namespace, OperatorGroup e Subscription.

12. [MetalLB concepts for layer 2 mode](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-nw_metallb_layer2)  
    Funcionamento dos anúncios ARP e NDP, seleção do anunciante e failover.

13. [Configure a service with MetalLB](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-nw_metallb_configure_svc)  
    Criação de aplicações de teste, Services LoadBalancer, alocação de IP e análise de eventos.

14. [View the IPAddressPool status](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/networking-nw_metallb_viewing_ipaddresspool_status)  
    Monitoramento dos endereços atribuídos e disponíveis nos pools do MetalLB.

---

<a name="aula-04"></a>

# Aula 04 — Instalação da CLI hcp, autenticação, permissões, Pull Secret, chaves SSH e Release Images

[↑ Voltar ao índice](#indice)

**Fase 4 — HyperShift e provisionamento de Hosted Clusters**  
**Versões de referência — OpenShift Container Platform 4.22, OpenShift Virtualization 4.22 e MCE 2.17**

---

## 1. Objetivo da aula

Na aula anterior, preparamos a infraestrutura de DNS, Ingress, Wildcard Routes e Load Balancing necessária para hospedar múltiplos Hosted Clusters.

Agora vamos preparar a estação administrativa e os artefatos utilizados durante o provisionamento do primeiro Hosted Cluster KubeVirt.

Ao final desta aula, você deverá ser capaz de:

- Compreender o papel da CLI `hcp` na arquitetura HyperShift.
- Instalar a CLI compatível com o MCE 2.17.
- Autenticar-se no Management Cluster.
- Validar as permissões administrativas necessárias.
- Organizar os kubeconfigs dos diferentes clusters.
- Obter e validar o Pull Secret da Red Hat.
- Preparar chaves SSH para os workers RHCOS.
- Compreender o funcionamento das Release Images.
- Identificar as versões suportadas pelo HyperShift Operator.
- Selecionar uma Release Image do OpenShift 4.22.
- Preparar variáveis de ambiente para o provisionamento.

Nesta aula, **ainda não criaremos o Hosted Cluster**. Nosso objetivo é eliminar problemas relacionados a ferramentas, autenticação, permissões, credenciais e compatibilidade antes de iniciar o provisionamento.

---

## 2. Ambiente de referência

Continuaremos utilizando a infraestrutura preparada nas aulas anteriores.

### 2.1. Management Cluster

| Componente | Configuração |
|---|---|
| Nome | `mgmt-01` |
| Domínio | `example.com` |
| Plataforma | Bare Metal IPI |
| OpenShift | 4.22 |
| OpenShift Virtualization | 4.22 |
| MCE | 2.17 |
| RHACM | Não instalado |
| HyperShift Operator | Habilitado |
| CNI | OVN-Kubernetes |
| MetalLB | Configurado |
| Wildcard Routes | Habilitadas |
| Storage para VMs | `storage-virt` |
| Storage para etcd | `storage-etcd` |
| Estação administrativa | Provisioner RHEL 9.8 |
| Arquitetura | x86_64 |

### 2.2. Primeiro Hosted Cluster

| Parâmetro | Configuração planejada |
|---|---|
| Nome | `hc-lab-01` |
| Plataforma | KubeVirt |
| OpenShift | 4.22 |
| Arquitetura dos workers | amd64 |
| Workers virtuais | 3 |
| vCPU por worker | 8 |
| Memória por worker | 32 GiB |
| Disco por worker | 120 GiB |
| Rede inicial | Pod Network padrão |
| Ingress | Comportamento padrão do HCP |
| Ambiente | Conectado à internet |

Esses valores representam o planejamento do nosso laboratório. A disponibilidade efetiva dos recursos deverá ser confirmada antes da criação.

---

## 3. O que é a CLI hcp?

A CLI `hcp`, ou Hosted Control Planes Command-Line Interface, é uma ferramenta disponibilizada pela Red Hat para facilitar o provisionamento e o gerenciamento inicial de Hosted Clusters.

Ela permite executar operações sobre a API do HyperShift utilizando comandos parametrizados.

Exemplo simplificado:

```bash
hcp create cluster kubevirt \
  --name hc-lab-01 \
  --node-pool-replicas 3 \
  --cores 8 \
  --memory 32Gi \
  ...
```

A partir dessas informações, são definidos os recursos necessários para representar o Hosted Cluster e seus NodePools.

O HyperShift Operator assume a responsabilidade pela reconciliação desses recursos.

### 3.1. Onde a CLI hcp é executada?

A CLI pode ser executada na estação administrativa que possui conectividade e autenticação com o Management Cluster.

Em nosso ambiente, utilizaremos o mesmo servidor RHEL 9.8 empregado como provisioner durante a instalação IPI Bare Metal.

```mermaid
flowchart TB
    ADMIN[Administrador]

    subgraph RHEL[Provisioner RHEL 9.8]
        OC[CLI oc]
        HCP[CLI hcp]
        KCFG[Kubeconfig Management]
        PS[Pull Secret]
        SSH[Chave SSH pública]
    end

    subgraph MGMT[Management Cluster OCP 4.22]
        API[Kubernetes API]

        HC[HostedCluster]
        NP[NodePool]

        HO[HyperShift Operator]

        subgraph CP[Hosted Control Plane]
            CPO[Control Plane Operator]
            KAPI[kube-apiserver]
            ETCD[etcd]
        end

        subgraph VIRT[OpenShift Virtualization]
            VM1[Worker VM 01]
            VM2[Worker VM 02]
            VM3[Worker VM 03]
        end

        API --> HC
        API --> NP

        HC --> HO
        NP --> HO

        HO --> CPO
        CPO --> KAPI
        CPO --> ETCD

        NP -. Provisionamento .-> VIRT
    end

    ADMIN --> OC
    ADMIN --> HCP

    KCFG --> OC
    KCFG --> HCP

    PS --> HCP
    SSH -. Quando configurada .-> HCP

    OC --> API
    HCP --> API
```

O provisioner funciona como estação de administração.

Após a criação dos recursos, a reconciliação é conduzida pelos controllers executados no Management Cluster.

Isso significa que a estação administrativa não precisa permanecer ligada para manter os Hosted Clusters funcionando.

### 3.2. Comparação com o openshift-install

Como você já possui experiência com IPI no VMware, uma comparação importante é entre o `openshift-install` e o `hcp`.

| Característica | openshift-install | hcp |
|---|---|---|
| Finalidade principal | Instalar clusters tradicionais | Provisionar Hosted Clusters |
| Infraestrutura de destino | Plataforma de infraestrutura | Management Cluster existente |
| Configuração inicial | `install-config.yaml` | Parâmetros CLI e recursos HyperShift |
| Control plane | Nodes dedicados no IPI tradicional | Pods hospedados no Management |
| Workers | Máquinas da plataforma | NodePools |
| Bootstrap | Infraestrutura de bootstrap tradicional | Orquestrado pela arquitetura HCP |
| Gerenciamento posterior | APIs e Operators do cluster | HostedCluster, NodePool e Operators |
| Dependência após criação | Instalador deixa de ser necessário | CLI deixa de ser necessária à reconciliação |

Uma diferença especialmente importante é que, com HyperShift, a representação declarativa do cluster permanece disponível na API do Management Cluster.

Isso favorece o gerenciamento centralizado de múltiplos clusters.

### 3.3. CLI hcp e GitOps

A documentação oficial posiciona a CLI `hcp` como ferramenta para iniciar a utilização de Hosted Control Planes.

Para operações de Day 2, gerenciamento e configuração contínua, recomenda GitOps ou ferramentas próprias de automação.

Para nosso aprendizado, adotaremos a seguinte evolução.

| Etapa | Ferramenta |
|---|---|
| Primeiro provisionamento | `hcp` |
| Inspeção dos recursos | `oc` |
| Compreensão dos manifests | YAML |
| Provisionamento declarativo | HostedCluster e NodePool |
| Administração recorrente | `oc`, GitOps e automação |
| Gerenciamento em escala | GitOps e APIs do HyperShift |

Na Aula 06, estudaremos a representação declarativa dos recursos.

---

## 4. Quais ferramentas precisamos instalar?

No provisioner RHEL 9.8, utilizaremos as seguintes ferramentas.

| Ferramenta | Finalidade |
|---|---|
| `oc` | Administração do OpenShift |
| `hcp` | Provisionamento de Hosted Clusters |
| `jq` | Processamento de JSON |
| `wget` | Download de arquivos |
| `curl` | Testes de conectividade HTTP/HTTPS |
| `tar` | Extração dos arquivos da CLI |
| `ssh-keygen` | Geração de chaves SSH |
| `dig` | Validação de DNS |
| `virtctl` | Administração e diagnóstico das VMs |

A CLI `virtctl` não é um pré-requisito para executar o comando básico de criação do Hosted Cluster, mas será útil durante o acompanhamento e troubleshooting dos workers virtuais.

### 4.1. Verificar as ferramentas existentes

```bash
command -v oc
command -v jq
command -v wget
command -v curl
command -v tar
command -v ssh-keygen
command -v dig
command -v virtctl
```

Podemos automatizar essa verificação.

```bash
for tool in oc jq wget curl tar ssh-keygen dig virtctl
do
  if command -v "$tool" >/dev/null 2>&1
  then
    echo "[OK] $tool"
  else
    echo "[AUSENTE] $tool"
  fi
done
```

### 4.2. Validar a CLI oc

```bash
oc version --client
```

Para nosso ambiente, utilizaremos uma CLI `oc` correspondente ao OpenShift 4.22.

Depois da autenticação, validaremos também a versão do servidor.

---

## 5. Organizando a estação administrativa

Antes de instalar a CLI e manipular credenciais, recomendo organizar uma estrutura de diretórios que permita administrar múltiplos Hosted Clusters sem misturar arquivos.

Essa organização é uma proposta operacional para nosso laboratório.

### 5.1. Estrutura recomendada

```text
~/hcp-lab/
├── bin/
├── downloads/
├── management/
│   └── kubeconfig
├── credentials/
│   └── pull-secret.json
├── clusters/
│   ├── hc-lab-01/
│   │   ├── ssh/
│   │   ├── manifests/
│   │   ├── auth/
│   │   └── logs/
│   ├── hc-dev-01/
│   ├── hc-hml-01/
│   ├── hc-prod-01/
│   └── hc-prod-02/
└── scripts/
```

### 5.2. Criar os diretórios

```bash
umask 077

export HCP_HOME="$HOME/hcp-lab"

mkdir -p "$HCP_HOME"/{bin,downloads,management,credentials,scripts}

mkdir -p "$HCP_HOME"/clusters/hc-lab-01/{ssh,manifests,auth,logs}
```

Restringir o acesso ao diretório principal:

```bash
chmod 700 "$HCP_HOME"
```

### 5.3. Por que utilizar umask 077?

Durante o provisionamento, manipularemos arquivos potencialmente sensíveis.

- Pull Secret.
- Kubeconfigs.
- Chaves SSH privadas.
- Credenciais administrativas.
- Secrets exportados.
- Manifests que podem conter credenciais.

A utilização de `umask 077` restringe as permissões padrão dos novos arquivos e diretórios criados na sessão.

> **Atenção para seu repositório GitHub**
>
> Mantenha a documentação das aulas separada dos diretórios operacionais que contêm credenciais reais.
>
> Nunca publique Pull Secrets, kubeconfigs, tokens, chaves privadas ou manifests contendo Secrets reais.

---

## 6. Autenticação no Management Cluster

A CLI `hcp` utiliza a configuração de acesso ao Kubernetes disponibilizada pelo kubeconfig.

Não precisamos criar um mecanismo de autenticação exclusivo para o HyperShift.

Utilizaremos as credenciais administrativas do Management Cluster.

### 6.1. Configurar o kubeconfig

Considerando que temos acesso ao kubeconfig administrativo gerado durante a instalação IPI Bare Metal:

```bash
install -m 600 \
  /caminho/da/instalacao/auth/kubeconfig \
  "$HCP_HOME/management/kubeconfig"
```

Definir a variável:

```bash
export MGMT_KUBECONFIG="$HCP_HOME/management/kubeconfig"
```

```bash
export KUBECONFIG="$MGMT_KUBECONFIG"
```

Validar:

```bash
echo "$KUBECONFIG"
```

Resultado esperado:

```text
/home/admin/hcp-lab/management/kubeconfig
```

### 6.2. Alternativa utilizando oc login

Em um ambiente com provedor de identidade configurado, podemos utilizar uma conta administrativa individual.

```bash
oc login \
  https://api.mgmt-01.example.com:6443 \
  -u administrador
```

A senha deverá ser informada interativamente.

Em produção, prefira uma identidade administrativa individual e auditável, conforme a política de acesso da organização.

### 6.3. Validar a identidade

```bash
oc whoami
```

Exemplo:

```text
administrador
```

Consultar o endpoint:

```bash
oc whoami --show-server
```

Resultado esperado:

```text
https://api.mgmt-01.example.com:6443
```

Consultar o contexto:

```bash
oc config current-context
```

Validar a comunicação:

```bash
oc get nodes
```

```bash
oc get clusterversion
```

```bash
oc version
```

### 6.4. Por que essa validação é especialmente importante em HCP?

Depois que começarmos a provisionar Hosted Clusters, teremos diferentes APIs Kubernetes para administrar.

```mermaid
flowchart TB
    ADMIN[Administrador]

    OC[CLI oc]

    K1[Kubeconfig Management]
    K2[Kubeconfig HC-LAB-01]
    K3[Kubeconfig HC-PROD-01]

    API1[API Management]
    API2[API HC-LAB-01]
    API3[API HC-PROD-01]

    ADMIN --> OC

    OC --> K1
    OC --> K2
    OC --> K3

    K1 --> API1
    K2 --> API2
    K3 --> API3
```

Cada kubeconfig fornece acesso a uma API específica.

| Operação | Cluster de destino |
|---|---|
| Criar HostedCluster | Management Cluster |
| Criar NodePool | Management Cluster |
| Consultar HostedControlPlane | Management Cluster |
| Consultar VMs KubeVirt | Management Cluster |
| Consultar pods do control plane hospedado | Management Cluster |
| Consultar nodes virtuais registrados | Hosted Cluster |
| Consultar ClusterOperators do cluster hospedado | Hosted Cluster |
| Criar aplicações | Hosted Cluster |
| Consultar Routes das aplicações | Hosted Cluster |

Essa separação será recorrente durante todas as próximas aulas.

### 6.5. Recomendação operacional

Ao administrar diferentes clusters, prefiro utilizar kubeconfigs explícitos para operações críticas.

```bash
oc --kubeconfig="$MGMT_KUBECONFIG" get nodes
```

Futuramente:

```bash
oc --kubeconfig="$HC_KUBECONFIG" get nodes
```

Essa prática reduz a possibilidade de executar uma alteração no cluster errado.

---

## 7. Permissões necessárias para administrar Hosted Clusters

A documentação do OpenShift 4.22 estabelece como pré-requisito o acesso administrativo ao Management Cluster configurado na variável `KUBECONFIG`.

Para nosso laboratório, utilizaremos uma identidade com privilégios de `cluster-admin`.

### 7.1. Por que são necessárias permissões administrativas?

Durante o provisionamento, trabalharemos com recursos como:

- Namespaces.
- Secrets.
- HostedClusters.
- HostedControlPlanes.
- NodePools.
- ConfigMaps.
- Recursos disponibilizados pelos Operators.
- Recursos relacionados à infraestrutura de virtualização.

A identidade que executa o provisionamento precisa possuir permissões adequadas para criar e consultar os recursos necessários.

Os Operators, por sua vez, utilizam suas próprias ServiceAccounts durante a reconciliação.

```mermaid
flowchart LR
    USER[Administrador]

    HCP[CLI hcp]

    API[Kubernetes API]

    RBAC[RBAC do administrador]

    HC[HostedCluster e NodePool]

    HO[HyperShift Operator]

    SA[ServiceAccount do Operator]

    RES[Recursos reconciliados]

    USER --> HCP
    HCP --> API
    API --> RBAC
    RBAC --> HC
    HC --> HO
    SA --> HO
    HO --> RES
```

É importante distinguir uma falha de autorização da identidade administrativa de uma falha de autorização do próprio Operator.

### 7.2. Validar privilégios administrativos

```bash
oc auth can-i '*' '*' --all-namespaces
```

Resultado esperado para uma identidade com acesso administrativo completo:

```text
yes
```

### 7.3. Validar permissões específicas

Consultar HostedClusters:

```bash
oc auth can-i list hostedclusters.hypershift.openshift.io \
  --all-namespaces
```

Criar HostedClusters:

```bash
oc auth can-i create hostedclusters.hypershift.openshift.io \
  -n tenant-hc-lab-01
```

Criar NodePools:

```bash
oc auth can-i create nodepools.hypershift.openshift.io \
  -n tenant-hc-lab-01
```

Criar Secrets:

```bash
oc auth can-i create secrets \
  -n tenant-hc-lab-01
```

Criar namespaces:

```bash
oc auth can-i create namespaces
```

Consultar HostedControlPlanes:

```bash
oc auth can-i list hostedcontrolplanes.hypershift.openshift.io \
  --all-namespaces
```

Consultar a configuração de versões suportadas:

```bash
oc auth can-i get configmaps \
  -n hypershift
```

Consultar downloads da console:

```bash
oc auth can-i get consoleclidownloads.console.openshift.io
```

Essas verificações constituem um diagnóstico preventivo. Elas não representam uma definição completa de RBAC mínimo para delegação do provisionamento.

> **Limitação documental**
>
> Não foi possível confirmar uma matriz completa de permissões mínimas para uma identidade sem privilégios administrativos realizar todo o provisionamento KubeVirt com o MCE 2.17.
>
> Portanto, não utilizaremos um ClusterRole personalizado nesta etapa.

---

## 8. Validando o MCE e o HyperShift antes da instalação da CLI

A CLI `hcp` é disponibilizada por meio da infraestrutura instalada pelo MCE.

Antes de baixá-la, precisamos verificar se os componentes estudados na Aula 02 estão disponíveis.

### 8.1. Verificar o MCE

```bash
oc get multiclusterengine
```

```bash
oc get csv -n multicluster-engine
```

Resultado ilustrativo:

```text
NAME                               PHASE
multicluster-engine.v2.17.x        Succeeded
```

### 8.2. Verificar o local-cluster

```bash
oc get managedclusters local-cluster
```

O Management Cluster deve estar importado e disponível para o MCE.

### 8.3. Verificar o HyperShift Operator

```bash
oc get deployment -n hypershift
```

```bash
oc get pods -n hypershift -o wide
```

```bash
oc get events -n hypershift \
  --sort-by=.lastTimestamp
```

### 8.4. Verificar os recursos da API

```bash
oc api-resources \
  --api-group=hypershift.openshift.io
```

Devemos encontrar, entre outros recursos:

```text
hostedclusters
hostedcontrolplanes
nodepools
```

Podemos consultar individualmente os CRDs.

```bash
oc get crd hostedclusters.hypershift.openshift.io
```

```bash
oc get crd hostedcontrolplanes.hypershift.openshift.io
```

```bash
oc get crd nodepools.hypershift.openshift.io
```

### 8.5. Verificar a disponibilidade do download da CLI

```bash
oc get consoleclidownload hcp-cli-download
```

Se esse recurso estiver disponível, poderemos seguir o procedimento oficial de download da CLI pelo terminal.

---

## 9. Instalando a CLI hcp pela console

A documentação do OpenShift 4.22 apresenta três métodos de obtenção da CLI.

- Terminal.
- Web Console.
- Content Gateway.

Para nosso ambiente conectado, estudaremos os dois primeiros.

### 9.1. Acessar as ferramentas de linha de comando

Na console do Management Cluster, acessar:

```text
Help (?)
  └── Command Line Tools
```

Localizar:

```text
hcp
```

Selecionar o download correspondente ao sistema operacional e à arquitetura da estação administrativa.

Para nosso laboratório:

```text
Linux x86_64
```

### 9.2. Extrair o arquivo

Considerando que o arquivo foi salvo como `hcp.tar.gz`:

```bash
tar xvzf hcp.tar.gz
```

### 9.3. Definir permissão de execução

```bash
chmod +x hcp
```

### 9.4. Instalar no PATH

O procedimento oficial apresenta:

```bash
sudo mv hcp /usr/local/bin/
```

### 9.5. Validar

```bash
command -v hcp
```

```bash
hcp create cluster --help
```

A saída deverá apresentar as opções disponíveis para criação de Hosted Clusters, incluindo a plataforma KubeVirt.

---

## 10. Instalando a CLI hcp pelo terminal

Este será o método preferencial para nosso laboratório.

A vantagem é obter o endereço de download diretamente do Management Cluster que possui o MCE instalado.

### 10.1. Entendendo o recurso ConsoleCLIDownload

O OpenShift disponibiliza um recurso chamado `ConsoleCLIDownload`.

Ele contém as informações utilizadas pela console para apresentar determinadas ferramentas disponíveis para download.

Consultar todos os recursos existentes:

```bash
oc get consoleclidownload
```

Consultar especificamente a CLI `hcp`:

```bash
oc get ConsoleCLIDownload hcp-cli-download \
  -o json | jq -r '.spec'
```

Esse é o comando apresentado na documentação oficial para identificar a URL de download.

A saída deverá conter as informações e os links disponíveis para as plataformas suportadas.

Também podemos visualizar apenas as entradas de download.

```bash
oc get consoleclidownload hcp-cli-download \
  -o json | jq -r '.spec.links[] | [.text, .href] | @tsv'
```

A URL exata dependerá da instalação existente no Management Cluster.

Não utilizaremos uma URL fixa de outro ambiente.

### 10.2. Selecionar a URL para Linux x86_64

Copie a URL correspondente ao Linux x86_64 apresentada pelo comando anterior.

Para evitar inserir uma URL fictícia no procedimento:

```bash
read -r -p "URL da CLI hcp para Linux x86_64: " HCP_DOWNLOAD_URL
```

### 10.3. Realizar o download

```bash
cd "$HCP_HOME/downloads"
```

```bash
wget -O hcp.tar.gz "$HCP_DOWNLOAD_URL"
```

Confirmar o arquivo:

```bash
ls -lh hcp.tar.gz
```

Verificar o conteúdo do pacote antes da extração:

```bash
tar -tzf hcp.tar.gz
```

### 10.4. Extrair e instalar

```bash
tar -xvzf hcp.tar.gz
```

```bash
chmod +x hcp
```

Podemos seguir o método oficial de instalação global:

```bash
sudo mv hcp /usr/local/bin/
```

Ou manter a ferramenta disponível apenas para o usuário administrativo do nosso laboratório:

```bash
install -m 755 hcp "$HCP_HOME/bin/hcp"
```

Nesse segundo caso, executar a instalação local em vez da movimentação global.

Adicionar o diretório ao PATH:

```bash
export PATH="$HCP_HOME/bin:$PATH"
```

Para nosso cenário, utilizaremos a instalação local.

### 10.5. Validar a instalação

```bash
command -v hcp
```

Resultado esperado:

```text
/home/admin/hcp-lab/bin/hcp
```

Consultar a versão:

```bash
hcp version
```

Consultar os comandos disponíveis:

```bash
hcp --help
```

Consultar as plataformas disponíveis:

```bash
hcp create cluster --help
```

Consultar as opções específicas do KubeVirt:

```bash
hcp create cluster kubevirt --help
```

Esse último comando será uma das nossas principais referências operacionais durante o provisionamento.

Ele permite verificar os parâmetros efetivamente disponibilizados pelo binário instalado em nosso ambiente.

---

## 11. Compatibilidade entre hcp, HyperShift, MCE e OpenShift

Esse é um dos assuntos mais importantes desta aula.

Na arquitetura tradicional, estamos acostumados a associar o instalador `openshift-install` à versão do OpenShift que desejamos instalar.

No HyperShift, precisamos considerar componentes que possuem ciclos de versão relacionados, mas distintos.

### 11.1. Componentes envolvidos

| Componente | Responsabilidade |
|---|---|
| Management Cluster | Executa a infraestrutura compartilhada |
| MCE | Disponibiliza uma distribuição suportada do HyperShift |
| HyperShift Operator | Reconcilia HostedClusters e NodePools |
| CLI hcp | Permite solicitar o provisionamento |
| Control Plane Operator | Gerencia os componentes do control plane hospedado |
| Release Image | Define a versão do OpenShift do Hosted Cluster |

```mermaid
flowchart TB
    MGMT[Management Cluster<br/>OCP 4.22]

    MCE[MCE 2.17]

    HO[HyperShift Operator]

    CLI[CLI hcp]

    CM[ConfigMap<br/>supported-versions]

    IMG[Release Image<br/>OCP 4.22]

    HC[Hosted Cluster<br/>hc-lab-01]

    MGMT --> MCE

    MCE --> HO
    MCE --> CLI

    HO --> CM

    CLI --> HC
    IMG --> HC

    HO --> HC
```

### 11.2. Matriz de compatibilidade do MCE 2.17

De acordo com a matriz de suporte de Hosted Control Planes do OpenShift 4.22:

| Management Cluster | MCE 2.17 |
|---|---|
| OCP 4.20 | Suportado |
| OCP 4.21 | Suportado |
| OCP 4.22 | Suportado |

Para os Hosted Clusters, a matriz apresenta:

| Versão do Hosted Cluster | HyperShift incluído no MCE 2.17 |
|---|---|
| OCP 4.19 | Não suportado |
| OCP 4.20 | Suportado |
| OCP 4.21 | Suportado |
| OCP 4.22 | Suportado |

Isso permite, em princípio, utilizar o mesmo Management Cluster para hospedar clusters de diferentes versões suportadas.

```text
Management Cluster OCP 4.22
     |
     +-- MCE 2.17
     |
     +-- HyperShift Operator
            |
            +-- HC-PROD-01  OCP 4.20
            |
            +-- HC-PROD-02  OCP 4.21
            |
            +-- HC-LAB-01   OCP 4.22
```

Ainda precisamos verificar os requisitos específicos da plataforma e as versões aceitas pelo Operator efetivamente instalado.

### 11.3. Consultar as versões suportadas pelo HyperShift Operator

O HyperShift Operator cria um ConfigMap chamado:

```text
supported-versions
```

Namespace:

```text
hypershift
```

Consultar:

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o yaml
```

A documentação apresenta a seguinte estrutura:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: supported-versions
  namespace: hypershift
  labels:
    hypershift.openshift.io/supported-versions: "true"
data:
  supported-versions: '{"versions":["4.22"]}'
```

O exemplo acima ilustra a estrutura do recurso. A lista real deverá ser obtida no Management Cluster.

Para visualizar somente as versões:

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o jsonpath='{.data.supported-versions}' \
  | jq .
```

Uma saída possível para nosso cenário seria:

```json
{
  "versions": [
    "4.20",
    "4.21",
    "4.22"
  ]
}
```

Validar especificamente a presença da versão 4.22:

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o jsonpath='{.data.supported-versions}' \
  | jq -e '.versions | index("4.22") != null'
```

Resultado esperado:

```text
true
```

> **Ponto de atenção**
>
> Não altere manualmente o ConfigMap `supported-versions` para tentar habilitar uma versão ausente.
>
> Esse recurso representa as versões declaradas pelo HyperShift Operator instalado.

### 11.4. Consultar a compatibilidade da CLI

```bash
hcp version
```

Segundo a documentação, esse comando informa a versão mais recente do OpenShift suportada pela CLI considerando o kubeconfig utilizado.

Devemos confrontar três informações:

1. Matriz oficial de suporte.
2. ConfigMap `supported-versions`.
3. Resultado de `hcp version`.

O objetivo é evitar utilizar uma CLI obtida de outro ambiente ou de uma distribuição incompatível.

### 11.5. Por que baixar a CLI do próprio Management Cluster?

Imagine que um administrador possua dois ambientes.

| Ambiente | Management Cluster | MCE |
|---|---|---|
| Ambiente A | OCP 4.21 | 2.11 |
| Ambiente B | OCP 4.22 | 2.17 |

Se ele reutilizar indiscriminadamente o mesmo binário `hcp` nos dois ambientes, poderá encontrar diferenças nos parâmetros disponíveis ou nas APIs esperadas.

Minha recomendação é obter a CLI pelo MCE correspondente e repetir a validação após atualizações relevantes do ambiente.

---

## 12. Preparando o Pull Secret da Red Hat

O Pull Secret é um dos principais pré-requisitos para a criação do Hosted Cluster.

Ele contém credenciais utilizadas para autenticação nos serviços de distribuição de imagens.

A documentação específica de HCP sobre OpenShift Virtualization 4.22 exige um Pull Secret válido para o repositório:

```text
quay.io/openshift-release-dev
```

### 12.1. Onde obter o Pull Secret?

A Red Hat disponibiliza o arquivo na Hybrid Cloud Console.

[Red Hat Hybrid Cloud Console — Pull Secret](https://console.redhat.com/openshift/install/pull-secret)

Utilize uma conta autorizada da organização.

Faça o download do arquivo e armazene-o em local protegido.

### 12.2. Armazenar o arquivo

Considerando que o arquivo foi baixado para o diretório `Downloads`:

```bash
install -m 600 \
  "$HOME/Downloads/pull-secret.txt" \
  "$HCP_HOME/credentials/pull-secret.json"
```

Criar a variável:

```bash
export PULL_SECRET="$HCP_HOME/credentials/pull-secret.json"
```

Validar as permissões:

```bash
ls -l "$PULL_SECRET"
```

Resultado esperado:

```text
-rw------- 1 admin admin ... pull-secret.json
```

### 12.3. Estrutura do Pull Secret

Exemplo sanitizado:

```json
{
  "auths": {
    "quay.io": {
      "auth": "<credencial-codificada>"
    },
    "registry.redhat.io": {
      "auth": "<credencial-codificada>"
    },
    "registry.connect.redhat.com": {
      "auth": "<credencial-codificada>"
    },
    "cloud.openshift.com": {
      "auth": "<credencial-codificada>"
    }
  }
}
```

O conteúdo real pode conter outros registros.

Os valores de autenticação devem ser tratados como credenciais confidenciais.

### 12.4. Validar a estrutura JSON

Não precisamos exibir o conteúdo do Pull Secret para verificar sua estrutura.

```bash
jq empty "$PULL_SECRET"
```

Se o arquivo possuir JSON válido, o comando finalizará sem apresentar erros.

Validar o objeto `auths`:

```bash
jq -e '.auths | type == "object"' "$PULL_SECRET"
```

Resultado esperado:

```text
true
```

Listar apenas os nomes dos registries:

```bash
jq -r '.auths | keys[]' "$PULL_SECRET"
```

Exemplo:

```text
cloud.openshift.com
quay.io
registry.connect.redhat.com
registry.redhat.io
```

Verificar especificamente a existência da entrada do Quay:

```bash
jq -e '.auths | has("quay.io")' "$PULL_SECRET"
```

Resultado esperado:

```text
true
```

Essa verificação confirma apenas a presença da entrada. Ela não comprova que as credenciais continuam válidas.

### 12.5. Como o Pull Secret participa do provisionamento?

```mermaid
flowchart TB
    PS[Pull Secret local]

    CLI[CLI hcp]

    SECRET[Secret no Management Cluster]

    HC[HostedCluster]

    CP[Componentes do Hosted Control Plane]

    VM[Workers RHCOS]

    REG[Registries de imagens]

    PS --> CLI
    CLI --> SECRET

    HC --> SECRET

    SECRET -. Credenciais .-> CP
    SECRET -. Distribuição de credenciais .-> VM

    CP --> REG
    VM --> REG
```

Durante a criação, informaremos o caminho do arquivo utilizando:

```bash
--pull-secret "$PULL_SECRET"
```

O HyperShift utiliza essa informação no processo de configuração do Hosted Cluster.

O arquivo local não precisa ser disponibilizado por um servidor HTTP ou compartilhamento de rede.

### 12.6. Pull Secret do Management Cluster e dos Hosted Clusters

O Management Cluster já possui seu próprio Pull Secret global.

Podemos confirmar a existência do recurso sem exibir as credenciais.

```bash
oc get secret pull-secret \
  -n openshift-config
```

Entretanto, a documentação de criação do Hosted Cluster KubeVirt prevê o fornecimento explícito do arquivo pelo parâmetro `--pull-secret`.

Portanto, devemos preparar esse artefato mesmo que o Management Cluster já consiga realizar downloads de imagens normalmente.

### 12.7. Impacto de um Pull Secret inválido

Problemas de autenticação nos registries podem afetar diferentes etapas.

- Inspeção da Release Image.
- Obtenção das imagens dos componentes.
- Inicialização de pods.
- Provisionamento dos workers.
- Reconciliação do Hosted Cluster.

Entre os sintomas que devemos investigar estão:

```text
Unauthorized
```

```text
Authentication required
```

```text
ErrImagePull
```

```text
ImagePullBackOff
```

Esses sintomas também podem ter outras causas, como DNS, conectividade, certificados ou referências incorretas de imagens.

Por isso, realizaremos um teste adicional da Release Image antes do provisionamento.

---

## 13. Preparando as chaves SSH

Durante a instalação tradicional do OpenShift, podemos fornecer uma chave SSH pública para permitir acesso administrativo aos nodes RHCOS.

Esse acesso é particularmente útil em situações de troubleshooting e recuperação.

No nosso ambiente, os workers serão máquinas virtuais RHCOS executadas pelo OpenShift Virtualization.

### 13.1. Qual é o objetivo da chave SSH?

Permitir acesso administrativo ao sistema operacional dos workers quando essa configuração estiver habilitada e houver conectividade.

Exemplos de situações nas quais esse acesso pode ser útil:

- Worker não consegue concluir o bootstrap.
- Kubelet não registra o node.
- Falha de comunicação com a API.
- Problemas na inicialização do RHCOS.
- Necessidade de análise direta do sistema operacional.

A preparação da chave é uma medida preventiva.

### 13.2. Gerar uma chave dedicada ao Hosted Cluster

Para nosso laboratório, considerando um ambiente sem FIPS, utilizaremos Ed25519.

```bash
export HC_NAME="hc-lab-01"
```

```bash
export HC_DIR="$HCP_HOME/clusters/$HC_NAME"
```

```bash
ssh-keygen \
  -t ed25519 \
  -C "admin@hc-lab-01" \
  -f "$HC_DIR/ssh/id_ed25519"
```

O comando solicitará uma passphrase.

Para uma chave administrativa persistente, recomendo protegê-la com uma passphrase adequada.

Serão gerados dois arquivos.

```text
id_ed25519
id_ed25519.pub
```

| Arquivo | Finalidade |
|---|---|
| `id_ed25519` | Chave privada |
| `id_ed25519.pub` | Chave pública |

Apenas a chave pública deve ser fornecida ao processo de provisionamento.

### 13.3. Ajustar permissões

```bash
chmod 700 "$HC_DIR/ssh"
```

```bash
chmod 600 "$HC_DIR/ssh/id_ed25519"
```

```bash
chmod 644 "$HC_DIR/ssh/id_ed25519.pub"
```

Definir as variáveis:

```bash
export SSH_PRIVATE_KEY="$HC_DIR/ssh/id_ed25519"
```

```bash
export SSH_PUBLIC_KEY="$HC_DIR/ssh/id_ed25519.pub"
```

### 13.4. Validar a chave

```bash
ssh-keygen -lf "$SSH_PUBLIC_KEY"
```

Exemplo de resultado:

```text
256 SHA256:xxxxxxxxxxxxxxxx admin@hc-lab-01 (ED25519)
```

A impressão digital permite identificar a chave sem divulgar a chave privada.

### 13.5. Ambientes com FIPS

A documentação do OpenShift 4.22 orienta utilizar algoritmos compatíveis com FIPS quando esse modo estiver habilitado.

Nesse cenário, utilizar RSA ou ECDSA.

Exemplo com RSA:

```bash
ssh-keygen \
  -t rsa \
  -b 4096 \
  -C "admin@hc-lab-01" \
  -f "$HC_DIR/ssh/id_rsa"
```

Se essa alternativa for adotada, ajuste também as variáveis que apontam para os arquivos.

### 13.6. A chave SSH é obrigatória para o hcp create cluster kubevirt?

Aqui precisamos fazer uma distinção importante.

O procedimento oficial de criação de Hosted Clusters KubeVirt do OpenShift 4.22 apresenta parâmetros como:

```text
--name
--node-pool-replicas
--pull-secret
--memory
--cores
--etcd-storage-class
--arch
--release-image
```

O parâmetro `--ssh-key` não aparece no procedimento específico de KubeVirt consultado.

A documentação de outras plataformas de Hosted Clusters apresenta esse parâmetro, mas isso não é suficiente para presumir que ele possui o mesmo comportamento na plataforma KubeVirt.

Portanto, devemos verificar a CLI efetivamente instalada.

```bash
hcp create cluster kubevirt --help | grep -i ssh
```

Também podemos consultar a API disponibilizada pelo Operator.

```bash
oc explain hostedcluster.spec.sshKey
```

Se a opção `--ssh-key` estiver disponível e sua descrição confirmar o uso de uma chave pública, poderemos utilizá-la conforme a sintaxe apresentada pela CLI.

```bash
--ssh-key "$SSH_PUBLIC_KEY"
```

> **Limitação documental**
>
> A preparação da chave SSH está contemplada nesta aula como medida operacional. Não foi possível confirmar, no procedimento oficial específico de KubeVirt 4.22, que o parâmetro `--ssh-key` seja obrigatório ou esteja disponível em todas as distribuições da CLI.
>
> Não adicionaremos esse parâmetro automaticamente ao comando de provisionamento sem essa validação.

### 13.7. A chave SSH garante acesso direto às VMs?

Não necessariamente.

Precisamos considerar também a conectividade entre a estação administrativa e a rede das VMs.

Como estudamos na Fase 3, uma máquina virtual conectada à Pod Network pode não possuir um endereço diretamente alcançável pela rede administrativa externa.

Portanto, devemos distinguir dois requisitos.

| Requisito | Finalidade |
|---|---|
| Chave SSH autorizada | Autenticar o usuário no sistema operacional |
| Caminho de rede disponível | Permitir que a conexão alcance o sistema operacional |

Também poderemos utilizar os mecanismos de console do OpenShift Virtualization durante o diagnóstico dos workers.

---

## 14. Entendendo as Release Images do OpenShift

Este é o principal conceito técnico que precisamos dominar antes da criação do Hosted Cluster.

Uma Release Image representa uma determinada versão do OpenShift Container Platform e referencia os componentes que fazem parte daquela distribuição.

Exemplo de referência:

```text
quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi
```

O valor `<patch>` deverá ser substituído por uma versão efetivamente publicada e validada.

### 14.1. Decomposição da referência

```text
quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi
```

| Parte | Finalidade |
|---|---|
| `quay.io` | Registry |
| `openshift-release-dev` | Organização |
| `ocp-release` | Repositório da Release Image |
| `4.22` | Versão minor |
| `<patch>` | Atualização de manutenção |
| `multi` | Referência multi-arquitetura |

A documentação de criação KubeVirt 4.22 utiliza como exemplo uma Release Image `4.20.14-multi`.

Em nosso laboratório, selecionaremos uma Release Image da série 4.22.

Não utilizaremos a versão de exemplo de outra minor como alvo de instalação.

### 14.2. Release Image e imagem de disco RHCOS

É importante não confundir esses dois conceitos.

| Característica | Release Image | Imagem RHCOS |
|---|---|---|
| Finalidade | Representar a distribuição do OpenShift | Inicializar o sistema operacional do worker |
| Tipo de utilização | Provisionamento e gerenciamento da versão | Disco ou imagem de boot da VM |
| Consumidores | Componentes responsáveis pelo provisionamento | Máquina virtual |
| Relação com NodePool | Define a versão dos componentes do cluster e dos nodes | Fornece o sistema operacional do worker |

A Release Image informada ao HyperShift não é um arquivo QCOW2 ou ISO que precisamos importar manualmente no OpenShift Virtualization.

O provisionamento das máquinas virtuais e de seus discos integra-se aos mecanismos de infraestrutura estudados na Fase 3.

### 14.3. Relação entre Release Image e Hosted Cluster

```mermaid
flowchart TB
    IMG[Release Image OCP 4.22]

    HC[HostedCluster]

    NP[NodePool]

    HO[HyperShift Operator]

    CPO[Control Plane Operator]

    CP[Componentes do Control Plane]

    WORKERS[Workers RHCOS]

    IMG --> HC
    IMG --> NP

    HC --> HO
    HO --> CPO

    CPO --> CP

    NP --> WORKERS
```

Quando criarmos nosso primeiro cluster, selecionaremos explicitamente a versão desejada utilizando:

```bash
--release-image "$RELEASE_IMAGE"
```

O objetivo é tornar o provisionamento reproduzível e evitar dependência de uma seleção implícita de versão.

### 14.4. A versão do Hosted Cluster precisa ser igual à do Management Cluster?

Não.

A documentação informa que a versão do Hosted Cluster depende das versões suportadas pelo HyperShift Operator disponibilizado pelo MCE.

Não existe uma relação direta que obrigue os dois clusters a utilizar exatamente a mesma versão.

Em nosso laboratório, adotaremos OCP 4.22 nos dois lados para reduzir variáveis durante o primeiro provisionamento.

---

## 15. Selecionando a Release Image para o hc-lab-01

Inicialmente, queremos uma versão da seguinte série:

```text
4.22.z
```

Onde `z` representa uma atualização de manutenção publicada.

### 15.1. Consultar a versão atual do Management Cluster

```bash
oc get clusterversion version \
  -o jsonpath='{.status.desired.version}{"\n"}'
```

Consultar sua imagem:

```bash
oc get clusterversion version \
  -o jsonpath='{.status.desired.image}{"\n"}'
```

Também podemos consultar o histórico.

```bash
oc get clusterversion version \
  -o json | jq '.status.history[0:3]'
```

Essa consulta permite identificar uma versão já utilizada pelo Management Cluster.

Ela pode servir como ponto de partida para nosso laboratório, desde que a versão seja compatível com o Hosted Cluster e sua plataforma.

### 15.2. Definir a versão desejada

Uma possibilidade para o laboratório é selecionar a mesma versão de manutenção do Management Cluster.

```bash
export OCP_VERSION=$(
  oc get clusterversion version \
    -o jsonpath='{.status.desired.version}'
)
```

Consultar:

```bash
echo "$OCP_VERSION"
```

Antes de prosseguir, confirme que corresponde à série 4.22 e que o Management Cluster está estabilizado.

```bash
oc get clusterversion
```

### 15.3. Construir a referência da Release Image

```bash
export RELEASE_REPOSITORY="quay.io/openshift-release-dev/ocp-release"
```

```bash
export RELEASE_IMAGE="${RELEASE_REPOSITORY}:${OCP_VERSION}-multi"
```

Consultar:

```bash
echo "$RELEASE_IMAGE"
```

Formato esperado:

```text
quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi
```

A existência da tag construída deverá ser validada antes de utilizá-la.

> **Importante**
>
> A matriz de suporte confirma a compatibilidade da série 4.22. Ela não confirma, isoladamente, que qualquer tag construída localmente esteja disponível no registry.
>
> Por esse motivo, não fixaremos nesta aula um número de patch arbitrário.

### 15.4. Arquitetura amd64 e imagem multi

Nosso ambiente físico utiliza processadores x86_64.

Na CLI `hcp`, a arquitetura correspondente será:

```bash
--arch amd64
```

A documentação informa que `amd64` é o valor padrão para a opção `--arch` do NodePool.

Usaremos o parâmetro explicitamente para documentar a escolha.

| Contexto | Identificação |
|---|---|
| Arquitetura dos servidores | x86_64 |
| Arquitetura Kubernetes | amd64 |
| Parâmetro do NodePool | `--arch amd64` |
| Release Image planejada | `-multi` |

A escolha de uma Release Image multi-arquitetura não altera a arquitetura física dos servidores nem elimina a necessidade de compatibilidade com a plataforma.

---

## 16. Validando a Release Image antes do provisionamento

A CLI `oc` disponibiliza o comando:

```bash
oc adm release info
```

Esse comando permite consultar as informações de uma Release Image.

### 16.1. Verificar as opções disponíveis

```bash
oc adm release info --help
```

Consultar os parâmetros de autenticação disponíveis:

```bash
oc adm release info --help | grep -i registry
```

### 16.2. Consultar a Release Image

```bash
oc adm release info "$RELEASE_IMAGE"
```

Quando a CLI instalada disponibilizar o parâmetro `--registry-config`, utilize o Pull Secret que será fornecido ao Hosted Cluster.

```bash
oc adm release info \
  --registry-config="$PULL_SECRET" \
  "$RELEASE_IMAGE"
```

O objetivo é validar, a partir do provisioner:

- Resolução DNS do registry.
- Conectividade HTTPS.
- Acesso à referência da imagem.
- Existência da versão selecionada.
- Capacidade de consultar os metadados da release.

Observe que o sucesso desse teste não comprova, sozinho, que todos os nodes e pods do Management Cluster possuem a mesma conectividade nem que todas as imagens referenciadas poderão ser baixadas.

### 16.3. Identificar a referência por digest

A documentação oficial apresenta o seguinte procedimento para obter o digest de uma Release Image a partir de uma tag.

```bash
oc adm release info "$RELEASE_IMAGE" \
  | grep "Pull From"
```

Exemplo de formato:

```text
Pull From: quay.io/openshift-release-dev/ocp-release@sha256:<digest>
```

### 16.4. Diferença entre tag e digest

**Referência por tag**

```text
quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi
```

**Referência por digest**

```text
quay.io/openshift-release-dev/ocp-release@sha256:<digest>
```

| Característica | Tag | Digest |
|---|---|---|
| Leitura humana | Mais simples | Mais extensa |
| Identificação da versão | Direta | Exige consulta dos metadados |
| Identificação do conteúdo | Indireta | Específica |
| Reprodutibilidade | Depende da referência | Maior precisão |

Para o laboratório conectado, utilizaremos inicialmente a tag validada, conforme o procedimento documentado de criação KubeVirt.

Recomendo também registrar o digest e os metadados da versão utilizada para fins de auditoria e reprodução.

Em imagens multi-arquitetura, tenha cuidado ao distinguir o digest do índice multi-arquitetura do digest de uma imagem específica de plataforma.

### 16.5. Salvar os metadados para referência

```bash
oc adm release info "$RELEASE_IMAGE" \
  > "$HC_DIR/logs/release-info.txt"
```

Consultar:

```bash
cat "$HC_DIR/logs/release-info.txt"
```

Esse arquivo poderá ser útil para comparação em futuras operações de upgrade e troubleshooting.

---

## 17. Planejando o nome e o namespace do Hosted Cluster

Embora ainda não estejamos criando o cluster, precisamos definir onde seus recursos administrativos serão armazenados.

A documentação do OpenShift 4.22 estabelece algumas restrições importantes.

- Cada Hosted Cluster deve possuir um nome único no ambiente.
- Não utilizar `clusters` como nome de Hosted Cluster.
- Não criar um Hosted Cluster no namespace de um ManagedCluster do MCE.
- Evitar armazenar todos os Hosted Clusters em um namespace compartilhado.

A última recomendação possui relação direta com backup e recuperação.

Quando diferentes Hosted Clusters compartilham um namespace, uma restauração pode modificar involuntariamente recursos pertencentes a outros clusters.

### 17.1. Organização proposta

| Hosted Cluster | Namespace administrativo proposto |
|---|---|
| `hc-lab-01` | `tenant-hc-lab-01` |
| `hc-dev-01` | `tenant-hc-dev-01` |
| `hc-hml-01` | `tenant-hc-hml-01` |
| `hc-prod-01` | `tenant-hc-prod-01` |
| `hc-prod-02` | `tenant-hc-prod-02` |

Para o primeiro cluster:

```bash
export HC_NAME="hc-lab-01"
```

```bash
export HC_NAMESPACE="tenant-hc-lab-01"
```

Essa convenção será utilizada em nosso laboratório.

O namespace administrativo contém a representação do Hosted Cluster e seus recursos relacionados.

O namespace em que o HyperShift executará os componentes do Hosted Control Plane deverá ser identificado após o provisionamento.

### 17.2. Verificar conflitos de nomes

```bash
oc get hostedclusters -A
```

```bash
oc get managedclusters
```

Verificar especificamente o nome planejado:

```bash
oc get hostedclusters -A -o json \
  | jq --arg name "$HC_NAME" \
    '.items[] | select(.metadata.name == $name) |
    {name: .metadata.name, namespace: .metadata.namespace}'
```

Consultar possível ManagedCluster existente:

```bash
oc get managedcluster "$HC_NAME" \
  --ignore-not-found
```

Consultar o namespace planejado:

```bash
oc get namespace "$HC_NAMESPACE" \
  --ignore-not-found
```

Verificar se o nome do namespace coincide com um ManagedCluster existente:

```bash
oc get managedcluster "$HC_NAMESPACE" \
  --ignore-not-found
```

Nesta etapa, ainda não criaremos o namespace.

### 17.3. Verificar o parâmetro de namespace na CLI

```bash
hcp create cluster kubevirt --help \
  | grep -i namespace
```

Na próxima aula, utilizaremos a opção disponibilizada pela CLI instalada para respeitar nossa organização de namespaces.

Essa decisão também exige atenção aos exemplos anteriores que utilizavam namespaces como `clusters-hc-prod-01`, pois esses exemplos pressupunham outra organização administrativa.

---

## 18. Preparando as variáveis de ambiente do primeiro Hosted Cluster

Agora podemos consolidar as informações que utilizaremos na próxima aula.

### 18.1. Arquivo de configuração do laboratório

Crie um arquivo chamado:

```text
~/hcp-lab/clusters/hc-lab-01/environment.sh
```

Conteúdo:

```bash
#!/usr/bin/env bash

# Diretório principal
export HCP_HOME="$HOME/hcp-lab"

# Ferramentas administrativas
export PATH="$HCP_HOME/bin:$PATH"

# Management Cluster
export MGMT_KUBECONFIG="$HCP_HOME/management/kubeconfig"
export KUBECONFIG="$MGMT_KUBECONFIG"

# Identificação do Hosted Cluster
export HC_NAME="hc-lab-01"
export HC_NAMESPACE="tenant-hc-lab-01"
export HC_DIR="$HCP_HOME/clusters/$HC_NAME"

# Credenciais
export PULL_SECRET="$HCP_HOME/credentials/pull-secret.json"

export SSH_PRIVATE_KEY="$HC_DIR/ssh/id_ed25519"
export SSH_PUBLIC_KEY="$HC_DIR/ssh/id_ed25519.pub"

# Plataforma
export HC_PLATFORM="kubevirt"
export HC_ARCH="amd64"

# Recursos dos workers
export HC_REPLICAS="3"
export HC_CORES="8"
export HC_MEMORY="32Gi"
export HC_ROOT_DISK="120Gi"

# Storage
export HC_ETCD_STORAGE_CLASS="storage-etcd"
export HC_VM_STORAGE_CLASS="storage-virt"

# Release Image
export RELEASE_REPOSITORY="quay.io/openshift-release-dev/ocp-release"

# Versão obtida do Management Cluster para avaliação inicial
export OCP_VERSION=$(
  oc --kubeconfig="$MGMT_KUBECONFIG" \
    get clusterversion version \
    -o jsonpath='{.status.desired.version}'
)

export RELEASE_IMAGE="${RELEASE_REPOSITORY}:${OCP_VERSION}-multi"

# Futuro kubeconfig do Hosted Cluster
export HC_KUBECONFIG="$HC_DIR/auth/kubeconfig"
```

### 18.2. Proteger o arquivo

```bash
chmod 600 "$HC_DIR/environment.sh"
```

### 18.3. Carregar as variáveis

```bash
source "$HOME/hcp-lab/clusters/hc-lab-01/environment.sh"
```

### 18.4. Conferir os valores

```bash
printf '%-25s %s\n' \
  "Hosted Cluster" "$HC_NAME" \
  "Namespace" "$HC_NAMESPACE" \
  "Plataforma" "$HC_PLATFORM" \
  "Arquitetura" "$HC_ARCH" \
  "Workers" "$HC_REPLICAS" \
  "vCPU" "$HC_CORES" \
  "Memória" "$HC_MEMORY" \
  "Disco" "$HC_ROOT_DISK" \
  "Storage etcd" "$HC_ETCD_STORAGE_CLASS" \
  "Storage VMs" "$HC_VM_STORAGE_CLASS" \
  "Versão" "$OCP_VERSION" \
  "Release Image" "$RELEASE_IMAGE"
```

Resultado ilustrativo:

```text
Hosted Cluster            hc-lab-01
Namespace                 tenant-hc-lab-01
Plataforma                kubevirt
Arquitetura              amd64
Workers                   3
vCPU                      8
Memória                   32Gi
Disco                     120Gi
Storage etcd              storage-etcd
Storage VMs               storage-virt
Versão                    4.22.<patch>
Release Image             quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi
```

### 18.5. Cuidado com a seleção dinâmica da versão

O arquivo acima utiliza a versão do Management Cluster como referência inicial do laboratório.

Isso significa que, se o Management Cluster for atualizado, uma nova execução do `source` poderá selecionar outra versão.

Para garantir a reprodução de um provisionamento já homologado, recomendo substituir a consulta dinâmica pelo valor explícito da versão validada antes da criação definitiva.

Em produção, cada Hosted Cluster deverá possuir sua própria versão desejada registrada na configuração declarativa.

---

## 19. Validando os parâmetros disponíveis na CLI hcp

Antes de montarmos o comando definitivo de criação, vamos consultar os parâmetros disponíveis na CLI instalada.

```bash
hcp create cluster kubevirt --help
```

Podemos salvar essa saída para referência.

```bash
hcp create cluster kubevirt --help \
  > "$HC_DIR/logs/hcp-create-kubevirt-help.txt"
```

Pesquisar os parâmetros relevantes:

```bash
grep -E -- \
  '--name|--namespace|--node-pool-replicas|--pull-secret|--memory|--cores|--arch|--release-image|--etcd-storage-class|--ssh-key|--root-volume' \
  "$HC_DIR/logs/hcp-create-kubevirt-help.txt"
```

### 19.1. Parâmetros documentados para KubeVirt 4.22

| Parâmetro | Finalidade |
|---|---|
| `--name` | Nome do Hosted Cluster |
| `--node-pool-replicas` | Quantidade inicial de workers |
| `--pull-secret` | Caminho do Pull Secret |
| `--memory` | Memória de cada VM |
| `--cores` | Quantidade de CPUs virtuais |
| `--etcd-storage-class` | StorageClass utilizada pelo etcd |
| `--arch` | Arquitetura do NodePool |
| `--release-image` | Release Image desejada |
| `--image-content-sources` | Configuração de fontes de imagens |
| `--additional-trust-bundle` | Certificados adicionais de confiança |
| `--disable-cluster-capabilities` | Desabilitação de capacidades opcionais |
| `--enable-cluster-capabilities` | Habilitação de capacidades opcionais |

Os parâmetros de fontes de imagens e certificados adicionais serão utilizados somente quando necessários ao ambiente.

Como nosso laboratório é conectado e inicialmente não utiliza um registry espelhado, não incluiremos essas configurações sem necessidade.

### 19.2. Parâmetros adicionais a confirmar

Também precisamos confirmar as opções disponíveis para:

- Namespace administrativo.
- Chave SSH.
- StorageClass do disco das VMs.
- Tamanho dos discos dos workers.
- Configuração de disponibilidade do control plane.
- Estratégias de publicação.
- Geração declarativa de manifests.

Essa verificação evita copiar parâmetros pertencentes a versões antigas ou a outras plataformas do HyperShift.

---

## 20. Validação preventiva do ambiente

Podemos consolidar as principais verificações em um pequeno script de diagnóstico.

Esse script é uma adaptação operacional para nosso laboratório. Ele realiza consultas e validações locais, sem criar um Hosted Cluster.

### 20.1. Script de preflight

Arquivo sugerido:

```text
~/hcp-lab/scripts/preflight-hcp.sh
```

```bash
#!/usr/bin/env bash

set -euo pipefail

echo "=== Ferramentas ==="

for tool in oc hcp jq ssh-keygen
do
  command -v "$tool" >/dev/null
  echo "[OK] $tool"
done

echo
echo "=== Management Cluster ==="

: "${MGMT_KUBECONFIG:?MGMT_KUBECONFIG ausente}"
: "${HC_NAME:?HC_NAME ausente}"
: "${HC_NAMESPACE:?HC_NAMESPACE ausente}"
: "${PULL_SECRET:?PULL_SECRET ausente}"
: "${RELEASE_IMAGE:?RELEASE_IMAGE ausente}"
: "${HC_ETCD_STORAGE_CLASS:?StorageClass etcd ausente}"
: "${HC_VM_STORAGE_CLASS:?StorageClass VM ausente}"

export KUBECONFIG="$MGMT_KUBECONFIG"

test -r "$KUBECONFIG"

oc whoami

SERVER=$(oc whoami --show-server)

echo "API: $SERVER"

if [[ "$SERVER" != "https://api.mgmt-01.example.com:6443" ]]
then
  echo "[ERRO] Management Cluster inesperado."
  exit 1
fi

echo
echo "=== MCE e HyperShift ==="

oc get managedcluster local-cluster

oc get deployment -n hypershift

oc get crd hostedclusters.hypershift.openshift.io

oc get crd nodepools.hypershift.openshift.io

oc get crd hostedcontrolplanes.hypershift.openshift.io

echo
echo "=== Permissões ==="

oc auth can-i create hostedclusters.hypershift.openshift.io \
  -n "$HC_NAMESPACE"

oc auth can-i create nodepools.hypershift.openshift.io \
  -n "$HC_NAMESPACE"

oc auth can-i create secrets \
  -n "$HC_NAMESPACE"

echo
echo "=== Versões suportadas ==="

oc get configmap supported-versions \
  -n hypershift \
  -o jsonpath='{.data.supported-versions}' \
  | jq -e '.versions | index("4.22") != null'

hcp version

echo
echo "=== Pull Secret ==="

test -s "$PULL_SECRET"

jq -e '.auths | has("quay.io")' \
  "$PULL_SECRET" >/dev/null

echo "[OK] Estrutura do Pull Secret"

echo
echo "=== Chave SSH ==="

if [[ -n "${SSH_PUBLIC_KEY:-}" && -r "$SSH_PUBLIC_KEY" ]]
then
  ssh-keygen -lf "$SSH_PUBLIC_KEY"
else
  echo "[AVISO] Chave SSH pública ausente."
fi

echo
echo "=== Storage ==="

oc get storageclass "$HC_ETCD_STORAGE_CLASS"

oc get storageclass "$HC_VM_STORAGE_CLASS"

echo
echo "=== Ingress ==="

WILDCARD_POLICY=$(
  oc get ingresscontroller default \
    -n openshift-ingress-operator \
    -o jsonpath='{.spec.routeAdmission.wildcardPolicy}'
)

if [[ "$WILDCARD_POLICY" != "WildcardsAllowed" ]]
then
  echo "[ERRO] Wildcard Routes não habilitadas."
  exit 1
fi

echo "[OK] WildcardsAllowed"

echo
echo "=== MetalLB ==="

oc get metallb -n metallb-system

oc get ipaddresspool hcp-pool \
  -n metallb-system

oc get l2advertisement hcp-l2-advertisement \
  -n metallb-system

echo
echo "=== Release Image ==="

if [[ "$RELEASE_IMAGE" != *":4.22."* ]]
then
  echo "[ERRO] Release Image fora da série 4.22."
  exit 1
fi

echo "$RELEASE_IMAGE"

oc adm release info \
  --registry-config="$PULL_SECRET" \
  "$RELEASE_IMAGE" >/dev/null

echo "[OK] Release Image consultada com sucesso."

echo
echo "=== Verificações básicas concluídas ==="
```

Antes de executar, confirme a disponibilidade de `--registry-config` na CLI `oc`, conforme apresentado anteriormente.

### 20.2. Executar

```bash
chmod 700 "$HCP_HOME/scripts/preflight-hcp.sh"
```

```bash
source "$HCP_HOME/clusters/hc-lab-01/environment.sh"
```

```bash
"$HCP_HOME/scripts/preflight-hcp.sh"
```

### 20.3. O que esse script não valida?

O script verifica pré-requisitos básicos, mas não substitui uma homologação completa.

Ele não comprova:

- Capacidade computacional disponível para todas as VMs.
- Latência adequada do storage de etcd.
- Disponibilidade de RWX para Live Migration.
- Funcionamento de todos os anúncios do MetalLB.
- Conectividade de todas as redes dos workers.
- Validade de todas as credenciais presentes no Pull Secret.
- Sucesso da reconciliação do Hosted Cluster.
- Disponibilidade da chave SSH no worker após a instalação.

Esses pontos exigem validações adicionais ou dependem do provisionamento real.

---

## 21. Troubleshooting inicial

### 21.1. ConsoleCLIDownload não encontrado

Sintoma:

```text
Error from server (NotFound):
consoleclidownloads.console.openshift.io
"hcp-cli-download" not found
```

Verificar:

```bash
oc get consoleclidownload
```

```bash
oc get multiclusterengine
```

```bash
oc get csv -n multicluster-engine
```

```bash
oc get pods -n hypershift
```

```bash
oc get managedcluster local-cluster
```

Investigar:

- Instalação incompleta do MCE.
- Componente HyperShift indisponível.
- Reconciliação ainda em andamento.
- Contexto Kubernetes incorreto.

Evite baixar um binário arbitrário de outra versão para contornar o problema.

---

### 21.2. Download da CLI apresenta erro de certificado

Sintoma:

```text
certificate verification failed
```

Verificar:

- Resolução DNS da URL.
- Certificado apresentado pelo endpoint.
- Cadeia de confiança do provisioner.
- Configuração de certificados corporativos.
- Existência de proxy ou inspeção TLS.

Utilize:

```bash
curl -vI "$HCP_DOWNLOAD_URL"
```

A solução preferencial é corrigir a cadeia de confiança necessária no sistema administrativo.

---

### 21.3. hcp retorna erro de autenticação

Sintoma:

```text
Unauthorized
```

Verificar:

```bash
echo "$KUBECONFIG"
```

```bash
oc whoami
```

```bash
oc whoami --show-server
```

```bash
oc config current-context
```

Se a própria CLI `oc` não consegue autenticar, corrija primeiro o acesso ao Management Cluster.

---

### 21.4. hcp retorna Forbidden

Sintoma ilustrativo:

```text
User cannot create resource "hostedclusters"
in API group "hypershift.openshift.io"
```

Verificar:

```bash
oc auth can-i create hostedclusters.hypershift.openshift.io \
  -n "$HC_NAMESPACE"
```

```bash
oc auth can-i create nodepools.hypershift.openshift.io \
  -n "$HC_NAMESPACE"
```

```bash
oc auth can-i create secrets \
  -n "$HC_NAMESPACE"
```

O erro indica que precisamos investigar a autorização da identidade utilizada.

---

### 21.5. Versão do OpenShift não suportada

Verificar:

```bash
hcp version
```

```bash
oc get csv -n multicluster-engine
```

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o jsonpath='{.data.supported-versions}' \
  | jq .
```

```bash
echo "$RELEASE_IMAGE"
```

Investigar:

- MCE instalado.
- Versão do HyperShift Operator.
- Origem da CLI `hcp`.
- Versão solicitada.
- Estado da reconciliação do Operator.
- Matriz de compatibilidade.

---

### 21.6. Release Image retorna Unauthorized

Executar:

```bash
jq -r '.auths | keys[]' "$PULL_SECRET"
```

```bash
oc adm release info \
  --registry-config="$PULL_SECRET" \
  "$RELEASE_IMAGE"
```

Investigar:

- Credenciais expiradas ou revogadas.
- Arquivo incorreto.
- Ausência de credenciais necessárias.
- Permissões de leitura.
- Autorização de acesso ao registry.

Não exponha o conteúdo integral do Pull Secret durante a coleta de evidências.

---

### 21.7. Release Image retorna manifest unknown

Verificar:

```bash
echo "$OCP_VERSION"
```

```bash
echo "$RELEASE_IMAGE"
```

Investigar:

- Tag inexistente.
- Erro de digitação.
- Sufixo de arquitetura incorreto.
- Repositório incorreto.
- Referência não publicada.

Esse cenário demonstra por que devemos validar uma tag antes de iniciar a instalação.

---

### 21.8. Parâmetro não reconhecido pela CLI

Exemplo:

```text
unknown flag
```

Primeiro, consultar o binário utilizado.

```bash
command -v hcp
```

```bash
type -a hcp
```

```bash
hcp version
```

```bash
hcp create cluster kubevirt --help
```

Investigar:

- Existência de mais de um binário `hcp` no PATH.
- CLI obtida de outro Management Cluster.
- Parâmetro pertencente a outra plataforma.
- Diferença entre versões do HyperShift.
- Documentação de versão diferente da instalada.

Não recomendo remover aleatoriamente parâmetros até o comando funcionar. Precisamos compreender qual configuração estava sendo solicitada e como ela deve ser representada na versão instalada.

---

## 22. Checklist antes do provisionamento

### 22.1. Estação administrativa

- [ ] Provisioner RHEL 9.8 disponível.
- [ ] CLI `oc` 4.22 instalada.
- [ ] `jq`, `wget`, `curl` e `tar` disponíveis.
- [ ] Diretórios administrativos organizados.
- [ ] Permissões dos arquivos protegidas.

### 22.2. Autenticação e autorização

- [ ] Kubeconfig do Management Cluster disponível.
- [ ] `oc whoami` retorna a identidade esperada.
- [ ] API corresponde ao `mgmt-01`.
- [ ] Permissões administrativas validadas.
- [ ] Permissões sobre HostedCluster verificadas.
- [ ] Permissões sobre NodePool verificadas.

### 22.3. MCE e HyperShift

- [ ] MCE 2.17 operacional.
- [ ] `local-cluster` disponível.
- [ ] HyperShift Operator operacional.
- [ ] CRDs presentes.
- [ ] ConfigMap `supported-versions` disponível.
- [ ] OCP 4.22 presente nas versões suportadas.

### 22.4. CLI hcp

- [ ] Download realizado pelo Management Cluster.
- [ ] Binário correspondente à arquitetura da estação.
- [ ] `hcp version` executado.
- [ ] Plataforma KubeVirt disponível.
- [ ] Parâmetros da CLI consultados.
- [ ] Ausência de binários conflitantes no PATH.

### 22.5. Credenciais

- [ ] Pull Secret obtido.
- [ ] Estrutura JSON válida.
- [ ] Entrada do Quay verificada.
- [ ] Permissões restritas.
- [ ] Chave SSH preparada, quando desejada.
- [ ] Método de configuração da chave confirmado na CLI instalada.
- [ ] Credenciais mantidas fora do GitHub.

### 22.6. Release Image

- [ ] Versão 4.22 selecionada.
- [ ] Arquitetura `amd64` definida.
- [ ] Referência da Release Image validada.
- [ ] Metadados consultados.
- [ ] Digest registrado para referência.
- [ ] Versão definitiva registrada explicitamente.

### 22.7. Identificação e infraestrutura

- [ ] Nome `hc-lab-01` disponível.
- [ ] Namespace administrativo planejado.
- [ ] Ausência de conflito com ManagedClusters.
- [ ] StorageClass de etcd disponível.
- [ ] StorageClass das VMs disponível.
- [ ] MetalLB operacional.
- [ ] Wildcard Routes habilitadas.
- [ ] Variáveis de ambiente carregadas.

---

## 23. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

1. Qual é a diferença entre `openshift-install` e `hcp`?

2. Por que a CLI `hcp` pode ser executada no provisioner sem que ele precise permanecer ligado após a criação?

3. Por que utilizamos o kubeconfig do Management Cluster para criar um Hosted Cluster?

4. Qual é a diferença entre as permissões do administrador e as permissões do HyperShift Operator?

5. Como identificar as versões suportadas pelo HyperShift instalado?

6. Qual é a relação entre MCE, HyperShift Operator, CLI `hcp` e Release Image?

7. Por que precisamos fornecer um Pull Secret mesmo quando o Management Cluster já possui um?

8. Qual é a diferença entre uma Release Image e uma imagem de disco RHCOS?

9. Como validar uma Release Image antes do provisionamento?

10. Por que devemos utilizar namespaces administrativos separados para diferentes Hosted Clusters?

11. Por que a existência de uma chave SSH não garante conectividade direta com uma VM?

12. Como evitar que a atualização do Management Cluster altere inadvertidamente a versão planejada para um novo Hosted Cluster?

---

## 24. Estado atual da nossa infraestrutura

Considerando a conclusão bem-sucedida dos procedimentos apresentados até agora:

```mermaid
flowchart TB
    subgraph ADMIN[Estação administrativa RHEL 9.8]
        OC[oc 4.22]
        CLI[CLI hcp]
        KCFG[Kubeconfig Management]
        PULL[Pull Secret validado]
        KEY[Chave SSH preparada]
        ENV[Variáveis de ambiente]
        RELEASE[Release Image validada]
    end

    subgraph MGMT[Management Cluster OCP 4.22]
        API[Kubernetes API]

        MCE[MCE 2.17]
        HO[HyperShift Operator]
        VIRT[OpenShift Virtualization]
        STORAGE[Storage]
        MLB[MetalLB]
        ING[Ingress e DNS]
    end

    OC --> API
    CLI --> API

    MCE --> HO

    HO -. Próxima aula .-> HC[HostedCluster hc-lab-01]

    HC -. Próxima aula .-> NP[NodePool]

    NP -. Próxima aula .-> VM[3 Workers KubeVirt]

    style HC fill:#fff3cd,stroke:#d39e00,color:#000
    style NP fill:#fff3cd,stroke:#d39e00,color:#000
    style VM fill:#fff3cd,stroke:#d39e00,color:#000
```

| Componente | Estado esperado |
|---|---|
| Management Cluster | Preparado |
| OpenShift Virtualization | Preparado |
| MCE 2.17 | Preparado |
| HyperShift Operator | Preparado |
| MetalLB | Preparado |
| DNS e Ingress | Preparados |
| CLI `hcp` | Instalada |
| Autenticação | Validada |
| Permissões | Validadas |
| Pull Secret | Preparado |
| Chaves SSH | Preparadas |
| Release Image | Selecionada e validada |
| HostedCluster | Ainda não criado |
| NodePool | Ainda não criado |
| Workers KubeVirt | Ainda não provisionados |

Os comandos apresentados são procedimentos de laboratório. Nenhuma dessas operações foi executada em um cluster real durante a elaboração desta aula.

---

## 25. Próxima aula

Na próxima aula, finalmente executaremos o provisionamento do primeiro Hosted Cluster sobre OpenShift Virtualization.

Vamos estudar:

- Criação do namespace administrativo.
- Construção do comando `hcp create cluster kubevirt`.
- Definição dos recursos computacionais das VMs.
- Seleção do storage para etcd e workers.
- Configuração da disponibilidade do control plane.
- Seleção da Release Image.
- Criação do HostedCluster.
- Criação do NodePool.
- Identificação dos recursos gerados.
- Acompanhamento inicial do provisionamento.
- Validação dos primeiros estados de reconciliação.

Manteremos o foco no procedimento de criação. A análise detalhada dos manifests e o acompanhamento interno do provisionamento serão aprofundados nas Aulas 06 e 07.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Container Platform 4.22 — Hosted Control Planes

1. [Installing the hosted control planes command-line interface](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-installing_the_hosted_control_planes_command_line_interface_intro)  
   Finalidade da CLI `hcp`, métodos de instalação e recomendações para operações de Day 2.

2. [Installing the hosted control planes command-line interface from the terminal](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_cli_terminal)  
   Obtenção da CLI pelo recurso ConsoleCLIDownload, instalação do binário e procedimentos de validação.

3. [Installing the hosted control planes command-line interface by using the web console](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_cli_console)  
   Download e instalação da CLI pela console do OpenShift.

4. [Versioning for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)  
   Versionamento independente dos componentes, HyperShift Operator, CLI `hcp` e ConfigMap `supported-versions`.

5. [Support matrix for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_support_matrix_3)  
   Compatibilidade entre MCE 2.17, Management Cluster e versões dos Hosted Clusters.

6. [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)  
   Requisitos administrativos, kubeconfig, Pull Secret, storage, networking e identificação dos Hosted Clusters.

7. [Creating a hosted cluster with the KubeVirt platform by using the CLI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_create_hc_cli)  
   Parâmetros de criação do Hosted Cluster KubeVirt, arquitetura, recursos dos workers, Release Image e organização dos namespaces.

### Red Hat OpenShift Container Platform 4.22 — Ferramentas administrativas e credenciais

8. [OpenShift CLI (oc) developer commands](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/reference-oc_by_example_content)  
   Comandos administrativos da CLI `oc`, autenticação e verificações com `oc auth can-i`.

9. [Obtaining the installation program](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_obtaining_installer_install_a_private_cluster_on_gcp)  
   Obtenção do Pull Secret pela Hybrid Cloud Console e autenticação nos serviços de distribuição de imagens. Utilizada a orientação geral sobre credenciais.

10. [Generating a key pair for cluster node SSH access](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ssh_agent_using_install_on_gcp_dedicated)  
    Procedimento geral de geração de chaves SSH para RHCOS, utilização da conta `core` e considerações sobre FIPS.

11. [Extracting the release image digest](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/disconnected_environments-hcp_dc_extract)  
    Consulta da Release Image e identificação do digest utilizando `oc adm release info`. Utilizada a técnica de identificação da imagem, embora a seção esteja inserida no procedimento de ambientes desconectados.

12. [Red Hat Hybrid Cloud Console — Pull Secret](https://console.redhat.com/openshift/install/pull-secret)  
    Portal oficial indicado pela documentação para obtenção das credenciais de acesso aos registries da Red Hat.

---

<a name="aula-05"></a>

# Aula 05 — Provisionando o primeiro Hosted Cluster KubeVirt com a CLI hcp

[↑ Voltar ao índice](#indice)

**Fase 4 — HyperShift e provisionamento de Hosted Clusters**  
**Versões de referência — OpenShift Container Platform 4.22, OpenShift Virtualization 4.22 e MCE 2.17**

---

## 1. Objetivo da aula

Nesta aula, chegamos ao principal objetivo operacional da Fase 4 até o momento.

Vamos provisionar nosso primeiro Hosted Cluster OpenShift sobre a infraestrutura de OpenShift Virtualization instalada no Management Cluster Bare Metal.

O cluster será denominado `hc-lab-01`.

Utilizaremos a CLI `hcp` para solicitar a criação do Hosted Control Plane e de um NodePool composto por três máquinas virtuais RHCOS.

Ao final desta aula, você deverá ser capaz de:

- Validar os pré-requisitos finais do provisionamento.
- Definir o namespace administrativo do Hosted Cluster.
- Selecionar a Release Image.
- Configurar CPU, memória e disco dos workers virtuais.
- Selecionar as StorageClasses utilizadas pelas VMs e pelo etcd.
- Restringir o provisionamento das VMs aos servidores físicos destinados à virtualização.
- Compreender os parâmetros do comando `hcp create cluster kubevirt`.
- Executar o provisionamento.
- Identificar os recursos criados no Management Cluster.
- Acompanhar a inicialização do Hosted Control Plane.
- Obter o kubeconfig do novo cluster.
- Realizar as primeiras validações funcionais.

Manteremos o foco no procedimento de instalação. A análise detalhada dos manifests e dos mecanismos internos de reconciliação será realizada nas Aulas 06 e 07.

---

## 2. Arquitetura que vamos provisionar

### 2.1. Infraestrutura existente

Até o momento, preparamos o seguinte ambiente.

| Componente | Configuração |
|---|---|
| Management Cluster | `mgmt-01` |
| Plataforma | IPI Bare Metal |
| OpenShift Container Platform | 4.22 |
| OpenShift Virtualization | 4.22 |
| MCE | 2.17 |
| RHACM | Não instalado |
| HyperShift Operator | Habilitado |
| Masters físicos | 3 |
| Infra nodes físicos | 3 |
| Workers físicos de virtualização | 6 |
| CNI | OVN-Kubernetes |
| MetalLB | Configurado |
| IPAddressPool | `192.168.10.200-229` |
| Wildcard Routes | Habilitadas |
| Storage para virtualização | `storage-virt` |
| Storage para etcd | `storage-etcd` |
| Estação administrativa | Provisioner RHEL 9.8 |

### 2.2. Configuração desejada para o Hosted Cluster

| Parâmetro | Valor |
|---|---|
| Nome | `hc-lab-01` |
| Namespace administrativo | `tenant-hc-lab-01` |
| Plataforma | KubeVirt |
| Versão | OCP 4.22.z |
| Arquitetura | amd64 |
| Disponibilidade desejada do control plane | HighlyAvailable |
| Quantidade de NodePools | 1 |
| Workers virtuais | 3 |
| vCPU por worker | 8 |
| Memória por worker | 32 GiB |
| Disco por worker | 120 GiB |
| StorageClass das VMs | `storage-virt` |
| StorageClass do etcd | `storage-etcd` |
| Rede das VMs | Pod Network padrão |
| Ingress | Comportamento padrão do HCP |
| Seleção de servidores físicos | `workload-profile=virtualization` |
| Registry | Conectado |

Os nomes das StorageClasses e os labels representam as configurações planejadas para nosso laboratório.

Precisaremos confirmar sua existência antes de executar o provisionamento.

### 2.3. Arquitetura esperada após a instalação

```mermaid
flowchart TB
    ADMIN[Administrador]

    CLI[CLI hcp]

    subgraph MGMT[Management Cluster OCP 4.22]
        API[API Management Cluster]

        subgraph OPERATORS[Operators]
            MCE[MCE 2.17]
            HO[HyperShift Operator]
            HCO[HyperConverged Operator]
        end

        subgraph NS[Namespace tenant-hc-lab-01]
            HC[HostedCluster hc-lab-01]
            NP[NodePool]
            SEC[Secrets]
        end

        subgraph HCP[Hosted Control Plane hc-lab-01]
            CPO[Control Plane Operator]
            KAPI[kube-apiserver]
            ETCD[etcd]
            KCM[kube-controller-manager]
            KS[kube-scheduler]
            OAUTH[OAuth]
            IGN[Ignition]
        end

        subgraph VIRT[OpenShift Virtualization]
            VM1[Worker VM 01<br/>8 vCPU - 32 GiB]
            VM2[Worker VM 02<br/>8 vCPU - 32 GiB]
            VM3[Worker VM 03<br/>8 vCPU - 32 GiB]
        end

        subgraph STORAGE[Storage]
            S1[storage-etcd]
            S2[storage-virt]
        end

        API --> NS

        MCE --> HO

        HC --> HO
        NP --> HO

        HO --> CPO

        CPO --> KAPI
        CPO --> ETCD
        CPO --> KCM
        CPO --> KS
        CPO --> OAUTH
        CPO --> IGN

        NP -. Provisionamento .-> VIRT

        HCO --> VIRT

        ETCD --> S1

        VM1 --> S2
        VM2 --> S2
        VM3 --> S2

        VM1 --> KAPI
        VM2 --> KAPI
        VM3 --> KAPI
    end

    ADMIN --> CLI
    CLI --> API
```

Observe que o Hosted Cluster será constituído por duas camadas principais.

**Control Plane**

Executado como workloads no Management Cluster.

**Data Plane**

Executado em três máquinas virtuais provisionadas pelo OpenShift Virtualization.

Essas duas camadas formarão um cluster OpenShift logicamente independente.

---

## 3. O que será criado durante o provisionamento?

Antes de executar qualquer comando, precisamos compreender o que estamos solicitando ao HyperShift.

### 3.1. HostedCluster

O recurso `HostedCluster` representa a configuração principal do cluster hospedado.

Ele contém informações relacionadas a:

- Versão do OpenShift.
- Plataforma de infraestrutura.
- Configuração de rede.
- Configuração do control plane.
- Storage do etcd.
- Referências a credenciais.
- Publicação dos serviços.
- Disponibilidade dos componentes.

Podemos considerá-lo o recurso central que representa o estado desejado do Hosted Cluster.

### 3.2. NodePool

O `NodePool` representa um conjunto escalável de workers associados ao Hosted Cluster.

No nosso cenário, ele definirá:

- Quantidade de máquinas virtuais.
- Arquitetura dos workers.
- CPU.
- Memória.
- Disco de sistema operacional.
- StorageClass.
- Plataforma KubeVirt.
- Seleção dos servidores físicos elegíveis.

### 3.3. HostedControlPlane

O `HostedControlPlane` é o recurso utilizado na reconciliação do control plane hospedado.

Ele representa as configurações necessárias para a disponibilização dos componentes do control plane.

### 3.4. Recursos relacionados à virtualização

Durante a reconciliação do NodePool, serão envolvidos recursos da camada de virtualização.

Entre os recursos que acompanharemos estão:

- VirtualMachine.
- VirtualMachineInstance.
- PersistentVolumeClaim.
- DataVolume, quando utilizado pelo fluxo de provisionamento.
- Pods `virt-launcher`.

### 3.5. Relação entre os recursos

```mermaid
flowchart TD
    CLI[hcp create cluster kubevirt]

    HC[HostedCluster]
    NP[NodePool]
    S[Secrets]

    HO[HyperShift Operator]

    HCP[HostedControlPlane]

    CPO[Control Plane Operator]

    CP[Componentes do Control Plane]

    PROV[Controllers de provisionamento<br/>da infraestrutura KubeVirt]

    VM[VirtualMachine]

    VMI[VirtualMachineInstance]

    VL[virt-launcher]

    NODE[Node registrado no Hosted Cluster]

    CLI --> HC
    CLI --> NP
    CLI --> S

    HC --> HO
    NP --> HO

    HO --> HCP
    HCP --> CPO
    CPO --> CP

    NP --> PROV
    PROV --> VM
    VM --> VMI
    VMI --> VL
    VL -. Inicialização do RHCOS .-> NODE

    NODE --> CP
```

Esse diagrama representa o fluxo lógico simplificado. Os controllers e recursos intermediários responsáveis pela criação dos workers serão analisados na Aula 07.

> **Ponto importante**
>
> A execução do comando `hcp create cluster kubevirt` inicia um processo assíncrono de reconciliação.
>
> O término do comando não representa necessariamente o término da instalação do Hosted Cluster.

---

## 4. Passo 1 — Preparar a sessão administrativa

Todos os comandos iniciais serão executados no nosso provisioner RHEL 9.8, utilizando o kubeconfig do Management Cluster.

### 4.1. Carregar as variáveis da Aula 04

```bash
source "$HOME/hcp-lab/clusters/hc-lab-01/environment.sh"
```

Confirmar o kubeconfig:

```bash
echo "$KUBECONFIG"
```

Resultado esperado:

```text
/home/admin/hcp-lab/management/kubeconfig
```

### 4.2. Confirmar a identidade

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

### 4.3. Conferir as ferramentas

```bash
oc version
```

```bash
hcp version
```

```bash
hcp create cluster kubevirt --help
```

### 4.4. Conferir as variáveis

```bash
printf '%-25s %s\n' \
  "Management kubeconfig" "$MGMT_KUBECONFIG" \
  "Hosted Cluster" "$HC_NAME" \
  "Namespace" "$HC_NAMESPACE" \
  "Arquitetura" "$HC_ARCH" \
  "Workers" "$HC_REPLICAS" \
  "CPU" "$HC_CORES" \
  "Memória" "$HC_MEMORY" \
  "Disco" "$HC_ROOT_DISK" \
  "Storage etcd" "$HC_ETCD_STORAGE_CLASS" \
  "Storage VMs" "$HC_VM_STORAGE_CLASS" \
  "Release Image" "$RELEASE_IMAGE"
```

Resultado ilustrativo:

```text
Management kubeconfig     /home/admin/hcp-lab/management/kubeconfig
Hosted Cluster            hc-lab-01
Namespace                 tenant-hc-lab-01
Arquitetura               amd64
Workers                   3
CPU                       8
Memória                   32Gi
Disco                     120Gi
Storage etcd               storage-etcd
Storage VMs               storage-virt
Release Image             quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi
```

Não prossiga enquanto houver variáveis vazias ou referências de exemplo ainda não substituídas.

---

## 5. Passo 2 — Validar a saúde do Management Cluster

Antes de adicionar uma nova carga de trabalho à infraestrutura, precisamos confirmar que o ambiente existente está saudável.

### 5.1. ClusterOperators

```bash
oc get clusteroperators
```

Esperamos encontrar os Operators relevantes com as seguintes condições:

```text
AVAILABLE     True
PROGRESSING   False
DEGRADED      False
```

Para identificar rapidamente componentes que merecem investigação:

```bash
oc get clusteroperators -o json | jq -r '
  .items[]
  | select(
      any(
        .status.conditions[];
        (.type == "Available" and .status != "True")
        or
        (.type == "Degraded" and .status == "True")
        or
        (.type == "Progressing" and .status == "True")
      )
    )
  | .metadata.name
'
```

### 5.2. Nodes físicos

```bash
oc get nodes -o wide
```

### 5.3. OpenShift Virtualization

```bash
oc get hyperconverged \
  -n openshift-cnv
```

```bash
oc get kubevirt \
  -n openshift-cnv
```

```bash
oc get cdi
```

```bash
oc get pods -n openshift-cnv
```

### 5.4. MCE e HyperShift

```bash
oc get multiclusterengine
```

```bash
oc get managedcluster local-cluster
```

```bash
oc get deployment -n hypershift
```

```bash
oc get pods -n hypershift
```

### 5.5. Versões suportadas

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o jsonpath='{.data.supported-versions}' \
  | jq .
```

Confirmar a presença da série 4.22:

```bash
oc get configmap supported-versions \
  -n hypershift \
  -o jsonpath='{.data.supported-versions}' \
  | jq -e '.versions | index("4.22") != null'
```

Resultado esperado:

```text
true
```

### 5.6. MetalLB e Ingress

```bash
oc get metallb,ipaddresspool,l2advertisement \
  -n metallb-system
```

```bash
oc get ingresscontroller default \
  -n openshift-ingress-operator \
  -o jsonpath='{.spec.routeAdmission.wildcardPolicy}{"\n"}'
```

Resultado esperado:

```text
WildcardsAllowed
```

Essas verificações complementam o preflight preparado na Aula 04.

---

## 6. Passo 3 — Validar a capacidade computacional

Vamos provisionar três máquinas virtuais com oito vCPUs e 32 GiB de memória cada.

### 6.1. Capacidade solicitada pelos workers

| Recurso | Por worker | Total para 3 workers |
|---|---:|---:|
| vCPU | 8 | 24 |
| Memória | 32 GiB | 96 GiB |
| Disco | 120 GiB | 360 GiB |
| Máquinas virtuais | 1 | 3 |

Esses valores representam os recursos configurados nas máquinas virtuais.

Ainda precisamos considerar:

- Overhead das VMs.
- Recursos dos pods `virt-launcher`.
- Recursos do Hosted Control Plane.
- Recursos do etcd.
- Capacidade já utilizada pelo Management Cluster.
- Capacidade disponível para Live Migration.
- Reserva para falha de um servidor físico.

Portanto, possuir exatamente 96 GiB de memória livre na infraestrutura não é suficiente para concluir que o ambiente está dimensionado adequadamente.

### 6.2. Identificar os servidores destinados à virtualização

Na Fase 3, planejamos utilizar o seguinte label:

```text
workload-profile=virtualization
```

Consultar:

```bash
oc get nodes \
  -l workload-profile=virtualization \
  -L topology.kubernetes.io/zone
```

Resultado ilustrativo:

```text
NAME       STATUS   ROLES    ZONE
worker-0   Ready    worker   rack-a
worker-1   Ready    worker   rack-a
worker-2   Ready    worker   rack-b
worker-3   Ready    worker   rack-b
worker-4   Ready    worker   rack-c
worker-5   Ready    worker   rack-c
```

Se o comando não retornar servidores, não devemos configurar esse seletor no provisionamento até corrigirmos os labels ou definirmos outro conjunto elegível.

### 6.3. Consultar recursos disponíveis

```bash
oc get nodes \
  -l workload-profile=virtualization \
  -o custom-columns='NAME:.metadata.name,CPU:.status.allocatable.cpu,MEMORY:.status.allocatable.memory'
```

Verificar o consumo quando as métricas estiverem disponíveis:

```bash
oc adm top nodes
```

Analisar individualmente os recursos solicitados:

```bash
oc describe node worker-0
```

Observe principalmente:

```text
Capacity
Allocatable
Allocated resources
```

Como estudamos na Fase 3, o consumo observado pelas métricas e a capacidade já comprometida por requests representam informações diferentes.

### 6.4. Distribuição desejada das VMs

Idealmente, gostaríamos de alcançar uma distribuição semelhante à seguinte:

```mermaid
flowchart TB
    NP[NodePool hc-lab-01]

    subgraph A[Rack A]
        W0[Worker físico 0]
        W1[Worker físico 1]
        VM1[VM Worker 01]

        W0 --> VM1
    end

    subgraph B[Rack B]
        W2[Worker físico 2]
        W3[Worker físico 3]
        VM2[VM Worker 02]

        W2 --> VM2
    end

    subgraph C[Rack C]
        W4[Worker físico 4]
        W5[Worker físico 5]
        VM3[VM Worker 03]

        W4 --> VM3
    end

    NP --> VM1
    NP --> VM2
    NP --> VM3
```

Entretanto, o parâmetro `--vm-node-selector` que utilizaremos restringe os servidores elegíveis.

**Ele não garante, isoladamente, uma VM por rack ou uma VM por servidor físico.**

A distribuição efetiva deverá ser verificada após a criação. As políticas avançadas de distribuição serão estudadas nas Aulas 08 e 09 desta fase.

---

## 7. Passo 4 — Selecionar e validar o storage

No provisionamento do Hosted Cluster existem diferentes necessidades de armazenamento.

Precisamos distinguir o storage do control plane, dos workers e das aplicações.

### 7.1. As três camadas de armazenamento

```mermaid
flowchart TB
    subgraph MGMT[Management Cluster]
        subgraph CP[Hosted Control Plane]
            ETCD[etcd]
            PVC1[PVCs do etcd]
        end

        subgraph VIRT[OpenShift Virtualization]
            VM[Workers KubeVirt]
            PVC2[PVCs dos discos RHCOS]
        end

        SC1[StorageClass storage-etcd]
        SC2[StorageClass storage-virt]
        SC3[StorageClass para aplicações]

        ETCD --> PVC1
        PVC1 --> SC1

        VM --> PVC2
        PVC2 --> SC2
    end

    subgraph HC[Hosted Cluster]
        APP[Aplicações]
        PVC3[PVCs das aplicações]
        CSI[KubeVirt CSI]
    end

    APP --> PVC3
    PVC3 --> CSI
    CSI -. Mapeamento .-> SC3
```

| Camada | Utilização | StorageClass planejada |
|---|---|---|
| Control plane | Persistência do etcd | `storage-etcd` |
| Workers | Discos de sistema operacional RHCOS | `storage-virt` |
| Aplicações | Persistência dos workloads internos | Configuração posterior |

A documentação do OpenShift 4.22 informa que, na ausência de configuração avançada de storage, a StorageClass padrão é utilizada para as imagens das VMs, o mapeamento do KubeVirt CSI e os volumes do etcd.

Para nosso laboratório, configuraremos explicitamente o storage do etcd e das VMs.

### 7.2. Verificar as StorageClasses

```bash
oc get storageclass
```

Resultado ilustrativo:

```text
NAME                       PROVISIONER
storage-virt (default)     <csi-provider>
storage-etcd               <csi-provider>
storage-hcp-apps           <csi-provider>
```

Consultar as duas classes:

```bash
oc get storageclass "$HC_ETCD_STORAGE_CLASS" -o yaml
```

```bash
oc get storageclass "$HC_VM_STORAGE_CLASS" -o yaml
```

### 7.3. Verificar os StorageProfiles

```bash
oc get storageprofile
```

```bash
oc get storageprofile "$HC_VM_STORAGE_CLASS" -o yaml
```

Na camada de virtualização, queremos confirmar as características homologadas na Fase 3, incluindo o suporte adequado a RWX para Live Migration.

### 7.4. Storage do etcd

Utilizaremos o parâmetro:

```bash
--etcd-storage-class "$HC_ETCD_STORAGE_CLASS"
```

Equivalente a:

```bash
--etcd-storage-class storage-etcd
```

O etcd possui requisitos de latência sensíveis ao comportamento do storage.

A documentação de pré-requisitos do HCP recomenda dedicar dispositivos de armazenamento rápidos às instâncias de etcd hospedadas.

Em produção, é importante que a seleção da StorageClass esteja fundamentada em testes reais de desempenho, disponibilidade e comportamento durante falhas.

A existência de uma StorageClass chamada `storage-etcd` não garante essas características.

### 7.5. Storage dos workers virtuais

Utilizaremos:

```bash
--root-volume-storage-class storage-virt
```

Esse parâmetro seleciona a StorageClass responsável pelos discos de sistema operacional das máquinas virtuais.

A documentação específica de KubeVirt 4.22 também apresenta o parâmetro:

```bash
--root-volume-size 64
```

Para nosso laboratório, desejamos discos de 120 GiB.

### 7.6. Ajuste importante em relação à Aula 04

Na aula anterior, definimos:

```bash
export HC_ROOT_DISK="120Gi"
```

O procedimento oficial de configuração do volume raiz apresenta um valor numérico para `--root-volume-size`.

Portanto, precisamos verificar a unidade e o tipo aceitos pela CLI instalada.

```bash
hcp create cluster kubevirt --help \
  | grep -A 2 -- '--root-volume-size'
```

Caso a ajuda confirme um valor inteiro em GiB, utilizaremos:

```bash
export HC_ROOT_VOLUME_SIZE="${HC_ROOT_DISK%Gi}"
```

Consultar:

```bash
echo "$HC_ROOT_VOLUME_SIZE"
```

Resultado:

```text
120
```

O parâmetro da CLI ficará:

```bash
--root-volume-size 120
```

> **Atenção**
>
> A seção oficial consultada confirma o formato numérico, mas não explicita a unidade na descrição recuperada. Confirme a unidade na ajuda do binário instalado antes de executar o comando.

---

## 8. Passo 5 — Validar a estratégia de disponibilidade

Queremos que nosso primeiro Hosted Cluster seja criado com uma configuração adequada para estudarmos posteriormente cenários de manutenção, falhas e recuperação.

### 8.1. Alta disponibilidade do control plane

Em uma arquitetura de Hosted Control Planes, podemos encontrar políticas de disponibilidade como:

- `HighlyAvailable`.
- `SingleReplica`.

Essas políticas estão relacionadas à disponibilidade dos componentes do control plane.

O objetivo da política `HighlyAvailable` é manter redundância dos componentes apropriados.

A política `SingleReplica` reduz a quantidade de réplicas e pode representar uma economia de recursos, com redução de tolerância a falhas.

| Característica | HighlyAvailable | SingleReplica |
|---|---|---|
| Redundância dos componentes aplicáveis | Maior | Menor |
| Consumo de recursos | Maior | Menor |
| Tolerância a falhas | Maior | Menor |
| Estudo de manutenção em produção | Mais representativo | Limitado |
| Objetivo do nosso laboratório | Sim | Não prioritário |

### 8.2. Não confundir disponibilidade do control plane com quantidade de workers

Considere o seguinte parâmetro:

```bash
--node-pool-replicas 3
```

Ele solicita três workers virtuais.

A quantidade de workers não define a quantidade de réplicas do kube-apiserver ou dos membros do etcd.

São configurações independentes.

```mermaid
flowchart TB
    HC[HostedCluster hc-lab-01]

    AP[Política de disponibilidade<br/>do Control Plane]

    NP[NodePool com 3 réplicas]

    CP[Componentes do Control Plane]

    VM1[Worker VM 01]
    VM2[Worker VM 02]
    VM3[Worker VM 03]

    HC --> AP
    HC --> NP

    AP --> CP

    NP --> VM1
    NP --> VM2
    NP --> VM3
```

### 8.3. Confirmar a disponibilidade do parâmetro na CLI

```bash
hcp create cluster kubevirt --help \
  | grep -A 3 -- '--control-plane-availability-policy'
```

Consultar também as opções de disponibilidade:

```bash
hcp create cluster kubevirt --help \
  | grep -i -A 2 availability
```

Se a ajuda específica de KubeVirt confirmar esse parâmetro e o valor `HighlyAvailable`, utilizaremos:

```bash
--control-plane-availability-policy HighlyAvailable
```

Também podemos consultar o schema instalado:

```bash
oc explain hostedcluster.spec.controllerAvailabilityPolicy
```

```bash
oc explain hostedcluster.spec.infrastructureAvailabilityPolicy
```

> **Limitação documental**
>
> A documentação de criação de Hosted Clusters sobre Bare Metal com agentes apresenta explicitamente `--control-plane-availability-policy=HighlyAvailable`. O procedimento específico de criação KubeVirt 4.22 consultado não enumera essa opção.
>
> Não devemos transferir automaticamente para KubeVirt os valores padrão documentados para outra plataforma. Por isso, confirmaremos o parâmetro na CLI e validaremos a política efetivamente aplicada após a criação.
>
> Se a alta disponibilidade for um requisito obrigatório do ambiente, não prossiga sem confirmar como ela será configurada.

### 8.4. Alta disponibilidade efetiva

Mesmo com a política apropriada, precisamos validar posteriormente:

- Quantidade de réplicas dos componentes.
- Distribuição dos pods entre servidores físicos.
- Disponibilidade dos PVCs do etcd.
- Distribuição entre domínios de falha.
- Capacidade do Management Cluster durante manutenção.
- Disponibilidade dos endpoints externos.

Uma política declarada de alta disponibilidade precisa ser acompanhada de uma infraestrutura física capaz de sustentá-la.

---

## 9. Passo 6 — Validar o namespace administrativo

Na Aula 04, definimos:

```bash
export HC_NAME="hc-lab-01"
```

```bash
export HC_NAMESPACE="tenant-hc-lab-01"
```

### 9.1. Por que utilizar um namespace próprio?

A documentação do OpenShift 4.22 recomenda evitar armazenar todos os Hosted Clusters em um namespace compartilhado.

Uma das principais justificativas é reduzir o risco de que uma operação de backup ou restore de um Hosted Cluster modifique recursos de outros clusters.

Adotaremos um namespace administrativo por Hosted Cluster.

```text
Management Cluster
│
├── tenant-hc-lab-01
│   ├── HostedCluster
│   ├── NodePool
│   └── Secrets
│
├── tenant-hc-dev-01
│   ├── HostedCluster
│   ├── NodePool
│   └── Secrets
│
└── tenant-hc-prod-01
    ├── HostedCluster
    ├── NodePool
    └── Secrets
```

### 9.2. Verificar conflitos

```bash
oc get hostedclusters -A
```

```bash
oc get managedclusters
```

Verificar o nome planejado:

```bash
oc get hostedclusters -A -o json \
  | jq --arg name "$HC_NAME" \
    '.items[] | select(.metadata.name == $name)'
```

Verificar conflitos com ManagedClusters:

```bash
oc get managedcluster "$HC_NAME" \
  --ignore-not-found
```

```bash
oc get managedcluster "$HC_NAMESPACE" \
  --ignore-not-found
```

Consultar o namespace:

```bash
oc get namespace "$HC_NAMESPACE" \
  --ignore-not-found
```

Se o namespace já existir, examine sua finalidade antes de reutilizá-lo.

### 9.3. Confirmar o parâmetro de namespace da CLI

```bash
hcp create cluster kubevirt --help \
  | grep -A 2 -- '--namespace'
```

Precisamos confirmar que o binário instalado permite selecionar o namespace administrativo por meio dessa opção.

O procedimento oficial de criação KubeVirt utiliza o namespace `clusters` nos exemplos de acompanhamento e não explicita a opção de namespace na lista de parâmetros apresentada.

Para nosso procedimento, sua confirmação é necessária porque adotamos uma organização diferente da convencional.

### 9.4. Criar o namespace

Após confirmar a ausência de conflito e a possibilidade de selecionar o namespace pela CLI:

```bash
oc create namespace "$HC_NAMESPACE"
```

Resultado esperado:

```text
namespace/tenant-hc-lab-01 created
```

Validar:

```bash
oc get namespace "$HC_NAMESPACE"
```

```text
NAME                STATUS   AGE
tenant-hc-lab-01    Active   10s
```

### 9.5. Namespace administrativo e namespace do control plane

Existem duas localizações que precisaremos acompanhar.

| Namespace | Conteúdo |
|---|---|
| Namespace administrativo | HostedCluster, NodePool e Secrets de acesso |
| Namespace do Hosted Control Plane | Componentes do control plane e recursos relacionados |

Os exemplos oficiais utilizando o namespace administrativo `clusters` apresentam namespaces de control plane no formato:

```text
clusters-<nome-do-hosted-cluster>
```

Como escolhemos outro namespace administrativo, identificaremos o namespace real criado pelo HyperShift após o provisionamento.

Não o criaremos manualmente.

---

## 10. Passo 7 — Validar a Release Image e o Pull Secret

### 10.1. Confirmar o Pull Secret

```bash
test -s "$PULL_SECRET" \
  && echo "Pull Secret encontrado"
```

```bash
jq -e '.auths | has("quay.io")' "$PULL_SECRET"
```

Resultado esperado:

```text
true
```

### 10.2. Confirmar a Release Image

```bash
echo "$RELEASE_IMAGE"
```

Formato esperado:

```text
quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi
```

A tag precisa ter sido efetivamente validada na Aula 04.

Utilizando a opção de autenticação confirmada na CLI `oc`:

```bash
oc adm release info \
  --registry-config="$PULL_SECRET" \
  "$RELEASE_IMAGE"
```

### 10.3. Registrar a release selecionada

```bash
oc adm release info \
  --registry-config="$PULL_SECRET" \
  "$RELEASE_IMAGE" \
  > "$HC_DIR/logs/release-info.txt"
```

Registrar também a referência utilizada:

```bash
printf '%s\n' "$RELEASE_IMAGE" \
  > "$HC_DIR/logs/release-image.txt"
```

Uma vez homologada, mantenha essa versão explicitamente definida no ambiente do `hc-lab-01`.

### 10.4. Chave SSH

Confirmar a existência da chave pública:

```bash
ssh-keygen -lf "$SSH_PUBLIC_KEY"
```

Consultar a CLI:

```bash
hcp create cluster kubevirt --help \
  | grep -i -A 2 ssh
```

Conforme discutido na Aula 04, não utilizaremos automaticamente `--ssh-key`, pois sua disponibilidade não foi confirmada no procedimento oficial específico de KubeVirt.

Se o binário instalado confirmar o suporte à opção e ao fornecimento de uma chave pública, ela poderá ser adicionada ao comando final.

---

## 11. Passo 8 — Definir a configuração de rede

Para o primeiro Hosted Cluster, utilizaremos o comportamento padrão da plataforma KubeVirt.

Nossa intenção é reduzir as variáveis envolvidas no provisionamento inicial.

### 11.1. Rede das VMs

Utilizaremos a Pod Network padrão do Management Cluster.

Não configuraremos inicialmente:

- Interfaces adicionais via Multus.
- NetworkAttachmentDefinitions secundárias.
- VLANs adicionais.
- Bridges adicionais.
- Redes dedicadas para os workers virtuais.

A documentação permite configurar redes adicionais e até desabilitar a conexão com a rede padrão. Esses cenários serão estudados posteriormente.

### 11.2. Ingress das aplicações

Não forneceremos inicialmente o parâmetro:

```bash
--base-domain
```

Dessa forma, utilizaremos o comportamento padrão estudado na Aula 03.

Domínio esperado para aplicações:

```text
*.apps.hc-lab-01.apps.mgmt-01.example.com
```

Exemplo futuro:

```text
https://teste.apps.hc-lab-01.apps.mgmt-01.example.com
```

Lembre-se de que o comportamento padrão de Ingress de Hosted Clusters KubeVirt suporta HTTPS na porta 443 e rejeita HTTP sem criptografia na porta 80.

### 11.3. Publicação dos endpoints do control plane

Não construiremos manualmente os Services do kube-apiserver, OAuth ou Ignition.

Utilizaremos a estratégia resultante do provisionamento da plataforma e inspecionaremos posteriormente os recursos gerados.

Isso nos permitirá identificar:

- Estratégia de publicação efetivamente selecionada.
- IPs atribuídos pelo MetalLB.
- Services criados.
- Routes criadas.
- Portas utilizadas.
- Endpoints publicados.

A configuração avançada dessas estratégias será estudada na Fase 5.

---

## 12. Passo 9 — Construir o comando de provisionamento

Agora reuniremos as configurações preparadas.

### 12.1. Parâmetros principais

A documentação oficial de criação KubeVirt 4.22 apresenta os parâmetros fundamentais para criação do Hosted Cluster.

As seções específicas de storage e scheduling complementam esse procedimento.

| Parâmetro | Valor planejado |
|---|---|
| Plataforma | `kubevirt` |
| `--name` | `hc-lab-01` |
| `--namespace` | `tenant-hc-lab-01` |
| `--node-pool-replicas` | `3` |
| `--pull-secret` | Caminho do Pull Secret |
| `--cores` | `8` |
| `--memory` | `32Gi` |
| `--arch` | `amd64` |
| `--release-image` | Release Image validada |
| `--etcd-storage-class` | `storage-etcd` |
| `--root-volume-storage-class` | `storage-virt` |
| `--root-volume-size` | `120`, após confirmação da unidade |
| `--vm-node-selector` | `workload-profile=virtualization` |

O parâmetro de namespace deverá ter sido confirmado pela ajuda da CLI instalada.

### 12.2. Definir o seletor das VMs

```bash
export HC_VM_NODE_SELECTOR="workload-profile=virtualization"
```

A documentação do OpenShift 4.22 informa que, por padrão, as VMs criadas por um NodePool podem ser agendadas nos nodes disponíveis.

O argumento `--vm-node-selector` permite restringir esse conjunto.

Em nosso ambiente:

```bash
--vm-node-selector workload-profile=virtualization
```

permitirá restringir as VMs aos servidores que possuem esse label, respeitando também os demais requisitos de scheduling.

### 12.3. Comando completo planejado

Após confirmar os parâmetros e as unidades apresentados anteriormente, o comando de criação será:

```bash
hcp create cluster kubevirt \
  --name "$HC_NAME" \
  --namespace "$HC_NAMESPACE" \
  --node-pool-replicas "$HC_REPLICAS" \
  --pull-secret "$PULL_SECRET" \
  --cores "$HC_CORES" \
  --memory "$HC_MEMORY" \
  --arch "$HC_ARCH" \
  --release-image "$RELEASE_IMAGE" \
  --etcd-storage-class "$HC_ETCD_STORAGE_CLASS" \
  --root-volume-storage-class "$HC_VM_STORAGE_CLASS" \
  --root-volume-size "$HC_ROOT_VOLUME_SIZE" \
  --vm-node-selector "$HC_VM_NODE_SELECTOR"
```

O bloco acima apresenta a composição do comando. No próximo passo, faremos uma única execução utilizando uma lista de argumentos com validações preventivas.

### 12.4. Como ficaria com os valores expandidos?

Exemplo ilustrativo:

```bash
hcp create cluster kubevirt \
  --name hc-lab-01 \
  --namespace tenant-hc-lab-01 \
  --node-pool-replicas 3 \
  --pull-secret /home/admin/hcp-lab/credentials/pull-secret.json \
  --cores 8 \
  --memory 32Gi \
  --arch amd64 \
  --release-image 'quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi' \
  --etcd-storage-class storage-etcd \
  --root-volume-storage-class storage-virt \
  --root-volume-size 120 \
  --vm-node-selector workload-profile=virtualization
```

O valor `<patch>` é apenas um marcador ilustrativo.

### 12.5. Configuração adicional de alta disponibilidade

Se confirmada pela ajuda da plataforma KubeVirt, acrescentaremos:

```bash
--control-plane-availability-policy HighlyAvailable
```

### 12.6. Configuração adicional de SSH

Caso confirmada pela CLI instalada:

```bash
--ssh-key "$SSH_PUBLIC_KEY"
```

### 12.7. Quais parâmetros deixaremos de utilizar?

| Parâmetro | Motivo |
|---|---|
| `--base-domain` | Utilizaremos o domínio padrão |
| `--additional-network` | Inicialmente utilizaremos a Pod Network |
| `--attach-default-network=false` | Manteremos a rede padrão |
| `--image-content-sources` | Ambiente conectado |
| `--additional-trust-bundle` | Não planejamos uma CA adicional nesta etapa |
| `--disable-cluster-capabilities` | Manteremos as capacidades padrão |
| `--enable-cluster-capabilities` | Não adicionaremos capacidades opcionais nesta etapa |

Essa configuração facilita o diagnóstico inicial, mantendo o provisionamento próximo ao procedimento oficial da plataforma.

---

## 13. Entendendo cada parâmetro do comando

### 13.1. `--name`

```bash
--name hc-lab-01
```

Define o nome do Hosted Cluster.

Esse nome será utilizado na identificação dos recursos e na composição de diferentes objetos relacionados ao cluster.

A documentação exige um nome único e diferente dos ManagedClusters existentes.

### 13.2. `--namespace`

```bash
--namespace tenant-hc-lab-01
```

Seleciona o namespace administrativo planejado para os recursos do cluster, quando disponível na CLI instalada.

Essa organização permitirá separar os recursos administrativos de cada Hosted Cluster.

### 13.3. `--node-pool-replicas`

```bash
--node-pool-replicas 3
```

Solicita a criação de um NodePool inicial contendo três workers.

A documentação informa que é necessário especificar um número de réplicas igual ou superior a zero para criar o NodePool correspondente.

Sem a definição do número de réplicas, o procedimento pode criar o Hosted Cluster sem NodePools.

| Valor | Comportamento esperado |
|---|---|
| `0` | NodePool sem workers ativos |
| `1` | Um worker virtual |
| `3` | Três workers virtuais |
| `6` | Seis workers virtuais |
| Omitido | Nenhum NodePool criado pelo fluxo documentado |

Essa característica é importante porque o control plane pode existir independentemente da quantidade de workers provisionados.

### 13.4. `--pull-secret`

```bash
--pull-secret "$PULL_SECRET"
```

Informa o arquivo com as credenciais necessárias para acesso aos registries.

A CLI utiliza o conteúdo desse arquivo na preparação dos recursos do Hosted Cluster.

### 13.5. `--cores`

```bash
--cores 8
```

Define a quantidade de CPUs virtuais solicitadas para cada máquina virtual do NodePool inicial.

O valor é individual por worker.

```text
3 workers × 8 vCPUs = 24 vCPUs
```

Esse cálculo não determina automaticamente a quantidade de CPUs físicas exclusivas reservadas pelo KubeVirt.

A política de alocação de CPU depende das configurações de virtualização e dos recursos efetivamente gerados.

### 13.6. `--memory`

```bash
--memory 32Gi
```

Define a memória de cada worker virtual.

```text
3 workers × 32 GiB = 96 GiB
```

O consumo do Management Cluster incluirá também os recursos adicionais necessários à execução das VMs.

### 13.7. `--arch`

```bash
--arch amd64
```

Determina a arquitetura do NodePool.

Utilizamos `amd64` porque nossa infraestrutura física é x86_64.

### 13.8. `--release-image`

```bash
--release-image "$RELEASE_IMAGE"
```

Define a versão desejada do OpenShift Container Platform para o Hosted Cluster.

O parâmetro permite selecionar explicitamente uma versão suportada pelo HyperShift.

### 13.9. `--etcd-storage-class`

```bash
--etcd-storage-class storage-etcd
```

Seleciona a StorageClass utilizada para persistência do etcd hospedado.

Essa seleção é independente do disco dos workers virtuais.

### 13.10. `--root-volume-storage-class`

```bash
--root-volume-storage-class storage-virt
```

Seleciona a StorageClass para os discos das máquinas virtuais KubeVirt.

É nessa camada que devemos considerar os requisitos de provisionamento, clonagem, desempenho e Live Migration.

### 13.11. `--root-volume-size`

```bash
--root-volume-size 120
```

Define o tamanho do volume raiz de cada worker, conforme o formato e a unidade confirmados na CLI.

O objetivo do nosso laboratório é provisionar 120 GiB por worker.

### 13.12. `--vm-node-selector`

```bash
--vm-node-selector workload-profile=virtualization
```

Restringe os servidores físicos elegíveis para executar as VMs.

Esse parâmetro atua sobre a localização dos workers virtuais no Management Cluster.

Ele não configura o placement dos pods do Hosted Control Plane nem o scheduling das aplicações internas do Hosted Cluster.

---

## 14. Passo 10 — Executar o provisionamento

Chegamos ao momento de criar o Hosted Cluster.

### 14.1. Última verificação dos parâmetros

```bash
hcp create cluster kubevirt --help \
  > "$HC_DIR/logs/hcp-create-kubevirt-help.txt"
```

Consultar os parâmetros críticos:

```bash
grep -E -- \
  '--namespace|--root-volume-size|--root-volume-storage-class|--vm-node-selector|--control-plane-availability-policy|--ssh-key' \
  "$HC_DIR/logs/hcp-create-kubevirt-help.txt"
```

Antes de executar o procedimento abaixo, confirme que:

- `--namespace` está disponível.
- `--root-volume-size` aceita o valor numérico planejado na unidade desejada.
- `--control-plane-availability-policy` aceita `HighlyAvailable`.
- O seletor corresponde aos servidores físicos elegíveis.
- A Release Image foi validada.

### 14.2. Montar os argumentos com validação preventiva

Como desejamos explicitamente alta disponibilidade, o exemplo operacional a seguir interrompe a execução caso a CLI não disponibilize esse parâmetro.

Isso evita criar involuntariamente o cluster com uma política de disponibilidade desconhecida.

```bash
create_hc_lab_01() {
  local help_output

  help_output="$(hcp create cluster kubevirt --help)" || return 1

  local required_flags=(
    --name
    --namespace
    --node-pool-replicas
    --pull-secret
    --cores
    --memory
    --arch
    --release-image
    --etcd-storage-class
    --root-volume-storage-class
    --root-volume-size
    --vm-node-selector
    --control-plane-availability-policy
  )

  local flag

  for flag in "${required_flags[@]}"
  do
    if ! grep -Eq -- "(^|[[:space:]])${flag}([[:space:]=]|$)" \
      <<< "$help_output"
    then
      echo "[ERRO] Parâmetro não confirmado: $flag"
      return 1
    fi
  done

  if [[ "$(oc whoami --show-server)" != \
    "https://api.mgmt-01.example.com:6443" ]]
  then
    echo "[ERRO] Management Cluster inesperado."
    return 1
  fi

  if [[ ! -s "$PULL_SECRET" ]]
  then
    echo "[ERRO] Pull Secret ausente."
    return 1
  fi

  if [[ ! "${HC_ROOT_VOLUME_SIZE:-}" =~ ^[0-9]+$ ]]
  then
    echo "[ERRO] Tamanho do volume raiz inválido."
    return 1
  fi

  if [[ ! "$RELEASE_IMAGE" =~ :4\.22\.[0-9]+-multi$ ]]
  then
    echo "[ERRO] Release Image fora do padrão do laboratório."
    return 1
  fi

  local existing_cluster

  existing_cluster="$(
    oc get hostedcluster "$HC_NAME" \
      -n "$HC_NAMESPACE" \
      --ignore-not-found \
      -o name
  )" || return 1

  if [[ -n "$existing_cluster" ]]
  then
    echo "[ERRO] Hosted Cluster já existente."
    return 1
  fi

  local args=(
    create cluster kubevirt
    --name "$HC_NAME"
    --namespace "$HC_NAMESPACE"
    --node-pool-replicas "$HC_REPLICAS"
    --pull-secret "$PULL_SECRET"
    --cores "$HC_CORES"
    --memory "$HC_MEMORY"
    --arch "$HC_ARCH"
    --release-image "$RELEASE_IMAGE"
    --etcd-storage-class "$HC_ETCD_STORAGE_CLASS"
    --root-volume-storage-class "$HC_VM_STORAGE_CLASS"
    --root-volume-size "$HC_ROOT_VOLUME_SIZE"
    --vm-node-selector "$HC_VM_NODE_SELECTOR"
    --control-plane-availability-policy HighlyAvailable
  )

  hcp "${args[@]}"
}
```

A função é uma adaptação operacional para o nosso laboratório. Ela não substitui a validação semântica da ajuda da CLI, especialmente quanto à unidade do disco e aos valores aceitos pela política de disponibilidade.

Caso tenha confirmado o suporte a SSH e deseje configurá-lo, acrescente ao array `args`:

```bash
--ssh-key "$SSH_PUBLIC_KEY"
```

### 14.3. Executar uma única vez

```bash
create_hc_lab_01
```

A partir desse momento, a CLI começará a solicitar a criação dos recursos necessários no Management Cluster.

Não apresentarei uma saída textual específica do comando como se ela fosse garantida, pois o formato das mensagens pode variar conforme o binário instalado.

O primeiro indicador objetivo de sucesso será a existência dos recursos `HostedCluster` e `NodePool`.

> **Importante**
>
> Se o comando apresentar timeout ou erro após iniciar a criação, verifique os recursos existentes antes de executá-lo novamente.
>
> É possível que uma parte dos recursos já tenha sido persistida na API do Management Cluster.

---

## 15. O que acontece depois da execução do comando?

A partir desse momento, começam diversos processos de reconciliação.

### 15.1. Sequência lógica simplificada

```mermaid
sequenceDiagram
    participant Admin as Administrador
    participant CLI as CLI hcp
    participant API as API Management
    participant HO as HyperShift Operator
    participant CPO as Control Plane Operator
    participant KV as KubeVirt
    participant VM as Worker RHCOS
    participant HC as API Hosted Cluster

    Admin->>CLI: create cluster kubevirt

    CLI->>API: Cria recursos administrativos

    API->>HO: Disponibiliza HostedCluster e NodePool

    HO->>API: Reconcilia HostedControlPlane

    HO->>CPO: Disponibiliza o Control Plane Operator

    CPO->>API: Cria componentes do control plane

    CPO->>HC: Inicializa a API hospedada

    HO->>KV: Inicia fluxo de provisionamento dos workers

    KV->>VM: Cria e inicializa as VMs

    VM->>HC: Registra os workers

    HC-->>VM: Reconciliação dos nodes

    Admin->>API: Consulta HostedCluster

    Admin->>HC: Consulta nodes e ClusterOperators
```

As etapas podem ocorrer parcialmente em paralelo e envolver recursos intermediários que não estão representados no diagrama.

### 15.2. Comparação com IPI tradicional

| Etapa | IPI VMware tradicional | HyperShift KubeVirt |
|---|---|---|
| Solicitação de instalação | openshift-install | hcp |
| Bootstrap | VM de bootstrap | Fluxo de inicialização do control plane hospedado |
| Control plane | VMs masters | Pods no Management Cluster |
| Persistência do etcd | Storage dos masters | PVCs no Management Cluster |
| Workers | VMs no vSphere | VMs KubeVirt |
| Gerenciamento da infraestrutura | Integração com vSphere | Operators e recursos Kubernetes |
| Representação do cluster | Cluster instalado | HostedCluster |
| Representação dos workers | MachineSets | NodePools |
| Acompanhamento | Logs do instalador e APIs | Recursos, condições, eventos e logs |

Você perceberá que o processo de instalação se torna muito mais centrado na observação de recursos Kubernetes e na atuação dos controllers.

---

## 16. Passo 11 — Acompanhar o HostedCluster

Abra outro terminal e carregue as variáveis.

```bash
source "$HOME/hcp-lab/clusters/hc-lab-01/environment.sh"
```

### 16.1. Verificar a criação do recurso

```bash
oc get hostedcluster \
  -n "$HC_NAMESPACE"
```

Também podemos acompanhar continuamente:

```bash
oc get hostedcluster \
  -n "$HC_NAMESPACE" \
  -w
```

Durante o provisionamento, os campos de disponibilidade e progresso serão atualizados.

Quando o provisionamento estiver concluído, esperamos um resultado semelhante ao exemplo oficial.

```text
NAME        VERSION    PROGRESS    AVAILABLE   PROGRESSING
hc-lab-01   4.22.z     Completed   True        False
```

A mensagem deverá indicar que o Hosted Control Plane está disponível.

### 16.2. Consultar o recurso completo

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o yaml
```

Nesta etapa, observe especialmente:

```yaml
spec:
```

e:

```yaml
status:
```

O `spec` representa a configuração desejada.

O `status` apresenta a visão dos controllers sobre o estado atual da reconciliação.

### 16.3. Consultar as condições

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq -r '
    .status.conditions[]? |
    [
      .type,
      .status,
      .reason,
      .message
    ] | @tsv
  '
```

Esse comando é especialmente útil durante instalações que aparentemente não apresentam progresso.

Ele permite identificar:

- Condições ainda não satisfeitas.
- Dependências pendentes.
- Mensagens de erro.
- Motivos registrados pelos controllers.

### 16.4. Consultar as políticas efetivamente aplicadas

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '{
    controllerAvailabilityPolicy:
      .spec.controllerAvailabilityPolicy,
    infrastructureAvailabilityPolicy:
      .spec.infrastructureAvailabilityPolicy,
    release:
      .spec.release,
    platform:
      .spec.platform.type
  }'
```

Precisamos verificar o valor resultante no recurso e posteriormente comparar com a quantidade de réplicas efetivamente criada.

---

## 17. Passo 12 — Acompanhar o NodePool

Consultar:

```bash
oc get nodepool \
  -n "$HC_NAMESPACE"
```

Acompanhar continuamente:

```bash
oc get nodepool \
  -n "$HC_NAMESPACE" \
  -w
```

Não presumiremos antecipadamente o nome gerado para o NodePool.

Podemos identificá-lo pelo relacionamento com o Hosted Cluster.

```bash
oc get nodepool \
  -n "$HC_NAMESPACE" \
  -o json | jq -r \
  --arg name "$HC_NAME" '
    .items[]
    | select(.spec.clusterName == $name)
    | .metadata.name
  '
```

Como nosso laboratório possui um único NodePool inicial:

```bash
export NP_NAME=$(
  oc get nodepool \
    -n "$HC_NAMESPACE" \
    -o json | jq -r \
    --arg name "$HC_NAME" '
      .items[]
      | select(.spec.clusterName == $name)
      | .metadata.name
    '
)
```

Consultar:

```bash
echo "$NP_NAME"
```

### 17.1. Verificar a configuração criada

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o yaml
```

Para visualizar apenas as configurações principais:

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '{
    clusterName: .spec.clusterName,
    replicas: .spec.replicas,
    release: .spec.release,
    platform: .spec.platform
  }'
```

Queremos confirmar:

- Associação com `hc-lab-01`.
- Três réplicas desejadas.
- Plataforma KubeVirt.
- Configuração de CPU.
- Configuração de memória.
- Configuração de disco.
- StorageClass.
- Seletor de nodes físicos.

### 17.2. Consultar o estado do NodePool

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.status'
```

Consultar as condições:

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq -r '
    .status.conditions[]? |
    [
      .type,
      .status,
      .reason,
      .message
    ] | @tsv
  '
```

O HostedCluster e o NodePool possuem ciclos de reconciliação relacionados, mas independentes.

Portanto, é possível que o control plane já esteja disponível enquanto os workers ainda estão sendo provisionados.

---

## 18. Passo 13 — Identificar o namespace do Hosted Control Plane

Agora precisamos localizar os componentes do control plane hospedado.

### 18.1. Consultar HostedControlPlanes existentes

```bash
oc get hostedcontrolplanes -A
```

Identificar o recurso correspondente:

```bash
oc get hostedcontrolplanes -A \
  -o json | jq -r \
  --arg name "$HC_NAME" '
    .items[]
    | select(.metadata.name == $name)
    | [
        .metadata.namespace,
        .metadata.name
      ] | @tsv
  '
```

Após confirmar que encontramos uma única correspondência:

```bash
export HCP_NAMESPACE=$(
  oc get hostedcontrolplanes -A \
    -o json | jq -r \
    --arg name "$HC_NAME" '
      .items[]
      | select(.metadata.name == $name)
      | .metadata.namespace
    '
)
```

Consultar:

```bash
echo "$HCP_NAMESPACE"
```

Se o resultado estiver vazio, o recurso pode ainda não ter sido criado.

Nesse caso, retorne às condições do HostedCluster e aos eventos do namespace administrativo.

### 18.2. Consultar os pods

```bash
oc get pods \
  -n "$HCP_NAMESPACE" \
  -o wide
```

Acompanhar:

```bash
oc get pods \
  -n "$HCP_NAMESPACE" \
  -w
```

Entre os componentes que poderemos identificar durante a reconciliação estão:

| Componente | Responsabilidade |
|---|---|
| Control Plane Operator | Reconciliação dos componentes hospedados |
| etcd | Persistência do estado do cluster |
| kube-apiserver | API Kubernetes |
| kube-controller-manager | Controllers Kubernetes |
| kube-scheduler | Scheduling dos workloads do Hosted Cluster |
| openshift-apiserver | APIs adicionais do OpenShift |
| OAuth | Autenticação |
| Ignition Server | Configuração inicial dos workers |
| Cluster API | Gerenciamento do ciclo de vida das máquinas |
| Konnectivity | Comunicação entre as camadas |
| Catalog Operator | Gerenciamento dos catálogos de Operators |

A composição e os nomes exatos dos pods podem variar conforme a versão e as capacidades habilitadas.

### 18.3. Consultar Deployments e StatefulSets

```bash
oc get deployments,statefulsets \
  -n "$HCP_NAMESPACE"
```

Verificar a distribuição física:

```bash
oc get pods \
  -n "$HCP_NAMESPACE" \
  -o custom-columns='POD:.metadata.name,NODE:.spec.nodeName,PHASE:.status.phase'
```

Essa consulta nos permitirá identificar se componentes redundantes estão concentrados nos mesmos servidores físicos.

---

## 19. Passo 14 — Acompanhar o provisionamento dos volumes

### 19.1. Consultar PVCs

```bash
oc get pvc \
  -n "$HCP_NAMESPACE"
```

Consultar todos os detalhes:

```bash
oc get pvc \
  -n "$HCP_NAMESPACE" \
  -o custom-columns='NAME:.metadata.name,STATUS:.status.phase,CLASS:.spec.storageClassName,SIZE:.spec.resources.requests.storage'
```

Também podemos localizar PVCs nos namespaces relacionados ao nosso cluster:

```bash
oc get pvc -A | grep "$HC_NAME"
```

Devemos identificar os volumes relacionados ao control plane e aos workers, conforme os recursos forem reconciliados.

### 19.2. Validar as StorageClasses efetivamente utilizadas

Precisamos confirmar duas informações:

```text
Volumes do etcd     → storage-etcd
Discos dos workers  → storage-virt
```

### 19.3. Acompanhar DataVolumes

```bash
oc get datavolumes -A | grep "$HC_NAME"
```

Caso existam DataVolumes associados ao fluxo de criação:

```bash
oc get datavolumes \
  -n "$HCP_NAMESPACE"
```

```bash
oc describe datavolume <nome-do-datavolume> \
  -n "$HCP_NAMESPACE"
```

O comportamento de criação, importação e clonagem dependerá da configuração de storage e da estratégia de provisionamento utilizada.

### 19.4. Cuidados durante a interpretação

Um PVC em `Pending` não representa necessariamente um erro imediato.

Precisamos verificar:

- Eventos do PVC.
- StorageClass.
- VolumeBindingMode.
- Disponibilidade do provisionador CSI.
- Capacidade do storage.
- Compatibilidade de access modes.
- Existência de um consumidor elegível.

Esses conceitos foram estudados na Fase 3.

---

## 20. Passo 15 — Acompanhar a criação das VMs KubeVirt

Agora chegamos à camada de virtualização.

### 20.1. Identificar as VirtualMachines

```bash
oc get vm -A | grep "$HC_NAME"
```

Consultar o namespace identificado:

```bash
oc get vm \
  -n "$HCP_NAMESPACE" \
  -o wide
```

### 20.2. Consultar as VirtualMachineInstances

```bash
oc get vmi \
  -n "$HCP_NAMESPACE" \
  -o wide
```

Caso os recursos estejam em outro namespace, utilize o namespace efetivamente identificado na consulta global.

Exemplo ilustrativo:

```text
NAME                    PHASE     NODE
hc-lab-01-worker-abc    Running   worker-0
hc-lab-01-worker-def    Running   worker-2
hc-lab-01-worker-ghi    Running   worker-4
```

Os nomes reais serão gerados pelos controllers responsáveis pelo provisionamento.

### 20.3. Identificar os pods virt-launcher

```bash
oc get pods \
  -n "$HCP_NAMESPACE" \
  -l kubevirt.io=virt-launcher \
  -o wide
```

Também podemos consultar globalmente:

```bash
oc get pods -A \
  -l kubevirt.io=virt-launcher \
  -o wide
```

### 20.4. Validar a distribuição física

```bash
oc get vmi \
  -n "$HCP_NAMESPACE" \
  -o custom-columns='VM:.metadata.name,PHASE:.status.phase,NODE:.status.nodeName'
```

Comparar com os labels dos servidores físicos:

```bash
oc get nodes \
  -l workload-profile=virtualization \
  -L topology.kubernetes.io/zone
```

O objetivo é verificar:

- Se existem três VMs.
- Se estão executando.
- Se foram agendadas em servidores elegíveis.
- Se estão distribuídas entre servidores físicos.
- Se existe concentração em um mesmo rack.

### 20.5. Uma VM Running significa que o worker está Ready?

**Não.**

Cada camada possui seu próprio estado.

```mermaid
flowchart TD
    A[VirtualMachine criada]

    B[Disco disponível]

    C[VirtualMachineInstance criada]

    D[virt-launcher Running]

    E[VM Running]

    F[RHCOS inicializado]

    G[Ignition processado]

    H[Kubelet iniciado]

    I[Node registrado]

    J[Node Ready]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

O diagrama representa os marcos de diagnóstico, cujas etapas internas podem se sobrepor.

É possível encontrar uma VM em estado `Running` e, ao mesmo tempo:

- O RHCOS ainda estar inicializando.
- O Ignition apresentar uma falha.
- O kubelet não conseguir acessar a API.
- O node não estar registrado.
- O node estar `NotReady`.

Essa distinção será central na Aula 07.

---

## 21. Passo 16 — Verificar a exposição dos serviços

No Management Cluster, consultar os Services relacionados ao Hosted Control Plane.

```bash
oc get services \
  -n "$HCP_NAMESPACE" \
  -o wide
```

Consultar as Routes:

```bash
oc get routes \
  -n "$HCP_NAMESPACE"
```

Identificar Services do tipo LoadBalancer:

```bash
oc get services -A \
  -o json | jq -r '
    .items[]
    | select(.spec.type == "LoadBalancer")
    | [
        .metadata.namespace,
        .metadata.name,
        (.status.loadBalancer.ingress[0].ip // "PENDING")
      ]
    | @tsv
  '
```

### 21.1. Consultar a estratégia de publicação

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.spec.services'
```

Essa consulta permitirá identificar como cada serviço foi configurado.

Devemos analisar especialmente:

- API server.
- OAuth.
- Ignition.
- Konnectivity.
- Demais endpoints definidos pelo HyperShift.

### 21.2. Verificar o consumo do MetalLB

```bash
oc get ipaddresspool hcp-pool \
  -n metallb-system \
  -o json | jq '.status'
```

Compare o resultado com o estado anterior ao provisionamento.

Esse será nosso primeiro dado real para dimensionar o consumo de IPs por Hosted Cluster.

Não devemos assumir que o consumo será obrigatoriamente de um IP por cluster.

---

## 22. Passo 17 — Obter o kubeconfig do Hosted Cluster

Quando o Hosted Control Plane disponibilizar as credenciais de acesso, poderemos acessar a nova API.

A documentação oficial do OpenShift 4.22 apresenta dois métodos.

- Obtenção direta dos Secrets.
- Geração do kubeconfig pela CLI `hcp`.

Utilizaremos inicialmente a CLI.

### 22.1. Confirmar a disponibilidade da referência ao kubeconfig

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.status.kubeconfig'
```

Consultar os Secrets do namespace administrativo:

```bash
oc get secrets \
  -n "$HC_NAMESPACE"
```

Evite exibir o conteúdo dos Secrets diretamente no terminal.

### 22.2. Gerar o kubeconfig

```bash
mkdir -p "$HC_DIR/auth"
```

```bash
umask 077
```

A sintaxe documentada é:

```bash
hcp create kubeconfig \
  --namespace "$HC_NAMESPACE" \
  --name "$HC_NAME" \
  > "$HC_KUBECONFIG"
```

Para evitar sobrescrever um kubeconfig funcional em caso de falha na geração, podemos utilizar um arquivo temporário.

```bash
generate_hc_kubeconfig() {
  local temporary_file

  temporary_file=$(mktemp "$HC_DIR/auth/kubeconfig.XXXXXX") \
    || return 1

  if hcp create kubeconfig \
    --namespace "$HC_NAMESPACE" \
    --name "$HC_NAME" > "$temporary_file" \
    && test -s "$temporary_file" \
    && oc --kubeconfig="$temporary_file" config current-context \
      >/dev/null
  then
    chmod 600 "$temporary_file"

    mv "$temporary_file" "$HC_KUBECONFIG"

    echo "Kubeconfig gerado com sucesso."
  else
    rm -f "$temporary_file"

    echo "Não foi possível gerar o kubeconfig."

    return 1
  fi
}
```

Executar:

```bash
generate_hc_kubeconfig
```

### 22.3. Confirmar o acesso

```bash
oc --kubeconfig="$HC_KUBECONFIG" whoami
```

```bash
oc --kubeconfig="$HC_KUBECONFIG" whoami --show-server
```

O endereço retornado será o endpoint efetivamente configurado para a API do Hosted Cluster.

Ele deverá corresponder à estratégia de publicação utilizada pelo HyperShift.

### 22.4. Comparar os dois endpoints

```bash
echo "Management Cluster"

oc --kubeconfig="$MGMT_KUBECONFIG" \
  whoami --show-server
```

```bash
echo "Hosted Cluster"

oc --kubeconfig="$HC_KUBECONFIG" \
  whoami --show-server
```

Agora teremos acesso a duas APIs independentes.

```mermaid
flowchart TB
    ADMIN[Provisioner RHEL 9.8]

    MCFG[Kubeconfig Management]
    HCFG[Kubeconfig hc-lab-01]

    MAPI[API mgmt-01]

    HAPI[API hc-lab-01]

    MRES[HostedCluster<br/>NodePool<br/>VMs<br/>PVCs]

    HRES[Nodes<br/>ClusterOperators<br/>Deployments<br/>Routes]

    ADMIN --> MCFG
    ADMIN --> HCFG

    MCFG --> MAPI
    HCFG --> HAPI

    MAPI --> MRES
    HAPI --> HRES
```

---

## 23. Passo 18 — Validar os workers no Hosted Cluster

Agora executaremos os comandos utilizando o kubeconfig do `hc-lab-01`.

### 23.1. Consultar os nodes

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get nodes -o wide
```

Resultado ilustrativo após a conclusão:

```text
NAME                    STATUS   ROLES    VERSION
hc-lab-01-worker-abc    Ready    worker   <versão>
hc-lab-01-worker-def    Ready    worker   <versão>
hc-lab-01-worker-ghi    Ready    worker   <versão>
```

### 23.2. Onde estão os masters?

Essa é uma das principais diferenças em relação ao OpenShift tradicional instalado no VMware.

No cluster hospedado, não esperamos encontrar três nodes de control plane dedicados juntamente com os workers.

Os componentes do control plane estão executando como pods no Management Cluster.

| Consulta | Resultado esperado |
|---|---|
| `oc get nodes` no Management | Servidores físicos |
| `oc get vm` no Management | VMs dos workers |
| `oc get pods` no namespace do HCP | Componentes do control plane |
| `oc get nodes` no Hosted Cluster | Workers virtuais registrados |

Essa arquitetura reduz a necessidade de VMs dedicadas exclusivamente aos masters de cada cluster.

### 23.3. Aguardar a condição Ready

Após confirmar que os três workers já estão registrados:

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  wait nodes \
  --all \
  --for=condition=Ready \
  --timeout=20m
```

O timeout de 20 minutos é uma escolha operacional para nosso laboratório.

O comando `wait --all` considera os recursos existentes no momento da consulta. Por isso, devemos confirmar previamente que todos os workers esperados foram registrados.

### 23.4. Confirmar quantidade e estado

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get nodes -o json | jq '{
    total: (.items | length),
    ready: (
      [
        .items[]
        | select(
            any(
              .status.conditions[];
              .type == "Ready" and .status == "True"
            )
          )
      ] | length
    )
  }'
```

Resultado esperado:

```json
{
  "total": 3,
  "ready": 3
}
```

---

## 24. Passo 19 — Validar a saúde inicial do Hosted Cluster

### 24.1. Consultar a versão

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get clusterversion
```

Consultar a versão desejada:

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get clusterversion version \
  -o jsonpath='{.status.desired.version}{"\n"}'
```

Confirmar que corresponde à Release Image selecionada.

### 24.2. Consultar os ClusterOperators

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get clusteroperators
```

Durante a inicialização, alguns Operators poderão estar em reconciliação.

Após a estabilização, devemos investigar qualquer condição persistente de indisponibilidade ou degradação.

### 24.3. Consultar os pods do Hosted Cluster

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get pods -A
```

Observe que determinadas funções do OpenShift estarão sendo executadas no Management Cluster.

Essa característica altera o local em que coletaremos logs e evidências durante o troubleshooting.

### 24.4. Verificar o Ingress

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get ingresscontroller \
  -n openshift-ingress-operator
```

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get pods \
  -n openshift-ingress \
  -o wide
```

Consultar o domínio:

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get ingresses.config.openshift.io cluster \
  -o jsonpath='{.spec.domain}{"\n"}'
```

No modelo padrão planejado, esperamos:

```text
apps.hc-lab-01.apps.mgmt-01.example.com
```

### 24.5. Consultar a Route da console

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get route console \
  -n openshift-console \
  -o jsonpath='{.spec.host}{"\n"}'
```

Quando a capacidade correspondente estiver habilitada e a console disponível, poderemos utilizar o endereço retornado para acessar o novo cluster.

---

## 25. Quanto tempo demora o provisionamento?

A documentação do OpenShift 4.22 informa que um Hosted Cluster com workers baseados em máquinas virtuais KubeVirt normalmente leva **entre 10 e 15 minutos** para ser completamente provisionado.

Esse intervalo é uma referência típica da documentação.

Não deve ser interpretado como um limite rígido de instalação.

O tempo pode variar conforme:

- Desempenho do storage.
- Velocidade de download das imagens.
- Disponibilidade de recursos físicos.
- Tempo de criação dos volumes.
- Inicialização das VMs.
- Disponibilidade dos endpoints.
- Reconciliação dos Operators.
- Estado dos caches de imagens.

Minha recomendação é acompanhar a evolução dos recursos em vez de utilizar somente o tempo decorrido como indicador.

### 25.1. Marcos de acompanhamento

| Marco | Evidência |
|---|---|
| Solicitação aceita | HostedCluster criado |
| NodePool definido | NodePool criado |
| Reconciliação iniciada | HostedControlPlane disponível para consulta |
| Control plane em implantação | Pods sendo criados |
| Persistência provisionada | PVCs correspondentes disponíveis |
| Infraestrutura virtual criada | VirtualMachines existentes |
| VMs iniciadas | VMIs em execução |
| API acessível | Kubeconfig funcional |
| Workers registrados | Nodes presentes |
| Workers disponíveis | Nodes Ready |
| Instalação concluída | HostedCluster com progresso Completed |

Esses marcos são mais úteis para troubleshooting do que uma estimativa isolada de duração.

---

## 26. Critérios para considerar o provisionamento concluído

A documentação apresenta como exemplo de Hosted Cluster completamente provisionado:

```text
PROGRESS      Completed
AVAILABLE     True
PROGRESSING   False
```

Para nosso laboratório, utilizaremos critérios adicionais de aceitação operacional.

### 26.1. No Management Cluster

```bash
oc --kubeconfig="$MGMT_KUBECONFIG" \
  get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE"
```

```bash
oc --kubeconfig="$MGMT_KUBECONFIG" \
  get nodepool \
  -n "$HC_NAMESPACE"
```

```bash
oc --kubeconfig="$MGMT_KUBECONFIG" \
  get hostedcontrolplanes -A
```

### 26.2. No Hosted Cluster

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get nodes
```

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get clusteroperators
```

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get clusterversion
```

### 26.3. Matriz de aceitação

| Componente | Estado esperado |
|---|---|
| HostedCluster | `Completed` |
| HostedCluster Available | `True` |
| HostedCluster Progressing | `False` |
| HostedControlPlane | Disponível |
| NodePool | 3 réplicas desejadas atendidas |
| Workers virtuais | 3 VMs operacionais |
| VMI | Running |
| PVCs necessários | Bound |
| API do Hosted Cluster | Acessível |
| Nodes | 3 Ready |
| Versão | 4.22.z selecionada |
| ClusterOperators | Estabilizados e saudáveis |
| Ingress | Disponível |
| DNS | Resolvendo corretamente |
| Política de disponibilidade | Confirmada |
| Placement | Conferido nos servidores elegíveis |

A homologação funcional completa, incluindo aplicações, storage e publicação de serviços, será realizada na Aula 10.

---

## 27. Troubleshooting inicial do provisionamento

Nesta etapa, precisamos identificar rapidamente em qual camada uma falha está ocorrendo.

### 27.1. HostedCluster não foi criado

Verificar:

```bash
oc whoami
```

```bash
oc get namespace "$HC_NAMESPACE"
```

```bash
oc auth can-i create hostedclusters.hypershift.openshift.io \
  -n "$HC_NAMESPACE"
```

```bash
hcp version
```

```bash
hcp create cluster kubevirt --help
```

Possíveis causas:

- Erro de autenticação.
- Permissões insuficientes.
- Parâmetros inválidos.
- Nome duplicado.
- Namespace incorreto.
- CLI incompatível.
- Release Image incorreta.

### 27.2. HostedCluster existe, mas HostedControlPlane não aparece

Consultar:

```bash
oc describe hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE"
```

```bash
oc get events \
  -n "$HC_NAMESPACE" \
  --sort-by=.lastTimestamp
```

```bash
oc get pods -n hypershift
```

```bash
oc get deployments -n hypershift
```

Identificar o Deployment do HyperShift Operator e consultar seus logs.

```bash
oc logs \
  -n hypershift \
  deployment/<deployment-do-hypershift-operator> \
  --since=30m
```

Concentre a investigação inicialmente na reconciliação do HostedCluster.

### 27.3. Control plane não inicializa

Verificar:

```bash
oc get pods -n "$HCP_NAMESPACE"
```

```bash
oc get pvc -n "$HCP_NAMESPACE"
```

```bash
oc get services -n "$HCP_NAMESPACE"
```

```bash
oc get events \
  -n "$HCP_NAMESPACE" \
  --sort-by=.lastTimestamp
```

Possíveis causas:

- PVCs pendentes.
- Problemas de acesso às imagens.
- Falta de CPU ou memória.
- Restrições de scheduling.
- Indisponibilidade de endpoints.
- Falhas nos componentes do control plane.

### 27.4. NodePool existe, mas nenhuma VM é criada

Consultar:

```bash
oc describe nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE"
```

```bash
oc get vm -A
```

```bash
oc get datavolumes -A
```

```bash
oc get pvc -A | grep "$HC_NAME"
```

```bash
oc get nodes \
  -l "$HC_VM_NODE_SELECTOR"
```

Investigar:

- Réplicas desejadas.
- Condições do NodePool.
- Disponibilidade da infraestrutura KubeVirt.
- StorageClass.
- Disco raiz.
- Dependências de provisionamento.
- Disponibilidade de nodes elegíveis.

### 27.5. VM criada, mas não inicia

Verificar:

```bash
oc get vm,vmi \
  -n "$HCP_NAMESPACE"
```

```bash
oc describe vm <nome-da-vm> \
  -n "$HCP_NAMESPACE"
```

```bash
oc describe vmi <nome-da-vmi> \
  -n "$HCP_NAMESPACE"
```

```bash
oc get events \
  -n "$HCP_NAMESPACE" \
  --sort-by=.lastTimestamp
```

Investigar:

- Capacidade computacional.
- Afinidade e seletores.
- Taints e tolerations.
- Disponibilidade dos discos.
- Falhas de scheduling.
- Disponibilidade do KubeVirt.

### 27.6. VM Running, mas worker não aparece

Nesse cenário, precisamos avançar da camada de virtualização para a inicialização do RHCOS.

Verificar no Hosted Cluster:

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get nodes
```

No Management Cluster:

```bash
oc get vmi \
  -n "$HCP_NAMESPACE" \
  -o wide
```

Consultar a console serial da VM, quando disponível:

```bash
virtctl console <nome-da-vm> \
  -n "$HCP_NAMESPACE"
```

Investigar:

- Inicialização do sistema operacional.
- Obtenção da configuração Ignition.
- Resolução DNS.
- Conectividade com a API.
- Inicialização do kubelet.
- Registro do worker.

### 27.7. Worker registrado, mas NotReady

Consultar:

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  describe node <nome-do-worker>
```

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get pods -A -o wide
```

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get clusteroperators
```

A investigação passa a envolver principalmente a camada interna do Hosted Cluster e a comunicação com seu control plane.

### 27.8. Resumo do diagnóstico por camada

| Sintoma | Primeira camada a investigar |
|---|---|
| Comando `hcp` falha | CLI, autenticação e parâmetros |
| HostedCluster ausente | API e RBAC |
| HostedControlPlane ausente | HyperShift Operator |
| Pods do control plane pendentes | Scheduling e storage |
| API inacessível | Publicação de serviços e rede |
| NodePool sem progresso | Reconciliação do NodePool |
| VM ausente | Provisionamento da infraestrutura |
| VM não inicia | KubeVirt, CDI e storage |
| VM Running sem registro | RHCOS, Ignition e conectividade |
| Worker NotReady | Kubelet, rede e componentes do Hosted Cluster |
| Aplicações inacessíveis | DNS, Ingress e serviços |

---

## 28. Cuidados operacionais importantes

### 28.1. Não administrar diretamente as VMs como se fossem independentes

Os workers foram solicitados por meio de um NodePool.

Consequentemente, alterações permanentes de capacidade devem ser realizadas na camada responsável pelo estado desejado.

Evite utilizar alterações manuais nos recursos gerados como método normal de administração.

### 28.2. Não executar novamente a criação sem verificar o estado atual

Se houver falha durante o provisionamento, investigue primeiro:

```bash
oc get hostedclusters -A
```

```bash
oc get nodepools -A
```

```bash
oc get hostedcontrolplanes -A
```

```bash
oc get vm -A
```

```bash
oc get pvc -A
```

Uma instalação parcialmente reconciliada pode conter recursos que precisam ser analisados antes de qualquer nova tentativa.

### 28.3. Não remover namespaces para corrigir falhas de instalação

O namespace administrativo e o namespace do Hosted Control Plane podem conter:

- Recursos de gerenciamento.
- Secrets.
- PVCs do etcd.
- Credenciais administrativas.
- Recursos relacionados às máquinas virtuais.

A remoção indiscriminada desses namespaces pode resultar em perda de dados ou inconsistências.

Procedimentos de remoção deverão respeitar o ciclo de vida suportado pelo HyperShift.

### 28.4. Registrar a configuração utilizada

Recomendo manter um inventário sanitizado contendo:

- Nome do Hosted Cluster.
- Namespace administrativo.
- Namespace do Hosted Control Plane.
- Nome do NodePool.
- Versão do OpenShift.
- Release Image e digest.
- Recursos das VMs.
- StorageClasses.
- Estratégias de publicação.
- Endereços IP.
- Domínios DNS.
- Versão do MCE.
- Data do provisionamento.

Esse inventário facilitará operações de upgrade, troubleshooting e recuperação.

---

## 29. Checklist final da Aula 05

### Preparação

- [ ] Management Cluster saudável.
- [ ] OpenShift Virtualization operacional.
- [ ] MCE 2.17 operacional.
- [ ] HyperShift Operator disponível.
- [ ] Release Image 4.22 validada.
- [ ] Pull Secret válido.
- [ ] Capacidade computacional conferida.
- [ ] StorageClasses existentes.
- [ ] MetalLB disponível.
- [ ] Wildcard Routes habilitadas.
- [ ] Namespace administrativo validado.
- [ ] Parâmetros confirmados na CLI instalada.

### Provisionamento

- [ ] Comando `hcp create cluster kubevirt` executado.
- [ ] HostedCluster criado.
- [ ] NodePool criado.
- [ ] HostedControlPlane identificado.
- [ ] Namespace do control plane identificado.
- [ ] Pods do control plane inicializados.
- [ ] Storage do etcd provisionado.
- [ ] Discos dos workers provisionados.
- [ ] Três VMs criadas.
- [ ] Três VMIs em execução.
- [ ] Estratégias de publicação identificadas.
- [ ] Política de disponibilidade confirmada.

### Validação inicial

- [ ] Kubeconfig do Hosted Cluster obtido.
- [ ] API acessível.
- [ ] Três workers registrados.
- [ ] Três workers Ready.
- [ ] ClusterVersion correspondente à release escolhida.
- [ ] ClusterOperators estabilizados.
- [ ] Ingress disponível.
- [ ] HostedCluster com progresso `Completed`.
- [ ] Distribuição física das VMs conferida.

---

## 30. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

1. Qual é a responsabilidade da CLI `hcp` durante o provisionamento?

2. Qual é a diferença entre o HostedCluster, o HostedControlPlane e o NodePool?

3. O que acontece quando criamos um Hosted Cluster sem especificar a quantidade de réplicas do NodePool?

4. Como selecionar StorageClasses diferentes para etcd e discos dos workers?

5. Como restringir a execução das VMs a determinados servidores físicos?

6. Por que o `--vm-node-selector` não garante distribuição entre racks?

7. Qual é a diferença entre o namespace administrativo e o namespace do Hosted Control Plane?

8. Como identificar em qual servidor físico um worker virtual está executando?

9. Por que uma VirtualMachineInstance Running pode corresponder a um worker que ainda não está Ready?

10. Como obter o kubeconfig do Hosted Cluster?

11. Como identificar se uma falha pertence ao HyperShift, ao OpenShift Virtualization ou ao Hosted Cluster?

12. Quais evidências indicam que o provisionamento foi concluído com sucesso?

---

## 31. Estado esperado da nossa infraestrutura

Considerando a execução bem-sucedida dos procedimentos desta aula, teremos a seguinte arquitetura.

```mermaid
flowchart TB
    ADMIN[Administrador]

    subgraph MGMT[Management Cluster mgmt-01]
        MAPI[API Management]

        subgraph MANAGEMENT[Gerenciamento]
            MCE[MCE 2.17]
            HO[HyperShift Operator]
            HC[HostedCluster hc-lab-01]
            NP[NodePool 3 réplicas]
        end

        subgraph HCP[Hosted Control Plane hc-lab-01]
            API[API Hosted Cluster]
            ETCD[etcd]
            CPO[Control Plane Operator]
        end

        subgraph VIRT[OpenShift Virtualization 4.22]
            VM1[Worker VM 01<br/>Ready]
            VM2[Worker VM 02<br/>Ready]
            VM3[Worker VM 03<br/>Ready]
        end

        subgraph NET[Networking]
            MLB[MetalLB]
            ING[Ingress Management]
        end

        MCE --> HO
        HC --> HO
        HO --> CPO

        NP --> VIRT

        CPO --> API
        CPO --> ETCD

        VM1 --> API
        VM2 --> API
        VM3 --> API

        MLB -. Conforme publicação .-> API

        ING --> VIRT
    end

    ADMIN --> MAPI
    ADMIN --> API
```

| Componente | Estado esperado após o provisionamento |
|---|---|
| Management Cluster | Operacional |
| OpenShift Virtualization | Operacional |
| MCE 2.17 | Operacional |
| HyperShift Operator | Operacional |
| HostedCluster `hc-lab-01` | Criado |
| HostedControlPlane | Disponível |
| NodePool | 3 workers |
| Máquinas virtuais | 3 Running |
| Workers OpenShift | 3 Ready |
| API do Hosted Cluster | Acessível |
| Kubeconfig | Disponível |
| Análise declarativa | Próxima aula |

Os comandos apresentados constituem um procedimento de laboratório fundamentado na documentação do OpenShift 4.22. Não foram executados em uma infraestrutura real durante a elaboração desta aula. As opções cuja disponibilidade depende da CLI instalada foram identificadas explicitamente.

---

## 32. Próxima aula

Nesta aula, utilizamos uma abordagem imperativa para solicitar a criação do Hosted Cluster.

Agora precisamos entender exatamente quais recursos representam essa configuração dentro do Management Cluster.

Essa será uma etapa fundamental para sua autonomia operacional, especialmente considerando sua experiência com GitOps e ArgoCD.

Na próxima aula, estudaremos:

- Estrutura completa do recurso HostedCluster.
- Estrutura completa do recurso NodePool.
- Relacionamento entre `spec` e `status`.
- Referências a Secrets.
- Configuração declarativa da Release Image.
- Políticas de disponibilidade.
- Configuração de storage.
- Configuração declarativa das VMs KubeVirt.
- Estratégias de publicação dos serviços.
- Identificação dos recursos administrados pelos Operators.
- Preparação dos manifests para GitOps.
- Cuidados com campos gerados automaticamente e credenciais.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Container Platform 4.22 — Provisionamento de Hosted Clusters

1. [Creating a hosted cluster with the KubeVirt platform by using the CLI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_create_hc_cli)  
   Procedimento principal de criação com a CLI `hcp`, parâmetros de configuração, NodePool inicial, organização dos namespaces, tempo típico de provisionamento e validação do HostedCluster.

2. [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)  
   Pré-requisitos de virtualização, storage, rede, permissões administrativas, Pull Secret e identificação dos Hosted Clusters.

3. [Deploying hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)  
   Visão geral da implantação de Hosted Control Planes com workers baseados em máquinas virtuais KubeVirt.

4. [Support matrix for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_support_matrix_3)  
   Compatibilidade entre Management Cluster, MCE 2.17, HyperShift Operator e versões dos Hosted Clusters.

5. [Versioning for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)  
   Versionamento dos componentes, ConfigMap `supported-versions`, HostedCluster e NodePool.

### Red Hat OpenShift Container Platform 4.22 — Storage e scheduling

6. [Configuring KubeVirt VM root volume](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_virt_root_volume)  
   Configuração dos discos das máquinas virtuais utilizando `--root-volume-storage-class` e `--root-volume-size`.

7. [Storage for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2)  
   Comportamento padrão de storage, volumes do etcd, discos das VMs e mapeamento do KubeVirt CSI.

8. [Scheduling KubeVirt VMs on a set of nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_sched_vms)  
   Seleção de servidores físicos elegíveis para execução dos workers virtuais pelo parâmetro `--vm-node-selector`.

### Red Hat OpenShift Container Platform 4.22 — Networking e disponibilidade

9. [Configuring MetalLB](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_metallb)  
   Preparação da infraestrutura de Load Balancing para Hosted Clusters KubeVirt.

10. [Configuring the default ingress and DNS for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_ingress_dns)  
    Comportamento padrão de DNS, Ingress, Wildcard Routes e restrição de HTTPS.

11. [Using an additional network as default](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-hcp_virt_addl_network_deploying_hosted_control_planes_on_openshift_virtualization)  
    Configuração de redes adicionais e desabilitação opcional da Pod Network padrão.

12. [High availability and disaster recovery for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-high_availability_for_hosted_control_planes_about)  
    Alta disponibilidade, recuperação e resiliência dos Hosted Control Planes.

13. [Creating a hosted cluster by using the CLI — Bare Metal](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_bm_hc_2)  
    Referência complementar sobre políticas de disponibilidade, namespace e chave SSH na plataforma com agentes. Os parâmetros específicos dessa plataforma dependem de confirmação para utilização com KubeVirt.

### Red Hat OpenShift Container Platform 4.22 — Administração e acesso

14. [Manage hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_manage_virt_con_2)  
    Administração posterior ao provisionamento, acesso, storage e gerenciamento dos recursos de virtualização.

15. [Accessing the hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_access_2)  
    Obtenção das credenciais administrativas, localização dos Secrets e geração do kubeconfig utilizando `hcp create kubeconfig`.

16. [Installing the hosted control planes command-line interface from the terminal](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_cli_terminal)  
    Instalação e validação da CLI `hcp` disponibilizada pelo Management Cluster.

---

<a name="aula-06"></a>

# Aula 06 — Manifests HostedCluster, NodePool e provisionamento declarativo com GitOps

[↑ Voltar ao índice](#indice)

**Fase 4 — HyperShift e provisionamento de Hosted Clusters**  
**Versões de referência — OpenShift Container Platform 4.22, OpenShift Virtualization 4.22 e MCE 2.17**

---

## 1. Objetivo da aula

Na aula anterior, estudamos o provisionamento do primeiro Hosted Cluster KubeVirt utilizando a CLI `hcp`.

Agora vamos compreender como aquele comando é representado por recursos Kubernetes dentro do Management Cluster.

Essa é uma das aulas mais importantes para sua autonomia na administração de uma infraestrutura com múltiplos Hosted Clusters.

Após dominar esses recursos, você poderá planejar uma arquitetura na qual o provisionamento e a manutenção dos clusters sejam realizados declarativamente, utilizando ferramentas que já fazem parte da sua experiência profissional, como Git, Argo CD e OpenShift GitOps.

Ao final desta aula, você deverá ser capaz de:

- Compreender a estrutura dos manifests `HostedCluster` e `NodePool`.
- Relacionar os parâmetros da CLI `hcp` aos respectivos campos YAML.
- Identificar os recursos que representam o estado desejado do cluster.
- Compreender as referências a Secrets.
- Configurar disponibilidade, storage, networking e publicação dos serviços.
- Configurar declarativamente os workers KubeVirt.
- Gerar manifests utilizando `hcp --render`.
- Extrair os manifests de um Hosted Cluster existente.
- Preparar os recursos para versionamento em Git.
- Provisionar Hosted Clusters utilizando Argo CD.
- Evitar conflitos de reconciliação entre GitOps e HyperShift.

> **Escopo da aula**
>
> A documentação do OpenShift 4.22 apresenta exemplos dos manifests KubeVirt e recomenda GitOps para operações de Day 2. A estrutura de repositório, a estratégia de adoção e os procedimentos de sincronização apresentados aqui são propostas operacionais para nosso laboratório.
>
> Não temos uma exportação real do `hc-lab-01`. Portanto, os YAMLs explicativos serão diferenciados dos procedimentos que permitem obter os manifests efetivamente aplicáveis ao ambiente.

---

## 2. Da CLI hcp para o gerenciamento declarativo

Na aula anterior, utilizamos um comando semelhante ao seguinte:

```bash
hcp create cluster kubevirt \
  --name hc-lab-01 \
  --namespace tenant-hc-lab-01 \
  --node-pool-replicas 3 \
  --pull-secret "$PULL_SECRET" \
  --cores 8 \
  --memory 32Gi \
  --arch amd64 \
  --release-image "$RELEASE_IMAGE" \
  --etcd-storage-class storage-etcd \
  --root-volume-storage-class storage-virt \
  --root-volume-size 120 \
  --vm-node-selector workload-profile=virtualization
```

Esse comando reúne as informações necessárias para solicitar o provisionamento de um Hosted Cluster.

A representação dessas informações permanece disponível na API do Management Cluster.

### 2.1. Arquitetura utilizando a CLI

```mermaid
flowchart TB
    ADMIN[Administrador]

    CLI[CLI hcp]

    API[API Management Cluster]

    HC[HostedCluster]
    NP[NodePool]
    SEC[Secrets]

    HO[HyperShift Operator]

    CP[Hosted Control Plane]
    VM[Workers KubeVirt]

    ADMIN --> CLI
    CLI --> API

    API --> HC
    API --> NP
    API --> SEC

    HC --> HO
    NP --> HO

    HO --> CP
    HO --> VM
```

### 2.2. Arquitetura utilizando GitOps

```mermaid
flowchart TB
    ADMIN[Administrador]

    GIT[Repositório Git]

    ARGO[Argo CD]

    API[API Management Cluster]

    HC[HostedCluster]
    NP[NodePool]

    HO[HyperShift Operator]

    CP[Hosted Control Plane]

    VM[Workers KubeVirt]

    ADMIN --> GIT
    GIT --> ARGO
    ARGO --> API

    API --> HC
    API --> NP

    HC --> HO
    NP --> HO

    HO --> CP
    HO --> VM
```

Observe que o HyperShift continua responsável pelo ciclo de vida dos clusters.

O que muda é o mecanismo utilizado para entregar e manter os recursos declarativos.

### 2.3. Quem reconcilia o quê?

| Componente | Responsabilidade |
|---|---|
| Git | Armazenar a configuração desejada |
| Argo CD | Sincronizar os manifests com a API |
| HostedCluster | Representar a configuração principal do cluster |
| NodePool | Representar a configuração dos workers |
| HyperShift Operator | Reconciliar os recursos de gerenciamento |
| Control Plane Operator | Reconciliar os componentes do control plane |
| Controllers de infraestrutura | Provisionar e manter as máquinas |
| KubeVirt | Gerenciar o ciclo de vida das VMs |
| CDI | Participar do provisionamento dos discos |
| CSI | Provisionar os volumes persistentes |

O Argo CD atua sobre os recursos que declaramos no repositório.

Os Operators trabalham sobre esses recursos para construir e manter a infraestrutura correspondente.

Essa separação determina quais objetos devemos administrar diretamente pelo GitOps.

---

## 3. Quais recursos devemos versionar no Git?

Uma das principais decisões arquiteturais consiste em definir a responsabilidade sobre cada recurso.

Em uma instalação HyperShift existem diversos objetos gerados automaticamente.

Não devemos transformar indiscriminadamente todos eles em manifests administrados pelo Argo CD.

### 3.1. Classificação dos recursos

| Recurso | Administrar diretamente pelo GitOps? | Responsável principal |
|---|---|---|
| Namespace administrativo | Sim, conforme governança | Administrador da plataforma |
| HostedCluster | Sim | Administrador da plataforma |
| NodePool | Sim | Administrador da plataforma |
| Referências a Secrets | Sim | Administrador da plataforma |
| Credenciais reais | Somente com proteção apropriada | Gestão de Secrets |
| HostedControlPlane | Não, normalmente | HyperShift Operator |
| Deployments do control plane | Não | Control Plane Operator |
| StatefulSets do etcd | Não | Operators do HCP |
| VirtualMachines dos workers | Não | Controllers de infraestrutura |
| VirtualMachineInstances | Não | KubeVirt |
| Pods virt-launcher | Não | KubeVirt |
| PVCs gerados pelos controllers | Não | Controllers correspondentes |
| Kubeconfig administrativo gerado | Não | HyperShift |
| Services gerados pelo HCP | Não | Operators do HCP |

Essa tabela representa a divisão de responsabilidades recomendada para nosso projeto.

### 3.2. Por que não versionar diretamente as VMs?

Imagine que o NodePool declare três workers com 32 GiB de memória.

```yaml
spec:
  replicas: 3
  platform:
    kubevirt:
      compute:
        memory: 32Gi
```

Agora imagine que outro repositório GitOps administre diretamente uma dessas VMs, configurando 64 GiB.

Teríamos duas fontes de configuração potencialmente conflitantes.

```mermaid
flowchart TB
    G1[GitOps do NodePool<br/>32 GiB]

    NP[NodePool]

    CTRL[Controllers de infraestrutura]

    VM[VirtualMachine]

    G2[GitOps direto da VM<br/>64 GiB]

    G1 --> NP
    NP --> CTRL
    CTRL --> VM

    G2 --> VM

    style VM fill:#fff3cd,stroke:#d39e00,color:#000
    style G2 fill:#f8d7da,stroke:#dc3545,color:#000
```

Isso pode produzir alterações revertidas, divergências recorrentes e comportamento imprevisível durante atualizações ou substituições de workers.

> **Regra operacional**
>
> Administre o estado desejado no recurso que representa a intenção original.
>
> Para os workers do Hosted Cluster, esse recurso é o `NodePool`.

---

## 4. Conhecendo a API do HyperShift

Todos os comandos desta etapa serão executados no Management Cluster.

Carregar as variáveis da aula anterior:

```bash
source "$HOME/hcp-lab/clusters/hc-lab-01/environment.sh"
```

Confirmar:

```bash
oc whoami --show-server
```

Resultado esperado:

```text
https://api.mgmt-01.example.com:6443
```

### 4.1. Consultar os recursos disponíveis

```bash
oc api-resources \
  --api-group=hypershift.openshift.io
```

Os principais recursos que nos interessam são:

```text
hostedclusters
hostedcontrolplanes
nodepools
```

A documentação do OpenShift 4.22 apresenta os manifests utilizando:

```yaml
apiVersion: hypershift.openshift.io/v1beta1
```

### 4.2. Confirmar as versões instaladas

```bash
oc get crd hostedclusters.hypershift.openshift.io \
  -o json | jq '.spec.versions[] |
  {
    name,
    served,
    storage
  }'
```

```bash
oc get crd nodepools.hypershift.openshift.io \
  -o json | jq '.spec.versions[] |
  {
    name,
    served,
    storage
  }'
```

Essa verificação é especialmente importante após atualizações do MCE e do HyperShift.

### 4.3. Consultar o schema instalado

Uma das ferramentas mais úteis para administrar HyperShift declarativamente é o `oc explain`.

```bash
oc explain hostedcluster
```

```bash
oc explain hostedcluster.spec
```

```bash
oc explain nodepool.spec
```

Para consultar a estrutura completa:

```bash
oc explain hostedcluster.spec --recursive
```

```bash
oc explain nodepool.spec --recursive
```

Para estudar uma configuração específica:

```bash
oc explain nodepool.spec.platform.kubevirt
```

```bash
oc explain hostedcluster.spec.etcd
```

```bash
oc explain hostedcluster.spec.services
```

Esses comandos permitem validar a estrutura exposta pela versão do Operator efetivamente instalada.

São particularmente importantes quando a documentação apresenta exemplos reduzidos ou quando precisamos confirmar campos opcionais.

---

## 5. Gerando manifests com hcp --render

O HyperShift permite gerar a representação YAML dos recursos antes de utilizá-los para provisionamento declarativo.

Essa funcionalidade é especialmente interessante para ambientes GitOps.

### 5.1. Diferença entre criação e renderização

| Operação | Finalidade |
|---|---|
| `hcp create cluster kubevirt` | Solicitar a criação dos recursos |
| `hcp create cluster kubevirt --render` | Gerar os manifests |
| `hcp create cluster kubevirt --render --render-sensitive` | Gerar os manifests incluindo Secrets |
| `oc apply` | Aplicar recursos declarativos |
| Argo CD | Sincronizar recursos mantidos no Git |

A documentação oficial do OpenShift 4.22 apresenta explicitamente uma observação importante.

> **O parâmetro `--render` não renderiza os Secrets. Para incluir esses recursos, é necessário utilizar também `--render-sensitive`.**

Essa distinção é fundamental para nossa estratégia de GitOps.

### 5.2. Confirmar as opções disponíveis

```bash
hcp create cluster kubevirt --help \
  | grep -A 2 -- '--render'
```

### 5.3. Preparar o diretório de trabalho

```bash
mkdir -p "$HC_DIR/manifests"
```

```bash
chmod 700 "$HC_DIR/manifests"
```

```bash
umask 077
```

Recuperar as variáveis adicionais utilizadas na Aula 05:

```bash
export HC_ROOT_VOLUME_SIZE="${HC_ROOT_DISK%Gi}"
```

```bash
export HC_VM_NODE_SELECTOR="workload-profile=virtualization"
```

### 5.4. Renderizar os manifests

Utilizando os parâmetros previamente confirmados na CLI:

```bash
hcp create cluster kubevirt \
  --name "$HC_NAME" \
  --namespace "$HC_NAMESPACE" \
  --node-pool-replicas "$HC_REPLICAS" \
  --pull-secret "$PULL_SECRET" \
  --cores "$HC_CORES" \
  --memory "$HC_MEMORY" \
  --arch "$HC_ARCH" \
  --release-image "$RELEASE_IMAGE" \
  --etcd-storage-class "$HC_ETCD_STORAGE_CLASS" \
  --root-volume-storage-class "$HC_VM_STORAGE_CLASS" \
  --root-volume-size "$HC_ROOT_VOLUME_SIZE" \
  --vm-node-selector "$HC_VM_NODE_SELECTOR" \
  --render \
  > "$HC_DIR/manifests/rendered.yaml"
```

Se a instalação da Aula 05 utilizou outros parâmetros, como a política de disponibilidade, mantenha os mesmos argumentos na renderização.

O resultado será um arquivo YAML contendo os recursos renderizados pela CLI.

### 5.5. Identificar os recursos gerados

```bash
grep '^kind:' "$HC_DIR/manifests/rendered.yaml"
```

Uma composição possível é:

```text
kind: Namespace
kind: HostedCluster
kind: NodePool
```

A composição efetiva deverá ser verificada no arquivo gerado.

Antes de mover o conteúdo para o repositório, faça uma revisão de possíveis informações sensíveis.

```bash
grep -nE \
  'kind: Secret|dockerconfigjson|privateKey|password|token' \
  "$HC_DIR/manifests/rendered.yaml"
```

Essa busca é uma verificação preliminar e não substitui uma revisão do conteúdo.

### 5.6. Renderização incluindo Secrets

A documentação apresenta a utilização conjunta dos parâmetros:

```bash
--render \
--render-sensitive
```

Esse procedimento é útil quando precisamos conhecer todos os recursos necessários ao provisionamento ou preparar operações de recuperação.

Entretanto, o resultado pode incluir:

- Pull Secret.
- Material de autenticação.
- Chaves de criptografia do etcd.
- Outros Secrets relacionados ao cluster.

**Não execute essa renderização diretamente em um diretório versionado pelo Git.**

Se precisar utilizá-la, mantenha o resultado em uma área privada, com permissões restritas e fora do repositório.

### 5.7. Renderizar novamente um cluster existente

Se o `hc-lab-01` já foi criado na Aula 05, existe um cuidado adicional.

Uma nova renderização pode produzir configurações ou identificadores diferentes dos existentes, incluindo valores gerados durante a criação.

Para adotar um cluster existente no GitOps, utilizaremos como referência principal os recursos que estão efetivamente armazenados na API.

A renderização é especialmente útil como ponto de partida para um novo cluster.

---

## 6. Estrutura geral do HostedCluster

O recurso `HostedCluster` representa a configuração principal de um cluster hospedado.

Sua estrutura conceitual é:

```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: HostedCluster

metadata:
  name: hc-lab-01
  namespace: tenant-hc-lab-01

spec:
  release: {}
  platform: {}
  pullSecret: {}
  sshKey: {}
  networking: {}
  dns: {}
  etcd: {}
  services: []

status: {}
```

Esse primeiro exemplo representa apenas a organização dos campos.

Vamos analisar uma configuração mais próxima do nosso cenário.

### 6.1. Exemplo de HostedCluster KubeVirt

O YAML seguinte adapta a estrutura KubeVirt apresentada na documentação de recuperação do OpenShift 4.22.

Os nomes, referências, CIDRs e tamanho do etcd são exemplos didáticos. O campo `infraID`, as referências aos Secrets e outros parâmetros devem ser preservados a partir da renderização ou do recurso real.

**Este manifesto não deve ser aplicado diretamente.**

```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: HostedCluster

metadata:
  name: hc-lab-01
  namespace: tenant-hc-lab-01

spec:
  release:
    image: quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi

  platform:
    type: KubeVirt
    kubevirt:
      baseDomainPassthrough: true

  infraID: hc-lab-01-xxxxx

  controllerAvailabilityPolicy: HighlyAvailable

  infrastructureAvailabilityPolicy: HighlyAvailable

  pullSecret:
    name: hc-lab-01-pull-secret

  dns:
    baseDomain: ""

  networking:
    networkType: OVNKubernetes

    clusterNetwork:
      - cidr: 10.132.0.0/14

    serviceNetwork:
      - cidr: 172.31.0.0/16

  etcd:
    managementType: Managed

    managed:
      storage:
        type: PersistentVolume

        persistentVolume:
          size: 8Gi
          storageClassName: storage-etcd

  services:
    - service: APIServer
      servicePublishingStrategy:
        type: LoadBalancer

    - service: Ignition
      servicePublishingStrategy:
        type: Route

    - service: Konnectivity
      servicePublishingStrategy:
        type: Route

    - service: OAuthServer
      servicePublishingStrategy:
        type: Route

  olmCatalogPlacement: guest

  fips: false
```

A documentação 4.22 utilizada como referência para essa estrutura apresenta uma Release Image 4.21.12 em seu exemplo. Aqui representamos a série 4.22 planejada para o laboratório, sem fixar um patch não validado.

Vamos estudar os principais campos individualmente.

---

## 7. HostedCluster — Identidade e versão

### 7.1. metadata.name

```yaml
metadata:
  name: hc-lab-01
```

Identifica o Hosted Cluster.

Esse nome participa da identificação de recursos relacionados ao provisionamento e da composição do domínio padrão de aplicações.

No nosso cenário:

```text
hc-lab-01
```

Domínio esperado:

```text
apps.hc-lab-01.apps.mgmt-01.example.com
```

### 7.2. metadata.namespace

```yaml
metadata:
  namespace: tenant-hc-lab-01
```

Define o namespace administrativo.

Nele encontraremos os recursos principais associados à declaração do cluster.

```text
tenant-hc-lab-01
├── HostedCluster
├── NodePool
├── Pull Secret
├── Outros Secrets referenciados
├── Kubeconfig administrativo gerado
└── Credenciais administrativas geradas
```

A recomendação de separar Hosted Clusters em namespaces distintos facilita:

- Administração.
- Delegação de acesso.
- Organização de recursos.
- Backup e restore.
- Isolamento da sincronização GitOps.

### 7.3. spec.infraID

```yaml
spec:
  infraID: hc-lab-01-xxxxx
```

A documentação apresenta um identificador de infraestrutura associado ao Hosted Cluster.

Esse valor pode ser diferente do nome administrativo.

Consultar o identificador real:

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o jsonpath='{.spec.infraID}{"\n"}'
```

Ao importar um cluster existente para o GitOps, preserve o identificador encontrado.

Não gere arbitrariamente um novo `infraID` para uma infraestrutura já provisionada.

### 7.4. spec.release.image

```yaml
spec:
  release:
    image: quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi
```

Define a Release Image desejada para o Hosted Cluster.

Esse campo corresponde ao parâmetro:

```bash
--release-image "$RELEASE_IMAGE"
```

Consultar a configuração real:

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o jsonpath='{.spec.release.image}{"\n"}'
```

Em uma arquitetura GitOps, uma alteração nesse campo pode iniciar uma operação de atualização do Hosted Cluster.

Portanto, uma mudança aparentemente simples no Git pode representar uma alteração de versão do OpenShift.

> **Cuidado em produção**
>
> Alterações de Release Image devem possuir revisão, janela de manutenção e estratégia de acompanhamento apropriadas. O processo completo será estudado na Fase 7.

---

## 8. HostedCluster — Plataforma KubeVirt e DNS

### 8.1. spec.platform

```yaml
spec:
  platform:
    type: KubeVirt
```

Define a plataforma de infraestrutura utilizada pelo Hosted Cluster.

No nosso caso, a infraestrutura dos workers será fornecida pelo OpenShift Virtualization.

Compare com as demais possibilidades arquiteturais.

| Plataforma | Infraestrutura dos workers |
|---|---|
| KubeVirt | Máquinas virtuais do OpenShift Virtualization |
| Agent | Hosts provisionados pelo fluxo baseado em agentes |
| AWS | Infraestrutura AWS |

Uma consideração importante para nosso ambiente é que o Management Cluster foi instalado em Bare Metal, mas a plataforma dos Hosted Clusters será `KubeVirt`.

Essa classificação está relacionada à infraestrutura dos workers hospedados.

### 8.2. baseDomainPassthrough

```yaml
spec:
  platform:
    kubevirt:
      baseDomainPassthrough: true
```

Essa configuração aparece no exemplo oficial de HostedCluster KubeVirt associado ao comportamento padrão de domínio.

Em conjunto com:

```yaml
dns:
  baseDomain: ""
```

temos a configuração de referência que aproveita a infraestrutura de DNS do Management Cluster.

```mermaid
flowchart TB
    DNS[DNS corporativo]

    MGMT[apps.mgmt-01.example.com]

    HC1[apps.hc-lab-01.apps.mgmt-01.example.com]

    HC2[apps.hc-dev-01.apps.mgmt-01.example.com]

    APP[financeiro.apps.hc-lab-01.apps.mgmt-01.example.com]

    DNS --> MGMT
    MGMT --> HC1
    MGMT --> HC2
    HC1 --> APP
```

Como estudamos na Aula 03, esse modelo depende da admissão de Wildcard Routes.

Consultar o comportamento configurado:

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '{
    platform: .spec.platform,
    dns: .spec.dns
  }'
```

Quando estudarmos domínios personalizados, precisaremos analisar também os recursos de exposição e o DNS externo.

---

## 9. HostedCluster — Políticas de disponibilidade

O exemplo oficial apresenta duas propriedades distintas.

```yaml
controllerAvailabilityPolicy: HighlyAvailable

infrastructureAvailabilityPolicy: HighlyAvailable
```

É importante compreender que existem diferentes categorias de componentes na arquitetura.

### 9.1. controllerAvailabilityPolicy

```yaml
spec:
  controllerAvailabilityPolicy: HighlyAvailable
```

Representa a política de disponibilidade dos componentes de control plane aos quais ela se aplica.

Os objetivos operacionais incluem:

- Redundância.
- Continuidade durante falhas.
- Manutenção dos servidores físicos.
- Redução do impacto de indisponibilidade de componentes.

### 9.2. infrastructureAvailabilityPolicy

```yaml
spec:
  infrastructureAvailabilityPolicy: HighlyAvailable
```

Representa a política de disponibilidade dos componentes de infraestrutura correspondentes.

Não devemos presumir que as duas propriedades controlam exatamente os mesmos workloads.

Consultar o schema instalado:

```bash
oc explain hostedcluster.spec.controllerAvailabilityPolicy
```

```bash
oc explain hostedcluster.spec.infrastructureAvailabilityPolicy
```

A relação completa de componentes afetados por cada política não foi detalhada nos trechos oficiais recuperados. Portanto, não estabeleceremos uma quantidade fixa de réplicas para todos os componentes com base apenas nesses campos.

### 9.3. Verificar a disponibilidade real

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '{
    controllerAvailabilityPolicy:
      .spec.controllerAvailabilityPolicy,
    infrastructureAvailabilityPolicy:
      .spec.infrastructureAvailabilityPolicy
  }'
```

Consultar os componentes efetivamente provisionados:

```bash
oc get deployments,statefulsets \
  -n "$HCP_NAMESPACE"
```

```bash
oc get pods \
  -n "$HCP_NAMESPACE" \
  -o wide
```

De maneira especial, precisamos analisar a distribuição física das réplicas.

Uma configuração declarada como `HighlyAvailable` ainda precisa ser sustentada por:

- Servidores físicos independentes.
- Capacidade disponível.
- Storage apropriado.
- Distribuição entre domínios de falha.
- Infraestrutura de rede redundante.

### 9.4. Relação com o NodePool

```mermaid
flowchart TB
    HC[HostedCluster]

    POL[Políticas de disponibilidade]

    CP[Componentes do Control Plane]

    NP[NodePool]

    REP[replicas: 3]

    VM1[Worker 01]
    VM2[Worker 02]
    VM3[Worker 03]

    HC --> POL
    POL --> CP

    NP --> REP
    REP --> VM1
    REP --> VM2
    REP --> VM3

    NP -. Associado ao .-> HC
```

A quantidade de workers virtuais é independente da política de disponibilidade do control plane.

---

## 10. HostedCluster — Configuração do etcd

O etcd representa uma das principais dependências de persistência do Hosted Control Plane.

### 10.1. Estrutura YAML

```yaml
spec:
  etcd:
    managementType: Managed

    managed:
      storage:
        type: PersistentVolume

        persistentVolume:
          size: 8Gi
          storageClassName: storage-etcd
```

### 10.2. managementType

```yaml
managementType: Managed
```

Representa a configuração de gerenciamento do etcd pelo fluxo do Hosted Control Plane.

Neste modelo, os controllers responsáveis pelo HCP administram os recursos necessários à execução do etcd.

### 10.3. storage.type

```yaml
storage:
  type: PersistentVolume
```

Determina a utilização de armazenamento persistente.

A persistência do estado do cluster deve sobreviver à recriação dos pods correspondentes, respeitando as características do storage utilizado.

### 10.4. persistentVolume.storageClassName

```yaml
storageClassName: storage-etcd
```

Seleciona a StorageClass do Management Cluster responsável pelo provisionamento dos volumes.

Corresponde ao parâmetro:

```bash
--etcd-storage-class storage-etcd
```

### 10.5. persistentVolume.size

```yaml
size: 8Gi
```

Define o tamanho do volume persistente solicitado.

O valor de 8 GiB aparece no exemplo oficial consultado.

Ele não representa uma recomendação universal de dimensionamento para ambientes de produção.

O dimensionamento deve considerar o perfil de utilização e os requisitos específicos do ambiente.

### 10.6. Relacionamento entre o HostedCluster e os PVCs

```mermaid
flowchart TB
    HC[HostedCluster]

    ETCD[Configuração managed etcd]

    CPO[Control Plane Operator]

    ETCD1[etcd-0]
    ETCD2[etcd-1]
    ETCD3[etcd-2]

    PVC1[PVC 01]
    PVC2[PVC 02]
    PVC3[PVC 03]

    SC[StorageClass storage-etcd]

    HC --> ETCD
    ETCD --> CPO

    CPO --> ETCD1
    CPO --> ETCD2
    CPO --> ETCD3

    ETCD1 --> PVC1
    ETCD2 --> PVC2
    ETCD3 --> PVC3

    PVC1 --> SC
    PVC2 --> SC
    PVC3 --> SC
```

O diagrama representa um exemplo de implantação redundante.

Consultar a configuração real:

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.spec.etcd'
```

Consultar os PVCs:

```bash
oc get pvc \
  -n "$HCP_NAMESPACE" \
  -o custom-columns='NAME:.metadata.name,CLASS:.spec.storageClassName,SIZE:.spec.resources.requests.storage,STATUS:.status.phase'
```

> **Cuidado em produção**
>
> Nunca trate uma mudança na StorageClass do etcd como uma atualização YAML comum.
>
> A existência de um campo declarativo não garante que sua alteração seja suportada depois do provisionamento ou que os dados sejam migrados automaticamente.

---

## 11. HostedCluster — Networking

O Hosted Cluster possui configurações próprias de rede.

Exemplo:

```yaml
spec:
  networking:
    networkType: OVNKubernetes

    clusterNetwork:
      - cidr: 10.132.0.0/14

    serviceNetwork:
      - cidr: 172.31.0.0/16
```

### 11.1. Independência das redes

No nosso cenário, teremos duas camadas de OpenShift utilizando suas próprias redes.

| Rede | Management Cluster | Hosted Cluster de exemplo |
|---|---|---|
| Pod Network | `10.128.0.0/14` | `10.132.0.0/14` |
| Service Network | `172.30.0.0/16` | `172.31.0.0/16` |
| CNI | OVN-Kubernetes | OVN-Kubernetes |
| Infraestrutura dos nodes | Servidores físicos | VMs KubeVirt |

As redes do Hosted Cluster apresentadas na tabela foram extraídas de um exemplo documental. Consulte os valores reais do ambiente antes de adotá-las.

### 11.2. Duas camadas de networking

```mermaid
flowchart TB
    subgraph MGMT[Management Cluster]
        OVN1[OVN-Kubernetes Management]

        PODNET1[Pod Network Management<br/>10.128.0.0/14]

        VL[virt-launcher]

        subgraph VM[Worker KubeVirt]
            RHCOS[RHCOS]

            OVN2[OVN-Kubernetes Hosted Cluster]

            PODNET2[Pod Network Hosted<br/>10.132.0.0/14]

            APP[Pod de aplicação]

            RHCOS --> OVN2
            OVN2 --> PODNET2
            PODNET2 --> APP
        end

        OVN1 --> PODNET1
        PODNET1 --> VL
        VL --> VM
    end
```

Essa sobreposição de camadas explica a importância dos estudos de MTU e conectividade que realizamos nas fases anteriores.

### 11.3. Consultar a configuração real

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.spec.networking'
```

No Hosted Cluster:

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get network.config.openshift.io cluster \
  -o yaml
```

Durante o planejamento de múltiplos clusters, registre os CIDRs utilizados e analise possíveis sobreposições com:

- Redes físicas.
- Redes corporativas.
- Redes de VPN.
- Redes de serviços.
- Redes internas do OVN-Kubernetes.
- Redes que precisarão se comunicar diretamente.

Na Fase 5, aprofundaremos esse planejamento.

---

## 12. HostedCluster — Publicação dos serviços

Um dos campos mais importantes para troubleshooting de comunicação é:

```yaml
spec:
  services:
```

O exemplo oficial de HostedCluster KubeVirt apresenta a seguinte combinação:

```yaml
services:
  - service: APIServer
    servicePublishingStrategy:
      type: LoadBalancer

  - service: Ignition
    servicePublishingStrategy:
      type: Route

  - service: Konnectivity
    servicePublishingStrategy:
      type: Route

  - service: OAuthServer
    servicePublishingStrategy:
      type: Route
```

Essa configuração representa uma combinação documentada. A estratégia efetivamente utilizada pelo `hc-lab-01` deverá ser consultada.

### 12.1. APIServer

```yaml
- service: APIServer
  servicePublishingStrategy:
    type: LoadBalancer
```

Solicita a publicação da API por meio de um LoadBalancer.

Na infraestrutura preparada anteriormente, o MetalLB poderá fornecer o endereço externo necessário.

### 12.2. Ignition

```yaml
- service: Ignition
  servicePublishingStrategy:
    type: Route
```

Representa a publicação do serviço utilizado no processo de inicialização dos workers.

Uma falha nesse endpoint pode impedir a conclusão do bootstrap das máquinas virtuais.

### 12.3. Konnectivity

```yaml
- service: Konnectivity
  servicePublishingStrategy:
    type: Route
```

Define a estratégia de publicação do componente relacionado à comunicação entre o control plane e a infraestrutura dos workers.

### 12.4. OAuthServer

```yaml
- service: OAuthServer
  servicePublishingStrategy:
    type: Route
```

Define a publicação do serviço de autenticação do Hosted Cluster.

### 12.5. Representação arquitetural

```mermaid
flowchart TB
    ADMIN[Administradores]

    WORKERS[Workers KubeVirt]

    subgraph MGMT[Management Cluster]
        MLB[MetalLB]

        ROUTER[Ingress Controller Management]

        subgraph HCP[Hosted Control Plane]
            API[kube-apiserver]

            IGN[Ignition Server]

            KON[Konnectivity]

            OAUTH[OAuth Server]
        end

        MLB --> API

        ROUTER --> IGN
        ROUTER --> KON
        ROUTER --> OAUTH
    end

    ADMIN --> MLB
    ADMIN --> ROUTER

    WORKERS --> MLB
    WORKERS --> ROUTER
```

O diagrama simplifica os caminhos de publicação. O tráfego efetivo de cada componente será detalhado na Fase 5.

### 12.6. Consultar os serviços configurados

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq -r '
    .spec.services[] |
    [
      .service,
      .servicePublishingStrategy.type
    ] | @tsv
  '
```

Resultado ilustrativo:

```text
APIServer       LoadBalancer
Ignition        Route
Konnectivity    Route
OAuthServer     Route
```

Comparar com os objetos existentes:

```bash
oc get services -n "$HCP_NAMESPACE"
```

```bash
oc get routes -n "$HCP_NAMESPACE"
```

Essa comparação permite identificar a diferença entre a configuração solicitada e os recursos efetivamente produzidos.

---

## 13. HostedCluster — Secrets e credenciais

O HostedCluster utiliza referências a Secrets para acessar informações sensíveis.

### 13.1. Pull Secret

```yaml
spec:
  pullSecret:
    name: hc-lab-01-pull-secret
```

O valor de `name` identifica o Secret correspondente no namespace administrativo.

Consultar a referência real:

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o jsonpath='{.spec.pullSecret.name}{"\n"}'
```

Podemos armazenar o resultado:

```bash
export HC_PULL_SECRET_NAME=$(
  oc get hostedcluster "$HC_NAME" \
    -n "$HC_NAMESPACE" \
    -o jsonpath='{.spec.pullSecret.name}'
)
```

Verificar apenas as chaves existentes:

```bash
oc get secret "$HC_PULL_SECRET_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.data | keys'
```

Esperamos identificar:

```json
[
  ".dockerconfigjson"
]
```

### 13.2. Chave SSH

Quando configurada, a referência pode ser representada por:

```yaml
spec:
  sshKey:
    name: hc-lab-01-ssh
```

A documentação apresenta exemplos de Secret contendo a chave pública em:

```text
id_rsa.pub
```

Consulte a configuração efetivamente gerada para seu Hosted Cluster.

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.spec.sshKey'
```

Não adicione uma referência inexistente nem armazene uma chave privada nesse recurso.

### 13.3. Criptografia dos Secrets do etcd

A documentação de recuperação de Hosted Clusters apresenta também a seguinte estrutura:

```yaml
spec:
  secretEncryption:
    type: aescbc

    aescbc:
      activeKey:
        name: hc-lab-01-etcd-encryption-key
```

Nesse exemplo, o HostedCluster referencia um Secret que contém a chave utilizada na criptografia dos dados correspondentes.

Consultar a configuração real:

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.spec.secretEncryption'
```

> **Atenção especial**
>
> A documentação de recuperação informa que a restauração de um snapshot do etcd precisa considerar a chave de criptografia original.
>
> Portanto, um repositório Git contendo apenas o HostedCluster e o NodePool não representa um backup completo do ambiente.

Não substitua nem regenere uma chave existente durante a adoção do GitOps.

### 13.4. Secrets de entrada e Secrets de saída

| Categoria | Exemplos | Tratamento |
|---|---|---|
| Entrada | Pull Secret | Gestão segura de credenciais |
| Entrada | Chave SSH pública | Conforme configuração |
| Entrada | Chave de criptografia | Proteção e recuperação controlada |
| Saída | Kubeconfig administrativo | Gerado pelos controllers |
| Saída | Credencial kubeadmin | Gerada pelos controllers |
| Internos | Certificados e credenciais dos componentes | Gerenciados pelos Operators |

### 13.5. Estratégia para GitOps

```mermaid
flowchart TB
    GIT[Git]

    HC[HostedCluster YAML]

    NP[NodePool YAML]

    VAULT[Gestão segura de credenciais]

    SECRET[Secrets no namespace administrativo]

    ARGO[Argo CD]

    API[Management Cluster API]

    GIT --> HC
    GIT --> NP

    HC --> ARGO
    NP --> ARGO

    VAULT --> SECRET

    ARGO --> API
    SECRET --> API

    HC -. Referencia .-> SECRET
```

Para nosso laboratório, manteremos os Secrets sensíveis fora do repositório.

Eles deverão existir no Management Cluster antes da sincronização dos recursos que os referenciam.

Em produção, a integração com uma solução corporativa de gerenciamento de Secrets deverá seguir o mecanismo homologado pela organização.

---

## 14. HostedCluster — Capabilities e OLM

O OpenShift permite controlar determinadas capacidades opcionais durante a criação do Hosted Cluster.

A CLI disponibiliza os parâmetros:

```bash
--disable-cluster-capabilities
```

```bash
--enable-cluster-capabilities
```

A configuração correspondente é representada pelo campo:

```yaml
spec:
  capabilities: {}
```

A documentação 4.22 destaca uma restrição importante.

> **As capacidades do Hosted Cluster são imutáveis após sua criação.**

Portanto, não devemos presumir que uma alteração posterior no Git permitirá desabilitar livremente uma capacidade já configurada.

Para nosso primeiro Hosted Cluster, manteremos as capacidades padrão.

O exemplo oficial também apresenta:

```yaml
olmCatalogPlacement: guest
```

Esse campo está relacionado ao posicionamento dos catálogos do OLM.

Como nosso objetivo atual é o provisionamento básico e o gerenciamento dos recursos principais, preservaremos o valor gerado pela plataforma.

---

## 15. Estrutura completa do NodePool

Enquanto o HostedCluster representa a configuração principal do cluster, o NodePool define o conjunto de workers.

### 15.1. Manifesto de referência

A documentação 4.22 apresenta exemplos KubeVirt com a seguinte estrutura de NodePool.

Abaixo, adaptamos CPU, memória, quantidade de workers e tamanho do volume ao nosso laboratório.

```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: NodePool

metadata:
  name: hc-lab-01
  namespace: tenant-hc-lab-01

spec:
  clusterName: hc-lab-01

  replicas: 3

  arch: amd64

  release:
    image: quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi

  management:
    autoRepair: false
    upgradeType: Replace

  nodeDrainTimeout: 0s

  nodeVolumeDetachTimeout: 0s

  platform:
    type: KubeVirt

    kubevirt:
      attachDefaultNetwork: true

      compute:
        cores: 8
        memory: 32Gi

      rootVolume:
        type: Persistent

        persistent:
          size: 120Gi
```

O YAML demonstra a estrutura principal documentada.

O nome real do NodePool, os campos de StorageClass, scheduling e demais propriedades geradas pela CLI devem ser obtidos do recurso existente ou da renderização antes de qualquer aplicação.

---

## 16. NodePool — Identidade, associação e réplicas

### 16.1. metadata.name

```yaml
metadata:
  name: hc-lab-01
```

Define o nome do NodePool.

Um Hosted Cluster pode possuir vários NodePools, portanto o nome do NodePool não precisa necessariamente coincidir com o nome do cluster.

Exemplo futuro:

```text
hc-prod-01
├── workers-general
├── workers-memory
└── workers-infra
```

### 16.2. spec.clusterName

```yaml
spec:
  clusterName: hc-lab-01
```

Define o Hosted Cluster ao qual o NodePool está associado.

Esse campo estabelece a relação administrativa entre os dois recursos.

```mermaid
flowchart TB
    HC[HostedCluster hc-prod-01]

    NP1[NodePool general]

    NP2[NodePool memory]

    NP3[NodePool infra]

    VM1[Workers general]
    VM2[Workers memory]
    VM3[Workers infra]

    NP1 -. clusterName .-> HC
    NP2 -. clusterName .-> HC
    NP3 -. clusterName .-> HC

    NP1 --> VM1
    NP2 --> VM2
    NP3 --> VM3
```

### 16.3. spec.replicas

```yaml
spec:
  replicas: 3
```

Define a quantidade desejada de workers.

Corresponde ao argumento:

```bash
--node-pool-replicas 3
```

Uma alteração declarativa de:

```yaml
replicas: 3
```

para:

```yaml
replicas: 4
```

representa uma solicitação de expansão do NodePool.

Essa alteração deverá ser reconciliada pelos controllers responsáveis pelo provisionamento.

### 16.4. Estado desejado e estado observado

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '{
    desired: .spec.replicas,
    observed: .status.replicas
  }'
```

Exemplo durante uma expansão:

```json
{
  "desired": 4,
  "observed": 3
}
```

Isso indica uma diferença entre a configuração desejada e a quantidade reportada.

A interpretação completa exige verificar também as condições e os nodes registrados.

---

## 17. NodePool — CPU, memória e arquitetura

### 17.1. Arquitetura

```yaml
spec:
  arch: amd64
```

Determina a arquitetura dos workers pertencentes ao NodePool.

### 17.2. Recursos computacionais

```yaml
platform:
  type: KubeVirt

  kubevirt:
    compute:
      cores: 8
      memory: 32Gi
```

Esses campos representam as características desejadas das VMs.

| Campo | Parâmetro da CLI | Valor |
|---|---|---|
| `compute.cores` | `--cores` | 8 |
| `compute.memory` | `--memory` | 32Gi |
| `arch` | `--arch` | amd64 |

Consultar a configuração real:

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.spec.platform.kubevirt.compute'
```

### 17.3. Impacto operacional de uma alteração

Imagine a seguinte mudança:

```diff
 compute:
-  cores: 8
-  memory: 32Gi
+  cores: 12
+  memory: 48Gi
```

Para três workers, o impacto nominal será:

| Recurso | Antes | Depois | Aumento |
|---|---:|---:|---:|
| vCPU | 24 | 36 | 12 |
| Memória | 96 GiB | 144 GiB | 48 GiB |

Antes de sincronizar essa mudança, precisamos avaliar:

- Capacidade física.
- Overhead das VMs.
- Estratégia de atualização do NodePool.
- Possibilidade de substituição dos workers.
- Capacidade temporária durante a reconciliação.
- Impacto sobre os workloads internos.

Não devemos presumir que alterar CPU ou memória no NodePool resultará em uma operação de hotplug sem interrupção.

---

## 18. NodePool — Disco e StorageClass

### 18.1. Estrutura do volume raiz

```yaml
platform:
  kubevirt:
    rootVolume:
      type: Persistent

      persistent:
        size: 120Gi
```

Essa configuração representa um disco persistente de sistema operacional para cada worker.

### 18.2. Diferença entre CLI e YAML

Na Aula 05 utilizamos o argumento numérico da CLI:

```bash
--root-volume-size 120
```

No exemplo de manifesto oficial, a capacidade aparece como uma quantidade Kubernetes.

```yaml
size: 120Gi
```

Essa diferença demonstra por que é importante analisar a representação gerada pela CLI antes de construir manualmente os manifests.

### 18.3. Identificar a StorageClass efetivamente configurada

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.spec.platform.kubevirt.rootVolume'
```

Consultar o schema:

```bash
oc explain \
  nodepool.spec.platform.kubevirt.rootVolume.persistent
```

A documentação confirma o parâmetro CLI:

```bash
--root-volume-storage-class storage-virt
```

Entretanto, o exemplo de NodePool recuperado não apresenta explicitamente a propriedade YAML correspondente à StorageClass.

Por isso, devemos preservar a propriedade efetivamente gerada pela CLI em nosso ambiente, evitando reconstruir o campo por suposição.

### 18.4. Validar o resultado nos PVCs

```bash
oc get pvc \
  -n "$HCP_NAMESPACE" \
  -o custom-columns='NAME:.metadata.name,CLASS:.spec.storageClassName,SIZE:.spec.resources.requests.storage,STATUS:.status.phase'
```

A configuração desejada é que os discos dos workers sejam provisionados na classe `storage-virt`.

---

## 19. NodePool — Networking e scheduling

### 19.1. Rede padrão

```yaml
platform:
  kubevirt:
    attachDefaultNetwork: true
```

Representa a conexão das VMs à rede padrão.

Essa é a configuração que utilizaremos inicialmente.

As configurações de redes adicionais serão aprofundadas na Aula 08.

### 19.2. Multiqueue

Os exemplos oficiais de NodePool KubeVirt incluem:

```yaml
networkInterfaceMultiqueue: Enable
```

Entretanto, existe uma consideração importante para nosso laboratório.

Na Fase 2, trabalhamos com um exemplo de MTU 1500.

A documentação de pré-requisitos do HCP sobre OpenShift Virtualization 4.22 recomenda MTU de 9000 ou superior para melhor desempenho e orienta habilitar multiqueue somente quando o MTU for de pelo menos 9000.

Portanto, não devemos copiar automaticamente esse campo de um exemplo documental.

Consulte:

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq \
  '.spec.platform.kubevirt.networkInterfaceMultiqueue'
```

> **Atenção**
>
> Esse é um ponto que precisa ser revisado no planejamento do nosso ambiente físico. A documentação também alerta para restrições de alteração de MTU após a instalação.

### 19.3. Scheduling das VMs

Na aula anterior, utilizamos:

```bash
--vm-node-selector workload-profile=virtualization
```

A documentação confirma que essa opção permite restringir as VMs a determinados servidores físicos.

Para identificar sua representação declarativa:

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.spec.platform.kubevirt'
```

Consultar os campos disponíveis:

```bash
oc explain nodepool.spec.platform.kubevirt --recursive
```

A propriedade YAML específica do seletor não apareceu nos exemplos recuperados. Utilize o conteúdo renderizado pela versão instalada.

### 19.4. Três níveis de scheduling

É importante separar três decisões independentes.

| Scheduling | Configuração principal | Destino |
|---|---|---|
| Control plane hospedado | Configuração do HCP | Nodes físicos do Management |
| Workers KubeVirt | NodePool e virtualização | Nodes físicos do Management |
| Aplicações | Recursos do Hosted Cluster | Workers virtuais |

Essa distinção evita configurar afinidade ou seletores na camada errada.

---

## 20. NodePool — Estratégia de atualização e recuperação

O exemplo oficial apresenta:

```yaml
management:
  autoRepair: false
  upgradeType: Replace
```

### 20.1. upgradeType

```yaml
upgradeType: Replace
```

Representa uma estratégia de atualização baseada em substituição dos workers.

Em uma arquitetura com VMs, isso exige considerar a capacidade necessária para executar o ciclo de substituição.

```mermaid
flowchart LR
    OLD[Worker existente]

    NEW[Novo worker]

    READY[Novo worker disponível]

    REMOVE[Remoção do worker anterior]

    OLD --> NEW
    NEW --> READY
    READY --> REMOVE
```

O diagrama representa a intenção de uma substituição com capacidade adicional. A ordem e a simultaneidade reais dependem da estratégia configurada e das condições do ambiente.

A documentação também apresenta `InPlace` em exemplos de outras plataformas.

Isso não significa que possamos selecionar indiscriminadamente qualquer estratégia para KubeVirt.

Estudaremos as opções suportadas durante a Fase 7.

### 20.2. autoRepair

```yaml
autoRepair: false
```

Representa a configuração de recuperação automática do NodePool.

O exemplo oficial apresenta o valor `false`.

Esse valor não deve ser interpretado como recomendação universal de produção.

Antes de habilitar mecanismos automáticos de recuperação, precisamos avaliar:

- Como uma falha será detectada.
- Qual recurso será substituído.
- Se existe capacidade física para recuperação.
- Possíveis impactos de falhas generalizadas.
- Interação com Live Migration.
- Comportamento durante manutenção dos hosts.

A semântica detalhada dos critérios e tempos de recuperação não foi confirmada nos trechos específicos de KubeVirt consultados.

### 20.3. Timeouts

Os manifests oficiais apresentam:

```yaml
nodeDrainTimeout: 0s
nodeVolumeDetachTimeout: 0s
```

Esses parâmetros estão relacionados às etapas de drenagem e desligamento dos recursos durante operações de ciclo de vida dos nodes.

Consulte as descrições instaladas:

```bash
oc explain nodepool.spec.nodeDrainTimeout
```

```bash
oc explain nodepool.spec.nodeVolumeDetachTimeout
```

Não interprete automaticamente `0s` como timeout imediato ou espera infinita sem confirmar a semântica específica da API.

Para o primeiro laboratório, preservaremos os valores gerados pelo HyperShift.

---

## 21. Release Image do HostedCluster e do NodePool

Esse assunto é particularmente importante para ambientes com múltiplos NodePools.

### 21.1. Release do control plane

```yaml
kind: HostedCluster

spec:
  release:
    image: quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi
```

### 21.2. Release dos workers

```yaml
kind: NodePool

spec:
  release:
    image: quay.io/openshift-release-dev/ocp-release:4.22.<patch>-multi
```

Os dois recursos possuem seu próprio campo de versão.

Isso permite administrar separadamente os ciclos de atualização do control plane e dos workers.

```mermaid
flowchart TB
    HC[HostedCluster<br/>Release do Control Plane]

    NP1[NodePool general<br/>Release dos workers]
    NP2[NodePool memory<br/>Release dos workers]
    NP3[NodePool infra<br/>Release dos workers]

    HC --> NP1
    HC --> NP2
    HC --> NP3
```

### 21.3. Restrição de versionamento

A documentação 4.22 estabelece explicitamente que:

> **A versão do NodePool não pode ultrapassar a versão do Hosted Control Plane.**

Isso possui uma consequência direta para GitOps.

Não devemos elaborar uma automação que atualize os manifests dos NodePools para uma versão superior antes de assegurar que o control plane esteja na versão apropriada.

### 21.4. Consultar as releases

HostedCluster:

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o jsonpath='{.spec.release.image}{"\n"}'
```

NodePools:

```bash
oc get nodepool \
  -n "$HC_NAMESPACE" \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.release.image'
```

Essa separação será fundamental para a estratégia de upgrades declarativos da Fase 7.

---

## 22. Mapeamento dos parâmetros da CLI para YAML

A tabela abaixo resume o relacionamento estudado.

| Parâmetro da CLI | Recurso | Campo YAML |
|---|---|---|
| `--name` | HostedCluster | `metadata.name` |
| `--namespace` | Ambos | `metadata.namespace` |
| `--release-image` | Ambos | `spec.release.image` |
| `--pull-secret` | HostedCluster | `spec.pullSecret.name` e Secret correspondente |
| `--node-pool-replicas` | NodePool | `spec.replicas` |
| `--cores` | NodePool | `spec.platform.kubevirt.compute.cores` |
| `--memory` | NodePool | `spec.platform.kubevirt.compute.memory` |
| `--arch` | NodePool | `spec.arch` |
| `--etcd-storage-class` | HostedCluster | `spec.etcd.managed.storage.persistentVolume.storageClassName` |
| `--root-volume-size` | NodePool | `spec.platform.kubevirt.rootVolume.persistent.size` |
| `--root-volume-storage-class` | NodePool | Confirmar no YAML renderizado |
| `--vm-node-selector` | NodePool | Confirmar no YAML renderizado |
| `--attach-default-network` | NodePool | `spec.platform.kubevirt.attachDefaultNetwork` |
| `--base-domain` | HostedCluster | Configuração de DNS e plataforma correspondente |
| `--control-plane-availability-policy` | HostedCluster | `spec.controllerAvailabilityPolicy`, quando suportado |
| `--ssh-key` | HostedCluster | Referência em `spec.sshKey`, quando configurada |

Essa tabela deve servir como referência durante a construção dos primeiros manifests declarativos.

---

## 23. Diferença entre spec e status no HyperShift

Embora você já domine esse conceito no Kubernetes, sua aplicação no HyperShift merece atenção especial.

### 23.1. Exemplo de NodePool

```yaml
spec:
  replicas: 3

status:
  replicas: 2
```

O administrador deseja três workers.

O controller reporta dois.

Precisamos verificar as condições do recurso para compreender a divergência.

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '.status.conditions'
```

### 23.2. Consultar as condições do HostedCluster

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq -r '
    .status.conditions[]? |
    [
      .type,
      .status,
      .reason,
      .message
    ] | @tsv
  '
```

### 23.3. Consultar as condições do NodePool

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq -r '
    .status.conditions[]? |
    [
      .type,
      .status,
      .reason,
      .message
    ] | @tsv
  '
```

### 23.4. Quais campos devem ir para o Git?

| Campo | Versionar? |
|---|---|
| `apiVersion` | Sim |
| `kind` | Sim |
| `metadata.name` | Sim |
| `metadata.namespace` | Sim |
| Labels intencionais | Sim |
| Annotations intencionais | Sim |
| `spec` desejado | Sim |
| `status` | Não |
| `metadata.uid` | Não |
| `metadata.resourceVersion` | Não |
| `metadata.generation` | Não |
| `metadata.creationTimestamp` | Não |
| `metadata.managedFields` | Não |
| Finalizers gerenciados pelos controllers | Não |
| OwnerReferences geradas pelos controllers | Não |

O objetivo é manter no Git apenas os campos que desejamos administrar.

---

## 24. Adotando o hc-lab-01 existente no GitOps

Agora vamos considerar que o `hc-lab-01` já foi provisionado com sucesso na Aula 05.

Queremos começar a administrá-lo pelo Argo CD sem recriá-lo.

Esse processo exige uma adoção controlada dos recursos existentes.

### 24.1. Identificar o NodePool existente

```bash
export NP_NAME=$(
  oc get nodepool \
    -n "$HC_NAMESPACE" \
    -o json | jq -r \
    --arg name "$HC_NAME" '
      .items[]
      | select(.spec.clusterName == $name)
      | .metadata.name
    '
)
```

Verificar:

```bash
echo "$NP_NAME"
```

Esse procedimento pressupõe que existe somente um NodePool associado ao laboratório.

Quando tivermos múltiplos NodePools, cada recurso deverá ser exportado separadamente.

### 24.2. Criar uma área de trabalho privada

```bash
export EXPORT_DIR="$HC_DIR/manifests/export"
```

```bash
mkdir -p "$EXPORT_DIR"
```

```bash
chmod 700 "$EXPORT_DIR"
```

### 24.3. Exportar os recursos originais

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o yaml \
  > "$EXPORT_DIR/hostedcluster-original.yaml"
```

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o yaml \
  > "$EXPORT_DIR/nodepool-original.yaml"
```

Esses dois arquivos são referências administrativas privadas.

Não devem ser enviados diretamente ao Git.

### 24.4. Gerar uma configuração declarativa inicial

Uma maneira conservadora de iniciar a preparação é exportar somente a identidade do recurso e seu `spec`.

HostedCluster:

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '
    {
      apiVersion: .apiVersion,
      kind: .kind,
      metadata: {
        name: .metadata.name,
        namespace: .metadata.namespace
      },
      spec: .spec
    }
  ' > "$EXPORT_DIR/hostedcluster.json"
```

NodePool:

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '
    {
      apiVersion: .apiVersion,
      kind: .kind,
      metadata: {
        name: .metadata.name,
        namespace: .metadata.namespace
      },
      spec: .spec
    }
  ' > "$EXPORT_DIR/nodepool.json"
```

Os arquivos JSON resultantes constituem manifests Kubernetes válidos e podem ser utilizados como base para revisão.

Se você preferir manter o repositório em YAML, uma opção com `yq` v4 disponível na estação é:

```bash
yq -P '.' "$EXPORT_DIR/hostedcluster.json" \
  > "$EXPORT_DIR/hostedcluster.yaml"
```

```bash
yq -P '.' "$EXPORT_DIR/nodepool.json" \
  > "$EXPORT_DIR/nodepool.yaml"
```

### 24.5. Revisar labels e annotations

A exportação anterior remove todas as labels e annotations.

Antes de adotar os manifests, identifique se existem propriedades que precisam ser preservadas.

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '{
    labels: .metadata.labels,
    annotations: .metadata.annotations
  }'
```

```bash
oc get nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE" \
  -o json | jq '{
    labels: .metadata.labels,
    annotations: .metadata.annotations
  }'
```

Adicione explicitamente ao manifesto final apenas aquelas que fazem parte da configuração desejada.

### 24.6. Revisar os campos do spec

Não considere todo o `spec` exportado automaticamente como configuração definitiva do Git.

Verifique:

- Campos preenchidos por defaulting.
- Identificadores gerados.
- Referências a Secrets.
- Configurações de storage.
- Política de atualização.
- Configurações de rede.
- Capabilities.
- Propriedades que não deveriam ser modificadas.
- Informações específicas do ambiente.

Esse é um processo de revisão inicial. Não recomendo automatizar continuamente a exportação do estado do cluster de volta para o Git.

---

## 25. Validando os manifests antes da adoção

Antes de permitir que o Argo CD administre os recursos, precisamos verificar se os manifests são aceitos pela API.

### 25.1. Server-side dry-run

Utilizando os arquivos YAML revisados:

```bash
oc apply \
  --dry-run=server \
  -f "$EXPORT_DIR/hostedcluster.yaml"
```

```bash
oc apply \
  --dry-run=server \
  -f "$EXPORT_DIR/nodepool.yaml"
```

Essa validação permite identificar problemas de schema e rejeições dos mecanismos de admissão disponíveis.

Ela não comprova que todos os controllers conseguirão reconciliar os recursos.

### 25.2. Comparar o estado desejado com o existente

```bash
oc diff \
  -f "$EXPORT_DIR/hostedcluster.yaml"
```

```bash
oc diff \
  -f "$EXPORT_DIR/nodepool.yaml"
```

Analise cuidadosamente qualquer diferença apresentada.

O `oc diff` pode retornar:

| Código | Interpretação |
|---|---|
| `0` | Nenhuma diferença encontrada |
| `1` | Existem diferenças |
| Maior que `1` | Erro durante a comparação |

### 25.3. Diferenças que exigem investigação

Não sincronize automaticamente se identificar alterações inesperadas em:

```text
spec.infraID
spec.release.image
spec.platform
spec.networking
spec.etcd
spec.secretEncryption
spec.services
spec.management
spec.replicas
spec.platform.kubevirt.rootVolume
```

Uma dessas diferenças pode resultar em mudanças de infraestrutura, substituição de workers ou falha de reconciliação.

> **Objetivo da primeira sincronização**
>
> Adotar os recursos existentes sem solicitar mudanças funcionais na infraestrutura.

---

## 26. Estratégia de repositório GitOps para múltiplos Hosted Clusters

Como pretendemos administrar diversos clusters, recomendo separar os manifests do Management Cluster dos manifests das aplicações internas dos Hosted Clusters.

### 26.1. Estrutura proposta

```text
openshift-platform-gitops/
│
├── management/
│   └── mgmt-01/
│       ├── virtualization/
│       ├── metallb/
│       ├── networking/
│       └── mce/
│
├── hosted-clusters/
│   │
│   ├── hc-lab-01/
│   │   ├── hostedcluster.yaml
│   │   └── nodepool.yaml
│   │
│   ├── hc-dev-01/
│   │   ├── hostedcluster.yaml
│   │   └── nodepool.yaml
│   │
│   ├── hc-hml-01/
│   │   ├── hostedcluster.yaml
│   │   └── nodepool.yaml
│   │
│   └── hc-prod-01/
│       ├── hostedcluster.yaml
│       ├── nodepool-general.yaml
│       └── nodepool-memory.yaml
│
├── namespaces/
│   ├── tenant-hc-lab-01.yaml
│   ├── tenant-hc-dev-01.yaml
│   └── tenant-hc-prod-01.yaml
│
└── argocd/
    ├── hc-lab-01.yaml
    ├── hc-dev-01.yaml
    └── hc-prod-01.yaml
```

### 26.2. Por que separar os namespaces?

O namespace administrativo possui impacto sobre todos os recursos contidos nele.

Separar seu ciclo de vida da Application que administra o HostedCluster e NodePool permite reduzir o risco de uma alteração no diretório de um cluster provocar a remoção do namespace correspondente.

Essa é uma decisão de governança recomendada para nosso projeto.

### 26.3. Ambientes maiores

Quando a quantidade de clusters aumentar, poderemos avaliar:

- Kustomize.
- ApplicationSets.
- Templates padronizados.
- Diferentes perfis de NodePool.
- Separação entre ambientes de produção e desenvolvimento.
- Pipelines de validação.
- Aprovação por Pull Request.

Neste momento, começaremos com uma Application por Hosted Cluster, mantendo a configuração explícita e facilitando o aprendizado.

---

## 27. Configurando o OpenShift GitOps para administrar Hosted Clusters

Consideraremos uma instância Argo CD instalada no próprio Management Cluster.

Para os exemplos, utilizaremos o namespace:

```text
openshift-gitops
```

A documentação complementar utilizada para os procedimentos de Argo CD corresponde ao Red Hat OpenShift GitOps 1.23.

A consulta da matriz de compatibilidade recuperou as versões dos componentes do GitOps, mas não confirmou explicitamente a combinação GitOps 1.23 com OCP 4.22. Portanto, essa versão é utilizada como referência dos mecanismos apresentados, sem estabelecer uma recomendação de instalação dessa combinação específica.

### 27.1. Arquitetura desejada

```mermaid
flowchart TB
    REPO[GitHub corporativo]

    subgraph MGMT[Management Cluster]
        ARGO[Argo CD<br/>openshift-gitops]

        subgraph NS1[tenant-hc-lab-01]
            HC1[HostedCluster]
            NP1[NodePool]
        end

        subgraph NS2[tenant-hc-prod-01]
            HC2[HostedCluster]
            NP2[NodePool]
        end

        HO[HyperShift Operator]

        CP1[Control Plane LAB]
        CP2[Control Plane PROD]

        ARGO --> NS1
        ARGO --> NS2

        HC1 --> HO
        HC2 --> HO

        HO --> CP1
        HO --> CP2
    end

    REPO --> ARGO
```

O destino das Applications será a API do Management Cluster.

Não precisamos adicionar o Hosted Cluster ao Argo CD para administrar seu `HostedCluster` ou `NodePool`.

Esses recursos pertencem ao Management Cluster.

### 27.2. Verificar a instalação existente

```bash
oc get argocd -A
```

```bash
oc get pods -n openshift-gitops
```

```bash
oc get applications.argoproj.io -A
```

### 27.3. Permitir o gerenciamento do namespace

A documentação do Red Hat OpenShift GitOps apresenta a label:

```text
argocd.argoproj.io/managed-by
```

Ela permite configurar o gerenciamento de recursos em namespaces diferentes daquele onde a instância Argo CD está instalada.

Para nosso laboratório:

```bash
oc label namespace tenant-hc-lab-01 \
  argocd.argoproj.io/managed-by=openshift-gitops
```

Validar:

```bash
oc get namespace tenant-hc-lab-01 \
  --show-labels
```

Essa configuração deve ser avaliada junto às permissões RBAC existentes.

### 27.4. Verificar a ServiceAccount do Application Controller

Identificar a ServiceAccount utilizada pelo controller:

```bash
oc get statefulsets \
  -n openshift-gitops \
  -o custom-columns='NAME:.metadata.name,SERVICEACCOUNT:.spec.template.spec.serviceAccountName'
```

Se o controller estiver disponível como Deployment:

```bash
oc get deployments \
  -n openshift-gitops \
  -o custom-columns='NAME:.metadata.name,SERVICEACCOUNT:.spec.template.spec.serviceAccountName'
```

Definir a variável com o nome efetivamente encontrado:

```bash
export ARGO_CONTROLLER_SA="<serviceaccount-identificada>"
```

Verificar permissões:

```bash
oc auth can-i create hostedclusters.hypershift.openshift.io \
  -n "$HC_NAMESPACE" \
  --as="system:serviceaccount:openshift-gitops:${ARGO_CONTROLLER_SA}"
```

```bash
oc auth can-i patch nodepools.hypershift.openshift.io \
  -n "$HC_NAMESPACE" \
  --as="system:serviceaccount:openshift-gitops:${ARGO_CONTROLLER_SA}"
```

Esse teste requer que a identidade administrativa possua autorização para impersonation.

A documentação não fornece uma definição completa e específica de RBAC mínimo para o gerenciamento de HCP KubeVirt com GitOps. Portanto, as permissões devem ser homologadas conforme os recursos e operações desejados.

---

## 28. Criando uma Application Argo CD para o hc-lab-01

Vamos assumir que o repositório já esteja cadastrado no Argo CD e que os manifests do `hc-lab-01` tenham sido revisados e enviados para o Git.

### 28.1. Manifesto da Application

Arquivo:

```text
argocd/hc-lab-01.yaml
```

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: hc-lab-01
  namespace: openshift-gitops

spec:
  project: default

  source:
    repoURL: https://github.com/empresa/openshift-platform-gitops.git
    targetRevision: main
    path: hosted-clusters/hc-lab-01

  destination:
    server: https://kubernetes.default.svc
    namespace: tenant-hc-lab-01
```

O endereço do repositório é ilustrativo.

A opção `project: default` simplifica o laboratório. Para produção, recomendo um AppProject dedicado, com origem, destino e recursos permitidos restritos à administração da plataforma.

### 28.2. Entendendo os campos

| Campo | Função |
|---|---|
| `metadata.name` | Identificação da Application |
| `metadata.namespace` | Namespace da instância Argo CD |
| `spec.project` | Projeto de autorização |
| `source.repoURL` | Repositório Git |
| `source.targetRevision` | Branch ou revisão acompanhada |
| `source.path` | Diretório dos manifests |
| `destination.server` | API Kubernetes de destino |
| `destination.namespace` | Namespace administrativo |

### 28.3. Por que utilizar kubernetes.default.svc?

```yaml
destination:
  server: https://kubernetes.default.svc
```

A instância Argo CD está executando no Management Cluster e precisa aplicar os recursos nesse mesmo ambiente.

Se utilizássemos o endereço da API do `hc-lab-01` como destino, estaríamos solicitando a criação dos recursos de gerenciamento dentro do próprio cluster hospedado.

Esse seria o destino incorreto para essa finalidade.

### 28.4. Por que não habilitar sincronização automática inicialmente?

Observe que o manifesto não possui:

```yaml
syncPolicy:
  automated:
```

Essa é uma decisão intencional do laboratório.

Na primeira adoção de um Hosted Cluster existente, queremos controlar manualmente a sincronização e revisar as diferenças antes de permitir alterações.

Também manteremos desabilitados inicialmente:

- Prune automático.
- Self-heal automático.
- Remoção automática de recursos.
- Sincronizações forçadas que possam recriar objetos.

Essas funcionalidades poderão ser avaliadas posteriormente, quando tivermos confiança nos manifests e nas políticas de proteção.

---

## 29. Primeira sincronização do Hosted Cluster existente

### 29.1. Criar a Application

```bash
oc apply -f argocd/hc-lab-01.yaml
```

### 29.2. Consultar o estado

```bash
oc get application hc-lab-01 \
  -n openshift-gitops
```

Consultar a estrutura:

```bash
oc get application hc-lab-01 \
  -n openshift-gitops \
  -o json | jq '.status'
```

Pela CLI do Argo CD, considerando uma sessão autenticada:

```bash
argocd app get openshift-gitops/hc-lab-01
```

### 29.3. Consultar diferenças

```bash
argocd app diff openshift-gitops/hc-lab-01
```

O objetivo é confirmar que a Application reconhece os recursos existentes e que nenhuma alteração inesperada será aplicada.

Verifique principalmente:

- Nome e namespace.
- Estratégia de publicação.
- Release Image.
- Configuração de storage.
- Número de réplicas.
- Chaves e Secrets referenciados.
- Configuração de rede.
- Identificadores de infraestrutura.

### 29.4. Sincronizar manualmente

Após revisar as diferenças:

```bash
argocd app sync openshift-gitops/hc-lab-01
```

Consultar novamente:

```bash
argocd app get openshift-gitops/hc-lab-01
```

Ou:

```bash
argocd app list
```

### 29.5. Validar a infraestrutura após a sincronização

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE"
```

```bash
oc get nodepool \
  -n "$HC_NAMESPACE"
```

```bash
oc get pods \
  -n "$HCP_NAMESPACE"
```

```bash
oc --kubeconfig="$HC_KUBECONFIG" \
  get nodes
```

O resultado desejado é que o cluster permaneça operacional durante a adoção.

---

## 30. Synced no Argo CD significa que o Hosted Cluster está saudável?

Essa é uma distinção essencial.

O Argo CD pode verificar se os objetos declarativos estão sincronizados com o repositório.

O HyperShift precisa reconciliar esses objetos e construir os componentes relacionados.

Considere o seguinte cenário:

```yaml
spec:
  replicas: 5
```

O Argo CD aplica o manifesto corretamente.

Porém, o ambiente possui capacidade física para apenas três VMs.

Podemos encontrar:

```text
Argo CD
  Sync Status: Synced

NodePool
  Desired replicas: 5
  Observed replicas: 3
```

```mermaid
flowchart TB
    GIT[Git<br/>replicas: 5]

    ARGO[Argo CD<br/>Synced]

    NP[NodePool<br/>spec.replicas: 5]

    CTRL[Controllers de infraestrutura]

    VM[Somente 3 VMs disponíveis]

    GIT --> ARGO
    ARGO --> NP
    NP --> CTRL
    CTRL --> VM

    style ARGO fill:#d4edda,stroke:#28a745,color:#000
    style VM fill:#fff3cd,stroke:#d39e00,color:#000
```

Além disso, a apresentação do estado de saúde de recursos customizados depende das verificações disponíveis na instância Argo CD.

Portanto, não utilize exclusivamente o estado `Synced` ou `Healthy` como critério de homologação do Hosted Cluster.

Sempre analise também:

- `HostedCluster.status`.
- `NodePool.status`.
- Condições dos recursos.
- Pods do control plane.
- Máquinas virtuais.
- Nodes registrados.
- ClusterOperators do Hosted Cluster.

---

## 31. Provisionando um novo Hosted Cluster diretamente pelo GitOps

Até aqui estudamos a adoção de um cluster existente.

Agora vamos considerar um segundo cenário.

Queremos criar o futuro `hc-dev-01` sem utilizar a execução imperativa de criação pela CLI.

### 31.1. Fluxo recomendado

```mermaid
flowchart TD
    A[Definir configuração do novo Hosted Cluster]

    B[Gerar manifests com hcp --render]

    C[Revisar HostedCluster e NodePool]

    D[Preparar namespace e Secrets]

    E[Validar manifests]

    F[Commit e Pull Request]

    G[Sincronizar Application Argo CD]

    H[HyperShift inicia reconciliação]

    I[Hosted Control Plane disponível]

    J[Workers KubeVirt provisionados]

    K[Homologação]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I --> J --> K
```

### 31.2. Preparar identidade

```bash
export HC_NAME="hc-dev-01"
```

```bash
export HC_NAMESPACE="tenant-hc-dev-01"
```

```bash
export HC_DIR="$HCP_HOME/clusters/$HC_NAME"
```

```bash
mkdir -p "$HC_DIR"/{manifests,auth,logs,ssh}
```

### 31.3. Renderizar o novo cluster

Repita o procedimento da seção 5 com os parâmetros desejados para o novo ambiente.

Não duplique integralmente o manifesto do `hc-lab-01` trocando apenas o nome.

Existem valores que precisam ser específicos do novo cluster.

- `metadata.name`.
- `metadata.namespace`.
- `infraID`.
- Referências a Secrets.
- Configuração de DNS.
- Redes.
- Identificação dos NodePools.
- Material de criptografia.
- Configuração de infraestrutura.

### 31.4. Preparar os Secrets

Como `--render` não inclui os Secrets por padrão, precisamos garantir que todos os recursos referenciados existam antes da criação do HostedCluster.

Para o Pull Secret, considerando que a referência tenha sido definida como `hc-dev-01-pull-secret`, podemos preparar o recurso fora do Git:

```bash
oc create secret generic hc-dev-01-pull-secret \
  -n tenant-hc-dev-01 \
  --from-file=.dockerconfigjson="$PULL_SECRET" \
  --type=kubernetes.io/dockerconfigjson
```

O namespace deve existir previamente.

Esse comando cria especificamente o Pull Secret. Ele não substitui outros Secrets eventualmente exigidos pelo manifesto renderizado.

Confira todas as referências e, quando necessário, compare com uma renderização privada utilizando `--render-sensitive`.

### 31.5. Validar o provisionamento declarativo

```bash
oc apply --dry-run=server \
  -f hostedcluster.yaml
```

```bash
oc apply --dry-run=server \
  -f nodepool.yaml
```

Considere que algumas validações podem depender de recursos ainda inexistentes, especialmente na criação inicial.

Em nosso primeiro provisionamento declarativo, recomendo separar as etapas de sincronização.

| Etapa | Recursos |
|---|---|
| 1 | Namespace administrativo |
| 2 | Secrets e dependências |
| 3 | HostedCluster |
| 4 | NodePool |
| 5 | Validação operacional |

As etapas podem ser implementadas inicialmente com revisões separadas no Git e sincronizações manuais.

Posteriormente, podemos avaliar automações de ordenação e dependências.

Não é necessário utilizar RHACM para esse modelo, pois o Argo CD estará aplicando os recursos diretamente na API do Management Cluster que já possui o MCE e o HyperShift.

---

## 32. Exemplo prático de Day 2 pelo GitOps

Considere que o `hc-lab-01` possui três workers e precisamos expandi-lo para quatro.

A alteração desejada é:

```diff
 apiVersion: hypershift.openshift.io/v1beta1
 kind: NodePool

 metadata:
   name: hc-lab-01
   namespace: tenant-hc-lab-01

 spec:
   clusterName: hc-lab-01
-  replicas: 3
+  replicas: 4
```

Após a revisão e aprovação do Pull Request, o Argo CD sincronizará o novo valor.

```mermaid
sequenceDiagram
    participant Admin as Administrador
    participant Git as Git
    participant Argo as Argo CD
    participant API as API Management
    participant HCP as HyperShift
    participant KV as KubeVirt

    Admin->>Git: Altera replicas de 3 para 4
    Git->>Argo: Nova configuração desejada
    Argo->>API: Atualiza NodePool
    API->>HCP: NodePool modificado
    HCP->>KV: Solicita novo worker
    KV->>KV: Provisiona nova VM
    HCP->>API: Atualiza condições do NodePool
```

### 32.1. Acompanhar a alteração

Management Cluster:

```bash
oc get nodepool \
  -n tenant-hc-lab-01 \
  -w
```

Virtualização:

```bash
oc get vm -A | grep hc-lab-01
```

Hosted Cluster:

```bash
oc --kubeconfig="$HOME/hcp-lab/clusters/hc-lab-01/auth/kubeconfig" \
  get nodes -w
```

Esse exemplo demonstra como administrar capacidade de forma declarativa.

O procedimento completo de expansão, redução e distribuição de NodePools será estudado na Aula 09.

---

## 33. Principais riscos do GitOps aplicado ao HyperShift

### 33.1. Exclusão acidental de um HostedCluster

Imagine que um administrador remova o arquivo:

```text
hosted-clusters/hc-prod-01/hostedcluster.yaml
```

Se a Application estiver configurada para remoção automática dos recursos ausentes no Git, poderá ser solicitada a exclusão do HostedCluster.

Isso pode iniciar operações de desprovisionamento com impacto sobre o control plane, credenciais, workers e dados.

Por esse motivo, recomendo manter a remoção automática desabilitada inicialmente e estabelecer um procedimento específico para descomissionamento.

### 33.2. Alteração simultânea de múltiplos clusters

Considere que vários ambientes utilizem o mesmo template de Release Image.

Uma alteração compartilhada pode solicitar upgrades simultâneos.

Isso pode provocar:

- Consumo elevado de CPU e memória.
- Provisionamento simultâneo de VMs.
- Aumento do consumo de storage.
- Sobrecarga de downloads de imagens.
- Indisponibilidade simultânea de aplicações.
- Dificuldade de identificação da causa de falhas.

Em produção, mantenha controle explícito sobre as versões de cada Hosted Cluster e NodePool.

### 33.3. Reconciliação de campos controlados por Operators

Uma configuração GitOps inadequada pode provocar divergências repetitivas quando o Operator modifica campos administrados por ele.

Antes de configurar regras amplas de `ignoreDifferences`, identifique:

- Qual campo está divergindo.
- Quem modifica esse campo.
- Se ele representa configuração desejada.
- Se a divergência afeta a infraestrutura.
- Se ainda precisa ser administrado pelo Git.

Evite ignorar indiscriminadamente o `spec` completo de um HostedCluster ou NodePool.

### 33.4. Git não substitui backup do Hosted Cluster

| Conteúdo | Git com manifests | Backup e recuperação |
|---|---|---|
| Configuração do HostedCluster | Sim | Conforme estratégia |
| Configuração do NodePool | Sim | Conforme estratégia |
| Estado interno do etcd | Não | Necessário |
| Credenciais sensíveis | Fora do Git convencional | Gestão segura necessária |
| Chaves de criptografia | Fora do Git convencional | Preservação necessária |
| Dados dos PVCs | Não | Backup de dados necessário |
| Estado das aplicações | Parcialmente declarativo | Depende da estratégia |

Esse assunto será aprofundado na Fase 7.

---

## 34. Troubleshooting do gerenciamento declarativo

### 34.1. Argo CD retorna Forbidden

Verificar:

```bash
oc get namespace "$HC_NAMESPACE" \
  --show-labels
```

```bash
oc auth can-i patch hostedclusters.hypershift.openshift.io \
  -n "$HC_NAMESPACE" \
  --as="system:serviceaccount:openshift-gitops:${ARGO_CONTROLLER_SA}"
```

Investigar:

- Label `managed-by`.
- ServiceAccount do Application Controller.
- Roles e RoleBindings.
- Restrições do AppProject.
- Destino da Application.

### 34.2. Argo CD permanece OutOfSync

Consultar:

```bash
argocd app diff openshift-gitops/hc-lab-01
```

Comparar com:

```bash
oc get hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE" \
  -o yaml
```

Investigar:

- Campos gerados automaticamente.
- Defaulting.
- Annotations adicionadas pelos Operators.
- Identificadores diferentes.
- Divergências no `spec`.
- Alterações administrativas realizadas diretamente no cluster.

### 34.3. HostedCluster sincronizado, mas não disponível

Verificar:

```bash
oc describe hostedcluster "$HC_NAME" \
  -n "$HC_NAMESPACE"
```

```bash
oc get events \
  -n "$HC_NAMESPACE" \
  --sort-by=.lastTimestamp
```

```bash
oc get pods -n hypershift
```

Possíveis causas:

- Secret referenciado inexistente.
- Release Image inválida.
- Storage indisponível.
- Problemas de publicação da API.
- Falha do HyperShift Operator.

### 34.4. NodePool sincronizado, mas VMs ausentes

Verificar:

```bash
oc describe nodepool "$NP_NAME" \
  -n "$HC_NAMESPACE"
```

```bash
oc get vm,vmi -A
```

```bash
oc get pvc -A | grep "$HC_NAME"
```

```bash
oc get datavolume -A | grep "$HC_NAME"
```

```bash
oc get nodes -l workload-profile=virtualization
```

Nesse cenário, o problema pode estar na camada de provisionamento da infraestrutura, mesmo que a sincronização do Argo CD tenha sido bem-sucedida.

### 34.5. API rejeita uma alteração

Exemplo de situações a investigar:

- Campo imutável.
- Valor não aceito pelo schema.
- Alteração de capabilities após a criação.
- Estrutura de plataforma incorreta.
- Versão incompatível.
- Estratégia de atualização inadequada.

Consultar:

```bash
oc apply --dry-run=server -f hostedcluster.yaml
```

```bash
oc apply --dry-run=server -f nodepool.yaml
```

```bash
oc explain hostedcluster.spec --recursive
```

```bash
oc explain nodepool.spec --recursive
```

A correção deve ser realizada na origem do manifesto e submetida novamente ao fluxo de revisão.

---

## 35. Checklist de preparação para GitOps

### HostedCluster

- [ ] Nome e namespace validados.
- [ ] `infraID` preservado quando existente.
- [ ] Release Image confirmada.
- [ ] Plataforma KubeVirt confirmada.
- [ ] Referência ao Pull Secret validada.
- [ ] Referências de criptografia preservadas.
- [ ] Storage do etcd validado.
- [ ] Configuração de networking revisada.
- [ ] Estratégias de publicação revisadas.
- [ ] Políticas de disponibilidade conferidas.
- [ ] Capabilities revisadas.

### NodePool

- [ ] Associação com o HostedCluster correta.
- [ ] Quantidade de réplicas validada.
- [ ] Arquitetura correta.
- [ ] CPU e memória conferidas.
- [ ] Disco raiz conferido.
- [ ] StorageClass preservada.
- [ ] Seletores de nodes físicos validados.
- [ ] Estratégia de atualização revisada.
- [ ] Versão compatível com o control plane.
- [ ] Configuração de multiqueue compatível com o MTU.

### Repositório Git

- [ ] Ausência de Pull Secrets reais.
- [ ] Ausência de credenciais administrativas.
- [ ] Ausência de chaves privadas.
- [ ] Ausência de chaves de criptografia.
- [ ] Ausência de campos `status`.
- [ ] Metadados gerados removidos.
- [ ] Labels e annotations intencionais preservadas.
- [ ] Manifests validados por dry-run.
- [ ] Diferenças revisadas.

### Argo CD

- [ ] Repositório cadastrado.
- [ ] Management Cluster configurado como destino.
- [ ] Namespace administrativo autorizado.
- [ ] RBAC validado.
- [ ] Application criada.
- [ ] Primeira sincronização manual.
- [ ] Prune automático desabilitado inicialmente.
- [ ] Estado do HostedCluster verificado após sincronização.
- [ ] Estado do NodePool verificado após sincronização.

---

## 36. O que precisamos dominar antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes perguntas.

1. Qual é a diferença entre o HostedCluster e o NodePool?

2. Por que não devemos administrar diretamente os recursos VirtualMachine gerados pelos NodePools?

3. Qual é a diferença entre `--render` e `--render-sensitive`?

4. Por que devemos preservar o `infraID` de um cluster existente?

5. Qual é a função de `spec.services` no HostedCluster?

6. Qual é a diferença entre o storage do etcd e o storage configurado no NodePool?

7. Como o HostedCluster referencia as credenciais armazenadas nos Secrets?

8. Por que a versão do NodePool não pode ultrapassar a versão do Hosted Control Plane?

9. Quais campos precisam ser removidos ou revisados antes de importar um manifesto para o Git?

10. Por que o destino da Application Argo CD deve ser o Management Cluster?

11. Como um Hosted Cluster pode estar sincronizado no Argo CD e continuar indisponível?

12. Quais riscos existem ao habilitar prune automático para recursos HyperShift?

13. Por que o repositório Git não substitui uma estratégia de backup e recuperação?

---

## 37. Evolução da nossa arquitetura

Com os conhecimentos adquiridos até esta aula, podemos estabelecer uma arquitetura de gerenciamento centralizado e declarativo.

```mermaid
flowchart TB
    ADMIN[Equipe de plataforma]

    GIT[GitHub]

    ARGO[OpenShift GitOps]

    subgraph MGMT[Management Cluster OCP 4.22]
        HO[HyperShift Operator]

        subgraph LAB[hc-lab-01]
            HC1[HostedCluster]
            NP1[NodePool]
            CP1[Hosted Control Plane]
        end

        subgraph PROD[hc-prod-01]
            HC2[HostedCluster]
            NP2[NodePools]
            CP2[Hosted Control Plane]
        end

        subgraph VIRT[OpenShift Virtualization]
            VM1[Workers LAB]
            VM2[Workers PROD]
        end

        HC1 --> HO
        HC2 --> HO

        HO --> CP1
        HO --> CP2

        NP1 --> VM1
        NP2 --> VM2
    end

    ADMIN --> GIT
    GIT --> ARGO

    ARGO --> HC1
    ARGO --> NP1

    ARGO --> HC2
    ARGO --> NP2
```

| Conhecimento | Situação |
|---|---|
| Pré-requisitos e compatibilidade | Estudado |
| Instalação do MCE e HyperShift | Estudado |
| DNS e MetalLB | Estudado |
| CLI hcp e credenciais | Estudado |
| Provisionamento imperativo | Estudado |
| Manifest HostedCluster | Estudado |
| Manifest NodePool | Estudado |
| Provisionamento declarativo | Estudado |
| Estratégia de GitOps | Estudado |
| Reconciliação detalhada do provisionamento | Próxima aula |

A execução e a homologação em uma infraestrutura real continuam necessárias para transformar esses conhecimentos em experiência operacional.

---

## 38. Próxima aula

Até aqui aprendemos a solicitar o provisionamento do Hosted Cluster e compreendemos os recursos que representam sua configuração desejada.

Agora precisamos acompanhar o que acontece internamente depois que esses recursos são criados.

Na próxima aula, estudaremos o fluxo completo de reconciliação, incluindo:

- Reconciliação do HostedCluster.
- Criação do HostedControlPlane.
- Inicialização do Control Plane Operator.
- Criação dos componentes de control plane.
- Reconciliação do NodePool.
- Participação do Cluster API.
- Recursos intermediários de infraestrutura KubeVirt.
- Provisionamento dos discos.
- Criação das VirtualMachines.
- Inicialização do RHCOS.
- Ignition e registro do kubelet.
- Transição do worker para Ready.
- Condições e eventos que permitem acompanhar cada etapa.

O objetivo será conseguir identificar exatamente em qual estágio um provisionamento está parado, evitando investigações aleatórias entre as diferentes camadas.

---

[↑ Voltar ao índice](#indice)

## Referências oficiais consultadas

### Red Hat OpenShift Container Platform 4.22 — Hosted Control Planes

1. [Installing the hosted control planes command-line interface](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-installing_the_hosted_control_planes_command_line_interface_intro)  
   Posicionamento da CLI `hcp` e recomendação de utilização de GitOps ou automação para operações de Day 2.

2. [Versioning for hosted control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hosted_control_planes_version_support_2)  
   API do HyperShift, HostedCluster, NodePool, versionamento e responsabilidades dos componentes.

3. [Creating a hosted cluster with the KubeVirt platform by using the CLI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_create_hc_cli)  
   Parâmetros de criação dos Hosted Clusters KubeVirt e recomendação de isolamento dos namespaces.

4. [Restoring an etcd snapshot on a hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-restoring_etcd_snapshot_hosted_cluster)  
   Exemplos de manifests HostedCluster e NodePool KubeVirt, utilização de `--render` e `--render-sensitive`, configuração de serviços, StorageClass do etcd e referências a Secrets de criptografia.

5. [Setting capabilities for a hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_cluster_capabilities_proc_2)  
   Configuração de capacidades opcionais e restrição de alterações após a criação do HostedCluster.

6. [Updating node pools in a hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_update_node_pools)  
   Configuração de `spec.release.image`, atualização dos NodePools e restrições de versionamento em relação ao control plane.

7. [Creating a NodePool object for the hosted cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/disconnected_environments-hcp_nodepool_hc)  
   Estrutura declarativa do NodePool, associação ao HostedCluster e arquitetura dos workers. Referência complementar de outra modalidade de implantação.

### Red Hat OpenShift Container Platform 4.22 — KubeVirt, storage e networking

8. [Prerequisites to deploy hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_prereqs)  
   Requisitos de storage, MTU, multiqueue, networking e infraestrutura do Management Cluster.

9. [Configuring KubeVirt VM root volume](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_virt_root_volume)  
   Configuração do volume raiz e seleção da StorageClass das máquinas virtuais.

10. [Scheduling KubeVirt VMs on a set of nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_sched_vms)  
    Restrição de placement das máquinas virtuais utilizando `--vm-node-selector`.

11. [Storage for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-hcp_virt_storage_2)  
    Relacionamento entre storage das VMs, etcd, StorageClass padrão e KubeVirt CSI.

12. [Configuring the default ingress and DNS for hosted control planes on OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_virt_ingress_dns)  
    Configuração padrão de DNS e Ingress dos Hosted Clusters KubeVirt.

13. [Attaching NVIDIA GPU devices by using the NodePool resource](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_virt_attach_nvidia_gpus_np_api)  
    Referência complementar da estrutura `spec.platform.kubevirt` no NodePool. O recurso de GPU descrito nessa seção possui classificação Technology Preview e não foi utilizado na configuração do laboratório.

### Red Hat OpenShift GitOps 1.23 — Documentação complementar

14. [Application delivery and management with Argo CD](https://docs.redhat.com/en/documentation/red_hat_openshift_gitops/1.23/deploy-gitops_deliver_and_manage_applications)  
    Gerenciamento declarativo de aplicações, sincronização de recursos e automação com Argo CD.

15. [Deploy resources to a different namespace](https://docs.redhat.com/en/documentation/red_hat_openshift_gitops/1.23/configure-gitops_deploy_resources_different_namespaces)  
    Configuração da label `argocd.argoproj.io/managed-by` para gerenciamento de namespaces adicionais.

16. [Default permissions of an Argo CD instance](https://docs.redhat.com/en/documentation/red_hat_openshift_gitops/1.23/deploy-gitops_default_permissions_of_an_argocd_instance)  
    Permissões padrão da instância Argo CD e possibilidades de restrição do acesso aos recursos.

17. [Synchronizing an application in the default mode by using the GitOps CLI](https://docs.redhat.com/en/documentation/red_hat_openshift_gitops/1.23/deploy-gitops_argocd_cli_synchronizing_an_application_in_default_mode)  
    Procedimento de sincronização manual utilizando a CLI `argocd`.

18. [Compatibility and support matrix](https://docs.redhat.com/en/documentation/red_hat_openshift_gitops/1.23/whats_new-compatibility_and_support_matrix)  
    Versões dos componentes distribuídos pelo Red Hat OpenShift GitOps 1.23 e respectivos níveis de suporte.

---

