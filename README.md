# Trabalho---Ai-Architecture-Design-and-Styles

1. Montar um Story Telling sobre o problema que você resolve e definir o tema
O Storytelling: A Síndrome da "Janela de Entrega Infinita"
Imagine a rotina de Mariana, uma arquiteta de software que trabalha em modelo híbrido. Semana passada, após muita pesquisa, ela finalmente comprou um notebook de alto valor em um grande e-commerce (como Amazon ou Mercado Livre) para montar seu novo home office.
Na tela de finalização da compra, a promessa: "Entrega estimada entre os dias 12 e 17".
A partir do dia 12, a ansiedade de Mariana começa. Ela não pode ficar presa em casa durante cinco dias seguidos esperando o pacote. Na terça-feira, ela precisa ir ao escritório, então pede para sua vizinha ficar de olho. Nada chega. Na quinta-feira, ela decide trabalhar de casa para garantir, mas ao descer por 10 minutos para comprar um café, recebe a temida notificação: "Tentativa de entrega falhou - Destinatário ausente".
Mariana para e pensa: "Quando eu peço um lanche de R$ 30 no iFood, eu sei o minuto exato em que o motoboy saiu do restaurante, vejo a moto dele dobrando a esquina da minha rua no mapa e desço no momento exato. Como é possível que a entrega de um equipamento de R$ 5.000 me deixe no escuro por quase uma semana?"
Esse é o problema que vamos resolver. A logística de last-mile (última milha) do e-commerce tradicional é uma caixa preta para o consumidor final, gerando ansiedade para quem compra e um alto custo de reentregas (logística reversa) para quem vende.
Nossa solução ataca exatamente essa dor. Nós transformamos a "entrega surpresa" em um evento previsível e rastreável. Quando o pacote entra na rota final de entrega, Mariana não recebe mais uma estimativa de dias, mas sim a possibilidade de agendar a entrega e, no dia escolhido, acompanhar o motorista em tempo real no mapa, com a mesma precisão e transparência de um aplicativo de delivery de comida ou mobilidade urbana.

Definição do Tema
Tema do Projeto: Plataforma de Previsibilidade e Rastreamento em Tempo Real (Last-Mile) para Entregas de E-commerce.
Pilares da Solução:
1.	Rastreamento em Tempo Real: Acompanhamento via mapa do entregador durante o trânsito da encomenda (estilo Uber/iFood).
2.	Agendamento e Confirmação de Entrega: Sistema que elimina "ranges" de datas imprecisos, permitindo ao usuário confirmar ou reagendar o recebimento de entregas que não são same-day delivery.

2. O que esperamos aprender com esse projeto?
Ao projetar esta solução de previsibilidade e rastreamento em tempo real para a logística de last-mile (última milha), esperamos adquirir conhecimentos profundos nas seguintes áreas arquiteturais e de negócio:
1. Desenho de Arquiteturas Orientadas a Eventos (Event-Driven) de Alta Frequência:
Esperamos aprender como projetar a ingestão, o processamento e a distribuição de milhares de eventos de geolocalização por segundo. Isso envolve entender os compromissos (trade-offs) entre o uso de mensageria assíncrona (como Apache Kafka ou RabbitMQ) e protocolos de comunicação em tempo real (como WebSockets ou MQTT) para manter o mapa do usuário atualizado sem sobrecarregar os servidores.
2. Integração entre Mundos Distintos (Batch vs. Streaming):
O ecossistema de e-commerce e transportadoras tradicionais costuma operar com atualizações em lote (arquivos EDI, rotinas batch noturnas, ou webhooks esporádicos). Nosso objetivo é aprender a arquitetar uma camada de anticorrupção (Anti-Corruption Layer) e de integração ágil que consiga conectar esses sistemas legados à nossa plataforma de tempo real, traduzindo "status estáticos" em "eventos dinâmicos".
3. Resiliência e Consistência Eventual (Desafios de Conectividade):
No mundo real, entregadores passam por áreas sem cobertura de rede celular (zonas mortas, subsolos). Esperamos aprender a desenhar sistemas tolerantes a essas falhas de conectividade, explorando padrões como Offline-First nos aplicativos dos entregadores e Consistência Eventual no backend, garantindo que os dados de rota sejam sincronizados sem perda de integridade assim que a conexão retornar.
4. Complexidade de Orquestração e Roteamento Dinâmico:
Do ponto de vista de negócio e algoritmos, aprenderemos as complexidades envolvidas em permitir que o cliente final agende sua entrega. Precisamos entender como a arquitetura deve suportar a re-otimização dinâmica de rotas: se o usuário muda o horário para amanhã, como o sistema recalcula a rota do caminhão de forma eficiente, respeitando a capacidade volumétrica e o custo da frota?
5. Segurança e Privacidade de Dados em Trânsito:
Como lidaremos com a localização em tempo real de pessoas (entregadores e clientes), esperamos aprender as melhores práticas arquiteturais para garantir a privacidade (ex: mascaramento de dados, ofuscação de rotas exatas após a entrega) e a conformidade com leis de proteção de dados (LGPD), assegurando que apenas as partes autorizadas tenham acesso àquela sessão de rastreamento específica.

