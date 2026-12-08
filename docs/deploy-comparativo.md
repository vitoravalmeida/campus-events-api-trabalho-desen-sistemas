# Entrega 5 — Pesquisa Comparativa de Deploy

## 1. Introdução

O projeto **Campus Events API** consiste em uma API REST desenvolvida com Node.js, Express, TypeScript e PostgreSQL, destinada ao gerenciamento de eventos acadêmicos e inscrições de participantes.

Na Parte A da atividade, a aplicação foi publicada no **Railway**, com a API e o banco de dados PostgreSQL funcionando em serviços separados.

Para a Parte B, foi pesquisada uma alternativa de implantação utilizando **VPS (Virtual Private Server), Docker, Docker Compose e Nginx**, buscando comparar as duas abordagens em relação à arquitetura, processo de publicação, segurança, rollback, vantagens, limitações e complexidade.

## 2. Solução utilizada — Railway

O Railway é uma plataforma de hospedagem que simplifica a publicação de aplicações, oferecendo recursos para executar serviços, configurar variáveis de ambiente e integrar bancos de dados.

No Campus Events API, a arquitetura implementada utiliza:

- **API Express:** serviço responsável por receber as requisições HTTP e executar as funcionalidades do sistema.
- **PostgreSQL:** serviço destinado ao armazenamento dos eventos e inscrições.
- **GitHub:** repositório conectado ao serviço da aplicação.
- **Variáveis de ambiente:** configuração da conexão com o banco através de `DATABASE_URL` e definição do ambiente de produção.
- **HTTPS:** acesso público disponibilizado pela plataforma.

### 2.1 URL do ambiente publicado

https://campus-events-api-trabalho-ciencia-computacao-production.up.railway.app

### 2.2 Endpoints validados

| Método | Endpoint | Finalidade |
|---|---|---|
| GET | `/health` | Verificar o funcionamento da API |
| GET | `/health/deep` | Verificar a aplicação e o PostgreSQL |
| GET | `/events` | Consultar os eventos cadastrados |

Os endpoints foram testados após a publicação, confirmando o funcionamento da aplicação e a comunicação com o banco de dados.

### 2.3 Possibilidade de rollback

O Railway oferece mecanismos para restaurar implantações anteriores. Conforme sua documentação oficial, o processo de rollback pode restaurar tanto a imagem da aplicação quanto as variáveis personalizadas associadas à implantação selecionada.

Entretanto, alterações já realizadas no banco de dados, como migrations incompatíveis, devem ser analisadas separadamente.

## 3. Alternativa pesquisada — VPS com Docker e Nginx

### 3.1 Arquitetura geral

Uma VPS é um servidor virtual que disponibiliza recursos computacionais para execução de aplicações. Diferentemente do Railway, a equipe seria responsável por configurar o sistema operacional, instalar os serviços e administrar a infraestrutura.

Para o Campus Events API, seria possível utilizar a seguinte arquitetura:

```text
             Internet
                |
                v
          HTTPS (porta 443)
                |
                v
              Nginx
          Proxy reverso
                |
                v
         Container Docker
        Campus Events API
        Node.js + Express
                |
                v
        Rede interna Docker
                |
                v
         Container Docker
           PostgreSQL
                |
                v
        Volume persistente
```

O **Nginx** atuaria como proxy reverso, recebendo as requisições externas e encaminhando-as para a API.

O **Docker** executaria a aplicação e o PostgreSQL em containers isolados, enquanto o **Docker Compose** permitiria configurar e gerenciar esses serviços em conjunto.

O banco de dados permaneceria acessível pela rede interna, sem necessidade de expor publicamente a porta do PostgreSQL.

### 3.2 Ferramentas e serviços envolvidos

| Ferramenta | Finalidade |
|---|---|
| VPS Linux | Hospedagem e execução dos serviços |
| Docker | Execução da API e do banco em containers |
| Docker Compose | Gerenciamento dos serviços, redes e volumes |
| Nginx | Proxy reverso e encaminhamento das requisições |
| Node.js e Express | Execução da API |
| PostgreSQL | Persistência de dados |
| GitHub | Versionamento do código-fonte |
| GitHub Actions | Possível automação da implantação |
| Certificado TLS | Proteção da comunicação HTTPS |

