# Como Criar e Usar a Conta de Teste

## Método 1: Script SQL Completo (Recomendado)

Execute o arquivo `scripts/create-confirmed-test-account.sql` no SQL Editor do Supabase.

Este script cria:
- ✅ Usuário no auth.users com email JÁ CONFIRMADO
- ✅ Perfil com is_test_account = TRUE
- ✅ Saldo inicial de R$ 1.000,00
- ✅ KYC já aprovado
- ✅ Código de indicação gerado automaticamente

**Credenciais:**
- Email: `teste@cryptobr.com`
- Senha: `Teste123!`

## Método 2: Criar Manualmente (Se o Script Não Funcionar)

### Passo 1: Registrar pela aplicação
1. Acesse a página de registro da aplicação
2. Use o email: `teste@cryptobr.com`
3. Use a senha: `Teste123!`
4. Complete o registro

### Passo 2: Confirmar email manualmente no Supabase
\`\`\`sql
UPDATE auth.users 
SET email_confirmed_at = NOW()
WHERE email = 'teste@cryptobr.com';
\`\`\`

### Passo 3: Marcar como conta de teste
\`\`\`sql
UPDATE profiles 
SET 
  is_test_account = TRUE,
  balance = 1000.00,
  kyc_status = 'approved',
  kyc_verified_at = NOW()
WHERE email = 'teste@cryptobr.com';
\`\`\`

## Verificar se Funcionou

\`\`\`sql
SELECT 
  p.email,
  p.balance,
  p.is_test_account,
  p.kyc_status,
  u.email_confirmed_at
FROM profiles p
JOIN auth.users u ON u.id = p.id
WHERE p.email = 'teste@cryptobr.com';
\`\`\`

Deve retornar:
- email: teste@cryptobr.com
- balance: 1000.00
- is_test_account: true
- kyc_status: approved
- email_confirmed_at: (data/hora atual)

## Características da Conta de Teste

- 💰 Saldo inicial: R$ 1.000,00
- 💵 Taxa de ativação: R$ 1,00 (ao invés de R$ 50,00)
- 💵 Taxa de saque: R$ 1,00 (ao invés de 5% do valor)
- ✅ KYC já aprovado
- ✅ Email já confirmado
- ✅ Pronta para testar saques e depósitos

## Problemas Comuns

### "Email já existe"
Se o email já foi usado, você pode:
1. Deletar o usuário existente:
\`\`\`sql
DELETE FROM profiles WHERE email = 'teste@cryptobr.com';
DELETE FROM auth.users WHERE email = 'teste@cryptobr.com';
\`\`\`
2. Executar o script novamente

### "Taxas ainda aparecem cheias"
1. Faça logout
2. Faça login novamente com teste@cryptobr.com
3. Limpe o cache do navegador (Ctrl+Shift+Delete)
4. Verifique no console do navegador (F12) se aparece "[v0] Test Account: true"
\`\`\`
</parameter>