3. Que perguntas precisamos que sejam respondidas?
Para desenhar uma arquitetura aderente e resolver o problema proposto, precisamos buscar as respostas para as seguintes questões:
A. Perguntas de Negócio e Produto:
1. Janela de Reagendamento: Qual é o tempo limite (cut-off time) para um cliente reagendar ou confirmar uma entrega sem que isso quebre o planejamento de rota e a capacidade do caminhão/motorista para o dia seguinte?
2. Adoção do Entregador: Como garantiremos que o motorista (muitas vezes terceirizado) utilize nosso aplicativo ou dispositivo para transmitir o GPS? (A solução dependerá de um app próprio nosso ou integração com o app da transportadora parceira?)
3. Tratamento de Exceções: O que acontece na plataforma se o cliente agendou a entrega, o motorista chegou rastreado em tempo real, mas o cliente não estava lá?
B. Perguntas de Arquitetura e Desempenho (Non-Functional Requirements):
4. Definição de "Tempo Real": Qual é a latência máxima aceitável (em segundos) entre a emissão do sinal de GPS pelo celular do motorista e a atualização do ícone no mapa do cliente? (Isso define se usaremos WebSockets, Server-Sent Events ou Long Polling).
5. Volumetria e Escala: Quantos motoristas simultâneos e clientes visualizando o mapa teremos no horário de pico? (Isso dita as escolhas de particionamento de banco de dados e dimensionamento de mensageria, como Kafka).
C. Perguntas de Integração com Sistemas Legados:
6. Gatilho de Início: Como e em que momento exato o sistema legado de e-commerce/transportadora avisará nossa plataforma que a fase estática terminou e o last-mile (rastreamento ao vivo) começou?
7. Sincronia de Status: Como nossa plataforma devolverá a confirmação de sucesso (prova de entrega) para os sistemas core do e-commerce (ERP/WMS) que não estão preparados para receber eventos em tempo real?
D. Perguntas de Segurança e Resiliência:
8. Áreas de Sombra (Offline): Como a arquitetura deve se comportar quando o motorista entrar em uma área sem sinal de internet e, minutos depois, reenviar um pacote massivo de coordenadas geográficas acumuladas?
9. Privacidade e LGPD: Como garantiremos que o link de rastreamento seja único, seguro e expire imediatamente após a entrega, impedindo que o cliente continue acompanhando o motorista (proteção ao trabalhador)?

4. Quais são os nossos principais riscos?
Para o sucesso desta plataforma, identificamos riscos críticos que podem comprometer a viabilidade técnica, a segurança ou a adoção do negócio. Eles estão divididos em quatro pilares principais:
A. Riscos Técnicos (Arquitetura e Performance)
1. Sobrecarga de Eventos (Gargalo de Ingestão): O volume de coordenadas de GPS enviadas por milhares de entregadores a cada 5 segundos pode criar um gargalo (DDoS não intencional) na camada de ingestão de dados, derrubando o serviço ou gerando alta latência na atualização do mapa para o cliente.
2. Conectividade Intermitente e "Zonas de Sombra": Entregadores passam por áreas sem sinal de internet (subsolos, áreas rurais). O risco é o aplicativo do usuário final mostrar o entregador "congelado" no mapa, frustrando a expectativa de tempo real e gerando chamados no SAC.
3. Dreno de Bateria dos Dispositivos (Entregadores): O uso contínuo de GPS e rede móvel para enviar a localização em tempo real consome muita bateria. Se o celular do motorista descarregar no meio da rota, perdemos o rastreamento e a capacidade de comprovar a entrega.
B. Riscos de Integração
4. Sistemas Legados das Transportadoras (3PL): Muitas transportadoras parceiras ainda operam com D-1 (processamento batch noturno) ou troca de arquivos EDI/TXT. O risco é não conseguirmos integrar nossa plataforma de tempo real com esses sistemas arcaicos para saber quando o pacote saiu para entrega.
C. Riscos de Negócio e Operação
5. Colapso da Malha Logística por Reagendamentos: O roteamento de entregas é altamente otimizado para reduzir custos (problema do caixeiro viajante). Se dermos total liberdade para o cliente confirmar/reagendar a entrega, corremos o risco de quebrar a eficiência da rota do caminhão, gerando prejuízo financeiro e atrasos em cascata.
6. Baixa Adoção pelos Entregadores: Resistência dos motoristas (que muitas vezes são terceirizados ou autônomos) em usar um aplicativo que rastreia cada passo deles, seja por medo de microgerenciamento, punições ou consumo de seu plano de dados pessoal.
D. Riscos de Segurança e Privacidade
7. Exposição de Rota e Roubo de Carga: Transmitir a localização em tempo real de um veículo carregado com mercadorias de alto valor (como notebooks ou smartphones) pode ser interceptado por atores mal-intencionados. A falta de criptografia robusta ou vazamento do link de rastreamento gera um risco físico gravíssimo.
8. Violação de Privacidade (LGPD): O cliente final continuar tendo acesso à localização do entregador após a conclusão da entrega, ou o cruzamento indevido de dados pessoais do comprador.

