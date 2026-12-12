# VR Audio — Orçamentos e Recebimentos

MVP de um sistema de orçamentos para a VR Audio (fábrica de caixas acústicas profissionais: line array, subwoofer, monitores e acessórios).

## O que faz

- **Orçamentos:** catálogo de produtos, montagem do orçamento com quantidade, preço, desconto e frete, e proposta com a marca VR Audio. Envio por WhatsApp, e-mail, texto copiado ou PDF.
- **Status:** rascunho → enviado → aprovado / recusado, com painel de valores em negociação e taxa de aprovação.
- **Recebimentos:** um orçamento aprovado vira parcelas (boleto, PIX ou transferência). A lista "Lembrar hoje" mostra quem precisa receber lembrete:
  - X dias antes do vencimento (padrão: 2 dias)
  - no dia do vencimento
  - a cada 3 dias depois de vencido
  
  Para enviar, basta um toque: o WhatsApp abre com a mensagem pronta, já com a linha digitável, o link do boleto ou o PIX. Os textos das mensagens podem ser editados.
- **Produtos** e **Empresa:** o catálogo e os dados que aparecem na proposta podem ser editados.

## Estrutura

Um único `index.html` (HTML + CSS + JS puro, sem build), mais as imagens:

| Arquivo | O que é |
|---|---|
| `index.html` | O app inteiro |
| `logo.png` | Logo VR Audio |
| `p-line.jpg`, `p-stack.jpg`, `p-side.jpg` | Fotos dos produtos |

## Dados

- Publicado como artifact no Claude, usa `claude.use("db")`, um banco compartilhado. As coleções são `orcamentos`, `parcelas`, `produtos` e `config/empresa`.
- Fora do Claude (abrindo o arquivo direto ou num servidor qualquer), `claude` não existe. Aí o app cai no **modo local**, e os dados ficam no `localStorage` do navegador.
- O PDF usa `html2pdf.js` (cdnjs) e, no Claude, a capability `downloads`.

## Rodar localmente

```bash
npx serve .
# ou
python3 -m http.server 8000
```

## Próximos passos sugeridos

- Backend próprio (ex.: Supabase/Firebase) no lugar do `claude.use("db")`, para rodar fora do Claude
- Envio automático de lembretes pela API do WhatsApp Business (Z-API, Twilio etc.)
- Emissão de boletos via API do banco ou de um gateway (Asaas, Inter, Mercado Pago)
- Login por usuário, foto de cada produto no catálogo e link de aprovação para o cliente
