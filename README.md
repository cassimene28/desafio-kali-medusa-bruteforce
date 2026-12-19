# Laboratório de Segurança: Auditoria de Autenticação e Medidas de Mitigação

> **Aviso Ético:** Este projeto possui finalidade estritamente educacional e defensiva. Todos os testes e observações foram conduzidos em um laboratório local totalmente isolado (*Host-Only* no VirtualBox), sem exposição à internet ou a redes externas.

## 1. Objetivo do Projeto

Documentar a montagem de um ambiente controlado utilizando **VirtualBox**, **Kali Linux** e **Metasploitable 2** para avaliar controles de autenticação em serviços de rede (**FTP**, **aplicação Web/DVWA** e **SMB**), registrar aprendizados práticos — incluindo análise de falsos positivos e validação manual — e consolidar **medidas de prevenção, monitoramento e endurecimento (*hardening*)**.

---

## 2. Arquitetura do Laboratório Isolado

As duas máquinas virtuais foram conectadas exclusivamente à rede interna isolada **Host-Only** (`VirtualBox Host-Only Ethernet Adapter`), mantendo o ambiente completamente segregado.

```mermaid
flowchart LR
    Host["Host Windows (VirtualBox 7.2)"] --- Switch["Rede Isolada Host-Only (192.168.56.0/24)"]
    Switch --- Kali["VM 1: Kali Linux 2026.3 (2 vCPU | 2 GB RAM)"]
    Switch --- Meta["VM 2: Metasploitable 2 (1 vCPU | 1 GB RAM | 192.168.56.101)"]
```

### Especificações das VMs

| Máquina Virtual | Sistema | Recursos | Adaptador de Rede | Endereço no Lab |
| :--- | :--- | :--- | :--- | :--- |
| `kali-linux-2026.3-virtualbox-amd64` | Kali Linux (64-bit) | 2 vCPUs, 2048 MB RAM | Host-Only (`nic1`) | DHCP (`192.168.56.x`) |
| `Metasploitable2-Linux` | Ubuntu Linux (ambiente de estudo) | 1 vCPU, 1024 MB RAM | Host-Only (`nic1`) | `192.168.56.101/24` |

### Validação de Rede e Descoberta de Serviços

Na etapa inicial, foi confirmado o endereço IP do ambiente alvo (`192.168.56.101/24`) e realizado o inventário dos serviços ativos nas portas `21` (FTP `vsftpd 2.3.4`), `22` (SSH `OpenSSH 4.7p1`), `80` (HTTP `Apache 2.2.8`) e `139/445` (Samba `smbd`).

![IP do Metasploitable 2](images/01-ip-metasploitable.png)

![Descoberta de serviços ativos](images/02-descoberta-servicos-ftp.png)

---

## 3. Cenários Avaliados e Evidências

### 3.1. Cenário 1 — Serviço FTP (Porta 21)

- **Contexto:** O serviço FTP em execução não possui criptografia de transporte nem mecanismos de bloqueio após múltiplas falhas consecutivas de autenticação.
- **Execução no laboratório:** Foram preparadas listas reduzidas de teste para validação controlada, seguida da verificação automatizada e confirmação manual de autenticação na porta 21 (`230 Login successful.`).
- **Principais achados:** Ausência de *rate limiting*, uso de credenciais fracas/padrão e tráfego em texto claro.

![Listas simples de teste para FTP](images/03-ftp-listas-teste.png)

![Resultado da auditoria no serviço FTP](images/04-ftp-resultado-auditoria.png)

![Validação manual de acesso FTP](images/05-ftp-validacao-acesso.png)

---

### 3.2. Cenário 2 — Formulário Web de Autenticação (DVWA — Porta 80)

- **Contexto:** Inspeção da página de login do DVWA (`/dvwa/login.php`) por meio das ferramentas de desenvolvedor do navegador (*Network*), observando a requisição `POST`, os campos enviados pelo formulário e o redirecionamento `302` com a mensagem `Login failed`.
- **Reflexão Técnica — Falsos Positivos e Importância da Validação Manual:**
  - Durante a execução do teste automatizado no formulário web, a saída exibiu avisos de parâmetro/método inválido e classificou **todas** as combinações testadas como bem-sucedidas — um caso clássico de **falso positivo**.
  - Esse comportamento reforça uma lição fundamental em auditoria de segurança: **nunca confiar cegamente na saída de ferramentas automatizadas**. A verificação manual diretamente no navegador confirmou o comportamento real da aplicação e o acesso autenticado ao painel principal do DVWA.

![Inspeção da requisição HTTP no DVWA](images/06-dvwa-inspecao-requisicao.png)

![Listas simples de teste para DVWA](images/07-dvwa-listas-teste.png)

![Exemplo de falsos positivos na saída automatizada - início](images/08-dvwa-falsos-positivos-inicio.png)

![Exemplo de falsos positivos na saída automatizada - fim](images/09-dvwa-falsos-positivos-fim.png)

![Validação manual no painel do DVWA](images/10-dvwa-validacao-manual.png)

---

### 3.3. Cenário 3 — Serviço SMB / Samba (Portas 139 e 445)

