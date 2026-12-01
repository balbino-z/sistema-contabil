# Formulário de Homologação — Departamento Contábil

**Sistema:** Sistema Contábil na Nuvem
**Endereço:** https://sistema-contabil-1b7w.onrender.com
**Consultoria:** Equipe Cloud 2 (Cauê, Pablo, Mateus, Thiago e Vinícius)
**Responsável pelo cliente:** ________________________________  **Data:** ____/____/______

> Os testes técnicos automatizados (8/8 aprovados) estão em `ENTREGA.md`. Este formulário é para o **usuário do Contábil** conferir as operações do dia a dia.
> Se algo falhar: registrar na tabela de ocorrências, a consultoria corrige e o item é testado de novo.

## Roteiro de conferência

| # | Operação | Perfil | Resultado esperado | OK / Falha | Observação |
|---|---|---|---|---|---|
| H01 | Abrir o endereço e fazer login | contador | Abre o Dashboard | | |
| H02 | Tentar login com senha errada | — | Mensagem de erro, sem acesso | | |
| H03 | Conferir empresas cadastradas | contador | Lista com CNPJ e regime | | |
| H04 | Conferir plano de contas | contador | Contas sintéticas e analíticas | | |
| H05 | Incluir um lançamento (débito e crédito) | contador | Lançamento aparece na lista | | |
| H06 | Estornar o lançamento do H05 | contador | Status "cancelado", não some | | |
| H07 | Emitir Balancete | contador | Total de débitos = total de créditos | | |
| H08 | Emitir DRE | contador | Lucro líquido de R$ 13.300,00 (base demo) | | |
| H09 | Emitir Balanço Patrimonial | contador | Ativo = Passivo + PL | | |
| H10 | Entrar com perfil consulta | consulta | Não vê "Usuários" nem botão de lançar | | |
| H11 | Gerenciar usuários | admin | Lista e edição de usuários | | |
| H12 | Sair do sistema e tentar voltar | — | Volta para a tela de login | | |

## Ocorrências

| # | Data | Item | Descrição do problema | Correção aplicada | Reteste OK? |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |

## Resultado

- [ ] Aprovado sem ressalvas
- [ ] Aprovado com ressalvas (descrever acima)
- [ ] Reprovado

Assinatura do responsável (Contábil): ______________________________
