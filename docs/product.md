# Produto

RaceVision 3D é uma experiência independente de visualização de corridas com telemetria real, inicialmente voltada a fãs de automobilismo e realidade virtual.

## Experiências
- MVP: exclusivamente modo mesa 3D.
- Espectador, perseguição e cockpit: versões posteriores.

## Telas propostas
1. Seleção de sessão: histórico ou ao vivo, quando disponível.
2. Seleção de circuito e carregamento.
3. Corrida: mapa 3D, classificação, controles de câmera, indicador de atraso.
4. Piloto: velocidade, marcha, RPM, DRS e dados disponíveis.
5. Replay: pausa, velocidade, linha do tempo.
6. Configurações: gráficos, conforto VR, controles e acessibilidade.
No Quest, priorizar mesa estável, controles por raio e câmera estacionária; movimento artificial opcional.

## MVP
Interlagos, uma sessão histórica, todos os carros com dados disponíveis, carros visualmente realistas conforme direitos de uso, replay sincronizado, exclusivamente modo mesa, classificação e seleção de piloto. Android e Quest com builds distintos. Depois validar ingestão ao vivo e ampliar circuitos.
Fora do MVP: multiplayer, iOS, modelos licenciados e transmissão audiovisual.

## Restrições
Não afiliado à Fórmula 1. Verificar licenças, marcas, dados, mapas e redistribuição comercial antes de lançar. Não publicar segredos nem dados brutos sem autorização.

## Requisitos confirmados pelo fundador — MVP
Circuito 3D com relevo, carros realistas, bandeira da nacionalidade e nome do piloto acima de cada carro. Interface limpa, zoom, rotação e seleção individual. Ao selecionar, mostrar velocidade e demais dados disponíveis; ocultar detalhes quando não selecionado. Não inventar telemetria. Formato do nome e comportamento de sobreposição ainda a definir. Android e Quest 3. Não implementar espectador, perseguição ou cockpit no MVP. Fidelidade de pinturas e marcas condicionada a direitos de uso.

## Decisão confirmada — Live e Replay
Ambos são requisitos do MVP de lançamento. Replay histórico é a primeira etapa de implementação, não o limite do MVP. Sem sessão ao vivo, oferecer replay acessível para experimentar o produto. Compartilhar motor 3D e esquema de dados; no replay, pausa, busca temporal e velocidade; no live, indicar atraso, conexão e indisponibilidade. A cobertura de circuitos ao vivo ainda precisa ser definida. Acesso e redistribuição de dados ao vivo são bloqueadores de lançamento, não motivo para simular dados como reais.

## Direção visual confirmada — maquete realista
O MVP deve apresentar uma maquete viva do circuito real, incluindo pista, relevo, zebras, boxes, arquibancadas, vegetação e edificações relevantes. Priorizar fidelidade reconhecível e interface limpa. Usar níveis de detalhe, instanciamento e iluminação otimizada conforme testes Android e Quest 3. Detalhes não disponíveis em fontes confiáveis devem ser tratados como aproximações visuais; marcas e assets sujeitos a direitos. Critério de aceite: circuito reconhecível, carros e rótulos legíveis e navegação fluida no hardware alvo. Não sacrificar estabilidade para obter detalhes decorativos.

## Escala dinâmica dos carros — decisão confirmada
Ampliar visualmente os carros quando a câmera estiver distante e retornar suavemente à escala real ao aproximar. Alterar apenas a representação visual, nunca coordenadas, velocidade, classificação ou geometria da pista. Ancorar cada modelo no ponto de posição real. Usar interpolação contínua, limites configuráveis e rótulos legíveis; testar sobreposição de carros próximos. Critérios de aceite: transição sem saltos, escala real de perto e identificação facilitada de longe. Limites e curva de escala serão calibrados no protótipo.

## Interface e realidade mista — decisão confirmada
HUD: topo com GP, volta, status e live/atraso; esquerda classificação recolhível; centro maquete; direita telemetria somente ao selecionar; base controles de visualização e replay. No Quest 3, realidade mista com passthrough é requisito do MVP: usuário vê a sala e TV física, posiciona maquete virtual em mesa ou altura ajustável, caminha ao redor e usa gestos de pinça. Painéis flutuantes recolhíveis. Não capturar nem retransmitir TV. Ajuste de posição, altura, rotação e escala são proposta de interação; validar ergonomia.

## Sincronização manual com TV — MVP confirmado
Permitir atraso adicional ajustável no live, inicialmente 0–120 segundos em passos de 1 segundo (faixa proposta, validar). Aplicar o mesmo relógio de apresentação a posições, classificação, telemetria e eventos, evitando spoilers nos painéis. Manter buffer temporal suficiente; indicar atraso adicional e atraso da fonte separadamente quando mensurável. Se o buffer for insuficiente, indicar carregamento ou indisponibilidade; nunca inventar dados. Aumentar atraso pode exigir espera; reduzir pode exigir busca temporal explícita. Não é possível adiantar dados ainda não recebidos. Controle acessível no Android e Quest. Testar alterações durante corrida, reconexão e coerência temporal.