- **Contexto:** Avaliação do serviço Samba (`Samba 3.0.20-Debian`) com foco em exposição de informações sem autenticação e validação de credenciais distribuídas entre múltiplas contas.
- **Principais achados:**
  1. **Enumeração anônima habilitada:** Foi possível consultar informações de NetBIOS (`WORKGROUP` / `METASPLOITABLE`) e listar contas de usuários locais sem autenticação prévia.
  2. **Credencial válida com privilégio administrativo:** O teste controlado identificou exclusivamente uma conta válida com permissão de acesso ao compartilhamento administrativo (`ADMIN$`).
  3. **Protocolo legado ativo:** A validação manual dos compartilhamentos (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`, `msfadmin`) evidenciou o uso do protocolo obsoleto **SMBv1**.

![Enumeração NetBIOS e Workgroup no SMB](images/11-smb-enumeracao-netbios.png)

![Enumeração de usuários via sessão anônima](images/12-smb-enumeracao-usuarios.png)

![Listas simples de teste para SMB](images/13-smb-listas-spraying.png)

![Resultado limpo da auditoria SMB](images/14-smb-resultado-spraying.png)

![Validação manual dos compartilhamentos SMB](images/15-smb-validacao-compartilhamentos.png)

---

## 4. Medidas de Prevenção e Mitigação (*Hardening*)

A tabela abaixo conecta diretamente cada vulnerabilidade observada no laboratório às medidas defensivas recomendadas, acompanhadas de arquivos de referência em [`configs/`](./configs):

| Serviço / Camada | Fraqueza Observada | Medida Defensiva Recomendada | Arquivo de Referência |
| :--- | :--- | :--- | :--- |
| **Política de Credenciais** | Senhas padrão e previsíveis aceitas em múltiplos serviços | Adotar políticas de senhas fortes e únicas (NIST SP 800-63B), remover contas padrão e habilitar **MFA**. | — |
| **FTP (`vsftpd`)** | Protocolo em texto claro e sem bloqueio de tentativas repetidas | Substituir FTP por **SFTP/SSH com autenticação por chaves**; aplicar bloqueio automático de IPs com **Fail2Ban**. | [`configs/fail2ban-jail.local`](./configs/fail2ban-jail.local) |
| **Aplicação Web (DVWA)** | Formulário sem *rate limiting*, *account lockout* ou proteção anti-automação | Implementar limitação de requisições por IP/conta, atraso progressivo (*backoff*), tokens anti-CSRF, cabeçalhos de segurança e monitoramento via WAF/SIEM. | — |
| **SMB / Samba** | Enumeração anônima de usuários, compartilhamentos expostos e **SMBv1** ativo | Desabilitar SMBv1 (`server min protocol = SMB2`), exigir assinatura (`server signing = mandatory`), bloquear acesso anônimo (`restrict anonymous = 2`) e auditar logs. | [`configs/smb-hardening.conf`](./configs/smb-hardening.conf) |
| **Monitoramento** | Tentativas repetidas passam sem alerta operacional | Centralizar logs (`/var/log/auth.log`, Apache, Samba) e criar alertas para picos de falhas distribuídas em múltiplas contas. | — |

---

## 5. Estrutura do Repositório

```text
Projeto-Kali/
├── README.md                                  # Documentação completa do projeto
├── .gitignore                                 # Ignora ISOS/, PRINTS/ e arquivos de VM (.vdi/.vmdk/.7z)
├── configs/
│   ├── fail2ban-jail.local                    # Política defensiva de bloqueio automático (Fail2Ban)
│   └── smb-hardening.conf                     # Configuração de endurecimento do Samba/SMB
└── images/
    ├── 01-ip-metasploitable.png               # IP do alvo na rede Host-Only
    ├── 02-descoberta-servicos-ftp.png         # Inventário de serviços ativos
    ├── 03-ftp-listas-teste.png                # Listas simples de teste (FTP)
    ├── 04-ftp-resultado-auditoria.png         # Resultado do teste no serviço FTP
    ├── 05-ftp-validacao-acesso.png            # Validação manual de acesso FTP
    ├── 06-dvwa-inspecao-requisicao.png        # Inspeção HTTP no DevTools (DVWA)
    ├── 07-dvwa-listas-teste.png               # Listas simples de teste (DVWA)
    ├── 08-dvwa-falsos-positivos-inicio.png    # Análise de falsos positivos (parte 1)
    ├── 09-dvwa-falsos-positivos-fim.png       # Análise de falsos positivos (parte 2)
    ├── 10-dvwa-validacao-manual.png           # Validação manual no painel DVWA
    ├── 11-smb-enumeracao-netbios.png          # Enumeração NetBIOS/Workgroup (SMB)
    ├── 12-smb-enumeracao-usuarios.png         # Enumeração de usuários sem autenticação
    ├── 13-smb-listas-spraying.png             # Listas simples de teste (SMB)
    ├── 14-smb-resultado-spraying.png          # Resultado da auditoria SMB
    └── 15-smb-validacao-compartilhamentos.png # Validação manual dos compartilhamentos SMB
```

---

## 6. Referências

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Blocking Brute Force Attacks](https://owasp.org/www-community/controls/Blocking_Brute_Force_Attacks)
- [NIST SP 800-63B — Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [Documentação Oficial do Fail2Ban](https://www.fail2ban.org/)
- [Samba Wiki — Security and Hardening](https://wiki.samba.org/)

---

> **Nota sobre a organização:** A estruturação deste repositório (padronização da pasta `images/`, criação do `.gitignore`, organização da documentação técnica e dos exemplos de *hardening* em `configs/`) foi elaborada com o apoio do assistente de IA **Antigravity**, a partir das evidências e práticas executadas no laboratório pelo autor.

