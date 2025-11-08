# Conta de Teste - CryptoBR

## Credenciais da Conta de Teste

**Email:** `teste@cryptobr.com`  
**Senha:** `Teste123!`

## Como Criar a Conta de Teste

### Opção 1: Script Completo (Recomendado)

Execute o arquivo `scripts/create-test-account.sql` no SQL Editor do Supabase.

Este script irá:
- ✅ Criar o usuário no sistema de autenticação
- ✅ Criar o perfil com `is_test_account = TRUE`
- ✅ Gerar código de indicação automaticamente
- ✅ Adicionar saldo inicial de R$ 1.000,00 para testes

### Opção 2: Script Simplificado

Se o script completo não funcionar (por permissões no auth.users):

1. **Crie a conta manualmente** no app em `/auth/register`:
   - Email: `teste@cryptobr.com`
   - Senha: `Teste123!`

2. **Execute o script** `scripts/create-simple-test-account.sql` no Supabase

### Opção 3: Manualmente pelo Dashboard

1. Vá em **Table Editor** → **profiles**
2. Encontre o usuário com email `teste@cryptobr.com`
3. Edite e mude:
   - `is_test_account`: `true`
   - `balance`: `1000.00`

## Características da Conta de Teste

Quando logado com esta conta, todas as taxas são **R$ 1,00**:

- ✅ Taxa de ativação: **R$ 1,00** (ao invés de R$ 50,00)
- ✅ Taxa de saque: **R$ 1,00** (ao invés de 5% do valor)
- ✅ Saldo inicial: **R$ 1.000,00** para testes
- ✅ Banner amarelo indicando "CONTA DE TESTE"

## Verificar se Está Funcionando

Após criar a conta, execute no SQL Editor:

\`\`\`sql
SELECT email, is_test_account, balance, referral_code
FROM profiles
WHERE email = 'teste@cryptobr.com';
\`\`\`

Deve retornar:
- `is_test_account`: **true**
- `balance`: **1000.00**

## Login

Acesse a aplicação e faça login com:
- Email: `teste@cryptobr.com`
- Senha: `Teste123!`

Você verá um banner amarelo indicando que é uma conta de teste.
