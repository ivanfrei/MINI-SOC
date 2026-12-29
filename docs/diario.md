# 2026-12-29 — Camada 1: o sensor acordou

Hoje o Mini SOC deixou de ser plano e virou coisa que roda.

## O que foi feito

Instalei o Suricata 7.0.3 pelo apt (Linux Mint, base Ubuntu). Descobri que a interface de rede é a `wlp2s0` — Wi-Fi, sem cabo, como tinha decidido antes — e apontei o `suricata.yaml`, bloco `af-packet`, pra ela.

O primeiro `suricata -T` deu exit 1. Não era erro de configuração: em Suricata 7, rodar o teste sem nenhuma regra carregada conta como falha. O aviso era claro — `No rule files match the pattern /var/lib/suricata/rules/suricata.rules`.

Rodei o `suricata-update` sem sudo e ele baixou tudo (69.764 regras das ET Open) mas não conseguiu gravar: `Output directory is not writable`. Com sudo, foi. O teste seguinte passou: 53.781 regras carregadas, 0 falhas, `Configuration provided was successfully loaded. Exiting.`

Subi o serviço e deixei o `eve.json` aberto com `tail -f`. Rodei `curl https://example.com` e o log encheu: DNS query e answer, handshake TLS 1.3 com SNI e JA3. O `stats` mostrou 5.402 pacotes capturados, 0 descartados, 0 erros.

O primeiro alerta apareceu sozinho, e não foi ataque: `ET INFO Spotify P2P Client` (sid 2027397), classificação *Not Suspicious Traffic*. É o Spotify se anunciando em broadcast na rede local. Mas provou o ciclo inteiro: pacote saiu, regra casou, linha foi escrita no `fast.log`.

## Pontos de atenção

- **Alerta não é ataque.** A maioria vai ser falso positivo ou tráfego legítimo marcado como informativo. Antes de tratar como incidente, olhar a classificação e a prioridade da regra.
- **`-T` testa configuração, não captura.** Se o teste passar e o `eve.json` ficar mudo, o problema está no serviço ou na interface, não no YAML.
- **`kernel_drops` no `stats` é o termômetro.** Se começar a subir, o sensor está perdendo pacote — problema de desempenho, não de segurança.
- **O `eve.json` cresce sem parar.** Sem rotação de log, uma hora enche o disco. Definir isso antes de deixar rodando por dias.
- **`suricata-update` precisa de sudo** e precisa rodar de novo de tempos em tempos — regra velha não pega ameaça nova.
- **O sensor na Wi-Fi enxerga tráfego de outros aparelhos da rede** (vi um mDNS de 192.168.3.41 que não é meu). Nada de estranho, mas é bom saber que o log não é só seu.
- **Cuidado com o terminal:** espaço depois do número no `tail -n 5`, nada de `~` antes do `sudo`, e conferir caminhos copiados de texto renderizado.
