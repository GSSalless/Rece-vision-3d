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