5. Crie um plano para aprender o que precisamos para responder a perguntas específicas
Para mitigar incertezas e tomar decisões arquiteturais embasadas nas perguntas do Passo 3, executaremos o seguinte plano de aprendizado e validação técnica, dividido em quatro frentes de trabalho:
Frente 1: Validação de Volumetria e Arquitetura (Testes de Carga e PoCs Técnicas)
•	Ação: Criar uma Prova de Conceito (PoC) da camada de ingestão de eventos. Usaremos simuladores (scripts em Python ou JMeter) para gerar "falsos entregadores" emitindo coordenadas de GPS a cada 5 segundos.
•	Objetivo: Descobrir qual tecnologia de mensageria (ex: Apache Kafka vs. RabbitMQ vs. AWS Kinesis) suporta melhor o pico de milhares de eventos simultâneos por segundo com a menor latência e custo. Isso responderá às perguntas sobre Definição de "Tempo Real" e Volumetria/Escala.
•	Entregável: Um relatório de benchmark comparando latência, throughput e consumo de CPU/Memória.
Frente 2: Imersão Operacional (Shadowing na "Última Milha")
•	Ação: Realizar acompanhamento de campo (Shadowing) com 3 a 5 motoristas de transportadoras parceiras durante um dia inteiro de entregas.
•	Objetivo: Entender o comportamento real nas "áreas de sombra" (zonas sem sinal 4G/5G), como eles lidam com exceções (cliente ausente no momento do agendamento) e qual a real duração da bateria de seus smartphones usando GPS contínuo. Isso responderá diretamente às perguntas sobre Resiliência/Offline e Adoção/Comportamento do Entregador.
•	Entregável: Um Diário de Bordo listando os principais pontos de falha na conectividade e fricções operacionais da rota.
Frente 3: Workshop de Integração e Mapeamento de Fluxo de Valor (VSM)
•	Ação: Conduzir um Value Stream Mapping (Mapeamento do Fluxo de Valor) com as equipes de Logística (WMS) e do ERP do E-commerce.
•	Objetivo: Mapear exatamente qual evento do sistema legado (ex: emissão do manifesto de carga, bipe de saída do galpão) servirá como "Gatilho de Início" para a nossa plataforma de tempo real assumir o controle. Também definiremos como nossa plataforma devolverá a prova de entrega (ex: via API assíncrona ou Webhook) para os sistemas que só operam em batch. Isso responderá às perguntas de Integração com Legados e Sincronia.
•	Entregável: Um diagrama de sequência inicial mostrando a transição de responsabilidade entre o WMS/ERP legado e nossa nova plataforma.
Frente 4: Pesquisa Quantitativa e Regras de Negócio (A/B Testing Simulado)
•	Ação: Executar simulações em sistemas de roteirização (ex: usando dados históricos de entregas) aplicando diferentes "Janelas de Reagendamento" (ex: permitir reagendar até as 18h do dia anterior vs. até as 12h do próprio dia).
•	Objetivo: Medir o impacto no custo e na eficiência da rota do caminhão. Precisamos responder à pergunta de negócio sobre qual é o cut-off time ideal para permitir que o cliente altere a data sem causar "Colapso na Malha Logística".
•	Entregável: Uma matriz de decisão mostrando o trade-off entre flexibilidade para o cliente e custo operacional de re-roteirização.

6. Crie um plano para reduzir riscos
Este plano de mitigação aborda os 8 riscos mapeados (Passo 4), definindo controles de arquitetura, integração e operação para garantir a resiliência e o sucesso do projeto de rastreamento em tempo real:
Mitigação de Riscos Técnicos (Arquitetura e Performance)
•	Risco 1 (Sobrecarga de Eventos/Gargalo):
•	Plano de Redução: Implementar uma arquitetura baseada em Mensageria de Alta Frequência e Particionamento (ex: Apache Kafka) para ingerir os dados de GPS assincronamente. Usaremos técnicas de Backpressure (descarte controlado de pacotes se a fila encher) e provisionamento automático de instâncias (Auto-Scaling) na nuvem durante horários de pico (Black Friday, Natal).
•	Risco 2 (Zonas de Sombra/Offline):
•	Plano de Redução: Desenvolver o aplicativo do motorista com padrão Offline-First. O app armazenará as coordenadas de GPS localmente (em um banco de dados móvel como SQLite) e as sincronizará em batch (em segundo plano) assim que a conexão de rede for restabelecida. No app do cliente, usaremos algoritmos de Interpolação de Rota (estimar a posição baseada na velocidade média e no trajeto do Google Maps/Waze) para evitar que o ícone "congele".
•	Risco 3 (Dreno de Bateria do Entregador):
•	Plano de Redução: Implementar Geofencing Dinâmico (Cercas Virtuais) no aplicativo do motorista. O GPS só transmitirá em alta frequência (a cada 5s) quando ele entrar no raio de 2km do cliente. Fora desse raio, o envio será espaçado (a cada 2 minutos) para economizar bateria e plano de dados.
Mitigação de Riscos de Integração
•	Risco 4 (Sistemas Legados/Transportadoras 3PL):
•	Plano de Redução: Construir uma Camada de Anticorrupção (Anti-Corruption Layer - ACL). Nossa plataforma disponibilizará APIs modernas (REST/gRPC) para as transportadoras modernas, mas também terá workers (robôs) que processam arquivos SFTP/EDI diários e os convertem internamente em eventos, protegendo nosso core domain da complexidade dos sistemas legados.
Mitigação de Riscos de Negócio e Operação
•	Risco 5 (Colapso da Malha por Reagendamentos):
•	Plano de Redução: Definir uma regra de negócio rígida via sistema: o Reagendamento Condicional. O cliente só poderá alterar a data e o turno (Manhã/Tarde) até um cut-off time (ex: 20h do dia anterior ao carregamento do caminhão). Após esse limite, o sistema bloqueará a função para garantir a integridade da otimização da rota já calculada pelo algoritmo.
•	Risco 6 (Baixa Adoção pelos Entregadores):
•	Plano de Redução: Gamificação e incentivos financeiros no app. Motoristas que mantiverem alta taxa de rastreamento (app ligado e transmitindo) receberão rotas mais curtas e bônus por entrega. A interface do app deve focar na produtividade (ex: digitalização rápida de pacotes, rotas otimizadas), tornando a ferramenta indispensável para eles, e não apenas uma obrigação.
Mitigação de Riscos de Segurança e Privacidade
•	Risco 7 e 8 (Exposição de Rota, Roubo de Carga e LGPD):
•	Plano de Redução: Adoção de Tokens Efêmeros e Mascaramento. O link de rastreamento enviado ao cliente terá um token JWT de uso único que expira exatamente 15 minutos após a confirmação da entrega (ou tentativa falha). O aplicativo não mostrará a rota completa do caminhão, apenas o trajeto entre a última entrega e a casa do cliente. Todos os dados pessoais (nome do motorista, placa) serão ofuscados após a finalização do serviço.

