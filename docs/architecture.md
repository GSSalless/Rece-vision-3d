# Arquitetura proposta

Status: proposta inicial, sujeita a validação no hardware.

## Stack
- Unity 6 LTS, C#, Universal Render Pipeline (URP).
- OpenXR, XR Interaction Toolkit e Meta XR SDK apenas quando necessário.
- Android SDK/NDK via Unity Hub; builds ARM64 separados para Android mobile e Quest.
- Blender para modelagem, QGIS/GDAL para dados geográficos, OpenStreetMap e modelos digitais de elevação (SRTM/Copernicus DEM), respeitando licenças e atribuições.
- Backend Node.js LTS + TypeScript + Fastify; REST e WebSocket.
- PostgreSQL/PostGIS para circuitos e metadados; armazenamento de objetos para replays; Redis opcional para distribuição ao vivo.
- Docker Compose para desenvolvimento; GitHub Actions para CI e testes; Unity Test Framework e Vitest.

## Fluxo
OpenF1 ou replay -> adaptador de ingestão -> normalização e relógio de sessão -> armazenamento/buffer -> WebSocket -> cliente Unity -> interpolação -> renderização.
O backend guarda credenciais; nunca distribuí-las no APK. Usar TLS, limites de requisição, reconexão e snapshots. Validar autorização de redistribuição antes de disponibilizar dados ao público.

## Modelo
Sessão, circuito, piloto, amostra de posição (timestamp, x, y, z, fonte), telemetria (velocidade, marcha, RPM, freio, DRS), classificação e eventos. Separar tempo da fonte, chegada e exibição. Tratar lacunas, dados fora de ordem e perda de conexão. Não inventar posições ou telemetria ausentes.

## Circuitos
Converter coordenadas para referencial local em metros; alinhar amostras ao traçado e validar altitude, escala e sentido. Dados de elevação públicos não garantem precisão de engenharia. Interpolar posições com buffer ajustável e indicar atraso/estimativas. Meta inicial: 72 FPS no Quest, a validar; mobile 30–60 FPS conforme dispositivo.

## Decisão confirmada: geração semiautomática de circuitos reais
Desenvolver o pipeline reutilizável diretamente sobre um circuito real, sem circuito fictício intermediário. Interlagos é a referência inicial proposta. Importar traçado, relevo e geometria disponível; converter para coordenadas locais; gerar malha da pista e terreno; permitir correção manual de largura, zebras, boxes, elevações e acabamento; alinhar telemetria histórica; exportar assets Unity e metadados versionados. Validar escala, continuidade, alinhamento, desempenho e licenças. Não presumir que dados públicos contêm todos os detalhes. Expandir para outros circuitos pelo mesmo pipeline; cobertura necessária ao lançamento ainda pendente.

## Quest 3 — realidade mista obrigatória
Usar OpenXR e extensões Meta compatíveis para passthrough, hand tracking, pinch e ancoragem espacial. Maquete world-locked durante a sessão; manipulação explícita por gesto, sem mover junto à cabeça. Oferecer controles alternativos, reposicionamento e recuperação de tracking. Não acessar imagens da sala além do necessário; respeitar permissões e limites físicos. Persistência de âncora entre sessões ainda não definida. Validar SDK e desempenho em hardware físico.

## Independência de fornecedores e licenciamento
Implementar interface de provedores para OpenF1, FastF1 (candidato histórico), fixtures sintéticas e futuro fornecedor autorizado; normalizar para contrato interno de sessões, posição e telemetria, com capacidades e proveniência por fonte. Jolpica pode complementar metadados, não oferece telemetria live e restringe uso comercial. Não presumir que licença de código concede direitos sobre dados. Não publicar dados brutos no GitHub. Validar termos antes de testes e obter autorização adequada antes de distribuição pública/comercial. Referências: https://openf1.org/ ; https://github.com/jolpica/jolpica-f1/blob/main/TERMS.md ; https://www.formula1.com/en/information/guidelines.4EOKE9RRqevL4niTK9kWyt . Não foi identificada fonte gratuita com autorização comercial explícita para telemetria completa live.

## Distribuição de assets 3D
Usar Unity Addressables com catálogo remoto versionado e armazenamento de objetos/CDN, bundles compatíveis com cada build Android/Quest, manifesto com tamanho, versão, integridade e compatibilidade. Cache local, download retomável quando suportado, tratamento de falta de espaço e rede, atualização segura e exclusão. Primeiro catálogo contém um circuito. Não incluir assets de todos os circuitos no APK. Validar versões e custos antes de produção.
