# Simulação de Ataque de Brute Force com Medusa e Kali Linux

Projeto desenvolvido como parte do desafio da DIO, com o objetivo de colocar em prática conhecimentos sobre testes de autenticação utilizando a ferramenta Medusa.

## Sobre o projeto

Neste projeto, montei um laboratório no VirtualBox utilizando Kali Linux e Metasploitable 2 para realizar testes controlados de autenticação.

Durante a prática, trabalhei com os serviços SMB e FTP. Utilizei ferramentas para identificar portas abertas, enumerar informações do servidor e testar combinações de usuários e senhas.

Também explorei o DVWA, uma aplicação web vulnerável utilizada para estudos de segurança. Nessa parte, analisei um formulário de login e tentei automatizar os testes de autenticação com o Medusa.

## Ambiente utilizado

| Componente | Utilização |
|---|---|
| Kali Linux | Máquina utilizada para executar os testes |
| Metasploitable 2 | Máquina utilizada como alvo |
| VirtualBox | Virtualização das máquinas |
| DVWA | Aplicação web para os testes |
| Nmap | Identificação de portas e serviços |
| Enum4linux | Enumeração de informações do SMB |
| Medusa | Testes de autenticação |
| smbclient | Conexão e validação do acesso SMB |
| FTP | Conexão e validação do acesso FTP |
| grep e awk | Filtragem e organização de informações |
| Firefox Developer Tools | Inspeção do formulário web |
| cURL | Verificação das respostas HTTP |

**IP do alvo:** `192.168.56.102`

---

## Documentação do projeto

### Etapa 01 — Varredura inicial

**Comando executado:**

```bash
nmap -sV -p 21,22,80,129,445 192.168.56.102
```

Comecei utilizando o Nmap para verificar as portas abertas e os serviços em execução no Metasploitable 2.

A varredura apresentou diferentes serviços disponíveis, entre eles FTP, SSH, HTTP e SMB. A partir desses resultados, escolhi o SMB para iniciar os testes de autenticação.

![Resultado da varredura inicial com Nmap](evidencias/1-nmap.png)

### Etapa 02 — Identificação do serviço SMB

**Comando executado:**

```bash
nmap -sV -p 445 192.168.56.102
```

Depois da primeira varredura, executei outro comando no Nmap para analisar especificamente a porta 445.

O resultado mostrou que a porta `445/tcp` estava aberta e que o serviço em execução era o Samba, com a identificação do grupo de trabalho `WORKGROUP`.

```text
PORT    STATE SERVICE     VERSION
445/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
```

Com essas informações, continuei a investigação do serviço SMB utilizando o Enum4linux.

### Etapa 03 — Enumeração do SMB

Utilizei o Enum4linux para coletar informações do serviço SMB. Durante a execução, encontrei informações sobre o grupo de trabalho, compartilhamentos disponíveis, usuários, grupos e políticas de senha.

Entre os compartilhamentos identificados estavam `tmp`, `opt` e `IPC$`. Também encontrei nomes de usuários que seriam utilizados na preparação das listas para os testes de autenticação.

**Evidências da enumeração:**

![Enumeração SMB com Enum4linux](evidencias/2-enum4linux1.png)

![Informações adicionais do Enum4linux](evidencias/2-enum4linux2.png)

![Resultados da enumeração de usuários e compartilhamentos](evidencias/2-enum4linux3.png)

### Etapa 04 — Preparação das listas para autenticação SMB

Depois da enumeração, comecei a organizar os usuários encontrados para preparar os testes com o Medusa.

Utilizei `grep` e `awk` para filtrar as informações retornadas pelo Enum4linux e extrair os nomes dos usuários. Em seguida, organizei esses dados no arquivo `users_smb.txt`.

Também criei o arquivo `passwords_smb.txt`, contendo as senhas utilizadas durante os testes.

Com os dois arquivos preparados, passei para a tentativa de autenticação no SMB.

### Etapa 05 — Teste de autenticação SMB com Medusa

**Comando executado:**

```bash
medusa -h 192.168.56.102 -U users_smb.txt -P passwords_smb.txt -M smbnt
```