7. Quem são as partes interessadas (Stakeholders)?
As partes interessadas são os patrocinadores, gestores e entidades afetadas pelo sucesso ou fracasso do projeto (não necessariamente os que clicam nos botões no dia a dia). Neste projeto de Last-Mile, identificamos:
1. Diretoria de Logística / Supply Chain (E-commerce): Os executivos responsáveis pelo custo do frete e eficiência da malha.
2. Diretoria de Customer Experience (CX) / Atendimento ao Cliente: Os responsáveis pelo SAC (Serviço de Atendimento ao Consumidor) e pela métrica de satisfação (NPS).
3. Transportadoras Parceiras (3PL - Third Party Logistics): As empresas terceirizadas que executam a entrega física e fornecem a frota de caminhões/vans.
4. Time de Tecnologia (Engenharia e Arquitetura): A equipe interna que manterá a plataforma rodando em alta disponibilidade.
8. O que eles esperam ganhar?
Cada stakeholder tem um motivador claro (ROI - Retorno sobre o Investimento) para financiar ou apoiar esta arquitetura:
1. Logística/Supply Chain: Redução drástica do custo de Logística Reversa e Reentregas. Cada vez que o caminhão vai à casa do cliente e ele não está, a empresa perde dinheiro (combustível, tempo do motorista, espaço no caminhão). O agendamento assertivo minimiza esse desperdício.
2. Customer Experience (CX): Redução do volume de chamados no SAC (ex: "Onde está meu pedido?"). O rastreamento em tempo real empodera o cliente (Self-Service), aumentando o NPS (Net Promoter Score) e reduzindo o custo da operação de call center.
3. Transportadoras (3PL): Aumento da produtividade (mais pacotes entregues por rota com sucesso na primeira tentativa) e previsibilidade operacional.
9. Quem são os usuários (Atores do Sistema)?
Os usuários são aqueles que interagem diretamente com os canais da nossa plataforma:
1. O Consumidor Final (Shopper): A pessoa que comprou o produto no e-commerce (ex: A Mariana do nosso Storytelling).
2. O Entregador (Motorista/Entregador Autônomo): A pessoa física no veículo, usando o aplicativo móvel (Motorista App) para ler pacotes, receber rotas e transmitir o GPS.
3. O Operador de Torre de Controle (Dispatcher): O funcionário da transportadora ou do e-commerce que monitora o painel web (Dashboard) para acompanhar o progresso das rotas em tempo real e intervir em exceções (ex: caminhão quebrou).
10. O que eles estão tentando realizar?
1. Consumidor Final: Quer eliminar a ansiedade. Ele tenta agendar um dia/turno que se encaixe na sua rotina e, no dia da entrega, quer acompanhar o veículo no mapa para saber o momento exato de descer na portaria ou pedir para alguém receber o pacote.
2. Entregador: Tenta finalizar sua rota o mais rápido possível e com o menor número de falhas de entrega, pois ele geralmente ganha por pacote entregue com sucesso. Ele precisa de um app rápido para roteirizar (qual o próximo destino ótimo) e comprovar a entrega (bipar o pacote, colher assinatura digital).
3. Operador de Torre: Tenta garantir o SLA (Acordo de Nível de Serviço). Ele usa a plataforma para reagir a alertas automáticos (ex: motorista parado há mais de 30 minutos, rota com risco de atraso) e redistribuir pacotes se necessário.
11. Qual o pior que pode acontecer? (O Cenário de Desastre)
O pior cenário técnico com impacto catastrófico no negócio seria um Efeito Cascata de Indisponibilidade na Ingestão de Dados somado a uma Falha de Sincronismo (Split-Brain) com o Legado.
O que isso significa na prática?
Imagine a semana da Black Friday. A plataforma de rastreamento em tempo real (Kafka/Microserviços) não suporta o volume de 50.000 entregadores enviando GPS a cada 5 segundos. A camada de ingestão cai (DDoS interno).
1.	O Entregador fica "cego": O aplicativo dele trava, ele não consegue dar "baixa" nos pacotes entregues nem ver a próxima rota otimizada. Os caminhões param na rua.
2.	O Cliente fica furioso: O mapa no aplicativo do consumidor trava (o caminhão não se move há horas). O cliente liga em massa para o SAC do e-commerce.
3.	O Legado dessincroniza: Sem receber os eventos em tempo real, o sistema Core (WMS/ERP) não sabe o que foi entregue e o que voltou.
O resultado financeiro: Milhões em custos de reentrega, multas por quebra de SLA, colapso do Call Center (custo de atendimento nas alturas) e danos incalculáveis à reputação da marca (reclamações públicas no ReclameAqui/Redes Sociais).

