# Contas de Teste - Guia do Administrador

## Como Criar uma Conta de Teste

Contas de teste têm todas as taxas fixadas em **R$ 1,00** para facilitar testes do fluxo completo de saques.

### Método 1: Via SQL (Recomendado)

Execute o seguinte comando SQL no Supabase:

\`\`\`sql
-- Atualizar uma conta existente para conta de teste
UPDATE profiles 
SET is_test_account = TRUE 
WHERE email = 'email@teste.com';

-- Ou criar uma nova conta de teste diretamente
INSERT INTO profiles (id, email, full_name, is_test_account, kyc_status)
VALUES (
  'uuid-aqui',
  'teste@cryptobr.com',
  'Conta de Teste',
  TRUE,
  'approved'
);
\`\`\`

### Método 2: Via Painel Admin (Futuro)

_Em desenvolvimento: Interface administrativa para gerenciar contas de teste_

## Características das Contas de Teste

### Taxas Fixas em R$ 1,00

- ✅ Taxa de ativação de conta: **R$ 1,00** (ao invés de R$ 268,12)
- ✅ Taxa de saque: **R$ 1,00** (ao invés de 1% a 5%)
- ✅ Todas as outras taxas: **R$ 1,00**

### Fluxo Completo Funcional

As contas de teste seguem o mesmo fluxo das contas normais:

1. **KYC** - Verificação de identidade (pode ser aprovada manualmente)
2. **Depósito** - Funciona normalmente
3. **Saque** - Requer pagamento da taxa de ativação (R$ 1,00)
4. **Taxa de Saque** - Paga R$ 1,00 ao invés da porcentagem
5. **Processamento** - Saque é processado normalmente

### Identificação Visual

- As contas de teste **não** têm identificação visual especial para o usuário
- Apenas administradores podem ver o status `is_test_account` no banco de dados

## Verificando Contas de Teste

\`\`\`sql
-- Listar todas as contas de teste
SELECT id, email, full_name, kyc_status, account_activated
FROM profiles
WHERE is_test_account = TRUE;

-- Verificar se uma conta específica é de teste
SELECT email, is_test_account
FROM profiles
WHERE email = 'email@teste.com';
\`\`\`

## Removendo Status de Teste

\`\`\`sql
-- Remover status de teste de uma conta
UPDATE profiles 
SET is_test_account = FALSE 
WHERE email = 'email@teste.com';
\`\`\`

## Casos de Uso

### Teste de Fluxo Completo

1. Criar conta de teste
2. Aprovar KYC manualmente
3. Fazer depósito de teste
4. Solicitar saque
5. Pagar taxa de ativação (R$ 1,00)
6. Pagar taxa de saque (R$ 1,00)
7. Verificar processamento

### Demonstração para Clientes

Use contas de teste para demonstrar o sistema sem custos reais elevados.

### Testes de Integração

Valide integrações de pagamento com valores baixos antes de ir para produção.

## Segurança

⚠️ **IMPORTANTE:**
- Contas de teste devem ser usadas apenas em ambiente de desenvolvimento/staging
- Nunca use contas de teste em produção com usuários reais
- Monitore e remova contas de teste não utilizadas regularmente

## Suporte

Para dúvidas sobre contas de teste, consulte a documentação técnica ou entre em contato com a equipe de desenvolvimento.