Utilizei o Medusa com o módulo `smbnt` para testar as combinações presentes nos arquivos de usuários e senhas.

Durante a execução, encontrei uma combinação aceita pelo servidor:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

O resultado apresentou a mensagem `ACCOUNT FOUND` e a indicação `Access Allowed`, confirmando que a autenticação foi aceita.

![Resultado do teste SMB com Medusa](evidencias/3-medusa-smb.png)

### Etapa 06 — Validação das credenciais e acesso aos compartilhamentos SMB

Após encontrar as credenciais, utilizei o `smbclient` para testar o acesso manualmente.

Realizei a conexão com o usuário `msfadmin` e a senha `msfadmin`. O servidor aceitou a autenticação e consegui listar os compartilhamentos disponíveis:

- `tmp`
- `opt`
- `IPC$`

Depois, acessei o compartilhamento `tmp` e executei o comando `ls` para visualizar seu conteúdo.

Dessa forma, confirmei que as credenciais encontradas pelo Medusa também funcionavam na conexão manual com o serviço SMB.

![Listagem dos compartilhamentos SMB](evidencias/4-smbclient1.png)

![Acesso ao compartilhamento SMB](evidencias/4-smbclient2.png)

### Etapa 07 — Identificação e conexão com o serviço FTP

Depois de finalizar os testes no SMB, passei para o serviço FTP, identificado na porta 21 durante a varredura inicial.

Executei uma análise específica dessa porta com o Nmap e encontrei o serviço `vsftpd`, versão `2.3.4`.

Em seguida, abri o cliente FTP no Kali Linux e conectei ao endereço IP do Metasploitable 2. O servidor respondeu à conexão e apresentou informações sobre o sistema Unix, indicando que o serviço estava disponível.

### Etapa 08 — Tentativa de autenticação FTP com Medusa

**Comando executado:**

```bash
medusa -h 192.168.56.102 -U users.txt -P password.txt -M ftp
```

Utilizei novamente o Medusa, dessa vez com o módulo `ftp`, para testar as combinações presentes nas listas de usuários e senhas.

A execução começou a realizar as tentativas, mas foi interrompida manualmente antes de ser concluída. O terminal apresentou a mensagem `Medusa received SIGINT`.

Por esse motivo, não considerei essa execução como uma tentativa concluída nem como uma descoberta de credenciais pelo Medusa.

![Tentativa de autenticação FTP com Medusa](evidencias/5-medusa-ftp.png)

### Etapa 09 — Validação manual do acesso FTP

Como a tentativa automatizada foi interrompida, utilizei o cliente FTP para verificar manualmente o acesso ao serviço.

Testei as seguintes credenciais:

- **Usuário:** `ftp`
- **Senha:** `password`

Após informar os dados, recebi a mensagem `230 Login successful`. Também executei os comandos `pwd` e `ls` para consultar o diretório remoto e visualizar seu conteúdo.

Com isso, confirmei que as credenciais permitiam acessar o FTP, embora essa validação tenha sido feita manualmente, e não pelo Medusa.

![Validação manual do acesso FTP](evidencias/6-ftp-validação.png)

### Etapa 10 — Análise do formulário de autenticação do DVWA

Depois dos testes com SMB e FTP, comecei a explorar o DVWA (*Damn Vulnerable Web Application*).

Acessei a aplicação pelo navegador, realizei o login inicial e abri a funcionalidade Brute Force. Antes dos testes, configurei o nível de segurança como `Low`.

Utilizei o inspetor do Firefox para analisar o formulário e encontrei os seguintes elementos:

- **Campo de usuário:** `username`
- **Campo de senha:** `password`
- **Método HTTP:** `GET`
- **Página:** Brute Force

Também consultei as requisições no navegador e identifiquei os cookies utilizados pela aplicação, incluindo `PHPSESSID` e `security=low`.

Realizei testes manuais com credenciais incorretas e recebi a mensagem `Username and/or password incorrect`.

Em seguida, testei `admin/password` e a aplicação apresentou a mensagem `Welcome to the password protected area admin`, confirmando o acesso.

![Acesso ao DVWA](evidencias/7-dvwa-login.png)