12. Desenhe uma arquitetura (Modelo Freeform - Versão inicial)
INSERIR IMAGEM

13. Faça uma descrição de cada um dos componentes que você desenhou
Para que a arquitetura funcione com alta disponibilidade e baixa latência, separamos as responsabilidades. Abaixo detalho o papel de cada componente do diagrama:
1. App / Web App do Cliente (Frontend do Consumidor):
É a interface onde o cliente (Mariana) interage. Tem duas funções principais: acessar o calendário para realizar o Agendamento e abrir a visualização do Mapa em Tempo Real no dia da entrega, mantendo uma conexão persistente (WebSocket ou SSE) para ver o carrinho se movendo.
2. App do Entregador (Frontend do Motorista):
Aplicativo móvel focado em produtividade. Possui capacidade Offline-First (armazena dados se a internet cair). Sua principal função, arquiteturalmente falando, é ser um "emissor contínuo" de coordenadas GPS (Latitude, Longitude, Timestamp, Bateria) e servir para a leitura (bipagem) de códigos de barras na entrega.
3. API Gateway:
O "porteiro" da nossa plataforma. Ele centraliza toda a entrada de requisições. Suas responsabilidades incluem: autenticação (verificar se o token do motorista ou cliente é válido), roteamento para os microsserviços corretos e terminação de conexões em tempo real (WebSockets).
4. Event Broker / Mensageria (Ex: Apache Kafka ou RabbitMQ):
O amortecedor técnico da arquitetura. Como teremos milhares de motoristas enviando GPS a cada 5 segundos, não podemos salvar isso direto em um banco de dados relacional. O Broker recebe essa avalanche de eventos (Tópico de GPS) de forma extremamente rápida, enfileira e permite que outros serviços consumam no seu próprio ritmo, evitando que o sistema caia (mitigando o Risco 1).
5. Serviço de Rastreamento e ETA (Tracking Service):
O "cérebro" do tempo real. Ele consome os eventos de GPS do Broker de Mensageria, suaviza a rota (interpolação), calcula o Tempo Estimado de Chegada (ETA) com base no trânsito e atualiza as coordenadas no Cache Geospacial. É ele quem "empurra" a nova posição do motorista de volta para o App do Cliente.
6. Serviço de Agendamento e Roteirização (Scheduling Service):
Responsável pelas regras de negócio mais complexas. Ele gerencia as janelas de disponibilidade, aplica o cut-off time (limite de horário para reagendar) e garante que, se o cliente mudar a entrega de terça para quinta, o pedido seja realocado na rota do caminhão correto, salvando essa alteração no Banco Relacional.
7. Serviço de Notificação:
Componente assíncrono que dispara avisos vitais. Exemplo: "Seu motorista está a 2km de distância", utilizando integrações de terceiros (como Twilio para SMS ou Firebase Cloud Messaging para Push Notifications).
8. Anti-Corruption Layer - ACL (Camada de Anticorrupção):
Peça fundamental para o isolamento. Os sistemas legados do e-commerce (ERP/WMS) falam "línguas" antigas (arquivos noturnos, tabelas gigantes). A ACL traduz esses arquivos estáticos em eventos modernos para a nossa plataforma (ex: transforma uma linha de Excel em um evento "Nova Rota Criada"). Ela protege nossa arquitetura moderna de ser "contaminada" pelas restrições do legado.
9. Bancos de Dados - CQRS (Segregação de Responsabilidade):
•	Cache Geospacial (Ex: Redis): Focado apenas em leitura e escrita ultrarrápida (em milissegundos). Guarda apenas a última posição conhecida de cada motorista. É volátil e feito para o tempo real.
•	Banco de Dados Relacional (Ex: PostgreSQL): Focado em integridade e transações (ACID). Guarda o histórico de pedidos, tabelas de clientes, janelas de agendamento e logs de auditoria.



