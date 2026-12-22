# Sauron — Network Intelligence Ecosystem

Sauron é um ecossistema de inteligência de redes construído por mim como parte
da equipe de Network Engineering da Azion. Ele reúne informações de diferentes
fontes para transformar dados distribuídos em contexto operacional e apoiar
decisões de engenharia.

Mais do que monitorar disponibilidade, o Sauron ajuda a responder perguntas
como:

- O que aconteceu?
- Quando aconteceu?
- Qual caminho de rede foi utilizado?
- O evento está relacionado a tráfego, roteamento, proteção DDoS ou plano de controle?
- Como os equipamentos de rede estão se comportando?
- Qual informação direta dos equipamentos confirma o diagnóstico?
- O problema está no plano de dados ou no plano de controle?
- Como o restante da Internet vê nossos prefixos?
- Como usuários e regiões experimentam nossos serviços?

Todos os dados exibidos nos screenshots são simulados e não representam o estado
real de produção.

## Por que o Sauron existe

Operar uma rede distribuída não significa apenas coletar métricas. O desafio é
conectar perspectivas diferentes e transformar sinais isolados em conhecimento:

- visão global do roteamento BGP;
- comportamento do tráfego;
- segurança do roteamento e exposição na Internet;
- detecção e análise de ataques DDoS;
- qualidade de caminhos SD-WAN;
- eventos de equipamentos e estatísticas do plano de controle;
- observabilidade externa de DNS e HTTP;
- falhas globais e interrupções de serviços;
- topologias interativas e proximidade geográfica.

O objetivo é reduzir o tempo de investigação e oferecer uma visão mais
contextual do comportamento da rede.

## Capacidades principais

| Área | O que a plataforma permite observar |
|---|---|
| **BGP Path Analysis** | Mudanças de AS-PATH, anúncios, retiradas, perspectiva de coletores e comportamento histórico do roteamento. |
| **Traffic Flows** | Distribuição de tráfego por ASN, prefixo, operadora, PoP, interface e período. |
| **DDoS Protection** | Linhas do tempo de detecção e mitigação, assinaturas, principais origens, padrões históricos e proximidade dos thresholds. |
| **Network Radar** | Hijacks, route leaks, anúncios RPKI inválidos, amplificadores, serviços expostos e eventos de reputação. |
| **Internet / Service Outages** | Falhas globais e interrupções de serviços integradas por IODA e Downdetector. |
| **Network Topology** | Representação interativa de switches, servidores, transit providers, peerings, IXs, scrubbing e redundância. |
| **Troubleshooting NetOps** | Consultas diretas em equipamentos de rede para apoiar investigação, diagnóstico e validação operacional. |
| **Global View** | Medições externas de DNS e HTTP, comparação de regiões, latência e decomposição do tempo de resposta. |
| **SD-WAN / IDPF** | Qualidade de caminhos, perda, latência, jitter, SLA e histórico de decisões. |
| **Syslog & CoPP** | Eventos de equipamentos, mudanças de controle, BGP, links, LAGs e atividade do plano de controle. |
| **Routing & Proximity** | Relação entre localização, tráfego, PoP atendido e latência observada. |

## Uma visão operacional unificada

```mermaid
flowchart LR
    A[Routing & BGP] --> E[Contexto operacional]
    B[Traffic & flows] --> E
    C[DDoS & security] --> E
    D[Topology & control plane] --> E
    F[External DNS & HTTP] --> E
    E --> G[Investigação mais rápida]
    E --> H[Decisões de engenharia]
    E --> I[Comparação entre perspectivas]
```

O Sauron foi pensado para permitir que uma investigação comece em uma
perspectiva e avance para outras fontes sem perder o contexto. Por exemplo,
uma mudança inesperada no tráfego pode ser analisada junto ao roteamento BGP,
aos eventos dos equipamentos e às informações de proteção DDoS.

Eventos ocorrendo ao mesmo tempo não são automaticamente tratados como
causa e efeito. O valor está em disponibilizar as perspectivas necessárias para
investigar a relação entre eles.

## Usos típicos

### Investigação de incidentes

Correlacionar sinais de tráfego, BGP, Syslog, plano de controle e DDoS para
entender o que ocorreu e em qual ordem.

### Troubleshooting em equipamentos

Consultar diretamente equipamentos de rede para validar estados, interfaces,
sessões, rotas e outras informações relevantes durante uma investigação.

### Engenharia de tráfego

Analisar distribuição de tráfego, transit providers, PoPs, caminhos globais e
proximidade geográfica para avaliar estratégias de peering e expansão.

### Segurança de roteamento

Investigar hijacks, route leaks, anúncios RPKI inválidos e mudanças inesperadas
de prefixos.

### Proteção DDoS