## Modelo comercial confirmado
Replay gratuito permanentemente; live com sete dias gratuitos de experimentação e assinatura após o teste. Preço e renovação ainda pendentes. Replay sem cadastro; cadastro exigido para live. Teste de sete dias começa no primeiro acesso bem-sucedido a uma sessão ao vivo. Backend deve verificar direitos de acesso live, sem confiar no cliente; replay permanece acessível após expiração. Validar regras de cobrança das lojas Android e Quest, cancelamento e restauração de compras. Não lançar distribuição pública sem autorização de dados: OpenF1 informa que seus planos publicados são para uso pessoal e outros usos exigem contato sobre licenciamento (https://openf1.org/). Validar demanda e custos antes de definir preço.

## Ativação do teste — decisão confirmada
Replay gratuito sem cadastro. Solicitar cadastro ao acessar live. Iniciar sete dias corridos somente no primeiro acesso bem-sucedido a uma sessão ao vivo, não na instalação, cadastro ou tentativa frustrada. Backend registra início e expiração por conta de forma idempotente; reinstalação não reinicia teste. Após expiração, live exige assinatura e replay continua gratuito. Proposta técnica: mostrar prazo restante e não cobrar automaticamente sem consentimento. Validar integração com regras das lojas.

## Sessões confirmadas no MVP
Treinos livres, classificação, classificação Sprint, Sprint e corrida principal, em live e replay conforme cobertura autorizada. Não pressupor que todas as etapas têm Sprint. Separar protótipo privado de lançamento comercial; testar primeiro no Quest 3 do fundador. Licenciamento e preço ficam pendentes, sem contratar fornecedor comercial nesta fase.

## Internacionalização — decisão confirmada
MVP em português brasileiro, inglês e espanhol. Detectar idioma do dispositivo na primeira abertura e permitir alteração nas configurações, persistindo a escolha. Proposta técnica: Unity Localization, tabelas de strings e formatos locais; inglês como fallback para idiomas não suportados. Não traduzir nomes próprios de pilotos. Localizar menus, mensagens, erros, acessibilidade e informações comerciais. Testar ausência de traduções, textos longos e mudança de idioma em Android e Quest.

## Circuitos sob demanda — decisão confirmada
Começar com um único circuito real (Interlagos como referência proposta). Aplicativo inicial leve; baixar circuito ao selecionar sessão, exibir progresso, permitir cancelar/repetir, reutilizar cache e excluir nas configurações. Atualizar modelos individualmente. Sessões de circuitos não disponíveis devem indicar indisponibilidade; não prometer cobertura integral ao vivo no primeiro protótipo. Expandir catálogo progressivamente.

## Painel administrativo — MVP confirmado
Aplicação web React + TypeScript integrada ao backend Fastify. Gerenciar circuitos e versões de assets, sessões live/replay, estado dos provedores (latência, consumo, erros), usuários e direitos de acesso, testes e assinaturas, usuários simultâneos, downloads e saúde do servidor. Feature flags para habilitar/desabilitar funções. Autenticação administrativa, RBAC, auditoria de alterações, segredos somente no servidor e métricas agregadas. Não expor dados pessoais desnecessários. Critérios de aceite: publicar circuito versionado, habilitar sessão, consultar estado da ingestão, verificar acesso de usuário e alterar flag com auditoria. Proposta técnica: começar com operações essenciais, sem analytics avançado.

## Informações estratégicas — MVP confirmado
Exibir composto e idade dos pneus, diferenças de tempo, melhor volta, histórico de pit stops, tempos dos três setores, bandeiras e estados de Safety Car, evolução de posições, conforme disponibilidade da fonte. Usar classificação recolhível e painel de piloto selecionado; histórico em painel secundário (proposta). Todos os dados seguem relógio de apresentação live/replay e atraso manual. Identificar dados ausentes ou desatualizados, não inferir valores como fatos. Distinguir diferenças para líder e carro à frente; respeitar semântica de voltas perdidas e sessões sem corrida. Sem previsões ou IA estratégica no MVP. Testar mudanças de pneus, pit stops, bandeiras, sessões interrompidas e lacunas de dados.

## Áudio — opção B confirmada
MVP com áudio espacial 3D dos motores, sintetizado ou baseado em assets licenciados, controlado por RPM, velocidade e posição disponíveis. Não reproduzir áudio da transmissão. Volume independente e opção de silenciar. Proposta técnica: Unity AudioSource espacial e priorização de fontes próximas, com suavização e limite de vozes para desempenho. Sincronizar com relógio de apresentação; pausar no replay e tratar telemetria ausente sem alegar fidelidade sonora real. Testar Quest e Android. Efeitos ambientais e alertas sonoros ficam fora do MVP.

## Identidade visual — opção C confirmada
Estética minimalista espacial, painéis translúcidos, cantos arredondados, tipografia limpa e poucos elementos simultâneos. Priorizar a maquete e a legibilidade sobre decoração; evitar neon e excesso de informação. Adaptar transparência e contraste ao passthrough e ao Android; oferecer fundo mais opaco quando necessário. Proposta técnica: tokens compartilhados de tipografia, espaçamento, cores semânticas e estados de interação; não depender apenas de cor para sinalizar eventos. Validar leitura à distância, textos localizados e alvos de interação por toque/pinça. Paleta, fonte e medidas exatas pendentes de protótipo visual.

## Seleção e acompanhamento de piloto — decisão confirmada
Classificação à esquerda no estilo transmissão; selecionar qualquer nome destaca imediatamente o carro correspondente na maquete e abre telemetria à direita. Disponibilizar botão de foco/zoom à direita para aproximar e acompanhar o piloto mantendo perspectiva de mesa. Não iniciar zoom automaticamente ao selecionar. Proposta de interação: botão voltar à visão geral e cancelar acompanhamento; seleção única, toque direto no carro também permitido. No Quest, manter maquete ancorada e evitar movimento artificial da cabeça/câmera; foco por ampliação ou destaque local, a validar no protótipo. Se posição indisponível, informar e não inventar localização. Testar seleção, troca de piloto, zoom, retorno, classificação dinâmica e perda de dados. Não implementar câmera de perseguição ou cockpit no MVP.

## Clima — decisão confirmada
Efeitos visuais de chuva, pista molhada e iluminação dinâmica baseada em clima ficam fora do MVP para acelerar a entrega. Não bloquear o protótipo por esses efeitos.