14. Descreva requisitos que você considera importantes e por quê? (Mínimo 5)
Para que a nossa plataforma de Last-Mile cumpra a promessa de previsibilidade e rastreamento em tempo real (reduzindo a ansiedade de Mariana e o custo do e-commerce), os seguintes requisitos não-funcionais (NFRs) e de negócio são inegociáveis:
1.	Baixa Latência no Rastreamento (NFR - Performance):
•	O que é: O tempo entre o dispositivo do motorista emitir uma coordenada GPS e essa posição ser renderizada no mapa do cliente não pode ultrapassar 3 segundos.
•	Por que é importante: Se a latência for alta (ex: 30 segundos), o cliente verá o ícone do caminhão dobrando a esquina muito depois de o motorista já ter tocado a campainha. Isso destrói a percepção de "tempo real" e a confiança no produto, gerando os mesmos problemas do modelo antigo.
2.	Alta Capacidade de Ingestão e Enfileiramento (NFR - Escalabilidade):
•	O que é: O sistema deve ser capaz de receber e enfileirar até 50.000 eventos de GPS por segundo sem perda de dados ou degradação do banco de dados principal.
•	Por que é importante: Entregadores são emissores implacáveis de dados. Se o tráfego de rede travar, os pacotes se acumulam. Se a nossa porta de entrada (API/Mensageria) não aguentar o tranco, derrubaremos o serviço de agendamento também, paralisando a operação logística.
3.	Garantia de Ordem de Eventos Temporais (NFR - Integridade):
•	O que é: O sistema deve processar as coordenadas GPS estritamente na ordem cronológica (Timestamp) em que foram geradas pelo dispositivo do motorista, mesmo que cheguem fora de ordem devido a problemas de rede.
•	Por que é importante: Se o motorista passou pelo Ponto A às 10:00 e pelo Ponto B às 10:01, e o sistema processar o Ponto B antes do A, o cliente verá o caminhão "andando para trás" no mapa. O motor de tempo real precisa saber descartar coordenadas antigas atrasadas.
4.	Isolamento do Legado (Requisito Arquitetural):
•	O que é: Nenhuma requisição de tempo real (visualização de mapa ou alteração rápida de data) pode fazer consultas diretas síncronas ao banco de dados do ERP/WMS do E-commerce.
•	Por que é importante: Sistemas legados de e-commerce não foram feitos para escalar a nível de "refresh" a cada 5 segundos. Se a nossa plataforma bater direto no ERP para checar o status do pedido, o ERP cairá, afetando toda a cadeia de suprimentos da empresa, não só as entregas.
5.	Janela de Corte Rígida - Cut-off Time (Requisito de Negócio/Regra):
•	O que é: O cliente só pode reagendar ou confirmar uma entrega até as 20:00h do dia anterior ao despacho planejado. Após esse horário, a interface de reagendamento deve ser bloqueada com uma mensagem clara.
•	Por que é importante: Os algoritmos de roteirização do caminhão (otimização de rota, cálculo de volume, ordem de carregamento das caixas) rodam de madrugada. Se permitirmos que o cliente mude a data na manhã da própria entrega, destruiremos a eficiência logística e o caminhão sairá com espaço ocioso (prejuízo).

15. Sobre o que o diagrama ajuda você a raciocinar/pensar?
O diagrama inicial (Passo 12) ajuda a equipe a raciocinar principalmente sobre Fluxos e Fronteiras (Boundaries):
•	Ajuda a visualizar nitidamente a divisão entre o mundo de Alta Frequência/Volátil (os Apps disparando GPS no lado esquerdo superior) e o mundo Estático/Batch (os sistemas Legados no canto inferior direito).
•	Facilita a discussão sobre onde aplicar escalabilidade. Olhando para o diagrama, fica claro que o "Serviço de Rastreamento" precisará de muito mais instâncias de servidores (autoscaling) do que o "Serviço de Notificação".
•	Foca a mente no Caminho Feliz da Informação: O GPS nasce no motorista, bate no API Gateway, é amortecido pela Mensageria, processado pelo Motor de Rastreamento e devolvido via WebSockets para o cliente.
16. Quais são os padrões essenciais no diagrama?
Aplicamos padrões (Design Patterns) clássicos de arquitetura distribuída:
1.	API Gateway Pattern: Centraliza a segurança, a terminação SSL e o controle de acesso (Throttling) antes de expor os microsserviços ao mundo exterior.
2.	Event-Driven Architecture (Mensageria): O uso do Event Broker (ex: Kafka) para desacoplar quem gera a informação de quem a processa, permitindo lidar com picos massivos de carga (GPS) sem derrubar o banco de dados.
3.	Anti-Corruption Layer (ACL): Padrão do Domain-Driven Design (DDD). O componente ACL atua como um tradutor, protegendo nossa arquitetura moderna de microsserviços de precisar conhecer o banco de dados ou a estrutura antiquada de um ERP legado de terceiros.

