# Home Security DIY Wiki

Bem-vindo à wiki do **Home Security DIY** — sistema de segurança residencial open source com processamento 100% local, sem dependência de cloud.

## Visão geral

O projeto combina automação, vídeo inteligente, sensores e drones para segurança em camadas:

| Serviço | Função |
|---|---|
| **Home Assistant** | Automações, alarme (Alarmo) e integrações |
| **Frigate** | NVR com detecção de objetos por IA (OpenVINO) |
| **Zigbee2MQTT** | Bridge Zigbee → MQTT para sensores sem fio |
| **Mosquitto** | Broker MQTT — barramento de eventos |
| **PostgreSQL 16** | Banco de dados central (schemas isolados por serviço) |
| **Dashboard** | Interface operacional React (modo completo + kiosk) |
| **Docker / K3s** | Execução em dev (Compose) e prod (K3s) |

## Comece por aqui

1. [Instalação Rápida](Instalacao-Rapida)
2. [Arquitetura](Arquitetura)
3. [Operação e Manutenção](Operacao-e-Manutencao)
4. [Drones Autônomos](Drones-Autonomos)
5. [Segurança e Compliance](Seguranca-e-Compliance)
6. [FAQ](FAQ)

## Escopo do projeto

- Cenários residenciais: **Rural, Urbano e Apartamento**
- Defesa em profundidade: camadas passiva, ativa e reativa
- Privacidade por design: sem cloud obrigatório
- Infraestrutura como código: Docker Compose (dev) + Kustomize/K3s (prod)

## Status das implementações

| Issue | Descrição | Status |
|---|---|---|
| #1 | Persistência dos dados (PostgreSQL) | ✅ Concluído |
| #2 | Dashboard operacional (FastAPI + React) | ✅ Concluído |

## Auditoria PM — 18 Issues Abertas (2026-02-22)

Auditoria técnica completa identificou 18 pontos de melhoria organizados por prioridade (issues #173–#190):

| Prioridade | Issues | Tópicos |
|---|---|---|
| **P0 — Crítico** | #173, #174, #175, #176 | Healthchecks Docker, API em 0.0.0.0, portas Frigate, MQTT TLS desativado |
| **P1 — Alta** | #177, #178, #179, #190 | README.md ausente, UGV/UAV no docker-compose, runbook hardware, SECURITY.md |
| **P2 — Média** | #180, #181, #182, #183, #184, #185 | Testes frontend, Dependabot, SealedSecrets, ADRs em docs/, runbooks ops |
| **P3 — Baixa** | #186, #187, #188, #189 | Deps fixadas, CONTRIBUTING, CHANGELOG, SLOs/SLAs |

Ver backlog completo: `tasks/TASKS_BACKLOG.md` (T-069 a T-086).

## Atualizações recentes (Fev/2026)

- **Red Team Round 2**: 8 novas vulnerabilidades corrigidas (RT-01 a RT-08) via PRs #160–#171.
- **Firmware e visão reais**: YOLOv8/TFLite ativado (T-035), LoRa failover (T-036), ROS2/Nav2 stack (T-034), ESP32 PID (T-033) — todos mergeados.
- **Arquitetura de hardware**: UGV (T-031) e UAV (T-032) documentados em `docs/`.
- Compliance operacional (LGPD, UAV, defesa, hardening físico, rede, integração e Matter/Thread) com runbooks versionados.
- Pipeline dedicado `compliance-gates.yml` com artifacts e bloqueio de merge.
- Hardening K8s Zigbee2MQTT: `privileged: true` removido (PR #169).
- 79 testes passando no backend (em 2026-02-22).
- Autenticação obrigatória por `X-API-Key`/Bearer na Dashboard API (REST e WebSocket).

## Documentação no repositório

- `README.md` — visão geral e quickstart
- `docs/` — arquitetura, hardening, threat model, ADRs
- `prd/` — Product Requirements Documents
- `k8s/docs/` — guias de deploy em K3s
