# TecSolve

Versão atualizada com:
- ações das reparações organizadas por seleção
- WhatsApp automático para o número do cliente
- ligação entre reparação, orçamento, fatura e recibo
- remoção dos dados demo
- portal público e documentos públicos por link
- scripts do Vite corrigidos para funcionar diretamente no Windows

## Arrancar
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Links públicos
Quando a app estiver online, estes caminhos passam a abrir no browser do cliente:
- `/portal/TOKEN`
- `/fatura/TOKEN`
- `/orcamento/TOKEN`
- `/recibo/TOKEN`

## Supabase
A app continua pronta para Supabase. Basta configurares o `.env` e correres o SQL em `supabase/setup.sql`.
