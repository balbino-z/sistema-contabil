# Levantamento de Requisitos — Migração do Sistema Contábil (Cloud 2)

**Equipe Cloud 2:** Cauê, Pablo, Mateus, Thiago e Vinícius
**Cliente interno:** Departamento Contábil
**Sistema de origem:** https://github.com/EzzFelt/sistema-contabil (equipe Sistema Contábil 2)

> Itens marcados com **(a confirmar com o Contábil)** são propostas da consultoria. Eles só viram compromisso depois que o departamento confirmar na homologação.

## 1. Inventário técnico (o que o sistema usa)

| Componente | Origem (local / XAMPP) | Destino (nuvem) |
|---|---|---|
| Linguagem | PHP 8 | PHP 8.3 (imagem oficial `php:8.3-apache`) |
| Servidor web | Apache (XAMPP) | Apache dentro de contêiner Docker no **Render** |
| Banco de dados | MySQL local | **Aiven for MySQL 8.4** (banco gerenciado) |
| Acesso ao banco | PDO + `pdo_mysql` | PDO + `pdo_mysql` com **SSL/TLS** obrigatório |
| Front-end | Bootstrap + Bootstrap Icons via CDN | Igual (sem mudança) |
| Configuração | Variáveis de ambiente (`getenv`) | Variáveis de ambiente no painel do Render |
| Script de banco | **Não existia** | `database/01_schema.sql` e `02_seed.sql` |
| Testes | **Não existiam** | 9 testes E2E com Playwright (`tests/`) |

### Tabelas do banco (6)
`usuarios`, `empresas`, `exercicios`, `contas_contabeis`, `centros_custo`, `lancamentos`, todas ligadas por chaves estrangeiras.

## 2. Requisitos funcionais (precisam continuar funcionando)

| # | Requisito | Onde está no código | Como verificamos |
|---|---|---|---|
| RF01 | Autenticação com e-mail e senha (hash `password_verify`) | `login.php`, `src/Core/Auth.php` | Testes 1, 2 e 3 |
| RF02 | Perfis de acesso: `admin`, `contador`, `consulta` | `src/Core/Auth.php` | Teste 8 |
| RF03 | Cadastro e inativação de empresas | `empresas/` | Teste 5 |
| RF04 | Plano de contas hierárquico (sintética × analítica) | `plano_contas/` | Teste 5 |
| RF05 | Lançamentos em partidas dobradas, com estorno (sem apagar) | `lancamentos/` | Teste 6 |
| RF06 | Dashboard com totais do exercício aberto | `dashboard.php` | Teste 4 |
| RF07 | Relatórios: Balancete, DRE e Balanço Patrimonial | `relatorios/` | Teste 7 |
| RF08 | Gestão de usuários restrita ao admin | `usuarios/` | Testes 5 e 8 |

## 3. Requisitos não funcionais

| # | Requisito | Solução adotada |
|---|---|---|
| RNF01 | Acesso pela internet com criptografia | HTTPS automático do Render |
| RNF02 | Conexão segura com o banco | SSL/TLS com validação do certificado da CA do Aiven |
| RNF03 | Senhas fora do código | `DB_PASS` só no painel do Render (`sync: false` no `render.yaml`) |
| RNF04 | Ambiente reproduzível | `Dockerfile` + `render.yaml` + `docker-compose.yml` |
| RNF05 | Consistência dos dados contábeis | Chaves estrangeiras; Balanço confere Ativo = Passivo + PL |
| RNF06 | Proteção de formulários | Token CSRF já existente, mantido |
| RNF07 | Publicação contínua | Deploy automático a cada push na branch `main` |

## 4. Dados operacionais (a confirmar com o Contábil)

| Item | Proposta da consultoria |
|---|---|
| Usuários | 3 perfis de demonstração (1 admin, 1 contador, 1 consulta). Quantidade real de usuários: **a confirmar com o Contábil** |
| Horário de uso | Horário comercial, seg. a sex., 8h às 18h **(a confirmar com o Contábil)** |
| Janela de mudança | Fora do horário comercial (ex.: sexta após 18h) **(a confirmar com o Contábil)** |
| RTO (tempo máximo parado) | Proposta: até **4 horas** **(a confirmar com o Contábil)** |
| RPO (perda máxima de dados) | Proposta: até **24 horas**, com base nos backups automáticos do Aiven **(a confirmar com o Contábil)** |

## 5. Restrições e premissas

- O banco original da equipe Sistema Contábil 2 **não veio com dump de dados**. A nuvem usa uma **base de demonstração** (dados fictícios) criada por nós em `02_seed.sql`. Não houve importação de dados reais.
- Render no plano gratuito: o serviço "dorme" após 15 minutos sem acesso e o primeiro acesso pode levar cerca de 50 segundos.
- Aiven em créditos de avaliação: a continuidade do banco depende da vigência do plano.