### 3.3 Onde a API e o banco seriam executados

A API e o PostgreSQL poderiam ser executados na mesma VPS, mas em containers separados.

O container da API receberia as requisições encaminhadas pelo Nginx e se comunicaria com o PostgreSQL através de uma rede interna do Docker.

O banco utilizaria um volume persistente para impedir a perda dos dados quando seu container fosse recriado.

Em aplicações maiores, também seria possível executar o PostgreSQL em outro servidor ou utilizar um banco gerenciado.

### 3.4 Processo de build e deploy

O processo de implantação poderia seguir estas etapas:

1. Contratar uma VPS com sistema operacional Linux.
2. Instalar Docker, Docker Compose e Nginx.
3. Configurar as regras de firewall, o domínio e o certificado HTTPS.
4. Clonar o repositório do Campus Events API.
5. Configurar as variáveis de ambiente de produção.
6. Criar um arquivo Docker Compose específico para a VPS.
7. Construir a imagem da aplicação utilizando o Dockerfile.
8. Executar os containers da API e do PostgreSQL.
9. Configurar o Nginx para encaminhar as requisições à API.
10. Validar o funcionamento através dos endpoints de health check.

Exemplo de comandos para o deploy:

```bash
docker compose -f compose.prod.yml build

docker compose -f compose.prod.yml up -d

docker compose -f compose.prod.yml ps
```

O arquivo `compose.prod.yml` seria criado especificamente para o ambiente de produção. Ele não corresponde ao `docker-compose.yml` atual do projeto, utilizado para desenvolvimento e testes.

O Docker Compose permite atualizar os serviços e recriar seus containers quando ocorre uma alteração na imagem ou na configuração.

### 3.5 Variáveis de ambiente e secrets

Na VPS, as configurações necessárias poderiam ser fornecidas através de variáveis de ambiente, como:

```env
PORT=3001
DATABASE_URL=postgres://usuario:senha@postgres:5432/campus_events
NODE_ENV=production
```

O endereço apresentado é apenas um exemplo de configuração, não uma credencial real.

As informações sensíveis não deveriam ser armazenadas no repositório GitHub.

Uma alternativa seria utilizar o recurso **Docker Compose Secrets**, que permite disponibilizar dados confidenciais aos containers através de arquivos específicos.

Entretanto, como o Campus Events API atualmente recebe `DATABASE_URL` por variável de ambiente, a utilização de secrets em arquivos exigiria uma adaptação da configuração ou um mecanismo seguro de injeção dessa variável.

Também seria necessário controlar o acesso ao servidor, proteger os arquivos de configuração e manter atualizações de segurança.

### 3.6 Possibilidade de rollback

O rollback consiste em restaurar uma versão anterior da aplicação após uma atualização que tenha provocado falhas.

Em uma VPS com Docker, essa operação poderia ser realizada utilizando imagens versionadas.

Por exemplo:

```yaml
services:
  api:
    image: ghcr.io/organizacao/campus-events-api:v1.0.0
```

Caso uma nova versão apresentasse problemas, seria possível alterar a referência para uma imagem anterior e executar novamente:

```bash
docker compose -f compose.prod.yml up -d
```

Para isso, seria necessário manter as imagens antigas disponíveis em um registro e documentar as versões utilizadas.

Diferentemente do Railway, essa abordagem exige que a própria equipe configure e administre o processo de recuperação.

Também é importante destacar que restaurar uma versão anterior da aplicação não reverte automaticamente as alterações realizadas no banco de dados. Migrations incompatíveis poderiam exigir procedimentos adicionais e recuperação de backups.

### 3.7 Vantagens

- Maior controle sobre a infraestrutura e o sistema operacional.
- Possibilidade de personalizar a configuração dos serviços.
- Flexibilidade para escolher ferramentas de monitoramento, segurança e automação.
- Reaproveitamento do Dockerfile já existente no projeto.
- Possibilidade de executar vários serviços em um único servidor.
- Maior aprendizado sobre administração de servidores e infraestrutura.

### 3.8 Limitações

