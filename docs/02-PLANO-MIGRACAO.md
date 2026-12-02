# Plano de Migração — Sistema Contábil para a Nuvem (Cloud 2)

**Estratégia:** *Replatform* (lift-and-reshape). A aplicação PHP sai do XAMPP local e vai para um contêiner Docker no Render; o MySQL vai para um banco gerenciado no Aiven. O código foi mantido, com ajustes pontuais.

## 1. Arquitetura

```
 ANTES (local)                         DEPOIS (nuvem)

 Navegador                              Navegador do usuário
    │ http://localhost                     │ HTTPS
    ▼                                      ▼
 ┌──────────────┐               ┌──────────────────────────────┐
 │ XAMPP        │               │ Render — Web Service Docker  │
 │ Apache + PHP │               │ PHP 8.3 + Apache             │
 │ MySQL local  │               └──────────────┬───────────────┘
 └──────────────┘                              │ TLS/SSL (porta 14611)
                                               ▼
                                ┌──────────────────────────────┐
                                │ Aiven for MySQL 8.4 (DBaaS)  │
                                │ backups automáticos          │
                                └──────────────────────────────┘
                     GitHub (branch main) ──push──▶ deploy automático no Render
```

## 2. Cronograma executado

| Etapa | Atividade | Data | Status |
|---|---|---|---|
| 1 | Análise do repositório original e levantamento de requisitos | 28/10/2026 a 21/11/2026 | Concluída |
| 2 | Criação do schema (`01_schema.sql`) e dados de demonstração (`02_seed.sql`) | 22/11/2026 | Concluída |
| 3 | Empacotamento em Docker + `docker-compose` para rodar local | 22/11/2026 | Concluída |
| 4 | Criação do banco no Aiven e suporte a SSL no PDO | 22/11/2026 | Concluída |
| 5 | Publicação no Render (`render.yaml`) e inicialização automática do banco | 22/11/2026 | Concluída |
| 6 | Correções: exercício fixo `id=2`, erro 500 sem login | 22/11/2026 | Concluída |
| 7 | Testes automatizados Playwright (local e nuvem) | 22/11/2026 e 01/12/2026 | Concluída (9/9, com correção do erro 500 por perfil) |
| 8 | Documentação: requisitos, plano, homologação, termo de aceite | 01/12/2026 | Concluída |
| 9 | Homologação pelo Departamento Contábil | A agendar | **Pendente** |
| 10 | Assinatura do termo de aceite | Após a homologação | **Pendente** |

Datas das etapas 2 a 6 conferem com o histórico de commits do repositório.

## 3. Janela de mudança (proposta)

- **Quando:** fora do horário comercial, ex.: sexta-feira a partir das 18h **(a confirmar com o Contábil)**.
- **Duração prevista:** até 2 horas.
- **Comunicação:** avisar os usuários com 48h de antecedência; confirmar o fim da janela por e-mail/Teams.

## 4. Procedimento de retorno — rollback (proposta)

> Este procedimento é uma **proposta**. Ele não foi executado em produção.

**Quando acionar:** falha de login, relatórios com valores divergentes, ou indisponibilidade acima do RTO acordado.

1. **Aplicação:** no painel do Render, abrir *Deploys* e usar **Rollback** para o último deploy estável (o Render guarda as versões anteriores). Alternativa: `git revert` do commit com problema e push na `main`.
2. **Banco:** restaurar o backup automático do Aiven para o ponto anterior à mudança (ou um *fork* do serviço nesse ponto) e apontar `DB_HOST` para ele.
3. **Retorno total:** se a nuvem estiver indisponível, voltar a usar o ambiente local (XAMPP) com o último dump exportado.
4. **Depois do rollback:** registrar o incidente no formulário de homologação, corrigir e repetir os testes antes de nova tentativa.

## 5. Riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| Render gratuito "dorme" sem uso | Primeiro acesso lento (~50 s) | Abrir o sistema antes do uso; plano pago remove o sono |
| Fim dos créditos do Aiven | Banco desligado | Contratar plano ou migrar o dump para outro MySQL |
| Senha do banco exposta | Acesso indevido aos dados | Senha só em variável de ambiente; nunca no Git |
| Divergência nos relatórios | Erro contábil | Teste 7 confere DRE e igualdade patrimonial |
