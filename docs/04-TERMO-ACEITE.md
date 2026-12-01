# Termo de Aceite — Migração do Sistema Contábil para a Nuvem

> **Situação: NÃO ASSINADO.** Este termo só deve ser assinado depois da homologação (`docs/03-HOMOLOGACAO.md`) aprovada pelo Departamento Contábil.

**Contratante:** Departamento Contábil
**Contratada:** Equipe Cloud 2 — Cauê, Pablo, Mateus, Thiago e Vinícius
**Objeto:** Migração do Sistema Contábil (PHP + MySQL) para ambiente em nuvem.

## Itens entregues

1. Aplicação publicada em https://sistema-contabil-1b7w.onrender.com (Render, Docker, PHP 8.3 + Apache, HTTPS).
2. Banco de dados gerenciado Aiven for MySQL 8.4 com conexão SSL.
3. Código adaptado no repositório `balbino-z/sistema-contabil` (Dockerfile, render.yaml, scripts SQL, suporte a SSL, correções).
4. Testes automatizados Playwright: 8 de 8 aprovados localmente e na nuvem.
5. Documentação: requisitos, plano de migração com rollback, formulário de homologação e `ENTREGA.md`.

## Limitações conhecidas

- O plano gratuito do Render pode levar cerca de 50 segundos para responder após um período sem uso.
- A continuidade do banco depende da vigência do plano contratado no Aiven.
- A base atual é de demonstração; não houve importação de dados reais.

## Declaração

O Departamento Contábil declara que conferiu as operações descritas no formulário de homologação e aceita a entrega acima.

| | Nome | Assinatura | Data |
|---|---|---|---|
| Responsável Contábil | | | |
| Diretor Geral | Paulo | | |
| Consultoria Cloud 2 | | | |