17. Existem padrões ocultos?
Sim, no desenho simplificado, alguns padrões técnicos ficam subentendidos dentro das caixinhas (são implementações táticas):
•	CQRS (Command Query Responsibility Segregation) Oculto: Embora não esteja desenhado com caixas separadas para leitura/escrita, a separação entre o "Cache Geospacial em Memória" (Redis para ler rápido a posição) e o "Banco Relacional" (PostgreSQL para salvar o estado consolidado da rota) demonstra que estamos separando os motores de leitura em tempo real dos motores de persistência forte.
•	Circuit Breaker Oculto: Entre a camada de Anticorrupção (ACL) e o Sistema Legado (ERP). Se o ERP cair, a nossa ACL não pode ficar travada esperando resposta; ela deve "abrir o circuito" e enfileirar as atualizações para enviar depois, mantendo a nossa plataforma de Last-Mile viva para o usuário final.




18. Qual é o Metamodelo?
O metamodelo é o "vocabulário" ou a gramática que usamos para construir o diagrama. Ele define quais tipos de elementos existem e como eles se relacionam. No nosso diagrama inicial (Freeform), utilizamos um metamodelo simplificado baseado em conceitos de arquitetura de sistemas distribuídos, contendo os seguintes elementos e relações:

Elementos & Entidades:
•	Atores/Pessoas: Representam os usuários finais (Cliente Final, Motorista).
•	Aplicações/Frontends: As interfaces de interação (App Cliente, App Motorista).
•	Sistemas Externos/Legados: Caixas pretas fora do nosso controle direto (ERP/WMS do E-commerce).
•	Componentes de Borda/Infraestrutura: Elementos de roteamento e comunicação (API Gateway, Event Broker/Mensageria).
•	Microsserviços/Processamento: Unidades lógicas de negócio e processamento em tempo real (Serviço de Rastreamento, Serviço de Agendamento, Serviço de Notificação, ACL).
•	Repositórios de Dados: Onde a informação é persistida (Cache Geospacial, Banco Relacional).

Relações & Conexões:
•	Comunicação Síncrona (Linhas contínuas com setas duplas ou simples): Requisições diretas de requisição/resposta (ex: REST, WebSockets entre App e Gateway).
•	Comunicação Assíncrona/Eventos (Linhas que apontam para o Broker ou tracejadas): Fluxos de dados onde o emissor não espera resposta imediata (ex: Tópico de GPS, notificações push).
•	Integração de Dados (Linhas para bancos ou legados): Leitura, gravação ou consumo de lotes (batch).


19. Pode ser discernido no diagrama único?
Sim, mas com limitações inerentes ao formato Freeform.
No nosso diagrama inicial (Passo 12), o metamodelo pode ser deduzido visualmente pelo formato dos ícones (ex: cilindros para bancos de dados, bonecos para atores) e pelos rótulos nas setas (ex: "REST & WebSockets", "Consome Lotes / EDI").

No entanto, em um único diagrama de nível tão alto, não conseguimos discernir perfeitamente as nuances tecnológicas profundas. Por exemplo:
•	Vemos uma linha dizendo "Tópico: gps_events" apontando para a Ingestão, o que sugere um modelo assíncrono (Publish/Subscribe), mas o diagrama único não mostra como o serviço de Rastreamento consome isso (se em lote, um a um, ou via streaming contínuo).
•	Vemos que a ACL conversa com o Legado, mas não sabemos se é via API SOAP, acesso direto a banco ou leitura de arquivos em um servidor FTP.

É por isso que, mais à frente, precisaremos "dar zoom" usando o C4 Model (Passos 26 a 29) para revelar esses detalhes.

20. O diagrama está completo?
Não. E isso é intencional para esta fase do projeto.
Um diagrama Freeform inicial (Nível de Contexto/Visão Geral) nunca deve estar 100% completo com todos os detalhes técnicos, senão ele se torna ilegível para stakeholders de negócio (como Diretores de Logística ou CX).

O que está faltando deliberadamente:
•	Segurança (Identity and Access Management - IAM): Não mostramos onde os tokens JWT são validados (ex: um servidor Keycloak ou Auth0), apenas assumimos que o API Gateway faz esse papel de "borda".
•	Observabilidade e Monitoramento: Não há caixas mostrando onde os logs, métricas (Prometheus/Grafana) e traces distribuídos (Jaeger) são armazenados. Em um sistema de tempo real, monitorar a latência é vital, mas poluiria este primeiro desenho.
•	Processos em Background (Workers/Crons): Não detalhamos o motor exato que roda de madrugada para calcular a rota do caminhão com base nos novos agendamentos; ele está abstraído dentro do "Serviço de Agendamento e Roteirização".
Ele está "completo o suficiente" para comunicar a proposta de valor e a arquitetura macro, mas incompleto do ponto de vista de implementação para um desenvolvedor.

21. Poderia ser simplificado e ainda assim ser eficaz?
Sim. Se o objetivo fosse apresentar esta arquitetura exclusivamente para o Board de Diretores (pessoas não-técnicas focadas apenas em negócio e ROI), poderíamos simplificar o diagrama agrupando componentes complexos.

Como simplificaríamos para nível executivo:
1.Agrupar a Infraestrutura: Removeríamos as caixas separadas do "API Gateway", "Event Broker", "Cache Geospacial" e "Banco Relacional".
2. Criar uma "Caixa Preta" de Valor: Tudo isso viraria uma única grande caixa chamada "Motor de Inteligência e Tempo Real (Last-Mile)".
3. Focar nos Atores e no Legado: O diagrama mostraria apenas os Apps (Cliente e Entregador) enviando dados para esse "Motor", e o "Motor" conversando com o "ERP do E-commerce".