Compreender o comportamento antes, durante e depois de ataques, além de
avaliar eventos que se aproximaram dos thresholds sem desencadear mitigação.

### Observabilidade externa

Entender como serviços são percebidos por usuários em diferentes regiões,
operadoras e ambientes de conectividade.

### Topologia e redundância

Visualizar a arquitetura de rede, caminhos, redundâncias e pontos de atenção
de forma interativa.

## Integrações apresentadas

O ecossistema foi desenhado para combinar iniciativas públicas e fontes
internas, incluindo:

- RIPE RIS e RIPE Atlas;
- RouteViews;
- PeeringDB;
- BGPalerter;
- Shadowserver;
- Globalping;
- ISPTools;
- Akvorado;
- FastNetMon;
- Loki;
- IODA;
- Downdetector;
- Prometheus;
- Metabase;
- soluções desenvolvidas internamente.

A apresentação pública não inclui detalhes de implementação, consultas,
credenciais, endpoints, regras operacionais ou mecanismos internos.

## Galeria

### Entrada do Sauron

![Entrada do Sauron](assets/screenshots/sauron-entry.jpeg)

### Visão geral

![Dashboard do Sauron](assets/screenshots/g1-dashboard.png)

### Análise global de BGP

![Legenda e contexto do grafo BGP](assets/screenshots/b1-bgp-legenda.png)

![Detalhes de interconexão IX no grafo BGP](assets/screenshots/b2-bgp-hover-ix.png)

![BGP Path Analysis](assets/screenshots/b3-bgp-monitor.png)

### Traffic Flows

![Traffic Flows](assets/screenshots/f1-traffic-flows.png)

### Proteção DDoS

![DDoS Protection](assets/screenshots/d1-ddos-mitigacao.png)

### Topologia de rede

![Network Topology](assets/screenshots/t1-topologia-mia.png)

### Syslog

![Syslog](assets/screenshots/y1-syslog.png)

### Observabilidade externa

![DNS](assets/screenshots/n1-dns.png)

![HTTP](assets/screenshots/n2-http.png)

### SD-WAN

![SD-WAN Path](assets/screenshots/s1-sdwan-path.png)

### Network Radar

![Network Radar](assets/screenshots/r4-exposicoes.png)

### CoPP

![CoPP](assets/screenshots/c1-copp.png)

### Routing & Proximity

![Routing & Proximity](assets/screenshots/e1-edge-routing.png)

## Próximo passo: Network Insights

A base de dados e as perspectivas consolidadas abrem caminho para o próximo
estágio do Sauron: Network Insights.

A direção é explorar:

- correlação de eventos;
- reconhecimento de padrões;
- análise contextual;
- apoio à tomada de decisão de engenharia.

## Série publicada no LinkedIn

A série de posts apresenta os componentes do Sauron com foco em valor,
experiência de uso e desafios de engenharia:

- [Sauron — Building a Network Intelligence Ecosystem](https://www.linkedin.com/feed/update/urn:li:activity:7539758299605311488/)
- [Sauron — SD-WAN & Inter-Datacenter Path Fabric](https://www.linkedin.com/feed/update/urn:li:activity:7539771360718450688/)
- [Sauron — Routing & Proximity](https://www.linkedin.com/feed/update/urn:li:activity:7539826838013964288/)
- [Sauron — Understanding How the Internet Sees Us](https://www.linkedin.com/feed/update/urn:li:activity:7540053325141127169/)
- [Sauron — Observability Beyond Our Network](https://www.linkedin.com/feed/update/urn:li:activity:7540128822633840640/)
- [Sauron — Network Radar](https://www.linkedin.com/feed/update/urn:li:activity:7540385521861074944/)
- [Sauron — Bringing Network Topologies to Life](https://www.linkedin.com/feed/update/urn:li:activity:7540487442018152448/)
- [Sauron — Understanding DDoS Beyond Mitigation](https://www.linkedin.com/feed/update/urn:li:activity:7540732901005545472/)
- [Sauron — Making Sense of Network Traffic](https://www.linkedin.com/feed/update/urn:li:activity:7540870449904304128/)
- [Sauron — Syslog through Loki](https://www.linkedin.com/feed/update/urn:li:activity:7541095309548937216/)
- [Sauron — Looking Beyond the Data Plane](https://www.linkedin.com/feed/update/urn:li:activity:7541209772386152449/)

## Escopo deste repositório

Este repositório existe para apresentar o projeto e sua excelência. Ele
intencionalmente não contém:

- código-fonte do Sauron;
- configurações de produção;
- credenciais ou tokens;
- endpoints internos;
- consultas, regras ou algoritmos operacionais;
- documentação de implantação;
- dados reais de produção.

O projeto interno permanece privado e sob responsabilidade da Azion.