- Maior complexidade inicial de configuração.
- Necessidade de administrar atualizações e segurança do servidor.
- Responsabilidade pela configuração do Nginx e dos certificados HTTPS.
- Necessidade de implementar rotinas de backup e monitoramento.
- Rollback dependente de procedimentos configurados pela equipe.
- Risco de indisponibilidade caso a VPS apresente falhas.
- Custos de hospedagem e administração, que variam conforme o provedor e os recursos utilizados.

## 4. Comparação entre as estratégias

| Critério | Railway | VPS + Docker + Nginx |
|---|---|---|
| Hospedagem | Plataforma gerenciada | Servidor administrado pela equipe |
| API | Serviço no Railway | Container Docker |
| Banco de dados | PostgreSQL no Railway | PostgreSQL em container ou servidor separado |
| Build | Integrado à plataforma | Configurado pela equipe |
| Deploy | Simplificado pela plataforma | Executado manualmente ou automatizado |
| Variáveis de ambiente | Configuradas no Railway | Configuradas na VPS |
| Secrets | Gerenciados por variáveis da plataforma | Arquivos protegidos ou Docker Secrets |
| HTTPS | Disponibilizado pela plataforma | Configurado com Nginx e certificado TLS |
| Rollback | Recurso de restauração de deployments | Imagens versionadas e procedimentos próprios |
| Controle do servidor | Limitado | Elevado |
| Manutenção | Menor responsabilidade operacional | Maior responsabilidade operacional |
| Complexidade | Baixa | Média a alta |

## 5. Conclusão

A comparação demonstra que ambas as estratégias permitem hospedar o Campus Events API, mas apresentam diferenças importantes em relação à complexidade e ao controle da infraestrutura.

O **Railway** mostrou-se adequado ao projeto por permitir a publicação da API e do PostgreSQL com configuração relativamente simples. Dessa forma, foi possível concentrar os esforços no desenvolvimento das funcionalidades, na integração contínua e na realização dos testes.

A alternativa com **VPS, Docker e Nginx** oferece maior liberdade de configuração e controle do ambiente. Entretanto, exige conhecimentos adicionais de administração de servidores, redes, segurança, monitoramento e recuperação de falhas.

Considerando o escopo acadêmico do Campus Events API, a utilização do Railway foi uma escolha adequada, pois atendeu aos requisitos de publicação e validação com menor complexidade operacional.

A solução com VPS foi analisada como alternativa técnica, não tendo sido implementada nesta atividade.

## 6. Evidências do deploy

As imagens a seguir apresentam evidências do ambiente publicado e dos testes realizados após a implantação.

### 6.1 Deploy bem-sucedido no Railway

![Deploy ativo no Railway](images/api-ativada.jpeg)

### 6.2 PostgreSQL em produção

![PostgreSQL online no Railway](images/postgres-ativado.jpeg)

### 6.3 Validação do endpoint GET /health

![Resposta do endpoint health](images/heath.jpeg)

### 6.4 Validação do endpoint GET /health/deep

![Resposta do endpoint health deep](images/deep.jpeg)

### 6.5 Validação do endpoint GET /events

![Resposta do endpoint events](images/event.jpeg)

## 7. Referências

DOCKER. **Use Compose in production**. Docker Docs. Disponível em: https://docs.docker.com/compose/how-tos/production/. Acesso em: 1 dez. 2026.

DOCKER. **Manage secrets securely in Docker Compose**. Docker Docs. Disponível em: https://docs.docker.com/compose/how-tos/use-secrets. Acesso em: 1 dez. 2026.

DOCKER. **Set environment variables within your container's environment**. Docker Docs. Disponível em: https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/. Acesso em: 1 dez. 2026.

DOCKER. **docker compose up**. Docker Docs. Disponível em: https://docs.docker.com/reference/cli/docker/compose/up. Acesso em: 1 dez. 2026.

NGINX. **NGINX Reverse Proxy**. NGINX Documentation. Disponível em: https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/. Acesso em: 1 dez. 2026.

RAILWAY. **Deployment Actions**. Railway Docs. Disponível em: https://docs.railway.com/deployments/deployment-actions. Acesso em: 1 dez. 2026.

RAILWAY. **PostgreSQL**. Railway Docs. Disponível em: https://docs.railway.com/databases/postgresql. Acesso em: 1 dez. 2026.