Essa versão simplificada seria eficaz para obter a aprovação do orçamento do projeto (porque mostra claramente quem se conecta onde), mas seria inútil para a equipe de engenharia começar a construir, pois esconderia os desafios reais (como o gargalo de ingestão de GPS).


22. Houve alguma discussão importante que vocês tiveram como equipe?
Sim, a discussão mais acalorada da equipe (engenharia vs. produto) girou em torno do Grau de Liberdade do Agendamento vs. Eficiência Logística.
•	A visão de Produto (Customer Experience): Queria permitir que o cliente final pudesse reagendar a entrega até as 08:00 da manhã do próprio dia da rota, alegando máxima conveniência para o usuário.
•	A visão de Engenharia/Logística: Argumentou que o roteamento de um caminhão com 150 pacotes leva horas para ser calculado (problema matemático complexo do caixeiro viajante e volumetria) e os caminhões são carregados de madrugada.
O Consenso: Após debatermos os riscos de "Colapso da Malha" (Risco 5, mapeado no Passo 4), a equipe entrou em um acordo arquitetural e de negócio: implementamos a Janela de Corte Rígida (Cut-off Time) às 20h do dia anterior. A interface do App do Cliente refletirá essa regra bloqueando alterações de última hora, protegendo a rentabilidade da transportadora parceira.

23. Que decisões sua equipe teve dificuldade para tomar?
A escolha do Protocolo de Comunicação em Tempo Real entre o nosso Backend (Serviço de Rastreamento) e o App do Cliente.
Estávamos divididos entre três tecnologias:
1.	Short Polling (REST tradicional a cada 10s): Muito fácil de implementar, mas faria um ataque DDoS nos nossos próprios servidores com milhões de requisições inúteis quando o caminhão estivesse parado no trânsito.
2.	Server-Sent Events (SSE): Excelente para streaming unidirecional (só o servidor envia dados de GPS para o mapa do cliente), leve e roda sobre HTTP simples.
3.	WebSockets: Conexão bidirecional real, extremamente rápida, mas pesada para manter milhares de conexões abertas no API Gateway (exige balanceadores de carga muito caros e infraestrutura dedicada para gerenciar conexões persistentes).
A Decisão: Tivemos muita dificuldade, mas optamos por Server-Sent Events (SSE). Como o cliente não envia dados para o mapa (ele apenas consome o GPS do motorista), o SSE atendeu 100% ao requisito de latência sem a complexidade de manter o canal bidirecional do WebSocket.

24. Que decisões foram tomadas sob incerteza?
A decisão de adotar uma Arquitetura Offline-First integral no App do Entregador (usando SQLite local para armazenar os pacotes da rota e as coordenadas de GPS quando não há internet).
•	A Incerteza: Não tínhamos dados reais e massivos sobre a qualidade do sinal 4G/5G das transportadoras parceiras nas periferias e estradas rurais brasileiras. Além disso, não sabíamos se os smartphones antigos e básicos dos entregadores suportariam rodar um banco de dados local consumindo bateria o dia todo.
•	A Aposta: Tomamos a decisão sob essa incerteza técnica assumindo que "é melhor o mapa do cliente atrasar 5 minutos e sincronizar depois, do que o motorista ficar impossibilitado de trabalhar (dar baixa em um pacote) por estar em um subsolo sem sinal".

25. Houve algum ponto de decisão sem retorno que o forçou a desistir de uma determinada escolha?
Sim, enfrentamos um "Point of No Return" na Integração com o Legado (ERP do E-commerce).
Inicialmente, planejamos que nossa plataforma "puxaria" os dados do legado através de chamadas de API (Polling). Nossa ideia era que o Serviço de Agendamento batesse no ERP a cada minuto perguntando: "Tem pacote novo pronto para despachar hoje?"
•	O problema: Descobrimos na prova de conceito (PoC do Passo 5) que o banco de dados principal (Oracle antigo) do ERP do cliente não suportaria milhares de queries de "polling" por minuto. Ele começou a enfileirar locks (travamentos) e quase derrubou o faturamento da empresa inteira.
•	A Desistência: Fomos forçados a desistir totalmente dessa abordagem síncrona. Tivemos que voltar à prancheta, construir a Anti-Corruption Layer (ACL) pesada, e exigir que o Legado enviasse arquivos em lote (Batch/EDI) de madrugada, ou publicasse eventos em uma fila (Webhook/Kafka) quando uma nota fiscal fosse emitida, invertendo a responsabilidade. Nunca mais faríamos polling no banco do ERP.

26. Desenhe 3 Arquiteturas com o projeto que você desenvolveu na aula em cada uma das camadas do C4 (Código Mermaid abaixo)
INSERIR IMAGEM 

27. Nível 1: Contexto (System Context Diagram)
INSERIR IMAGEM

28. Nível 2: Container (Container Diagram)
Inserir imagem

29. Nível 3: Componente (Component Diagram)
INSERIR IMAGEM

Link do Video Apresentação no Google Drive:
https://drive.google.com/file/d/1orXIVn1xNiI8a6QXscXGkWrtQB733DGq/view?usp=sharing
