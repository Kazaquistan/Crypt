# Checklist de Implementação - BlackCat PIX Integration

## Pré-requisitos
- [ ] Conta BlackCat criada e ativa
- [ ] Chaves de API obtidas (pública e privada)
- [ ] Projeto Vercel/Next.js configurado
- [ ] Banco de dados Supabase conectado

## Configuração de Ambiente

### 1. Adicionar Variáveis de Ambiente
- [ ] No Vercel Dashboard, vá para Settings → Environment Variables
- [ ] Adicione as seguintes variáveis:
  \`\`\`
  BLACKCAT_PUBLIC_KEY=pk_Ks8p5jHpgvrhWGcR0jGiQzYi5iY6qVbLge6gXaYCVv5pBBJX
  BLACKCAT_SECRET_KEY=sk_vbktBHsmUtJZGDlDqsfOibii8H6jNSkjOw94TQgpPKECgu2F
  NEXT_PUBLIC_APP_URL=https://seu-dominio.com
  \`\`\`
- [ ] Redeploy o projeto

### 2. Executar Scripts SQL
- [ ] Execute `scripts/131_create_blackcat_transactions_table.sql`
- [ ] Execute `scripts/132_add_blackcat_fields_to_withdrawals.sql`
- [ ] Verifique se as tabelas foram criadas com sucesso

## Verificação de Código

### 3. Verificar Arquivos Criados
- [ ] `lib/blackcat/client.ts` - Cliente da API
- [ ] `lib/blackcat/pix-payment.ts` - Serviço de pagamento
- [ ] `lib/actions/blackcat-payment-actions.ts` - Ações de servidor
- [ ] `app/api/webhooks/blackcat/route.ts` - Webhook handler
- [ ] `components/withdraw/withdrawal-fee-payment.tsx` - Componente atualizado
- [ ] `components/withdraw/activation-fee-payment.tsx` - Componente atualizado

### 4. Verificar Imports
- [ ] Todos os imports estão corretos
- [ ] Não há erros de TypeScript
- [ ] Dependências estão instaladas

## Testes

### 5. Teste Local
- [ ] Clone o repositório
- [ ] Instale dependências: `npm install`
- [ ] Configure `.env.local` com as variáveis
- [ ] Execute: `npm run dev`
- [ ] Acesse http://localhost:3000

### 6. Teste de Fluxo de Pagamento
- [ ] Faça login na plataforma
- [ ] Navegue para "Solicitar Saque"
- [ ] Clique em "Pagar Taxa de Ativação"
- [ ] Verifique se o QR code é exibido
- [ ] Verifique se o status muda para "Aguardando pagamento"

### 7. Teste de Webhook
- [ ] Configure ngrok: `ngrok http 3000`
- [ ] Atualize `NEXT_PUBLIC_APP_URL` com URL do ngrok
- [ ] Simule webhook da BlackCat
- [ ] Verifique se o status é atualizado no banco de dados

## Monitoramento

### 8. Verificar Dados no Banco
- [ ] Acesse Supabase Dashboard
- [ ] Verifique tabela `blackcat_transactions`
- [ ] Verifique campos em `withdrawal_requests`
- [ ] Confirme que os dados estão sendo salvos corretamente

### 9. Verificar Logs
- [ ] Verifique logs do Vercel para erros
- [ ] Procure por mensagens `[v0]` nos logs
- [ ] Confirme que webhooks estão sendo recebidos

## Segurança

### 10. Implementar Verificações
- [ ] [ ] Implementar verificação de assinatura de webhook
- [ ] [ ] Adicionar rate limiting para API
- [ ] [ ] Validar dados de entrada
- [ ] [ ] Implementar logging de segurança

### 11. Revisar Chaves
- [ ] [ ] Confirmar que chave privada não está em logs
- [ ] [ ] Confirmar que chave privada não está em código
- [ ] [ ] Usar apenas variáveis de ambiente
- [ ] [ ] Rotacionar chaves periodicamente

## Produção

### 12. Deploy
- [ ] Todos os testes passaram
- [ ] Variáveis de ambiente configuradas no Vercel
- [ ] Scripts SQL executados no banco de produção
- [ ] Deploy realizado com sucesso

### 13. Monitoramento Pós-Deploy
- [ ] Monitorar transações nos primeiros dias
- [ ] Verificar se webhooks estão sendo recebidos
- [ ] Monitorar taxa de erro
- [ ] Estar pronto para rollback se necessário

## Troubleshooting

### Problemas Comuns

#### Erro: "BlackCat API keys not configured"
- [ ] Verifique se as variáveis estão definidas
- [ ] Reinicie o servidor
- [ ] Verifique se não há espaços em branco nas chaves

#### Erro: "Invalid CPF format"
- [ ] Verifique se o CPF tem 11 dígitos
- [ ] Remova formatação (pontos, hífens)
- [ ] Atualize o perfil do usuário

#### QR Code não aparece
- [ ] Verifique console do navegador para erros
- [ ] Verifique logs do servidor
- [ ] Confirme que a API BlackCat está respondendo

#### Webhook não recebido
- [ ] Verifique se URL está correta
- [ ] Confirme que endpoint está acessível
- [ ] Verifique firewall/CORS
- [ ] Teste com ngrok localmente

## Documentação

### 14. Documentação Completa
- [ ] Ler `BLACKCAT_INTEGRATION_SETUP.md`
- [ ] Entender fluxo de pagamento
- [ ] Conhecer sistema de taxas
- [ ] Saber como monitorar transações

## Suporte

### 15. Contatos Úteis
- BlackCat Suporte: suporte@blackcatpagamentos.com
- Documentação: https://api.blackcatpagamentos.com/docs
- Seu time de desenvolvimento

---

**Status**: [ ] Completo
**Data de Conclusão**: _______________
**Responsável**: _______________
