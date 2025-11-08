# Como Acessar o Painel Administrativo

## Passo 1: Criar uma Conta
1. Acesse a aplicação e crie uma conta normalmente em `/auth/signup`
2. Confirme seu email (o sistema simula a confirmação automaticamente)
3. Faça login com suas credenciais

## Passo 2: Tornar-se Administrador
Você precisa executar um script SQL para tornar sua conta administrador:

1. Vá até a seção de **Scripts** no v0
2. Execute o script `008_set_first_admin.sql`
3. **IMPORTANTE**: Edite o script e substitua `'seu-email@exemplo.com'` pelo email que você usou no cadastro
4. Execute o script

Exemplo:
\`\`\`sql
UPDATE profiles 
SET is_admin = true 
WHERE email = 'meuemail@exemplo.com';
\`\`\`

## Passo 3: Acessar o Painel Admin
1. Faça logout e login novamente (para atualizar a sessão)
2. Acesse `/admin` no navegador
3. Você verá o dashboard administrativo completo

## Funcionalidades do Painel Admin

### Dashboard (`/admin`)
- Visão geral de estatísticas do sistema
- Total de usuários, transações e volume
- Métricas de saques pendentes

### Gerenciamento de Usuários (`/admin/users`)
- Visualizar todos os usuários cadastrados
- Editar saldos de qualquer usuário
- Bloquear/desbloquear contas
- Ver detalhes de cada usuário

### Transações (`/admin/transactions`)
- Visualizar todas as transações do sistema
- Filtrar por tipo (depósito, saque, bônus)
- Ver histórico completo

### Solicitações de Saque (`/admin/withdrawals`)
- Ver todos os pedidos de saque
- Aprovar ou rejeitar saques
- Ver status das taxas de ativação

### Estrutura da Pirâmide (`/admin/pyramid`)
- Visualizar toda a rede de indicações
- Ver top recrutadores
- Analisar a estrutura da pirâmide

## Segurança
O sistema usa Row Level Security (RLS) do Supabase para garantir que apenas usuários com `is_admin = true` possam acessar as rotas e dados administrativos.
