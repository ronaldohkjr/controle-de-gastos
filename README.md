# Controle de gastos

App web de controle financeiro doméstico, para usar no celular e no computador.
Uma página só (HTML, CSS e JS, sem build), hospedada no GitHub Pages, com dados no Supabase.

## Telas

- **Mês**: quanto saiu, quanto entrou e o saldo; gastos por categoria; orçamento por grupo (meta = média dos últimos 12 meses); faturas dos cartões; lançamentos por conta.
  - Compras parceladas no cartão geram as parcelas nos meses seguintes, respeitando o dia de fechamento de cada cartão.
  - Ao digitar uma descrição já usada, categoria e grupo são preenchidos sozinhos.
- **Fixas**: contas fixas com histórico de 12 meses e botão para lançar no mês.
- **Anos**: mês a mês, categorias contra o ano anterior e tabela com todos os anos.
- **Patrimônio**: evolução do patrimônio, investimentos, renda e valores a receber.
- **Busca**: procura em todos os lançamentos de todos os anos.
- **Conta**: sair, baixar backup (.json) e importar backup.

O que uma pessoa lança aparece na hora para as outras (Supabase Realtime).

## Segurança

- Nenhum dado financeiro fica neste repositório.
- A chave no `index.html` é a chave **publicável** do Supabase, feita para ficar no navegador.
- As tabelas têm RLS: só usuários logados cujo e-mail está em `fin_membros` leem ou escrevem. Sem login, o banco recusa qualquer leitura.

## Banco (Supabase)

| tabela | conteúdo |
|---|---|
| `fin_membros` | e-mails com acesso |
| `fin_lancamentos` | um registro por lançamento: `mes`, `dia`, `conta`, `descricao`, `valor`, `tipo` (`s` gasto, `e` recebimento, `c` cartão), `cat`, `sub`, `parcela`, `deb`, `grupo` |
| `fin_docs` | documentos JSON: `cfg` (categorias, contas, cartões), `fixas`, `hist`, `invest`, `renda`, `receber` |

Para liberar uma pessoa:

```sql
insert into public.fin_membros (email) values ('pessoa@exemplo.com');
```

"Saiu" do mês soma tudo que saiu das contas, incluindo o pagamento da fatura do cartão.
