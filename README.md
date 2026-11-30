<p align="center">
  <img src="docs/banner.svg" alt="Roteirização e Rastreio de Entregas" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-geocoding%20%26%20routing-3776ab?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/OpenRouteService-VRP-2a78d6" alt="OpenRouteService">
  <img src="https://img.shields.io/badge/React%20Native-Expo-61dafb?logo=react&logoColor=black" alt="React Native">
  <img src="https://img.shields.io/badge/SQLite-offline--first-003b57?logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/JWT-auth-000000?logo=jsonwebtokens&logoColor=white" alt="JWT">
</p>

> Planejar um dia de entregas significava ler os PDFs dos pedidos, procurar cada endereço e ordenar as paradas à mão, o que levava cerca de 3 horas. Com este sistema leva cerca de 2 minutos, e os motoristas confirmam cada volume pelo celular mesmo sem sinal.

<sub>A comparação de 3 h para 2 min é a medição do autor na operação diária. Endereços e identificadores neste repositório são fictícios.</sub>

![Tempo de planejamento antes e depois](docs/planning_time.png)

<details>
<summary>Tela de roteirização (módulo web, antes de um upload)</summary>

![Módulo web](docs/screenshot-web.png)

</details>

## Dois módulos independentes

```mermaid
flowchart LR
    subgraph plan [1. Route planning - web]
        PDF[Order PDFs] --> EX[Address extraction<br/>Python]
        EX --> GEO[Geocoding<br/>with state validation]
        GEO --> MX[Distance matrix<br/>ORS, Haversine fallback]
        MX --> OPT[Route optimization<br/>ORS VRP + time windows]
        OPT --> DAYS[Split into working days<br/>SP holidays, weekends]
        DAYS --> MAP[Interactive map<br/>+ fuel cost]
    end
    subgraph track [2. Delivery tracking - mobile]
        APP[Driver app<br/>Expo, local SQLite] -->|sync queue<br/>every 60 s| SRV[Express API<br/>JWT]
        APP -->|scan| QR[QR code per package]
        SRV --> DB[(trips, packages,<br/>drivers)]
    end
```

## O que tem dentro

| Parte | Detalhes |
|---|---|
| Extração de PDF | `services/pdf_extractor.py` lê PDFs de pedidos em lote e extrai os endereços de entrega |
| Geocodificação | `services/geocoder.py` geocodifica e separa resultados válidos de inválidos, então um endereço ruim é relatado em vez de silenciosamente mal posicionado |
| Otimização | `services/route_optimizer.py` e `api/optimize.js` chamam a API de otimização do OpenRouteService (roteamento de veículos com janelas de horário, até 100 paradas por requisição); se estiver indisponível, uma matriz Haversine e ordenação por vizinho mais próximo assumem |
| Calendário | As rotas são divididas entre dias, pulando fins de semana e feriados do estado de São Paulo (biblioteca `holidays`) |
| Custo | `api/fuel-price.js` raspa o preço local do combustível com um valor de reserva fixo; custo da rota = km / 10 × preço |
| API de rastreio | Express com auth JWT: viagens, volumes, QR codes e um endpoint de sincronização (`monitoramento-entrega/server`) |
| App do motorista | Expo / React Native, grava tudo primeiro no SQLite local e descarrega uma fila de sincronização a cada 60 s, feito para áreas com cobertura ruim |

Cerca de 2.300 linhas entre Python, Node.js e SQL, mais o app em TypeScript.

## Como rodar

Roteirização (web):

```bash
npm install
export OPENROUTESERVICE_API_KEY=...   # chave gratuita em openrouteservice.org
node server.js                        # http://localhost:3000
# POST /api/process   pedidos entram, paradas geocodificadas saem (veja exemplo_entrada.json)
# POST /api/optimize  paradas entram, rota otimizada + distância + custo de combustível saem
```

Rastreio de entregas:

```bash
cd monitoramento-entrega/server && npm install && npm start
cd ../app && npm install && npx expo start
```

## Decisões de engenharia

| Decisão | Motivo |
|---|---|
| API de otimização do OpenRouteService, com fallback local | Distâncias reais por estrada e janelas de horário sem manter um motor de roteamento. Quando a chave falta ou a cota acaba, Haversine mais vizinho mais próximo ainda produz uma rota utilizável. |
| Validar a geocodificação contra o estado esperado | Geocodificadores devolvem tranquilamente uma rua de mesmo nome em outro estado. Rejeitar esses casos evita rotas que saltam centenas de quilômetros. |
| App offline-first com fila de sincronização | Motoristas perdem sinal na estrada. Gravar localmente primeiro significa que nenhuma leitura se perde, e o servidor se atualiza quando o celular reconecta. |
| QR code por volume | Uma leitura identifica o volume e atualiza seu status, sem digitação num celular enquanto se está parado numa porta. |

## Limitações

- Sem testes automatizados.
- O preço do combustível é raspado de uma página pública de uma cidade; se o layout da página mudar, o preço de reserva é usado.
- Vizinho mais próximo é uma heurística. É só o fallback, mas as rotas dele podem ficar visivelmente mais longas que as otimizadas.

## Autor

**Silvano Moraes de Souza**, Engenheiro de Software · Python, APIs, automação e dados em produção
[LinkedIn](https://www.linkedin.com/in/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/) · [GitHub](https://github.com/silvano-moraes-de-souza)
