# ✅ Checklist de Lançamento - ZeroGraus Uniformes

## 🔴 CRÍTICO - Fazer ANTES do lançamento

### 1. Configuração do WhatsApp
- [ ] **Configurar número real do WhatsApp** em `src/config/whatsapp.ts` ou via variável de ambiente `VITE_WHATSAPP_NUMBER`
- [ ] Testar envio de pedido via WhatsApp
- [ ] Verificar se o número está no formato correto (sem + e sem espaços)

### 2. URLs e Domínio
- [ ] **Atualizar URL do site** em `index.html`:
  - Substituir `https://seudominio.com` pela URL real
  - Atualizar meta tags `og:url`, `twitter:url`
  - Atualizar canonical URL
- [ ] **Atualizar sitemap.xml** em `public/sitemap.xml`:
  - Substituir `https://seudominio.com` pela URL real
  - Adicionar URLs de produtos individuais (se aplicável)

### 3. Imagens e Assets
- [ ] **Substituir imagem OG placeholder** em `index.html`:
  - Atualizar `og:image` e `twitter:image` com imagem real (1200x630px recomendado)
- [ ] **Verificar favicon e logo**:
  - Confirmar que `/favicon.ico` existe e está correto
  - Confirmar que `/zerograus-logo.png` existe e está correto
  - Verificar tamanhos no `manifest.json`

### 4. Variáveis de Ambiente
- [ ] Criar arquivo `.env` baseado em `.env.example`
- [ ] Configurar `VITE_WHATSAPP_NUMBER` com número real
- [ ] Configurar `VITE_SITE_URL` com URL real
- [ ] **NÃO commitar** o arquivo `.env` (deve estar no `.gitignore`)

## 🟡 IMPORTANTE - Recomendado antes do lançamento

### 5. SEO
- [ ] Verificar todas as meta tags em `index.html`
- [ ] Testar structured data (JSON-LD) com [Google Rich Results Test](https://search.google.com/test/rich-results)
- [ ] Submeter sitemap ao Google Search Console
- [ ] Verificar robots.txt está permitindo indexação

### 6. Performance
- [ ] Testar performance com [PageSpeed Insights](https://pagespeed.web.dev/)
- [ ] Otimizar imagens (usar formatos WebP quando possível)
- [ ] Verificar lazy loading nas imagens
- [ ] Testar em dispositivos móveis reais

### 7. Funcionalidades
- [ ] Testar fluxo completo de compra:
  - [ ] Adicionar produto ao carrinho
  - [ ] Selecionar tamanho e cor
  - [ ] Finalizar pedido
  - [ ] Enviar via WhatsApp
- [ ] Testar validações de formulário
- [ ] Verificar tratamento de erros

### 8. Acessibilidade
- [ ] Verificar contraste de cores
- [ ] Testar navegação por teclado
- [ ] Verificar textos alternativos (alt) em todas as imagens
- [ ] Testar com leitor de tela

### 9. Testes Cross-Browser
- [ ] Chrome/Edge
- [ ] Firefox
- [ ] Safari
- [ ] Mobile (iOS Safari, Chrome Mobile)

### 10. Analytics e Monitoramento
- [ ] Configurar Google Analytics (se necessário)
- [ ] Configurar Google Tag Manager (se necessário)
- [ ] Configurar monitoramento de erros (ex: Sentry)

## 🟢 OPCIONAL - Pode fazer depois do lançamento

### 11. Melhorias Futuras
- [ ] Implementar busca de produtos
- [ ] Adicionar filtros avançados
- [ ] Implementar sistema de avaliações
- [ ] Adicionar blog/notícias
- [ ] Implementar chat ao vivo
- [ ] Adicionar integração com pagamento online

## 📝 Notas Importantes

- **Nunca commitar** arquivos `.env` com informações sensíveis
- **Sempre testar** em ambiente de produção antes do lançamento oficial
- **Fazer backup** antes de fazer deploy
- **Documentar** qualquer configuração especial necessária

## 🚀 Comandos Úteis

```bash
# Build para produção
npm run build

# Preview do build
npm run preview

# Verificar erros de lint
npm run lint

# Executar testes
npm test
```

