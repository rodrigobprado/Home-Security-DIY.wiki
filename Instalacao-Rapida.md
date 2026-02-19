# Instalação Rápida

## Pré-requisitos

- Linux 64-bit (testado em Debian 12 / Ubuntu 22.04)
- Docker Engine ≥ 24 + Docker Compose v2
- 8 GB RAM mínimo, 16 GB recomendado
- Câmeras RTSP/ONVIF e coordenador Zigbee USB (ex.: Sonoff ZBDongle-P)

## Desenvolvimento (Docker Compose)

```bash
# 1. Clone o repositório
git clone https://github.com/rodrigobprado/Home-Security-DIY.git
cd Home-Security-DIY/src

# 2. Configure as variáveis de ambiente
cp .env.example .env
nano .env   # edite senhas, IPs das câmeras e HA_TOKEN

# 3. Suba o stack completo
docker compose up -d

# 4. Aguarde os serviços ficarem saudáveis (~60s)
docker compose ps
```

### Variáveis obrigatórias no `.env`

| Variável | Descrição |
|---|---|
| `POSTGRES_PASSWORD` | Senha do admin PostgreSQL |
| `POSTGRES_HA_PASSWORD` | Senha do usuário `ha_user` |
| `POSTGRES_DASHBOARD_PASSWORD` | Senha do usuário `dashboard_user` |
| `MQTT_USER` / `MQTT_PASSWORD` | Credenciais MQTT |
| `HA_HOST` | IP do host onde o Home Assistant roda |
| `HA_TOKEN` | Long-lived access token do Home Assistant |
| `FRIGATE_CAM_*_URL` | URLs RTSP das câmeras |

### URLs de acesso

| Serviço | URL |
|---|---|
| Home Assistant | `http://localhost:8123` |
| Frigate NVR | `http://localhost:5000` |
| Zigbee2MQTT | `http://localhost:8080` |
| Dashboard (completo) | `http://localhost:3000` |
| Dashboard (kiosk) | `http://localhost:3000/simplified` |
| Dashboard API | `http://localhost:8000` |
| Dashboard Healthcheck | `http://localhost:8000/health` |

> **Dica:** Para gerar o `HA_TOKEN`, acesse Home Assistant → Perfil → Tokens de acesso de longa duração.

## Produção (K3s)

```bash
# Deploy completo
./scripts/deploy.sh production

# Validar manifests antes do deploy
kubectl kustomize k8s/overlays/production
```

### Entradas DNS (produção)

Adicione ao DNS local ou `/etc/hosts`:

```
192.168.10.X  security.home.local
192.168.10.X  frigate.home.local
192.168.10.X  zigbee.home.local
192.168.10.X  dashboard.home.local
```

## Verificação pós-instalação

```bash
# Docker Compose
docker compose ps                          # todos healthy
curl http://localhost:8000/health          # {"status":"ok"}
curl http://localhost:8000/api/sensors     # lista de entidades HA

# K3s
kubectl get pods -n home-security          # todos Running
kubectl logs -n home-security deployment/dashboard-api
```

## Guias detalhados

- Docker: `src/docs/QUICK_START.md`
- K3s: `k8s/docs/K3S_SETUP.md`
