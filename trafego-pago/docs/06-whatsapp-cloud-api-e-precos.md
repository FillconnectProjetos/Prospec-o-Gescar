# 06 · WhatsApp: Cloud API e preços

| Fonte oficial | Lido em |
|---|---|
| [Preços da WhatsApp Business Platform](https://developers.facebook.com/docs/whatsapp/pricing) | 09/11/2026 |
| [Changelog do WhatsApp](https://developers.facebook.com/documentation/business-messaging/whatsapp/changelog) | 03/12/2026 (conferência mensal) |

## Resumo para o Gescar

- **Cobrança por mensagem** desde **01/07/2025** (antes era por conversa).
- **Categorias**: marketing, utilidade e autenticação são **templates** e são os únicos que podem ser enviados fora da janela de atendimento. **Serviço** é mensagem livre (texto, imagem), gratuita, mas só dentro da janela.
- **Janela de atendimento (24h)**: abre quando o cliente manda mensagem. Dentro dela, mensagem livre e template de utilidade são grátis; marketing e autenticação são cobrados.

> **Atualização de 03/12/2026 (conferência mensal).** O changelog do WhatsApp tem duas entradas que a leitura de 09/11 não pegou: em **28/09/2026**, a janela gratuita de quem chega por anúncio de clique para WhatsApp **pode ficar aberta por até 7 dias, e não mais só 72h**; em **30/09/2026**, os preços foram reestruturados com tabela válida a partir de **01/10/2026**. A página de preços lida pela automação ainda mostrava a versão antiga (72h), então as condições exatas da janela de 7 dias e a nova tabela precisam ser **conferidas manualmente na página de preços** antes de usar no cálculo do ciclo. Até lá, a regra prática continua sendo responder em até 24h.

- **Janela gratuita de ponto de entrada (72h, possivelmente até 7 dias desde 28/09/2026; ver atualização acima)**: quando a pessoa chega por **anúncio de clique para WhatsApp** ou botão da Página, **pelo app Android ou iOS** (desktop e web não contam). Se respondermos **em até 24h**, essa resposta é grátis e abre **72h** em que qualquer tipo de mensagem é grátis. Detalhe importante: ela é independente da janela de 24h; se a janela de atendimento fechar, só se pode mandar template, mesmo com as 72h abertas.
- **Mudança de preço**: só no **1º dia do trimestre** (01/01, 01/04, 01/07, 01/10). Aviso mínimo: 1 mês para tabela de preços, 3 meses para adicionais, 6 meses para mudança de modelo.
- **Brasil**: tem faixas de volume próprias para utilidade e autenticação. Tabela em **reais (BRL)** e **faturamento local** previstos para o **2º semestre de 2026**, ainda sem data. Na leitura do changelog, nenhuma entrada confirmava o BRL.

## Regras práticas (viram checklist)

- [ ] Todo lead de anúncio de clique para WhatsApp recebe resposta **em menos de 24h** (ideal: minutos), para garantir a janela gratuita (72h, ou até 7 dias se confirmado).
- [ ] Conferir manualmente na página de preços as condições da janela de até 7 dias e a tabela válida desde 01/10/2026.
- [ ] Follow-up de demo dentro da janela gratuita sai sem custo; depois disso, usar template e contar o custo no ciclo.
- [ ] Template de marketing é cobrado sempre: não usar para lembrete de demo se couber em utilidade (doc 07).
- [ ] Na rotina mensal, conferir se saiu a tabela em BRL e se houve mudança no 1º dia do trimestre.
- [ ] Custo de WhatsApp entra no relatório do ciclo junto com a verba de mídia.
