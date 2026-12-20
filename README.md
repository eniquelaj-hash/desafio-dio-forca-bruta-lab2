# Simulação e Análise de Força Bruta em Ambiente Controlado

> Projeto prático desenvolvido para o desafio de Cibersegurança da **DIO**, com foco na compreensão dos riscos de credenciais fracas e protocolos legados em serviços de rede, bem como nas medidas de mitigação e defesa aplicáveis.

## Sumário

- [1. Objetivo do Projeto](#1-objetivo-do-projeto)
- [2. Aviso Ético e Legal](#2-aviso-ético-e-legal)
- [3. Ambiente de Laboratório e Ferramentas](#3-ambiente-de-laboratório-e-ferramentas)
- [4. Configuração de Rede e Conectividade](#4-configuração-de-rede-e-conectividade)
- [5. Reconhecimento de Serviços (Nmap)](#5-reconhecimento-de-serviços-nmap)
- [6. Preparação das Listas de Teste](#6-preparação-das-listas-de-teste)
- [7. Análise de Autenticação nos Serviços](#7-análise-de-autenticação-nos-serviços)
  - [7.1 Serviço FTP (Porta 21)](#71-serviço-ftp-porta-21)
  - [7.2 Aplicação Web — DVWA (Porta 80)](#72-aplicação-web--dvwa-porta-80)
  - [7.3 Serviço SMB/NetBIOS (Portas 139 e 445)](#73-serviço-smbnetbios-portas-139-e-445)
- [8. Resumo dos Principais Achados](#8-resumo-dos-principais-achados)
- [9. Medidas de Mitigação e Boas Práticas](#9-medidas-de-mitigação-e-boas-práticas)
- [10. Conclusão](#10-conclusão)
- [11. Estrutura do Repositório](#11-estrutura-do-repositório)

---

## 1. Objetivo do Projeto

Estudar e documentar, em ambiente controlado, os riscos associados ao uso de credenciais fracas ou padrão em serviços de rede expostos, desenvolvendo conhecimentos práticos em:

- Configuração de rede isolada entre máquinas virtuais;
- Descoberta de hosts, portas abertas e versões de serviços;
- Análise de mecanismos de autenticação em **FTP**, **HTTP (formulário web)** e **SMB**;
- Identificação de falsos positivos durante testes automatizados de aplicações web;
- Enumeração de usuários e compartilhamentos em serviços legados;
- Proposição de controles defensivos e medidas de mitigação.

---

## 2. Aviso Ético e Legal

Todas as atividades descritas neste repositório foram executadas **exclusivamente em ambiente de laboratório isolado**, utilizando máquinas virtuais próprias configuradas para fins educacionais.

Nenhum teste foi direcionado a sistemas de terceiros, redes públicas ou serviços sem autorização explícita. O conteúdo tem finalidade exclusivamente educativa e defensiva.

---

## 3. Ambiente de Laboratório e Ferramentas

### 3.1 Infraestrutura de virtualização

| Componente | Descrição | Endereço IP |
| --- | --- | --- |
| **Hipervisor** | Oracle VirtualBox | — |
| **Máquina de análise** | VM Linux de laboratório (com ferramentas de auditoria) | `192.168.56.104` |
| **Máquina de destino** | Metasploitable 2 (intencionalmente vulnerável) | `192.168.56.105` |
| **Tipo de rede** | Rede isolada (`Host-Only`) | `192.168.56.0/24` |

> **Nota sobre a rede:** a configuração **Host-Only** permite a comunicação entre as máquinas virtuais e o computador hospedeiro sem expor diretamente o laboratório à rede externa. Caso seja utilizada **Rede Interna (Internal Network)**, ambas as VMs devem usar exatamente o mesmo nome de rede.

### 3.2 Ferramentas utilizadas

| Ferramenta | Finalidade no laboratório |
| --- | --- |
| **Nmap** | Descoberta de portas abertas, identificação de serviços, versões e protocolos SMB suportados. |
| **Medusa (v2.3)** | Auditoria de autenticação para avaliar o risco de credenciais fracas nos módulos `ftp`, `http` e `smbnt`. |
| **Cliente FTP** | Verificação do banner e conectividade com o serviço FTP na porta `21/tcp`. |
| **DevTools do navegador** | Inspeção da requisição HTTP (`POST`) e dos parâmetros do formulário de login do DVWA. |
| **Enum4linux** | Enumeração de usuários e informações do serviço SMB no ambiente de laboratório. |
| **smbclient** | Validação da autenticação e listagem de compartilhamentos SMB (suporte a `NT1`/SMBv1). |

---

## 4. Configuração de Rede e Conectividade

Com as duas máquinas virtuais desligadas no VirtualBox, ambas foram configuradas na mesma rede isolada (`Host-Only`). Após iniciá-las, foram verificados os endereços IP e a conectividade.

### 4.1 Verificação de IP na máquina de análise

```bash
ip -br a
```

Resultado obtido na interface `enp0s3`: **`192.168.56.104/24`**.

![Verificação do IP na máquina de análise](images/01-ip-analise.png)

### 4.2 Verificação de IP no Metasploitable 2

```bash
ip a
```

Resultado obtido na interface `eth0`: **`192.168.56.105/24`**.

![Verificação do IP no Metasploitable 2](images/02-ip-metasploitable.png)

### 4.3 Teste de comunicação (`ping`)

```bash
ping -c 4 192.168.56.105
```

Os 4 pacotes enviados retornaram sem perda (**`0% packet loss`**), confirmando a comunicação entre as VMs.

![Teste de comunicação com ping](images/03-teste-ping.png)

---

## 5. Reconhecimento de Serviços (Nmap)

Para mapear os serviços ativos no alvo antes das análises de autenticação, foram executadas varreduras direcionadas às portas de interesse:

```bash
nmap -sV -p 21,80,139,445 192.168.56.105
sudo nmap -Pn -sV -p 21,80,139,445 192.168.56.105
```

| Porta | Protocolo | Serviço | Versão identificada |
| --- | --- | --- | --- |
| `21` | TCP | FTP | `vsftpd 2.3.4` |
| `80` | TCP | HTTP | `Apache httpd 2.2.8 ((Ubuntu) DAV/2)` |
| `139` | TCP | SMB / NetBIOS | `Samba smbd 3.X - 4.X` |
| `445` | TCP | SMB / NetBIOS | `Samba smbd 3.X - 4.X` *(confirmado posteriormente como `3.0.20-Debian`)* |

![Identificação de serviços disponíveis com Nmap](images/04-nmap-servicos.png)

![Identificação de portas abertas com Nmap -Pn](images/05-nmap-portas.png)

**Observações iniciais:**
- **Porta 21 (FTP):** serviço de transferência de arquivos sem criptografia nativa e em versão legada.
- **Porta 80 (HTTP):** hospeda aplicações web de laboratório (incluindo o **DVWA**), trafegando credenciais em texto claro por não utilizar HTTPS.
- **Portas 139 e 445 (SMB/NetBIOS):** compartilhamento de arquivos e recursos em rede; verificação adicional via script do Nmap (`smb-protocols`) também identificou o suporte a **`NT LM 0.12 (SMBv1)`**, marcado como `[dangerous, but default]`.

---

## 6. Preparação das Listas de Teste

No diretório de trabalho `~/projeto-medusa`, foram criadas listas reduzidas de **usuários** e **senhas comuns/fictícias** exclusivamente para demonstrar o comportamento de auditoria no ambiente controlado.

![Lista de usuários para teste](images/07-lista-usuarios.png)

![Lista de senhas comuns para teste](images/08-lista-senhas.png)

> **Lição aprendida durante o laboratório:** ao criar listas rapidamente no terminal com `echo -e`, é importante revisar o conteúdo com `cat` para evitar erros de digitação (como espaços após `\`, que geraram `nmsfadmin`, ou palavras trocadas como `querty`).

---

## 7. Análise de Autenticação nos Serviços

### 7.1 Serviço FTP (Porta 21)

Primeiro foi confirmada a resposta do serviço FTP e o banner `220 (vsFTPd 2.3.4)`:

```bash
ftp 192.168.56.105
```

![Verificação de resposta e banner do serviço FTP](images/06-ftp-banner.png)

Em seguida, foi utilizado o módulo `ftp` do Medusa com as listas reduzidas de laboratório (`users.txt` e `pass.txt`). O teste identificou a credencial padrão do Metasploitable 2 (**`msfadmin` / `msfadmin`**), evidenciando o risco de manter contas padrão com senhas fracas em serviços expostos.

![Resultado da validação de credenciais no serviço FTP](images/09-ftp-resultado.png)

---

### 7.2 Aplicação Web — DVWA (Porta 80)

No navegador, foi acessada a tela de login da aplicação intencionalmente vulnerável **DVWA** (`http://192.168.56.105/dvwa/login.php`).

![Tela de login do DVWA](images/10-dvwa-login.png)

Com a aba **Rede** das ferramentas de desenvolvedor (DevTools), foi inspecionada a requisição enviada ao clicar em *Login*, identificando:
- **Método:** `POST`
- **Destino:** `/dvwa/login.php`
- **Parâmetros do formulário:** `username`, `password` e `Login=Login`

![Inspeção dos parâmetros POST do formulário DVWA](images/11-dvwa-parametros.png)

#### Análise de falsos positivos no teste HTTP

Durante a tentativa de uso do módulo `http` do Medusa contra o formulário do DVWA, todas as combinações testadas retornaram `[SUCCESS]`. Esse comportamento caracteriza **falsos positivos**, causados principalmente pela formatação sensível do parâmetro `FORM` (espaços e maiúsculas/minúsculas nos nomes dos campos) e pela forma como o servidor responde com redirecionamento HTTP `302` após o envio.

![Ocorrência de falsos positivos na configuração do teste HTTP](images/12-dvwa-teste-http.png)

> **Aprendizado prático:** ferramentas automatizadas não substituem a validação manual. Sempre é necessário conferir no navegador ou por resposta HTTP completa se um resultado positivo realmente autenticou na aplicação.

Por fim, o painel interno do DVWA (`index.php`) foi acessado para confirmar o ambiente autenticado da aplicação.

![Painel inicial autenticado do DVWA](images/13-dvwa-painel-autenticado.png)

---

### 7.3 Serviço SMB/NetBIOS (Portas 139 e 445)

#### Enumeração de contas com `enum4linux`

Antes da verificação de credenciais no SMB, foi feita a enumeração de usuários do sistema via RID cycling, revelando contas como `user`, `msfadmin`, `root`, `service`, `postgres`, `ftp` e `tomcat55`.

![Enumeração de usuários SMB com enum4linux](images/14-smb-enum4linux.png)

#### Validação de credenciais com o módulo `smbnt`

Utilizando o módulo `smbnt` do Medusa com a lista direcionada de usuários/senhas de laboratório, foi confirmada a credencial padrão **`msfadmin` / `msfadmin`**, com permissão de acesso ao compartilhamento administrativo `ADMIN$`.

![Resultado da validação de credenciais no serviço SMB](images/15-smb-resultado.png)

#### Listagem de compartilhamentos com `smbclient`

Por fim, a autenticação foi validada diretamente com `smbclient`, forçando o dialeto legado `NT1` (SMBv1) identificado pelo Nmap:

```bash
smbclient -L //192.168.56.105 -U msfadmin --option='client min protocol=NT1' --option='client max protocol=NT1'
```

![Listagem de compartilhamentos SMB com smbclient](images/16-smb-compartilhamentos.png)

| Compartilhamento | Tipo | Comentário / Observação |
| --- | --- | --- |
| `print$` | Disk | `Printer Drivers` |
| `tmp` | Disk | `oh noes!` |
| `opt` | Disk | — |
| `IPC$` | IPC | `metasploitable server (Samba 3.0.20-Debian)` |
| `ADMIN$` | IPC | `metasploitable server (Samba 3.0.20-Debian)` |
| `msfadmin` | Disk | `Home Directories` |

A resposta também confirmou a versão exata do servidor: **`Samba 3.0.20-Debian`**.

---

## 8. Resumo dos Principais Achados

| Serviço / Porta | Achado observado | Impacto potencial | Prioridade |
| --- | --- | --- | --- |
| **FTP (`21/tcp`)** | Credencial padrão (`msfadmin` / `msfadmin`), ausência de criptografia e versão legada (`vsftpd 2.3.4`). | Acesso não autorizado a arquivos e interceptação de credenciais em trânsito. | **Alta** |
| **HTTP (`80/tcp`)** | Formulário web transmitido sem HTTPS e ausência de mecanismos visíveis de bloqueio contra tentativas repetidas. | Exposição de credenciais em trânsito e suscetibilidade a tentativas automatizadas. | **Média / Alta** |
| **SMB (`139/445 tcp`)** | Enumeração de usuários permitida, **SMBv1 (`NT LM 0.12`)** ativo, versão antiga (`Samba 3.0.20-Debian`) e credencial padrão com acesso ao `ADMIN$`. | Reconhecimento interno, comprometimento de compartilhamentos e exposição a falhas conhecidas do SMBv1. | **Crítica** |

---

## 9. Medidas de Mitigação e Boas Práticas

1. **Política de senhas fortes e eliminação de credenciais padrão**
   - Alterar imediatamente contas padrão após a instalação de qualquer sistema.
   - Exigir senhas longas, únicas e geradas aleatoriamente, preferencialmente gerenciadas por cofre de senhas.
2. **Autenticação multifator (MFA)**
   - Sempre que suportado, habilitar MFA em aplicações web, acessos administrativos e VPNs, reduzindo drasticamente o impacto de uma senha comprometida.
3. **Proteção contra tentativas automatizadas**
   - Aplicar limitação de taxa (*rate limiting*), atrasos progressivos e bloqueio temporário de conta (*account lockout*).
   - Utilizar ferramentas defensivas como **Fail2ban** e WAFs para bloquear origens com múltiplas falhas de autenticação.
4. **Criptografia em trânsito**
   - Substituir **FTP** por **SFTP** ou **FTPS**.
   - Adotar **HTTPS (TLS)** em aplicações web como o DVWA/sistemas de produção.
5. **Desativação de protocolos legados e atualização de software**
   - Desabilitar **SMBv1 (`NT1`)**, exigindo **SMBv2/SMBv3** com assinatura.
   - Manter serviços (`vsftpd`, `Apache`, `Samba` e sistema operacional) atualizados com correções de segurança.
6. **Hardening de SMB e princípio do menor privilégio**
   - Restringir enumeração anônima de usuários e compartilhamentos.
   - Limitar permissões de acesso apenas aos usuários estritamente necessários e desabilitar compartilhamentos desnecessários.
7. **Segmentação de rede e monitoramento contínuo**
   - Restringir portas administrativas e de compartilhamento (21, 139, 445) via firewall para redes internas/VPN.
   - Centralizar logs de autenticação e configurar alertas para picos de falhas consecutivas.

---

## 10. Conclusão

A prática em laboratório demonstrou de forma concreta como a combinação de **serviços legados**, **protocolos sem criptografia** e **credenciais fracas/padrão** amplia significativamente a superfície de ataque de um ambiente. Também ficou evidente o papel da **validação manual** para evitar falsos positivos em testes web e a importância de relacionar cada achado técnico (como `SMBv1`, `Samba 3.0.20-Debian` e contas padrão) a medidas objetivas de mitigação.

O maior aprendizado do desafio não é a operação das ferramentas em si, mas a visão de defesa: controlar identidades, atualizar sistemas, reduzir serviços expostos e monitorar tentativas de autenticação são passos essenciais para proteger ambientes reais.

---

## 11. Estrutura do Repositório

```text
.
├── README.md
└── images/
    ├── 01-ip-analise.png
    ├── 02-ip-metasploitable.png
    ├── 03-teste-ping.png
    ├── 04-nmap-servicos.png
    ├── 05-nmap-portas.png
    ├── 06-ftp-banner.png
    ├── 07-lista-usuarios.png
    ├── 08-lista-senhas.png
    ├── 09-ftp-resultado.png
    ├── 10-dvwa-login.png
    ├── 11-dvwa-parametros.png
    ├── 12-dvwa-teste-http.png
    ├── 13-dvwa-painel-autenticado.png
    ├── 14-smb-enum4linux.png
    ├── 15-smb-resultado.png
    └── 16-smb-compartilhamentos.png
```
