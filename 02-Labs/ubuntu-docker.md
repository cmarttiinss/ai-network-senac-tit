# 📋 Documentação Técnica - Servidor Ubuntu Server com Docker

**Servidor:** ctlinux01  
**Data da Documentação:** 01 de Junho de 2026  
**Ambiente:** GNU/Linux Ubuntu Server 24.04.4 LTS com Docker-CE

---

## 1️⃣ Informações Gerais do Servidor

| 🏷️ Categoria | 📝 Descrição | ⚙️ Configuração |
|-----------|-----------|--------------|
| **Distribuição** | Sistema Operacional | Ubuntu 24.04.4 LTS (Noble Numbat) |
| **Nome do Servidor** | Identificação Única | ctlinux01 |
| **Kernel** | Versão do Núcleo do Linux | 6.8.0-107-generic #107-Ubuntu |
| **Arquitetura** | Tipo de Processador | x86-64 (64 bits) |
| **Virtualização** | Tipo de Ambiente | Oracle VirtualBox |
| **ID da Máquina** | Identificador Único da Hardware | 05c2865e767d44c4870777b482ba0652 |
| **Tempo de Atividade** | Quanto tempo está ativo | 1 hora e 57 minutos |
| **Usuários Conectados** | Quantidade de Sessões Ativas | 10 usuários |

### 📌 Explicação para Público Não Técnico

Este servidor está rodando Ubuntu 24.04.4 LTS, uma versão estável de um sistema operacional gratuito e seguro. O servidor está funcionando perfeitamente há aproximadamente 2 horas desde o último reinício, com 10 usuários conectados simultaneamente. A arquitetura é de 64 bits, o que permite melhor desempenho e capacidade de processamento. O servidor está atualmente em ambiente virtualizado (VirtualBox), o que significa que não é um computador físico, mas sim uma máquina emulada em um computador hospedeiro.

---

## 2️⃣ Informações de Hardware do Servidor

| 🏷️ Categoria | 📝 Descrição | ⚙️ Configuração |
|-----------|-----------|--------------|
| **Memória RAM Total** | Memória Física Disponível | 3.915 MB (≈ 3,9 GB) |
| **Memória RAM Utilizada** | Memória em Uso Ativo | 590 MB |
| **Memória RAM Livre** | Memória Disponível para Uso | 2.930 MB (≈ 2,9 GB) |
| **Memória Cache/Buffer** | Memória Otimizada do Sistema | 615 MB |
| **Swap Total** | Memória de Extensão do Disco | 3.914 MB (≈ 3,9 GB) |
| **Swap em Uso** | Swap Utilizado Atualmente | 0 MB |
| **Disco Rígido Físico** | Capacidade Total do Disco | 50 GB |
| **Disco Sistema Root (/)** | Partição do Sistema Operacional | 47 GB |
| **Disco Boot (/boot)** | Partição de Inicialização | 2 GB |
| **Espaço em Disco Utilizado** | Uso Atual do Disco Root | 8,5 GB (19%) |
| **Espaço em Disco Disponível** | Espaço Livre no Disco Root | 37 GB (81%) |
| **Carga do Sistema (1 min)** | Pressão de Processamento | 0,02 |
| **Carga do Sistema (5 min)** | Pressão de Processamento | 0,01 |
| **Carga do Sistema (15 min)** | Pressão de Processamento | 0,00 |

### 📌 Explicação para Público Não Técnico

O servidor possui 3,9 GB de memória RAM, dos quais apenas 590 MB estão sendo utilizados no momento. Isso significa que há bastante espaço disponível para novas aplicações e processos, o que é excelente para o desempenho. O disco rígido tem capacidade total de 50 GB, com apenas 19% de utilização (8,5 GB), deixando 37 GB livres para armazenamento. Esse espaço é mais que suficiente para o crescimento de dados e novos containers. A carga do sistema está muito baixa (próxima a zero), indicando que o servidor está operando com folga e sem pressão de processamento.

---

## 3️⃣ Informações de Rede do Servidor

