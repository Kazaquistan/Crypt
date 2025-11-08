# Integração BlackCat PIX - Guia de Configuração

## Visão Geral

Este documento descreve como a API PIX da BlackCat foi integrada ao sistema de saques da Cryptobr. A integração permite que os usuários paguem taxas de ativação e saque via PIX, com QR codes gerados automaticamente pela BlackCat.

## Chaves de Segurança

**IMPORTANTE: Mantenha suas chaves em segurança!**

- **Chave Pública (pk_)**: Pode ser compartilhada, usada para autenticação básica
- **Chave Privada/Secreta (sk_)**: NUNCA compartilhe! Deve ser mantida em variáveis de ambiente

### Suas Chaves:
\`\`\`
Chave Pública: pk_Ks8p5jHpgvrhWGcR0jGiQzYi5iY6qVbLge6gXaYCVv5pBBJX
Chave Privada: sk_vbktBHsmUtJZGDlDqsfOibii8H6jNSkjOw94TQgpPKECgu2F
\`\`\`

## Variáveis de Ambiente Necessárias

Adicione as seguintes variáveis ao seu arquivo `.env.local` ou no Vercel:

\`\`\`env
BLACKCAT_PUBLIC_KEY=pk_Ks8p5jHpgvrhWGcR0jGiQzYi5iY6qVbLge6gXaYCVv5pBBJX
BLACKCAT_SECRET_KEY=sk_vbktBHsmUtJZGDlDqsfOibii8H6jNSkjOw94TQgpPKECgu2F
NEXT_PUBLIC_APP_URL=https://seu-dominio.com
\`\`\`

## Arquivos Criados

### 1. Cliente BlackCat (`lib/blackcat/client.ts`)
- Gerencia autenticação com a API BlackCat
- Cria transações PIX
- Consulta status de transações
- Obtém saldo da conta

### 2. Serviço de Pagamento PIX (`lib/blackcat/pix-payment.ts`)
- Cria pagamentos PIX com dados do usuário
- Armazena referências de transações no banco de dados
- Consulta status de pagamentos

### 3. Ações de Pagamento (`lib/actions/blackcat-payment-actions.ts`)
- `initiateActivationFeePayment()`: Inicia pagamento de taxa de ativação
- `initiateWithdrawalFeePayment()`: Inicia pagamento de taxa de saque
- `checkPaymentStatus()`: Verifica status do pagamento

### 4. Webhook Handler (`app/api/webhooks/blackcat/route.ts`)
- Recebe notificações de pagamento da BlackCat
- Atualiza status de transações
- Marca taxas como pagas automaticamente

### 5. Componentes Atualizados
- `components/withdraw/withdrawal-fee-payment.tsx`: Integrado com BlackCat PIX
- `components/withdraw/activation-fee-payment.tsx`: Integrado com BlackCat PIX

### 6. Scripts SQL
- `scripts/131_create_blackcat_transactions_table.sql`: Tabela para armazenar transações
- `scripts/132_add_blackcat_fields_to_withdrawals.sql`: Campos adicionais em withdrawal_requests

## Fluxo de Pagamento

### 1. Pagamento de Taxa de Ativação
\`\`\`
Usuário clica "Pagar Taxa de Ativação"
    ↓
Sistema chama initiateActivationFeePayment()
    ↓
BlackCat cria transação PIX e retorna QR code
    ↓
Usuário escaneia QR code e paga via PIX
    ↓
BlackCat envia webhook com confirmação
    ↓
Sistema marca taxa como paga
    ↓
Usuário pode fazer saque
\`\`\`

### 2. Pagamento de Taxa de Saque
\`\`\`
Usuário solicita saque
    ↓
Sistema calcula taxa (1-5% conforme valor)
    ↓
Usuário clica "Pagar Taxa de Saque"
    ↓
Sistema chama initiateWithdrawalFeePayment()
    ↓
BlackCat cria transação PIX e retorna QR code
    ↓
Usuário escaneia QR code e paga via PIX
    ↓
BlackCat envia webhook com confirmação
    ↓
Sistema marca taxa como paga
    ↓
Saque é processado
\`\`\`

## Sistema de Taxas

O sistema mantém as taxas de saque conforme configurado:

- **Até R$ 50.000**: 1%
- **Até R$ 100.000**: 2%
- **Até R$ 200.000**: 3%
- **Acima de R$ 400.000**: 5% (taxa fixa)

**Taxa de Ativação**: R$ 268,12 (primeira vez)

## Dados Necessários do Usuário

Para criar pagamentos PIX, o sistema precisa dos seguintes dados do perfil do usuário:

- `full_name`: Nome completo
- `email`: Email
- `phone`: Telefone
- `cpf`: CPF (11 dígitos, sem formatação)

Certifique-se de que esses campos estão preenchidos no perfil do usuário.

## Testando a Integração

### 1. Teste Local
\`\`\`bash
# Adicione as variáveis de ambiente
export BLACKCAT_PUBLIC_KEY=pk_...
export BLACKCAT_SECRET_KEY=sk_...
export NEXT_PUBLIC_APP_URL=http://localhost:3000

# Execute o servidor
npm run dev
\`\`\`

### 2. Teste de Pagamento
1. Faça login na plataforma
2. Vá para "Solicitar Saque"
3. Clique em "Pagar Taxa de Ativação" ou "Pagar Taxa de Saque"
4. Verifique se o QR code é exibido
5. Escaneie o QR code com seu banco

### 3. Teste de Webhook
Para testar o webhook localmente, use ngrok:
\`\`\`bash
ngrok http 3000
# Copie a URL fornecida e atualize NEXT_PUBLIC_APP_URL
\`\`\`

## Monitoramento

### Verificar Transações
\`\`\`sql
SELECT * FROM blackcat_transactions WHERE user_id = 'user-id';
\`\`\`

### Verificar Status de Saques
\`\`\`sql
SELECT * FROM withdrawal_requests WHERE blackcat_transaction_id IS NOT NULL;
\`\`\`

## Troubleshooting

### Erro: "BlackCat API keys not configured"
- Verifique se as variáveis de ambiente estão definidas
- Reinicie o servidor após adicionar as variáveis

### Erro: "Invalid CPF format"
- Certifique-se de que o CPF do usuário tem 11 dígitos
- Remova formatação (pontos, hífens)

### QR Code não aparece
- Verifique se a transação foi criada com sucesso
- Consulte os logs do servidor para erros da API BlackCat

### Webhook não recebido
- Verifique se NEXT_PUBLIC_APP_URL está correto
- Certifique-se de que o endpoint `/api/webhooks/blackcat` está acessível
- Verifique os logs do servidor

## Segurança

### Boas Práticas
1. **Nunca exponha a chave secreta** em código ou logs
2. **Use HTTPS** em produção
3. **Valide webhooks** (implementar verificação de assinatura)
4. **Monitore transações** regularmente
5. **Implemente rate limiting** para evitar abuso

### Verificação de Webhook (Recomendado)
Implemente verificação de assinatura conforme documentação da BlackCat para garantir que webhooks são legítimos.

## Próximos Passos

1. Executar scripts SQL para criar tabelas
2. Adicionar variáveis de ambiente
3. Testar fluxo de pagamento
4. Monitorar transações em produção
5. Implementar verificação de assinatura de webhook

## Suporte

Para dúvidas sobre a API BlackCat, consulte:
- Documentação: https://api.blackcatpagamentos.com/docs
- Email: suporte@blackcatpagamentos.com
