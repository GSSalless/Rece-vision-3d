# Roadmap

1. Validar APIs: OpenF1 histórico, cobertura, frequência, coordenadas, termos, custo e latência do plano ao vivo. FastF1 como alternativa de pesquisa histórica; feed oficial não documentado apenas para investigação autorizada, sem dependência de produção.
2. Prototipar Interlagos com traçado e relevo; testar alinhamento e escala.
3. Construir replay determinístico e adaptador de telemetria com fixtures sintéticas.
4. Implementar cliente Unity mobile e Quest OpenXR; validar desempenho no Quest 3 físico.
5. Implementar classificação, seleção de piloto e telemetria.
6. Testar reconexão, atraso, dados ausentes e conforto VR.
7. Validar direitos e custos; integrar e validar o modo ao vivo após autorização adequada, antes do lançamento do MVP.

Critérios de aceite do MVP: instalar ambos os APKs, reproduzir sessão histórica sincronizada, exibir posições e telemetria disponíveis sem inventar dados, pausar e buscar no replay, identificar falhas de conexão e medir desempenho.

Decisões pendentes: versões exatas dos SDKs, fornecedor de dados ao vivo, hospedagem, licença do código, design visual, modelo comercial e orçamento.

## Escopo confirmado
O MVP contém exclusivamente modo mesa, com circuito 3D, carros realistas, identificação por bandeira e nome, zoom, rotação e seleção para telemetria. Câmeras espectador, perseguição e cockpit ficam fora do MVP. Validar legibilidade dos rótulos e desempenho no Quest 3 e Android.

## Critério adicional obrigatório do MVP
Entregar live e replay no mesmo modo mesa. Replay é marco técnico inicial; o lançamento requer validação do live, direitos de dados e cobertura de circuitos definida. Testar sessão indisponível, reconexão e indicação de atraso.

## Aceite adicional do MVP — Quest 3
Passthrough, maquete fixa no espaço, altura ajustável por pinça, visualização caminhando ao redor e painéis de classificação/telemetria. Testar perda de tracking, reposicionamento e conforto. Realidade mista não pode ser adiada para fase posterior.
