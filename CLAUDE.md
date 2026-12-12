# Briefing — VR Audio Orçamentos

## Contexto
Sistema interno da **VR Audio**, fábrica brasileira de caixas acústicas profissionais (line array, subwoofer, monitores e acessórios). Quem usa é o dono da fábrica, muitas vezes pelo celular. Serve pra montar orçamentos, mandar a proposta em PDF pelo WhatsApp e lembrar o cliente de pagar os boletos.

Toda a interface, os textos e as mensagens são em **português do Brasil**. Valores em BRL (`R$ 1.234,56`), datas no formato `dd/mm/aaaa`.

## Stack
- **Um único arquivo:** `index.html`, com HTML, CSS e JS puro, sem framework e sem build. As imagens ficam ao lado: `logo.png` e as fotos `p-*.jpg`.
- **PDF:** `html2pdf.js@0.10.1`, carregado do cdnjs.
- **Fontes:** Saira Semi Condensed para títulos e Manrope para o texto (Google Fonts).
- **Rodar:** `python3 -m http.server 8000` e abrir `http://localhost:8000`. Precisa de servidor: em `file://` o PDF não é gerado, porque o canvas fica bloqueado.

## Onde ficam os dados
O app roda como artifact no Claude e usa `claude.use("db")`, um banco compartilhado no estilo Firestore:

| Caminho | Conteúdo |
|---|---|
| `orcamentos/{id}` | `{num, data, status, env?, aprov?, fu?, cli:{nome,emp,tel,mail,doc,cid}, itens:[{pid,nome,desc,preco,qtd}], desc, frete, pag, prazo, val, fretet, obs, upd}` |
| `parcelas/{id}` | `{qid, num, cli, n, de, valor, venc, forma, linha, link, pix, status:'aberto'\|'pago', pagoEm?, lembretes:[{tipo,data}]}` |
| `produtos/{id}` | `{nome, cat, desc, preco, img}` |
| `config/empresa` | `{nome, cnpj, tel, email, end, site, pix, garantia, tpl:{dAviso,tAntes,tHoje,tVenc}}` |

- **Status de um orçamento:** `rascunho` → `enviado` (grava `env`) → `aprovado` (grava `aprov`) ou `recusado`. Toda mudança passa por `setSt(q, s)`.
- **Fora do Claude:** `claude` não existe, e aí tudo vai para o `localStorage` (chave `vr-orc-v1`). O próximo passo é trocar isso por **Supabase**, mantendo as mesmas coleções.

## Telas (roteadas pelo hash)
| Hash | Tela |
|---|---|
| `#orcamentos` | **Painel:** 4 KPIs, gráfico de vendas fechadas dos últimos 6 meses (fechado vs orçado), funil, "Precisa de atenção" e mais vendidos. Embaixo, a lista com busca e filtros. |
| `#novo` / `#editor` | Editor do orçamento em 4 passos. |
| `#proposta` | Folha da proposta e envio (WhatsApp, e-mail, copiar, PDF com pré-visualização A4). |
| `#recebimentos` | Parcelas, lista "Lembrar hoje" e textos das mensagens. |
| `#produtos` | Catálogo, editável na própria linha. |
| `#empresa` | Dados da empresa e instalação como app. |

**Regras de lembrete** (funções `sit` e `needs`):
- Avisa `dAviso` dias antes do vencimento (padrão 2) e no dia.
- Depois de vencido, avisa a cada 3 dias.
- Para cobrar retorno de uma proposta: só proposta `enviado` há 3 dias ou mais, e só de novo 3 dias depois do último `fu`.

## Identidade visual
- **Cores:** preto `#0a0b0d` e azul ciano `#1fbff0` (o azul da logo), sobre fundo claro `#eef1f4`. O tema escuro é feito com `light-dark()`.
- **Títulos:** em itálico nos topos das telas, como na logo.
- **Valores:** grandes, em Saira.
- **Cartões:** arredondados (14–18px), com borda fina e sem sombras pesadas.
- **Celular primeiro:** a barra de abas fica embaixo, os alvos de toque têm pelo menos 44px e os inputs 16px (pro iPhone não dar zoom).

## Regras pra quem for mexer no código
- Todo dado vindo do usuário ou do banco passa por `esc()` antes de entrar em HTML.
- Datas sempre locais, com `today()` e `addDays()`. Nunca use `toISOString`.
- O app roda dentro de um iframe com sandbox no Claude. Lá não funcionam `alert`, `confirm`, `prompt`, `window.print` nem `window.open`. Os diálogos são `<dialog>` próprios.
- Teste no celular (390px) e no computador (1280px), nos temas claro e escuro.

## Próximos passos
1. Supabase (login, banco e storage dos PDFs) no lugar do `claude.use("db")`.
2. API do WhatsApp Business (Z-API ou Twilio) para mandar o PDF e os lembretes de forma automática.
3. Boletos por API (Asaas, Inter ou Mercado Pago).
4. Empacotar como programa com Tauri ou Electron (`.exe` / `.dmg`).
5. Separar `index.html` em módulos quando passar de umas 1.500 linhas (Vite + JS puro, ou React).
