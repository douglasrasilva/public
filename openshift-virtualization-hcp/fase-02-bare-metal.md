<a name="indice"></a>

# Fase 2 — Bare Metal e instalação do Management Cluster

[↑ Voltar ao índice geral](README.md)

## Objetivo

Compreender, planejar, instalar e administrar uma infraestrutura
OpenShift Container Platform Bare Metal preparada para executar
OpenShift Virtualization e hospedar múltiplos Hosted Clusters.

## Índice

- [Aula 01 — Requisitos de hardware e dimensionamento](#aula-01)
- [Aula 02 — Arquitetura e fluxo de instalação IPI Bare Metal](#aula-02)
- [Aula 03 — Arquitetura de rede, VLANs, bonds e MTU](#aula-03)
- [Aula 04 — DNS, DHCP, API VIP, Ingress VIP e Load Balancing](#aula-04)
- [Aula 05 — Elaboração do install-config.yaml](#aula-05)
- [Aula 06 — Preparação do provisioner e execução da instalação](#aula-06)
- [Aula 07 — Bare Metal Operator, Ironic e Machine API](#aula-07)
- [Aula 08 — Adição, remoção e substituição de servidores físicos](#aula-08)
- [Aula 09 — Failure Domains e alta disponibilidade](#aula-09)
- [Aula 10 — Troubleshooting da instalação e provisionamento](#aula-10)
- [Aula 11 — Validação pós-instalação e preparação para Virtualization](#aula-11)

---

<a name="aula-01"></a>

## Aula 1 — Requisitos de hardware e dimensionamento da infraestrutura para OpenShift Virtualization e Hosted Control Planes

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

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

<a name="aula-02"></a>

## Aula 2 — Arquitetura e fluxo de instalação IPI Bare Metal no OpenShift 4.22

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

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

<a name="aula-03"></a>

## Aula 3 — Arquitetura de rede para instalação IPI Bare Metal no OpenShift 4.22

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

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

<a name="aula-04"></a>

## Aula 4 — DNS, DHCP, API VIP, Ingress VIP e Load Balancing no IPI Bare Metal

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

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

<a name="aula-05"></a>

## Aula 5 — Elaboração do install-config.yaml para IPI Bare Metal com Redfish Virtual Media, IPs estáticos e bonds

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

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

<a name="aula-06"></a>

## Aula 6 — Preparação do provisioner RHEL 9.8 e execução da instalação IPI Bare Metal

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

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

<a name="aula-07"></a>

# Aula 7 — Bare Metal Operator, Ironic, BareMetalHost, Machine e MachineSet

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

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

<a name="aula-08"></a>

## Aula 08 — Adição, remoção e substituição de servidores físicos no Management Cluster

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

**Versão de referência:** OpenShift Container Platform 4.22 e OpenShift Virtualization 4.22.

---

### 1. Objetivos da aula

Na aula anterior, estudamos a arquitetura do Bare Metal Operator, Ironic, BareMetalHost, Machine e MachineSet.

Agora vamos aplicar esse conhecimento em procedimentos operacionais de administração da infraestrutura física.

Ao final desta aula, você deverá compreender como:

- Adicionar um servidor físico ao Management Cluster.
- Preparar um novo servidor com Redfish Virtual Media.
- Configurar IPs estáticos e bonds durante a expansão.
- Criar os Secrets necessários para o provisionamento.
- Criar recursos `BareMetalHost`.
- Expandir um MachineSet existente.
- Criar novos MachineSets.
- Selecionar qual servidor será removido.
- Remover permanentemente um worker.
- Substituir servidores físicos com defeito.
- Compreender as particularidades da substituição de control plane nodes.
- Avaliar os impactos dessas operações sobre o OpenShift Virtualization.

Os procedimentos serão apresentados considerando uma instalação IPI Bare Metal já concluída.

> **Importante:** os comandos de alteração e exclusão apresentados nesta aula podem executar operações reais de provisionamento, desligamento, remoção e limpeza de discos. Os exemplos não foram executados em infraestrutura física e precisam ser adaptados ao ambiente real.

---

### 2. Cenário de infraestrutura

Continuaremos utilizando o Management Cluster planejado nas aulas anteriores.

#### 2.1. Ambiente atual

| Componente | Configuração |
|---|---|
| Cluster | `mgmt-01.example.com` |
| OpenShift | 4.22 |
| Plataforma | Bare Metal IPI |
| Fabricante | Dell PowerEdge |
| Gerenciamento | Dell iDRAC |
| Provisionamento | Redfish Virtual Media |
| Provisioning Network | Disabled |
| Endereçamento IP | Estático |
| Bond | Active-backup |
| Control plane nodes | 3 |
| Worker nodes | 3 |

#### 2.2. Inventário atual

| Servidor | IP | iDRAC | Função |
|---|---|---|---|
| master-0 | 192.168.10.11 | 192.168.100.11 | Control plane |
| master-1 | 192.168.10.12 | 192.168.100.12 | Control plane |
| master-2 | 192.168.10.13 | 192.168.100.13 | Control plane |
| worker-0 | 192.168.10.31 | 192.168.100.31 | Compute |
| worker-1 | 192.168.10.32 | 192.168.100.32 | Compute |
| worker-2 | 192.168.10.33 | 192.168.100.33 | Compute |

#### 2.3. Expansão planejada

Nosso objetivo será adicionar três servidores físicos.

| Servidor | IP | iDRAC | Função |
|---|---|---|---|
| worker-3 | 192.168.10.34 | 192.168.100.34 | Compute |
| worker-4 | 192.168.10.35 | 192.168.100.35 | Compute |
| worker-5 | 192.168.10.36 | 192.168.100.36 | Compute |

Ao final, teremos:

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster OpenShift 4.22"]

        subgraph CP["Control Plane"]
            M0[master-0]
            M1[master-1]
            M2[master-2]
        end

        subgraph EXIST["Workers existentes"]
            W0[worker-0]
            W1[worker-1]
            W2[worker-2]
        end

        subgraph NEW["Novos Workers"]
            W3[worker-3]
            W4[worker-4]
            W5[worker-5]
        end
    end

    style W3 fill:#b7e4c7,color:#000
    style W4 fill:#b7e4c7,color:#000
    style W5 fill:#b7e4c7,color:#000
```

Esses servidores adicionais fornecerão capacidade para a futura implantação do OpenShift Virtualization.

---

### 3. Como funciona a expansão de um cluster IPI Bare Metal?

Uma das primeiras diferenças em relação ao VMware é compreender que aumentar a quantidade de replicas de um MachineSet não disponibiliza automaticamente novos equipamentos físicos.

Existem duas operações distintas.

| Operação | Resultado |
|---|---|
| Adicionar um BareMetalHost | Disponibilizar um servidor físico para gerenciamento |
| Expandir um MachineSet | Solicitar novas instâncias de infraestrutura |

Essas operações precisam ser coordenadas.

#### 3.1. Fluxo completo de expansão

```mermaid
flowchart TD

    A[Instalar servidor no rack]
    B[Configurar alimentação e cabeamento]
    C[Configurar iDRAC e Redfish]
    D[Configurar VLANs e switches]
    E[Preparar DNS e endereçamento]
    F[Criar Secret de rede]
    G[Criar Secret do BMC]
    H[Criar BareMetalHost]
    I[Registrar e inspecionar hardware]
    J[BareMetalHost available]
    K[Expandir MachineSet]
    L[Criar Machine]
    M[Associar Machine ao BareMetalHost]
    N[Provisionar RHCOS]
    O[Processar Ignition]
    P[Registrar kubelet]
    Q[Node Ready]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I
    I --> J --> K --> L --> M
    M --> N --> O --> P --> Q
```

#### 3.2. Precisamos executar novamente o instalador?

Para a expansão documentada de um cluster IPI Bare Metal existente, utilizamos os recursos de gerenciamento disponíveis no próprio cluster.

Não repetiremos o comando:

```bash
openshift-baremetal-install create cluster
```

Também não precisamos criar novamente uma Bootstrap VM para cada expansão.

O gerenciamento já foi transferido para os componentes Metal3 do Management Cluster.

O provisioner poderá continuar sendo utilizado como estação administrativa, executando comandos `oc` e armazenando os arquivos de configuração necessários.

---

### 4. Etapa 1 — Avaliar o estado atual do cluster

Antes de adicionar novos servidores, precisamos confirmar que a infraestrutura atual está saudável.

Expandir um ambiente que já apresenta falhas pode dificultar a identificação da origem dos problemas.

#### 4.1. Consultar os Cluster Operators

```bash
oc get clusteroperators
```

Concentre a análise inicialmente nos seguintes componentes:

```bash
oc get co baremetal machine-api machine-config network
```

Resultado esperado, de forma ilustrativa:

```text
NAME             AVAILABLE   PROGRESSING   DEGRADED
baremetal        True        False         False
machine-api      True        False         False
machine-config   True        False         False
network          True        False         False
```

#### 4.2. Consultar os servidores físicos

```bash
oc get bmh -n openshift-machine-api
```

Exemplo:

```text
NAME       STATE                   CONSUMER         ONLINE
master-0   externally provisioned  mgmt-master-0    true
master-1   externally provisioned  mgmt-master-1    true
master-2   externally provisioned  mgmt-master-2    true
worker-0   provisioned             worker-x7k2p     true
worker-1   provisioned             worker-r9m4q     true
worker-2   provisioned             worker-z8t5s     true
```

Verifique se existem hosts com erros ou operações de provisionamento pendentes.

#### 4.3. Consultar as Machines

```bash
oc get machines \
  -n openshift-machine-api \
  -o wide
```

Esperamos encontrar as Machines existentes em estado operacional.

#### 4.4. Consultar os MachineSets

```bash
oc get machinesets \
  -n openshift-machine-api
```

Exemplo do laboratório:

```text
NAME                    DESIRED   CURRENT   READY   AVAILABLE
mgmt-01-abc12-worker    3         3         3       3
```

Neste exemplo, temos um MachineSet com três workers.

> **Atenção:** o cluster real poderá possuir vários MachineSets. O exemplo oficial de expansão da Red Hat apresenta inclusive uma configuração com MachineSets separados. Sempre identifique a quantidade desejada do conjunto específico que será alterado.

#### 4.5. Consultar os Nodes

```bash
oc get nodes -o wide
```

Verifique se os servidores existentes estão em `Ready`.

#### 4.6. Consultar a configuração do MachineSet

```bash
oc get machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  -o yaml
```

Observe principalmente:

```yaml
spec:
  replicas: 3

  template:
    spec:
      providerSpec:
        value:
          kind: BareMetalMachineProviderSpec
```

Analise:

- Configuração de `hostSelector`.
- Imagem de provisionamento.
- Dados de inicialização.
- Labels associados aos nodes.
- Annotations de escalabilidade automática.

É importante compreender a configuração existente antes de expandi-la.

---

### 5. Etapa 2 — Preparação física do novo servidor

Começaremos adicionando somente o `worker-3`.

Após validar o procedimento completo, poderemos repetir a operação para os demais servidores.

#### 5.1. Inventário do novo equipamento

| Parâmetro | Valor |
|---|---|
| Hostname | `worker-3.mgmt-01.example.com` |
| Endereço IP | `192.168.10.34/24` |
| Gateway | `192.168.10.1` |
| DNS primário | `192.168.10.2` |
| DNS secundário | `192.168.10.3` |
| iDRAC | `192.168.100.34` |
| Interface primária | `eno1` |
| Interface secundária | `eno2` |
| Bond | `bond0` |
| Modo | `active-backup` |
| MTU | 1500 |
| Boot mode | UEFI |
| Boot MAC | `00:11:22:33:44:34` |

Os identificadores de hardware são ilustrativos.

#### 5.2. Preparação do equipamento

Antes de criar os recursos no OpenShift, confirme:

- Instalação física do servidor.
- Alimentação elétrica.
- Disponibilidade das fontes redundantes.
- Cabeamento das interfaces.
- Configuração das portas dos switches.
- Disponibilidade da VLAN.
- Configuração do iDRAC.
- Disponibilidade de Redfish Virtual Media.
- Identificação das interfaces de rede.
- Identificação do disco de instalação.
- Compatibilidade dos certificados.
- Ausência de dados que precisem ser preservados.

A documentação de expansão orienta desligar o novo servidor através do BMC e assegurar que ele esteja desligado antes do procedimento de registro apresentado.

O gerenciamento subsequente da energia será realizado pela infraestrutura Bare Metal.

#### 5.3. DNS direto e reverso

Registre o novo servidor.

Registro direto:

```text
worker-3.mgmt-01.example.com → 192.168.10.34
```

Registro reverso:

```text
192.168.10.34 → worker-3.mgmt-01.example.com
```

Como utilizamos IP estático, mantenha os registros PTR correspondentes ao hostname planejado.

#### 5.4. Verificar duplicidade de MAC address

Uma preocupação específica do provisionamento Bare Metal é a existência de endereços MAC duplicados no inventário.

Consulte:

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,BOOT_MAC:.spec.bootMACAddress'
```

Exemplo:

```text
HOST       BOOT_MAC
master-0   00:11:22:33:44:11
master-1   00:11:22:33:44:12
master-2   00:11:22:33:44:13
worker-0   00:11:22:33:44:31
worker-1   00:11:22:33:44:32
worker-2   00:11:22:33:44:33
```

A documentação da Red Hat alerta que o provisionamento pelo Ironic falhará quando o MAC de um equipamento existente corresponder ao MAC de outro host que está sendo adicionado.

Essa situação merece atenção especial durante a substituição de servidores ou reutilização de placas de rede.

---

### 6. Etapa 3 — Preparação dos recursos Kubernetes

Para adicionar um servidor com IP estático em nosso ambiente, criaremos três recursos principais.

| Recurso | Nome |
|---|---|
| Secret com configuração de rede | `worker-3-network-config-secret` |
| Secret com credenciais do iDRAC | `worker-3-bmc-secret` |
| BareMetalHost | `worker-3` |

A relação entre esses recursos será:

```mermaid
flowchart TB

    BMH[BareMetalHost worker-3]

    NET[Secret<br/>worker-3-network-config-secret]

    BMCSECRET[Secret<br/>worker-3-bmc-secret]

    BMO[Bare Metal Operator]
    IRONIC[Ironic]

    IDRAC[iDRAC 192.168.100.34]
    SERVER[Servidor worker-3]

    BMH -->|preprovisioningNetworkDataName| NET
    BMH -->|credentialsName| BMCSECRET

    BMO --> BMH
    BMO --> IRONIC

    IRONIC --> IDRAC
    IDRAC --> SERVER
```

#### 6.1. Correção importante em relação à aula anterior

Na aula anterior, estudamos o campo genérico `spec.networkData` do `BareMetalHost`.

Esse campo existe na API e possui finalidade relacionada à configuração de rede.

Entretanto, o procedimento específico de expansão de um cluster IPI Bare Metal com IP estático no OpenShift 4.22 utiliza:

```yaml
spec:
  preprovisioningNetworkDataName: worker-3-network-config-secret
```

O Secret associado contém:

```yaml
stringData:
  nmstate: |
    ...
```

Portanto, utilizaremos nesta aula o mecanismo apresentado no procedimento oficial específico de expansão Bare Metal.

Essa diferença é particularmente importante para garantir que a configuração de rede necessária esteja disponível durante o pré-provisionamento.

---

### 7. Etapa 4 — Criando o Secret de configuração de rede

No provisioner, organize os arquivos da expansão.

```bash
mkdir -p ~/baremetal-expansion/worker-3
```

```bash
cd ~/baremetal-expansion/worker-3
```

Crie o arquivo:

```bash
vim worker-3-network.yaml
```

#### 7.1. YAML do Secret NMState

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: worker-3-network-config-secret
  namespace: openshift-machine-api

type: Opaque

stringData:
  nmstate: |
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
            - ip: 192.168.10.34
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

O exemplo combina a estrutura de Secret de pré-provisionamento apresentada na documentação de expansão com a configuração de bond NMState estudada anteriormente.

#### 7.2. Entendendo os parâmetros específicos do Secret

```yaml
type: Opaque
```

Define o tipo de Secret utilizado para armazenar os dados.

```yaml
stringData:
  nmstate: |
```

O campo `nmstate` contém o documento YAML de configuração declarativa da rede.

Essa estrutura permite armazenar a configuração completa das interfaces do novo servidor, incluindo:

- Interfaces físicas.
- Bond.
- Endereço IP.
- Gateway.
- Servidores DNS.
- MTU.

#### 7.3. Diferença em relação à instalação inicial

Durante a instalação inicial, utilizamos:

```yaml
platform:
  baremetal:
    hosts:
      - name: worker-3
        networkConfig:
          interfaces:
            ...
```

Na expansão pós-instalação:

```yaml
kind: Secret

stringData:
  nmstate: |
    interfaces:
      ...
```

O estado desejado da rede é declarado utilizando NMState em ambos os casos.

O mecanismo pelo qual essa configuração é fornecida ao processo de provisionamento muda conforme o momento do ciclo de vida.

#### 7.4. Validar o NMState

Conforme estudado na aula 6, extraia a configuração interna do campo `nmstate` para um arquivo separado.

Exemplo:

```text
worker-3-nmstate.yaml
```

Execute:

```bash
nmstatectl gc worker-3-nmstate.yaml
```

O objetivo é verificar se a configuração NMState pode ser processada antes de iniciar o provisionamento físico.

Não utilize `nmstatectl apply` com essa configuração no provisioner.

---

### 8. Etapa 5 — Criando o Secret de credenciais do BMC

O BareMetalHost precisará de credenciais para que o Ironic consiga acessar o iDRAC.

A documentação apresenta um Secret do tipo `Opaque` contendo usuário e senha codificados em Base64.

#### 8.1. Estrutura do Secret

Crie:

```bash
vim worker-3-bmc.yaml
```

Conteúdo:

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: worker-3-bmc-secret
  namespace: openshift-machine-api

type: Opaque

data:
  username: "<USUARIO_EM_BASE64>"
  password: "<SENHA_EM_BASE64>"
```

Os valores deverão ser substituídos pelas credenciais correspondentes ao equipamento.

A documentação apresenta a seguinte forma de codificação:

```bash
echo -ne "<USUARIO>" | base64
```

```bash
echo -ne "<SENHA>" | base64
```

> **Segurança:** Base64 não protege o conteúdo das credenciais. Não armazene os Secrets reais em texto aberto no repositório GitHub utilizado para o material de estudo.

Como precaução operacional, restrinja o acesso ao arquivo local.

```bash
chmod 600 worker-3-bmc.yaml
```

#### 8.2. O que acontece se a senha do iDRAC for alterada?

O BareMetalHost mantém uma referência ao Secret que contém as credenciais.

Caso a senha seja modificada diretamente no iDRAC, a infraestrutura de gerenciamento precisará utilizar as credenciais correspondentes.

Uma divergência poderá resultar em falhas de registro, autenticação ou gerenciamento dos hosts.

Na aula anterior, estudamos os campos:

```yaml
status:
  goodCredentials:
    ...

  triedCredentials:
    ...
```

Esses campos auxiliam na investigação das credenciais que o BMO conseguiu validar e das credenciais utilizadas nas tentativas de acesso.

---

### 9. Etapa 6 — Criando o BareMetalHost

Com os Secrets preparados, podemos definir o novo servidor físico.

Crie:

```bash
vim worker-3-bmh.yaml
```

#### 9.1. YAML do BareMetalHost

```yaml
apiVersion: metal3.io/v1alpha1
kind: BareMetalHost

metadata:
  name: worker-3
  namespace: openshift-machine-api

  labels:
    hardware-profile: virtualization
    rack: rack-b

spec:
  online: true

  bootMode: UEFI

  bootMACAddress: "00:11:22:33:44:34"

  bmc:
    address: idrac-virtualmedia://192.168.100.34/redfish/v1/Systems/System.Embedded.1
    credentialsName: worker-3-bmc-secret
    disableCertificateVerification: false

  rootDeviceHints:
    wwnWithExtension: "<WWN_REAL_DO_DISCO>"

  preprovisioningNetworkDataName: worker-3-network-config-secret
```

Esse exemplo pressupõe que a infraestrutura de provisionamento esteja configurada para confiar no certificado utilizado pelo iDRAC.

A configuração de TLS foi mantida habilitada conforme o planejamento do laboratório. O procedimento oficial de expansão também apresenta exemplos com a validação desabilitada.

#### 9.2. Identificação física

```yaml
bootMACAddress: "00:11:22:33:44:34"
```

Identifica a interface física de provisionamento.

Não utilize um MAC fictício ou duplicado em uma instalação real.

#### 9.3. Credenciais

```yaml
credentialsName: worker-3-bmc-secret
```

Referencia o Secret criado anteriormente.

#### 9.4. Configuração da rede de pré-provisionamento

```yaml
preprovisioningNetworkDataName: worker-3-network-config-secret
```

Referencia o Secret que contém a configuração NMState do equipamento.

No nosso cenário, essa configuração é necessária para fornecer conectividade sem depender de DHCP.

#### 9.5. Seleção do disco

```yaml
rootDeviceHints:
  wwnWithExtension: "<WWN_REAL_DO_DISCO>"
```

Utilizaremos o identificador do disco planejado para receber o RHCOS.

Antes da criação do recurso, confirme o inventário dos discos e os dados existentes.

#### 9.6. Labels de identificação

```yaml
labels:
  hardware-profile: virtualization
  rack: rack-b
```

Esses labels são exemplos de organização administrativa do inventário.

A atribuição de um label ao BareMetalHost, isoladamente, não constitui uma política completa de distribuição dos workloads ou de alta disponibilidade.

Esse assunto será aprofundado na próxima aula.

---

### 10. Etapa 7 — Registrando e inspecionando o servidor físico

Agora criaremos os três recursos.

#### 10.1. Criar o Secret de rede

```bash
oc create -f worker-3-network.yaml
```

Resultado esperado:

```text
secret/worker-3-network-config-secret created
```

#### 10.2. Criar o Secret do BMC

```bash
oc create -f worker-3-bmc.yaml
```

Resultado esperado:

```text
secret/worker-3-bmc-secret created
```

#### 10.3. Criar o BareMetalHost

```bash
oc create -f worker-3-bmh.yaml
```

Resultado esperado:

```text
baremetalhost.metal3.io/worker-3 created
```

A partir desse momento, o Bare Metal Operator passa a reconciliar o novo recurso.

> **Atenção:** a criação do BareMetalHost pode desencadear operações físicas no equipamento, incluindo gerenciamento de energia e inspeção de hardware.

#### 10.4. Acompanhar o registro

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -w
```

Possíveis estados observados durante o processo:

```text
NAME       STATE          CONSUMER   ONLINE   ERROR
worker-3   registering               true
worker-3   inspecting                true
worker-3   available                 true
```

A sequência pode apresentar outros estados intermediários.

#### 10.5. O que acontece internamente?

```mermaid
sequenceDiagram

    participant ADM as Administrador
    participant API as Kubernetes API
    participant BMO as Bare Metal Operator
    participant I as Ironic
    participant B as Dell iDRAC
    participant H as Servidor físico

    ADM->>API: Criar Secrets e BareMetalHost

    BMO->>API: Observar novo BareMetalHost

    BMO->>I: Solicitar registro do equipamento

    I->>B: Validar comunicação e credenciais

    B-->>I: Informações de gerenciamento

    I->>B: Solicitar inicialização para inspeção

    B->>H: Inicializar servidor

    H-->>I: Informações de hardware

    I-->>BMO: Resultado da inspeção

    BMO->>API: Atualizar status do BareMetalHost
```

#### 10.6. Validar o estado available

```bash
oc get bmh worker-3 \
  -n openshift-machine-api
```

Resultado esperado:

```text
NAME       STATE       CONSUMER   ONLINE   ERROR
worker-3   available              true
```

Nesse momento:

- O servidor foi registrado.
- A infraestrutura de gerenciamento conseguiu avançar no processo de inspeção.
- O equipamento está disponível para provisionamento.
- Ainda não existe necessariamente uma Machine associada.
- O servidor ainda não é um worker operacional do Kubernetes.

#### 10.7. Conferir o inventário

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o json | jq '.status.hardware'
```

Compare as informações obtidas com o inventário esperado.

Verifique:

- CPU.
- Memória.
- Interfaces físicas.
- MAC addresses.
- Dispositivos de armazenamento.
- Informações de firmware.

Essa é uma oportunidade de identificar divergências antes da instalação do RHCOS.

> **Observação:** quando ocorrem falhas de registro, inspeção, limpeza ou outras operações do Ironic, a documentação informa que o BMO continuará tentando realizar a instalação. Investigue o erro recorrente antes de recriar recursos indiscriminadamente.

---

### 11. Etapa 8 — Expandindo um MachineSet existente

Agora temos um novo servidor físico disponível.

#### 11.1. Estado antes da expansão

```mermaid
flowchart TB

    MS["MachineSet<br/>replicas: 3"]

    MA[Machine A]
    MB[Machine B]
    MC[Machine C]

    H0[worker-0<br/>provisioned]
    H1[worker-1<br/>provisioned]
    H2[worker-2<br/>provisioned]
    H3[worker-3<br/>available]

    MS --> MA
    MS --> MB
    MS --> MC

    MA --> H0
    MB --> H1
    MC --> H2

    style H3 fill:#ffe69c,color:#000
```

O `worker-3` existe no inventário físico, mas ainda não está sendo utilizado.

#### 11.2. Identificar o MachineSet responsável

```bash
oc get machinesets \
  -n openshift-machine-api
```

Resultado do exemplo:

```text
NAME                    DESIRED   CURRENT   READY   AVAILABLE
mgmt-01-abc12-worker    3         3         3       3
```

#### 11.3. Aumentar a quantidade de replicas

```bash
oc scale machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  --replicas=4
```

Resultado esperado:

```text
machineset.machine.openshift.io/mgmt-01-abc12-worker scaled
```

O comando altera a quantidade desejada de Machines naquele MachineSet.

#### 11.4. O que significa `--replicas=4`?

Significa que o MachineSet selecionado deverá manter quatro Machines.

Não significa adicionar quatro novas Machines.

| Estado anterior | Estado desejado | Alteração |
|---|---|---|
| 3 | 4 | Adicionar 1 |
| 4 | 6 | Adicionar 2 |
| 6 | 5 | Remover 1 |
| 5 | 3 | Remover 2 |

Se o cluster possuir vários MachineSets, o cálculo deve ser realizado individualmente.

#### 11.5. Reconciliação após o scale-up

```mermaid
sequenceDiagram

    participant A as Administrador
    participant MS as MachineSet Controller
    participant MC as Machine Controller
    participant BMO as Bare Metal Operator
    participant I as Ironic
    participant H as worker-3
    participant K as Kubernetes API

    A->>MS: replicas 3 → 4

    MS->>MC: Criar nova Machine

    MC->>BMO: Associar host elegível

    BMO->>I: Solicitar provisionamento

    I->>H: Inicializar ambiente de instalação

    I->>H: Instalar RHCOS

    H->>H: Inicializar e processar Ignition

    H->>K: Solicitar registro do kubelet

    K-->>MC: Node registrado

    MC->>MC: Atualizar status.nodeRef
```

O diagrama resume as responsabilidades funcionais dos controllers e serviços envolvidos.

No exemplo, consideramos que o `worker-3` é o único host disponível e compatível.

Quando existem vários equipamentos elegíveis, o simples aumento de replicas não garante a escolha de um equipamento específico.

---

### 12. Etapa 9 — Acompanhando o provisionamento

Durante a expansão, recomendo acompanhar quatro recursos em sessões separadas.

#### 12.1. Terminal 1 — MachineSet

```bash
oc get machinesets \
  -n openshift-machine-api \
  -w
```

Exemplo de evolução:

```text
DESIRED   CURRENT   READY   AVAILABLE
4         3         3       3
4         4         3       3
4         4         4       4
```

#### 12.2. Terminal 2 — Machine

```bash
oc get machines \
  -n openshift-machine-api \
  -w
```

Exemplo:

```text
NAME                          PHASE
mgmt-01-abc12-worker-p4x7k    Provisioning
mgmt-01-abc12-worker-p4x7k    Provisioned
mgmt-01-abc12-worker-p4x7k    Running
```

#### 12.3. Terminal 3 — BareMetalHost

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -w
```

Exemplo:

```text
NAME       STATE          CONSUMER
worker-3   available
worker-3   preparing      mgmt-01-abc12-worker-p4x7k
worker-3   provisioning   mgmt-01-abc12-worker-p4x7k
worker-3   provisioned    mgmt-01-abc12-worker-p4x7k
```

A documentação informa que o provisionamento pode levar **30 minutos ou mais**.

Esse tempo deve ser considerado no planejamento de expansão e manutenção.

#### 12.4. Terminal 4 — Nodes

```bash
oc get nodes -w
```

Exemplo:

```text
NAME                              STATUS
worker-3.mgmt-01.example.com      NotReady
worker-3.mgmt-01.example.com      Ready
```

#### 12.5. Correlação dos estados

| MachineSet | Machine | BareMetalHost | Node |
|---|---|---|---|
| 4 desejadas | Provisioning | available | Ausente |
| 4 desejadas | Provisioning | preparing | Ausente |
| 4 desejadas | Provisioning | provisioning | Ausente |
| 4 desejadas | Provisioned | provisioned | Ausente ou registrando |
| 4 desejadas | Running | provisioned | Registrado |
| 4 disponíveis | Running | provisioned | Ready |

Essa tabela apresenta uma evolução conceitual. Os controllers operam de maneira assíncrona, portanto as transições não precisam aparecer exatamente nessa ordem durante cada consulta.

---

### 13. Etapa 10 — Validando o novo worker

Após o provisionamento, precisamos confirmar mais do que a presença do servidor na listagem de nodes.

#### 13.1. Verificar o Node

```bash
oc get node worker-3.mgmt-01.example.com \
  -o wide
```

Resultado esperado:

```text
NAME                            STATUS   ROLES    INTERNAL-IP
worker-3.mgmt-01.example.com    Ready    worker   192.168.10.34
```

#### 13.2. Verificar o consumidor do BareMetalHost

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o jsonpath='{.spec.consumerRef.name}{"\n"}'
```

Exemplo:

```text
mgmt-01-abc12-worker-p4x7k
```

#### 13.3. Verificar o Node associado à Machine

```bash
oc get machine mgmt-01-abc12-worker-p4x7k \
  -n openshift-machine-api \
  -o jsonpath='{.status.nodeRef.name}{"\n"}'
```

Resultado esperado:

```text
worker-3.mgmt-01.example.com
```

#### 13.4. Consultar o kubelet

Caso seja necessária uma investigação diretamente no servidor, a documentação de expansão apresenta a verificação dos logs do kubelet.

```bash
ssh core@192.168.10.34
```

No servidor:

```bash
sudo journalctl -fu kubelet
```

Essa verificação será especialmente útil quando o BareMetalHost estiver provisionado, mas o Node ainda não aparecer no cluster.

#### 13.5. Critérios de aceite

- [ ] BareMetalHost em `provisioned`.
- [ ] Estado de energia coerente.
- [ ] Ausência de erros de gerenciamento.
- [ ] Machine em `Running`.
- [ ] `status.nodeRef` preenchido.
- [ ] Node em `Ready`.
- [ ] Endereço IP correto.
- [ ] Configuração do bond correspondente ao planejamento.
- [ ] MachineSet com quantidade esperada.
- [ ] Cluster Operators estabilizados.

---

### 14. Expandindo de quatro para seis workers

Depois de validar o `worker-3`, repetiremos a preparação para os seguintes servidores:

```text
worker-4
worker-5
```

Cada servidor deverá possuir:

- Secret de credenciais próprio.
- Secret de configuração de rede próprio.
- BareMetalHost próprio.
- IP exclusivo.
- MAC address exclusivo.
- Identificador correto do disco.

#### 14.1. Estado antes da expansão

```bash
oc get bmh -n openshift-machine-api
```

Exemplo:

```text
NAME       STATE          CONSUMER
worker-0   provisioned    Machine-A
worker-1   provisioned    Machine-B
worker-2   provisioned    Machine-C
worker-3   provisioned    Machine-D
worker-4   available
worker-5   available
```

#### 14.2. Expansão simultânea

Considerando que o MachineSet atual possui quatro replicas:

```bash
oc scale machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  --replicas=6
```

#### 14.3. Expansão gradual

Para o nosso primeiro laboratório, recomendo realizar a expansão de maneira gradual.

Primeiro:

```bash
oc scale machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  --replicas=5
```

Após a conclusão e validação:

```bash
oc scale machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  --replicas=6
```

Essa é uma recomendação operacional para facilitar o aprendizado, a observação das etapas e o diagnóstico de eventuais falhas.

O BMO também possui o estado operacional `delayed`, utilizado quando o provisionamento é adiado para limitar operações simultâneas.

---

### 15. Quando expandir um MachineSet existente e quando criar outro?

Esse é um ponto importante para o planejamento da nossa infraestrutura de virtualização.

Imagine que o ambiente possua diferentes tipos de servidores.

| Grupo | CPU | Memória | Finalidade |
|---|---:|---:|---|
| Grupo A | 32 CPUs | 256 GiB | Infraestrutura |
| Grupo B | 64 CPUs | 512 GiB | Virtualização |
| Grupo C | 96 CPUs | 1 TiB | Virtualização de alta capacidade |

Podemos considerar a organização da infraestrutura em diferentes MachineSets.

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        MS1[MachineSet Infra]
        MS2[MachineSet Virtualization]
        MS3[MachineSet High Memory]

        MS1 --> I1[infra-0]
        MS1 --> I2[infra-1]
        MS1 --> I3[infra-2]

        MS2 --> W1[virt-0]
        MS2 --> W2[virt-1]
        MS2 --> W3[virt-2]

        MS3 --> H1[highmem-0]
        MS3 --> H2[highmem-1]
    end
```

Essa organização é uma proposta de arquitetura para estudo.

Sua implementação exige planejamento dos critérios de seleção física e da distribuição dos workloads.

#### 15.1. Quando expandir um MachineSet existente?

Quando os novos servidores deverão utilizar configurações equivalentes às máquinas já gerenciadas pelo conjunto.

Exemplos:

- Mesma função.
- Mesmo padrão de inicialização.
- Mesmos labels de Node.
- Mesmas características relevantes de provisionamento.
- Mesmos critérios de seleção de hardware.

#### 15.2. Quando considerar um novo MachineSet?

Quando precisarmos separar conjuntos de máquinas que possuam configurações ou finalidades diferentes.

Exemplos:

- Workers dedicados à virtualização.
- Infra nodes.
- Equipamentos com perfis de hardware distintos.
- Grupos com políticas independentes de capacidade.

O MachineSet organiza o gerenciamento das Machines. A garantia de isolamento físico e distribuição entre racks exige controles adicionais, que estudaremos na próxima aula.

---

### 16. Criando um novo MachineSet Bare Metal

A documentação do OpenShift 4.22 fornece um exemplo específico de MachineSet para Bare Metal.

#### 16.1. Identificar o Infrastructure ID

```bash
oc get infrastructure cluster \
  -o jsonpath='{.status.infrastructureName}{"\n"}'
```

Exemplo:

```text
mgmt-01-abc12
```

#### 16.2. Inspecionar o providerSpec existente

```bash
oc get machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  -o json | jq '.spec.template.spec.providerSpec'
```

Essa consulta permite identificar as características reais do mecanismo de provisionamento utilizado pelo cluster.

#### 16.3. Exemplo estrutural de novo MachineSet

```yaml
apiVersion: machine.openshift.io/v1beta1
kind: MachineSet

metadata:
  name: mgmt-01-abc12-virtualization
  namespace: openshift-machine-api

  labels:
    machine.openshift.io/cluster-api-cluster: mgmt-01-abc12

spec:
  replicas: 0

  selector:
    matchLabels:
      machine.openshift.io/cluster-api-cluster: mgmt-01-abc12
      machine.openshift.io/cluster-api-machineset: mgmt-01-abc12-virtualization

  template:
    metadata:
      labels:
        machine.openshift.io/cluster-api-cluster: mgmt-01-abc12
        machine.openshift.io/cluster-api-machine-role: worker
        machine.openshift.io/cluster-api-machine-type: worker
        machine.openshift.io/cluster-api-machineset: mgmt-01-abc12-virtualization

    spec:
      metadata:
        labels:
          node-role.kubernetes.io/worker: ""
          workload-profile: virtualization

      providerSpec:
        value:
          apiVersion: baremetal.cluster.k8s.io/v1alpha1
          kind: BareMetalMachineProviderSpec

          hostSelector: {}

          image:
            url: "<URL_REAL_DA_IMAGEM_RHCOS>"
            checksum: "<URL_REAL_DO_CHECKSUM>"

          userData:
            name: worker-user-data-managed
```

O valor inicial de zero replicas é uma escolha didática para permitir a revisão do novo conjunto antes de solicitar capacidade.

#### 16.4. Atenção ao `hostSelector`

O exemplo oficial apresenta:

```yaml
hostSelector: {}
```

Entretanto, um seletor vazio não expressa uma exigência de utilização exclusiva dos servidores que receberam o label:

```yaml
hardware-profile: virtualization
```

Portanto, o exemplo estrutural acima ainda não implementa segregação de hardware.

Também não devemos utilizar URLs genéricas de imagem ou copiar endereços de um exemplo que pressupõe uma Provisioning Network diferente da nossa.

> **Limitação documental:** o exemplo recuperado para MachineSet Bare Metal apresenta `hostSelector` vazio e referências de imagem que precisam ser ajustadas ao ambiente. Ele não demonstra uma configuração completa de seleção exclusiva por rack ou perfil de hardware para a topologia específica do laboratório. Por esse motivo, esse YAML não deve ser tratado como manifesto pronto para produção.

---

### 17. Escalabilidade automática baseada no inventário físico

O OpenShift 4.22 possui uma funcionalidade que permite ajustar automaticamente a quantidade de Machines de acordo com a disponibilidade de BareMetalHosts.

A configuração utiliza:

```yaml
metal3.io/autoscale-to-hosts: "true"
```

#### 17.1. Habilitar a funcionalidade

Exemplo:

```bash
oc annotate machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  'metal3.io/autoscale-to-hosts=true'
```

Após habilitada, a quantidade de Machines poderá ser ajustada de acordo com o inventário de hosts aplicáveis.

#### 17.2. Comparação dos mecanismos

| Mecanismo | Origem da demanda |
|---|---|
| Scale manual | Administrador |
| `autoscale-to-hosts` | Disponibilidade de hosts físicos |
| Cluster Autoscaler | Necessidade de capacidade do cluster |

#### 17.3. Impacto na administração

Considere que a equipe de infraestrutura esteja preparando servidores de contingência.

Se esses equipamentos forem registrados como BareMetalHosts disponíveis e estiverem dentro dos critérios do mecanismo automático, eles poderão participar do processo de expansão.

Isso precisa ser considerado quando a estratégia da organização for manter servidores físicos disponíveis como reserva operacional.

A documentação também informa que um BareMetalHost utilizado para criar uma Machine pode continuar sendo contabilizado pelo MachineSet original mesmo após determinadas mudanças de labels ou seletores.

Para o nosso ambiente, manteremos inicialmente a expansão manual.

---

### 18. Removendo um servidor físico do Management Cluster

Agora estudaremos o caminho inverso.

Imagine que precisamos remover o equipamento `worker-2`.

Possíveis motivos:

- Desativação definitiva.
- Substituição por equipamento mais moderno.
- Devolução ao fornecedor.
- Redução da infraestrutura.
- Problema físico recorrente.
- Transferência para outro ambiente.

Antes de realizar qualquer operação, precisamos distinguir três objetivos.

| Objetivo | Operação apropriada |
|---|---|
| Manutenção temporária | Evacuação e manutenção do Node |
| Desprovisionamento | Remover a capacidade de computação associada ao servidor |
| Retirada definitiva | Desprovisionar e retirar o equipamento do inventário gerenciado |

Essas operações possuem consequências diferentes.

---

### 19. Etapa 1 da remoção — Identificar todas as associações

Considere:

```text
Node:
worker-2.mgmt-01.example.com
```

#### 19.1. Identificar a Machine

```bash
oc get machines \
  -n openshift-machine-api \
  -o custom-columns='MACHINE:.metadata.name,NODE:.status.nodeRef.name,PHASE:.status.phase'
```

Exemplo:

```text
MACHINE                       NODE
mgmt-01-abc12-worker-x7k2p    worker-0.mgmt-01.example.com
mgmt-01-abc12-worker-r9m4q    worker-1.mgmt-01.example.com
mgmt-01-abc12-worker-z8t5s    worker-2.mgmt-01.example.com
```

#### 19.2. Identificar o BareMetalHost

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,CONSUMER:.spec.consumerRef.name,BMC:.spec.bmc.address'
```

Confirme a associação:

```text
BareMetalHost: worker-2
Machine:       mgmt-01-abc12-worker-z8t5s
Node:          worker-2.mgmt-01.example.com
BMC:           192.168.100.33
```

#### 19.3. Identificar o MachineSet

```bash
oc get machine mgmt-01-abc12-worker-z8t5s \
  -n openshift-machine-api \
  -o json | jq '.metadata.labels'
```

Identifique o label:

```yaml
machine.openshift.io/cluster-api-machineset: mgmt-01-abc12-worker
```

#### 19.4. Mapeamento final

```mermaid
flowchart LR

    MS[MachineSet<br/>mgmt-01-abc12-worker]
    M[Machine<br/>worker-z8t5s]
    BMH[BareMetalHost<br/>worker-2]
    BMC[iDRAC<br/>192.168.100.33]
    N[Node<br/>worker-2]

    MS --> M
    BMH -->|consumerRef| M
    M -->|nodeRef| N
    BMH --> BMC
```

Antes de uma remoção física, esse mapeamento deve ser confrontado com o inventário do datacenter.

---

### 20. Etapa 2 da remoção — Avaliar os workloads existentes

Consulte os Pods executados no servidor.

```bash
oc get pods -A \
  --field-selector spec.nodeName=worker-2.mgmt-01.example.com \
  -o wide
```

Avalie:

- Aplicações.
- Routers.
- Componentes de monitoramento.
- Componentes de infraestrutura.
- Workloads com armazenamento local.
- DaemonSets.
- Pods não gerenciados.
- PodDisruptionBudgets.
- Máquinas virtuais, quando o OpenShift Virtualization estiver instalado.

#### 20.1. Impacto no OpenShift Virtualization

Em nossa arquitetura futura, também precisaremos identificar as instâncias de máquinas virtuais executadas naquele servidor.

```bash
oc get vmi -A -o wide
```

Exemplo ilustrativo:

```text
NAMESPACE    NAME                 NODE
clusters-a   hosted-a-worker-0    worker-2
clusters-b   hosted-b-worker-1    worker-2
clusters-c   hosted-c-worker-2    worker-2
```

Antes de remover esse equipamento, será necessário avaliar o comportamento de evacuação dessas VMs.

A documentação do OpenShift Virtualization 4.22 apresenta estratégias como:

| Estratégia | Comportamento relevante |
|---|---|
| `LiveMigrate` | Solicita migração ao vivo durante a evacuação |
| `LiveMigrateIfPossible` | Tenta utilizar migração quando possível |
| `None` | Não solicita migração ao vivo por essa estratégia |

VMs que não podem ser migradas e possuem uma estratégia que exige migração podem bloquear o processo de evacuação.

> **Alerta de produção:** um worker físico pode hospedar VMs pertencentes a vários Hosted Clusters. A retirada desse equipamento deve considerar a capacidade remanescente, a estratégia de eviction e a disponibilidade de cada cluster dependente.

A configuração detalhada de Live Migration será abordada na Fase 3.

---

### 21. Etapa 3 da remoção — Colocar o servidor em manutenção

A documentação de gerenciamento Bare Metal disponibiliza a opção de manutenção através do console web.

Navegue até:

```text
Compute
└── Bare Metal Hosts
    └── worker-2
        └── Actions
            └── Maintenance
```

O procedimento de manutenção impede novos agendamentos e promove a movimentação dos workloads gerenciados.

Também podemos impedir novos agendamentos utilizando:

```bash
oc adm cordon worker-2.mgmt-01.example.com
```

A operação de drain deverá considerar as características dos workloads executados no equipamento.

Exemplo de operação convencional:

```bash
oc adm drain worker-2.mgmt-01.example.com \
  --ignore-daemonsets
```

A utilização de parâmetros adicionais deve ser avaliada de acordo com os workloads e as políticas de disponibilidade.

Não adote automaticamente opções que forcem exclusões ou permitam perda de dados locais.

#### 21.1. Por que realizar essa preparação se o Machine Controller também executa drain?

A documentação de escalabilidade manual informa que, por padrão, o Machine Controller tenta realizar o drain do Node associado durante a remoção da Machine.

O processo continua tentando até obter sucesso.

Uma preparação administrativa antecipada permite identificar problemas antes de iniciar o desprovisionamento da infraestrutura física.

Exemplos:

- PodDisruptionBudget impedindo evacuação.
- Falta de capacidade nos demais nodes.
- Aplicação sem réplicas suficientes.
- VM não migrável.
- Dependência de armazenamento local.

Quando o drain não consegue concluir, o Machine Controller também poderá ficar impedido de prosseguir com a remoção da Machine.

---

### 22. Etapa 4 da remoção — Selecionar a Machine correta

Esse é um dos pontos mais importantes da aula.

Considere que temos seis workers e desejamos remover especificamente o `worker-2`.

Se executarmos diretamente:

```bash
oc scale machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  --replicas=5
```

O MachineSet precisará selecionar uma Machine para remoção.

Como ele determinará qual equipamento será retirado?

#### 22.1. Delete Policy

O OpenShift 4.22 apresenta três políticas de seleção.

| Delete Policy | Critério |
|---|---|
| `Random` | Seleção aleatória |
| `Newest` | Prioriza as Machines mais recentes |
| `Oldest` | Prioriza as Machines mais antigas |

A política padrão documentada é:

```yaml
deletePolicy: Random
```

Portanto, reduzir simplesmente a quantidade de replicas pode resultar na remoção de outro servidor.

#### 22.2. Priorizar uma Machine específica

Para indicar a Machine que desejamos remover, a documentação orienta utilizar a annotation:

```yaml
machine.openshift.io/delete-machine: "true"
```

Aplicação:

```bash
oc annotate \
  machines.machine.openshift.io/mgmt-01-abc12-worker-z8t5s \
  -n openshift-machine-api \
  machine.openshift.io/delete-machine="true"
```

Essa annotation prioriza a Machine indicada durante a redução do MachineSet, independentemente da política de exclusão configurada.

#### 22.3. Confirmar a annotation

```bash
oc get machine mgmt-01-abc12-worker-z8t5s \
  -n openshift-machine-api \
  -o json | jq '.metadata.annotations'
```

Resultado esperado:

```json
{
  "machine.openshift.io/delete-machine": "true"
}
```

Verifique também se outras Machines possuem a mesma annotation, pois isso poderá tornar a seleção diferente do planejado.

---

### 23. Etapa 5 da remoção — Reduzir o MachineSet

Considerando que o MachineSet possui seis replicas e que a Machine desejada foi priorizada:

```bash
oc scale machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  --replicas=5
```

#### 23.1. Fluxo de reconciliação

```mermaid
sequenceDiagram

    participant ADM as Administrador
    participant MS as MachineSet Controller
    participant MC as Machine Controller
    participant BMO as Bare Metal Operator
    participant I as Ironic
    participant H as Servidor físico

    ADM->>MC: Priorizar Machine para remoção

    ADM->>MS: Reduzir replicas de 6 para 5

    MS->>MC: Solicitar exclusão da Machine selecionada

    MC->>MC: Processar drain e ciclo de exclusão

    MC->>BMO: Remover infraestrutura associada

    BMO->>I: Solicitar desprovisionamento aplicável

    I->>H: Executar operações físicas

    I-->>BMO: Informar conclusão

    MC->>MC: Concluir remoção dos recursos
```

Esse fluxo é uma representação funcional simplificada. As operações efetivas dependem da configuração do host e das condições do ciclo de vida.

#### 23.2. Acompanhar a Machine

```bash
oc get machines \
  -n openshift-machine-api \
  -w
```

A Machine poderá entrar em:

```text
Deleting
```

#### 23.3. Acompanhar o BareMetalHost

```bash
oc get bmh worker-2 \
  -n openshift-machine-api \
  -w
```

Em um host cujo provisionamento é gerenciado pelo Metal3, o fluxo poderá incluir:

```text
provisioned
deprovisioning
available
```

#### 23.4. Acompanhar o Node

```bash
oc get nodes -w
```

Ao final, confirme a remoção do Node correspondente.

#### 23.5. Validar a nova quantidade

```bash
oc get machinesets \
  -n openshift-machine-api
```

Resultado esperado:

```text
NAME                    DESIRED   CURRENT   READY   AVAILABLE
mgmt-01-abc12-worker    5         5         5       5
```

> **Cuidado:** a documentação orienta não reduzir o conjunto dos workers a zero enquanto os routers permanecerem hospedados nesses servidores. Isso poderá comprometer o acesso a recursos do cluster, incluindo o console web.

---

### 24. Diferença entre desprovisionar e remover definitivamente o BareMetalHost

Após a redução do MachineSet, poderemos encontrar:

```text
NAME       STATE          CONSUMER
worker-0   provisioned    Machine-A
worker-1   provisioned    Machine-B
worker-2   available
worker-3   provisioned    Machine-D
worker-4   provisioned    Machine-E
worker-5   provisioned    Machine-F
```

O `worker-2` deixou de fornecer capacidade de computação ao cluster, mas permanece no inventário.

#### 24.1. Manter o servidor como reserva

Podemos manter o BareMetalHost registrado para utilização posterior.

```mermaid
flowchart LR

    BMH[BareMetalHost worker-2]
    STATE[Available]
    BMC[iDRAC]

    BMH --> STATE
    BMH --> BMC
```

Nesse caso, precisamos considerar os mecanismos de seleção e escalabilidade automática configurados no ambiente.

Um host disponível poderá ser reutilizado por uma futura solicitação de infraestrutura.

#### 24.2. Retirar o servidor do inventário

Se o objetivo for remover definitivamente o equipamento, confirme previamente:

- Ausência de workloads.
- Ausência da Machine correspondente.
- Ausência do Node correspondente.
- Ausência de `consumerRef`.
- Conclusão do desprovisionamento.
- Estado dos discos e dos dados.
- Ausência de operações físicas pendentes.
- Desnecessidade de reutilização pelo cluster.

A exclusão do recurso Kubernetes possui a seguinte sintaxe:

```bash
oc delete bmh worker-2 \
  -n openshift-machine-api
```

**Limitação documental:** a documentação 4.22 recuperada apresenta o procedimento de desprovisionamento de workers pelo console e o procedimento de exclusão de BareMetalHosts na substituição de control plane nodes. Não foi recuperado um procedimento completo e específico de retirada definitiva de um worker IPI já desprovisionado, incluindo todas as condições de limpeza, finalizers e remoção dos Secrets associados.

Por esse motivo, a sintaxe acima identifica a operação sobre o recurso, mas não constitui, isoladamente, um procedimento integral de descomissionamento físico validado para produção.

#### 24.3. Atenção à remoção temporária do gerenciamento

A documentação apresenta também o mecanismo:

```text
baremetalhost.metal3.io/detached
```

Esse mecanismo está relacionado à retirada temporária do gerenciamento pelo provisionador.

Ele deve ser distinguido de:

- Evacuação de workloads.
- Redução de replicas.
- Desprovisionamento do sistema operacional.
- Descomissionamento definitivo do equipamento.

O estado `detached` representa um host marcado como não gerenciado.

---

### 25. Remoção utilizando o console web

O console do OpenShift oferece operações administrativas sobre os hosts físicos.

Acesse:

```text
Compute → Bare Metal Hosts
```

Selecione o equipamento.

A documentação apresenta operações como:

- Alteração das informações do BMC.
- Atualização do boot MAC address.
- Gerenciamento de energia.
- Consulta de interfaces e discos.
- Entrada em manutenção.
- Desprovisionamento.

#### 25.1. Desprovisionamento pelo console

Segundo a documentação, o desprovisionamento do host pelo console executa duas ações principais:

1. Adiciona a annotation `cluster.k8s.io/delete-machine: true` ao recurso BareMetalHost.
2. Reduz o MachineSet de computação relacionado.

Observe que esse procedimento documentado para o console utiliza uma annotation diferente daquela apresentada no procedimento manual de redução da Machine API.

| Procedimento | Recurso | Annotation apresentada na documentação |
|---|---|---|
| Scale-down manual | Machine | `machine.openshift.io/delete-machine` |
| Desprovisionamento pelo console | BareMetalHost | `cluster.k8s.io/delete-machine` |

Utilize os parâmetros correspondentes ao procedimento escolhido.

Não é necessário executar cumulativamente os dois procedimentos para a mesma remoção.

---

### 26. Substituindo um worker físico por um novo equipamento

Agora consideraremos uma necessidade comum de produção.

O `worker-1` apresenta problemas recorrentes de hardware e será substituído por um servidor novo.

#### 26.1. Equipamento antigo

| Parâmetro | Valor |
|---|---|
| BareMetalHost | `worker-1` |
| IP | `192.168.10.32` |
| iDRAC | `192.168.100.32` |
| Estado | Operacional, com degradação física |

#### 26.2. Equipamento novo

| Parâmetro | Valor |
|---|---|
| BareMetalHost | `worker-6` |
| IP | `192.168.10.37` |
| iDRAC | `192.168.100.37` |
| Estado | Novo equipamento |

Existem duas situações operacionais principais.

| Situação | Estratégia proposta |
|---|---|
| Servidor antigo ainda operacional | Adicionar capacidade antes de remover |
| Servidor antigo completamente indisponível | Recuperar capacidade considerando a falha existente |

---

### 27. Cenário A — Substituição planejada com capacidade adicional

Quando existe um servidor novo disponível, uma estratégia operacional recomendável é adicioná-lo antes de retirar o equipamento antigo.

#### 27.1. Estado inicial

```text
Workers desejados: 6
Workers Ready:     6
```

#### 27.2. Registrar o novo equipamento

Crie:

```text
worker-6-network-config-secret
worker-6-bmc-secret
BareMetalHost worker-6
```

Aguarde:

```text
worker-6   available
```

#### 27.3. Expandir temporariamente a capacidade

```bash
oc scale machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  --replicas=7
```

Aguarde a conclusão do provisionamento.

```bash
oc get nodes
```

Estado esperado:

```text
Workers desejados: 7
Workers Ready:     7
```

#### 27.4. Evacuar o servidor antigo

Identifique os workloads e, futuramente, as VMs associadas ao `worker-1`.

Execute o procedimento de manutenção e confirme a evacuação.

#### 27.5. Priorizar a Machine antiga

```bash
oc annotate \
  machines.machine.openshift.io/mgmt-01-abc12-worker-r9m4q \
  -n openshift-machine-api \
  machine.openshift.io/delete-machine="true"
```

#### 27.6. Retornar à capacidade original

```bash
oc scale machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  --replicas=6
```

Valide que a Machine removida corresponde ao equipamento antigo.

#### 27.7. Evolução da capacidade

```mermaid
flowchart LR

    A[6 workers operacionais]
    B[Adicionar worker-6]
    C[7 workers operacionais]
    D[Evacuar worker-1]
    E[Remover worker-1]
    F[6 workers operacionais]

    A --> B --> C --> D --> E --> F
```

| Etapa | Replicas desejadas | Workers operacionais esperados |
|---|---:|---:|
| Inicial | 6 | 6 |
| Provisionamento adicional | 7 | 6 → 7 |
| Novo equipamento disponível | 7 | 7 |
| Manutenção do antigo | 7 | 6 disponíveis para novos agendamentos |
| Conclusão | 6 | 6 |

Essa sequência é uma estratégia operacional construída a partir dos procedimentos documentados de expansão e redução da Machine API.

Sua principal vantagem é disponibilizar capacidade adicional antes da evacuação do equipamento antigo.

---

### 28. Cenário B — Substituição de um servidor completamente indisponível

Considere que o `worker-1` sofreu uma falha física.

```text
Node:          NotReady
Machine:       Running ou Failed
BareMetalHost: provisioned ou com erro operacional
BMC:           acessível ou indisponível
```

O diagnóstico dependerá do estado de cada camada.

#### 28.1. Avaliar o Node

```bash
oc get node worker-1.mgmt-01.example.com
```

```bash
oc describe node worker-1.mgmt-01.example.com
```

#### 28.2. Avaliar a Machine

```bash
oc describe machine mgmt-01-abc12-worker-r9m4q \
  -n openshift-machine-api
```

#### 28.3. Avaliar o BareMetalHost

```bash
oc describe bmh worker-1 \
  -n openshift-machine-api
```

#### 28.4. Avaliar o BMC

```bash
oc get bmh worker-1 \
  -n openshift-machine-api \
  -o json | jq '{
    online: .spec.online,
    poweredOn: .status.poweredOn,
    operationalStatus: .status.operationalStatus,
    provisioning: .status.provisioning.state,
    error: .status.errorType,
    message: .status.errorMessage
  }'
```

#### 28.5. Decisões operacionais

Antes de solicitar uma substituição, determine:

- O equipamento antigo está efetivamente desligado?
- O BMC continua acessível?
- O servidor poderá retornar inesperadamente?
- Existem recursos de armazenamento utilizados pelo equipamento?
- Há workloads cuja execução precisa ser confirmada em outros nodes?
- Há capacidade física disponível para provisionar uma nova Machine?
- Existem controladores de recuperação automática atuando?

Em ambientes de virtualização, a confirmação do estado físico e das dependências de armazenamento será especialmente importante.

#### 28.6. Dificuldades durante o drain

A documentação informa que o Machine Controller tentará realizar o drain do Node antes de prosseguir com a exclusão.

Em determinadas situações, essa operação pode ficar bloqueada.

Existe um mecanismo de exceção através da annotation:

```text
machine.openshift.io/exclude-node-draining
```

Esse mecanismo permite ignorar a etapa de drain em uma Machine específica.

> **Alerta crítico:** ignorar o drain pode provocar perda de disponibilidade ou dados. Essa opção exige avaliação do estado real do servidor e dos workloads. Não deve ser utilizada como solução automática para uma Machine em `Deleting`.

A documentação recuperada não apresentou um procedimento integral de substituição emergencial de worker Bare Metal com BMC inacessível e VMs em execução. Portanto, não assumiremos que a exclusão forçada de recursos ou finalizers seja suficiente para recuperar esse cenário com segurança.

---

### 29. Excluir uma Machine e reduzir um MachineSet são operações diferentes

Essa diferença é fundamental para a administração diária.

#### 29.1. Exclusão de uma Machine mantendo replicas

Considere:

```yaml
spec:
  replicas: 6
```

Se uma das Machines gerenciadas for removida, o MachineSet continuará desejando seis Machines.

```mermaid
flowchart TD

    A[MachineSet deseja 6 Machines]
    B[Uma Machine é removida]
    C[Restam 5 Machines]
    D[Controller identifica divergência]
    E[Cria Machine de substituição]
    F[Busca infraestrutura disponível]

    A --> B --> C --> D --> E --> F
```

Esse comportamento pode ser utilizado no contexto de substituição, desde que exista infraestrutura elegível e que os procedimentos de remoção tenham sido corretamente planejados.

#### 29.2. Redução do MachineSet

```yaml
spec:
  replicas: 5
```

Nesse caso, a quantidade desejada foi alterada.

```mermaid
flowchart TD

    A[MachineSet deseja 6 Machines]
    B[Administrador reduz para 5]
    C[Selecionar Machine]
    D[Remover infraestrutura]
    E[5 Machines atendem ao estado desejado]

    A --> B --> C --> D --> E
```

#### 29.3. Comparação

| Operação | Capacidade desejada | Substituição esperada |
|---|---:|---|
| Excluir uma Machine mantendo replicas | 6 | Sim |
| Reduzir replicas de 6 para 5 | 5 | Não |
| Expandir replicas de 6 para 7 | 7 | Nova Machine |
| Desligar um servidor pelo iDRAC | 6 | Depende dos demais mecanismos de recuperação |
| Cordon de um Node | 6 | Não modifica a quantidade desejada |

A criação de uma Machine de substituição não garante a existência de um novo servidor físico disponível.

---

### 30. Substituição de um control plane node Bare Metal

A substituição de um servidor de control plane exige um procedimento diferente daquele aplicado aos workers.

Esse é um dos assuntos mais críticos da administração Bare Metal.

#### 30.1. Por que a substituição é diferente?

Um master participa diretamente da infraestrutura responsável pela operação do próprio cluster.

Além da Machine e do BareMetalHost, precisamos considerar:

- Kubernetes API.
- Etcd.
- Quórum.
- Controladores.
- Componentes Metal3.
- Disponibilidade da plataforma durante a operação.

A documentação específica do OpenShift 4.22 informa que os control plane nodes Bare Metal desse procedimento não possuem MachineSets de computação responsáveis por sua substituição.

É necessário criar uma nova Machine de control plane no fluxo documentado de troca física.

#### 30.2. Arquitetura durante a falha

```mermaid
flowchart TB

    subgraph CP["Control Plane"]

        M0[master-0<br/>Operacional]
        M1[master-1<br/>Operacional]
        M2[master-2<br/>Falha]

        E0[etcd member 0]
        E1[etcd member 1]
        E2[etcd member 2]

        M0 --> E0
        M1 --> E1
        M2 --> E2

        E0 <--> E1
        E1 -. Indisponível .-> E2
    end

    style M2 fill:#ffb3b3,color:#000
    style E2 fill:#ffb3b3,color:#000
```

Uma nova falha durante essa condição pode comprometer a disponibilidade do control plane.

#### 30.3. Pré-requisitos obrigatórios

A documentação estabelece como pré-requisitos:

- Acesso administrativo com `cluster-admin`.
- Backup do etcd.
- Disponibilidade do Bare Metal Operator.

Além disso, antes de selecionar o procedimento, determine a condição do membro do etcd.

```bash
oc get clusteroperator baremetal
```

```bash
oc get clusteroperator etcd
```

```bash
oc get machines \
  -n openshift-machine-api \
  -o wide
```

```bash
oc get bmh \
  -n openshift-machine-api
```

```bash
oc get nodes
```

```bash
oc get pods \
  -n openshift-etcd \
  -l k8s-app=etcd \
  -o wide
```

> **Pré-requisito crítico:** a Red Hat determina que um backup do etcd seja realizado antes do procedimento de substituição do control plane.

---

### 31. Fluxo documentado de substituição física do control plane

A documentação específica de expansão Bare Metal apresenta as seguintes etapas principais.

```mermaid
flowchart TD

    A[Identificar control plane com falha]
    B[Verificar estado do etcd]
    C[Realizar backup do etcd]
    D[Validar Bare Metal Operator]
    E[Identificar BareMetalHost e Machine antigos]
    F[Executar procedimento de remoção aplicável]
    G[Criar Secret do novo BMC]
    H[Criar novo BareMetalHost]
    I[Aguardar inspeção e available]
    J[Criar nova Machine de control plane]
    K[Provisionar RHCOS]
    L[Validar novo Node]
    M[Executar recuperação do membro etcd conforme estado]
    N[Validar control plane]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I
    I --> J --> K --> L --> M --> N
```

O diagrama representa os principais marcos operacionais. A ordem das ações específicas sobre o etcd depende do estado do membro e do procedimento de recuperação escolhido.

#### 31.1. Identificar os recursos antigos

```bash
oc get bmh -n openshift-machine-api
```

O campo `CONSUMER` identifica a Machine associada ao BareMetalHost.

A documentação específica de substituição física apresenta a remoção dos recursos antigos com as seguintes operações:

```bash
oc delete bmh <BAREMETALHOST_ANTIGO> \
  -n openshift-machine-api
```

```bash
oc delete machine <MACHINE_ANTIGA> \
  -n openshift-machine-api
```

O Machine Controller é responsável pela remoção correspondente do objeto Node.

**Esses comandos são fragmentos do procedimento oficial de substituição física.** Sua execução depende da avaliação prévia do etcd, da disponibilidade do cluster e da seleção do procedimento adequado de recuperação.

#### 31.2. Criar o novo BareMetalHost

Uma particularidade importante é o campo:

```yaml
externallyProvisioned: false
```

A documentação alerta que os BareMetalHosts originais do control plane podem possuir:

```yaml
externallyProvisioned: true
```

Se reutilizarmos a definição de um host existente como modelo para o novo servidor, não devemos manter esse campo como `true`.

Caso contrário, estaremos indicando que o gerenciamento da imagem do host é externo ao Metal3.

Exemplo estrutural adaptado à topologia do laboratório:

```yaml
apiVersion: metal3.io/v1alpha1
kind: BareMetalHost

metadata:
  name: master-2-replacement
  namespace: openshift-machine-api

spec:
  online: true

  externallyProvisioned: false

  bootMode: UEFI

  automatedCleaningMode: disabled

  bootMACAddress: "<MAC_DO_NOVO_SERVIDOR>"

  bmc:
    address: idrac-virtualmedia://192.168.100.14/redfish/v1/Systems/System.Embedded.1
    credentialsName: master-2-replacement-bmc-secret
    disableCertificateVerification: false

  preprovisioningNetworkDataName: master-2-replacement-network-secret
```

O exemplo oficial de substituição utiliza `automatedCleaningMode: disabled`. A configuração de rede estática foi incorporada ao exemplo com base no procedimento de preparação de novos servidores estudado nesta aula.

Os valores de IP, hostname e identidade precisam corresponder à estratégia real de substituição.

#### 31.3. Aguardar o estado disponível

```bash
oc get bmh master-2-replacement \
  -n openshift-machine-api \
  -w
```

O equipamento precisa concluir as operações de preparação aplicáveis antes de prosseguir.

#### 31.4. Criar uma Machine de control plane

A documentação orienta que o `providerSpec` pode ser obtido de outra Machine de control plane.

```bash
oc get machine <MACHINE_MASTER_SAUDAVEL> \
  -n openshift-machine-api \
  -o json | jq '.spec.providerSpec'
```

Entre os elementos apresentados no exemplo oficial estão:

```yaml
spec:
  providerSpec:
    value:
      apiVersion: baremetal.cluster.k8s.io/v1alpha1

      kind: BareMetalMachineProviderSpec

      customDeploy:
        method: install_coreos

      hostSelector: {}

      image:
        checksum: ""
        url: ""

      userData:
        name: master-user-data-managed
```

Observe a diferença nos dados de inicialização:

| Função | User Data |
|---|---|
| Worker | `worker-user-data-managed` |
| Control plane | `master-user-data-managed` |

Esse fragmento apresenta o `providerSpec` documentado. A criação da Machine completa requer também a identidade, os labels, as associações e os demais parâmetros do cluster real.

#### 31.5. Validar o novo servidor

```bash
oc get bmh -A
```

```bash
oc get machines \
  -n openshift-machine-api
```

```bash
oc get nodes
```

A conclusão da instalação do RHCOS no novo master ainda não encerra a recuperação do control plane.

---

### 32. Recuperação do membro do etcd após a substituição

A documentação oficial de substituição de control plane Bare Metal apresenta um alerta importante.

Após a substituição do servidor, o Pod do etcd executado no novo node poderá apresentar `CrashLoopBackOff`.

A documentação direciona o administrador ao procedimento específico de substituição de um membro de etcd não saudável.

#### 32.1. Identificar o estado do membro

Existem situações distintas:

- Machine não está executando.
- Node não está `Ready`.
- Pod do etcd está em `CrashLoopBackOff`.

A documentação apresenta procedimentos diferentes conforme o estado identificado.

#### 32.2. Consultar os membros

Selecione um Pod do etcd executado em um servidor saudável.

```bash
oc get pods \
  -n openshift-etcd \
  -l k8s-app=etcd \
  -o wide
```

Acesse o Pod saudável.

```bash
oc rsh -n openshift-etcd \
  <POD_ETCD_SAUDAVEL>
```

Consulte os membros:

```bash
etcdctl member list -w table
```

A finalidade dessa consulta é identificar os membros existentes e correlacioná-los aos equipamentos do control plane.

#### 32.3. Por que não basta substituir fisicamente o servidor?

O etcd possui seu próprio gerenciamento de membros.

A existência de um novo sistema operacional com uma nova Machine não garante, por si só, que a associação anterior do membro do etcd tenha sido recuperada.

```mermaid
flowchart TB

    subgraph INFRA["Camada de infraestrutura"]
        BMH[BareMetalHost]
        M[Machine]
        N[Node]

        BMH --> M
        M --> N
    end

    subgraph ETCD["Camada de dados do control plane"]
        MEMBER[Identidade do membro etcd]
        CERT[Certificados]
        DATA[Estado do etcd]
    end

    N --> MEMBER
    MEMBER --> CERT
    MEMBER --> DATA
```

A documentação de recuperação contempla operações específicas sobre membros, certificados e recursos do etcd.

Algumas dessas operações são potencialmente destrutivas e dependem diretamente do estado observado.

Por esse motivo, não devemos combinar indiscriminadamente o procedimento de substituição física com comandos isolados de remoção de membros ou finalizers.

> **Limite desta aula:** o fluxo de substituição física foi apresentado em conjunto com os pontos de integração do etcd. A recuperação completa de membros, restauração de backup e recuperação de perda de quórum exigem um procedimento próprio, que será aprofundado na Fase 7.

---

### 33. Troubleshooting de expansão e remoção

#### 33.1. Cenário 1 — BareMetalHost permanece em registering

```text
NAME       STATE
worker-3   registering
```

Investigue:

- Endereço iDRAC.
- Configuração Redfish.
- Credenciais.
- Certificados.
- Roteamento.
- Firewall.
- Disponibilidade do BMC.

```bash
oc describe bmh worker-3 \
  -n openshift-machine-api
```

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o json | jq '{
    errorType: .status.errorType,
    errorMessage: .status.errorMessage,
    credentials: .status.triedCredentials
  }'
```

#### 33.2. Cenário 2 — BareMetalHost permanece em inspecting

Investigue:

- Montagem de Virtual Media.
- Comunicação entre iDRAC e serviços de provisionamento.
- Portas de Virtual Media.
- Boot do servidor.
- Configuração estática de rede.
- Comunicação do agente de provisionamento.
- Configuração do bond.

Verifique o Secret associado:

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o jsonpath='{.spec.preprovisioningNetworkDataName}{"\n"}'
```

Confirme a existência do Secret.

```bash
oc get secret worker-3-network-config-secret \
  -n openshift-machine-api
```

#### 33.3. Cenário 3 — BareMetalHost available, mas Machine não é criada

```text
BareMetalHost: available
Machine:       inexistente
```

Verifique:

```bash
oc get machinesets \
  -n openshift-machine-api
```

Se o conjunto continua com três replicas desejadas e possui três Machines, a disponibilidade de um quarto equipamento não exige automaticamente sua utilização, salvo quando um mecanismo de escalabilidade correspondente está configurado.

Investigue também a configuração de `autoscale-to-hosts`.

#### 33.4. Cenário 4 — Machine permanece em Provisioning

```text
MachineSet: 4 desejadas
Machine:    Provisioning
```

Verifique:

- Existência de BareMetalHosts disponíveis.
- Associação de `consumerRef`.
- Configuração do provider.
- Critérios de seleção de hardware.
- Erros de preparação ou provisionamento.

```bash
oc describe machine <MACHINE> \
  -n openshift-machine-api
```

```bash
oc get bmh \
  -n openshift-machine-api
```

#### 33.5. Cenário 5 — Servidor provisionado, mas Node ausente

```text
BareMetalHost: provisioned
Machine:       Provisioned
Node:          Ausente
```

Priorize a investigação de:

- Boot pelo disco correto.
- Configuração do sistema operacional.
- Bond e interfaces.
- IP, gateway e DNS.
- Acesso à API.
- Ignition.
- Kubelet.
- CSR.

```bash
oc get csr
```

No servidor:

```bash
sudo journalctl -fu kubelet
```

#### 33.6. Cenário 6 — Machine permanece em Deleting

```text
Machine: Deleting
```

Investigue:

- Drain pendente.
- PodDisruptionBudgets.
- Workloads sem capacidade de evacuação.
- VMs não migráveis.
- Estado do BMC.
- Desprovisionamento do servidor.
- Erros registrados pelo BareMetalHost.

```bash
oc describe machine <MACHINE> \
  -n openshift-machine-api
```

```bash
oc describe bmh <HOST> \
  -n openshift-machine-api
```

Não remova finalizers automaticamente para desbloquear uma exclusão.

O recurso poderá estar aguardando a conclusão de operações físicas ou de proteção de infraestrutura.

---

### 34. Planejamento de capacidade durante substituições

Esse assunto será especialmente importante quando o Management Cluster começar a executar máquinas virtuais.

Considere seis servidores com 512 GiB de memória cada.

| Servidor | Memória física |
|---|---:|
| worker-0 | 512 GiB |
| worker-1 | 512 GiB |
| worker-2 | 512 GiB |
| worker-3 | 512 GiB |
| worker-4 | 512 GiB |
| worker-5 | 512 GiB |
| **Total** | **3.072 GiB** |

Durante uma manutenção que retira um servidor:

```text
6 × 512 GiB = 3.072 GiB
5 × 512 GiB = 2.560 GiB
```

A capacidade física bruta sofre uma redução de aproximadamente 16,67%.

Se dois servidores estiverem indisponíveis:

```text
4 × 512 GiB = 2.048 GiB
```

A redução será de aproximadamente 33,33%.

| Servidores disponíveis | Memória bruta | Capacidade relativa |
|---:|---:|---:|
| 6 | 3.072 GiB | 100% |
| 5 | 2.560 GiB | 83,33% |
| 4 | 2.048 GiB | 66,67% |
| 3 | 1.536 GiB | 50% |

Esses cálculos são exemplos de planejamento aritmético da infraestrutura do laboratório.

A capacidade utilizável para VMs será inferior à capacidade física bruta e dependerá dos recursos alocáveis dos nodes, consumo da plataforma, requisitos das máquinas virtuais e demais políticas de agendamento.

#### 34.1. Implicação operacional

Imagine um ambiente que utiliza 90% da capacidade física total de memória.

A retirada de um servidor reduziria a capacidade bruta para aproximadamente 83,33% do total original.

Nesse cenário, não seria possível acomodar a mesma demanda exclusivamente na capacidade física remanescente sem alguma ação adicional sobre os recursos ou workloads.

Essa é uma das razões pelas quais o planejamento de manutenção precisa ser considerado desde o dimensionamento inicial.

---

### 35. Matriz de decisão operacional

| Necessidade | Ação principal | Impacto potencial |
|---|---|---|
| Adicionar servidor ao inventário | Criar Secrets e BareMetalHost | Inspeção e operações físicas |
| Adicionar capacidade computacional | Expandir MachineSet | Instalação do RHCOS |
| Manutenção temporária | Cordon, evacuação e manutenção | Redução temporária da capacidade |
| Remover worker específico | Priorizar Machine e reduzir MachineSet | Desprovisionamento |
| Remover worker sem selecionar equipamento | Reduzir MachineSet | Seleção conforme Delete Policy |
| Substituir worker operacional | Adicionar capacidade e retirar o antigo | Reorganização dos workloads |
| Substituir worker com falha | Diagnosticar infraestrutura e recuperar capacidade | Possível indisponibilidade |
| Retirar host do gerenciamento temporariamente | Mecanismo de detach | Suspensão do gerenciamento aplicável |
| Substituir control plane | Procedimento específico Bare Metal e etcd | Risco de indisponibilidade do control plane |

---

### 36. Checklist operacional para produção

#### 36.1. Adição de servidor físico

- [ ] Hardware validado.
- [ ] Discos identificados.
- [ ] Dados existentes protegidos.
- [ ] BMC configurado.
- [ ] Redfish disponível.
- [ ] Virtual Media disponível.
- [ ] MAC address exclusivo.
- [ ] Endereçamento reservado.
- [ ] DNS direto e reverso configurados.
- [ ] VLAN validada.
- [ ] Bond planejado.
- [ ] NMState validado.
- [ ] Secret de rede criado.
- [ ] Secret do BMC criado.
- [ ] BareMetalHost disponível.
- [ ] Inventário físico conferido.
- [ ] MachineSet correto identificado.
- [ ] Expansão executada.
- [ ] Machine em Running.
- [ ] Node em Ready.
- [ ] Cluster Operators saudáveis.

#### 36.2. Remoção de servidor físico

- [ ] Equipamento identificado fisicamente.
- [ ] BareMetalHost confirmado.
- [ ] Machine confirmada.
- [ ] MachineSet identificado.
- [ ] Node correspondente confirmado.
- [ ] Capacidade remanescente avaliada.
- [ ] Aplicações avaliadas.
- [ ] PodDisruptionBudgets avaliados.
- [ ] VMs e estratégias de eviction avaliadas.
- [ ] Evacuação concluída.
- [ ] Machine correta priorizada.
- [ ] MachineSet reduzido.
- [ ] Machine removida.
- [ ] Node removido.
- [ ] Estado do BareMetalHost confirmado.
- [ ] Destino do equipamento e dos dados definido.
- [ ] Cluster validado após a operação.

#### 36.3. Substituição de control plane

- [ ] Estado do control plane avaliado.
- [ ] Estado e quórum do etcd confirmados.
- [ ] Backup do etcd realizado.
- [ ] Procedimento de recuperação correspondente selecionado.
- [ ] Cluster Baremetal Operator disponível.
- [ ] Recursos antigos identificados.
- [ ] Novo hardware preparado.
- [ ] Novo BareMetalHost corretamente configurado.
- [ ] Nova Machine de control plane criada conforme o procedimento.
- [ ] Novo servidor registrado.
- [ ] Membro do etcd recuperado.
- [ ] Control plane integralmente validado.

---

### 37. Conhecimentos necessários antes de avançar

Ao concluir esta aula, você deverá conseguir explicar e executar os seguintes procedimentos.

**Expansão**

- Como registrar um novo servidor físico no OpenShift?
- Qual é a função do Secret `nmstate`?
- Qual é a finalidade de `preprovisioningNetworkDataName`?
- Quando um BareMetalHost está disponível para provisionamento?
- Como expandir um MachineSet existente?
- Como acompanhar o processo até o Node ficar `Ready`?

**Remoção**

- Como identificar a Machine associada a um servidor físico?
- Qual é o risco da Delete Policy `Random`?
- Como priorizar uma Machine para remoção?
- Qual é a diferença entre excluir uma Machine e reduzir um MachineSet?
- Qual é a diferença entre manutenção, desprovisionamento e retirada definitiva?

**Substituição**

- Como substituir um worker utilizando capacidade temporária adicional?
- Como investigar um servidor fisicamente indisponível?
- Por que um master exige um procedimento específico?
- Qual é a importância do backup do etcd?
- Por que uma nova Machine de control plane não garante, sozinha, a recuperação do etcd?

**Arquitetura de produção**

- Qual é o impacto da retirada de um servidor sobre a capacidade do cluster?
- Como essa operação poderá afetar diferentes Hosted Clusters?
- Por que precisamos distribuir os servidores entre diferentes domínios de falha?

O último ponto nos conduz ao próximo assunto da Fase 2, no qual estudaremos como distribuir fisicamente os servidores, os componentes de gerenciamento e a capacidade de virtualização para reduzir os impactos de falhas e atividades de manutenção.

---

### Referências oficiais consultadas

**Red Hat OpenShift Container Platform 4.22**

#### Expansão de clusters Bare Metal

- [Expand a bare metal cluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-expand_a_bare_metal_cluster_intro)
- [Preparing the bare-metal node](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-ipi_install_preparing_the_bare_metal_node)
- [Provisioning the bare-metal node](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-ipi_install_provisioning_the_bare_metal_node)
- [Adding worker nodes to installer-provisioned infrastructure clusters](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-post_install_adding_nodes_ipi)
- [Adding a bare-metal host to the cluster using YAML in the web console](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-adding_bare_metal_host_to_cluster_using_yaml)

#### Configuração de rede e gerenciamento físico

- [Configuring host network interfaces](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)
- [Configuring host network interfaces for dual-port NIC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_dual_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)
- [Redfish virtual media for Dell iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_dell_idrac)
- [The BareMetalHost spec](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-the_baremetalhost_spec)
- [The BareMetalHost status](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-the_baremetalhost_status)

#### MachineSets e escalabilidade

- [Machine API overview](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-machine_api_overview)
- [Sample YAML for a compute machine set custom resource on bare metal](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-machineset_yaml_baremetal)
- [Scale a compute machine set manually](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-machineset_manually_scaling_2)
- [The compute machine set deletion policy](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-machineset_delete_policy_2)
- [Automatically scaling machines to the number of available bare-metal hosts](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-automatically_scaling_machines_to_available_bare_metal_hosts)
- [The machine lifecycle](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-machine_about_lifecycle)

#### Manutenção e substituição de servidores

- [Maintaining bare metal hosts](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-maintaining_bare_metal_hosts)
- [Removing bare-metal hosts from the provisioner node](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-removing_bare_metal_hosts_from_provisioner)
- [Replacing a bare-metal control plane node](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-ipi_install_replacing_a_bare_metal_control_plane_node)

#### Recuperação do etcd

- [Determining the state of the unhealthy etcd member](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-restore_determine_state_etcd_member)
- [Replacing an unhealthy bare metal etcd member whose machine is not running or whose node is not ready](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-restore_replace_stopped_baremetal_etcd_member)

**Red Hat OpenShift Virtualization 4.22**

- [Run and eviction strategies](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/administer-virt_about_run_eviction_strategies)

---

<a name="aula-09"></a>

## Aula 09 — Failure Domains, distribuição física e alta disponibilidade do Management Cluster

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

**Versão de referência:** OpenShift Container Platform 4.22.

---

### 1. Objetivos da aula

Até este momento, estudamos como dimensionar, instalar, administrar e expandir um cluster OpenShift IPI Bare Metal.

Entretanto, existe uma diferença significativa entre possuir um cluster com vários servidores e possuir uma infraestrutura capaz de sobreviver à perda simultânea de determinados componentes físicos.

Nesta aula, vamos compreender como projetar a distribuição física e lógica do Management Cluster, considerando que ele será responsável pela execução de múltiplos Hosted Clusters.

Ao final, você deverá compreender:

- O conceito de Failure Domain.
- Como identificar dependências físicas compartilhadas.
- Como distribuir servidores entre racks.
- Como distribuir os membros do etcd.
- Como proteger a disponibilidade do control plane.
- Como planejar redundância elétrica e de rede.
- Como representar racks e zonas no OpenShift.
- Como utilizar `topology.kubernetes.io/zone`.
- Como utilizar Topology Spread Constraints.
- Como planejar a distribuição dos Hosted Control Planes.
- Como calcular capacidade de contingência.
- Como avaliar a viabilidade de clusters distribuídos entre datacenters.
- Como elaborar uma matriz de falhas e testes de disponibilidade.

---

### 2. O que é um Failure Domain?

Um **Failure Domain**, ou domínio de falha, representa uma parte da infraestrutura cujos componentes podem ser afetados simultaneamente pela ocorrência de uma determinada falha.

Um domínio de falha pode ser pequeno, como um servidor físico, ou abrangente, como um datacenter inteiro.

Considere a seguinte organização:

```mermaid
flowchart TB

    DC[Datacenter]

    DC --> RA[Rack A]
    DC --> RB[Rack B]
    DC --> RC[Rack C]

    RA --> A1[Servidor A1]
    RA --> A2[Servidor A2]
    RA --> A3[Servidor A3]

    RB --> B1[Servidor B1]
    RB --> B2[Servidor B2]
    RB --> B3[Servidor B3]

    RC --> C1[Servidor C1]
    RC --> C2[Servidor C2]
    RC --> C3[Servidor C3]
```

Se o servidor `A1` falhar, o impacto poderá estar limitado aos recursos executados nele.

Se o Rack A perder alimentação elétrica, todos os servidores daquele rack poderão ser afetados simultaneamente.

Se o datacenter inteiro ficar indisponível, os três racks poderão ser afetados.

Temos, portanto, diferentes níveis de domínios de falha.

#### 2.1. Exemplos de domínios de falha

| Domínio | Exemplo de falha | Impacto potencial |
|---|---|---|
| Componente | Falha de uma NIC | Uma interface de rede |
| Disco | Falha de dispositivo de armazenamento | Dados ou sistema operacional |
| Servidor | Falha de placa-mãe | Todas as cargas daquele servidor |
| Switch | Falha de equipamento de rede | Servidores conectados |
| PDU | Perda da distribuição elétrica | Equipamentos alimentados pela PDU |
| Rack | Perda elétrica ou de conectividade | Todos os servidores do rack |
| Sala | Incidente elétrico ou refrigeração | Vários racks |
| Storage | Indisponibilidade de um array | Múltiplos consumidores de volumes |
| Datacenter | Incidente de infraestrutura | Todos os recursos locais |
| Site | Indisponibilidade regional | Um ou mais datacenters |

Esses exemplos constituem uma aplicação do conceito de domínio de falha ao planejamento físico do nosso laboratório.

#### 2.2. Domínios de falha são hierárquicos

```mermaid
flowchart TB

    REGION[Região]

    REGION --> DC1[Datacenter 1]
    REGION --> DC2[Datacenter 2]

    DC1 --> R1[Rack 1]
    DC1 --> R2[Rack 2]

    R1 --> SERVER[Servidor físico]

    SERVER --> CPU[CPU]
    SERVER --> MEM[Memória]
    SERVER --> NIC[NIC]
    SERVER --> DISK[Discos]
```

Um mesmo servidor pertence simultaneamente a diversos domínios.

A distribuição física deve ser planejada de acordo com o tipo de falha que a organização deseja tolerar.

---

### 3. Redundância, alta disponibilidade e tolerância a falhas

Esses conceitos estão relacionados, mas possuem finalidades diferentes.

| Conceito | Definição operacional |
|---|---|
| Redundância | Existência de componentes ou recursos adicionais |
| Alta disponibilidade | Capacidade de manter os serviços disponíveis diante de determinadas falhas |
| Tolerância a falhas | Capacidade de continuar operando durante uma falha prevista |
| Resiliência | Capacidade de absorver falhas e recuperar a operação |
| Disaster Recovery | Recuperação após um evento que compromete a infraestrutura ou seus dados |

#### 3.1. Exemplo de redundância insuficiente

Imagine três servidores de control plane instalados no mesmo rack.

```mermaid
flowchart TB

    subgraph RACK["Rack A"]
        M0[master-0]
        M1[master-1]
        M2[master-2]

        PDU[PDU do Rack A]
        SW[Switch do Rack A]

        PDU --> M0
        PDU --> M1
        PDU --> M2

        SW --> M0
        SW --> M1
        SW --> M2
    end
```

Temos três servidores físicos.

Entretanto, todos compartilham dependências relevantes.

Uma falha individual de servidor poderá ser tolerada pelo control plane.

Uma indisponibilidade completa do Rack A poderá comprometer os três membros simultaneamente.

#### 3.2. Exemplo de distribuição entre domínios

```mermaid
flowchart TB

    subgraph RA["Rack A"]
        M0[master-0]
    end

    subgraph RB["Rack B"]
        M1[master-1]
    end

    subgraph RC["Rack C"]
        M2[master-2]
    end

    M0 <--> M1
    M1 <--> M2
    M0 <--> M2
```

Nessa distribuição, a perda de um rack afeta somente um dos três servidores de control plane, desde que as dependências restantes permaneçam disponíveis.

Esse será o princípio utilizado no projeto do nosso Management Cluster.

---

### 4. Diferenças entre VMware e Bare Metal

Como você possui experiência com OpenShift IPI no VMware, é importante compreender onde as responsabilidades de disponibilidade passam a estar concentradas.

#### 4.1. Arquitetura VMware

```mermaid
flowchart TB

    subgraph VC["Infraestrutura VMware"]

        subgraph H1["ESXi 01"]
            M0[VM master-0]
            W0[VM worker-0]
        end

        subgraph H2["ESXi 02"]
            M1[VM master-1]
            W1[VM worker-1]
        end

        subgraph H3["ESXi 03"]
            M2[VM master-2]
            W2[VM worker-2]
        end

        STORAGE[Datastore compartilhado]
        NETWORK[Infraestrutura virtual de rede]

        H1 --> STORAGE
        H2 --> STORAGE
        H3 --> STORAGE

        H1 --> NETWORK
        H2 --> NETWORK
        H3 --> NETWORK
    end
```

O planejamento pode envolver mecanismos de distribuição existentes na infraestrutura de virtualização e na integração com o OpenShift.

#### 4.2. Arquitetura Bare Metal

```mermaid
flowchart TB

    subgraph R1["Rack A"]
        M0[master-0 físico]
        W0[worker-0 físico]
    end

    subgraph R2["Rack B"]
        M1[master-1 físico]
        W1[worker-1 físico]
    end

    subgraph R3["Rack C"]
        M2[master-2 físico]
        W2[worker-2 físico]
    end
```

No Bare Metal, a posição física de cada equipamento é uma característica da infraestrutura instalada.

Uma alteração de label ou de MachineSet não deslocará fisicamente um servidor para outro rack.

#### 4.3. Suporte a Failure Domains do ControlPlaneMachineSet

A documentação do OpenShift 4.22 apresenta uma matriz de suporte a Failure Domains para o Control Plane Machine Set.

Entre as plataformas listadas estão:

| Plataforma | Nomenclatura |
|---|---|
| AWS | Availability Zone |
| Google Cloud | Zone |
| Microsoft Azure | Availability Zone |
| Nutanix | Failure Domain |
| Red Hat OpenStack Platform | Availability Zones |
| VMware vSphere | Failure Domain associado a uma vSphere Zone |

**Bare Metal não aparece nessa matriz de plataformas com suporte ao mecanismo de Failure Domains do ControlPlaneMachineSet.**

Essa distinção é fundamental.

Em nosso projeto Bare Metal, a distribuição física dos masters será definida durante o planejamento e instalação dos equipamentos.

Para os workloads, utilizaremos os mecanismos de topologia e agendamento disponibilizados pelo Kubernetes e pelo OpenShift.

| Necessidade | Mecanismo adequado |
|---|---|
| Posicionar masters em racks diferentes | Planejamento físico e seleção dos equipamentos |
| Identificar os respectivos racks | Labels de topologia nos Nodes |
| Distribuir réplicas de aplicações | Regras de scheduling |
| Distribuir Hosted Control Planes | Topologia dos nodes e configuração HA do HyperShift |
| Gerenciar servidores físicos | BMO, Ironic e Machine API |

---

### 5. Arquitetura física de referência do Management Cluster

Vamos evoluir o ambiente planejado anteriormente.

Consideraremos a arquitetura final composta por:

- 3 control plane nodes físicos.
- 3 infra nodes físicos.
- 6 worker nodes físicos destinados à virtualização.
- 3 racks.
- Rede de gerenciamento Out-of-Band.
- Redes físicas redundantes.
- Infraestrutura de armazenamento planejada para alta disponibilidade.

A distribuição é uma proposta arquitetural para nosso laboratório e não representa um requisito universal de quantidade de servidores da Red Hat.

#### 5.1. Distribuição dos servidores

| Servidor | Função | Endereço IP | Rack |
|---|---|---|---|
| master-0 | Control plane | 192.168.10.11 | A |
| master-1 | Control plane | 192.168.10.12 | B |
| master-2 | Control plane | 192.168.10.13 | C |
| infra-0 | Infraestrutura | 192.168.10.21 | A |
| infra-1 | Infraestrutura | 192.168.10.22 | B |
| infra-2 | Infraestrutura | 192.168.10.23 | C |
| worker-0 | Virtualização | 192.168.10.31 | A |
| worker-1 | Virtualização | 192.168.10.32 | B |
| worker-2 | Virtualização | 192.168.10.33 | C |
| worker-3 | Virtualização | 192.168.10.34 | A |
| worker-4 | Virtualização | 192.168.10.35 | B |
| worker-5 | Virtualização | 192.168.10.36 | C |

#### 5.2. Visão física

```mermaid
flowchart TB

    subgraph DC["Datacenter Principal"]

        subgraph RA["RACK A"]
            MA[master-0]
            IA[infra-0]
            WA1[worker-0]
            WA2[worker-3]
        end

        subgraph RB["RACK B"]
            MB[master-1]
            IB[infra-1]
            WB1[worker-1]
            WB2[worker-4]
        end

        subgraph RC["RACK C"]
            MC[master-2]
            IC[infra-2]
            WC1[worker-2]
            WC2[worker-5]
        end

    end

    style MA fill:#bde0fe,color:#000
    style MB fill:#bde0fe,color:#000
    style MC fill:#bde0fe,color:#000

    style IA fill:#ffe69c,color:#000
    style IB fill:#ffe69c,color:#000
    style IC fill:#ffe69c,color:#000

    style WA1 fill:#b7e4c7,color:#000
    style WA2 fill:#b7e4c7,color:#000
    style WB1 fill:#b7e4c7,color:#000
    style WB2 fill:#b7e4c7,color:#000
    style WC1 fill:#b7e4c7,color:#000
    style WC2 fill:#b7e4c7,color:#000
```

Cada rack possui:

| Recurso | Quantidade |
|---|---:|
| Control plane | 1 |
| Infra nodes | 1 |
| Workers de virtualização | 2 |
| Total | 4 |

Essa distribuição permite analisar a perda de um rack de maneira previsível.

#### 5.3. Perda completa de um rack

Considere a indisponibilidade do Rack A.

```mermaid
flowchart TB

    subgraph RA["Rack A — Indisponível"]
        MA[master-0]
        IA[infra-0]
        WA1[worker-0]
        WA2[worker-3]
    end

    subgraph RB["Rack B — Operacional"]
        MB[master-1]
        IB[infra-1]
        WB1[worker-1]
        WB2[worker-4]
    end

    subgraph RC["Rack C — Operacional"]
        MC[master-2]
        IC[infra-2]
        WC1[worker-2]
        WC2[worker-5]
    end

    MB <--> MC

    style RA fill:#ffcccc,stroke:#cc0000
    style RB fill:#ddffdd,stroke:#008800
    style RC fill:#ddffdd,stroke:#008800
```

| Componente | Antes | Após a falha |
|---|---:|---:|
| Control plane nodes | 3 | 2 |
| Infra nodes | 3 | 2 |
| Workers de virtualização | 6 | 4 |
| Servidores totais | 12 | 8 |
| Capacidade física homogênea | 100% | 66,67% |

O control plane poderá manter quórum, considerando conectividade e funcionamento adequados dos dois membros restantes.

A disponibilidade dos demais serviços dependerá também da capacidade remanescente, armazenamento, conectividade e distribuição dos workloads.

---

### 6. Alta disponibilidade do control plane e quórum do etcd

O etcd é um dos componentes mais importantes no planejamento de disponibilidade do Management Cluster.

Ele utiliza o algoritmo de consenso Raft.

Para que uma alteração seja confirmada, é necessário que seja replicada para a maioria dos membros do conjunto.

#### 6.1. Cálculo do quórum

A maioria necessária pode ser representada pela fórmula:

\[
Quórum = \left\lfloor\frac{N}{2}\right\rfloor + 1
\]

Onde `N` representa a quantidade de membros do etcd.

Para três membros:

\[
Quórum = \left\lfloor\frac{3}{2}\right\rfloor + 1 = 2
\]

Portanto, dois membros precisam permanecer disponíveis e capazes de estabelecer consenso.

#### 6.2. Funcionamento normal

```mermaid
flowchart TB

    E0[etcd master-0<br/>Leader]

    E1[etcd master-1<br/>Follower]

    E2[etcd master-2<br/>Follower]

    E0 <--> E1
    E0 <--> E2
    E1 <--> E2
```

O exemplo representa um líder e dois seguidores. O membro que desempenha o papel de líder pode mudar durante a operação.

#### 6.3. Falha de um membro

```mermaid
flowchart TB

    E0[etcd master-0<br/>Indisponível]

    E1[etcd master-1<br/>Leader]

    E2[etcd master-2<br/>Follower]

    E1 <--> E2

    E0 -. Falha .- E1
    E0 -. Falha .- E2

    style E0 fill:#ffb3b3,color:#000
    style E1 fill:#b7e4c7,color:#000
    style E2 fill:#b7e4c7,color:#000
```

Temos:

```text
Membros configurados: 3
Membros disponíveis:  2
Quórum necessário:    2
```

O consenso continua possível.

Caso o membro indisponível fosse o líder, os membros restantes precisam concluir uma eleição.

Durante essa transição, poderão ocorrer alterações temporárias no tempo de resposta das operações.

#### 6.4. Falha de dois membros

```mermaid
flowchart TB

    E0[etcd master-0<br/>Indisponível]
    E1[etcd master-1<br/>Indisponível]
    E2[etcd master-2<br/>Operacional]

    E0 -. Falha .- E2
    E1 -. Falha .- E2

    style E0 fill:#ffb3b3,color:#000
    style E1 fill:#ffb3b3,color:#000
    style E2 fill:#b7e4c7,color:#000
```

Temos:

```text
Membros configurados: 3
Membros disponíveis:  1
Quórum necessário:    2
```

O membro restante não possui maioria suficiente para confirmar novas alterações.

A disponibilidade do gerenciamento do cluster estará severamente comprometida.

#### 6.5. Matriz de tolerância

| Masters disponíveis | Quórum | Situação |
|---:|---|---|
| 3 de 3 | Mantido | Operação normal |
| 2 de 3 | Mantido | Operação degradada |
| 1 de 3 | Perdido | Incapacidade de estabelecer maioria |
| 0 de 3 | Perdido | Control plane indisponível |

> **Regra operacional:** quando um dos três masters estiver indisponível, o ambiente terá consumido sua tolerância à perda de um membro. Evite iniciar manutenção disruptiva em outro master até recuperar a redundância.

---

### 7. Falha de servidor e partição de rede

Uma perda de quórum pode ocorrer mesmo quando todos os servidores permanecem fisicamente ligados.

Considere uma falha de conectividade entre racks.

#### 7.1. Partição de rede 2 + 1

```mermaid
flowchart LR

    subgraph MAIORIA["Partição com maioria"]
        E1[master-1]
        E2[master-2]

        E1 <--> E2
    end

    subgraph MINORIA["Partição isolada"]
        E0[master-0]
    end

    E0 -. Rede interrompida .- E1
    E0 -. Rede interrompida .- E2

    style MAIORIA fill:#ddffdd
    style MINORIA fill:#ffdddd
```

Os servidores dos dois lados podem estar ligados.

Entretanto:

- O conjunto com dois membros possui maioria.
- O membro isolado não possui maioria.
- A partição minoritária não consegue confirmar alterações de maneira independente.

Essa propriedade do consenso é essencial para preservar a consistência dos dados.

#### 7.2. Partição de rede 1 + 1 + 1

```mermaid
flowchart TB

    E0[master-0]
    E1[master-1]
    E2[master-2]

    E0 -. Sem comunicação .- E1
    E1 -. Sem comunicação .- E2
    E0 -. Sem comunicação .- E2
```

Nesse cenário, nenhum membro consegue alcançar os dois votos necessários.

Mesmo com os três servidores ligados, o cluster perde a capacidade de estabelecer consenso.

#### 7.3. Consequência para o projeto

A existência de três masters em racks diferentes deve ser acompanhada de uma rede que preserve a comunicação entre os racks remanescentes durante as falhas previstas.

O projeto da rede precisa considerar caminhos de comunicação, equipamentos intermediários e dependências compartilhadas.

---

### 8. Requisitos de latência do etcd

Distribuir servidores entre domínios de falha introduz um requisito adicional.

Os membros do etcd precisam permanecer próximos o suficiente, em termos de desempenho, para manter o consenso com estabilidade.

A documentação do OpenShift 4.22 destaca dois fatores:

- Latência da rede.
- Latência de entrada e saída dos discos.

#### 8.1. Caminho simplificado de uma alteração

```mermaid
sequenceDiagram

    participant API as Kubernetes API
    participant L as etcd Leader
    participant F1 as etcd Follower 1
    participant F2 as etcd Follower 2
    participant D as Armazenamento persistente

    API->>L: Solicitar alteração

    L->>D: Persistir dados

    L->>F1: Replicar alteração
    L->>F2: Replicar alteração

    F1-->>L: Confirmação

    L-->>API: Alteração confirmada
```

O diagrama simplifica o funcionamento interno do Raft, destacando os custos de comunicação e persistência.

A documentação apresenta o tempo mínimo de uma operação como dependente do RTT entre os membros e do tempo necessário para persistir os dados.

#### 8.2. Valores de referência

| Métrica | Referência apresentada na documentação 4.22 |
|---|---|
| RTT entre membros do etcd | Inferior a 50 ms |
| P99 de `fsync` do WAL | Inferior a 10 ms |
| Latência entre membros observada pelo etcd | Monitorar o percentil 99 e manter abaixo da referência de 50 ms |

Esses valores são referências de estabilidade e validação.

Em uma implantação dentro de um único datacenter, devemos buscar latências significativamente inferiores aos limites mencionados sempre que possível.

#### 8.3. Por que discos lentos afetam todo o Management Cluster?

Considere uma operação administrativa:

```bash
oc scale deployment minha-aplicacao --replicas=5
```

A alteração precisa ser registrada no estado persistente do cluster.

Se o armazenamento do etcd apresentar alta latência, operações que dependem da persistência poderão sofrer atrasos.

Os possíveis efeitos incluem:

- Aumento da latência da API.
- Demora na reconciliação dos Operators.
- Atrasos na criação de recursos.
- Instabilidade durante eleições de líder.
- Timeouts nas operações administrativas.

Em nosso ambiente, a carga administrativa também incluirá recursos de virtualização e componentes dos Hosted Control Planes.

#### 8.4. RTT da rede e RTT do etcd

A documentação ressalta que o RTT observado pelo etcd não corresponde exatamente à latência bruta da rede.

| Métrica | O que representa |
|---|---|
| RTT de rede | Tempo de comunicação do caminho de rede |
| Etcd peer RTT | Latência observada na comunicação e replicação entre membros |
| WAL fsync | Tempo de persistência do Write-Ahead Log |
| Backend commit | Tempo de commit no armazenamento do backend |

Um teste de conectividade com baixa latência não é suficiente para validar a saúde do etcd.

---

### 9. Monitorando a disponibilidade e o desempenho do etcd

Como você já possui experiência com Prometheus e Grafana, vamos concentrar a análise nas métricas relevantes ao planejamento de alta disponibilidade.

#### 9.1. Latência de replicação entre membros

```promql
histogram_quantile(
  0.99,
  rate(etcd_network_peer_round_trip_time_seconds_bucket[5m])
)
```

A consulta calcula o percentil 99 da latência observada entre os membros do etcd.

Para visualizar o resultado em milissegundos:

```promql
1000 *
histogram_quantile(
  0.99,
  rate(etcd_network_peer_round_trip_time_seconds_bucket[5m])
)
```

Exemplo ilustrativo:

| Membro | P99 |
|---|---:|
| master-0 | 1,2 ms |
| master-1 | 1,5 ms |
| master-2 | 1,4 ms |

Se um membro passar a registrar 45 ms enquanto os demais permanecem abaixo de 2 ms, teremos uma assimetria que merece investigação, mesmo antes de ultrapassar a referência de 50 ms.

#### 9.2. Latência de fsync do WAL

```promql
1000 *
histogram_quantile(
  0.99,
  rate(etcd_disk_wal_fsync_duration_seconds_bucket[2m])
)
```

A consulta apresenta o percentil 99 do tempo necessário para sincronizar o WAL no armazenamento.

Exemplo:

| Membro | P99 fsync |
|---|---:|
| master-0 | 1,8 ms |
| master-1 | 2,1 ms |
| master-2 | 18,5 ms |

Nesse cenário, o armazenamento do `master-2` merece investigação prioritária.

#### 9.3. Latência do backend

```promql
1000 *
histogram_quantile(
  0.99,
  rate(etcd_disk_backend_commit_duration_seconds_bucket[5m])
)
```

Essa métrica complementa a análise da persistência do etcd.

#### 9.4. Mudanças de líder

```promql
increase(etcd_server_leader_changes_seen_total[1h])
```

A consulta permite acompanhar as mudanças de líder observadas pelos membros durante a última hora.

Mudanças ocasionais podem ocorrer durante determinados eventos operacionais.

Uma frequência elevada ou inesperada deve ser correlacionada com:

- Latência da rede.
- Problemas de armazenamento.
- Reinicializações.
- Indisponibilidade de servidores.
- Eventos de manutenção.

#### 9.5. Dashboard do OpenShift

O console do OpenShift disponibiliza dashboards do etcd.

```text
Observe
└── Dashboards
    └── etcd
```

A documentação orienta utilizar esse dashboard para acompanhar, entre outras informações, o comportamento do peer RTT.

> **Recomendação operacional:** estabeleça uma linha de base das métricas do etcd após a instalação do Management Cluster e antes da implantação dos Hosted Clusters. Posteriormente, compare o comportamento conforme a infraestrutura cresce.

---

### 10. Planejamento dos domínios de falha elétrica

A documentação do OpenShift estabelece a necessidade de planejar a tolerância a falhas e eliminar pontos únicos de falha. A topologia elétrica apresentada nesta seção é uma aplicação de engenharia desse princípio ao nosso ambiente, e não uma especificação elétrica obrigatória da Red Hat.

#### 10.1. Duas fontes conectadas à mesma distribuição

Considere um servidor com duas fontes de alimentação.

```mermaid
flowchart TB

    UPS[UPS]
    PDU[PDU única]

    PSU1[Fonte 1]
    PSU2[Fonte 2]

    SERVER[Servidor físico]

    UPS --> PDU

    PDU --> PSU1
    PDU --> PSU2

    PSU1 --> SERVER
    PSU2 --> SERVER
```

Uma falha individual de fonte poderá ser tolerada.

Uma falha na PDU compartilhada poderá interromper as duas fontes simultaneamente.

#### 10.2. Distribuição proposta com caminhos independentes

```mermaid
flowchart TB

    UPSA[Alimentação A]
    UPSB[Alimentação B]

    PDUA[PDU A]
    PDUB[PDU B]

    PSU1[Fonte 1]
    PSU2[Fonte 2]

    SERVER[Servidor físico]

    UPSA --> PDUA
    UPSB --> PDUB

    PDUA --> PSU1
    PDUB --> PSU2

    PSU1 --> SERVER
    PSU2 --> SERVER
```

O planejamento deve verificar a independência efetiva dos caminhos.

Possuir duas PDUs conectadas à mesma origem elétrica pode manter uma dependência comum em um nível superior.

#### 10.3. Matriz de inventário elétrico

| Servidor | Rack | Fonte 1 | Fonte 2 |
|---|---|---|---|
| master-0 | A | PDU-A1 | PDU-A2 |
| master-1 | B | PDU-B1 | PDU-B2 |
| master-2 | C | PDU-C1 | PDU-C2 |
| worker-0 | A | PDU-A1 | PDU-A2 |
| worker-1 | B | PDU-B1 | PDU-B2 |
| worker-2 | C | PDU-C1 | PDU-C2 |

O inventário deve permitir determinar quais componentes serão afetados por uma determinada falha elétrica.

---

### 11. Planejamento dos domínios de falha de rede

Na aula 3, estudamos a configuração das interfaces físicas e dos bonds.

Agora analisaremos esses componentes sob a perspectiva de alta disponibilidade.

#### 11.1. Bond conectado a um único switch

```mermaid
flowchart TB

    SERVER[Servidor físico]
    BOND[bond0]

    NIC1[eno1]
    NIC2[eno2]

    SW[Switch único]

    SERVER --> BOND

    BOND --> NIC1
    BOND --> NIC2

    NIC1 --> SW
    NIC2 --> SW
```

Essa configuração pode fornecer redundância de interface e cabeamento.

O switch continua sendo uma dependência compartilhada.

#### 11.2. Bond conectado a switches diferentes

```mermaid
flowchart TB

    SERVER[Servidor físico]
    BOND[bond0<br/>active-backup]

    NIC1[eno1]
    NIC2[eno2]

    SW1[Switch A]
    SW2[Switch B]

    FABRIC[Infraestrutura de rede]

    SERVER --> BOND

    BOND --> NIC1
    BOND --> NIC2

    NIC1 --> SW1
    NIC2 --> SW2

    SW1 --> FABRIC
    SW2 --> FABRIC
```

Essa será a proposta de conectividade para nossos servidores.

O comportamento efetivo durante falhas precisa ser validado de acordo com a configuração dos switches, do bond, das VLANs e dos mecanismos de detecção disponíveis.

#### 11.3. Elementos que precisam ser verificados

- As duas portas fornecem acesso às VLANs necessárias?
- As interfaces possuem MTU coerente?
- Os switches possuem caminhos de saída independentes?
- Existe uma dependência compartilhada nos uplinks?
- A perda de um switch preserva o acesso ao gateway?
- Os control plane nodes continuam se comunicando?
- A Baremetal Network continua acessível?
- A infraestrutura de storage continua alcançável?
- O acesso aos BMCs continua disponível?

#### 11.4. Risco de falhas além do link físico

Considere:

```mermaid
flowchart TB

    SERVER[Servidor]
    NIC[Interface com link ativo]
    SWITCH[Switch operacional]
    UPLINK[Uplink interrompido]
    CORE[Core de rede]

    SERVER --> NIC
    NIC --> SWITCH
    SWITCH --> UPLINK
    UPLINK -. Falha .-> CORE

    style UPLINK fill:#ffb3b3,color:#000
```

A interface física poderá continuar apresentando link ativo enquanto um equipamento ou caminho superior estiver indisponível.

Por isso, um projeto de alta disponibilidade precisa testar a conectividade de ponta a ponta.

A validação deve contemplar falhas de interfaces, switches, uplinks e caminhos de roteamento.

---

### 12. Alta disponibilidade da rede Out-of-Band

A rede dos BMCs possui uma finalidade diferente da rede utilizada pelo RHCOS e pelos workloads.

No nosso laboratório:

```text
Baremetal Network: 192.168.10.0/24
Rede Out-of-Band:  192.168.100.0/24
```

A infraestrutura Metal3 depende do acesso aos BMCs para executar operações de gerenciamento físico.

#### 12.1. Arquitetura

```mermaid
flowchart TB

    subgraph OCP["Management Cluster"]
        CBO[Cluster Baremetal Operator]
        BMO[Bare Metal Operator]
        IRONIC[Ironic]

        CBO --> BMO
        BMO --> IRONIC
    end

    ROUTER[Infraestrutura de roteamento]

    subgraph OOB["Rede de gerenciamento"]
        SW1[Switch OOB A]
        SW2[Switch OOB B]
        SW3[Switch OOB C]
    end

    IRONIC --> ROUTER

    ROUTER --> SW1
    ROUTER --> SW2
    ROUTER --> SW3

    SW1 --> BMC1[iDRAC Rack A]
    SW2 --> BMC2[iDRAC Rack B]
    SW3 --> BMC3[iDRAC Rack C]
```

#### 12.2. Falha da rede Out-of-Band

Os servidores físicos poderão continuar executando seus sistemas operacionais enquanto o gerenciamento remoto estiver indisponível.

Entretanto, poderão ser prejudicadas operações como:

- Inspeção de hardware.
- Gerenciamento de energia.
- Provisionamento de novos hosts.
- Reprovisionamento.
- Utilização de Virtual Media.
- Recuperação de servidores com problemas.

#### 12.3. Dependência de Virtual Media

A documentação do OpenShift 4.22 apresenta requisitos de acesso relacionados às portas:

| Porta | Finalidade |
|---|---|
| TCP 6180 | Comunicação relacionada ao gerenciamento e provisionamento Out-of-Band |
| TCP 6183 | Comunicação TLS necessária para Virtual Media |

O projeto precisa preservar os fluxos de gerenciamento necessários após o pivot, incluindo a comunicação com a infraestrutura dos control plane nodes.

Uma indisponibilidade na rede Out-of-Band poderá não ser imediatamente percebida pelos usuários das aplicações, mas reduzirá a capacidade operacional de recuperação da infraestrutura.

---

### 13. Alta disponibilidade do armazenamento

O storage constitui um dos domínios de falha mais relevantes para a arquitetura que estamos construindo.

Podemos distribuir perfeitamente os servidores entre três racks e ainda manter uma dependência comum de armazenamento.

#### 13.1. Storage compartilhado com dependência comum

```mermaid
flowchart TB

    subgraph RA["Rack A"]
        W0[worker-0]
        W3[worker-3]
    end

    subgraph RB["Rack B"]
        W1[worker-1]
        W4[worker-4]
    end

    subgraph RC["Rack C"]
        W2[worker-2]
        W5[worker-5]
    end

    STORAGE[Storage compartilhado]

    W0 --> STORAGE
    W3 --> STORAGE

    W1 --> STORAGE
    W4 --> STORAGE

    W2 --> STORAGE
    W5 --> STORAGE
```

Se todos os servidores dependerem de um mesmo serviço de armazenamento, uma falha nesse serviço poderá afetar workloads distribuídos pelos três racks.

A localização dos servidores de computação e a localização dos dados precisam ser analisadas conjuntamente.

#### 13.2. Diferentes consumidores de armazenamento

| Consumidor | Impacto potencial de indisponibilidade |
|---|---|
| Etcd do Management Cluster | Comprometimento do gerenciamento do cluster |
| Registry | Indisponibilidade de operações dependentes das imagens |
| Monitoramento | Perda de acesso a dados e histórico de métricas |
| Hosted Control Planes | Comprometimento dos componentes que dependem de armazenamento persistente |
| Discos de VMs | Indisponibilidade das máquinas virtuais afetadas |
| Aplicações com PVC | Indisponibilidade dos dados persistentes |

#### 13.3. Aspectos que precisam ser validados

- Redundância dos controladores de storage.
- Redundância das redes de armazenamento.
- Disponibilidade dos dados após perda de rack.
- Distribuição das réplicas de dados.
- Latência de leitura e escrita.
- Desempenho durante falhas.
- Acessibilidade dos volumes pelos servidores restantes.
- Capacidade disponível durante reconstruções.

A documentação de planejamento para clusters distribuídos entre datacenters estabelece que a solução de storage deve atender aos requisitos de acessibilidade, tolerância a falhas e alta disponibilidade entre os locais envolvidos.

A implementação específica dependerá da solução selecionada para o ambiente, como OpenShift Data Foundation ou uma solução externa de armazenamento.

---

### 14. Representando os Failure Domains no Kubernetes

Até agora, estudamos a distribuição física.

Precisamos disponibilizar essas informações ao scheduler para que os workloads possam utilizar a topologia planejada.

O OpenShift utiliza labels de topologia, incluindo:

```text
topology.kubernetes.io/region
topology.kubernetes.io/zone
kubernetes.io/hostname
```

#### 14.1. Diferença entre região, zona e host

| Label | Representação proposta |
|---|---|
| `topology.kubernetes.io/region` | Datacenter ou região |
| `topology.kubernetes.io/zone` | Rack ou domínio de disponibilidade |
| `kubernetes.io/hostname` | Servidor individual |

Para o nosso projeto:

```text
Region: dc-01

Zone: rack-a
Zone: rack-b
Zone: rack-c
```

A documentação específica de Hosted Control Planes 4.22 permite utilizar uma localização, nome de rack ou hostname como identificação de zona.

#### 14.2. Modelo lógico

```mermaid
flowchart TB

    REGION[Region dc-01]

    REGION --> ZA[Zone rack-a]
    REGION --> ZB[Zone rack-b]
    REGION --> ZC[Zone rack-c]

    ZA --> A1[master-0]
    ZA --> A2[infra-0]
    ZA --> A3[worker-0]
    ZA --> A4[worker-3]

    ZB --> B1[master-1]
    ZB --> B2[infra-1]
    ZB --> B3[worker-1]
    ZB --> B4[worker-4]

    ZC --> C1[master-2]
    ZC --> C2[infra-2]
    ZC --> C3[worker-2]
    ZC --> C4[worker-5]
```

Essa representação deverá refletir a localização física verdadeira dos equipamentos.

---

### 15. Configurando os labels de topologia

Antes de realizar qualquer alteração, consulte os labels existentes.

#### 15.1. Verificar a topologia atual

```bash
oc get nodes \
  -L topology.kubernetes.io/region \
  -L topology.kubernetes.io/zone
```

Exemplo de ambiente ainda sem classificação:

```text
NAME       STATUS   ROLES           REGION   ZONE
master-0   Ready    master
master-1   Ready    master
master-2   Ready    master
infra-0    Ready    infra
infra-1    Ready    infra
infra-2    Ready    infra
worker-0   Ready    worker
worker-1   Ready    worker
worker-2   Ready    worker
```

Os nomes dos nodes foram abreviados nos exemplos. Utilize os nomes exatos apresentados por `oc get nodes`.

#### 15.2. Configurar os equipamentos do Rack A

```bash
oc label node \
  master-0 \
  infra-0 \
  worker-0 \
  worker-3 \
  topology.kubernetes.io/zone=rack-a
```

#### 15.3. Configurar os equipamentos do Rack B

```bash
oc label node \
  master-1 \
  infra-1 \
  worker-1 \
  worker-4 \
  topology.kubernetes.io/zone=rack-b
```

#### 15.4. Configurar os equipamentos do Rack C

```bash
oc label node \
  master-2 \
  infra-2 \
  worker-2 \
  worker-5 \
  topology.kubernetes.io/zone=rack-c
```

#### 15.5. Configurar a região

Considerando que todos os equipamentos do laboratório pertencem ao mesmo datacenter:

```bash
oc label node \
  master-0 master-1 master-2 \
  infra-0 infra-1 infra-2 \
  worker-0 worker-1 worker-2 \
  worker-3 worker-4 worker-5 \
  topology.kubernetes.io/region=dc-01
```

Esses comandos pressupõem que os labels ainda não possuem valores conflitantes.

Em um ambiente existente, verifique previamente as dependências de workloads e storage que utilizam essas informações antes de alterar qualquer classificação.

#### 15.6. Validar o resultado

```bash
oc get nodes \
  -L topology.kubernetes.io/region \
  -L topology.kubernetes.io/zone
```

Exemplo:

```text
NAME       STATUS   ROLES           REGION   ZONE
master-0   Ready    master          dc-01    rack-a
master-1   Ready    master          dc-01    rack-b
master-2   Ready    master          dc-01    rack-c
infra-0    Ready    infra           dc-01    rack-a
infra-1    Ready    infra           dc-01    rack-b
infra-2    Ready    infra           dc-01    rack-c
worker-0   Ready    worker          dc-01    rack-a
worker-1   Ready    worker          dc-01    rack-b
worker-2   Ready    worker          dc-01    rack-c
worker-3   Ready    worker          dc-01    rack-a
worker-4   Ready    worker          dc-01    rack-b
worker-5   Ready    worker          dc-01    rack-c
```

---

### 16. Diferença entre labels de BareMetalHost, Machine e Node

Na aula anterior, utilizamos um exemplo de label no BareMetalHost:

```yaml
metadata:
  labels:
    rack: rack-a
```

Agora estamos utilizando no Node:

```yaml
metadata:
  labels:
    topology.kubernetes.io/zone: rack-a
```

Embora os dois representem o mesmo equipamento físico, esses labels pertencem a recursos diferentes.

| Recurso | Utilização |
|---|---|
| BareMetalHost | Inventário e identificação do equipamento físico |
| Machine | Identificação e gerenciamento da instância de infraestrutura |
| MachineSet | Configuração dos conjuntos de Machines |
| Node | Informações utilizadas pelo scheduler |
| Pod | Identificação dos workloads participantes das regras de distribuição |

#### 16.1. Exemplo de associação

```mermaid
flowchart LR

    BMH["BareMetalHost<br/>rack: rack-a"]

    M["Machine<br/>Gerenciamento da infraestrutura"]

    N["Node<br/>topology.kubernetes.io/zone=rack-a"]

    P[Pods]

    BMH --> M
    M --> N
    N --> P
```

Não devemos presumir que um label administrativo criado no BareMetalHost será automaticamente convertido em um label de topologia do Node.

É necessário verificar o recurso efetivamente utilizado pelo scheduler.

#### 16.2. Impacto durante a substituição de servidores

Considere que o `worker-0`, localizado no Rack A, seja substituído por um equipamento instalado no Rack C.

Se a identificação lógica continuar indicando:

```yaml
topology.kubernetes.io/zone: rack-a
```

O scheduler passará a tomar decisões com base em uma informação incorreta.

Portanto, a validação da topologia deve integrar o procedimento de aceite de novos servidores e substituições.

---

### 17. Distribuição de workloads com Topology Spread Constraints

O OpenShift disponibiliza o mecanismo `topologySpreadConstraints` para controlar a distribuição de Pods entre domínios de topologia.

Podemos utilizar esse mecanismo para distribuir réplicas entre:

- Servidores.
- Racks.
- Zonas.
- Regiões.
- Outros agrupamentos representados por labels de Node.

#### 17.1. Problema que desejamos resolver

Considere uma aplicação com três réplicas.

```mermaid
flowchart TB

    subgraph RA["Rack A"]
        W0[worker-0]
        W3[worker-3]

        P1[Pod 1]
        P2[Pod 2]
        P3[Pod 3]

        W0 --> P1
        W0 --> P2
        W3 --> P3
    end

    subgraph RB["Rack B"]
        W1[worker-1]
    end

    subgraph RC["Rack C"]
        W2[worker-2]
    end

    style RA fill:#ffdddd
```

Mesmo existindo três réplicas, a perda do Rack A afetaria todas elas nessa distribuição.

Nosso objetivo será obter:

```mermaid
flowchart TB

    subgraph RA["Rack A"]
        W0[worker-0]
        P1[Pod 1]
        W0 --> P1
    end

    subgraph RB["Rack B"]
        W1[worker-1]
        P2[Pod 2]
        W1 --> P2
    end

    subgraph RC["Rack C"]
        W2[worker-2]
        P3[Pod 3]
        W2 --> P3
    end
```

#### 17.2. Exemplo de Deployment

O exemplo abaixo é uma adaptação didática das configurações de Topology Spread Constraints apresentadas na documentação do OpenShift 4.22.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: exemplo-ha

spec:
  replicas: 3

  selector:
    matchLabels:
      app: exemplo-ha

  template:
    metadata:
      labels:
        app: exemplo-ha

    spec:
      topologySpreadConstraints:
        - maxSkew: 1

          topologyKey: topology.kubernetes.io/zone

          whenUnsatisfiable: DoNotSchedule

          labelSelector:
            matchLabels:
              app: exemplo-ha

      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault

      containers:
        - name: aplicacao
          image: docker.io/ocpqe/hello-pod

          securityContext:
            allowPrivilegeEscalation: false

            capabilities:
              drop:
                - ALL
```

A imagem utilizada corresponde ao exemplo da documentação. Para uma implantação real, utilize uma imagem disponível e aprovada no ambiente.

---

### 18. Entendendo os parâmetros das Topology Spread Constraints

#### 18.1. `topologyKey`

```yaml
topologyKey: topology.kubernetes.io/zone
```

Define qual informação dos Nodes será utilizada para determinar os domínios.

Em nosso ambiente:

```text
rack-a
rack-b
rack-c
```

Se utilizarmos:

```yaml
topologyKey: kubernetes.io/hostname
```

A distribuição será considerada no nível de servidores individuais.

#### 18.2. `labelSelector`

```yaml
labelSelector:
  matchLabels:
    app: exemplo-ha
```

Define os Pods que participarão do cálculo de distribuição.

O scheduler identifica as réplicas correspondentes ao seletor para avaliar a distribuição entre os domínios.

#### 18.3. `maxSkew`

```yaml
maxSkew: 1
```

Define a diferença máxima de distribuição permitida segundo o cálculo dos domínios elegíveis e a política configurada.

Considerando três zonas elegíveis e condições equivalentes:

| Réplicas | Rack A | Rack B | Rack C | Distribuição |
|---:|---:|---:|---:|---|
| 3 | 1 | 1 | 1 | Equilibrada |
| 4 | 2 | 1 | 1 | Equilibrada |
| 5 | 2 | 2 | 1 | Equilibrada |
| 6 | 2 | 2 | 2 | Equilibrada |
| 6 | 4 | 1 | 1 | Desequilibrada |
| 9 | 3 | 3 | 3 | Equilibrada |

A documentação informa que o valor padrão é 1 e que não pode ser utilizado o valor zero.

#### 18.4. `whenUnsatisfiable`

Esse campo define o comportamento quando a restrição não puder ser satisfeita.

**DoNotSchedule**

```yaml
whenUnsatisfiable: DoNotSchedule
```

O scheduler não poderá realizar um novo agendamento que viole a restrição.

**ScheduleAnyway**

```yaml
whenUnsatisfiable: ScheduleAnyway
```

O scheduler poderá realizar o agendamento, procurando favorecer uma distribuição mais equilibrada.

| Característica | DoNotSchedule | ScheduleAnyway |
|---|---|---|
| Natureza | Restrição obrigatória | Preferência |
| Distribuição | Mais restritiva | Flexível |
| Falta de capacidade | Pode resultar em Pods pendentes | Pode permitir distribuição desigual |
| Objetivo | Preservar a restrição | Favorecer o agendamento |

#### 18.5. Cuidado durante uma falha de zona

Imagine a perda de um rack inteiro.

A possibilidade de redistribuir uma terceira réplica pelos dois racks restantes dependerá dos domínios considerados elegíveis pelo scheduler, das demais restrições e da capacidade disponível.

Portanto, não devemos assumir que `maxSkew: 1` e `DoNotSchedule` garantem automaticamente a recuperação de todas as réplicas durante qualquer falha.

A política deve ser testada diante do cenário real de indisponibilidade.

---

### 19. Distribuição simultânea por rack e por servidor

Em alguns casos, desejamos distribuir as réplicas entre racks e também evitar concentração excessiva em um único servidor.

Podemos declarar múltiplas restrições de topologia.

Exemplo estrutural dentro do Pod template:

```yaml
spec:
  topologySpreadConstraints:

    - maxSkew: 1

      topologyKey: topology.kubernetes.io/zone

      whenUnsatisfiable: DoNotSchedule

      labelSelector:
        matchLabels:
          app: exemplo-ha

    - maxSkew: 1

      topologyKey: kubernetes.io/hostname

      whenUnsatisfiable: ScheduleAnyway

      labelSelector:
        matchLabels:
          app: exemplo-ha
```

Nesse exemplo, temos duas intenções:

1. Preservar a regra obrigatória de distribuição por zona.
2. Favorecer a distribuição entre servidores físicos.

A utilização combinada de restrições precisa considerar todos os recursos disponíveis e as demais regras de agendamento.

#### 19.1. Resultado desejado

```mermaid
flowchart TB

    subgraph RA["Rack A"]
        W0[worker-0]
        W3[worker-3]
        P1[Pod 1]
        P2[Pod 2]

        W0 --> P1
        W3 --> P2
    end

    subgraph RB["Rack B"]
        W1[worker-1]
        W4[worker-4]
        P3[Pod 3]
        P4[Pod 4]

        W1 --> P3
        W4 --> P4
    end

    subgraph RC["Rack C"]
        W2[worker-2]
        W5[worker-5]
        P5[Pod 5]
        P6[Pod 6]

        W2 --> P5
        W5 --> P6
    end
```

Essa distribuição constitui um resultado desejado em condições compatíveis de agendamento e capacidade.

---

### 20. Alta disponibilidade dos Hosted Control Planes

Essa é uma das seções mais importantes para o objetivo final do nosso treinamento.

O OpenShift 4.22 possui documentação específica sobre a identificação dos nodes do Management Cluster para execução dos Hosted Control Planes.

Entre os labels relevantes estão:

| Label | Finalidade |
|---|---|
| `hypershift.openshift.io/control-plane` | Identificar nodes destinados a Hosted Control Planes |
| `hypershift.openshift.io/cluster` | Identificar nodes dedicados a um Hosted Cluster específico |
| `node-role.kubernetes.io/infra` | Identificação do papel de infraestrutura |
| `topology.kubernetes.io/zone` | Identificação dos domínios de falha |

A documentação orienta utilizar zonas para distribuir componentes altamente disponíveis dos Hosted Control Planes entre diferentes domínios.

#### 20.1. Distribuição proposta dos infra nodes

| Node | Rack | Zone |
|---|---|---|
| infra-0 | A | rack-a |
| infra-1 | B | rack-b |
| infra-2 | C | rack-c |

Esses três servidores representam uma proposta de conjunto dedicado aos componentes dos Hosted Control Planes, condicionada ao dimensionamento efetivo de CPU, memória e armazenamento.

```mermaid
flowchart TB

    subgraph RA["Rack A"]
        I0[infra-0]
    end

    subgraph RB["Rack B"]
        I1[infra-1]
    end

    subgraph RC["Rack C"]
        I2[infra-2]
    end

    HCP[Hosted Control Plane A]

    HCP --> I0
    HCP --> I1
    HCP --> I2
```

#### 20.2. Identificar servidores destinados aos Hosted Control Planes

A documentação apresenta o label:

```text
hypershift.openshift.io/control-plane
```

Exemplo de configuração:

```bash
oc label node \
  infra-0 infra-1 infra-2 \
  hypershift.openshift.io/control-plane=true
```

O HyperShift utiliza labels, taints, tolerations e regras de afinidade para orientar o agendamento desses componentes.

O label sozinho não implementa isolamento completo dos servidores.

A configuração de dedicação desses equipamentos será aprofundada durante a instalação do HyperShift.

#### 20.3. Seleção dos infra nodes pelo HostedCluster

A documentação apresenta o seguinte fragmento:

```yaml
spec:
  nodeSelector:
    node-role.kubernetes.io/infra: ""
```

Esse seletor permite exigir que os componentes abrangidos pela configuração do Hosted Cluster sejam agendados em nodes com o papel indicado.

Para nosso projeto, devemos garantir que os infra nodes selecionados estejam distribuídos pelos três domínios físicos.

#### 20.4. Política de disponibilidade

A documentação informa que a utilização da política:

```yaml
controllerAvailabilityPolicy: HighlyAvailable
```

permite distribuir os Pods dos deployments de um Hosted Cluster entre diferentes domínios de falha utilizando:

```text
topology.kubernetes.io/zone
```

Essa distribuição entre domínios para os deployments do Hosted Cluster está disponível para control planes altamente disponíveis.

O valor `HighlyAvailable` é apresentado como padrão utilizado pela CLI `hcp` para essa opção na documentação consultada.

#### 20.5. Arquitetura desejada para múltiplos Hosted Clusters

Considere três Hosted Clusters:

```text
hcp-prod-01
hcp-prod-02
hcp-prod-03
```

Uma distribuição conceitual desejada para componentes replicados seria:

```mermaid
flowchart TB

    subgraph RA["Rack A — infra-0"]
        A1[HCP 01 - réplica A]
        A2[HCP 02 - réplica A]
        A3[HCP 03 - réplica A]
    end

    subgraph RB["Rack B — infra-1"]
        B1[HCP 01 - réplica B]
        B2[HCP 02 - réplica B]
        B3[HCP 03 - réplica B]
    end

    subgraph RC["Rack C — infra-2"]
        C1[HCP 01 - réplica C]
        C2[HCP 02 - réplica C]
        C3[HCP 03 - réplica C]
    end

    A1 <--> B1
    B1 <--> C1

    A2 <--> B2
    B2 <--> C2

    A3 <--> B3
    B3 <--> C3
```

O diagrama representa uma intenção de distribuição para componentes com três réplicas. Ele não significa que todos os componentes internos de um Hosted Control Plane possuam exatamente três réplicas ou o mesmo comportamento de scheduling.

#### 20.6. Perda de um rack

Quando o Rack A fica indisponível, cada Hosted Cluster perde parte dos componentes que estavam naquele rack.

Para os componentes corretamente replicados e distribuídos, continuarão existindo réplicas nos outros racks.

Ainda precisamos garantir:

- Disponibilidade do armazenamento.
- Capacidade nos infra nodes restantes.
- Acessibilidade dos endpoints.
- Preservação do quórum dos componentes que utilizam consenso.
- Funcionamento da infraestrutura do Management Cluster.

> **Conceito fundamental:** a alta disponibilidade do etcd do Management Cluster e a alta disponibilidade dos control planes hospedados precisam ser planejadas individualmente. Uma não garante automaticamente a outra.

---

### 21. Domínios de falha das máquinas virtuais dos Hosted Clusters

A futura arquitetura possuirá duas camadas distintas de distribuição de capacidade.

1. Componentes dos Hosted Control Planes executados como Pods.
2. Workers dos Hosted Clusters executados como máquinas virtuais.

Considere um Hosted Cluster com três workers virtuais.

#### 21.1. Distribuição inadequada

```mermaid
flowchart TB

    subgraph RA["Rack A"]
        W0[worker-0 físico]

        VM0[Worker VM 0]
        VM1[Worker VM 1]
        VM2[Worker VM 2]

        W0 --> VM0
        W0 --> VM1
        W0 --> VM2
    end

    subgraph RB["Rack B"]
        W1[worker-1 físico]
    end

    subgraph RC["Rack C"]
        W2[worker-2 físico]
    end
```

Nesse cenário, a perda de um servidor físico poderá afetar todos os workers virtuais do Hosted Cluster.

Mesmo que seu Hosted Control Plane permaneça disponível, as aplicações poderão perder toda a capacidade de execução.

#### 21.2. Distribuição física desejada

```mermaid
flowchart TB

    subgraph RA["Rack A"]
        W0[worker-0 físico]
        VM0[Worker VM 0]

        W0 --> VM0
    end

    subgraph RB["Rack B"]
        W1[worker-1 físico]
        VM1[Worker VM 1]

        W1 --> VM1
    end

    subgraph RC["Rack C"]
        W2[worker-2 físico]
        VM2[Worker VM 2]

        W2 --> VM2
    end
```

A perda de um rack afeta somente uma das três VMs nesse exemplo.

Os mecanismos específicos para orientar o placement das VMs KubeVirt e dos workers provisionados pelo HyperShift serão estudados nas respectivas fases.

Não devemos presumir que aplicar os labels de zona ao Management Cluster automaticamente implementará toda essa distribuição nas VMs e nos Hosted Clusters.

---

### 22. Dependências entre as diferentes camadas de alta disponibilidade

Em nossa arquitetura final, teremos várias decisões independentes de disponibilidade.

```mermaid
flowchart TB

    subgraph L1["Camada 1 — Infraestrutura física"]
        RACK[Racks]
        POWER[Energia]
        NET[Rede]
        STORAGE[Storage]
    end

    subgraph L2["Camada 2 — Management Cluster"]
        ETCD[Etcd]
        API[Kubernetes API]
        OPERATORS[Operators]
    end

    subgraph L3["Camada 3 — Plataforma"]
        VIRT[OpenShift Virtualization]
        HYP[HyperShift]
    end

    subgraph L4["Camada 4 — Hosted Clusters"]
        HCP[Hosted Control Planes]
        VMS[Workers virtuais]
    end

    subgraph L5["Camada 5 — Aplicações"]
        APPS[Aplicações e serviços]
    end

    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
```

Uma arquitetura completa precisa analisar cada camada.

| Camada | Pergunta de disponibilidade |
|---|---|
| Energia | A perda de uma alimentação interrompe vários servidores? |
| Rede | A perda de um switch interrompe a comunicação entre os masters? |
| Storage | Os dados permanecem acessíveis após a perda de um rack? |
| Management Cluster | O etcd mantém quórum? |
| Hosted Control Plane | Os componentes estão distribuídos? |
| Virtualização | Existe capacidade física remanescente? |
| Workers virtuais | As VMs estão distribuídas entre hosts? |
| Aplicações | As réplicas estão distribuídas entre workers virtuais? |

Essa análise evita que uma dependência física compartilhada invalide as decisões de alta disponibilidade tomadas nas camadas superiores.

---

### 23. Planejamento de capacidade para tolerância a falhas

Na aula anterior, estudamos a perda de capacidade durante a manutenção de um servidor.

Agora ampliaremos esse cálculo para a perda de um domínio inteiro.

#### 23.1. Configuração de referência

Consideraremos seis workers de virtualização homogêneos.

| Recurso | Por servidor | Total do cluster |
|---|---:|---:|
| CPU física para o exemplo | 64 | 384 |
| Memória | 512 GiB | 3.072 GiB |
| Servidores | 1 | 6 |

Os números são ilustrativos e representam capacidade bruta.

#### 23.2. Capacidade após falhas

| Situação | Workers disponíveis | CPU bruta | Memória bruta |
|---|---:|---:|---:|
| Operação normal | 6 | 384 | 3.072 GiB |
| Perda de um servidor | 5 | 320 | 2.560 GiB |
| Perda de um rack | 4 | 256 | 2.048 GiB |
| Perda de um rack e outro servidor | 3 | 192 | 1.536 GiB |
| Perda de dois racks | 2 | 128 | 1.024 GiB |

```mermaid
xychart-beta
    title "Capacidade física de memória após falhas"
    x-axis ["Normal", "1 servidor", "1 rack", "1 rack + 1 host", "2 racks"]
    y-axis "Memória GiB" 0 --> 3200
    bar [3072, 2560, 2048, 1536, 1024]
```

#### 23.3. Planejamento N+1

Se o objetivo for tolerar a perda de um servidor de um conjunto homogêneo de seis, teremos:

\[
Capacidade\ remanescente = \frac{5}{6}
\]

\[
Capacidade\ remanescente = 83,33\%
\]

A ocupação física máxima teórica compatível com essa perda seria de 83,33%, antes de considerar os demais consumos e restrições.

#### 23.4. Planejamento para perda de um rack

Cada rack possui dois servidores de virtualização.

\[
Capacidade\ remanescente = \frac{4}{6}
\]

\[
Capacidade\ remanescente = 66,67\%
\]

Para preservar a mesma demanda após a perda completa de um rack, precisamos dimensionar o ambiente considerando quatro servidores remanescentes.

| Critério | Reserva física mínima teórica |
|---|---:|
| Perda de um worker | 16,67% |
| Perda de um rack | 33,33% |
| Perda de um rack e manutenção adicional | 50% |

Esses percentuais são resultados aritméticos da topologia proposta. Eles não representam limites oficiais de utilização definidos pela Red Hat.

#### 23.5. Exemplo com demanda de 1.800 GiB

Considere que as VMs exijam, em conjunto, 1.800 GiB de memória.

Em operação normal:

\[
\frac{1800}{3072} \times 100 = 58,59\%
\]

Após a perda de um rack:

\[
\frac{1800}{2048} \times 100 = 87,89\%
\]

Teríamos 248 GiB brutos restantes.

Ainda precisaríamos descontar:

- Memória utilizada pelo RHCOS.
- Componentes do OpenShift.
- Componentes do OpenShift Virtualization.
- Overhead das máquinas virtuais.
- Reservas administrativas.
- Demais workloads.
- Restrições individuais de scheduling.

Portanto, os 248 GiB de diferença não representam necessariamente capacidade utilizável.

#### 23.6. Utilizar recursos alocáveis

Consulte a capacidade efetivamente exposta pelos nodes.

```bash
oc get nodes \
  -o custom-columns='NODE:.metadata.name,CPU:.status.allocatable.cpu,MEMORY:.status.allocatable.memory'
```

Exemplo ilustrativo:

```text
NODE       CPU      MEMORY
worker-0   62000m   510000000Ki
worker-1   62000m   510000000Ki
worker-2   62000m   510000000Ki
worker-3   62000m   510000000Ki
worker-4   62000m   510000000Ki
worker-5   62000m   510000000Ki
```

O planejamento de disponibilidade precisa considerar os recursos alocáveis e já comprometidos de cada domínio.

---

### 24. Alta disponibilidade em dois datacenters

Esse é um cenário bastante comum em ambientes corporativos.

Imagine que a organização possua dois datacenters:

```text
DC-A
DC-B
```

A equipe deseja instalar um único Management Cluster distribuído entre os dois locais.

#### 24.1. Distribuição 2 + 1

```mermaid
flowchart LR

    subgraph DCA["Datacenter A"]
        M0[master-0]
        M1[master-1]
    end

    subgraph DCB["Datacenter B"]
        M2[master-2]
    end

    M0 <--> M1
    M0 <--> M2
    M1 <--> M2
```

Temos:

```text
DC-A: 2 membros do etcd
DC-B: 1 membro do etcd
```

#### 24.2. Perda do DC-B

```text
Membros restantes: 2
Quórum necessário: 2
```

O consenso continua possível.

#### 24.3. Perda do DC-A

```text
Membros restantes: 1
Quórum necessário: 2
```

O consenso deixa de ser possível.

#### 24.4. Matriz de disponibilidade

| Evento | Membros restantes | Quórum |
|---|---:|---|
| Operação normal | 3 | Sim |
| Perda de master-0 | 2 | Sim |
| Perda de master-1 | 2 | Sim |
| Perda de master-2 | 2 | Sim |
| Perda do DC-A | 1 | Não |
| Perda do DC-B | 2 | Sim |

Essa topologia apresenta tolerância assimétrica à perda de sites.

Mesmo que os dois datacenters possuam a mesma capacidade computacional, a distribuição dos três membros do etcd determina qual lado possui maioria.

---

### 25. Alta disponibilidade em três datacenters

Para clusters distribuídos entre sites, a documentação do OpenShift 4.22 recomenda três locais, considerando um membro do control plane por site.

```mermaid
flowchart TB

    subgraph DCA["Datacenter A"]
        M0[master-0]
    end

    subgraph DCB["Datacenter B"]
        M1[master-1]
    end

    subgraph DCC["Datacenter C"]
        M2[master-2]
    end

    M0 <--> M1
    M1 <--> M2
    M0 <--> M2
```

#### 25.1. Matriz de disponibilidade

| Evento | Membros restantes | Quórum |
|---|---:|---|
| Perda do DC-A | 2 | Sim |
| Perda do DC-B | 2 | Sim |
| Perda do DC-C | 2 | Sim |
| Perda de dois sites | 1 | Não |

Essa distribuição permite preservar a maioria após a perda de qualquer um dos três sites, desde que os demais requisitos da arquitetura sejam atendidos.

#### 25.2. Requisitos de conectividade

Segundo a documentação de planejamento de clusters distribuídos entre datacenters:

- Deve existir conectividade IP direta entre os nodes.
- A MTU utilizada deve respeitar a menor MTU efetiva dos caminhos.
- A latência precisa atender aos requisitos do etcd e do armazenamento.
- É necessário planejar como o tráfego externo alcançará os serviços.
- A infraestrutura de armazenamento deve atender aos requisitos multisite.
- A distribuição dos workloads precisa considerar os domínios físicos.

A documentação também estabelece a necessidade de planejamento de Global Service Load Balancing externo ao OpenShift para conectividade externa aos serviços de control plane e Ingress nesse tipo de implantação.

#### 25.3. Storage em ambientes multisite

A documentação orienta considerar:

- Acessibilidade do armazenamento a partir de todos os locais necessários.
- Tolerância a falhas.
- Alta disponibilidade.
- Armazenamento de objetos para o Registry.
- Armazenamento persistente das aplicações.
- Discos de alto desempenho e baixa latência para o etcd.

> **Cuidado:** manter quórum do etcd durante uma perda de site não comprova que as VMs, volumes, aplicações e endpoints continuarão disponíveis.

#### 25.4. Limite de aplicação ao nosso projeto

As recomendações multisite apresentadas são da documentação geral de planejamento do OpenShift Container Platform 4.22.

Elas não constituem, isoladamente, uma validação de suporte para qualquer combinação de IPI Bare Metal, OpenShift Virtualization, armazenamento distribuído e Hosted Control Planes entre três datacenters.

A aprovação de uma arquitetura multisite completa exige a verificação das restrições de cada uma dessas tecnologias.

---

### 26. Failure Domains e manutenção dos nodes

A disponibilidade precisa ser analisada também durante operações planejadas.

Considere que o ambiente esteja operando normalmente com três racks.

```text
Rack A: 2 workers
Rack B: 2 workers
Rack C: 2 workers
```

Se os dois workers do Rack A forem colocados simultaneamente em manutenção, teremos uma redução de capacidade equivalente à perda completa daquele domínio de computação.

Se existir uma falha adicional no Rack B durante a manutenção, o ambiente poderá atingir uma condição crítica.

#### 26.1. Cenário de manutenção inadequadamente planejada

| Rack | Situação |
|---|---|
| A | Dois workers em manutenção |
| B | Um worker com falha |
| C | Dois workers operacionais |

Resultado:

```text
Workers originais: 6
Workers utilizáveis: 3
Capacidade bruta restante: 50%
```

#### 26.2. MachineConfigPools e zonas

A documentação de planejamento para ambientes Telco Core apresenta uma estratégia de organização dos workers em MachineConfigPools associados a zonas físicas.

Essa estratégia busca controlar o impacto das atualizações e permitir manutenção coordenada dos servidores.

O documento também ressalta que a atualização simultânea de todos os nodes de um pool depende:

- Da capacidade adicional disponível.
- Da distribuição dos workloads.
- Do tempo de drain.
- Das políticas de interrupção.
- Da capacidade das aplicações de manter os níveis de serviço.

Quando não existe capacidade suficiente, o valor de `maxUnavailable` precisa limitar a quantidade de nodes atualizados simultaneamente.

Essa orientação pertence ao contexto específico de planejamento Telco Core e será utilizada aqui como referência arquitetural. Ela não estabelece uma obrigação universal de criar um MachineConfigPool por rack.

#### 26.3. Diferença entre MachineSet e MachineConfigPool

| Recurso | Responsabilidade |
|---|---|
| BareMetalHost | Representar o hardware físico |
| Machine | Representar uma instância de infraestrutura |
| MachineSet | Controlar a quantidade de Machines |
| MachineConfigPool | Agrupar nodes para gerenciamento da configuração do sistema operacional |
| Topology Zone | Representar um domínio de agendamento |

É possível que diferentes agrupamentos coexistam.

Um servidor poderá pertencer simultaneamente a:

```text
MachineSet:          virtualization
MachineConfigPool:   worker
Topology Zone:       rack-a
Hardware Profile:    high-memory
```

Essas classificações desempenham funções independentes dentro da plataforma.

---

### 27. Como auditar a distribuição física e lógica do ambiente

Um dos procedimentos que devemos incorporar à operação é a validação periódica da topologia.

#### 27.1. Listar todos os nodes por zona

```bash
oc get nodes \
  -L topology.kubernetes.io/zone \
  --sort-by='.metadata.labels.topology\.kubernetes\.io/zone'
```

Uma alternativa utilizando `jq`:

```bash
oc get nodes -o json | jq -r '
  .items[]
  | [
      .metadata.name,
      (.metadata.labels["topology.kubernetes.io/region"] // "SEM-REGIAO"),
      (.metadata.labels["topology.kubernetes.io/zone"] // "SEM-ZONA")
    ]
  | @tsv
'
```

Resultado ilustrativo:

```text
master-0   dc-01   rack-a
master-1   dc-01   rack-b
master-2   dc-01   rack-c
infra-0    dc-01   rack-a
infra-1    dc-01   rack-b
infra-2    dc-01   rack-c
worker-0   dc-01   rack-a
worker-1   dc-01   rack-b
worker-2   dc-01   rack-c
```

#### 27.2. Contar nodes por domínio

```bash
oc get nodes -o json | jq '
  [.items[]
    | (.metadata.labels["topology.kubernetes.io/zone"] // "SEM-ZONA")
  ]
  | group_by(.)
  | map({
      zone: .[0],
      nodes: length
    })
'
```

Resultado esperado para o ambiente completo:

```json
[
  {
    "zone": "rack-a",
    "nodes": 4
  },
  {
    "zone": "rack-b",
    "nodes": 4
  },
  {
    "zone": "rack-c",
    "nodes": 4
  }
]
```

#### 27.3. Identificar nodes sem zona

```bash
oc get nodes -o json | jq -r '
  .items[]
  | select(
      .metadata.labels["topology.kubernetes.io/zone"] == null
    )
  | .metadata.name
'
```

No modelo planejado, esperamos que a consulta não retorne nenhum equipamento.

#### 27.4. Verificar os membros do etcd

```bash
oc get pods \
  -n openshift-etcd \
  -l k8s-app=etcd \
  -o wide
```

Correlacione os nodes apresentados com seus respectivos racks.

#### 27.5. Verificar a distribuição dos routers

```bash
oc get pods \
  -n openshift-ingress \
  -o wide
```

Analise se as réplicas dos componentes de ingresso estão concentradas em um único domínio.

#### 27.6. Verificar a distribuição do monitoramento

```bash
oc get pods \
  -n openshift-monitoring \
  -o wide
```

Observe particularmente os componentes replicados e as dependências de armazenamento.

#### 27.7. Verificar os componentes Metal3

```bash
oc get pods \
  -n openshift-machine-api \
  -o wide
```

Como estudamos na aula 7, o Cluster Baremetal Operator mantém a infraestrutura Metal3 em um dos control plane nodes.

É importante conhecer a localização atual dos componentes e verificar o estado de gerenciamento após eventos de manutenção.

Os comandos desta seção foram construídos como consultas operacionais de leitura sobre os recursos estudados. Os resultados precisam ser comparados com o inventário físico real.

---

### 28. Matriz de falhas do Management Cluster

Uma prática importante é documentar as falhas que o ambiente deve tolerar e os resultados esperados.

A tabela abaixo considera a arquitetura proposta de três racks, três masters, três infra nodes e seis workers.

| Evento | Impacto esperado | Disponibilidade esperada |
|---|---|---|
| Falha de uma NIC | Perda de um caminho de rede | Preservada se a redundância funcionar |
| Falha de uma fonte | Perda de redundância elétrica | Preservada se a outra alimentação permanecer disponível |
| Falha de um worker | Perda de um servidor de computação | Dependente da capacidade e dos workloads |
| Falha de um infra node | Perda de componentes hospedados naquele node | Dependente da distribuição das réplicas |
| Falha de um master | Dois membros do etcd disponíveis | Quórum preservado |
| Falha de dois masters | Um membro do etcd disponível | Quórum perdido |
| Falha do Rack A | Um master, um infra e dois workers indisponíveis | Quórum preservado, demais serviços condicionais |
| Falha de dois racks | Dois masters indisponíveis | Quórum perdido |
| Falha da rede Out-of-Band | Perda do gerenciamento físico | Workloads existentes podem continuar |
| Falha de um switch | Perda parcial ou total de conectividade | Dependente dos caminhos redundantes |
| Falha do storage compartilhado | Perda de acesso a volumes | Dependente da arquitetura de armazenamento |
| Falha completa do datacenter | Indisponibilidade dos três racks | Requer estratégia de recuperação externa |

Essa matriz poderá ser utilizada como ponto de partida para os critérios de aceite da infraestrutura.

---

### 29. Planejamento de testes de alta disponibilidade

A existência de uma arquitetura planejada precisa ser acompanhada de testes controlados.

Os testes abaixo constituem um plano de validação proposto para ambiente de laboratório ou janelas de manutenção devidamente preparadas.

Não devem ser executados simultaneamente nem durante uma condição de degradação não resolvida.

#### 29.1. Teste 1 — Falha de uma interface física

**Objetivo:** verificar se o bond mantém comunicação após a perda de uma interface.

Observar:

- Estado do Node.
- Conectividade com a API.
- Comunicação entre nodes.
- Acesso ao storage.
- Comportamento dos workloads.
- Tempo de recuperação.

#### 29.2. Teste 2 — Falha de um switch

**Objetivo:** validar a independência dos caminhos físicos.

Observar:

- Conectividade entre racks.
- Comunicação dos membros do etcd.
- Disponibilidade do gateway.
- Disponibilidade dos endpoints.
- Acesso aos servidores de armazenamento.

#### 29.3. Teste 3 — Manutenção de um worker

**Objetivo:** verificar se a capacidade remanescente permite evacuar os workloads.

Observar:

- Tempo de drain.
- Pods pendentes.
- PodDisruptionBudgets.
- Utilização de CPU e memória.
- Futuramente, comportamento das máquinas virtuais.

#### 29.4. Teste 4 — Indisponibilidade de um control plane node

**Objetivo:** validar a continuidade do gerenciamento com dois membros do etcd.

Antes do teste:

- Confirmar saúde dos três membros.
- Confirmar disponibilidade do backup do etcd.
- Garantir ausência de outra manutenção do control plane.
- Definir um procedimento de retorno.

Durante o teste, acompanhar:

```bash
oc get nodes
```

```bash
oc get clusteroperators
```

```bash
oc get pods \
  -n openshift-etcd \
  -l k8s-app=etcd \
  -o wide
```

Também devem ser acompanhadas as métricas de eleição de líder e latência do etcd.

#### 29.5. Teste 5 — Indisponibilidade de um domínio completo

**Objetivo:** validar o comportamento do ambiente diante da perda planejada de um rack.

Esse teste possui impacto potencial muito superior aos anteriores.

Ele deve ocorrer somente após a validação individual de:

- Servidores.
- Rede.
- Energia.
- Armazenamento.
- Distribuição de workloads.
- Quórum.
- Capacidade remanescente.
- Procedimentos de recuperação.

O resultado precisa ser documentado por camada, evitando considerar o teste bem-sucedido somente porque a API permaneceu acessível.

---

### 30. Arquitetura final de alta disponibilidade proposta

O diagrama abaixo consolida a visão física e lógica do ambiente que queremos alcançar ao longo do treinamento.

```mermaid
flowchart TB

    CLIENT[Administradores e usuários]

    ENDPOINTS[DNS e balanceamento de carga]

    CLIENT --> ENDPOINTS

    subgraph MGMT["Management Cluster — OpenShift 4.22"]

        subgraph RA["Failure Domain A — Rack A"]

            M0[master-0<br/>etcd 0]

            I0[infra-0<br/>Hosted Control Planes]

            W0[worker-0<br/>Virtualization]

            W3[worker-3<br/>Virtualization]

        end

        subgraph RB["Failure Domain B — Rack B"]

            M1[master-1<br/>etcd 1]

            I1[infra-1<br/>Hosted Control Planes]

            W1[worker-1<br/>Virtualization]

            W4[worker-4<br/>Virtualization]

        end

        subgraph RC["Failure Domain C — Rack C"]

            M2[master-2<br/>etcd 2]

            I2[infra-2<br/>Hosted Control Planes]

            W2[worker-2<br/>Virtualization]

            W5[worker-5<br/>Virtualization]

        end

        M0 <--> M1
        M1 <--> M2
        M0 <--> M2

    end

    ENDPOINTS --> MGMT

    NETWORK[Infraestrutura de rede redundante]
    STORAGE[Armazenamento de alta disponibilidade]
    OOB[Gerenciamento Out-of-Band]

    MGMT --- NETWORK
    MGMT --- STORAGE
    MGMT --- OOB
```

A arquitetura deverá garantir que:

- Cada rack possua um membro do control plane.
- Cada rack possua capacidade para hospedar componentes dos Hosted Control Planes.
- Cada rack possua capacidade de virtualização.
- A perda de um rack preserve o quórum do Management Cluster.
- A capacidade remanescente seja dimensionada para os workloads críticos.
- A topologia lógica represente a localização física.
- Os caminhos de rede e armazenamento sejam avaliados de ponta a ponta.
- O gerenciamento Out-of-Band permaneça disponível nas condições previstas.

O conjunto representa uma proposta de arquitetura de referência, cuja validação definitiva dependerá do hardware e das soluções de rede e armazenamento selecionadas.

---

### 31. Checklist de planejamento de alta disponibilidade

#### 31.1. Distribuição física

- [ ] Inventário físico atualizado.
- [ ] Racks identificados.
- [ ] Domínios de falha documentados.
- [ ] Um master por domínio planejado.
- [ ] Infra nodes distribuídos.
- [ ] Workers de virtualização distribuídos.
- [ ] Servidores de contingência identificados.

#### 31.2. Energia

- [ ] Fontes redundantes.
- [ ] Caminhos elétricos independentes.
- [ ] PDUs identificadas.
- [ ] Dependências elétricas compartilhadas conhecidas.
- [ ] Impacto da perda de alimentação documentado.

#### 31.3. Rede

- [ ] Interfaces redundantes.
- [ ] Bonds configurados.
- [ ] Switches independentes.
- [ ] Uplinks avaliados.
- [ ] VLANs disponíveis nos caminhos redundantes.
- [ ] MTU consistente.
- [ ] Comunicação entre racks validada.
- [ ] Rede Out-of-Band disponível.
- [ ] Fluxos de Virtual Media disponíveis.

#### 31.4. Control plane

- [ ] Três membros do etcd disponíveis.
- [ ] Quórum validado.
- [ ] Latência de rede monitorada.
- [ ] P99 de fsync do WAL validado.
- [ ] Mudanças de líder monitoradas.
- [ ] Storage dos masters adequado.
- [ ] Backup do etcd disponível.

#### 31.5. Topologia e scheduling

- [ ] Labels de zona configurados.
- [ ] Labels de região configurados conforme planejamento.
- [ ] Correspondência entre labels e localização física.
- [ ] Distribuição dos serviços críticos verificada.
- [ ] Topology Spread Constraints avaliadas.
- [ ] Políticas de disponibilidade testadas.

#### 31.6. Capacidade

- [ ] Capacidade bruta documentada.
- [ ] Recursos alocáveis conhecidos.
- [ ] Consumo atual identificado.
- [ ] Capacidade após perda de um worker calculada.
- [ ] Capacidade após perda de um rack calculada.
- [ ] Recursos para manutenção simultânea avaliados.
- [ ] Dependências de armazenamento consideradas.

#### 31.7. Preparação para Hosted Control Planes

- [ ] Infra nodes distribuídos entre domínios.
- [ ] Estratégia de dedicação dos nodes planejada.
- [ ] Topologia dos Hosted Control Planes definida.
- [ ] Capacidade para componentes replicados dimensionada.
- [ ] Distribuição física das futuras VMs planejada.
- [ ] Impactos de falhas compartilhadas identificados.

---

### 32. Conhecimentos necessários antes de avançar

Ao concluir esta aula, você deverá conseguir responder às seguintes questões.

**Arquitetura física**

- O que caracteriza um Failure Domain?
- Por que três servidores no mesmo rack podem representar uma disponibilidade insuficiente?
- Como identificar dependências compartilhadas de energia, rede e armazenamento?
- Qual é o impacto da perda de um rack na arquitetura proposta?

**Control plane**

- Como calcular o quórum do etcd?
- O que acontece durante uma partição de rede 2 + 1?
- Por que um servidor ligado pode estar indisponível para o consenso?
- Quais métricas permitem avaliar a estabilidade do etcd?
- Por que uma distribuição entre dois datacenters pode apresentar tolerância assimétrica?

**Topologia Kubernetes**

- Qual é a diferença entre labels do BareMetalHost e do Node?
- Como representar racks utilizando `topology.kubernetes.io/zone`?
- Qual é a função do `maxSkew`?
- Quando utilizar `DoNotSchedule` ou `ScheduleAnyway`?
- Como validar se a distribuição lógica corresponde à distribuição física?

**OpenShift Virtualization e Hosted Control Planes**

- Como distribuir os componentes dos Hosted Control Planes?
- Como reduzir a concentração de workers virtuais em um único servidor?
- Qual é a capacidade necessária para tolerar a perda de um rack?
- Quais dependências precisam ser preservadas para que os Hosted Clusters continuem disponíveis?

O conhecimento central desta aula é que a disponibilidade da arquitetura depende da correspondência entre a infraestrutura física, a representação lógica dos domínios de falha, as decisões de agendamento e a capacidade efetivamente disponível após cada cenário de indisponibilidade.

---

### Referências oficiais consultadas

**Red Hat OpenShift Container Platform 4.22**

#### Failure Domains e alta disponibilidade

- [Spread the control plane across failure domains](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-spread_the_control_plane_across_failure_domains_con)
- [Failure domain platform support and configuration](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-cpmso_failure_domains_provider)
- [Node requirements — Bare Metal IPI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-node_requirements_verify_bare_metal_ipi_prerequisites)

#### Planejamento de clusters distribuídos entre datacenters

- [Deploy clusters across data centers](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-deploy_clusters_across_data_centers_con)
- [Requirements for etcd, networking, and storage](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-etcd_requirements_etcd_hardware_span)
- [Site recommendations for multisite clusters](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-etcd_site_recommendations_span)
- [Workload placement considerations](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-etcd_workload_placement_considerations_span)

#### Desempenho e disponibilidade do etcd

- [Cluster latency requirements for etcd](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-recommended_cluster_latency_etcd_2)
- [Validate the hardware for etcd](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-etcd_verify_hardware)
- [How etcd peer round-trip time affects performance](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-etcd_peer_round_trip)
- [Key performance metrics](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-observability_key_performance_metrics)

#### Scheduling e distribuição de workloads

- [Example configurations for pod topology spread constraints](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-nodes_scheduler_pod_topology_spread_constraints_examples)
- [Zones — Telco Core deployment planning](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-telco_core_zones)
- [Deployment planning — Telco Core](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-telco_core_deployment_planning)

#### Hosted Control Planes

- [Label management cluster nodes — Hosted Control Planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_labels_taints)
- [Label management cluster nodes — Multicluster](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/multi_cluster-hcp_labels_taints_2)

#### Infraestrutura Bare Metal

- [Cluster Baremetal Operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-cluster_bare_metal_operator_capability)
- [Configuring host network interfaces for dual-port NIC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_dual_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)
- [Port access for the out-of-band management IP address](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_out_of_band_verify_bare_metal_ipi_prerequisites)

---

<a name="aula-10"></a>

## Aula 10 — Troubleshooting da instalação e do provisionamento IPI Bare Metal

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

**Versão de referência:** Red Hat OpenShift Container Platform 4.22.

---

### 1. Objetivos da aula

Nas aulas anteriores, estudamos a arquitetura de instalação IPI Bare Metal, a preparação do provisioner, o funcionamento do Ironic, a administração dos servidores físicos e a distribuição da infraestrutura entre domínios de falha.

Nesta aula, vamos consolidar esses conhecimentos sob a perspectiva de troubleshooting.

O objetivo é desenvolver a capacidade de identificar em qual camada ocorreu uma falha, quais componentes precisam ser investigados e como interpretar as evidências disponíveis durante a instalação e o provisionamento de servidores físicos.

Ao final desta aula, você deverá compreender como diagnosticar:

- Falhas de processamento do `install-config.yaml`.
- Problemas na criação da Bootstrap VM.
- Falhas do Libvirt e da bridge `baremetal`.
- Problemas de conectividade da Bootstrap VM.
- Falhas de inicialização dos containers de provisionamento.
- Problemas de comunicação com os BMCs.
- Falhas de autenticação e certificados Redfish.
- Problemas de montagem de Virtual Media.
- Falhas de inspeção de hardware.
- Problemas de seleção e preparação dos discos.
- Falhas de download e instalação do RHCOS.
- Problemas de IP estático e bonds.
- Falhas de inicialização do control plane.
- Problemas durante o pivot.
- Falhas de provisionamento após a instalação.
- Coleta de evidências para troubleshooting e abertura de chamados.

Manteremos como referência a infraestrutura utilizada durante toda a Fase 2.

| Componente | Configuração |
|---|---|
| OpenShift | 4.22 |
| Plataforma | IPI Bare Metal |
| Provisioner | RHEL 9.8 |
| Fabricante | Dell PowerEdge |
| BMC | Dell iDRAC |
| Boot remoto | Redfish Virtual Media |
| Provisioning Network | Disabled |
| Endereçamento | IP estático |
| DHCP | Ausente |
| Bond | Active-backup |
| Baremetal Network | `192.168.10.0/24` |
| Rede Out-of-Band | `192.168.100.0/24` |
| Provisioner | `192.168.10.7` |
| Bootstrap VM | `192.168.10.8` |
| API VIP | `192.168.10.5` |
| Ingress VIP | `192.168.10.6` |

> **Nota sobre os exemplos:** os resultados apresentados representam situações ilustrativas de diagnóstico. Os comandos não foram executados contra uma infraestrutura física real. Os nomes dos recursos, interfaces, containers e endereços devem ser confirmados durante a investigação.

---

### 2. Metodologia de troubleshooting para IPI Bare Metal

No VMware, quando uma instalação IPI apresenta problemas, você provavelmente começa investigando elementos como:

- Comunicação com o vCenter.
- Permissões.
- Templates.
- Datastores.
- Port Groups.
- Criação das máquinas virtuais.
- Inicialização do RHCOS.
- Bootstrap.
- Disponibilidade da API.

No Bare Metal, algumas dessas etapas são substituídas por operações sobre o hardware físico.

| VMware IPI | Bare Metal IPI |
|---|---|
| Comunicação com vCenter | Comunicação com BMCs |
| Permissões no vCenter | Credenciais e permissões do iDRAC |
| Criação da Bootstrap VM no VMware | Criação da Bootstrap VM pelo Libvirt |
| Port Group | Bridge Linux, interfaces e VLANs |
| Template de VM | Imagens de provisionamento do RHCOS |
| Criação de disco virtual | Seleção e preparação do disco físico |
| Power-on da VM | Gerenciamento de energia pelo BMC |
| Boot da VM | Boot físico por Virtual Media |
| Diagnóstico pelo console da VM | Diagnóstico pelo console remoto do BMC |

A metodologia que utilizaremos consiste em identificar **a última operação concluída com sucesso e a primeira operação que não foi concluída**.

Essa identificação reduz significativamente o número de componentes que precisam ser investigados.

---

### 3. Mapa completo das etapas da instalação

Antes de começar o troubleshooting, precisamos visualizar o processo de instalação como uma sequência de etapas observáveis.

```mermaid
flowchart TD

    A[Processamento do install-config.yaml]
    B[Preparação dos artefatos]
    C[Criação da Bootstrap VM]
    D[Configuração da rede do bootstrap]
    E[Inicialização dos serviços Metal3]
    F[Validação dos BMCs]
    G[Montagem de Virtual Media]
    H[Boot dos servidores físicos]
    I[Inicialização do IPA]
    J[Inspeção de hardware]
    K[Cleaning e preparação]
    L[Instalação do RHCOS]
    M[Boot pelo disco local]
    N[Processamento do Ignition]
    O[Inicialização do control plane]
    P[Disponibilidade da API]
    Q[Pivot]
    R[Provisionamento restante dos workers]
    S[Estabilização dos Operators]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I
    I --> J --> K --> L --> M
    M --> N --> O --> P --> Q
    Q --> R --> S
```

Essa representação mostra o fluxo funcional de diagnóstico. Na implementação real, determinadas operações acontecem simultaneamente ou possuem sobreposição entre as etapas.

#### 3.1. Principais pontos de controle

| Etapa | Evidência esperada |
|---|---|
| Processamento da configuração | Instalador avança sem erro de configuração |
| Criação do bootstrap | VM aparece no Libvirt |
| Rede do bootstrap | VM possui IP e conectividade |
| Serviços Metal3 | Containers correspondentes inicializados |
| Registro dos hosts | Ironic consegue validar os BMCs |
| Virtual Media | Mídia apresentada ao servidor |
| Boot físico | Console mostra inicialização do ambiente de provisionamento |
| Inspeção | Informações de hardware disponíveis |
| Provisionamento | Imagem gravada no disco |
| Inicialização do RHCOS | Servidor inicializa pelo armazenamento local |
| Control plane | API torna-se acessível |
| Pivot | Gerenciamento transferido ao cluster |
| Conclusão | Nodes e Operators estabilizados |

---

### 4. Onde realizar o troubleshooting?

Um dos erros mais comuns durante a investigação de uma instalação Bare Metal é consultar os logs corretos no lugar errado.

A infraestrutura de gerenciamento muda ao longo do ciclo de vida.

#### 4.1. Durante a instalação, antes do pivot

```mermaid
flowchart TB

    subgraph PROV["Provisioner RHEL 9.8"]
        INSTALL[Instalador]
        LIB[Libvirt]
        NM[NMState e bridge]

        subgraph BOOT["Bootstrap VM"]
            SYS[Systemd]
            PODMAN[Podman]
            IRONIC[Ironic]
            HTTP[Serviços de imagens]
            BMO[Bare Metal Operator]

            SYS --> PODMAN
            PODMAN --> IRONIC
            PODMAN --> HTTP
            PODMAN --> BMO
        end

        INSTALL --> LIB
        LIB --> BOOT
    end

    IRONIC --> BMC[BMC dos servidores]
    BMC --> HW[Hardware físico]
```

Nesse momento, utilizaremos principalmente:

```text
virsh
nmstatectl
ssh
journalctl
podman
```

A API do OpenShift ainda poderá estar indisponível.

#### 4.2. Após o pivot

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        subgraph NS["openshift-machine-api"]
            MS[MachineSet]
            M[Machine]
            BMH[BareMetalHost]
            METAL[Metal3]
            BMO[Bare Metal Operator]
            IRONIC[Ironic]

            MS --> M
            M --> BMH
            METAL --> BMO
            METAL --> IRONIC
            BMO --> BMH
            BMO --> IRONIC
        end

    end

    IRONIC --> BMC[BMC]
    BMC --> SERVER[Servidor físico]
```

Nesse momento, utilizaremos principalmente:

```text
oc get
oc describe
oc logs
oc get events
oc adm must-gather
```

#### 4.3. Matriz de investigação

| Componente | Antes do pivot | Após o pivot |
|---|---|---|
| Instalador | Provisioner | Logs e artefatos preservados |
| Bootstrap VM | Libvirt | Normalmente removida |
| Ironic | Containers na Bootstrap VM | Infraestrutura Metal3 do cluster |
| BMO | Infraestrutura temporária | Cluster |
| BMC | Console remoto do fabricante | Console remoto do fabricante |
| Servidor físico | Console e ambiente de provisionamento | RHCOS, BMH, Machine e Node |
| API | Em inicialização | API do Management Cluster |

> **Conceito fundamental:** a ausência da Bootstrap VM pode representar uma falha no começo da instalação ou o comportamento esperado após a conclusão do pivot.

---

### 5. Particularidades do nosso cenário sem Provisioning Network

A documentação do OpenShift 4.22 apresenta diferentes fluxos de troubleshooting para instalações Bare Metal.

Uma das ressalvas explícitas é que determinados fluxogramas de troubleshooting da Bootstrap VM pressupõem a existência de uma Provisioning Network.

Nosso ambiente utiliza:

```yaml
platform:
  baremetal:
    provisioningNetwork: Disabled
```

Também utilizamos Redfish Virtual Media e endereçamento estático.

Portanto, precisamos interpretar os procedimentos de acordo com essa topologia.

#### 5.1. Diferenças de diagnóstico

| Componente | Instalação tradicional com PXE | Nosso ambiente |
|---|---|---|
| Provisioning Network | Presente | Disabled |
| Bootstrap IP privado de provisioning | Pode existir | Não utilizado |
| Bridge `provisioning` | Utilizada conforme configuração | Não necessária neste cenário |
| DHCP de provisioning | Utilizado conforme arquitetura | Não utilizado |
| PXE | Utilizado | Não utilizado |
| Virtual Media | Opcional conforme plataforma | Utilizado |
| Configuração estática | Dependente do ambiente | Obrigatória no laboratório |
| Redfish | Dependente do hardware | Dell iDRAC |

#### 5.2. Aplicação prática

Se encontrarmos um procedimento que utiliza:

```bash
ssh core@172.22.0.2
```

Precisaremos adaptar o endereço para a rede utilizada pela Bootstrap VM.

Em nosso exemplo:

```bash
ssh core@192.168.10.8
```

Da mesma forma, a ausência de um servidor DHCP da Provisioning Network não constitui uma falha em nosso projeto.

---

### 6. Etapa 1 — Troubleshooting do install-config.yaml

Falhas que ocorrem muito cedo no processo de deployment frequentemente estão relacionadas ao arquivo de configuração da instalação.

A documentação orienta iniciar a investigação verificando:

- Sintaxe YAML.
- Parâmetros da configuração.
- Definição das imagens.
- Disponibilidade das imagens do RHCOS.

#### 6.1. Sintomas comuns

- Instalador encerra imediatamente.
- Não existe Bootstrap VM.
- Não existem operações nos BMCs.
- O instalador apresenta erros de interpretação de parâmetros.
- A obtenção de imagens falha.

#### 6.2. Revisão estrutural do arquivo

No nosso ambiente, revise especialmente:

```yaml
apiVersion: v1

baseDomain: example.com

metadata:
  name: mgmt-01

platform:
  baremetal:
    provisioningNetwork: Disabled

    apiVIPs:
      - 192.168.10.5

    ingressVIPs:
      - 192.168.10.6
```

E os seguintes parâmetros:

| Parâmetro | Verificação |
|---|---|
| `baseDomain` | Domínio correspondente ao DNS |
| `metadata.name` | Nome correto do cluster |
| `machineNetwork` | Rede física correta |
| `apiVIPs` | Endereço reservado para API |
| `ingressVIPs` | Endereço reservado para Ingress |
| `provisioningNetwork` | Compatível com Virtual Media |
| `bootstrapExternalStaticIP` | Endereço estático do bootstrap |
| `bootstrapExternalStaticGateway` | Gateway correto |
| `bootstrapExternalStaticDNS` | Servidor DNS correto |
| `bootMACAddress` | MAC exclusivo e correto |
| `rootDeviceHints` | Identificação do disco |
| `bmc.address` | Protocolo e caminho Redfish |
| `networkConfig` | Configuração NMState |
| `sshKey` | Chave pública correspondente |
| `pullSecret` | Conteúdo válido |

#### 6.3. Atenção à validação NMState

Como estudamos nas aulas anteriores, a documentação alerta que o instalador não verifica a sintaxe NMState presente no `networkConfig`.

Um arquivo pode passar pelas verificações iniciais e falhar posteriormente durante a configuração das interfaces físicas.

Extraia a configuração de cada host para um arquivo NMState independente e utilize:

```bash
nmstatectl gc master-0-network.yaml
```

```bash
nmstatectl gc master-1-network.yaml
```

```bash
nmstatectl gc master-2-network.yaml
```

O comando verifica a capacidade do NMState de processar o estado declarado e gerar as configurações correspondentes.

Ele não valida a existência física das interfaces, a configuração dos switches ou a disponibilidade dos endereços IP.

---

### 7. Etapa 2 — Troubleshooting da obtenção das imagens RHCOS

O processo de instalação depende da disponibilidade das imagens necessárias para criar o bootstrap e provisionar os equipamentos.

A documentação apresenta exemplos de configurações com imagens disponibilizadas em servidores HTTP internos.

```yaml
bootstrapOSImage: "<URL_DA_IMAGEM_DO_BOOTSTRAP>"

clusterOSImage: "<URL_DA_IMAGEM_DO_CLUSTER>"
```

A presença e a utilização desses parâmetros dependerão da configuração adotada.

Não reutilize os nomes antigos das imagens presentes em exemplos históricos da documentação. Utilize as imagens correspondentes à release efetivamente selecionada.

#### 7.1. Diferença entre as imagens

| Imagem | Finalidade |
|---|---|
| Imagem do bootstrap | Inicializar a Bootstrap VM |
| Imagem de provisionamento | Instalar o RHCOS nos servidores físicos |
| Imagens dos componentes OpenShift | Executar os serviços da plataforma |

#### 7.2. Testar uma imagem disponibilizada por HTTP

Quando a instalação utiliza uma URL explícita de imagem, a documentação apresenta uma verificação com `curl`.

Exemplo adaptado:

```bash
curl -s \
  -o /dev/null \
  -I \
  -w "%{http_code}\n" \
  "<URL_REAL_DA_IMAGEM_RHCOS>"
```

Resultado esperado:

```text
200
```

Um retorno HTTP `200` indica uma resposta válida do servidor para a requisição realizada.

Essa verificação isolada não comprova a integridade da imagem, nem a disponibilidade de todas as demais dependências de download.

#### 7.3. Interpretando diferentes pontos de acesso

Considere:

```mermaid
flowchart LR

    P[Provisioner]

    B[Bootstrap VM]

    HTTP[Servidor HTTP de imagens]

    P -->|HTTP 200| HTTP

    B -. Sem conectividade .-> HTTP
```

Uma imagem pode estar acessível pelo provisioner e continuar inacessível pela Bootstrap VM.

Por isso, sempre que possível, repita a validação a partir do componente que apresentou o erro.

#### 7.4. Verificar o downloader na Bootstrap VM

A página de inspeção de logs apresenta:

```bash
sudo podman logs -f coreos-downloader
```

Antes de utilizar esse nome, confirme os containers efetivamente presentes:

```bash
sudo podman ps
```

A documentação 4.22 contém exemplos de procedimentos que podem apresentar nomes e imagens de implementações anteriores. Utilize o inventário real dos containers para direcionar o diagnóstico.

Investigue principalmente:

- URL incorreta.
- Imagem indisponível.
- Falha de resolução DNS.
- Falta de conectividade com o registry.
- Problemas de autenticação.
- Falhas de validação da imagem.

---

### 8. Etapa 3 — Bootstrap VM não foi criada

#### 8.1. Sintoma

O instalador foi iniciado:

```bash
./openshift-baremetal-install \
  --dir ~/clusterconfigs \
  --log-level debug \
  create cluster
```

Após o período inicial, a VM não aparece.

A documentação orienta verificar o funcionamento da Bootstrap VM aproximadamente 10 a 15 minutos após iniciar o programa de instalação.

Execute no provisioner:

```bash
sudo virsh list
```

Resultado esperado:

```text
 Id   Name                           State
------------------------------------------------
 12   mgmt-01-xf6fq-bootstrap        running
```

O identificador intermediário é gerado durante a instalação.

#### 8.2. Se nenhuma VM aparecer

Considere a seguinte árvore de diagnóstico:

```mermaid
flowchart TD

    A[Bootstrap VM ausente]

    A --> B{Instalador avançou até<br/>a criação da VM?}

    B -->|Não| C[Investigar configuração e imagens]

    B -->|Sim| D[Investigar Libvirt]

    D --> E[Verificar sockets]
    D --> F[Verificar permissões]
    D --> G[Verificar storage pool]
    D --> H[Verificar bridge baremetal]

    E --> I[Correlacionar com logs do instalador]
    F --> I
    G --> I
    H --> I
```

#### 8.3. Verificar o Libvirt

A página de troubleshooting apresenta a consulta:

```bash
systemctl status libvirtd
```

Entretanto, a preparação documentada para o RHEL 9.8 utiliza os sockets modulares do Libvirt.

Portanto, em nosso ambiente, também devemos considerar os sockets configurados durante a preparação do provisioner.

```bash
sudo systemctl status virtqemud.socket
```

```bash
sudo systemctl status virtnetworkd.socket
```

```bash
sudo systemctl status virtstoraged.socket
```

O objetivo é verificar se os componentes correspondentes ao ambiente de virtualização estão disponíveis.

A ausência isolada do serviço monolítico `libvirtd` não deve ser utilizada como diagnóstico conclusivo de falha no provisioner configurado com sockets modulares.

#### 8.4. Revisar o storage pool

Na preparação do provisioner, utilizamos um storage pool chamado:

```text
default
```

Com o diretório:

```text
/var/lib/libvirt/images
```

Confirme a existência e o estado do pool utilizado pela instalação.

```bash
sudo virsh pool-list --all
```

Resultado ilustrativo:

```text
Name       State    Autostart
------------------------------
default    active   yes
```

A consulta complementa a verificação da infraestrutura Libvirt configurada na aula 6.

#### 8.5. Revisar permissões

O procedimento de preparação inclui a associação do usuário administrativo ao grupo `libvirt`.

Confirme que o usuário utilizado para executar o instalador possui essa associação e que a sessão foi aberta após a configuração correspondente.

---

### 9. Etapa 4 — Bootstrap VM executando, mas sem acesso SSH

Esse é um dos cenários mais importantes em instalações com endereçamento estático.

#### 9.1. Sintoma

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

A VM foi inicializada pelo hipervisor, mas ainda não sabemos se o sistema operacional está funcional ou se a conectividade está disponível.

#### 9.2. Acessar o console da Bootstrap VM

```bash
sudo virsh console mgmt-01-xf6fq-bootstrap
```

Utilize o nome real da máquina virtual.

O console poderá apresentar informações semelhantes a:

```text
Red Hat Enterprise Linux CoreOS

SSH host key:
...

ens3: 192.168.10.8
```

Observe:

- Inicialização do RHCOS.
- Mensagens de falha.
- Identificação das interfaces.
- Endereço IP recebido.
- Disponibilidade do sistema.

#### 9.3. Arquitetura de conectividade esperada

```mermaid
flowchart TB

    subgraph RHEL["Provisioner RHEL 9.8"]

        HOST["RHEL<br/>192.168.10.7"]

        BOOT["Bootstrap VM<br/>192.168.10.8"]

        BR[Linux Bridge baremetal]

        NIC[eno1]

        HOST --> BR
        BOOT --> BR
        BR --> NIC
    end

    NIC --> SW[Switch VLAN 10]

    SW --> GW[Gateway 192.168.10.1]
    SW --> DNS[DNS 192.168.10.2]
```

#### 9.4. Consultar o estado da bridge

Execute no provisioner:

```bash
sudo nmstatectl show
```

Compare com a configuração planejada.

```yaml
interfaces:
  - name: eno1
    type: ethernet
    state: up

    ipv4:
      enabled: false

  - name: baremetal
    type: linux-bridge
    state: up

    ipv4:
      enabled: true
      dhcp: false

      address:
        - ip: 192.168.10.7
          prefix-length: 24

    bridge:
      port:
        - name: eno1
```

Verifique:

- Se a bridge existe.
- Se a interface física está associada à bridge.
- Se o endereço IP do provisioner está configurado corretamente.
- Se a rota padrão utiliza a interface esperada.
- Se os servidores DNS são os corretos.
- Se a VLAN chega ao servidor conforme planejado.

#### 9.5. Interpretando erros SSH

| Sintoma ilustrativo | Investigação prioritária |
|---|---|
| `Connection timed out` | Conectividade, firewall, endereço ou inicialização |
| `No route to host` | Disponibilidade do caminho de rede |
| `Connection refused` | Disponibilidade do serviço SSH ou rejeição da conexão |
| `Permission denied (publickey)` | Chave SSH e autenticação |

A documentação destaca especificamente a verificação da bridge e da chave SSH quando o acesso ao bootstrap falha.

#### 9.6. Verificar a chave SSH

Utilize a chave privada correspondente à chave pública incorporada ao arquivo de instalação.

```bash
ssh -i ~/.ssh/id_rsa core@192.168.10.8
```

O arquivo original de instalação deve conter o valor da chave pública de `kni`.

```yaml
sshKey: 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA...'
```

Se o erro for de autenticação, a investigação deve considerar também a correspondência entre essas chaves.

---

### 10. Etapa 5 — Investigando os serviços internos da Bootstrap VM

Se a VM estiver executando e o SSH estiver disponível, podemos avançar para os serviços responsáveis pela instalação.

Acesse:

```bash
ssh core@192.168.10.8
```

#### 10.1. Consultar logs gerais do sistema

```bash
sudo journalctl -xe
```

Essa consulta permite identificar erros recentes relacionados à inicialização de serviços e outros componentes do sistema.

#### 10.2. Consultar o serviço bootkube

```bash
sudo journalctl -b -f -u bootkube.service
```

Entendendo os parâmetros:

| Parâmetro | Função |
|---|---|
| `-b` | Consultar o boot atual |
| `-f` | Acompanhar novas mensagens |
| `-u` | Selecionar uma unidade systemd |
| `bootkube.service` | Serviço relacionado ao progresso do bootstrap |

Essa é uma das principais consultas durante a inicialização do control plane.

#### 10.3. Listar os containers

```bash
sudo podman ps
```

Para incluir containers que tenham encerrado:

```bash
sudo podman ps -a
```

A segunda consulta ajuda a localizar componentes que tenham falhado e deixado de aparecer na listagem de containers em execução.

#### 10.4. Componentes relevantes da infraestrutura de provisionamento

A visão geral da instalação Bare Metal do OpenShift 4.22 identifica componentes como:

| Componente | Responsabilidade |
|---|---|
| `ironic` | Gerenciamento do provisionamento |
| `ironic-httpd` | Disponibilização de imagens |
| `image-customization` | Personalização de imagens |
| `ironic-ramdisk-logs` | Registros relacionados ao ambiente de provisionamento |
| `extract-machine-os` | Extração dos componentes da imagem de sistema |
| `provisioning-interface` | Operações relacionadas à interface de provisionamento |
| `metal3-baremetal-operator` | Gerenciamento dos recursos Bare Metal |
| `ironic-dnsmasq` | DHCP quando existe uma Provisioning Network |

Os nomes efetivamente apresentados pelo Podman precisam ser confirmados na instalação em análise.

#### 10.5. Correção importante em relação às aulas anteriores

Alguns procedimentos de troubleshooting presentes na própria documentação ainda apresentam referências ao container:

```text
ironic-inspector
```

Entretanto, a página **Installation overview** do OpenShift Container Platform 4.22 informa explicitamente que o `Ironic-inspector` está disponível no OpenShift 4.16 e versões anteriores.

Portanto, para o ambiente 4.22:

- Não devemos exigir a presença de um container separado `ironic-inspector`.
- Sua ausência não caracteriza automaticamente uma falha.
- Os componentes efetivamente disponíveis devem ser identificados antes de consultar os logs.
- A investigação das operações de inspeção deve considerar os registros do Ironic e dos demais componentes presentes.

Essa ressalva corrige a expectativa de encontrar esse container apresentada nos exemplos das aulas anteriores.

Outra particularidade é que o `ironic-dnsmasq` somente é habilitado quando existe uma Provisioning Network.

Em nosso cenário com `provisioningNetwork: Disabled`, sua ausência é compatível com a arquitetura planejada.

---

### 11. Etapa 6 — Troubleshooting do Ironic

O Ironic será um dos principais componentes investigados quando os servidores físicos não avançarem no provisionamento.

#### 11.1. Consultar os logs

Na Bootstrap VM:

```bash
sudo podman logs -f ironic
```

Utilize o nome real caso a listagem do Podman apresente uma identificação diferente.

A documentação recomenda consultar os containers de provisionamento quando o bootstrap não consegue inicializar os servidores físicos.

#### 11.2. Fluxo funcional do Ironic

```mermaid
flowchart TD

    A[Receber solicitação de gerenciamento]

    B[Validar credenciais do BMC]

    C[Registrar equipamento]

    D[Solicitar montagem da mídia virtual]

    E[Inicializar servidor físico]

    F[Receber informações do hardware]

    G[Preparar equipamento]

    H[Instalar imagem RHCOS]

    I[Finalizar provisionamento]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I
```

Cada uma dessas etapas possui dependências próprias.

#### 11.3. Como interpretar a etapa de falha

| Última operação identificada | Próxima investigação |
|---|---|
| Tentativa de registro | BMC, credenciais e certificados |
| Registro concluído | Virtual Media e boot |
| Mídia montada | Inicialização física |
| Servidor inicializado | Rede do ambiente de provisionamento |
| Inspeção concluída | Preparação do hardware |
| Cleaning concluído | Imagem e disco de destino |
| Imagem gravada | Boot local |
| RHCOS iniciado | Ignition, kubelet e API |

#### 11.4. Falha individual ou generalizada?

Essa distinção ajuda a reduzir o escopo da investigação.

Imagine o seguinte cenário:

```text
master-0 → provisionado
master-1 → provisionado
master-2 → falha
```

Nesse caso, priorize características específicas do `master-2`:

- Firmware.
- Endereço do iDRAC.
- Credenciais.
- Certificados.
- MAC address.
- Interfaces.
- Discos.
- Configuração da porta do switch.

Agora considere:

```text
master-0 → falha
master-1 → falha
master-2 → falha
```

Uma dependência compartilhada passa a ser uma hipótese mais forte:

- Conectividade da Bootstrap VM.
- Rede Out-of-Band.
- Firewall.
- Disponibilidade da imagem.
- Configuração global de certificados.
- Configuração comum incorreta.
- Serviços do Ironic.

Essa estratégia constitui uma metodologia de diagnóstico baseada no escopo das falhas observadas.

---

### 12. Etapa 7 — Troubleshooting da comunicação com os BMCs

O BMC constitui uma camada independente de gerenciamento do servidor.

No nosso ambiente, ele é representado pelo Dell iDRAC.

#### 12.1. Fluxos de comunicação

```mermaid
sequenceDiagram

    participant I as Ironic
    participant B as Dell iDRAC
    participant V as Serviço de Virtual Media
    participant H as Servidor físico

    I->>B: Validar credenciais Redfish
    B-->>I: Resposta de gerenciamento

    I->>B: Solicitar montagem de mídia

    B->>V: Recuperar conteúdo da mídia

    V-->>B: Disponibilizar imagem

    I->>B: Solicitar inicialização

    B->>H: Ligar servidor
```

Observe que existem dois fluxos distintos.

O Ironic precisa conseguir acessar o BMC.

O BMC também precisa conseguir alcançar a infraestrutura que fornece a mídia virtual.

O sucesso do primeiro fluxo não comprova o funcionamento do segundo.

#### 12.2. Configuração esperada do Dell iDRAC

```yaml
bmc:
  address: idrac-virtualmedia://192.168.100.11/redfish/v1/Systems/System.Embedded.1
  username: "<USUARIO>"
  password: "<SENHA>"
  disableCertificateVerification: false
```

#### 12.3. Verificar o protocolo

Para Dell, a documentação da Red Hat determina a utilização de:

```text
idrac-virtualmedia://
```

A utilização de:

```text
redfish-virtualmedia://
```

não funciona no cenário Dell descrito pela documentação.

Essa diferença está relacionada ao tipo de hardware utilizado pelo Ironic e às extensões OEM do fabricante.

#### 12.4. Verificar o caminho Redfish

No exemplo Dell:

```text
/redfish/v1/Systems/System.Embedded.1
```

Confirme se a configuração corresponde ao equipamento que deverá ser provisionado.

Um endereço IP correto associado a um identificador de sistema incorreto ainda poderá impedir o gerenciamento esperado.

#### 12.5. Checklist de autenticação e conectividade

- [ ] Endereço IP do BMC correto.
- [ ] Interface de gerenciamento acessível.
- [ ] Roteamento entre as redes disponível.
- [ ] Credenciais válidas.
- [ ] Conta com permissões necessárias.
- [ ] Protocolo correspondente ao fabricante.
- [ ] Identificador Redfish correto.
- [ ] Certificado do iDRAC válido para a configuração utilizada.
- [ ] Autoridade certificadora correspondente disponível.
- [ ] Firmware compatível.
- [ ] Virtual Media habilitada.

---

### 13. Troubleshooting de certificados dos BMCs

Na arquitetura planejada, utilizamos validação de certificados.

```yaml
disableCertificateVerification: false
```

E configuramos a autoridade certificadora:

```yaml
platform:
  baremetal:
    bmcCACert: |
      -----BEGIN CERTIFICATE-----
      CONTEUDO_DA_CA
      -----END CERTIFICATE-----
```

A documentação específica de Dell informa que, a partir do OpenShift 4.17, é possível utilizar a validação habilitada em conjunto com `bmcCACert`.

#### 13.1. Fluxo de confiança

```mermaid
flowchart LR

    CA[Autoridade Certificadora]

    CERT[Certificado do iDRAC]

    BMC[iDRAC]

    I[Ironic]

    CA --> CERT
    CERT --> BMC

    I -->|Conexão TLS| BMC
    I -->|Validar confiança| CA
```

#### 13.2. Hipóteses de falha

Ao identificar mensagens relacionadas à validação TLS, investigue:

- Certificado apresentado pelo equipamento.
- Autoridade certificadora configurada.
- Cadeia de certificados.
- Identidade utilizada na conexão.
- Validade temporal do certificado.
- Correspondência entre a configuração do host e o BMC correto.

Os sintomas devem ser relacionados às mensagens concretas apresentadas nos logs do Ironic.

#### 13.3. Alteração de certificados após a instalação

Ao substituir ou renovar certificados dos equipamentos, reavalie a confiança da infraestrutura de gerenciamento.

Um servidor RHCOS poderá continuar executando seus workloads normalmente enquanto o BMO estiver enfrentando problemas para autenticar-se no BMC.

> **Cuidado em produção:** desabilitar permanentemente a validação TLS para contornar um problema de confiança reduz a proteção da comunicação de gerenciamento. A correção deve priorizar a configuração adequada dos certificados.

---

### 14. Troubleshooting específico do Redfish Virtual Media

O Redfish Virtual Media permite inicializar o servidor utilizando uma mídia disponibilizada remotamente.

Diferentemente do fluxo PXE, o BMC participa diretamente da apresentação da mídia ao servidor.

#### 14.1. Etapas funcionais

```mermaid
flowchart TD

    A[Ironic solicita montagem da mídia]

    B[iDRAC recebe referência da imagem]

    C[iDRAC acessa o serviço de mídia]

    D[Mídia virtual é apresentada ao servidor]

    E[Servidor inicia pela mídia]

    F[Ambiente de provisionamento inicializa]

    G[IPA estabelece comunicação]

    A --> B --> C --> D --> E --> F --> G
```

Cada etapa deve ser investigada separadamente.

#### 14.2. Cenário A — Servidor não liga

Investigue inicialmente:

- Disponibilidade do iDRAC.
- Credenciais.
- Controle de energia.
- Configuração do endereço BMC.
- Logs do Ironic.
- Estado físico do equipamento.

#### 14.3. Cenário B — Servidor liga, mas a mídia não é montada

Esse cenário indica que parte da comunicação de gerenciamento funcionou.

Priorize:

- Configuração de Virtual Media.
- Compatibilidade de firmware.
- Driver utilizado.
- Comunicação do iDRAC com o serviço de mídia.
- Certificados.
- Firewall.
- Disponibilidade da imagem.

#### 14.4. Cenário C — Mídia montada, mas servidor não inicializa por ela

Verifique pelo console remoto:

- Presença da mídia virtual.
- Tentativa de boot pelo dispositivo.
- Configuração de boot mode.
- Compatibilidade da mídia.
- Mensagens de firmware.
- Seleção de dispositivo de inicialização.

#### 14.5. Cenário D — Servidor inicializa pela mídia, mas a inspeção não avança

Nesse ponto, a infraestrutura já conseguiu realizar operações importantes.

A investigação deve avançar para:

- Inicialização do ambiente de provisionamento.
- Configuração das interfaces físicas.
- Conectividade do servidor com os serviços de provisionamento.
- IP estático.
- Gateway.
- VLAN.
- Bond.
- Comunicação do IPA.

---

### 15. Configuração AutoAttach do Dell iDRAC

A documentação oficial destaca explicitamente que os servidores Dell devem possuir o modo `AutoAttach` configurado.

No console do iDRAC, acesse:

```text
Configuration
└── Virtual Media
    └── Attach Mode
        └── AutoAttach
```

#### 15.1. Por que essa configuração é relevante?

O processo automatizado precisa apresentar a mídia virtual ao servidor durante o fluxo de provisionamento.

Uma configuração inadequada de anexação da mídia pode comprometer a inicialização, mesmo quando outras operações Redfish funcionam.

#### 15.2. Procedimento de verificação

Em uma instalação com vários servidores, compare os equipamentos que funcionam com aqueles que apresentam falhas.

| Configuração | master-0 | master-1 | master-2 |
|---|---|---|---|
| Redfish disponível | Sim | Sim | Sim |
| Controle de energia | Sim | Sim | Sim |
| Virtual Media | Sim | Sim | Sim |
| AutoAttach | Sim | Sim | Não |
| Boot pela mídia | Sim | Sim | Falha |

Esse exemplo ilustrativo demonstra como uma diferença de configuração entre servidores aparentemente idênticos pode direcionar a investigação.

---

### 16. Compatibilidade de firmware do Redfish Virtual Media

A compatibilidade entre firmware, hardware e mecanismo de Virtual Media é um requisito explícito da instalação IPI Bare Metal.

A documentação 4.22 apresenta versões testadas e verificadas pela Red Hat.

#### 16.1. Dell PowerEdge

| Geração | Gerenciamento | Firmware testado |
|---|---|---|
| 17ª geração | iDRAC 10 | `1.20.25.00`, `1.20.60.50`, `1.20.70.50` |
| 16ª geração | iDRAC 9 | `7.10.70.00` |
| 15ª geração | iDRAC 9 | `6.10.30.00`, `7.10.50.00`, `7.10.70.00` |
| 14ª geração | iDRAC 9 | `6.10.30.00` |

#### 16.2. HPE

| Geração | Gerenciamento | Firmware apresentado |
|---|---|---|
| 12ª geração | iLO7 | `1.23` ou posterior |
| 11ª geração | iLO6 | `1.57` ou posterior |
| 10ª geração | iLO5 | `2.63` ou posterior |

A Red Hat informa que não testa todas as combinações possíveis de hardware, firmware e componentes de terceiros.

Portanto, para Dell, a existência de uma versão numericamente superior àquela apresentada na tabela não deve ser interpretada automaticamente como comprovação de que a combinação foi testada pela Red Hat.

#### 16.3. Aplicação no troubleshooting

Imagine o seguinte inventário:

| Servidor | Modelo | Firmware iDRAC | Resultado |
|---|---|---|---|
| master-0 | 16ª geração | 7.10.70.00 | Sucesso |
| master-1 | 16ª geração | 7.10.70.00 | Sucesso |
| master-2 | 16ª geração | Outra versão | Falha de Virtual Media |

A comparação entre versões torna-se uma hipótese prioritária.

Isso não comprova que o firmware é a causa do problema, mas identifica uma diferença relevante que precisa ser investigada.

> **Recomendação operacional:** mantenha uma matriz de modelos, versões de firmware e configurações dos BMCs como parte do inventário de infraestrutura.

---

### 17. Troubleshooting das portas utilizadas pelo Virtual Media

A documentação do OpenShift 4.22 especifica requisitos de comunicação Out-of-Band relacionados às portas TCP 6180 e 6183.

| Porta | Finalidade documentada |
|---|---|
| TCP 6180 | Comunicação relacionada ao provisionamento Out-of-Band |
| TCP 6183 | Comunicação TLS necessária para instalações com Virtual Media |

É necessário considerar os caminhos de comunicação até o provisioner e os control plane nodes, conforme a arquitetura e a etapa do ciclo de vida.

#### 17.1. Exemplo de falha assimétrica

```mermaid
flowchart LR

    I[Ironic]

    B[iDRAC]

    F[Firewall]

    V[Serviço de Virtual Media]

    I -->|Gerenciamento funcionando| B

    B --> F

    F -. TCP 6183 bloqueada .-> V

    style F fill:#ffb3b3,color:#000
```

Sintomas possíveis:

- O iDRAC responde.
- As credenciais são aceitas.
- O servidor pode ser ligado.
- A recuperação da mídia virtual falha.

Esse exemplo demonstra por que o simples acesso ao endereço do BMC não comprova que toda a infraestrutura de provisionamento está funcional.

#### 17.2. Comparação antes e após o pivot

| Momento | Origem e destino a considerar |
|---|---|
| Bootstrap | Infraestrutura temporária e BMCs |
| Após o pivot | Infraestrutura Metal3 do cluster e BMCs |
| Expansão futura | Serviços definitivos de provisionamento e novos BMCs |
| Substituição | Infraestrutura de gerenciamento e equipamento substituto |

Um ambiente pode concluir parcialmente a instalação e apresentar problemas posteriores quando os acessos necessários ao gerenciamento definitivo não estiverem disponíveis.

---

### 18. Troubleshooting do Ironic Python Agent — IPA

Após o boot pela mídia virtual, o servidor inicializa o ambiente que participa do provisionamento físico.

O IPA é responsável por executar operações nesse ambiente e comunicar informações ao Ironic.

#### 18.1. Arquitetura durante o provisionamento

```mermaid
flowchart TB

    subgraph BOOT["Infraestrutura de provisionamento"]
        BMO[Bare Metal Operator]
        IRONIC[Ironic]
        HTTP[Serviço de imagens]

        BMO --> IRONIC
    end

    subgraph PHYSICAL["Servidor físico"]
        BMC[iDRAC]
        MEDIA[Virtual Media]
        IPA[Ironic Python Agent]

        HW[CPU e memória]
        NIC[Interfaces físicas]
        DISK[Dispositivos de armazenamento]

        BMC --> MEDIA
        MEDIA --> IPA

        IPA --> HW
        IPA --> NIC
        IPA --> DISK
    end

    IRONIC --> BMC
    IPA <--> IRONIC
    IPA --> HTTP
```

#### 18.2. Falha antes e depois da inicialização do IPA

| Situação | Camada prioritária |
|---|---|
| Virtual Media não é montada | BMC e serviço de mídia |
| Servidor não inicializa pela mídia | Firmware e boot |
| Ambiente inicializa, mas não obtém rede | NMState, interfaces, VLAN e IP |
| Ambiente possui rede, mas inspeção falha | Comunicação com Ironic e coleta de hardware |
| Inspeção conclui, mas instalação falha | Preparação, disco e imagem |

#### 18.3. Evidências disponíveis

Durante o bootstrap, consulte:

```bash
sudo podman ps -a
```

Identifique componentes correspondentes ao Ironic e aos registros do ambiente de provisionamento.

A visão geral da implementação 4.22 identifica o componente:

```text
ironic-ramdisk-logs
```

Caso esteja presente, consulte seus logs utilizando o nome observado.

```bash
sudo podman logs <CONTAINER_IDENTIFICADO>
```

Compare os horários das mensagens com o console remoto do servidor físico e os registros do Ironic.

A documentação recuperada não apresentou uma relação completa de arquivos internos do ramdisk nem um procedimento universal de acesso interativo ao IPA para essa topologia. Portanto, não utilizaremos caminhos ou credenciais presumidos.

---

### 19. Troubleshooting da inspeção de hardware

A inspeção permite obter informações dos componentes físicos utilizados no processo de provisionamento.

Entre eles:

- Processadores.
- Memória.
- Interfaces de rede.
- MAC addresses.
- Dispositivos de armazenamento.
- Firmware.

Após a disponibilidade da API de gerenciamento, podemos acompanhar essas informações pelo recurso `BareMetalHost`.

#### 19.1. Consultar o estado de inspeção

```bash
oc get bmh \
  -n openshift-machine-api
```

Exemplo:

```text
NAME       STATE        CONSUMER   ONLINE   ERROR
worker-3   inspecting              true
```

Consulte os detalhes:

```bash
oc describe bmh worker-3 \
  -n openshift-machine-api
```

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o yaml
```

#### 19.2. Consultar o tipo de erro

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o json | jq '{
    operationalStatus: .status.operationalStatus,
    provisioningState: .status.provisioning.state,
    errorType: .status.errorType,
    errorMessage: .status.errorMessage,
    errorCount: .status.errorCount
  }'
```

Exemplo ilustrativo:

```json
{
  "operationalStatus": "error",
  "provisioningState": "inspecting",
  "errorType": "inspection error",
  "errorMessage": "...",
  "errorCount": 5
}
```

#### 19.3. Conferir os dados obtidos

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o json | jq '.status.hardware'
```

Também podemos consultar:

```bash
oc get hardwaredata worker-3 \
  -n openshift-machine-api \
  -o yaml
```

Quando informações de inspeção já estiverem disponíveis, compare-as com o inventário planejado.

O objetivo é identificar divergências de configuração física antes de realizar operações adicionais.

---

### 20. Troubleshooting de MAC address duplicado

A documentação do OpenShift 4.22 possui um procedimento específico para diagnosticar MAC addresses duplicados durante a adição de novos servidores.

Esse problema é particularmente relevante quando:

- Um servidor foi substituído.
- Uma NIC foi reutilizada.
- Um `BareMetalHost` antigo permaneceu registrado.
- Um manifesto foi copiado sem a atualização do MAC.
- O inventário contém informações incorretas.

#### 20.1. Sintoma

```bash
oc get bmh -n openshift-machine-api
```

Exemplo:

```text
NAME       STATUS   PROVISIONING STATUS   CONSUMER
worker-0   OK       provisioned           Machine-A
worker-1   OK       provisioned           Machine-B
worker-2   error    registering
```

#### 20.2. Identificar o erro

```bash
oc get bmh worker-2 \
  -n openshift-machine-api \
  -o yaml
```

A documentação apresenta um exemplo de conflito semelhante a:

```yaml
status:
  errorCount: 12

  errorType: registration error

  errorMessage: >-
    MAC address b4:96:91:1d:7c:20 conflicts with
    existing node openshift-worker-1
```

#### 20.3. Consultar os endereços registrados

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,MAC:.spec.bootMACAddress,CONSUMER:.spec.consumerRef.name'
```

Exemplo ilustrativo:

```text
HOST       MAC                 CONSUMER
worker-0   00:11:22:33:44:31   Machine-A
worker-1   00:11:22:33:44:32   Machine-B
worker-2   00:11:22:33:44:32   <none>
```

Nesse cenário, `worker-1` e `worker-2` estão utilizando o mesmo identificador físico.

#### 20.4. Identificar duplicidades no inventário

A consulta abaixo agrupa os recursos pelo campo `bootMACAddress`.

```bash
oc get bmh \
  -n openshift-machine-api \
  -o json | jq '
    [
      .items[]
      | select(.spec.bootMACAddress != null)
      | {
          host: .metadata.name,
          mac: (.spec.bootMACAddress | ascii_downcase)
        }
    ]
    | group_by(.mac)
    | map(select(length > 1))
  '
```

Resultado esperado quando não existem duplicidades nesse campo:

```json
[]
```

Essa consulta é uma verificação complementar do inventário. Ela não representa uma consulta completa de todos os registros internos do Ironic.

Antes de corrigir qualquer recurso, confirme qual equipamento possui efetivamente a interface física.

Não exclua um BareMetalHost em uso apenas para liberar um endereço MAC.

---

### 21. Troubleshooting de cleaning e preparação dos discos

Após a identificação do equipamento, o processo poderá avançar para as operações de preparação e limpeza.

A documentação descreve que os servidores passam pelo estado de cleaning antes de avançar para a disponibilidade e o deployment.

#### 21.1. Estados relevantes

```mermaid
flowchart LR

    A[Inspecting]

    B[Preparing e Cleaning]

    C[Available]

    D[Provisioning]

    E[Provisioned]

    A --> B --> C --> D --> E

    B --> F[Preparation Error]

    D --> G[Provisioning Error]

    style F fill:#ffb3b3,color:#000
    style G fill:#ffb3b3,color:#000
```

O diagrama agrupa operações relacionadas por finalidade. O estado interno do Ironic e o estado publicado no BareMetalHost não precisam apresentar correspondência literal em todos os momentos.

#### 21.2. Identificar os discos detectados

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o json | jq '.status.hardware.storage'
```

Exemplo ilustrativo:

```json
[
  {
    "name": "/dev/sda",
    "sizeBytes": 960000000000,
    "serialNumber": "SYSTEM-DISK-001"
  },
  {
    "name": "/dev/sdb",
    "sizeBytes": 3840000000000,
    "serialNumber": "DATA-DISK-001"
  }
]
```

#### 21.3. Conferir o rootDeviceHints

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o json | jq '.spec.rootDeviceHints'
```

Exemplo:

```yaml
rootDeviceHints:
  wwnWithExtension: "<WWN_DO_DISCO_DO_SISTEMA>"
```

A configuração precisa identificar o disco correto de instalação.

Possíveis pontos de investigação:

- Identificador de disco incorreto.
- Dispositivo ausente.
- Divergência entre o inventário e o hardware.
- Configuração de armazenamento do servidor.
- Falha na preparação do equipamento.
- Falha física do disco.

#### 21.4. Verificar o modo de limpeza

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o jsonpath='{.spec.automatedCleaningMode}{"\n"}'
```

A documentação apresenta:

| Valor | Comportamento |
|---|---|
| `metadata` | Limpeza automática habilitada |
| `disabled` | Limpeza automática ignorada |

O valor padrão documentado é `metadata`.

> **Alerta crítico:** não altere indiscriminadamente `automatedCleaningMode` para contornar uma falha de preparação. Investigue primeiro a causa da falha e os dados existentes no equipamento.

Essa preocupação será ainda mais importante quando os servidores forem utilizados para armazenamento de discos de máquinas virtuais.

---

### 22. Troubleshooting da instalação do RHCOS

A documentação estabelece que o IPA executa o `coreos-installer` para instalar o RHCOS no disco definido pelos critérios de seleção de dispositivo.

#### 22.1. Fluxo de instalação

```mermaid
flowchart TD

    IPA[Ironic Python Agent]

    IMAGE[Imagem RHCOS]

    HINT[rootDeviceHints]

    DISK[Disco de destino]

    INSTALL[coreos-installer]

    OS[RHCOS gravado]

    BOOT[Boot pelo disco local]

    IMAGE --> INSTALL
    IPA --> INSTALL

    HINT --> DISK
    INSTALL --> DISK

    DISK --> OS --> BOOT
```

#### 22.2. Diferenciar falhas de instalação e de inicialização

| Situação | Interpretação |
|---|---|
| Imagem não pode ser obtida | Investigar serviço de imagens e conectividade |
| Disco de destino não identificado | Investigar inventário e rootDeviceHints |
| Erro durante gravação | Investigar storage e operação de instalação |
| Imagem gravada, mas boot falha | Investigar armazenamento local e inicialização |
| RHCOS inicializa, mas Node não aparece | Investigar rede, Ignition, API e kubelet |

#### 22.3. Evidência importante

Um BareMetalHost com o seguinte estado:

```yaml
status:
  provisioning:
    state: provisioned
```

indica que o provisionador gravou uma imagem no armazenamento.

A confirmação de que o servidor se tornou um node operacional exige verificações adicionais.

---

### 23. Troubleshooting de IPs estáticos e bonds

Esse será um dos pontos mais sensíveis do nosso ambiente.

Estamos utilizando:

- Ausência de DHCP.
- Duas interfaces físicas.
- Bond `active-backup`.
- Configuração estática NMState.
- Gateway definido explicitamente.
- DNS externo.

#### 23.1. Configuração esperada

```yaml
interfaces:

  - name: eno1
    type: ethernet
    state: up

    ipv4:
      enabled: false

  - name: eno2
    type: ethernet
    state: up

    ipv4:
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
        - ip: 192.168.10.34
          prefix-length: 24

routes:
  config:
    - destination: 0.0.0.0/0
      next-hop-interface: bond0
      next-hop-address: 192.168.10.1

dns-resolver:
  config:
    server:
      - 192.168.10.2
      - 192.168.10.3
```

#### 23.2. Falha por nome incorreto de interface

Considere que o arquivo foi preparado utilizando:

```yaml
name: eno1
```

Mas o equipamento possui interfaces identificadas de outra maneira.

A configuração aplicada poderá não corresponder ao hardware disponível.

Compare:

- Inventário físico.
- Informações do BMC.
- Dados de inspeção.
- Configuração NMState.
- Console do sistema operacional.

#### 23.3. Falha de gateway

Considere:

```yaml
routes:
  config:
    - destination: 0.0.0.0/0
      next-hop-interface: eno1
```

No nosso modelo, a interface que possui o endereço IP é `bond0`.

A rota padrão planejada deve utilizar:

```yaml
next-hop-interface: bond0
```

Confirme a coerência entre a configuração da interface de camada 3 e o próximo salto da rota.

#### 23.4. Falha de configuração durante a expansão

Na adição de servidores após a instalação, conforme estudado na aula 8, verifique:

```bash
oc get bmh worker-3 \
  -n openshift-machine-api \
  -o jsonpath='{.spec.preprovisioningNetworkDataName}{"\n"}'
```

Exemplo:

```text
worker-3-network-config-secret
```

Recupere somente o conteúdo NMState do Secret de rede:

```bash
oc get secret worker-3-network-config-secret \
  -n openshift-machine-api \
  -o jsonpath='{.data.nmstate}' \
  | base64 --decode
```

Compare o resultado com a configuração esperada.

Para validar sintaticamente:

```bash
oc get secret worker-3-network-config-secret \
  -n openshift-machine-api \
  -o jsonpath='{.data.nmstate}' \
  | base64 --decode \
  > worker-3-network-check.yaml
```

```bash
nmstatectl gc worker-3-network-check.yaml
```

Essa consulta é direcionada exclusivamente ao Secret de configuração de rede.

Não utilize o mesmo procedimento para imprimir ou compartilhar desnecessariamente as credenciais dos BMCs.

#### 23.5. Matriz de falhas de rede

| Sintoma | Hipóteses prioritárias |
|---|---|
| Nenhum endereço IP | NMState, interfaces ou configuração estática |
| Endereço correto, sem acesso externo | Gateway e roteamento |
| Comunicação por IP, mas falha por nome | DNS |
| Apenas um servidor falha | NIC, switchport ou configuração individual |
| Todos os servidores falham da mesma forma | Configuração comum ou infraestrutura compartilhada |
| Comunicação falha após troca da interface ativa | VLAN, uplinks e caminhos do bond |
| Bootstrap funciona, servidores físicos não | Diferenças entre a rede da VM e dos equipamentos físicos |

---

### 24. Troubleshooting de DNS e sincronização de horário

#### 24.1. Registros essenciais do laboratório

| Registro | Endereço |
|---|---|
| `api.mgmt-01.example.com` | 192.168.10.5 |
| `api-int.mgmt-01.example.com` | 192.168.10.5 |
| `*.apps.mgmt-01.example.com` | 192.168.10.6 |
| `master-0.mgmt-01.example.com` | 192.168.10.11 |
| `master-1.mgmt-01.example.com` | 192.168.10.12 |
| `master-2.mgmt-01.example.com` | 192.168.10.13 |

Para os hosts com endereçamento estático, valide também os registros PTR correspondentes.

#### 24.2. DNS da Bootstrap VM

Uma configuração particularmente importante é:

```yaml
bootstrapExternalStaticDNS: 192.168.10.2
```

A documentação informa que, quando esse parâmetro é omitido, o instalador pode utilizar o valor de `bootstrapExternalStaticGateway` como servidor DNS.

Em nosso ambiente:

```text
Gateway: 192.168.10.1
DNS:     192.168.10.2
```

Uma configuração incompleta poderá ocasionar falhas de resolução durante a inicialização do bootstrap.

#### 24.3. Verificar NTP

No provisioner ou em uma máquina que disponibilize o utilitário:

```bash
chronyc sources
```

Resultado ilustrativo:

```text
MS Name/IP address       Stratum Poll Reach LastRx
==================================================
^* 192.168.10.4                2    6   377     25
```

A documentação estabelece que todos os nodes precisam possuir acesso a uma fonte de tempo para concluir a instalação.

Quando houver falhas relacionadas à validação temporal de certificados, compare também a sincronização dos diferentes componentes envolvidos.

---

### 25. Troubleshooting do bootstrap e da inicialização do control plane

Chegamos a uma etapa em que os servidores físicos já podem estar inicializando pelo RHCOS, mas o instalador ainda aguarda a conclusão do bootstrap.

#### 25.1. Sintomas

- O instalador permanece aguardando o bootstrap.
- A API ainda não está disponível.
- Os masters foram inicializados.
- O acesso SSH aos servidores pode estar indisponível.
- A instalação não conclui a transferência do gerenciamento.

#### 25.2. Fluxo de inicialização

```mermaid
sequenceDiagram

    participant B as Bootstrap VM
    participant M0 as master-0
    participant M1 as master-1
    participant M2 as master-2
    participant API as Kubernetes API

    M0->>B: Recuperar configuração de inicialização
    M1->>B: Recuperar configuração de inicialização
    M2->>B: Recuperar configuração de inicialização

    B-->>M0: Configuração
    B-->>M1: Configuração
    B-->>M2: Configuração

    M0->>API: Inicializar componentes
    M1->>API: Inicializar componentes
    M2->>API: Inicializar componentes

    API-->>B: Control plane disponível
```

O diagrama representa os principais pontos de dependência durante a inicialização.

#### 25.3. Consultar o bootkube

Na Bootstrap VM:

```bash
sudo journalctl -b -f -u bootkube.service
```

Verifique em quais operações o bootstrap deixou de avançar.

Também consulte:

```bash
sudo journalctl -xe
```

```bash
sudo podman ps -a
```

#### 25.4. Verificar os consoles dos masters

A documentação de troubleshooting orienta verificar o console físico quando os servidores não estiverem acessíveis por SSH.

Os control plane nodes precisam recuperar sua configuração de inicialização da infraestrutura de bootstrap.

Se um servidor estiver aguardando essas informações, o problema poderá estar relacionado à Bootstrap VM ou à conectividade necessária para alcançá-la.

#### 25.5. Testar acesso aos servidores

A partir do provisioner:

```bash
ssh core@192.168.10.11
```

```bash
ssh core@192.168.10.12
```

```bash
ssh core@192.168.10.13
```

A ausência de acesso SSH não comprova isoladamente uma falha de credenciais.

O servidor poderá não ter concluído o boot ou ainda estar aguardando configurações necessárias à sua inicialização.

---

### 26. Troubleshooting da disponibilidade da API

A API constitui um marco importante durante a instalação.

Precisamos distinguir três condições:

1. O nome DNS da API resolve corretamente.
2. O endereço virtual da API está acessível.
3. O serviço da API responde adequadamente.

Essas condições podem apresentar resultados diferentes.

#### 26.1. Arquitetura de acesso

```mermaid
flowchart LR

    CLIENT[Administrador]

    DNS[DNS]

    VIP[API VIP<br/>192.168.10.5]

    M0[master-0]
    M1[master-1]
    M2[master-2]

    CLIENT --> DNS
    DNS --> VIP

    VIP --> M0
    VIP --> M1
    VIP --> M2
```

O diagrama representa logicamente os caminhos de acesso aos serviços da API.

#### 26.2. Utilizar o kubeconfig da instalação

Quando o arquivo estiver disponível:

```bash
export KUBECONFIG=~/clusterconfigs/auth/kubeconfig
```

Teste uma consulta:

```bash
oc get nodes
```

Posteriormente:

```bash
oc get clusteroperators
```

#### 26.3. Interpretando as respostas

| Resultado ilustrativo | Camada a investigar |
|---|---|
| Falha de resolução do nome | DNS |
| Timeout de conexão | Rede, VIP, firewall ou disponibilidade do endpoint |
| Conexão recusada | Serviço indisponível ou conexão rejeitada |
| Falha de validação TLS | Certificados, identidade ou configuração do acesso |
| Falha de autenticação | Credenciais do kubeconfig |
| API responde, mas poucos Nodes existem | Registro e inicialização dos servidores |
| API responde e Operators estão degradados | Reconciliação dos componentes |

Quando a API começa a responder, isso permite ampliar a investigação utilizando a própria API do OpenShift.

Ainda não significa que a instalação tenha concluído todas as suas etapas.

---

### 27. Troubleshooting do pivot

O pivot representa a transferência das responsabilidades de gerenciamento entre a infraestrutura temporária de bootstrap e o Management Cluster.

#### 27.1. Antes do pivot

```mermaid
flowchart LR

    BOOT[Bootstrap VM]

    I[Ironic temporário]

    BMC[BMCs]

    BOOT --> I
    I --> BMC
```

#### 27.2. Após o pivot

```mermaid
flowchart LR

    CP[Management Cluster]

    METAL[Metal3]

    I[Ironic definitivo]

    BMC[BMCs]

    CP --> METAL
    METAL --> I
    I --> BMC
```

A documentação informa que, após a configuração do control plane, o instalador transfere o controle para os respectivos nodes e remove a Bootstrap VM.

O Bare Metal Operator continua o provisionamento das funções restantes.

#### 27.3. Cenário típico de falha

Imagine:

```text
Bootstrap VM: removida
API: disponível
Masters: Ready
Workers: não provisionados
```

Nesse cenário, a investigação deve priorizar a infraestrutura definitiva.

```bash
oc get clusteroperator baremetal
```

```bash
oc get clusteroperator machine-api
```

```bash
oc get pods \
  -n openshift-machine-api \
  -o wide
```

```bash
oc get bmh \
  -n openshift-machine-api
```

#### 27.4. Hipótese de conectividade após a transferência

Considere:

```mermaid
flowchart TB

    BOOT[Bootstrap VM]

    METAL[Metal3 no control plane]

    FW[Firewall]

    BMC[Rede dos iDRACs]

    BOOT -->|Acesso permitido| BMC

    METAL --> FW

    FW -. Acesso bloqueado .-> BMC

    style FW fill:#ffb3b3,color:#000
```

O sucesso das etapas iniciais não garante que os componentes definitivos possuam as mesmas condições de acesso.

Revise os caminhos de rede envolvidos, especialmente quando os masters e o provisioner estão sujeitos a políticas de firewall diferentes.

---

### 28. Troubleshooting do Metal3 após a instalação

Após a instalação, o Cluster Baremetal Operator mantém os componentes Metal3 em funcionamento no cluster.

#### 28.1. Verificar os Cluster Operators

```bash
oc get co baremetal machine-api
```

Resultado esperado:

```text
NAME          AVAILABLE   PROGRESSING   DEGRADED
baremetal     True        False         False
machine-api   True        False         False
```

Para consultar informações adicionais:

```bash
oc describe clusteroperator baremetal
```

```bash
oc describe clusteroperator machine-api
```

#### 28.2. Identificar os recursos de gerenciamento

```bash
oc get deployments \
  -n openshift-machine-api
```

```bash
oc get pods \
  -n openshift-machine-api \
  -o wide
```

Identifique o deployment ou Pod correspondente ao Metal3.

#### 28.3. Descobrir os containers presentes

```bash
oc get pod <POD_METAL3> \
  -n openshift-machine-api \
  -o jsonpath='{.spec.containers[*].name}{"\n"}'
```

Essa abordagem evita depender de uma lista fixa de nomes que pode variar entre versões ou implementações.

#### 28.4. Consultar os logs do Ironic

Após identificar o container correspondente:

```bash
oc logs \
  -n openshift-machine-api \
  <POD_METAL3> \
  -c <CONTAINER_IRONIC> \
  --since=30m
```

Para acompanhar novas mensagens:

```bash
oc logs \
  -n openshift-machine-api \
  <POD_METAL3> \
  -c <CONTAINER_IRONIC> \
  -f
```

#### 28.5. Consultar os logs do BMO

Identifique o Pod e o container efetivamente responsáveis pelo Bare Metal Operator.

```bash
oc logs \
  -n openshift-machine-api \
  <POD_BMO> \
  -c <CONTAINER_BMO> \
  --since=30m
```

Os comandos são consultas genéricas do OpenShift aplicadas à arquitetura Metal3 identificada na documentação 4.22. A consulta realizada não recuperou uma lista definitiva dos nomes de todos os containers da implantação pós-pivot.

#### 28.6. Consultar eventos

```bash
oc get events \
  -n openshift-machine-api \
  --sort-by='.lastTimestamp'
```

Compare os eventos com:

- Horário da solicitação de expansão.
- Criação da Machine.
- Alterações do BareMetalHost.
- Operações observadas no BMC.
- Inicialização do equipamento.

---

### 29. Troubleshooting detalhado do BareMetalHost

O `BareMetalHost` será uma das principais fontes de informação durante o diagnóstico de provisionamento físico.

#### 29.1. Consultar todos os estados relevantes

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,STATE:.status.provisioning.state,STATUS:.status.operationalStatus,POWER:.status.poweredOn,CONSUMER:.spec.consumerRef.name,ERROR:.status.errorType'
```

Exemplo:

```text
HOST       STATE          STATUS   POWER   CONSUMER   ERROR
worker-0   provisioned    OK       true    Machine-A
worker-1   provisioned    OK       true    Machine-B
worker-2   registering    error    false   <none>     registration error
```

#### 29.2. Consultar o diagnóstico individual

```bash
oc get bmh worker-2 \
  -n openshift-machine-api \
  -o json | jq '{
    name: .metadata.name,
    bmcAddress: .spec.bmc.address,
    credentialsSecret: .spec.bmc.credentialsName,
    bootMAC: .spec.bootMACAddress,
    desiredPower: .spec.online,
    observedPower: .status.poweredOn,
    operationalStatus: .status.operationalStatus,
    provisioningState: .status.provisioning.state,
    consumer: .spec.consumerRef.name,
    errorType: .status.errorType,
    errorMessage: .status.errorMessage,
    errorCount: .status.errorCount,
    lastUpdated: .status.lastUpdated
  }'
```

Essa consulta permite reunir informações de diferentes camadas em uma única visualização.

#### 29.3. Classes de erros documentadas

| `status.errorType` | Significado | Investigação inicial |
|---|---|---|
| `registration error` | Falha de registro ou comunicação com BMC | Credenciais, rede, MAC, certificados |
| `provisioned registration error` | Falha ao registrar novamente um host já provisionado | Gerenciamento do BMC e registros existentes |
| `inspection error` | Falha de obtenção dos dados do hardware | Boot, IPA, mídia e rede |
| `preparation error` | Falha de preparação ou limpeza | Discos e preparação do equipamento |
| `provisioning error` | Falha ao provisionar ou desprovisionar | Imagem, armazenamento e logs do Ironic |
| `power management error` | Falha ao modificar o estado de energia | BMC e hardware |
| `detach error` | Falha ao desvincular o gerenciamento | Estado do recurso e operações pendentes |

#### 29.4. Interpretando estados operacionais

| `operationalStatus` | Interpretação |
|---|---|
| `OK` | Equipamento gerenciável e informações disponíveis |
| `discovered` | Informações incompletas ou parcialmente funcionais |
| `error` | Erro que exige análise |
| `delayed` | Operação adiada para limitar provisionamentos simultâneos |
| `detached` | Host marcado como não gerenciado |

Um equipamento com `delayed` não deve ser tratado automaticamente como uma falha de hardware.

Já um erro recorrente com aumento de `errorCount` merece investigação da causa informada em `errorMessage`.

---

### 30. Troubleshooting integrado de BareMetalHost, MachineSet, Machine e Node

Vamos aplicar a abordagem de investigação por camadas estudada na aula 7.

#### 30.1. Consultar a quantidade desejada

```bash
oc get machinesets \
  -n openshift-machine-api
```

Exemplo:

```text
NAME                    DESIRED   CURRENT   READY   AVAILABLE
mgmt-01-abc12-worker    6         6         5       5
```

Existe uma divergência entre capacidade desejada e capacidade disponível.

#### 30.2. Identificar a Machine problemática

```bash
oc get machines \
  -n openshift-machine-api \
  -o custom-columns='MACHINE:.metadata.name,PHASE:.status.phase,NODE:.status.nodeRef.name'
```

Exemplo:

```text
MACHINE                 PHASE          NODE
mgmt-worker-x7k2p       Running        worker-0
mgmt-worker-r9m4q       Running        worker-1
mgmt-worker-z8t5s       Running        worker-2
mgmt-worker-v8g3m       Running        worker-3
mgmt-worker-w9q7n       Running        worker-4
mgmt-worker-p4x7k       Provisioned    <none>
```

A última Machine possui infraestrutura provisionada, mas ainda não possui Node associado.

#### 30.3. Identificar o BareMetalHost

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,CONSUMER:.spec.consumerRef.name,STATE:.status.provisioning.state'
```

Exemplo:

```text
HOST       CONSUMER            STATE
worker-5   mgmt-worker-p4x7k   provisioned
```

Já identificamos:

```text
MachineSet: deseja 6 workers
Machine:    Provisioned
BMH:        provisioned
Node:       Ausente
```

Nesse momento, não devemos concentrar toda a investigação novamente no registro do BMC.

A prioridade passa a ser o processo de inicialização e ingresso do servidor no cluster.

#### 30.4. Consultar detalhes da Machine

```bash
oc describe machine mgmt-worker-p4x7k \
  -n openshift-machine-api
```

#### 30.5. Consultar as CSRs

```bash
oc get csr
```

Verifique solicitações pendentes e sua correspondência com o equipamento esperado.

Não aprove indiscriminadamente todas as CSRs pendentes como tentativa genérica de solucionar o provisionamento.

#### 30.6. Consultar os logs do kubelet

Quando o acesso ao servidor estiver disponível:

```bash
ssh core@192.168.10.36
```

```bash
sudo journalctl -fu kubelet
```

Investigue as mensagens concretas relacionadas à inicialização e ao registro do servidor.

---

### 31. Matriz consolidada de troubleshooting

A tabela abaixo poderá ser utilizada como referência rápida durante instalações e expansões.

| BareMetalHost | Machine | Node | Investigação prioritária |
|---|---|---|---|
| Ausente | Ausente | Ausente | Criação dos recursos |
| `registering` | Ausente ou Provisioning | Ausente | BMC, credenciais, MAC e TLS |
| `inspecting` | Variável | Ausente | Virtual Media, IPA e rede |
| `available` | Ausente | Ausente | Estado normal para um host de reserva |
| `available` | Provisioning | Ausente | Seleção e associação do equipamento |
| `preparing` | Provisioning | Ausente | Preparação física e cleaning |
| `provisioning` | Provisioning | Ausente | RHCOS, disco e imagens |
| `provisioned` | Provisioned | Ausente | Boot, Ignition, API e kubelet |
| `provisioned` | Running | NotReady | Sistema operacional, rede e kubelet |
| `provisioned` | Running | Ready | Operacional, sujeito às demais verificações |
| `deprovisioning` | Deleting | Variável | Remoção e limpeza |
| Erro de gerenciamento | Running | Ready | Comunicação Out-of-Band |

Os estados dos diferentes recursos são atualizados de forma assíncrona. A tabela representa hipóteses prioritárias de investigação, e não uma correspondência obrigatória entre todos os controllers.

---

### 32. Estudos de casos de produção

Vamos utilizar alguns cenários simulados para consolidar o raciocínio de diagnóstico.

#### 32.1. Caso 1 — Todos os servidores ligam, mas nenhum inicializa pela mídia

**Sintomas**

- Bootstrap VM operacional.
- Acesso SSH funcionando.
- Containers do Ironic executando.
- Todos os iDRACs acessíveis.
- Servidores ligam.
- Nenhum servidor inicializa pela mídia virtual.

**Hipóteses prioritárias**

1. Bloqueio compartilhado no acesso à mídia.
2. Configuração comum incorreta de Virtual Media.
3. Firmware incompatível.
4. Configuração incorreta do driver Dell.
5. Problema no serviço que disponibiliza as imagens.
6. Falha de confiança TLS compartilhada.

**Primeiras consultas**

```bash
sudo podman ps -a
```

```bash
sudo podman logs -f ironic
```

Verifique também a configuração:

```text
Configuration → Virtual Media → Attach Mode → AutoAttach
```

O fato de todos os servidores apresentarem o mesmo sintoma aumenta a prioridade da investigação de dependências compartilhadas.

---

#### 32.2. Caso 2 — Somente um master não conclui a inspeção

**Sintomas**

```text
master-0 → provisioned
master-1 → provisioned
master-2 → inspecting
```

**Hipóteses prioritárias**

- MAC address incorreto ou duplicado.
- Firmware diferente.
- Configuração individual de Virtual Media.
- Interface com nome diferente.
- Porta do switch configurada incorretamente.
- Problema de hardware.
- Configuração estática do host.

**Estratégia**

Compare o servidor problemático com os dois servidores funcionais.

| Elemento | master-0 | master-1 | master-2 |
|---|---|---|---|
| Firmware | Conferir | Conferir | Conferir |
| AutoAttach | Conferir | Conferir | Conferir |
| Boot mode | Conferir | Conferir | Conferir |
| Interfaces | Conferir | Conferir | Conferir |
| VLAN | Conferir | Conferir | Conferir |
| Endereço MAC | Conferir | Conferir | Conferir |
| Disco de sistema | Conferir | Conferir | Conferir |

O objetivo é identificar uma diferença relevante para o estágio em que o processo foi interrompido.

---

#### 32.3. Caso 3 — Masters concluídos e workers não provisionados

**Sintomas**

```text
Bootstrap VM: removida
API: disponível
master-0: Ready
master-1: Ready
master-2: Ready
worker-0: ausente
worker-1: ausente
worker-2: ausente
```

**Primeiras verificações**

```bash
oc get co baremetal machine-api
```

```bash
oc get pods \
  -n openshift-machine-api \
  -o wide
```

```bash
oc get bmh \
  -n openshift-machine-api
```

```bash
oc get machines \
  -n openshift-machine-api
```

```bash
oc get machinesets \
  -n openshift-machine-api
```

**Hipóteses**

- Falha no gerenciamento Metal3 após o pivot.
- Ausência de conectividade entre o control plane e os BMCs.
- Falha de acesso à mídia a partir da infraestrutura definitiva.
- Configuração incorreta do MachineSet.
- Problemas comuns aos três workers.

---

#### 32.4. Caso 4 — Expansão do MachineSet não adiciona capacidade

**Sintomas**

```text
MachineSet: 6 desejadas
Machines:   6 existentes
Ready:      5
```

O novo equipamento:

```text
BareMetalHost: available
```

Uma Machine permanece:

```text
Provisioning
```

Investigue a associação:

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,CONSUMER:.spec.consumerRef.name,STATE:.status.provisioning.state'
```

Verifique a configuração do provider:

```bash
oc get machineset mgmt-01-abc12-worker \
  -n openshift-machine-api \
  -o json | jq '.spec.template.spec.providerSpec'
```

Confirme:

- Critérios de seleção.
- Disponibilidade do equipamento.
- Existência de outro consumidor.
- Configuração do MachineSet.
- Mensagens da Machine.
- Estado dos componentes de gerenciamento.

---

#### 32.5. Caso 5 — Worker está Ready, mas o BareMetalHost apresenta erro

**Sintomas**

```text
Node:          Ready
Machine:       Running
BareMetalHost: error
```

Essa combinação é possível quando o sistema operacional continua funcionando, mas o gerenciamento Out-of-Band apresenta problemas.

```mermaid
flowchart TB

    BMO[Bare Metal Operator]
    I[Ironic]
    BMC[iDRAC indisponível]

    RHCOS[RHCOS operacional]
    NODE[Node Ready]
    PODS[Workloads executando]

    BMO --> I
    I -. Falha .-> BMC

    RHCOS --> NODE
    NODE --> PODS

    style BMC fill:#ffb3b3,color:#000
    style NODE fill:#b7e4c7,color:#000
```

A prioridade inicial será recuperar o gerenciamento físico.

A remoção da Machine ou o reprovisionamento do servidor poderão ampliar o impacto de uma falha que inicialmente estava limitada ao BMC.

---

### 33. Coleta de evidências de uma instalação com falha

A documentação do OpenShift 4.22 disponibiliza procedimentos específicos para coletar logs de uma instalação que falhou antes da conclusão do bootstrap.

Essa coleta deve ser realizada enquanto os componentes relevantes ainda estão disponíveis.

#### 33.1. Pré-requisitos da coleta automatizada

- A instalação falhou antes da conclusão do bootstrap.
- A Bootstrap VM está executando.
- O acesso SSH está disponível.
- O `ssh-agent` está ativo.
- A chave SSH utilizada na instalação está disponível no agente.
- O diretório original da instalação foi preservado.

#### 33.2. Coleta com gather bootstrap

O procedimento genérico oficial apresenta:

```bash
./openshift-install gather bootstrap \
  --dir ~/clusterconfigs
```

Para o binário específico utilizado em nosso laboratório, a forma correspondente a verificar é:

```bash
./openshift-baremetal-install gather bootstrap \
  --dir ~/clusterconfigs
```

A documentação recuperada apresenta explicitamente o comando com `openshift-install`. A disponibilidade do subcomando no binário Bare Metal extraído deve ser confirmada na versão utilizada antes da execução.

Em instalações IPI, o instalador mantém informações sobre a infraestrutura no diretório utilizado durante a criação do cluster.

A coleta utiliza essas informações para localizar os recursos da instalação.

#### 33.3. Resultado esperado

Exemplo simplificado:

```text
INFO Pulling debug logs from the bootstrap machine
INFO Bootstrap gather logs captured here
```

O resultado é um arquivo compactado com os registros coletados.

A documentação recomenda incluir esse arquivo ao abrir um chamado de suporte relacionado à falha de instalação.

#### 33.4. Se o acesso SSH não estiver disponível

A coleta automatizada poderá não funcionar.

Nesse caso, preserve as evidências disponíveis:

- Saída do instalador.
- Console do Libvirt.
- Console remoto dos servidores.
- Mensagens do BMC.
- Configurações de rede.
- Estado dos componentes que ainda estão acessíveis.

A documentação possui procedimentos separados para coleta manual com e sem acesso SSH. Os detalhes desses procedimentos não foram integralmente recuperados nesta consulta, portanto não serão apresentados caminhos presumidos de coleta.

---

### 34. Coleta de evidências após a disponibilidade do cluster

Quando o Management Cluster já está executando, a documentação orienta utilizar o mecanismo de coleta do próprio OpenShift.

#### 34.1. Executar must-gather

```bash
oc adm must-gather
```

Esse mecanismo é utilizado para obter informações de diagnóstico de um cluster em funcionamento.

#### 34.2. Coletar informações específicas dos recursos Bare Metal

Além da coleta geral, podemos preservar informações relevantes aos recursos estudados.

```bash
oc get bmh \
  -n openshift-machine-api \
  -o yaml \
  > baremetalhosts.yaml
```

```bash
oc get machines \
  -n openshift-machine-api \
  -o yaml \
  > machines.yaml
```

```bash
oc get machinesets \
  -n openshift-machine-api \
  -o yaml \
  > machinesets.yaml
```

```bash
oc get events \
  -n openshift-machine-api \
  --sort-by='.lastTimestamp' \
  > machine-api-events.txt
```

```bash
oc get nodes -o wide \
  > nodes.txt
```

```bash
oc get clusteroperators \
  > clusteroperators.txt
```

Essas consultas constituem uma proposta complementar de organização das evidências de troubleshooting.

#### 34.3. Informações sensíveis

Antes de compartilhar os dados coletados, avalie a presença de:

- Credenciais.
- Pull Secrets.
- Tokens.
- Chaves SSH privadas.
- Kubeconfigs.
- Informações internas de rede.
- Identificadores de hardware.
- Dados de autenticação dos BMCs.

> **Importante:** o repositório GitHub utilizado para armazenar as aulas deve conter exemplos sanitizados. Logs reais, arquivos de instalação e coleções de suporte precisam ser armazenados em locais apropriados para informações sensíveis.

---

### 35. Árvore de decisão para troubleshooting

O fluxo abaixo consolida a metodologia de diagnóstico desta aula.

```mermaid
flowchart TD

    A[Instalação ou expansão com falha]

    A --> B{Bootstrap já foi concluído?}

    B -->|Não| C{Bootstrap VM executando?}

    C -->|Não| D[Verificar instalador, imagens e Libvirt]

    C -->|Sim| E{Bootstrap acessível?}

    E -->|Não| F[Verificar console, bridge, IP e SSH]

    E -->|Sim| G[Consultar Podman e bootkube]

    G --> H{Ironic operacional?}

    H -->|Não| I[Investigar containers e inicialização]

    H -->|Sim| J{BMC acessível?}

    J -->|Não| K[Investigar rede, TLS e credenciais]

    J -->|Sim| L{Virtual Media funciona?}

    L -->|Não| M[Verificar firmware, AutoAttach e portas]

    L -->|Sim| N{Inspeção concluída?}

    N -->|Não| O[Investigar IPA, interfaces e rede]

    N -->|Sim| P{RHCOS instalado?}

    P -->|Não| Q[Investigar imagem, cleaning e disco]

    P -->|Sim| R[Investigar boot, Ignition e API]

    B -->|Sim| S[Consultar Metal3 e Machine API]

    S --> T{BareMetalHost provisioned?}

    T -->|Não| U[Investigar BMO, Ironic e hardware]

    T -->|Sim| V{Machine possui nodeRef?}

    V -->|Não| W[Investigar rede, Ignition, CSR e kubelet]

    V -->|Sim| X{Node Ready?}

    X -->|Não| Y[Investigar RHCOS, kubelet e rede]

    X -->|Sim| Z[Validar Operators e concluir diagnóstico]
```

Essa árvore representa um roteiro de investigação adaptado ao laboratório com Redfish Virtual Media e Provisioning Network desabilitada.

---

### 36. Comandos essenciais de troubleshooting

#### 36.1. Provisioner RHEL 9.8

| Objetivo | Comando |
|---|---|
| Listar VMs em execução | `sudo virsh list` |
| Consultar console da Bootstrap VM | `sudo virsh console <VM>` |
| Consultar storage pools | `sudo virsh pool-list --all` |
| Consultar rede | `sudo nmstatectl show` |
| Validar configuração NMState | `nmstatectl gc <arquivo.yaml>` |
| Verificar socket QEMU | `sudo systemctl status virtqemud.socket` |
| Consultar NTP | `chronyc sources` |
| Acessar Bootstrap VM | `ssh core@192.168.10.8` |

#### 36.2. Bootstrap VM

| Objetivo | Comando |
|---|---|
| Consultar logs gerais | `sudo journalctl -xe` |
| Acompanhar bootstrap | `sudo journalctl -b -f -u bootkube.service` |
| Listar containers | `sudo podman ps` |
| Incluir containers encerrados | `sudo podman ps -a` |
| Consultar Ironic | `sudo podman logs -f ironic` |
| Consultar outro componente | `sudo podman logs -f <container>` |

#### 36.3. Servidores físicos

| Objetivo | Comando ou mecanismo |
|---|---|
| Acessar RHCOS | `ssh core@<IP>` |
| Acompanhar kubelet | `sudo journalctl -fu kubelet` |
| Verificar boot físico | Console remoto do iDRAC |
| Verificar Virtual Media | Console de gerenciamento do BMC |
| Verificar firmware | Inventário do fabricante |

#### 36.4. Management Cluster

| Objetivo | Comando |
|---|---|
| Verificar Bare Metal Operator | `oc get co baremetal` |
| Verificar Machine API | `oc get co machine-api` |
| Listar hosts | `oc get bmh -n openshift-machine-api` |
| Consultar um host | `oc describe bmh <host> -n openshift-machine-api` |
| Consultar inventário | `oc get hardwaredata -n openshift-machine-api` |
| Consultar Machines | `oc get machines -n openshift-machine-api` |
| Consultar MachineSets | `oc get machinesets -n openshift-machine-api` |
| Consultar componentes Metal3 | `oc get pods -n openshift-machine-api -o wide` |
| Consultar eventos | `oc get events -n openshift-machine-api` |
| Consultar CSRs | `oc get csr` |
| Consultar Nodes | `oc get nodes -o wide` |
| Consultar Operators | `oc get clusteroperators` |
| Coleta geral | `oc adm must-gather` |

---

### 37. Operações que devem ser evitadas durante uma investigação inicial

Em ambientes Bare Metal, determinadas ações utilizadas para tentar resolver rapidamente uma falha podem provocar perda de evidências, indisponibilidade ou operações físicas inesperadas.

| Operação | Risco |
|---|---|
| Excluir uma Machine sem avaliar seu consumidor | Remoção ou substituição da infraestrutura |
| Excluir um BareMetalHost em uso | Interrupção do gerenciamento ou desprovisionamento |
| Alterar `spec.online` sem verificar workloads | Desligamento físico |
| Desabilitar cleaning indiscriminadamente | Manter o equipamento em estado inadequado |
| Alterar `rootDeviceHints` sem validar os discos | Instalação sobre dispositivo incorreto |
| Desabilitar validação TLS permanentemente | Redução da segurança do gerenciamento |
| Aprovar todas as CSRs indiscriminadamente | Autorização de solicitações não verificadas |
| Remover finalizers manualmente | Interrupção de operações de limpeza ou gerenciamento |
| Ignorar drain automaticamente | Indisponibilidade de workloads |
| Recriar toda a instalação antes da coleta | Perda de evidências relevantes |

Essas precauções serão ainda mais importantes quando o Management Cluster estiver executando máquinas virtuais pertencentes a diversos Hosted Clusters.

Uma operação aparentemente limitada ao gerenciamento de um servidor poderá afetar simultaneamente vários ambientes consumidores.

---

### 38. Exercícios práticos de diagnóstico

Para consolidar o conhecimento desta aula, considere os seguintes cenários antes de consultar a resposta.

#### Exercício 1 — Bootstrap sem conectividade

```text
virsh list:
Bootstrap VM running

SSH:
Connection timed out

Console:
Endereço IP ausente
```

**Qual camada investigar primeiro?**

A configuração da rede da Bootstrap VM, incluindo os parâmetros estáticos do bootstrap, a bridge `baremetal` e a infraestrutura física de conectividade.

Ainda não existe evidência suficiente para priorizar o Ironic ou os BMCs.

---

#### Exercício 2 — Redfish funciona, Virtual Media falha

```text
BMC acessível: Sim
Autenticação: Sucesso
Controle de energia: Sucesso
Montagem da mídia: Falha
```

**Quais elementos investigar?**

- `idrac-virtualmedia://`.
- AutoAttach.
- Firmware.
- Serviço de mídia.
- Fluxos TCP 6180 e 6183.
- Comunicação iniciada pelo BMC.
- Certificados aplicáveis.

---

#### Exercício 3 — BareMetalHost provisionado e Machine sem Node

```text
BareMetalHost: provisioned
Machine: Provisioned
Node: Ausente
```

**Qual é a prioridade?**

Investigar o caminho entre o sistema operacional instalado e o registro no Kubernetes.

- Boot local.
- IP e bond.
- DNS.
- Ignition.
- API.
- CSR.
- Kubelet.

---

#### Exercício 4 — Falha após o pivot

```text
Bootstrap VM: removida
Masters: Ready
Workers: não provisionados
BMCs: acessíveis pelo provisioner
```

**Qual dependência ainda precisa ser verificada?**

A conectividade e o funcionamento da infraestrutura Metal3 executada no Management Cluster, incluindo os caminhos necessários entre os control plane nodes e os BMCs.

---

#### Exercício 5 — Problema de gerenciamento sem impacto imediato nos workloads

```text
Node: Ready
Machine: Running
BareMetalHost: power management error
```

**Qual é a primeira ação recomendada?**

Investigar o gerenciamento Out-of-Band e o estado do BMC, preservando inicialmente o servidor e os workloads em funcionamento.

---

### 39. Conhecimentos necessários para concluir esta aula

Ao final do estudo, você deverá conseguir responder às seguintes questões.

**Bootstrap e provisioner**

- Como confirmar que a Bootstrap VM foi criada?
- Como diferenciar uma falha do Libvirt de uma falha da rede?
- Como acessar o console da VM?
- Quais logs devem ser consultados durante o bootstrap?
- Por que a ausência da VM possui significados diferentes antes e depois do pivot?

**Ironic e gerenciamento físico**

- Como identificar uma falha no registro de um BMC?
- Como diferenciar falhas de autenticação e montagem de Virtual Media?
- Qual é a importância do AutoAttach no Dell iDRAC?
- Como investigar incompatibilidade de firmware?
- Por que o acesso ao BMC não comprova que a mídia virtual está acessível?

**Provisionamento**

- Como diagnosticar um MAC address duplicado?
- Como investigar falhas de inspeção?
- Qual é a diferença entre cleaning e provisioning?
- Como verificar a seleção do disco de instalação?
- Como investigar uma configuração NMState incorreta?

**Integração com o OpenShift**

- Como correlacionar BareMetalHost, MachineSet, Machine e Node?
- Como identificar uma falha ocorrida após o pivot?
- Como investigar uma Machine em `Provisioned` sem `nodeRef`?
- Quando utilizar `gather bootstrap`?
- Quando utilizar `oc adm must-gather`?

Com essa aula, concluímos o estudo dos principais mecanismos de diagnóstico da instalação e do provisionamento físico.

Resta uma aula para completarmos a Fase 2, dedicada à validação pós-instalação do Management Cluster e à avaliação de sua prontidão para receber o OpenShift Virtualization.

---

### Referências oficiais consultadas

**Red Hat OpenShift Container Platform 4.22**

#### Fluxo de instalação e troubleshooting

- [Installation overview — Bare Metal IPI](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-installation_overview_verify_bare_metal_ipi_prerequisites)
- [Troubleshooting the installation program workflow](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/troubleshoot-ipi_install_troubleshooting_install_program_workflow)
- [Troubleshooting install-config.yaml](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/troubleshoot-ipi_install_troubleshooting_install_config)

#### Provisioner e Bootstrap VM

- [Preparing the provisioner node for OpenShift Container Platform installation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-preparing_the_provisioner_node_for_openshift_install_install_a_bare_metal_ipi_cluster)
- [Configuring networking](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_networking_install_a_bare_metal_ipi_cluster)
- [Troubleshooting bootstrap VM issues](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_troubleshooting_bootstrap_vm_troubleshoot_bare_metal_ipi_installation)
- [Bootstrap VM cannot boot up the cluster nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_troubleshooting_bootstrap_vm_cannot_boot_troubleshoot_bare_metal_ipi_installation)
- [Inspecting logs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_troubleshooting_bootstrap_vm_inspecting_logs_troubleshoot_bare_metal_ipi_installation)
- [Troubleshooting SSH access to cluster nodes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-troubleshooting_ssh_access_to_cluster_nodes_troubleshoot_bare_metal_ipi_installation)

#### Redfish Virtual Media e BMCs

- [Redfish virtual media for Dell iDRAC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-redfish_virtual_media_for_dell_idrac)
- [Firmware requirements for installing with virtual media](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-ipi_install_firmware_requirements_for_installing_with_virtual_media_verify_bare_metal_ipi_prerequisites)
- [Port access for the out-of-band management IP address](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-network_requirements_out_of_band_verify_bare_metal_ipi_prerequisites)
- [Deploying with no provisioning network](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-modifying_install_config_for_no_provisioning_network_install_a_bare_metal_ipi_cluster)

#### Configuração estática e NMState

- [Configuring host network interfaces](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)
- [Configuring host network interfaces for dual-port NIC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_dual_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)
- [Additional installation configuration parameters](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-additional_install_config_parameters_install_a_bare_metal_ipi_cluster)
- [Checking NTP server synchronization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-checking_ntp_sync_install_a_bare_metal_ipi_cluster)

#### Bare Metal Operator e provisionamento pós-instalação

- [Cluster Baremetal Operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-cluster_bare_metal_operator_capability)
- [Bare Metal Operator architecture](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-bmo_bare_metal_operator_architecture_configure_bare_metal_post_installation)
- [The BareMetalHost spec](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-the_baremetalhost_spec)
- [The BareMetalHost status](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-the_baremetalhost_status)
- [Preparing the bare-metal node](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-ipi_install_preparing_the_bare_metal_node)
- [Provisioning the bare-metal node](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-ipi_install_provisioning_the_bare_metal_node)
- [Diagnosing a duplicate MAC address when provisioning a new host](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-ipi_install_diagnosing_duplicate_mac_address)

#### Machine API

- [Machine API overview](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-machine_api_overview)
- [Machine phases](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-machine_about_phases)
- [The machine lifecycle](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-machine_about_lifecycle)

#### Coleta de evidências

- [Gathering logs from a failed installation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/troubleshoot-installation_bootstrap_gather)

---

<a name="aula-11"></a>

## Aula 11 — Validação pós-instalação do Management Cluster IPI Bare Metal e preparação para OpenShift Virtualization

[↑ Voltar ao índice](#indice)

**Fase 2 — Bare Metal e instalação do Management Cluster**

**Versões de referência:**

- Red Hat OpenShift Container Platform 4.22.
- Red Hat OpenShift Virtualization 4.22.

---

### 1. Objetivos da aula

Chegamos à última aula da Fase 2.

Durante esta fase, estudamos o planejamento da infraestrutura física, a arquitetura de instalação IPI Bare Metal, o provisionamento dos servidores, a configuração de rede, a administração do hardware, os domínios de falha e os procedimentos de troubleshooting.

Agora precisamos responder a uma questão fundamental para a continuidade do projeto.

**O Management Cluster está efetivamente preparado para executar uma infraestrutura de virtualização que hospedará múltiplos clusters OpenShift?**

A conclusão bem-sucedida do instalador representa apenas uma parte dessa validação.

Precisamos avaliar se a infraestrutura possui as características necessárias para sustentar:

- O próprio Management Cluster.
- OpenShift Virtualization.
- Máquinas virtuais de produção.
- Live Migration.
- Hosted Control Planes.
- Workers virtualizados dos Hosted Clusters.
- Operações de manutenção.
- Expansão de capacidade.
- Recuperação diante de falhas físicas.

Ao final desta aula, você deverá conseguir executar um procedimento de aceite técnico da infraestrutura antes de iniciar a instalação do OpenShift Virtualization.

> **Escopo:** esta aula apresenta um procedimento de validação baseado nos requisitos documentados para as versões 4.22. Os resultados dos comandos são ilustrativos. Nenhuma infraestrutura física foi efetivamente inspecionada ou homologada durante a elaboração deste material.

---

### 2. Arquitetura de referência para a validação

Utilizaremos a arquitetura final planejada na aula anterior.

#### 2.1. Inventário físico

| Servidor | Função | Endereço IP | Failure Domain |
|---|---|---|---|
| master-0 | Control plane | 192.168.10.11 | rack-a |
| master-1 | Control plane | 192.168.10.12 | rack-b |
| master-2 | Control plane | 192.168.10.13 | rack-c |
| infra-0 | Infraestrutura | 192.168.10.21 | rack-a |
| infra-1 | Infraestrutura | 192.168.10.22 | rack-b |
| infra-2 | Infraestrutura | 192.168.10.23 | rack-c |
| worker-0 | Virtualização | 192.168.10.31 | rack-a |
| worker-1 | Virtualização | 192.168.10.32 | rack-b |
| worker-2 | Virtualização | 192.168.10.33 | rack-c |
| worker-3 | Virtualização | 192.168.10.34 | rack-a |
| worker-4 | Virtualização | 192.168.10.35 | rack-b |
| worker-5 | Virtualização | 192.168.10.36 | rack-c |

Essa topologia representa a arquitetura-alvo do laboratório. Se o ambiente ainda possuir apenas os três workers iniciais, os critérios quantitativos deverão ser ajustados à capacidade efetivamente instalada.

#### 2.2. Arquitetura lógica

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster — OCP 4.22"]

        subgraph CP["Control Plane"]
            M0[master-0]
            M1[master-1]
            M2[master-2]
        end

        subgraph INFRA["Infraestrutura"]
            I0[infra-0]
            I1[infra-1]
            I2[infra-2]
        end

        subgraph COMPUTE["Workers destinados à virtualização"]
            W0[worker-0]
            W1[worker-1]
            W2[worker-2]
            W3[worker-3]
            W4[worker-4]
            W5[worker-5]
        end

    end

    STORAGE[Storage persistente]
    NETWORK[Infraestrutura de rede]
    BMC[Gerenciamento Out-of-Band]
    DNS[DNS e NTP]

    MGMT --- STORAGE
    MGMT --- NETWORK
    MGMT --- BMC
    MGMT --- DNS

    style COMPUTE fill:#d8f3dc
    style CP fill:#dbeafe
    style INFRA fill:#fff3cd
```

Nossa validação deverá abranger todas essas camadas.

---

### 3. Estratégia de aceite técnico

Vamos dividir o procedimento em cinco níveis de validação.

| Nível | Objetivo |
|---|---|
| 1 | Confirmar a saúde do OpenShift recém-instalado |
| 2 | Confirmar a integridade da infraestrutura Bare Metal |
| 3 | Validar os requisitos físicos de virtualização |
| 4 | Validar rede, armazenamento e capacidade |
| 5 | Determinar a prontidão para instalação e homologação |

O fluxo de decisão será:

```mermaid
flowchart TD

    A[Instalação IPI concluída]

    B{OpenShift saudável?}

    C{Hardware e Metal3 operacionais?}

    D{Requisitos de virtualização atendidos?}

    E{Rede e armazenamento preparados?}

    F{Capacidade e redundância adequadas?}

    G[Autorizar instalação do OpenShift Virtualization]

    H[Executar homologação com VMs]

    X[Corrigir pendências]

    A --> B

    B -->|Sim| C
    C -->|Sim| D
    D -->|Sim| E
    E -->|Sim| F
    F -->|Sim| G

    B -->|Não| X
    C -->|Não| X
    D -->|Não| X
    E -->|Não| X
    F -->|Não| X

    G --> H

    X --> B
```

Precisamos distinguir dois momentos de aceite.

| Momento | Significado |
|---|---|
| Pronto para instalar | Infraestrutura atende aos pré-requisitos definidos |
| Pronto para produção | Plataforma instalada, testada e validada com workloads reais ou representativos |

A Fase 2 nos conduzirá ao primeiro momento. Durante a Fase 3, avançaremos para a homologação da camada de virtualização.

---

### 4. Etapa 1 — Validar a identidade e a versão do cluster

Começaremos confirmando que estamos administrando o cluster correto.

Isso é especialmente importante quando o ambiente passar a possuir múltiplos Hosted Clusters e diversos arquivos `kubeconfig`.

#### 4.1. Configurar o acesso administrativo

```bash
export KUBECONFIG=~/clusterconfigs/auth/kubeconfig
```

Consulte a identidade:

```bash
oc whoami
```

Consulte o endereço do servidor:

```bash
oc whoami --show-server
```

Resultado esperado para o laboratório:

```text
https://api.mgmt-01.example.com:6443
```

Antes de qualquer alteração administrativa futura, confirme se o contexto corresponde ao Management Cluster.

#### 4.2. Verificar a versão instalada

```bash
oc get clusterversion
```

Exemplo:

```text
NAME      VERSION   AVAILABLE   PROGRESSING   MESSAGE
version   4.22.z    True        False         Cluster version is 4.22.z
```

O valor `4.22.z` representa o nível de atualização efetivamente instalado.

Para consultar detalhes:

```bash
oc describe clusterversion version
```

#### 4.3. Consultar a release efetivamente utilizada

```bash
oc get clusterversion version \
  -o json | jq '.status.desired'
```

Exemplo ilustrativo:

```json
{
  "version": "4.22.z",
  "image": "quay.io/openshift-release-dev/ocp-release@sha256:..."
}
```

Registre essas informações como parte da configuração inicial do ambiente.

#### 4.4. Consultar o histórico

```bash
oc get clusterversion version \
  -o json | jq '.status.history'
```

Observe o estado da instalação mais recente.

A documentação oficial de validação pós-instalação recomenda verificar a versão, o estado do cluster e o progresso dos Operators quando a instalação ainda estiver em andamento.

#### 4.5. Critério de aceite

- [ ] Acesso ao Management Cluster correto.
- [ ] Versão da linha 4.22 confirmada.
- [ ] Release instalada identificada.
- [ ] Instalação concluída.
- [ ] Nenhuma atualização inesperada em andamento.
- [ ] Histórico da instalação registrado.

---

### 5. Etapa 2 — Validar a topologia de alta disponibilidade

Essa é uma verificação particularmente importante para o OpenShift Virtualization.

A documentação do OpenShift 4.22 estabelece que o modelo de replicação dos componentes principais da plataforma é determinado pelos campos:

```text
controlPlaneTopology
infrastructureTopology
```

Esses campos estão disponíveis no recurso `Infrastructure`.

#### 5.1. Consultar o recurso Infrastructure

```bash
oc get infrastructure cluster -o yaml
```

Para consultar somente os campos relevantes:

```bash
oc get infrastructure cluster \
  -o json | jq '{
    infrastructureName: .status.infrastructureName,
    platform: .status.platformStatus.type,
    controlPlaneTopology: .status.controlPlaneTopology,
    infrastructureTopology: .status.infrastructureTopology
  }'
```

Resultado esperado:

```json
{
  "infrastructureName": "mgmt-01-abc12",
  "platform": "BareMetal",
  "controlPlaneTopology": "HighlyAvailable",
  "infrastructureTopology": "HighlyAvailable"
}
```

#### 5.2. Entendendo os campos

| Campo | Finalidade |
|---|---|
| `infrastructureName` | Identificação da infraestrutura do cluster |
| `platformStatus.type` | Plataforma utilizada |
| `controlPlaneTopology` | Modelo de disponibilidade do control plane |
| `infrastructureTopology` | Modelo de disponibilidade dos componentes de infraestrutura |

#### 5.3. HighlyAvailable e SingleReplica

| Configuração | Comportamento |
|---|---|
| `HighlyAvailable` | Disponibiliza o modelo redundante dos componentes abrangidos |
| `SingleReplica` | Utiliza modelo sem redundância desses componentes |

A documentação estabelece que, para utilizar os recursos de alta disponibilidade do OpenShift Virtualization, o cluster precisa ter sido instalado com três control plane nodes e apresentar:

```yaml
status:
  controlPlaneTopology: HighlyAvailable
```

No nosso projeto, esperamos também:

```yaml
infrastructureTopology: HighlyAvailable
```

#### 5.4. Por que essa verificação é importante?

A existência de vários workers não modifica, por si só, a topologia de disponibilidade definida para o control plane.

A documentação alerta que determinadas configurações necessárias para virtualização precisam ser consideradas durante a instalação do cluster, pois algumas não podem ser alteradas posteriormente.

> **Cuidado:** não tente corrigir uma topologia inadequada editando diretamente os campos de `status` do recurso Infrastructure. Uma divergência nessa etapa exige revisão da arquitetura e do método de instalação.

#### 5.5. Limite da validação

Uma topologia `HighlyAvailable` confirma uma característica do modelo de replicação da plataforma.

Ela não garante automaticamente:

- Alta disponibilidade das máquinas virtuais.
- Live Migration.
- Redundância de armazenamento.
- Distribuição dos Hosted Control Planes.
- Disponibilidade das aplicações.
- Capacidade suficiente durante falhas.

Essas características possuem requisitos adicionais.

---

### 6. Etapa 3 — Validar os Cluster Operators

Uma instalação concluída precisa ter seus componentes estabilizados antes que novas responsabilidades sejam adicionadas.

Execute:

```bash
oc get clusteroperators
```

Ou:

```bash
oc get co
```

#### 6.1. Condições esperadas

| Condição | Valor esperado após estabilização |
|---|---|
| `AVAILABLE` | `True` |
| `PROGRESSING` | `False` |
| `DEGRADED` | `False` |

#### 6.2. Componentes prioritários

| Cluster Operator | Importância para o projeto |
|---|---|
| `authentication` | Acesso e autenticação administrativa |
| `baremetal` | Gerenciamento físico pelo Metal3 |
| `dns` | Resolução de nomes dentro do cluster |
| `etcd` | Persistência e consistência do estado |
| `image-registry` | Disponibilidade do Registry interno, quando utilizado |
| `ingress` | Exposição dos serviços |
| `kube-apiserver` | API do Kubernetes |
| `kube-controller-manager` | Reconciliação dos recursos |
| `kube-scheduler` | Agendamento dos workloads |
| `machine-api` | Gerenciamento das Machines |
| `machine-config` | Configuração e manutenção do RHCOS |
| `monitoring` | Observabilidade |
| `network` | Infraestrutura de rede |
| `operator-lifecycle-manager` | Administração de Operators |

#### 6.3. Identificar Operators degradados

```bash
oc get clusteroperators -o json | jq -r '
  .items[]
  | .metadata.name as $name
  | .status.conditions[]
  | select(
      .type == "Degraded"
      and .status == "True"
    )
  | [$name, .reason, .message]
  | @tsv
'
```

Em um ambiente estabilizado e sem Operators degradados, esperamos que essa consulta não apresente resultados.

#### 6.4. Identificar Operators indisponíveis

```bash
oc get clusteroperators -o json | jq -r '
  .items[]
  | .metadata.name as $name
  | .status.conditions[]
  | select(
      .type == "Available"
      and .status != "True"
    )
  | [$name, .status, .message]
  | @tsv
'
```

#### 6.5. Investigar uma condição específica

```bash
oc describe clusteroperator network
```

```bash
oc describe clusteroperator machine-config
```

```bash
oc describe clusteroperator baremetal
```

Analise:

- Condições atuais.
- Mensagens associadas.
- Motivo da condição.
- Horário da última transição.
- Recursos relacionados.

> **Critério de aceite proposto:** não iniciar a implantação da camada de virtualização enquanto existirem degradações persistentes e sem causa conhecida nos componentes fundamentais do Management Cluster.

---

### 7. Etapa 4 — Validar os Nodes

#### 7.1. Consultar a visão geral

```bash
oc get nodes -o wide
```

Resultado ilustrativo:

```text
NAME       STATUS   ROLES           INTERNAL-IP
master-0   Ready    master          192.168.10.11
master-1   Ready    master          192.168.10.12
master-2   Ready    master          192.168.10.13
infra-0    Ready    infra,worker    192.168.10.21
infra-1    Ready    infra,worker    192.168.10.22
infra-2    Ready    infra,worker    192.168.10.23
worker-0   Ready    worker          192.168.10.31
worker-1   Ready    worker          192.168.10.32
worker-2   Ready    worker          192.168.10.33
worker-3   Ready    worker          192.168.10.34
worker-4   Ready    worker          192.168.10.35
worker-5   Ready    worker          192.168.10.36
```

Os nomes e papéis efetivamente apresentados dependerão da configuração implementada.

#### 7.2. Verificar as condições de saúde

```bash
oc describe node worker-0
```

Observe especialmente:

```text
Conditions:
  MemoryPressure     False
  DiskPressure       False
  PIDPressure        False
  Ready              True
```

| Condição | Resultado esperado |
|---|---|
| `Ready` | `True` |
| `MemoryPressure` | `False` |
| `DiskPressure` | `False` |
| `PIDPressure` | `False` |

Essas condições serão importantes porque os workers passarão a executar Pods `virt-launcher` responsáveis pelas máquinas virtuais.

#### 7.3. Identificar condições anormais em todos os servidores

```bash
oc get nodes -o json | jq -r '
  .items[]
  | .metadata.name as $node
  | .status.conditions[]
  | select(
      (.type == "Ready" and .status != "True")
      or
      (
        (
          .type == "MemoryPressure"
          or .type == "DiskPressure"
          or .type == "PIDPressure"
        )
        and .status != "False"
      )
    )
  | [$node, .type, .status, .message]
  | @tsv
'
```

Essa consulta foi construída para destacar condições indesejadas antes da implantação da virtualização.

#### 7.4. Verificar a versão do sistema operacional

```bash
oc get nodes \
  -o custom-columns='NODE:.metadata.name,OS:.status.nodeInfo.osImage,KERNEL:.status.nodeInfo.kernelVersion,ARCH:.status.nodeInfo.architecture'
```

Exemplo:

```text
NODE       OS                          KERNEL          ARCH
worker-0   Red Hat Enterprise Linux... <versão>       amd64
worker-1   Red Hat Enterprise Linux... <versão>       amd64
worker-2   Red Hat Enterprise Linux... <versão>       amd64
```

Investigue diferenças inesperadas de versão entre servidores pertencentes ao mesmo grupo operacional.

---

### 8. Etapa 5 — Validar os MachineConfigPools

Essa é uma das verificações mais importantes antes da instalação de novos componentes que dependem da configuração dos servidores.

O Machine Config Operator administra o estado do sistema operacional dos nodes.

Uma alteração pendente ou degradada pode representar uma configuração incompleta da infraestrutura.

#### 8.1. Consultar os pools

```bash
oc get machineconfigpool
```

Ou:

```bash
oc get mcp
```

Resultado esperado para um ambiente com pools padrão:

```text
NAME     UPDATED   UPDATING   DEGRADED   MACHINECOUNT   READYMACHINECOUNT   UPDATEDMACHINECOUNT
master   True      False      False      3              3                   3
worker   True      False      False      9              9                   9
```

Nesse exemplo, os três infra nodes continuam gerenciados pelo pool `worker`.

Caso exista um MachineConfigPool específico de infraestrutura, a distribuição das quantidades será diferente.

#### 8.2. Interpretando as condições

| Campo | Significado |
|---|---|
| `UPDATED` | Configuração atual aplicada aos nodes |
| `UPDATING` | Aplicação de configuração em andamento |
| `DEGRADED` | Falha de configuração no pool |
| `MACHINECOUNT` | Quantidade de nodes gerenciados |
| `READYMACHINECOUNT` | Quantidade de nodes prontos |
| `UPDATEDMACHINECOUNT` | Quantidade com a configuração atual |
| `DEGRADEDMACHINECOUNT` | Quantidade de nodes degradados |

#### 8.3. Exemplo de condição inadequada

```text
NAME     UPDATED   UPDATING   DEGRADED   MACHINECOUNT   READY   UPDATED
worker   False     True       False      9              8       8
```

Nesse cenário, ainda existe uma alteração em andamento.

Precisamos identificar qual node está pendente.

#### 8.4. Consultar a configuração desejada e atual

```bash
oc get nodes -o json | jq -r '
  .items[]
  | [
      .metadata.name,
      .metadata.annotations["machineconfiguration.openshift.io/currentConfig"],
      .metadata.annotations["machineconfiguration.openshift.io/desiredConfig"],
      .metadata.annotations["machineconfiguration.openshift.io/state"]
    ]
  | @tsv
'
```

Exemplo ilustrativo:

```text
worker-0  rendered-worker-abc  rendered-worker-abc  Done
worker-1  rendered-worker-abc  rendered-worker-abc  Done
worker-2  rendered-worker-xyz  rendered-worker-abc  Working
```

O `worker-2` ainda está processando uma alteração.

#### 8.5. Investigar o MachineConfigPool

```bash
oc describe machineconfigpool worker
```

Consulte os componentes responsáveis pela aplicação das configurações:

```bash
oc get pods \
  -n openshift-machine-config-operator \
  -o wide
```

#### 8.6. Critérios de aceite

- [ ] Todos os pools esperados estão presentes.
- [ ] `UPDATED=True`.
- [ ] `UPDATING=False`.
- [ ] `DEGRADED=False`.
- [ ] Todos os nodes esperados estão atualizados.
- [ ] Nenhum node possui configuração inesperadamente pendente.
- [ ] Não existem alterações disruptivas concorrentes planejadas.

---

### 9. Etapa 6 — Validar a infraestrutura Metal3 e Bare Metal

Na aula 10, aprendemos a investigar o provisionamento físico.

Agora utilizaremos os mesmos componentes como parte do procedimento de aceite.

#### 9.1. Verificar os Operators de infraestrutura

```bash
oc get co baremetal machine-api
```

#### 9.2. Consultar os BareMetalHosts

```bash
oc get bmh -n openshift-machine-api
```

#### 9.3. Consultar o estado detalhado

```bash
oc get bmh \
  -n openshift-machine-api \
  -o custom-columns='HOST:.metadata.name,STATE:.status.provisioning.state,STATUS:.status.operationalStatus,DESIRED:.spec.online,POWER:.status.poweredOn,ERROR:.status.errorType'
```

Exemplo:

```text
HOST       STATE                   STATUS   DESIRED   POWER   ERROR
master-0   externally provisioned  OK       true      true
master-1   externally provisioned  OK       true      true
master-2   externally provisioned  OK       true      true
worker-0   provisioned             OK       true      true
worker-1   provisioned             OK       true      true
worker-2   provisioned             OK       true      true
```

#### 9.4. Verificar as Machines

```bash
oc get machines \
  -n openshift-machine-api \
  -o wide
```

#### 9.5. Verificar os MachineSets

```bash
oc get machinesets \
  -n openshift-machine-api
```

Exemplo:

```text
NAME                            DESIRED   CURRENT   READY   AVAILABLE
mgmt-01-abc12-infra             3         3         3       3
mgmt-01-abc12-virtualization    6         6         6       6
```

Os nomes dos MachineSets são exemplos da organização planejada.

#### 9.6. Validar as associações

```mermaid
flowchart LR

    BMH["BareMetalHost<br/>worker-0"]

    MACHINE["Machine<br/>mgmt-worker-x7k2p"]

    NODE["Node<br/>worker-0"]

    BMC["iDRAC<br/>192.168.100.31"]

    BMH -->|consumerRef| MACHINE
    MACHINE -->|nodeRef| NODE
    BMH --> BMC
```

Confirme que cada servidor operacional corresponde ao recurso correto.

#### 9.7. Verificar os componentes Metal3

```bash
oc get pods \
  -n openshift-machine-api \
  -o wide
```

Confirme:

- Infraestrutura Metal3 operacional.
- Ausência de reinicializações recorrentes.
- Ausência de falhas de provisionamento.
- Gerenciamento dos BMCs disponível.
- Correspondência entre o inventário físico e o lógico.

Um servidor pode estar `Ready` enquanto seu BMC está inacessível. Essa condição precisa ser tratada antes de considerarmos o equipamento plenamente gerenciável.

---

### 10. Etapa 7 — Validar o etcd

O Management Cluster passará a executar uma quantidade adicional de recursos Kubernetes relacionados à virtualização e aos Hosted Control Planes.

Por isso, precisamos estabelecer uma linha de base de desempenho do etcd antes de adicionar essas cargas.

#### 10.1. Verificar o Cluster Operator

```bash
oc get clusteroperator etcd
```

```bash
oc describe clusteroperator etcd
```

#### 10.2. Verificar os Pods

```bash
oc get pods \
  -n openshift-etcd \
  -l k8s-app=etcd \
  -o wide
```

Resultado ilustrativo:

```text
NAME            READY   STATUS    NODE
etcd-master-0   5/5     Running   master-0
etcd-master-1   5/5     Running   master-1
etcd-master-2   5/5     Running   master-2
```

A quantidade de containers apresentada poderá variar.

#### 10.3. Validar a distribuição entre racks

Relacione os membros do etcd com os labels de topologia.

```bash
oc get nodes \
  -l node-role.kubernetes.io/master \
  -L topology.kubernetes.io/zone
```

Resultado esperado no laboratório:

```text
NAME       STATUS   ZONE
master-0   Ready    rack-a
master-1   Ready    rack-b
master-2   Ready    rack-c
```

#### 10.4. Monitorar a latência de replicação

No console:

```text
Observe → Metrics
```

Utilize:

```promql
1000 *
histogram_quantile(
  0.99,
  rate(etcd_network_peer_round_trip_time_seconds_bucket[5m])
)
```

O resultado será apresentado em milissegundos.

#### 10.5. Monitorar o WAL fsync

```promql
1000 *
histogram_quantile(
  0.99,
  rate(etcd_disk_wal_fsync_duration_seconds_bucket[2m])
)
```

#### 10.6. Monitorar mudanças de líder

```promql
increase(etcd_server_leader_changes_seen_total[1h])
```

#### 10.7. Critérios de referência

| Métrica | Referência documentada |
|---|---:|
| RTT entre membros | Inferior a 50 ms |
| P99 de fsync | Inferior a 10 ms |
| Mudanças de líder | Investigar recorrências inesperadas |
| Membros disponíveis | 3 no ambiente saudável |

A latência observada entre os peers do etcd inclui aspectos da replicação e não deve ser confundida diretamente com o tempo de resposta de um ping.

#### 10.8. Por que registrar essas métricas agora?

Considere a evolução futura:

```mermaid
flowchart LR

    A[OCP recém-instalado]

    B[OpenShift Virtualization]

    C[Primeiras VMs]

    D[HyperShift e MCE]

    E[Múltiplos Hosted Clusters]

    A --> B --> C --> D --> E
```

Ao registrar o comportamento inicial, poderemos comparar:

- Latência da API.
- Latência de disco.
- Utilização dos recursos.
- Tempo de resposta do etcd.
- Mudanças na estabilidade dos componentes.

Isso facilitará a identificação de degradações relacionadas ao crescimento da plataforma.

---

### 11. Etapa 8 — Validar os requisitos físicos de CPU

Agora entraremos nos requisitos específicos do OpenShift Virtualization 4.22.

Essa é uma das diferenças mais importantes em relação à administração de um OpenShift utilizado exclusivamente para containers.

#### 11.1. Requisitos oficiais

A documentação do OpenShift Virtualization 4.22 estabelece os seguintes requisitos de CPU:

| Requisito | Descrição |
|---|---|
| Compatibilidade com RHEL | CPU suportada pelo RHEL 9 |
| Arquitetura Intel/AMD | AMD64 ou Intel 64 bits com os requisitos de arquitetura aplicáveis |
| Intel | Intel VT-x habilitado |
| AMD | AMD-V habilitado |
| Proteção de execução | Flag NX habilitada |
| Compatibilidade entre servidores | Avaliar recursos de CPU para Live Migration |

A documentação também contempla arquiteturas IBM Z e ARM64, com seus respectivos mecanismos de virtualização.

Nosso laboratório continuará utilizando servidores x86_64.

#### 11.2. Como funciona a relação entre KVM e OpenShift Virtualization?

A arquitetura que estudaremos na Fase 3 utilizará os recursos de virtualização disponibilizados pelo hardware e pelo sistema operacional dos workers.

```mermaid
flowchart TB

    subgraph WORKER["Worker físico do Management Cluster"]

        VM[Máquina virtual]

        QEMU[QEMU]

        KVM[KVM]

        LINUX[Kernel do RHCOS]

        CPU[CPU física com extensões de virtualização]

        VM --> QEMU
        QEMU --> KVM
        KVM --> LINUX
        LINUX --> CPU
    end
```

A presença de um worker operacional no OpenShift não comprova que seus recursos de virtualização estejam habilitados.

Um servidor pode executar containers normalmente e ainda apresentar uma configuração inadequada para execução das máquinas virtuais.

#### 11.3. Consultar o inventário de CPU pelo BareMetalHost

```bash
oc get bmh worker-0 \
  -n openshift-machine-api \
  -o json | jq '.status.hardware.cpu'
```

Exemplo ilustrativo:

```json
{
  "arch": "x86_64",
  "model": "Intel Xeon",
  "count": 64,
  "flags": [
    "vmx",
    "nx"
  ]
}
```

O campo `status.hardware.cpu.flags` pode disponibilizar as extensões identificadas durante a inspeção.

#### 11.4. Consultar todos os servidores

```bash
oc get bmh \
  -n openshift-machine-api \
  -o json | jq -r '
    .items[]
    | [
        .metadata.name,
        (.status.hardware.cpu.arch // "N/D"),
        (.status.hardware.cpu.model // "N/D"),
        (.status.hardware.cpu.count // 0),
        (
          (.status.hardware.cpu.flags // [])
          | map(select(. == "vmx" or . == "svm" or . == "nx"))
          | join(",")
        )
      ]
    | @tsv
  '
```

Resultado ilustrativo:

```text
worker-0   x86_64   Intel Xeon   64   vmx,nx
worker-1   x86_64   Intel Xeon   64   vmx,nx
worker-2   x86_64   Intel Xeon   64   vmx,nx
worker-3   x86_64   Intel Xeon   64   vmx,nx
worker-4   x86_64   Intel Xeon   64   vmx,nx
worker-5   x86_64   Intel Xeon   64   vmx,nx
```

| Flag | Interpretação para o laboratório x86 |
|---|---|
| `vmx` | Extensão de virtualização Intel |
| `svm` | Extensão de virtualização AMD |
| `nx` | No Execute |

Essa consulta constitui uma triagem do inventário.

A ausência de uma flag no recurso `BareMetalHost` pode decorrer também de informações de inspeção incompletas. O resultado deve ser confirmado no sistema operacional e no firmware do equipamento.

#### 11.5. Validação complementar no sistema operacional

Quando autorizado no ambiente, acesse o servidor físico:

```bash
ssh core@192.168.10.31
```

Como consultas complementares de diagnóstico Linux:

```bash
lscpu
```

```bash
grep -Ewo 'vmx|svm|nx' /proc/cpuinfo | sort -u
```

```bash
ls -l /dev/kvm
```

Resultados ilustrativos esperados em um equipamento Intel preparado:

```text
nx
vmx
```

A existência do dispositivo `/dev/kvm` é uma evidência adicional sobre a disponibilidade local da infraestrutura KVM.

Essas consultas são exemplos de inspeção operacional dos requisitos de CPU documentados. Não foi recuperado um procedimento oficial único do OpenShift Virtualization 4.22 que utilize esses três comandos como teste integral de pré-instalação.

A homologação definitiva deverá incluir a execução de uma VM após a instalação do Operator.

---

### 12. Etapa 9 — Validar compatibilidade de CPU entre workers

Esse assunto merece atenção especial para quem vem do VMware.

No vSphere, você possivelmente já utilizou mecanismos de compatibilidade de CPU para permitir movimentações de VMs entre hosts de gerações diferentes.

No OpenShift Virtualization, também precisamos planejar a compatibilidade dos processadores disponibilizados às máquinas virtuais.

#### 12.1. Ambiente homogêneo

```mermaid
flowchart TB

    VM[Máquina virtual]

    W0[worker-0<br/>CPU geração A]
    W1[worker-1<br/>CPU geração A]
    W2[worker-2<br/>CPU geração A]

    VM --> W0
    VM --> W1
    VM --> W2
```

Quando os servidores possuem modelos e capacidades equivalentes, o planejamento de compatibilidade tende a ser mais simples.

#### 12.2. Ambiente heterogêneo

```mermaid
flowchart TB

    VM[VM utilizando recursos da geração B]

    W0[worker-0<br/>CPU geração A]
    W1[worker-1<br/>CPU geração B]
    W2[worker-2<br/>CPU geração B]

    VM -. Compatibilidade a verificar .-> W0
    VM --> W1
    VM --> W2
```

A Red Hat alerta que workers com CPUs diferentes podem apresentar falhas de Live Migration devido às diferentes capacidades disponíveis.

A documentação orienta considerar a capacidade adequada dos processadores e regras de afinidade dos nodes.

#### 12.3. Inventário recomendado

| Worker | Fabricante | Modelo | Geração | Virtualização | NX |
|---|---|---|---|---|---|
| worker-0 | Intel | Modelo A | Geração X | Sim | Sim |
| worker-1 | Intel | Modelo A | Geração X | Sim | Sim |
| worker-2 | Intel | Modelo A | Geração X | Sim | Sim |
| worker-3 | Intel | Modelo A | Geração X | Sim | Sim |
| worker-4 | Intel | Modelo A | Geração X | Sim | Sim |
| worker-5 | Intel | Modelo A | Geração X | Sim | Sim |

#### 12.4. Impacto na expansão futura

Imagine que o ambiente receba três novos servidores dois anos depois.

Mesmo que todos utilizem arquitetura x86_64, será necessário verificar quais recursos de CPU poderão ser utilizados pelas VMs que precisam migrar entre os diferentes grupos.

A configuração de modelos de CPU das VMs e suas implicações práticas serão aprofundadas na Fase 3.

---

### 13. Etapa 10 — Validar o overhead do OpenShift Virtualization

Esse é um dos assuntos mais importantes da preparação de capacidade.

O OpenShift Virtualization adicionará componentes e processos ao Management Cluster. As máquinas virtuais também possuem custos adicionais em relação aos recursos configurados para o sistema operacional convidado.

A documentação do OpenShift Virtualization 4.22 fornece estimativas baseadas na metodologia de testes da Red Hat.

Esses valores podem variar conforme o ambiente.

#### 13.1. Overhead de memória da plataforma

| Componente | Estimativa documentada |
|---|---:|
| Por infra node | Aproximadamente 150 MiB |
| Por worker node | Aproximadamente 360 MiB |
| Recursos adicionais do ambiente | 2.179 MiB distribuídos entre infra nodes |

Considerando nosso ambiente com três infra nodes e seis workers de virtualização:

**Infra nodes**

\[
3 \times 150 = 450\ MiB
\]

**Workers**

\[
6 \times 360 = 2160\ MiB
\]

**Componentes adicionais**

\[
2179\ MiB
\]

**Total estimado**

\[
450 + 2160 + 2179 = 4789\ MiB
\]

\[
4789 / 1024 \approx 4,68\ GiB
\]

Essa é uma estimativa adicional da camada de virtualização, considerando a divisão de funções do nosso exemplo.

Ela não inclui toda a memória do OpenShift, dos Hosted Control Planes ou das VMs.

#### 13.2. Overhead de CPU da plataforma

A documentação apresenta:

| Componente | Estimativa |
|---|---:|
| Infraestrutura | 4 cores adicionais distribuídos pelos nodes de infraestrutura |
| Cada worker que executa VMs | 2 cores adicionais |
| VMs | Dependente da configuração e do workload |

Para seis workers:

\[
6 \times 2 = 12\ cores
\]

Somando a infraestrutura:

\[
12 + 4 = 16\ cores
\]

No modelo de referência, devemos considerar aproximadamente 16 cores adicionais para os componentes de gerenciamento da virtualização, além da demanda das VMs e da plataforma existente.

> **Atenção:** essa é uma estimativa de planejamento de utilização. Ela não significa que o Operator reservará automaticamente exatamente 16 cores por meio de uma configuração única.

#### 13.3. Overhead de armazenamento

A documentação apresenta uma estimativa agregada de aproximadamente:

```text
10 GiB por node do cluster
```

Para 12 servidores:

\[
12 \times 10 = 120\ GiB
\]

Esse valor representa uma estimativa de impacto adicional em disco relacionado à instalação.

Ele não corresponde ao armazenamento necessário para os discos virtuais das VMs.

---

### 14. Estimando o overhead de memória de cada máquina virtual

A memória configurada para uma VM representa apenas uma parte do consumo da infraestrutura necessária para executá-la.

A documentação do OpenShift Virtualization 4.22 apresenta a seguinte estimativa:

\[
Overhead \approx
0,002 \times MemóriaSolicitada
+ 218\ MiB
+ 8\ MiB \times vCPUs
+ 16\ MiB \times DispositivosGráficos
+ Adicionais
\]

Utilize a memória solicitada em MiB para manter a consistência do cálculo.

#### 14.1. Composição do overhead

| Componente | Estimativa |
|---|---:|
| Parcela proporcional à memória | 0,2% |
| Processos do `virt-launcher` | 218 MiB |
| Por vCPU | 8 MiB |
| Por dispositivo gráfico | 16 MiB |
| Por dispositivo SR-IOV ou GPU | 1 GiB adicional |
| SEV habilitado | 256 MiB adicionais |
| TPM habilitado | 53 MiB adicionais |

#### 14.2. Exemplo de worker virtual de um Hosted Cluster

Considere uma VM com:

| Recurso | Configuração |
|---|---:|
| vCPU | 8 |
| Memória | 32 GiB |
| Dispositivos gráficos | 1 |
| GPU | Nenhuma |
| SR-IOV | Nenhum |
| TPM | Desabilitado |

Convertendo a memória:

\[
32 \times 1024 = 32768\ MiB
\]

Aplicando a fórmula:

\[
0,002 \times 32768 + 218 + (8 \times 8) + 16
\]

\[
65,536 + 218 + 64 + 16 = 363,536\ MiB
\]

O overhead estimado será aproximadamente:

```text
364 MiB por VM
```

Memória total estimada:

```text
Memória da VM:      32 GiB
Overhead:            0,355 GiB
Total estimado:     32,355 GiB
```

#### 14.3. Exemplo com múltiplos Hosted Clusters

Considere dez Hosted Clusters com três workers virtuais cada.

```text
10 Hosted Clusters × 3 workers = 30 VMs
```

Cada VM possui:

```text
8 vCPUs
32 GiB de memória
```

| Recurso | Total estimado |
|---|---:|
| VMs | 30 |
| vCPUs configuradas | 240 |
| Memória configurada | 960 GiB |
| Overhead de memória das VMs | 10,65 GiB |
| Memória total estimada das VMs | 970,65 GiB |

Somando a estimativa anterior de overhead da plataforma:

\[
970,65 + 4,68 = 975,33\ GiB
\]

Ainda precisamos acrescentar:

- Consumo do OpenShift.
- Monitoramento.
- Logging.
- Storage, caso seja executado localmente.
- HyperShift.
- MCE.
- Hosted Control Planes.
- Reservas operacionais.
- Margem para manutenção.

A quantidade de vCPUs configuradas também não deve ser interpretada automaticamente como consumo equivalente de cores físicos. A documentação diferencia VMs com CPU dedicada, que possuem impacto de alocação de 1:1, dos demais modelos de utilização.

---

### 15. Etapa 11 — Validar a capacidade alocável dos workers

Para dimensionar corretamente o ambiente, precisamos conhecer a capacidade que o Kubernetes disponibiliza para os workloads.

#### 15.1. Consultar capacidade física e alocável

```bash
oc get nodes \
  -o custom-columns='NODE:.metadata.name,CPU:.status.capacity.cpu,CPU_ALLOC:.status.allocatable.cpu,MEMORY:.status.capacity.memory,MEMORY_ALLOC:.status.allocatable.memory'
```

Exemplo conceitual:

```text
NODE       CPU   CPU_ALLOC   MEMORY       MEMORY_ALLOC
worker-0   64    62000m      536870912Ki  510000000Ki
worker-1   64    62000m      536870912Ki  510000000Ki
worker-2   64    62000m      536870912Ki  510000000Ki
```

#### 15.2. Diferença entre os campos

| Campo | Significado |
|---|---|
| `capacity` | Capacidade identificada no node |
| `allocatable` | Recursos disponibilizados para agendamento |
| Requests existentes | Recursos já solicitados pelos workloads |
| Utilização efetiva | Recursos consumidos no momento da medição |

Para visualizar os recursos solicitados em um servidor:

```bash
oc describe node worker-0
```

Observe a seção:

```text
Allocated resources:
```

Exemplo ilustrativo:

```text
Resource   Requests        Limits
cpu        8200m           12000m
memory     32768Mi         65536Mi
```

#### 15.3. Consultar utilização atual

```bash
oc adm top nodes
```

Se as métricas estiverem disponíveis:

```text
NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
worker-0   4200m        6%     32000Mi         6%
worker-1   3900m        6%     30000Mi         5%
worker-2   4500m        7%     35000Mi         7%
```

Uma utilização atual reduzida não significa necessariamente que toda a capacidade restante está disponível para novas VMs.

O planejamento precisa considerar as solicitações de recursos, os limites de agendamento e a margem operacional.

---

### 16. Etapa 12 — Validar capacidade para Live Migration e manutenção

A documentação do OpenShift Virtualization 4.22 estabelece requisitos específicos para Live Migration.

Entre eles:

- Armazenamento compartilhado com acesso `ReadWriteMany`.
- Memória suficiente.
- Largura de banda suficiente.
- Compatibilidade de CPU entre origem e destino.
- Capacidade para absorver as VMs evacuadas durante operações de drain.

#### 16.1. Fórmula de reserva para Live Migration

A documentação apresenta uma estimativa de memória adicional necessária:

\[
Reserva \approx
NodesEmDrainSimultâneo
\times
MaiorTotalDeRequestsDeMemóriaDeVMsPorNode
\]

#### 16.2. Exemplo de capacidade necessária

Considere seis workers.

| Worker | Requests de memória das VMs |
|---|---:|
| worker-0 | 280 GiB |
| worker-1 | 310 GiB |
| worker-2 | 290 GiB |
| worker-3 | 320 GiB |
| worker-4 | 260 GiB |
| worker-5 | 300 GiB |

Maior valor:

```text
320 GiB
```

Para manutenção simultânea de um servidor:

\[
1 \times 320 = 320\ GiB
\]

Para manutenção simultânea de dois servidores:

\[
2 \times 320 = 640\ GiB
\]

Essa reserva precisa existir na capacidade efetivamente utilizável pelos destinos elegíveis.

#### 16.3. Visualização do processo

```mermaid
flowchart TB

    subgraph SOURCE["worker-3 — Manutenção"]

        VM1[VM A<br/>64 GiB]
        VM2[VM B<br/>128 GiB]
        VM3[VM C<br/>128 GiB]

    end

    subgraph TARGETS["Destinos elegíveis"]

        W0[worker-0]
        W1[worker-1]
        W2[worker-2]
        W4[worker-4]
        W5[worker-5]

    end

    VM1 --> W0
    VM2 --> W1
    VM3 --> W4
```

Mesmo que o cluster possua 320 GiB livres no total, uma VM com 128 GiB precisa encontrar um destino individual que consiga acomodá-la e atender às demais restrições.

#### 16.4. Migrações simultâneas

A documentação informa que o número padrão de migrações que podem ocorrer em paralelo no cluster é cinco.

Esse valor corresponde ao paralelismo das operações de migração. Ele não representa a quantidade de nodes que podem ser colocados em manutenção simultaneamente com segurança.

#### 16.5. Recomendação para nosso ambiente

Inicialmente, adotaremos como estratégia operacional:

- Manutenção de um worker físico por vez.
- Verificação prévia da capacidade dos destinos.
- Validação das restrições de CPU.
- Verificação da disponibilidade de armazenamento.
- Acompanhamento das migrações.
- Confirmação da estabilização antes da próxima manutenção.

Essa é uma proposta conservadora para a fase inicial de homologação do nosso ambiente.

---

### 17. Etapa 13 — Validar a infraestrutura de armazenamento

O armazenamento será uma das principais dependências do OpenShift Virtualization.

No VMware, estamos habituados a associar máquinas virtuais a datastores.

No OpenShift Virtualization, precisaremos avaliar as características das StorageClasses, dos provisionadores e dos volumes persistentes.

#### 17.1. Comparação conceitual com VMware

| VMware vSphere | OpenShift Virtualization |
|---|---|
| Datastore | Infraestrutura de armazenamento disponibilizada pelo provisionador |
| Storage Policy | Características associadas à StorageClass e à solução de storage |
| Disco virtual | Volume utilizado pela VM |
| VMDK | Representação de disco no ambiente VMware |
| Provisionamento de disco | PVC e mecanismos de importação ou criação de dados |
| Snapshot de storage | Recursos CSI e VolumeSnapshot, quando suportados |
| Compartilhamento entre hosts | Acessibilidade do volume aos nodes elegíveis |

A correspondência é conceitual. A arquitetura interna desses mecanismos será aprofundada na Fase 3.

#### 17.2. Requisitos oficiais

A documentação do OpenShift Virtualization 4.22 estabelece que:

- O armazenamento deve ser suportado pelo OpenShift Container Platform.
- É necessário configurar uma StorageClass padrão do OpenShift ou uma StorageClass padrão de virtualização.
- A StorageClass padrão de virtualização possui precedência para criação de discos de VMs.
- Se o provisionador suportar snapshots, uma `VolumeSnapshotClass` deve ser associada à StorageClass padrão.
- O fluxo documentado de Live Migration requer armazenamento compartilhado `ReadWriteMany`.

#### 17.3. Consultar as StorageClasses existentes

```bash
oc get storageclass
```

Exemplo ilustrativo:

```text
NAME                    PROVISIONER          RECLAIMPOLICY   VOLUMEBINDINGMODE
storage-standard        <CSI-DRIVER>         Delete          Immediate
storage-virtualization  <CSI-DRIVER>         Delete          WaitForFirstConsumer
```

Os nomes e valores dependem da solução implantada.

#### 17.4. Consultar as propriedades de cada classe

```bash
oc get storageclass storage-virtualization \
  -o yaml
```

Avalie:

- `provisioner`.
- `parameters`.
- `reclaimPolicy`.
- `volumeBindingMode`.
- `allowVolumeExpansion`.
- Annotations de classe padrão.

A existência de uma StorageClass não comprova que o backend suporta todos os modos de acesso ou recursos necessários à virtualização.

---

### 18. StorageClass padrão e virt-default StorageClass

O OpenShift Virtualization permite utilizar uma classe padrão específica para workloads de virtualização.

Essa configuração é especialmente interessante quando o Management Cluster possui diferentes categorias de armazenamento.

#### 18.1. Exemplo arquitetural

```mermaid
flowchart TB

    subgraph OCP["Management Cluster"]

        APP[Aplicações tradicionais]

        VM[Máquinas virtuais]

        DEFAULT[StorageClass padrão do cluster]

        VDEFAULT[StorageClass padrão de virtualização]

        APP --> DEFAULT

        VM --> VDEFAULT

    end

    DEFAULT --> S1[Storage de uso geral]

    VDEFAULT --> S2[Storage destinado às VMs]
```

#### 18.2. Annotation da classe padrão do OpenShift

```yaml
storageclass.kubernetes.io/is-default-class: "true"
```

#### 18.3. Annotation da classe padrão de virtualização

```yaml
storageclass.kubevirt.io/is-default-virt-class: "true"
```

Quando as duas configurações existem, a classe padrão de virtualização possui precedência para os discos das VMs que utilizam a seleção padrão.

#### 18.4. Identificar a StorageClass padrão do cluster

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

#### 18.5. Identificar a StorageClass padrão de virtualização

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

#### 18.6. Exemplo de configuração futura

Após definir e validar a classe destinada à virtualização, a configuração correspondente poderá ser realizada por meio da annotation.

```bash
oc patch storageclass storage-virtualization \
  --type=merge \
  -p '{
    "metadata": {
      "annotations": {
        "storageclass.kubevirt.io/is-default-virt-class": "true"
      }
    }
  }'
```

Esse comando modifica o comportamento de seleção de armazenamento. Ele é apresentado como exemplo de configuração para a futura implantação.

Antes de executá-lo, confirme a compatibilidade do provisionador e a existência de outras classes marcadas como padrão de virtualização.

A documentação recomenda manter apenas uma classe padrão por finalidade.

#### 18.7. Impacto nas Boot Sources

A documentação informa que as Boot Sources utilizam a StorageClass padrão.

Alterações nessa configuração podem provocar atualizações das fontes de inicialização existentes.

Quando não existe uma classe padrão aplicável, novos DataVolumes relacionados às Boot Sources podem permanecer aguardando o início da importação.

Por esse motivo, o planejamento da StorageClass deve ocorrer antes da utilização efetiva da plataforma de virtualização.

---

### 19. Validando o suporte a snapshots

Quando o provisionador oferece suporte a snapshots, precisamos confirmar a existência da configuração correspondente.

#### 19.1. Consultar as classes de snapshot

```bash
oc get volumesnapshotclass
```

Exemplo:

```text
NAME                     DRIVER          DELETIONPOLICY
virtualization-snapshot  <CSI-DRIVER>    Delete
```

#### 19.2. Comparar os drivers

```bash
oc get storageclass \
  -o custom-columns='NAME:.metadata.name,DRIVER:.provisioner'
```

```bash
oc get volumesnapshotclass \
  -o custom-columns='NAME:.metadata.name,DRIVER:.driver'
```

Verifique se existe uma classe de snapshot correspondente ao provisionador utilizado pela StorageClass planejada.

#### 19.3. Fluxo conceitual

```mermaid
flowchart LR

    VM[Máquina virtual]

    PVC[PVC do disco]

    SC[StorageClass]

    CSI[CSI Driver]

    VSC[VolumeSnapshotClass]

    SNAP[VolumeSnapshot]

    VM --> PVC
    PVC --> SC
    SC --> CSI

    VSC --> CSI
    PVC --> SNAP
    SNAP --> VSC
```

Essa validação inicial confirma a existência dos recursos de configuração.

A criação, consistência e recuperação dos snapshots de uma VM precisarão ser testadas posteriormente.

> **Importante:** a existência de snapshots não substitui uma estratégia de backup e disaster recovery.

---

### 20. Planejamento de armazenamento para Live Migration

A documentação do OpenShift Virtualization 4.22 apresenta como requisito de Live Migration o armazenamento compartilhado com modo de acesso `ReadWriteMany`, ou RWX.

#### 20.1. Arquitetura com armazenamento compartilhado

```mermaid
flowchart TB

    subgraph WORKER1["Worker físico 1"]

        VM1[VM em execução]

    end

    subgraph WORKER2["Worker físico 2"]

        VM2[Destino da migração]

    end

    STORAGE[Volume compartilhado RWX]

    VM1 --> STORAGE
    VM2 --> STORAGE

    VM1 -. Transferência do estado da VM .-> VM2
```

A escolha da solução de storage influenciará diretamente os procedimentos de manutenção dos servidores físicos.

#### 20.2. Perguntas para a equipe de armazenamento

Antes da implantação, precisamos responder:

- O provisionador CSI é suportado pelo OpenShift 4.22?
- A solução oferece acesso compartilhado RWX?
- Quais modos de volume são suportados?
- Existe suporte a snapshots?
- Existe uma `VolumeSnapshotClass` apropriada?
- O armazenamento permanecerá acessível após a perda de um rack?
- Existe capacidade para expansão dos discos?
- Qual é o comportamento durante falhas de caminho?
- Qual é a latência sob carga?
- Como ocorre a recuperação de volumes?

A adequação de uma StorageClass às VMs deve ser confirmada com testes funcionais e documentação específica da solução selecionada.

#### 20.3. Latência de armazenamento

A documentação de armazenamento do OpenShift Virtualization 4.22 apresenta uma preocupação específica com a estabilidade de máquinas virtuais Windows.

Para esses sistemas convidados, latências de I/O inferiores a 15 ms são apresentadas como uma faixa saudável de operação.

Esse valor não deve ser generalizado como requisito universal de todas as VMs ou utilizado como substituto dos requisitos específicos do etcd.

---

### 21. Etapa 14 — Validar a infraestrutura de rede

Nossa futura arquitetura de virtualização utilizará diferentes tipos de comunicação.

#### 21.1. Redes planejadas

| Rede | Finalidade |
|---|---|
| Baremetal Network | Comunicação principal dos servidores |
| Out-of-Band | Administração dos BMCs |
| Pod Network | Comunicação dos Pods |
| Service Network | Endereçamento dos Services |
| Rede de storage | Comunicação com armazenamento, quando aplicável |
| Rede das VMs | Comunicação das interfaces das máquinas virtuais |
| Rede de Live Migration | Transferência do estado das VMs |
| Redes dos Hosted Clusters | Comunicação dos workers e seus serviços |

Essas funções não exigem necessariamente uma interface física individual para cada rede. O projeto dependerá da infraestrutura disponível e dos requisitos de isolamento e desempenho.

#### 21.2. Consultar o Network Operator

```bash
oc get clusteroperator network
```

```bash
oc describe clusteroperator network
```

#### 21.3. Consultar a configuração de rede do cluster

```bash
oc get network.config.openshift.io cluster -o yaml
```

Verifique os valores correspondentes ao planejamento:

```yaml
spec:
  networkType: OVNKubernetes

  clusterNetwork:
    - cidr: 10.128.0.0/14
      hostPrefix: 23

  serviceNetwork:
    - 172.30.0.0/16
```

#### 21.4. Verificar os componentes OVN-Kubernetes

```bash
oc get pods \
  -n openshift-ovn-kubernetes \
  -o wide
```

#### 21.5. Verificar os componentes Multus

```bash
oc get pods \
  -n openshift-multus \
  -o wide
```

#### 21.6. Consultar as NetworkAttachmentDefinitions existentes

```bash
oc get network-attachment-definitions -A
```

É possível que o ambiente ainda não possua redes secundárias personalizadas.

Isso não representa, por si só, um problema de pré-instalação.

Na Fase 3, estudaremos como utilizar esses recursos para fornecer conectividade adicional às máquinas virtuais.

---

### 22. Preparando uma rede dedicada para Live Migration

A Red Hat recomenda fortemente uma rede Multus dedicada para Live Migration.

A finalidade é reduzir o impacto da transferência do estado das VMs sobre os workloads dos usuários.

#### 22.1. Cenário com rede compartilhada

```mermaid
flowchart LR

    W0[worker-0]
    W1[worker-1]

    NET[Rede compartilhada]

    W0 -->|Comunicação do cluster| NET

    W0 -->|Tráfego das VMs| NET

    W0 -->|Live Migration| NET

    NET --> W1
```

Uma migração que movimenta grandes volumes de memória poderá competir pelos recursos de rede também utilizados pelas aplicações.

#### 22.2. Cenário com rede de migração dedicada

```mermaid
flowchart TB

    subgraph W0["worker-0"]
        M0[Rede principal]
        L0[Rede de migração]
    end

    subgraph W1["worker-1"]
        M1[Rede principal]
        L1[Rede de migração]
    end

    MAIN[Rede principal do cluster]

    MIG[Rede dedicada de Live Migration]

    M0 --> MAIN
    M1 --> MAIN

    L0 --> MIG
    L1 --> MIG
```

#### 22.3. Proposta de planejamento de VLANs

Como evolução do laboratório, podemos considerar a seguinte divisão:

| VLAN | Rede | Finalidade |
|---:|---|---|
| 10 | 192.168.10.0/24 | Baremetal Network |
| 20 | 192.168.20.0/24 | Redes externas das VMs |
| 30 | 192.168.30.0/24 | Live Migration |
| 40 | 192.168.40.0/24 | Storage, quando aplicável |
| 100 | 192.168.100.0/24 | Out-of-Band |

Essa divisão é uma proposta de engenharia para estudo, não uma exigência de VLANs ou endereços da Red Hat.

#### 22.4. Estimativa teórica de transferência

Considere uma VM com 32 GiB de memória.

Em um cálculo simplificado, ignorando overheads, concorrência e páginas de memória alteradas durante a migração:

| Banda efetiva | Tempo teórico para transferir 32 GiB |
|---:|---:|
| 1 Gbit/s | Aproximadamente 275 segundos |
| 10 Gbit/s | Aproximadamente 27,5 segundos |
| 25 Gbit/s | Aproximadamente 11 segundos |
| 100 Gbit/s | Aproximadamente 2,75 segundos |

Esses tempos são cálculos aritméticos de transferência de dados.

Eles não representam uma previsão do tempo real de Live Migration. A operação depende também das características da VM, da atividade de memória e da infraestrutura de rede.

---

### 23. Etapa 15 — Validar bonds, VLANs e MTU

Na aula 3, planejamos bonds utilizando duas interfaces físicas.

A documentação do OpenShift 4.22 apresenta os seguintes modos suportados pelo OpenShift Virtualization:

| Modo | Nome |
|---|---|
| 1 | `active-backup` |
| 2 | `balance-xor` |
| 4 | `802.3ad` |

Nosso ambiente utiliza:

```yaml
link-aggregation:
  mode: active-backup
```

#### 23.1. Topologia esperada

```mermaid
flowchart TB

    subgraph HOST["Worker físico"]

        BOND[bond0]

        N1[eno1]
        N2[eno2]

        BOND --> N1
        BOND --> N2

    end

    N1 --> S1[Switch A]
    N2 --> S2[Switch B]
```

#### 23.2. Consultas complementares no servidor

Quando houver acesso administrativo ao RHCOS, inspecione o estado das interfaces.

```bash
ip -br address
```

```bash
ip link show
```

```bash
ip route
```

Para consultar as informações do bond existente:

```bash
cat /proc/net/bonding/bond0
```

Procure identificar:

- Modo de bonding.
- Interface ativa.
- Interfaces participantes.
- Estado dos links.
- Endereço IP esperado.
- MTU.
- Rota padrão.

Essas consultas complementam a verificação da configuração NMState utilizada durante o provisionamento.

#### 23.3. Checklist de rede física

- [ ] Interfaces físicas identificadas corretamente.
- [ ] Ambas as portas apresentam conectividade esperada.
- [ ] Bond configurado no modo planejado.
- [ ] MTU compatível com a infraestrutura.
- [ ] Gateway funcional.
- [ ] DNS funcional.
- [ ] VLANs previstas disponíveis nos switches.
- [ ] Caminhos redundantes validados.
- [ ] Redes futuras de virtualização planejadas.
- [ ] Banda suficiente para manutenção e migração.

#### 23.4. Alterações posteriores à instalação

A documentação do OpenShift orienta utilizar o Kubernetes NMState Operator para alterações de interfaces após o deployment.

O `networkConfig` original do `install-config.yaml` não deve ser utilizado como mecanismo de administração contínua da rede dos servidores já instalados.

Na Fase 3, estudaremos o gerenciamento declarativo dessas interfaces.

---

### 24. Etapa 16 — Preparação para SR-IOV

O SR-IOV é uma tecnologia que poderá ser utilizada em determinados cenários de virtualização que demandem características específicas de acesso à rede.

A documentação de preparação de Bare Metal para OpenShift Virtualization estabelece que, quando existe intenção de utilizar SR-IOV, as interfaces físicas precisam ser suportadas pelo OpenShift Container Platform.

#### 24.1. Levantamento necessário

Antes de planejar essa funcionalidade, registre:

- Fabricante das NICs.
- Modelo.
- Identificador PCI.
- Versão de firmware.
- Velocidade das interfaces.
- Quantidade de portas.
- Compatibilidade com o OpenShift.
- Finalidade de cada interface.

Parte dessas informações pode ser consultada pelo inventário do BareMetalHost.

```bash
oc get bmh worker-0 \
  -n openshift-machine-api \
  -o json | jq '.status.hardware.nics'
```

Exemplo ilustrativo:

```json
[
  {
    "name": "eno1",
    "mac": "00:11:22:33:44:31",
    "speedGbps": 25,
    "pciAddress": "0000:18:00.0"
  },
  {
    "name": "eno2",
    "mac": "00:11:22:33:44:32",
    "speedGbps": 25,
    "pciAddress": "0000:18:00.1"
  }
]
```

#### 24.2. Precisamos de SR-IOV para começar?

Não incluiremos SR-IOV como requisito básico do nosso laboratório de virtualização.

A necessidade dessa funcionalidade deverá ser determinada pelas características das aplicações e dos Hosted Clusters.

Quando for necessária, precisaremos realizar uma análise específica da compatibilidade do hardware e das consequências para mobilidade das VMs, incluindo as operações de migração.

---

### 25. Etapa 17 — Validar o Image Registry

Em instalações Bare Metal, o armazenamento do Registry merece uma validação específica.

A documentação orienta configurar armazenamento persistente para o Registry após a instalação nos cenários aplicáveis.

#### 25.1. Consultar o Operator

```bash
oc get clusteroperator image-registry
```

#### 25.2. Consultar a configuração

```bash
oc get configs.imageregistry.operator.openshift.io \
  cluster \
  -o yaml
```

Para visualizar os principais parâmetros:

```bash
oc get configs.imageregistry.operator.openshift.io \
  cluster \
  -o json | jq '{
    managementState: .spec.managementState,
    replicas: .spec.replicas,
    storage: .spec.storage,
    rolloutStrategy: .spec.rolloutStrategy
  }'
```

#### 25.3. Consultar os componentes

```bash
oc get pods \
  -n openshift-image-registry \
  -o wide
```

```bash
oc get pvc \
  -n openshift-image-registry
```

A ausência de PVC pode ser esperada quando o Registry utiliza um backend diferente de armazenamento, como armazenamento de objetos.

#### 25.4. Requisitos de disponibilidade

Para o cenário de configuração do Registry por PVC, a documentação apresenta:

| Configuração | Característica |
|---|---|
| RWO | Suportado com uma réplica e estratégia `Recreate` |
| RWX | Necessário para duas ou mais réplicas com alta disponibilidade |
| Capacidade | Pelo menos 100 GiB no procedimento documentado |

A documentação também informa que configurações de Registry sobre block storage com uma única réplica não fornecem alta disponibilidade.

#### 25.5. Relação com OpenShift Virtualization

É importante distinguir os diferentes consumidores de storage.

```mermaid
flowchart TB

    STORAGE[Infraestrutura de armazenamento]

    STORAGE --> REG[Image Registry]

    STORAGE --> MON[Monitoramento]

    STORAGE --> DISKS[Discos das VMs]

    STORAGE --> HCP[Volumes dos Hosted Control Planes]

    STORAGE --> APPS[Aplicações]
```

O Registry interno possui finalidade e requisitos próprios. Seu armazenamento não deve ser confundido com os volumes utilizados como discos das máquinas virtuais.

A validação do Registry integra o aceite operacional da plataforma. Sua configuração específica não deve ser tratada indiscriminadamente como pré-requisito universal de instalação do Operator de virtualização.

---

### 26. Etapa 18 — Validar monitoramento e alertas

Antes de introduzir novas cargas, precisamos garantir que a infraestrutura atual esteja observável.

#### 26.1. Consultar o Monitoring Operator

```bash
oc get clusteroperator monitoring
```

#### 26.2. Consultar os componentes

```bash
oc get pods \
  -n openshift-monitoring \
  -o wide
```

#### 26.3. Consultar alertas ativos

No console do OpenShift:

```text
Observe → Alerting → Alerts
```

Ou, utilizando PromQL:

```promql
ALERTS{alertstate="firing"}
```

Para visualizar alertas críticos:

```promql
ALERTS{
  alertstate="firing",
  severity="critical"
}
```

Avalie os alertas por contexto.

Uma condição permanente de monitoramento ou uma regra informativa pode possuir comportamento esperado. O aceite deve identificar os alertas acionáveis e explicar os demais.

#### 26.4. Métricas para estabelecer uma linha de base

| Métrica | Objetivo |
|---|---|
| Utilização de CPU por node | Identificar consumo inicial |
| Utilização de memória | Quantificar recursos ocupados |
| Requests de CPU | Identificar capacidade comprometida |
| Requests de memória | Planejar capacidade disponível |
| Etcd peer RTT | Avaliar replicação |
| Etcd WAL fsync | Avaliar persistência |
| Reinicialização de Pods | Identificar instabilidade |
| Saúde dos Operators | Avaliar a plataforma |
| Saúde do OVN | Avaliar a rede |
| Latência da API | Acompanhar impacto do crescimento |

#### 26.5. Quando registrar a linha de base?

Sugiro manter registros nos seguintes momentos:

| Marco | Ambiente |
|---|---|
| T0 | OpenShift recém-instalado e estabilizado |
| T1 | Storage e serviços de infraestrutura configurados |
| T2 | OpenShift Virtualization instalado |
| T3 | Primeiras máquinas virtuais executando |
| T4 | HyperShift e MCE instalados |
| T5 | Primeiro Hosted Cluster operacional |
| T6 | Múltiplos Hosted Clusters executando |

Essa organização permitirá avaliar o custo incremental de cada camada.

---

### 27. Etapa 19 — Validar os Failure Domains

Na aula anterior, planejamos a distribuição física dos servidores.

Agora precisamos confirmar se a implementação corresponde ao projeto.

#### 27.1. Consultar os labels de topologia

```bash
oc get nodes \
  -L topology.kubernetes.io/region \
  -L topology.kubernetes.io/zone
```

#### 27.2. Identificar equipamentos sem zona

```bash
oc get nodes -o json | jq -r '
  .items[]
  | select(
      .metadata.labels["topology.kubernetes.io/zone"] == null
    )
  | .metadata.name
'
```

#### 27.3. Consultar a quantidade de nodes por zona

```bash
oc get nodes -o json | jq '
  [
    .items[]
    | (.metadata.labels["topology.kubernetes.io/zone"]
      // "SEM-ZONA")
  ]
  | group_by(.)
  | map({
      zone: .[0],
      nodes: length
    })
'
```

Resultado esperado:

```json
[
  {
    "zone": "rack-a",
    "nodes": 4
  },
  {
    "zone": "rack-b",
    "nodes": 4
  },
  {
    "zone": "rack-c",
    "nodes": 4
  }
]
```

#### 27.4. Validar a correspondência física

| Rack | Masters | Infra | Virtualização |
|---|---:|---:|---:|
| rack-a | 1 | 1 | 2 |
| rack-b | 1 | 1 | 2 |
| rack-c | 1 | 1 | 2 |

Essa distribuição permitirá utilizar os labels de zona posteriormente no agendamento dos Hosted Control Planes.

A documentação específica do HyperShift orienta o uso de `topology.kubernetes.io/zone` para a distribuição de componentes de control planes altamente disponíveis.

---

### 28. Etapa 20 — Simular a capacidade após a perda de um rack

Vamos consolidar o dimensionamento físico e os requisitos de virtualização.

#### 28.1. Capacidade instalada

| Recurso | Por worker | Total |
|---|---:|---:|
| Workers | 1 | 6 |
| CPU física no exemplo | 64 | 384 |
| Memória | 512 GiB | 3.072 GiB |

#### 28.2. Capacidade após falhas

| Cenário | Workers | CPU bruta | Memória bruta |
|---|---:|---:|---:|
| Normal | 6 | 384 | 3.072 GiB |
| Perda de um worker | 5 | 320 | 2.560 GiB |
| Perda de um rack | 4 | 256 | 2.048 GiB |
| Perda de rack e manutenção adicional | 3 | 192 | 1.536 GiB |

#### 28.3. Considerando dez Hosted Clusters

Utilizaremos o exemplo anterior:

```text
10 Hosted Clusters
3 workers virtuais por cluster
8 vCPUs por worker virtual
32 GiB por worker virtual
```

Demanda estimada das VMs:

```text
30 VMs
240 vCPUs configuradas
970,65 GiB de memória incluindo overhead estimado
```

#### 28.4. Comparação de ocupação bruta de memória

| Cenário | Capacidade | Demanda das VMs | Ocupação |
|---|---:|---:|---:|
| Normal | 3.072 GiB | 970,65 GiB | 31,60% |
| Perda de um servidor | 2.560 GiB | 970,65 GiB | 37,92% |
| Perda de um rack | 2.048 GiB | 970,65 GiB | 47,40% |
| Perda de rack e outro worker | 1.536 GiB | 970,65 GiB | 63,19% |

```mermaid
xychart-beta
    title "Memória física e demanda estimada das VMs"
    x-axis ["Normal", "1 worker", "1 rack", "1 rack + 1 worker"]
    y-axis "Memória GiB" 0 --> 3200
    bar [3072, 2560, 2048, 1536]
    line [971, 971, 971, 971]
```

Esses cálculos indicam que existe margem bruta de memória no exemplo.

Entretanto, a análise de CPU apresenta uma situação diferente.

Se todas as VMs utilizassem CPU dedicada, as 240 vCPUs representariam uma demanda muito próxima dos 256 cores físicos restantes após a perda de um rack.

Ainda seria necessário considerar o consumo da plataforma, os recursos efetivamente alocáveis e a distribuição dos processos.

Isso demonstra por que o dimensionamento precisa avaliar várias dimensões simultaneamente.

#### 28.5. O que ainda falta validar?

- Recursos alocáveis reais.
- Requests dos componentes existentes.
- Overhead real das VMs.
- Demanda efetiva de CPU.
- Compatibilidade entre processadores.
- Restrições de agendamento.
- Capacidade de storage.
- Desempenho da rede.
- Consumo dos Hosted Control Planes.
- Distribuição dos workloads.

**A disponibilidade de memória isoladamente não permite aprovar o ambiente para produção.**

---

### 29. Etapa 21 — Definir a separação de funções dos servidores

A documentação de planejamento dos Hosted Control Planes e do OpenShift Virtualization permite que pensemos antecipadamente em quais servidores deverão hospedar cada tipo de carga.

Para nosso projeto, adotaremos inicialmente a seguinte estratégia.

| Grupo | Responsabilidade planejada |
|---|---|
| Masters | Control plane do Management Cluster |
| Infra nodes | Serviços de infraestrutura e futuros Hosted Control Planes |
| Workers | Execução das VMs dos Hosted Clusters |
| Storage nodes, se aplicável | Serviços da solução de armazenamento |

```mermaid
flowchart TB

    subgraph MGMT["Management Cluster"]

        subgraph MASTERS["Masters"]
            API[Kubernetes API]
            ETCD[Etcd]
            CTRL[Controllers]
        end

        subgraph INFRA["Infra nodes"]
            ROUTERS[Ingress]
            MON[Monitoramento]
            HCP[Hosted Control Planes]
        end

        subgraph WORKERS["Virtualization workers"]
            VM1[VM Hosted Cluster A]
            VM2[VM Hosted Cluster B]
            VM3[VM Hosted Cluster C]
        end

    end

    MASTERS --> INFRA
    MASTERS --> WORKERS
```

O diagrama representa uma proposta de distribuição futura.

A colocação efetiva dependerá da configuração dos respectivos Operators, requisitos de capacidade, labels, selectors, afinidades e tolerations.

Não aplicaremos taints de isolamento indiscriminadamente nesta fase. Primeiro precisamos compreender as regras de placement do OpenShift Virtualization e dos componentes do HyperShift.

---

### 30. O que pode ser validado antes e depois da instalação do OpenShift Virtualization?

Essa distinção evita que consideremos como homologadas funcionalidades que ainda não foram efetivamente testadas.

| Item | Antes da instalação | Após a instalação |
|---|---|---|
| Saúde do OpenShift | ✅ | ✅ |
| Saúde dos BareMetalHosts | ✅ | ✅ |
| Topologia HA | ✅ | ✅ |
| Compatibilidade de CPU | ✅ Inventário | ✅ Teste funcional |
| Extensões de virtualização | ✅ Inspeção | ✅ Execução de VM |
| Capacidade de memória | ✅ Estimativa | ✅ Medição real |
| StorageClass | ✅ Configuração | ✅ Uso por discos virtuais |
| Suporte RWX | ✅ Verificação do backend | ✅ Teste de migração |
| VolumeSnapshotClass | ✅ Existência | ✅ Snapshot e recuperação |
| Rede Multus | ✅ Infraestrutura | ✅ Conectividade das VMs |
| Bonds e VLANs | ✅ | ✅ |
| Live Migration | Planejamento | ✅ Teste real |
| Eviction de VMs | Planejamento | ✅ Teste real |
| Importação de imagens | Planejamento | ✅ Teste real |
| Boot Sources | Planejamento | ✅ Validação |
| Hosted Clusters | Planejamento | Fase 4 |

---

### 31. Cenários de reprovação do ambiente

Vamos analisar situações em que o OpenShift pode estar aparentemente saudável, mas ainda não estar pronto para o objetivo do projeto.

#### 31.1. Cenário 1 — CPU sem virtualização habilitada

```text
Cluster Operators: Healthy
Nodes: Ready
BareMetalHosts: OK
Extensões VT-x ou AMD-V: Desabilitadas
```

**Resultado do aceite:** reprovado para utilização daqueles servidores como hosts de virtualização.

Ação necessária:

- Verificar o suporte do processador.
- Verificar o firmware.
- Habilitar os recursos necessários conforme o hardware.
- Revalidar o servidor após a manutenção.

---

#### 31.2. Cenário 2 — StorageClass sem suporte a RWX

```text
OpenShift: Healthy
StorageClass: disponível
Provisionamento de PVC: funcional
RWX: indisponível
```

**Resultado do aceite:** pendência para a arquitetura de Live Migration planejada.

O armazenamento poderá atender a outros tipos de workloads, mas não satisfaz o requisito de storage compartilhado da Live Migration estudada nesta aula.

---

#### 31.3. Cenário 3 — MachineConfigPool degradado

```text
NAME     UPDATED   UPDATING   DEGRADED
worker   False     False      True
```

**Resultado do aceite:** reprovado segundo os critérios operacionais do projeto.

Precisamos corrigir a configuração dos servidores antes de introduzir componentes adicionais.

---

#### 31.4. Cenário 4 — Hardware heterogêneo

```text
worker-0: CPU geração A
worker-1: CPU geração A
worker-2: CPU geração B
worker-3: CPU geração B
```

**Resultado do aceite:** condicionado à estratégia de compatibilidade de CPU e aos testes de mobilidade.

A heterogeneidade não representa automaticamente uma proibição de instalação do OpenShift Virtualization.

Entretanto, pode reduzir o conjunto de destinos elegíveis para Live Migration.

---

#### 31.5. Cenário 5 — Cluster sem capacidade para manutenção

```text
Memória alocável:       2.800 GiB
Requests existentes:    2.650 GiB
Capacidade restante:      150 GiB
Maior worker a evacuar:   450 GiB
```

O ambiente não possui margem suficiente para absorver a demanda solicitada daquele servidor no cenário apresentado.

**Resultado do aceite:** reprovado para a estratégia de manutenção sem interrupção planejada.

Será necessário revisar a capacidade, distribuição ou demanda antes da homologação.

---

#### 31.6. Cenário 6 — BMC indisponível com Node operacional

```text
Node: Ready
Machine: Running
BareMetalHost: registration error
```

**Resultado do aceite:** pendência de gerenciamento físico.

O equipamento poderá continuar executando workloads, mas sua recuperação e manutenção remota estarão comprometidas.

Essa situação deverá ser resolvida antes de considerá-lo plenamente operacional para nosso projeto.

---

### 32. Checklist final de aceite do Management Cluster

Esta seção consolida os critérios que utilizaremos para encerrar a Fase 2.

Os itens combinam requisitos oficiais e critérios operacionais propostos para a arquitetura do laboratório.

#### 32.1. OpenShift Container Platform

- [ ] OpenShift Container Platform 4.22 instalado.
- [ ] Release e digest identificados.
- [ ] Instalação concluída.
- [ ] API acessível.
- [ ] Console web acessível.
- [ ] Autenticação funcional.
- [ ] ClusterVersion disponível.
- [ ] Cluster Operators estabilizados.
- [ ] Alertas críticos investigados.
- [ ] Monitoramento operacional.

#### 32.2. Control plane

- [ ] Três masters instalados.
- [ ] `controlPlaneTopology: HighlyAvailable`.
- [ ] Topologia de infraestrutura conferida.
- [ ] Masters em `Ready`.
- [ ] Etcd saudável.
- [ ] Membros distribuídos entre racks.
- [ ] Latência de replicação validada.
- [ ] P99 de fsync validado.
- [ ] Backup do etcd disponível.

#### 32.3. Machine API e Bare Metal

- [ ] Cluster Baremetal Operator disponível.
- [ ] Machine API operacional.
- [ ] Metal3 operacional.
- [ ] BareMetalHosts identificados.
- [ ] BMCs acessíveis.
- [ ] Credenciais válidas.
- [ ] Machines operacionais.
- [ ] Associações entre Machine e Node conferidas.
- [ ] MachineSets com quantidade esperada.
- [ ] Ausência de provisionamentos incompletos.
- [ ] Procedimento de expansão conhecido.
- [ ] Procedimento de substituição conhecido.

#### 32.4. Sistema operacional

- [ ] RHCOS operacional.
- [ ] MachineConfigPools atualizados.
- [ ] Nenhum pool degradado.
- [ ] Nenhum node com pressão de memória.
- [ ] Nenhum node com pressão de disco.
- [ ] Nenhum node com pressão de processos.
- [ ] Sincronização de horário disponível.
- [ ] Configurações de rede coerentes.

#### 32.5. Hardware de virtualização

- [ ] Processadores suportados pelo RHEL 9.
- [ ] Arquitetura compatível.
- [ ] Intel VT-x ou AMD-V habilitado.
- [ ] NX habilitado.
- [ ] Disponibilidade de KVM investigada.
- [ ] Modelos de CPU inventariados.
- [ ] Compatibilidade para Live Migration avaliada.
- [ ] Firmware dos servidores inventariado.
- [ ] Capacidade de CPU e memória dimensionada.
- [ ] Overhead de virtualização considerado.

#### 32.6. Armazenamento

- [ ] Solução de armazenamento suportada.
- [ ] Provisionamento persistente disponível.
- [ ] StorageClass padrão definida.
- [ ] Estratégia de `virt-default` planejada.
- [ ] RWX disponível para a arquitetura de migração.
- [ ] VolumeSnapshotClass verificada quando aplicável.
- [ ] Capacidade para discos das VMs dimensionada.
- [ ] Latência e desempenho avaliados.
- [ ] Disponibilidade durante falhas considerada.
- [ ] Storage do Image Registry planejado e configurado conforme utilização.

#### 32.7. Rede

- [ ] Network Operator saudável.
- [ ] OVN-Kubernetes operacional.
- [ ] Multus operacional.
- [ ] IPs estáticos conferidos.
- [ ] Bonds configurados.
- [ ] Redundância de interfaces validada.
- [ ] VLANs planejadas.
- [ ] MTU coerente.
- [ ] DNS direto e reverso funcional.
- [ ] API VIP operacional.
- [ ] Ingress VIP operacional.
- [ ] Rede de gerenciamento Out-of-Band operacional.
- [ ] Rede dedicada de Live Migration planejada.
- [ ] Interfaces adicionais inventariadas.
- [ ] Compatibilidade de SR-IOV verificada, se necessário.

#### 32.8. Alta disponibilidade e capacidade

- [ ] Failure Domains documentados.
- [ ] Labels de topologia conferidos.
- [ ] Correspondência entre topologia física e lógica.
- [ ] Capacidade após perda de um servidor calculada.
- [ ] Capacidade após perda de um rack calculada.
- [ ] Reserva para Live Migration dimensionada.
- [ ] Recursos alocáveis avaliados.
- [ ] Requests existentes registrados.
- [ ] Linha de base de desempenho documentada.
- [ ] Dependências compartilhadas identificadas.

---

### 33. Modelo de relatório de aceite

Ao finalizar a instalação de um Management Cluster em produção, sugiro registrar o resultado utilizando uma matriz semelhante à apresentada abaixo.

Os valores estão propositalmente pendentes, pois representam um modelo a ser preenchido após as verificações reais.

| Categoria | Critério | Resultado |
|---|---|---|
| OpenShift | Versão e instalação | ⬜ Pendente |
| Operators | Saúde e estabilidade | ⬜ Pendente |
| Control plane | Topologia HA | ⬜ Pendente |
| Etcd | Quórum e desempenho | ⬜ Pendente |
| Bare Metal | Gerenciamento físico | ⬜ Pendente |
| Machine API | Reconciliação das Machines | ⬜ Pendente |
| MCO | Configurações aplicadas | ⬜ Pendente |
| CPU | Virtualização e NX | ⬜ Pendente |
| Memória | Capacidade e reservas | ⬜ Pendente |
| Storage | Classes e disponibilidade | ⬜ Pendente |
| Snapshots | Compatibilidade CSI | ⬜ Pendente |
| Networking | Conectividade e redundância | ⬜ Pendente |
| Live Migration | Pré-requisitos | ⬜ Pendente |
| Failure Domains | Distribuição física | ⬜ Pendente |
| Monitoramento | Alertas e métricas | ⬜ Pendente |
| Recuperação | Backup e procedimentos | ⬜ Pendente |

#### 33.1. Classificação proposta

| Resultado | Significado |
|---|---|
| 🟢 Aprovado | Critério verificado e atendido |
| 🟡 Aprovado com ressalvas | Existe uma limitação conhecida e avaliada |
| 🔴 Reprovado | Existe um impedimento para o objetivo planejado |
| ⬜ Pendente | Validação ainda não executada |
| ⚪ Não aplicável | Funcionalidade fora do escopo atual |

O resultado geral deverá distinguir a autorização para instalar o OpenShift Virtualization da autorização para receber workloads de produção.

---

### 34. O que aprendemos durante a Fase 2?

Ao longo das onze aulas, construímos o conhecimento necessário para compreender a camada física e operacional do Management Cluster.

| Aula | Conhecimento desenvolvido |
|---|---|
| 01 | Requisitos físicos e dimensionamento |
| 02 | Arquitetura e funcionamento da instalação IPI Bare Metal |
| 03 | Provisioning Network, Baremetal Network, bonds, VLANs e MTU |
| 04 | DNS, DHCP, VIPs e Load Balancing |
| 05 | Construção do install-config.yaml |
| 06 | Preparação do provisioner e execução da instalação |
| 07 | BMO, Ironic, BareMetalHost e Machine API |
| 08 | Expansão, remoção e substituição de servidores |
| 09 | Failure Domains e alta disponibilidade |
| 10 | Troubleshooting da instalação e do provisionamento |
| 11 | Validação pós-instalação e preparação para virtualização |

A arquitetura física estudada pode ser resumida pelo seguinte diagrama.

```mermaid
flowchart TB

    subgraph PHYSICAL["Infraestrutura física"]

        POWER[Energia redundante]

        NETWORK[Redes e switches]

        STORAGE[Armazenamento]

        BMC[BMC e Redfish]

        SERVERS[Servidores Bare Metal]

        POWER --> SERVERS
        NETWORK --> SERVERS
        STORAGE --> SERVERS
        BMC --> SERVERS

    end

    subgraph OCP["Management Cluster — OpenShift 4.22"]

        RHCOS[RHCOS]

        CP[Control Plane e etcd]

        METAL[Metal3 e Machine API]

        COMPUTE[Workers físicos]

        INFRA[Infra nodes]

        RHCOS --> CP
        RHCOS --> COMPUTE
        RHCOS --> INFRA

        CP --> METAL

    end

    SERVERS --> RHCOS

    METAL --> BMC

    subgraph NEXT["Próximas fases"]

        VIRT[OpenShift Virtualization]

        HCP[Hosted Control Planes]

        VMS[Workers virtualizados]

        VIRT --> VMS

        HCP --> VMS

    end

    COMPUTE --> VIRT
    INFRA --> HCP

    style PHYSICAL fill:#eeeeee
    style OCP fill:#dbeafe
    style NEXT fill:#d8f3dc
```

---

### 35. Encerramento da Fase 2

Com esta aula, concluímos o conteúdo programático da **Fase 2 — Bare Metal e instalação do Management Cluster**.

Isso representa a conclusão do bloco de estudos teóricos e operacionais. A comprovação de autonomia prática dependerá da execução dos procedimentos e testes em um ambiente real ou de laboratório.

A partir deste ponto, podemos iniciar a **Fase 3 — OpenShift Virtualization**.

Nessa próxima fase, estudaremos como o Management Cluster utiliza os recursos físicos dos servidores para executar máquinas virtuais, incluindo a arquitetura do KubeVirt, o HyperConverged Operator, os componentes de execução, armazenamento, networking, scheduling e Live Migration.

O primeiro objetivo será compreender internamente a arquitetura da plataforma antes de instalar qualquer Operator.

[Próxima fase — OpenShift Virtualization](fase-03-openshift-virtualization.md)

[↑ Voltar ao índice da Fase 2](#indice)

---

### Referências oficiais consultadas

#### Red Hat OpenShift Container Platform 4.22 — Validação pós-instalação

- [Validate cluster health after installation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/validate-validate_cluster_health_after_installation_intro)
- [Check machine config pool status](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/discover-checking_mco_status)
- [Key performance metrics](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-observability_key_performance_metrics)

#### Red Hat OpenShift Container Platform 4.22 — Requisitos Bare Metal para virtualização

- [Bare-metal cluster installation requirements for OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_verify_bare_metal_ipi_prerequisites)
- [High availability requirements for OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_ha_prepare_to_install_on_bare_metal)
- [SR-IOV requirements for OpenShift Virtualization](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-virt_planning_bare_metal_cluster_for_ocp_virt_sr_iov_prepare_to_install_on_bare_metal)
- [Configuring host network interfaces for dual-port NIC](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-configuring_host_dual_network_interfaces_in_the_install_config_yaml_file_install_a_bare_metal_ipi_cluster)

#### Red Hat OpenShift Container Platform 4.22 — Gerenciamento de hardware

- [Cluster Baremetal Operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-cluster_bare_metal_operator_capability)
- [Bare Metal Operator architecture](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-bmo_bare_metal_operator_architecture_configure_bare_metal_post_installation)
- [The BareMetalHost status](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/install-the_baremetalhost_status)
- [Machine API overview](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-machine_api_overview)
- [Machine phases](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/administer-machine_about_phases)

#### Red Hat OpenShift Container Platform 4.22 — Etcd e disponibilidade

- [Validate the hardware for etcd](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-etcd_verify_hardware)
- [Cluster latency requirements for etcd](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/optimize-recommended_cluster_latency_etcd_2)
- [How etcd peer round-trip time affects performance](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/observe-etcd_peer_round_trip)
- [Label management cluster nodes — Hosted Control Planes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/deploy-hcp_labels_taints)

#### Red Hat OpenShift Container Platform 4.22 — Image Registry

- [Configure registry storage for bare metal and other manual installations](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/plan-registry_configuring_storage_baremetal_generic)
- [Configure block registry storage for bare metal](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/configure-installation_registry_storage_block_recreate_rollout_bare_metal_3)

#### Red Hat OpenShift Virtualization 4.22 — Hardware e dimensionamento

- [Cluster CPU requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cpu_requirements)
- [Physical resource overhead requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-virt_cluster_resource_requirements)

#### Red Hat OpenShift Virtualization 4.22 — Armazenamento e mobilidade

- [Storage requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_storage_requirements)
- [Configure the default and virt-default storage classes](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/configure-virt_configuring_default_and_virt_default_storage_class)
- [Live migration requirements](https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.22/plan-conditional_virt_live_migration_requirements)
