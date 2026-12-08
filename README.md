# Fireflies AI análise: os planos valem o preço? Quanto custam os créditos de IA? O que muda no Business? (com tabela completa e o custo real por assento)

O Fireflies AI cobra US$ 10 por assento/mês no Pro e US$ 19 no Business, na cobrança anual. O Enterprise fica em US$ 39 e só existe no anual; o Free é US$ 0. O preço do assento, porém, não fecha a conta: os recursos de IA rodam com um pool de créditos compartilhado pela equipe, e quando ele zera o Fireflies contrata um pacote extra por conta própria.

Esta análise cobre o que a maioria das avaliações deixa de fora: a mecânica dos créditos, os limites que só aparecem na documentação de ajuda, as duas ações coletivas em Illinois envolvendo reconhecimento de voz e a comparação com o Otter sob a ótica de quem precisa decidir entre um plano e outro.

> **Escolha rápida.** A maior parte das equipes fica bem no **Business (US$ 19/assento/mês no anual)**, o primeiro plano com Conversation Intelligence, armazenamento ilimitado e gravação de até 3 horas. Para uso individual ou teste curto, **Free** ou **Pro (US$ 10)** resolvem. SSO, SCIM, retenção personalizada e HIPAA só no **Enterprise**.
> 👉 [Ver todos os planos e os preços atualizados](https://fireflies.ai/pricing?fpr=li-e41421)

## Todos os planos do Fireflies AI, lado a lado

| Plano | Preço (anual / mensal) | Armazenamento | Créditos de IA | Gravação por reunião | Assinar |
| --- | --- | --- | --- | --- | --- |
| Free | US$ 0 / US$ 0 | 400 min por equipe¹ | 20 | 2 h | [Abrir o plano Free](https://fireflies.ai/?fpr=li-e41421) |
| Pro | US$ 10 / US$ 18 | 8.000 min por assento | 20 | 2 h | [Abrir o plano Pro](https://fireflies.ai/?fpr=li-e41421) |
| Business | US$ 19 / US$ 29 | Ilimitado | 30 | 3 h | [Abrir o plano Business](https://fireflies.ai/?fpr=li-e41421) |
| Enterprise | US$ 39 / não oferecido | Ilimitado | 50 | 4 h | [Abrir o plano Enterprise](https://fireflies.ai/?fpr=li-e41421) |

Valores em dólar, por assento, por mês, na cobrança anual ou mensal indicada. O Enterprise não tem opção mensal.

¹ O armazenamento do plano gratuito tem duas versões oficiais. Um post do blog da própria Fireflies publicado em novembro de 2026 fala em "3 reuniões grátis e 800 minutos de armazenamento"; já a página de preços descrita por três análises independentes entre julho e outubro de 2026, e por um post oficial de julho, aponta 400 minutos por equipe. O material mais recente é o de novembro, mas o número não é o mesmo. Antes de assinar, confira o valor vigente na página de preços.

O que muda além do preço:

| Plano | Vídeo | Limite da API (GraphQL) |
| --- | --- | --- |
| Free | Não | 30/min, 500/dia |
| Pro | 720p | 60/min, 5.000/dia |
| Business | 720p | 60/min por assento pago, teto compartilhado de 1.200/min |
| Enterprise | 1080p | 60/min por assento pago, teto compartilhado de 2.400/min |

## A diferença entre pagar anual e mensal é grande

O Pro custa US$ 18 no mensal contra US$ 10 no anual, 80% mais caro para quem não quer se comprometer por 12 meses. No Business a diferença é menor, mas ainda relevante: US$ 29 contra US$ 19, cerca de 53%.

Para dimensionar: uma equipe de 50 assentos no Business paga US$ 11.400 por ano na cobrança anual ou US$ 17.400 pagando mês a mês. São US$ 6.000 de diferença pelo mesmo produto. Quinze pessoas no Business anual dão US$ 285 por mês. Acima de 50 assentos, a orientação é pedir desconto por volume ao time comercial.

O Enterprise só existe no anual. Não há caminho mensal para quem precisa das funções de nível corporativo.

## Créditos de IA: o custo que não aparece na página de preços

Aqui está o ponto que mais muda a conta e que quase nenhuma avaliação trata com clareza. Os créditos de IA são um **pool compartilhado pela equipe inteira**, e não crescem quando você adiciona assentos. Uma empresa de 60 pessoas no Business começa com 30 créditos, exatamente como uma de 5.

Os valores iniciais são 20 no Free, 20 no Pro, 30 no Business e 50 no Enterprise.

Dois recursos consomem créditos já no primeiro dia, sem ninguém pedir: o **Daily Digest** e o **Meeting Prep** do Personal Assistant vêm ativados por padrão. Enquanto um administrador não desligar, eles seguem debitando do pool.

Quando os créditos acabam em um plano pago, o Fireflies assina automaticamente um pacote de 50 créditos por US$ 5 ao mês. Se você já tem uma assinatura de créditos ativa, ele sobe para o nível seguinte. Dá para desligar o auto-upgrade em Configurações, na aba de faturamento, e essa é a primeira coisa que eu faria depois de assinar.

Créditos comprados não acumulam. O que sobra de um pacote não passa para o ciclo seguinte, seja mensal ou anual.

Pacotes avulsos, para referência:

- 200 créditos por US$ 16
- 1.000 créditos por US$ 72

A documentação descreve a cobrança como "charged per query", ou seja, cada solicitação consome uma quantidade variável. Um pedido complexo ao AskFred custa mais que um simples. Isso torna difícil orçar antes de usar por um mês inteiro, e explica por que funções como AI Skills, Live Assist e Voice Agents não têm previsão fechada de gasto. Como referência de ordem de grandeza, o Autofill CRM consome 1 crédito por reunião enviada por um vendedor.

Somando: o custo real é assento mais créditos. Um time de 10 pessoas no Business anual gasta US$ 2.280 por ano em assentos; se o pool estourar todo mês e o auto-upgrade ficar ligado, entram mais US$ 60 por ano. Não é o fim do mundo, mas é um valor que não está na tabela de preços.
👉 [Conferir o Business com cobrança anual](https://fireflies.ai/?fpr=li-e41421)

## Limites que só aparecem na documentação de ajuda

A página comercial esconde algumas travas que aparecem no uso diário.

**Duração da reunião.** Free e Pro cortam em 2 horas, Business em 3, Enterprise em 4. Um workshop de meio período ou uma reunião de conselho estoura o Pro sem aviso simpático.

**Analytics só do Business para cima.** Conversation Intelligence, painel de analytics da equipe e métricas por membro ficam fora do Pro. É o principal motivo para subir de plano.

**Métricas de conversa não cobrem tudo.** O rastreamento automático vale para Zoom, Google Meet, Microsoft Teams, Webex, Skype, Dialpad, Lifesize e GoToMeeting. Reuniões gravadas pela extensão do Chrome não entram nas métricas de conversa, embora contem no total de reuniões e no tempo total. Para plataformas fora da lista, dá para adicionar rótulos de falante manualmente.

**Sem download no Free.** O plano gratuito não permite baixar as próprias transcrições. Também não tem vídeo, AI Skills, Personal Assistant nem Voice Agents.

**Armazenamento cheio trava o Free.** Ao bater no teto, você não vê reuniões novas até apagar as antigas.

**Recursos corporativos são exclusivos do Enterprise.** SSO com SCIM, mecanismo de regras, logs de auditoria, armazenamento privado e retenção personalizada não existem em nenhum plano abaixo disso.

**Modo multi-idioma ainda é beta** e começa no Business. Cobre mais de 60 idiomas em uma mesma conversa, contra 100+ idiomas de transcrição no geral, com detecção automática.

**Existe um teto mensal escondido** para uploads, API, Zapier, importações de armazenamento em nuvem e chamadas de discador: 3.000 minutos por fonte para usuários individuais, com excedente a US$ 0,01 por minuto. Reuniões ao vivo com bot, extensão do Chrome e gravações no celular não entram nesse limite.
👉 [Comparar os limites de cada plano antes de decidir](https://fireflies.ai/pricing?fpr=li-e41421)

## Privacidade: o que a empresa garante e o que está em disputa

A Fireflies afirma que não usa dados de reunião de clientes para treinar modelos de IA, com cláusula contratual proibindo os fornecedores de IA de fazer isso. A lista de conformidade inclui SOC 2 Type II, ISO 42001 e GDPR, com criptografia AES-256 em repouso.

O HIPAA merece atenção. O selo aparece no material de marketing, mas o suporte completo exige Enterprise mais armazenamento privado mais um BAA assinado. Uma clínica no Business não recebe esse contrato.

O bot grava todos os participantes da chamada, não apenas quem paga a conta. Existem duas ações coletivas pendentes em Illinois: **Cruz v. Fireflies.AI**, protocolada em dezembro de 2025 no Tribunal Distrital Central de Illinois, e **Fricker v. Fireflies.AI**, de março de 2026, no Tribunal Distrital Norte de Illinois. A acusação nos dois casos é que o recurso de Speaker Recognition gera impressões vocais de todos os participantes, inclusive de pessoas que nunca criaram conta nem aceitaram termos, o que violaria a lei estadual de privacidade biométrica. As duas estavam em fase inicial na última informação disponível, sem decisão. Não há posicionamento público da empresa sobre os processos no material consultado.

Fora do jurídico, o ponto de atrito mais recorrente entre usuários é o auto-join. Em avaliações no Capterra, o Fireflies é criticado pelas "configurações padrão agressivas", com entrada automática em reuniões. No Trustpilot há relato de que a versão para Mac tentava entrar em todas as chamadas no Google Meet, Zoom e WhatsApp mesmo com o auto-join desativado. São relatos individuais, não uma medição de taxa de erro, mas vale revisar as permissões de calendário depois de configurar a conta.

## Fireflies AI vs Otter: onde cada um ganha

A comparação abaixo vem da página de comparação da própria Fireflies, publicada em novembro de 2026. É material de marca, então os critérios favorecem o Fireflies; use os números como referência e confirme no site de cada um.

| Critério | Fireflies | Otter |
| --- | --- | --- |
| Plano gratuito | 3 reuniões e 800 min (versão de nov/2026) | 300 min/mês, 30 min por conversa, 3 importações vitalícias |
| Pro | US$ 10 anual / US$ 18 mensal | US$ 8,33 anual / US$ 16,99 mensal, 1.200 min/mês, 90 min por reunião |
| Business | US$ 19 anual / US$ 29 mensal | US$ 19,99 anual / US$ 30 mensal |
| Idiomas | 100+ | 17 disponíveis, 14 em implantação |
| Plataformas de vídeo | 7 | 3 |
| Integrações | 240+ ferramentas, 100+ conectores MCP | 32 apps de terceiros |
| Live Assist | Todos os planos, com recursos pagos | Enterprise primeiro, liberado para planos pagos em out/2026 |
| Nota no G2 | 4,7 | 4,4 |

O Otter leva vantagem em minutos gratuitos e no preço do Pro. Perde em cobertura de idiomas, número de plataformas de vídeo e alcance de integrações. No Business a diferença de preço é de um dólar por assento, praticamente empatada.

Se o uso principal é transcrição e resumo de reuniões, os dois atendem. Se você quer help em e-mail e Slack e automação pós-reunião, o Fireflies vai mais longe.

## Para quem o Fireflies vale a pena

**Faz sentido para** equipes de vendas e de sucesso do cliente que precisam revisar calls em volume, times distribuídos que rodam reuniões em vários idiomas e empresas que já usam HubSpot ou Salesforce e querem os dados de call dentro do CRM sem digitação manual.

**Faz menos sentido para** quem faz duas ou três reuniões curtas por mês. Nesse caso o Free resolve, mas com as travas de download e armazenamento. Quem precisa de reuniões acima de 3 horas deve olhar direto o Enterprise ou repensar a ferramenta.

**Fique atento se** a sua empresa tem qualquer exigência de conformidade biométrica. O bot grava todo mundo, e o debate sobre impressões vocais está em aberto nos tribunais.

## Perguntas frequentes

**O plano gratuito dá 400 ou 800 minutos?**
As duas informações circulam. O post oficial de novembro de 2026 fala em 3 reuniões e 800 minutos; três análises independentes entre julho e outubro e um post oficial de julho dizem 400 minutos por equipe. Confirme na página de preços antes de contar com o número maior.

**Os créditos de IA podem gerar cobrança sem eu perceber?**
Sim. Em plano pago, o esgotamento do pool aciona uma assinatura automática de 50 créditos por US$ 5 ao mês. Desligue o auto-upgrade nas configurações de faturamento logo após a compra.

**Dá para assinar só um mês?**
Pro e Business têm cobrança mensal, a US$ 18 e US$ 29 por assento. O Enterprise é anual obrigatório.

**Qual plano preciso para HIPAA?**
Enterprise, com armazenamento privado e BAA assinado. Nenhum plano abaixo disso oferece o contrato.

**O que acontece se a reunião passar do limite de gravação?**
O Pro corta em 2 horas, o Business em 3 e o Enterprise em 4. Se as suas reuniões costumam passar de duas horas, o Pro não é suficiente.
👉 [Ver os planos com armazenamento privado e HIPAA](https://fireflies.ai/?fpr=li-e41421)

## Como decidir

Só precisa de transcrição e resumo, com reuniões curtas e equipe pequena: **Free** para testar, **Pro** se precisar de download, AI Skills e Voice Agents.

Precisa de analytics de equipe, armazenamento sem teto e reuniões de até 3 horas: **Business**. É o plano que a maior parte das equipes deveria assinar, e o ponto de virada é o Conversation Intelligence.

Precisa de SSO, SCIM, logs de auditoria, retenção personalizada ou HIPAA: **Enterprise**, sem alternativa.

Antes de finalizar, três confirmações. Primeira, o valor do armazenamento no plano gratuito, que tem duas versões oficiais. Segunda, o orçamento de créditos, porque o pool não cresce com a equipe e o auto-upgrade vem ligado. Terceira, o número de assentos, já que acima de 50 dá para negociar desconto por volume.

👉 [Começar pelo Business na cobrança anual e pagar US$ 19 por assento](https://fireflies.ai/?fpr=li-e41421)
