# Como Resolver os Problemas Identificados

## Problema 1: Acesso Admin Negado

### Sintomas
- Mensagem: "Acesso Negado - Você não tem permissão para acessar o painel administrativo"
- `is_admin: false` aparece na tela de debug

### Solução
1. Vá para o Supabase Dashboard (https://supabase.com/dashboard)
2. Selecione seu projeto
3. Vá em **SQL Editor** no menu lateral
4. Execute o script `scripts/009_make_bielythg2_admin.sql`
5. **IMPORTANTE**: Faça logout e login novamente para atualizar a sessão
6. Acesse `/admin` novamente

### Verificação
Após executar o script, você deve ver:
\`\`\`
email: bielythg2@gmail.com
is_admin: true
\`\`\`

---

## Problema 2: Criptomoedas Não Aparecem no Dashboard

### Sintomas
- Dashboard vazio ou sem saldos de criptomoedas
- Seção "Suas Criptomoedas" não mostra BTC, ETH, USDT, BRL

### Solução
1. Vá para o Supabase Dashboard
2. Vá em **SQL Editor**
3. Execute o script `scripts/011_initialize_balances_for_user.sql`
4. Recarregue a página do dashboard

### O que o script faz
- Cria saldos iniciais para:
  - **BTC**: 0.00234567 (≈ R$ 820)
  - **ETH**: 0.15678 (≈ R$ 2.351)
  - **USDT**: 1250.50 (≈ R$ 6.502)
  - **BRL**: 5430.75
- Cria transações iniciais de boas-vindas

---

## Problema 3: Nome Aparece como "Usuário" em vez do Nome Real

### Sintomas
- Header mostra "Bem-vindo, Usuário" em vez de "Bem-vindo, [Seu Nome]"
- O nome completo não foi salvo durante o cadastro

### Solução

#### Opção A: Corrigir via SQL (Recomendado)
1. Vá para o Supabase Dashboard
2. Vá em **SQL Editor**
3. Execute o script `scripts/010_fix_user_full_name.sql`
4. Faça logout e login novamente

#### Opção B: Atualizar manualmente
1. Vá para o Supabase Dashboard
2. Vá em **Table Editor** > **profiles**
3. Encontre sua linha (email: bielythg2@gmail.com)
4. Edite o campo `full_name` e adicione seu nome
5. Salve e recarregue a página

#### Opção C: Criar nova conta
Se preferir, crie uma nova conta e certifique-se de preencher o campo "Nome Completo" durante o cadastro.

---

## Ordem de Execução Recomendada

Execute os scripts nesta ordem:

1. **Primeiro**: `009_make_bielythg2_admin.sql` - Torna você admin
2. **Segundo**: `010_fix_user_full_name.sql` - Corrige o nome
3. **Terceiro**: `011_initialize_balances_for_user.sql` - Cria as criptomoedas

Após executar todos:
1. Faça **logout**
2. Faça **login** novamente
3. Acesse `/dashboard` para ver as criptomoedas
4. Acesse `/admin` para acessar o painel administrativo

---

## Como Executar Scripts SQL no Supabase

1. Acesse https://supabase.com/dashboard
2. Selecione seu projeto "projetocripto1"
3. No menu lateral, clique em **SQL Editor**
4. Clique em **New Query**
5. Copie e cole o conteúdo do script
6. Clique em **Run** (ou pressione Ctrl+Enter)
7. Verifique os resultados na parte inferior

---

## Ainda com Problemas?

Se após executar todos os scripts os problemas persistirem:

1. Verifique se os scripts foram executados com sucesso (sem erros)
2. Confirme que fez logout e login novamente
3. Limpe o cache do navegador (Ctrl+Shift+Delete)
4. Tente em uma janela anônima/privada
5. Verifique o console do navegador (F12) para erros JavaScript
