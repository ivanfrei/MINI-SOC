# Mini SOC

Laboratório de Security Operations Center construído em um MacBook Pro 13 rodando Linux Mint, com o objetivo de aprender monitoramento, análise de eventos e detecção de ameaças na prática.

## Arquitetura

```mermaid
flowchart LR
    A["MacBook Pro 13 - Linux Mint 22.3"]
    B["wlp2s0 - Wi-Fi 192.168.3.0/24"]
    C["enp1s0f0 - rede de teste isolada"]
    D["Suricata - modo IDS"]
    E["eve.json"]
    F["Grafana"]
    G["Logs do host - auth.log e syslog"]
    H["Dashboards - alertas e eventos"]
    A --> B
    A --> C
    C --> D
    D --> E
    E --> F
    A --> G
    G --> F
    F --> H
```
O sensor escuta em uma interface isolada, sem tocar na rede doméstica. Os eventos do Suricata e os logs do host convergem no Grafana, que é a camada de visualização.

## Stack

| Componente | Papel | Status |
|---|---|---|
| Suricata | IDS, captura e detecção | Planejado |
| Grafana | Visualização e dashboards | Planejado |
| ET Open | Conjunto de regras | Planejado |
| Linux Mint 22.3 | Sistema base | Pronto |

## Escopo

**Fase 1 — camadas 1 e 2 (até 01/02/2027)**
- Suricata coletando e gerando eventos
- Grafana lendo esses eventos
- Coleta de logs do host

**Fase 2 — sem data**
- Correlação entre eventos de rede e de host
- Mapeamento dos alertas para MITRE ATT&CK

## Documentação

- [Diário de bordo](docs/diario.md) — registro de cada etapa, decisões e problemas
- [Relatórios de incidente](relatorios/) — análises de alertas investigados

## Como rodar

Instruções de instalação e execução serão adicionadas conforme as camadas forem implementadas.