| 🏷️ Categoria | 📝 Descrição | ⚙️ Configuração |
|-----------|-----------|--------------|
| **Interface Principal** | Placa de Rede Ativa | enp0s3 |
| **Endereço IPv4** | Endereço IP na Rede Corporativa | 10.24.82.200/24 |
| **Endereço de Broadcast** | Endereço de Transmissão da Rede | 10.24.82.255 |
| **Gateway Padrão** | Rota para Internet | 10.24.82.1 |
| **DNS Configurado** | Servidor de Resolução de Nomes | 8.8.4.4 (Google DNS) |
| **MAC Address (Físico)** | Identificação Física da Placa | 08:00:27:42:90:a5 |
| **Interface Loopback** | Rede Interna de Teste | 127.0.0.1/8 |
| **Interface Docker Bridge** | Rede Interna de Containers | 172.17.0.1/16 |
| **Interface Virtual Docker** | Conexão de Container Ativo | veth1321de1 (Conectada ao docker0) |
| **MTU (Tamanho de Pacote)** | Tamanho Máximo de Dados por Pacote | 1500 bytes |
| **Estado da Interface Principal** | Status de Conectividade | UP - Ativa e Funcionando |

### 📌 Explicação para Público Não Técnico

Este servidor está conectado à rede corporativa com o endereço IP 10.24.82.200, o que permite que outros computadores e usuários acessem seus serviços. O gateway (rota padrão) é 10.24.82.1, que é o computador responsável por encaminhar dados para fora da rede local. O servidor está configurado para usar o DNS do Google (8.8.4.4) para resolver nomes de internet. Além disso, o Docker criou sua própria rede interna (172.17.0.1/16) para comunicação entre containers, que são ambientes isolados executando aplicações específicas. A interface está ativa e funcionando corretamente.

---

## 4️⃣ Informações de Serviços e Processos

| 🏷️ Categoria | 📝 Descrição | ⚙️ Configuração |
|-----------|-----------|--------------|
| **Serviço: cron** | Agendador de Tarefas Automáticas | ✅ Ativo e Executando |
| **Serviço: dbus** | Barramento de Mensagens do Sistema | ✅ Ativo e Executando |
| **Serviço: docker** | Container Engine (Docker-CE) | ✅ Ativo e Executando |
| **Serviço: fwupd** | Gerenciador de Atualizações de Firmware | ✅ Ativo e Executando |
| **Serviço: getty@tty1** | Terminal Gráfico de Login | ✅ Ativo e Executando |
| **Serviço: ModemManager** | Gerenciador de Modem/Rede Móvel | ✅ Ativo e Executando |
| **Serviço: multipathd** | Controlador de Disco Multi-Caminho | ✅ Ativo e Executando |
| **Serviço: polkit** | Gerenciador de Autorização e Privilégios | ✅ Ativo e Executando |
| **Serviço: portainer** | Interface Gráfica para Docker | ✅ Ativo e Executando |
| **Serviço: rsyslog** | Sistema de Log de Eventos | ✅ Ativo e Executando |
| **Serviço: ssh** | Serviço de Acesso Remoto Seguro | ✅ Ativo e Executando |
| **Serviço: systemd-hostnamed** | Serviço de Nome de Host | ✅ Ativo e Executando |
| **Serviço: systemd-journald** | Serviço de Jornal de Eventos | ✅ Ativo e Executando |

### Portas de Rede Abertas

| 🏷️ Protocolo | 📝 Porta | ⚙️ Serviço | 🔐 Estado |
|-----------|---------|---------|---------|
| **TCP** | 22 | SSH (Acesso Remoto) | LISTEN |
| **TCP** | 53 | DNS (Resolução de Nomes) | LISTEN |
| **TCP/UDP** | 9000 | Portainer / Aplicação Customizada | LISTEN |

### 📌 Explicação para Público Não Técnico

O servidor possui 13 serviços essenciais em execução, todos em estado de funcionamento correto. O Docker está ativo e pronto para executar containers. O Portainer é uma interface gráfica que facilita o gerenciamento do Docker sem necessidade de conhecimento técnico avançado. O serviço SSH está ativo na porta 22, permitindo que administradores se conectem ao servidor remotamente de forma segura. A porta 53 é para resolução de nomes (DNS), e a porta 9000 é usada pela aplicação Portainer. Todos os serviços críticos estão em perfeito funcionamento, indicando que o servidor está saudável e pronto para operação.

---

## 5️⃣ Informações de Softwares e Atualizações

