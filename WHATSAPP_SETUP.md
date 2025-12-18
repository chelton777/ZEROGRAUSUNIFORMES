# 📱 Configuração do WhatsApp Business

## Como configurar o número do WhatsApp

### 1. Editar o arquivo de configuração

Abra o arquivo `src/config/whatsapp.ts` e altere o número:

```typescript
export const WHATSAPP_CONFIG = {
  // Substitua pelo seu número real (formato internacional, sem + e sem espaços)
  phoneNumber: '258840000000', // Exemplo para Moçambique
  
  businessName: 'Zerograus Uniforme',
  welcomeMessage: 'Olá! Gostaria de fazer um pedido.',
};
```

### 2. Formato do número

- **Moçambique**: `258` + código da operadora + número
  - Exemplo: `258840000000` (Vodacom)
  - Exemplo: `258870000000` (Tmcel)

- **Brasil**: `55` + DDD + número
  - Exemplo: `5511999999999` (São Paulo)

- **Portugal**: `351` + número
  - Exemplo: `351910000000`

### 3. Como funciona o sistema

1. **Cliente preenche o formulário** com:
   - Nome completo
   - Telefone
   - Opção de bordado (nome da escola)
   - Observações

2. **Sistema gera mensagem automática** com:
   - Dados do cliente
   - Lista detalhada dos produtos
   - Tamanhos e cores selecionados
   - Valor total
   - Informações de bordado (se solicitado)

3. **Cliente é redirecionado** para o WhatsApp com a mensagem pronta

4. **Você recebe a mensagem** e pode:
   - Confirmar o pedido
   - Negociar preços/prazos
   - Solicitar informações adicionais
   - Finalizar a venda

### 4. Exemplo de mensagem gerada

```
🛍️ NOVO PEDIDO - ZEROGRAUS UNIFORME

👤 Cliente: João Silva
📱 Telefone: (84) 99999-9999
🏫 Escola para Bordado: Escola Primária Central
📅 Data: 17/12/2025

📦 PRODUTOS SOLICITADOS:
═══════════════════════════════════

1️⃣ Camisa Social Manga Longa
   📏 Tamanho: M
   🎨 Cor: Branco
   📊 Quantidade: 2x
   💵 Preço unitário: MT 1.625,00
   💰 Subtotal: MT 3.250,00
   🧵 Bordado personalizado: Escola Primária Central

═══════════════════════════════════
💰 VALOR TOTAL: MT 3.250,00
🧵 Serviço de bordado incluído

✅ Pedido enviado com sucesso!
⏰ Responderemos em breve com:
   • Confirmação do pedido
   • Prazo de entrega
   • Forma de pagamento
   • Informações de entrega

🙏 Obrigado por escolher a Zerograus Uniforme!
```

### 5. Dicas importantes

- **Mantenha o WhatsApp Business ativo** durante horário comercial
- **Responda rapidamente** para não perder vendas
- **Use mensagens automáticas** para confirmar recebimento
- **Organize os pedidos** em planilhas ou sistema próprio
- **Defina horários de atendimento** claros

### 6. Personalização adicional

Você pode personalizar:
- Mensagem de boas-vindas
- Formato da mensagem do pedido
- Informações da empresa
- Horários de atendimento

Edite os arquivos em `src/services/WhatsAppService.ts` para customizar as mensagens.