![Inspeção dos campos do formulário](evidencias/8-dvwa-fornulário.png)

### Etapa 11 — Configuração do módulo web-form do Medusa

Depois de analisar o formulário, comecei a preparar o Medusa para tentar automatizar os testes no DVWA.

Primeiro, consultei os módulos disponíveis e encontrei o `web-form`. Em seguida, executei:

```bash
medusa -M web-form -q
```

A consulta apresentou as opções de configuração do módulo:

- `FORM`: caminho do formulário.
- `FORM-DATA`: método HTTP e campos enviados na requisição.
- `DENY-SIGNAL`: mensagem utilizada para identificar uma tentativa de autenticação incorreta.
- `CUSTOM-HEADER`: cabeçalho HTTP personalizado.
- `USER-AGENT`: identificação do cliente utilizado na requisição.

Com a ajuda do próprio módulo, analisei os parâmetros necessários para configurar a tentativa de autenticação pelo formulário do DVWA.

![Opções disponíveis no módulo web-form](evidencias/10-medusa-web-form.png)

### Etapa 12 — Tentativa de autenticação web e erro HTTP 404

Após configurar os parâmetros do módulo, executei o Medusa contra o formulário Brute Force do DVWA.

Durante a execução, o servidor retornou o código HTTP `404 Not Found`. O mesmo erro apareceu novamente após um ajuste no caminho informado no parâmetro `FORM`.

O resultado mostrou que a requisição não estava sendo atendida pelo caminho esperado. Por isso, não consegui concluir o teste automatizado nem validar qualquer credencial pelo Medusa nessa etapa.

Também utilizei o `curl` para consultar as respostas HTTP da aplicação. Durante essas verificações, encontrei os seguintes códigos:

- `301 Moved Permanently`
- `302 Found`
- `200 OK`
- `404 Not Found`

As respostas mostraram que a página principal do DVWA estava acessível após os redirecionamentos, mas a tentativa automatizada pelo módulo `web-form` continuou retornando erro.

![Respostas HTTP observadas com cURL](evidencias/9-curl-respóstas.png)

![Erro HTTP 404 durante a tentativa com Medusa](evidencias/11-error404.png)

---
## Medidas de prevenção e mitigação

Com base nos testes realizados, algumas medidas podem ajudar a reduzir os riscos de ataques de força bruta e tentativas indevidas de autenticação:

- **Política de senhas:** utilizar senhas fortes, longas e exclusivas para cada conta.
- **Limitação de tentativas:** implementar limites de tentativas de autenticação e bloqueios temporários após várias falhas.
- **Monitoramento:** acompanhar registros de autenticação para identificar tentativas repetidas e acessos suspeitos.
- **Proteção dos serviços:** restringir o acesso ao SMB e FTP somente aos dispositivos e usuários autorizados.
- **Desativação de serviços desnecessários:** manter ativos apenas os serviços realmente utilizados.
- **Autenticação adicional:** utilizar autenticação multifator sempre que disponível.

Essas medidas ajudam a dificultar ataques automatizados, reduzir acessos não autorizados e melhorar a segurança dos serviços.
---
## Conclusão

Durante este projeto, trabalhei com diferentes ferramentas e serviços em um laboratório virtual, desde a identificação de portas até os testes de autenticação.

No SMB, encontrei as credenciais `msfadmin/msfadmin` utilizando o Medusa e confirmei o acesso aos compartilhamentos com o `smbclient`.

No FTP, a tentativa automatizada foi interrompida antes de sua conclusão, mas consegui validar manualmente o acesso utilizando as credenciais `ftp/password`.

Na parte web, analisei o formulário do DVWA, identifiquei seus campos, o método HTTP e os cookies utilizados pela aplicação. Também tentei automatizar os testes com o módulo `web-form` do Medusa, mas não consegui concluir essa etapa devido às respostas HTTP 404.

A prática me proporcionou contato com ferramentas de enumeração, testes de autenticação e análise de requisições HTTP, além de mostrar as dificuldades que podem surgir durante a configuração de testes automatizados.

Todos os testes foram realizados em um ambiente virtual próprio e controlado, exclusivamente para fins educacionais.