| 🏷️ Categoria | 📝 Descrição | 📌 Status | 🔄 Versão Atual | 📦 Versão Disponível |
|-----------|-----------|---------|---------|---------|
| **Docker-CE** | Container Engine (Principal) | ⚠️ Desatualizado | 5:29.2.1 | 5:29.4.0 |
| **docker-ce-cli** | Interface de Linha de Comando Docker | ⚠️ Desatualizado | 5:29.2.1 | 5:29.4.0 |
| **docker-ce-rootless-extras** | Docker sem Privilégios de Administrador | ⚠️ Desatualizado | 5:29.2.1 | 5:29.4.0 |
| **Docker-Compose** | Orquestrador de Múltiplos Containers | ⚠️ Desatualizado | 5.1.0 | 5.1.1 |
| **containerd.io** | Runtime de Container (Dependência Docker) | ⚠️ Desatualizado | 2.2.1 | 2.2.2 |
| **docker-buildx-plugin** | Plugin de Build Avançado Docker | ⚠️ Desatualizado | 0.31.1 | 0.33.0 |
| **Portainer** | Interface Gráfica para Docker | ✅ Atualizado | Atual | - |
| **SSH (OpenSSH)** | Serviço de Acesso Remoto | ✅ Atualizado | Atual | - |
| **Systemd** | Sistema de Inicialização e Serviços | ⚠️ Desatualizado | 255.4-1ubuntu8.14 | 255.4-1ubuntu8.15 |
| **Kernel Linux** | Núcleo do Sistema Operacional | ✅ Atualizado | 6.8.0-107-generic | Atual |
| **Netplan** | Gerenciador de Configuração de Rede | ⚠️ Desatualizado | 1.1.2-8ubuntu1~24.04.1 | 1.1.2-8ubuntu1~24.04.2 |
| **Binutils** | Ferramentas de Programação | ⚠️ Desatualizado | 2.42-4ubuntu2.8 | 2.42-4ubuntu2.10 |
| **nftables** | Firewall e Gerenciamento de Rede | ⚠️ Desatualizado | 1.0.9-1build1 | 1.0.9-1ubuntu0.1 |

### 📊 Resumo de Atualizações Pendentes

| 📈 Métrica | 📊 Quantidade |
|-----------|---------|
| **Total de Pacotes Desatualizados** | 34 pacotes |
| **Pacotes com Atualizações Críticas** | 8 (Docker e dependências) |
| **Pacotes com Atualizações de Segurança** | 6 (Systemd, Kernel, Firewall) |
| **Pacotes com Atualizações de Manutenção** | 20 (Utilitários e ferramentas) |

### 📌 Explicação para Público Não Técnico

O servidor possui 34 atualizações de software disponíveis. As mais importantes são do Docker (versão 29.2.1 para 29.4.0) e seus componentes relacionados, que trazem melhorias de performance e segurança. O Systemd também possui atualizações importantes para estabilidade. É recomendado realizar estas atualizações em horários de manutenção planejada para evitar indisponibilidade do serviço. O Portainer, SSH e o Kernel Linux já estão atualizados. As atualizações pendentes são principalmente de manutenção e segurança, essenciais para manter o servidor seguro e com desempenho otimizado.

---

## 📋 Recomendações e Alertas

| 🚨 Prioridade | 📝 Recomendação | 💡 Ação Sugerida |
|-----------|-----------|---------|
| 🔴 **ALTA** | Atualizar Docker-CE e dependências | Agendar atualização em janela de manutenção |
| 🟠 **MÉDIA** | Atualizar Systemd para patches de segurança | Executar `apt update && apt upgrade` |
| 🟡 **MÉDIA** | Revisar configuração de DNS | Considerar DNS redundante (8.8.8.8 como fallback) |
| 🟢 **BAIXA** | Monitorar crescimento do disco | Atualmente 81% disponível, considerar limite de 70% |
| 🟢 **BAIXA** | Documentar containers em execução | Realizar backup de configurações do Docker |

---

## 📌 Notas de Auditoria

- **Data da Coleta:** 01 de Junho de 2026
- **Responsável:** SysAdmin de Redes
- **Próxima Revisão:** 01 de Julho de 2026
- **Estado Geral do Servidor:** ✅ OPERACIONAL - Sem problemas críticos detectados
- **Recomendação:** Manter cronograma mensal de atualizações e monitoramento

---

**Documento preparado para:** Gerentes de TI e Equipe Administrativa  
**Classificação:** Documentação Técnica - Padrão  
**Versão:** 1.0
