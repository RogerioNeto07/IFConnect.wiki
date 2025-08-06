# IFConnect

## Visão Geral do Sistema

O sistema **IFConnect** consiste em uma plataforma de chat para comunicação entre usuários com vínculo ao IFRN. O intuito é facilitar essa comunicação, permitindo que os usuários consigam interagir de forma ágil e centralizada.

## Requisitos Funcionais

**RF001**: Login via SUAP  
História: Como usuário, quero usar a plataforma sem precisar me cadastrar, apenas fazendo login com minha matrícula e senha do SUAP.  
Critério de aceitação: Usuários devem conseguir autenticar-se pelo SUAP.

**RF002**: Pesquisa por contatos  
História: Como usuário, quero poder encontrar facilmente outros usuários vinculados.  
Critério de aceitação: Usuários devem conseguir pesquisar por nome, função e matrícula.

**RF003**: Envio de mensagens de texto  
História: Como usuário, quero enviar e receber mensagens diretas e em grupo.  
Critério de aceitação: Comunicação entre usuários habilitada.

**RF004**: Envio e recebimento de áudios  
História: Quero facilitar a comunicação usando mensagens de voz.  
Critério de aceitação: Envio de áudio com reprodutor embutido.

**RF005**: Envio e recebimento de imagens  
História: Como usuário, quero compartilhar imagens na conversa.  
Critério de aceitação: Imagens com visualização embutida.

**RF006**: Visualização de horários de disponibilidade dos servidores  
História: Quero saber os horários de atendimento para melhor contato.  
Critério de aceitação: Tabela visível com horários definidos pelos servidores.

**RF007**: Recebimento de notificações  
História: Quero ser notificado quando receber novas mensagens.  
Critério de aceitação: Sistema de notificação funcional com marcação como lida.

**RF008**: Favoritar contatos  
História: Quero salvar contatos favoritos para acesso rápido.  
Critério de aceitação: Lista de favoritos disponível.

## Visão Funcional
<img width="1011" height="521" alt="Visão Funcional IFConnect drawio (1)" src="https://github.com/user-attachments/assets/a53e8ba4-aa00-4a3c-9c9e-868d446487ab" />


## Requisitos Não Funcionais

**RNF001**: Todas as ações do sistema devem ser registradas para auditoria.  
Categoria: Auditoria / Segurança  
Importância: Obrigatório

## Auditoria do Sistema

A auditoria do sistema registra ações sensíveis e relevantes dos usuários.

### Eventos Auditados

- **CRUD Event**: Registra criação, atualização e exclusão de objetos.
- **Login Event**: Registra logins com data/hora, IP e dispositivo.
- **Contato entre usuários**: Armazena pares que interagiram, com datas da primeira e última mensagem.

### Armazenamento

- **crud_event**: Ações em objetos.
- **login_event**: Acessos realizados.
- **contato_usuario**: Relacionamentos entre usuários.

### Finalidade

- Rastrear ações críticas  
- Detectar comportamentos anômalos  
- Garantir transparência e segurança  

## Processo de Desenvolvimento (Modelo Ágil)

### Planejamento

- Definição dos objetivos e escopo do MVP

### Análise de Requisitos

- Levantamento e validação de requisitos funcionais e não funcionais

### Design

- Arquitetura do sistema
- Tecnologias
- Diagramas de caso de uso e modelo lógico

### Implementação

- Desenvolvimento incremental por serviços
- Controle de versão com GitLab
- Testes contínuos

### Testes

- Testes unitários, de componentes e de sistema
- Detecção de bugs

### Manutenção

- Correções de bugs
- Coleta e aplicação de feedback

## Arquitetura do Sistema

Utiliza **Arquitetura de Microserviços**, com benefícios como:

- Escalabilidade independente  
- Tolerância a falhas  
- Flexibilidade tecnológica  
- Agilidade no desenvolvimento  

## Arquitetura C4

🔗 [Acessar diagrama no Google Drive](https://drive.google.com/file/d/1LsS3e0Ak-pB3eMRIiORnVkDgFszVO_2G/view?usp=sharing)

## Diagrama de Casos de Uso

![Diagrama de casos de uso](https://github.com/user-attachments/assets/cef48dad-b8c8-48a0-b751-ef2fa94957c6)

## Serviços do Sistema

### Serviço de Usuários

Este serviço gerencia autenticação e perfis.

- **Entradas**: Login (matrícula e senha do SUAP), atualização de perfil  
- **Saídas**: Dados autenticados em JSON, token JWT, mensagens de erro JSON

### Serviço de Chat

Gerencia criação de conversas, envio de mensagens e histórico.

- **Entradas**: Criar conversa, enviar mensagem, recuperar histórico  
- **Saídas**: ID da conversa, mensagens detalhadas, histórico paginado

### Serviço de Notificações

Responsável por notificar os usuários.

- **Entradas**: Enviar notificação, marcar como lida, buscar não lidas  
- **Saídas**: Confirmações e notificações em formato JSON

## Manual do Ambiente

### Preparação do Ambiente

Utilize **Docker e Docker Compose** para configurar rapidamente.

```bash
git clone https://gitlab.com/ifconnect/ifconnect.git
cd ifconnect
docker-compose up --build -d
```

### Ferramentas para Administração do Banco de Dados

- **PostgreSQL** via container Docker
- Recomendada: **pgAdmin**
- As credenciais e endereço do serviço estão no `docker-compose.yml`

---

**Repositório do Projeto**:  
https://gitlab.com/ifconnect
