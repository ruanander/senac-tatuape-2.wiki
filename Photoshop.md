# Administração de Usuários, Grupos, Compartilhamentos, Scripts, Pasta Base, GPO e IIS

## Unidade Organizacional (OU)

### Criar OU

Usuários e Computadores do Active Directory → Domínio → Novo → Unidade Organizacional → Definir nome (TI, RH, Financeiro, Projetos)

---

## Usuários

### Criar Usuário

OU → Novo → Usuário → Nome → Sobrenome → Logon → Senha → Concluir

### Opções da Conta

- Usuário deve alterar senha no próximo logon
- Usuário não pode alterar senha
- Senha nunca expira
- Conta desativada

---

## Grupos

### Criar Grupo

OU → Novo → Grupo

Tipo:
- Segurança
- Distribuição

Escopo:
- Domínio Local
- Global
- Universal

Recomendado:
- Segurança
- Global

### Adicionar Usuários ao Grupo

Grupo → Propriedades → Membros → Adicionar

Exemplo:

```text
geo;gabr
```

Verificar nomes → OK

---

## Compartilhamento de Pastas

### Compartilhamento Simples

Pasta → Botão Direito → Conceder acesso a → Pessoas específicas → Todos → Leitura/Gravação → Compartilhar

### Compartilhamento Avançado

Pasta → Propriedades → Compartilhamento → Compartilhamento Avançado

Marcar:

```text
Compartilhar esta pasta
```

Permissões:

Remover:

```text
Todos
```

Adicionar:

```text
Usuários do domínio
```

Permissão:

```text
Alteração
```

### Segurança (NTFS)

Propriedades → Segurança → Avançadas

Desabilitar Herança

Adicionar:

```text
Usuários do domínio
```

Permissão:

```text
Modificar
```

### Testar Compartilhamento

```cmd
\\SERVIDOR
```

ou

```cmd
\\IP_DO_SERVIDOR
```

---

## Script de Logon

### Local do Script

```text
C:\Windows\SYSVOL\sysvol\DOMINIO\scripts
```

### Mapear Unidade de Rede

```cmd
net use P: \\SERVIDOR\PASTA
```

Persistente:

```cmd
net use P: \\SERVIDOR\PASTA /persistent:yes
```

Remover:

```cmd
net use P: /delete
```

### Abrir Programa

```cmd
start "C:\Program Files\Google\Chrome\Application\chrome.exe"
```

### Abrir Site

```cmd
start https://www.google.com
```

### Exemplo Completo

```cmd
net use P: \\SRV-ARQUIVOS\Projetos
start "C:\Program Files\Google\Chrome\Application\chrome.exe"
start https://www.google.com
```

Salvar como:

```text
logon.cmd
```

ou

```text
logon.bat
```

### Vincular ao Usuário

Usuário → Propriedades → Perfil

```text
Script de logon: logon.cmd
```

---

## Enumeração Baseada em Acesso

Gerenciador do Servidor → Serviços de Arquivo e Armazenamento → Compartilhamentos → Propriedades → Configurações

Ativar:

```text
Habilitar enumeração baseada em acesso
```

Resultado:

- Usuário vê apenas pastas permitidas

---

## Pasta Base (Home Folder)

### Criar Pasta

```text
HOME
```

### Compartilhar Pasta

Nome:

```text
home$
```

### Permissões de Compartilhamento

Adicionar:

```text
Usuários do domínio
```

Permissão:

```text
Alteração
```

### Permissões NTFS

Segurança → Avançadas → Desabilitar Herança

Remover permissões herdadas

Adicionar:

```text
Usuários
```

Aplicável a:

```text
Esta pasta somente
```

Permissão:

```text
Modificar
```

### Vincular ao Usuário

Usuário → Propriedades → Perfil

Unidade:

```text
H:
```

Caminho:

```text
\\SERVIDOR\home$\%USERNAME%
```

Resultado:

- Pasta criada automaticamente
- Usuário acessa apenas sua pasta

---

## GPO (Group Policy)

### Atualizar GPO

```cmd
gpupdate /force
```

### Ocultar Disco C

Configuração do Usuário → Políticas → Modelos Administrativos → Componentes do Windows → Explorador de Arquivos

Habilitar:

```text
Ocultar estas unidades específicas em Meu Computador
```

Selecionar:

```text
Restringir unidade C
```

### Bloquear Disco C

Habilitar:

```text
Impedir acesso a unidades do Meu Computador
```

### Bloquear CMD

Configuração do Usuário → Modelos Administrativos → Sistema

Habilitar:

```text
Impedir acesso ao Prompt de Comando
```

### Bloquear PowerShell

Habilitar:

```text
Não executar aplicativos especificados do Windows
```

Adicionar:

```text
powershell.exe
powershell_ise.exe
pwsh.exe
```

---

## IIS (Internet Information Services)

### Instalar IIS

Gerenciador do Servidor → Gerenciar → Adicionar Funções e Recursos → Servidor Web (IIS)

### Testar IIS

```text
http://IP_DO_SERVIDOR
```

Exemplo:

```text
http://192.168.32.10
```

### Pasta Padrão do Site

```text
C:\inetpub\wwwroot
```

### Publicar Site

Copiar para:

```text
C:\inetpub\wwwroot
```

Arquivos:

```text
index.html
css
js
imagens
```

### Criar Zona DNS

DNS → Zona de Pesquisa Direta → Nova Zona

Nome:

```text
janelinha.tec
```

### Criar Registro A

Nome:

```text
www
```

IP:

```text
192.168.32.10
```

### Testar DNS

```cmd
ping www.janelinha.tec
```

### Hospedar Segundo Site

Criar pasta:

```text
C:\inetpub\Tabuadinha
```

Adicionar Site:

IIS → Sites → Adicionar Site

Nome:

```text
Tabuadinha
```

Caminho:

```text
C:\inetpub\Tabuadinha
```

Hostname:

```text
www.tabuadinha.tec
```

### DNS do Segundo Site

Zona:

```text
tabuadinha.tec
```

Host:

```text
www
```

IP:

```text
192.168.32.10
```

### Teste

```text
http://www.tabuadinha.tec
```

---

## Resumo

- OU → Organização
- Usuários → Pessoas
- Grupos → Equipes
- Compartilhamento → Acesso pela rede
- NTFS → Controle de permissões
- Script de Logon → Automação
- Pasta Base → Armazenamento pessoal
- GPO → Regras corporativas
- IIS → Servidor Web
- DNS → Nome amigável
- Active Directory → Centralização da rede