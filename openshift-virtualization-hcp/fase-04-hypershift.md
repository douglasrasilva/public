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

**Pergunta sugerida para continuidade:**

> Vamos continuar a Fase 4, Aula 02. Explique passo a passo como instalar e configurar o Multicluster Engine 2.17 e o HyperShift Operator no Management Cluster OpenShift 4.22, considerando uma instalação independente do RHACM. Inclua instalação via console e CLI, canais suportados, Subscription, OperatorGroup, MultiClusterEngine, registro do local-cluster, habilitação do HyperShift, validação dos componentes, ConfigMap supported-versions e troubleshooting inicial. Utilize exclusivamente o MCP da Red Hat.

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

