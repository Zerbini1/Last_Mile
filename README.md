# Last Mile Tracking

**Status:** Planejado
**Stack:** Kafka | PySpark | MongoDB | Streamlit

## Visão Geral
Pipeline de monitoramento logístico "Last Mile" em tempo real. O sistema rastreia frotas de entrega na região metropolitana de Vitória-ES, calculando distâncias dinâmicas e estimativas de chegada (ETA) utilizando processamento de stream geoespacial.

## O Problema de Negócio
A falta de visibilidade na etapa final da entrega gera ineficiência operacional e insegurança para o cliente. O objetivo é transformar coordenadas GPS brutas em inteligência de rota e previsibilidade em tempo real.

## Arquitetura da Solução
1.  **Telemetria (Producer):** Script simulando deslocamento GPS real (Latitude/Longitude).
2.  **Mensageria (Kafka):** Ingestão de coordenadas em tópicos de baixa latência.
3.  **Processamento (PySpark):**
    * Cálculo de distância via Fórmula de Haversine.
    * Detecção de eventos de proximidade.
4.  **Estado (MongoDB):** Armazenamento do último estado conhecido da frota.
5.  **Visualização (Streamlit):** Mapa interativo consumindo dados em tempo real.

## Tecnologias
* **Python & Folium:** Simulação e renderização de mapas.
* **Apache Kafka:** Ingestão de telemetria.
* **PySpark:** Cálculos matemáticos em streaming.
* **MongoDB:** Banco de dados orientado a documentos.