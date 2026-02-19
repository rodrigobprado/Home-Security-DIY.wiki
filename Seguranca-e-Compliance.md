# Segurança e Compliance

O sistema Home Security DIY adota **defesa em profundidade** em duas dimensões: segurança física (coberta em [Cenários Residenciais](Cenarios-Residenciais) e [Resiliência](Resiliencia)) e **segurança cibernética**, detalhada nesta página.

---

## Princípios

| Princípio | Descrição |
|-----------|-----------|
| **Privacidade por design** | Todo o processamento é local. Nenhum dado é enviado para servidores externos. |
| **Defesa em profundidade** | Múltiplas camadas: físico → rede → sistema → aplicação. |
| **Mínimo privilégio** | Cada componente acessa apenas o que precisa. Usuários separados por serviço. |
| **Segmentação de rede** | VLANs isoladas: câmeras, IoT e gestão em redes separadas. |
| **Zero trust local** | Câmeras e dispositivos IoT não têm acesso à internet por padrão. |

---

## Modelo de Ameaças (STRIDE)

Metodologia: **STRIDE** (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege).

### Análise completa

| ID | Categoria | Ameaça | Impacto | Mitigação | Status |
|----|-----------|--------|---------|-----------|--------|
| S-01 | Spoofing | Sensor Zigbee malicioso introduzido na rede | Injeção de dados falsos | Zigbee 3.0 + permit_join apenas temporário | ⚠️ Parcial |
| S-02 | Spoofing | Substituição do feed de câmera por vídeo em loop | Cegueira do sistema | Autenticação ONVIF + Port Security no switch | 🔴 Pendente |
| S-03 | Spoofing | Acesso não autorizado ao dashboard HA | Controle total do sistema | MFA + Fail2Ban | ✅ Implementado |
| T-01 | Tampering | Corte de cabo de câmera externa | Perda de visibilidade | Alerta "Câmera Offline" + edge recording SD | ✅ Implementado |
| T-02 | Tampering | Adulteração de arquivos de log | Perda de auditoria | Syslog remoto ou partição somente leitura | 🔴 Pendente |
| T-03 | Tampering | Roubo do servidor | Perda total de evidências | Criptografia de disco LUKS + backup off-site | 🔴 Pendente |
| R-01 | Repudiation | Usuário desativa alarme e nega | Falta de responsabilização | Log de auditoria imutável + usuários individuais | ✅ Implementado |
| I-01 | Info Disclosure | Interceptação de stream RTSP | Violação de privacidade | VLAN separada para câmeras + firewall | ⚠️ Configuração |
| I-02 | Info Disclosure | Vazamento de credenciais MQTT | Acesso a sensores/comandos | ACLs no Mosquitto + TLS | ⚠️ Parcial |
| I-03 | Info Disclosure | Backup não criptografado vazado | Exposição de senhas e chaves | Backups criptografados com AES-256 | 🔴 Pendente |
| D-01 | DoS | Jamming RF 2,4 GHz | Perda de todos os sensores Zigbee/Wi-Fi | Sensores cabeados críticos + detecção de LQI | 🔴 Pendente |
| D-02 | DoS | Corte de energia | Desligamento do sistema | Nobreak (UPS) 1500 VA | ⚠️ Hardware |
| D-03 | DoS | Flood de rede | Travamento do NVR | QoS + controle de broadcast no switch | ⚠️ Configuração |
| E-01 | Elevation | Escape de container Docker | Acesso root ao servidor | AppArmor/SELinux + containers não-root + updates | ⚠️ Parcial |
| E-02 | Elevation | Acesso físico ao console do servidor | Acesso administrativo direto | Senha de BIOS + boot USB desativado + servidor trancado | ⚠️ Físico |

### Matriz de prioridade de riscos

| Risco | Probabilidade | Impacto | Nível | Ação |
|-------|---------------|---------|-------|------|
| Roubo do servidor (T-03) | Média | Crítico | **Alto** | Implementar LUKS urgente |
| Jamming RF (D-01) | Baixa | Crítico | **Alto** | Sensores cabeados em pontos críticos |
| Corte de energia (D-02) | Média | Alto | **Médio** | Instalar UPS 1500 VA |
| Acesso não autorizado ao HA (S-03) | Baixa | Crítico | **Médio** | Manter 2FA e senhas fortes |

---

## Hardening do Servidor

### Criptografia de disco (LUKS)

A medida mais eficaz contra roubo de dados e alteração offline.

1. Ao instalar Linux, selecione **"Guided - use entire disk and set up encrypted LVM"**
2. Configure Dropbear SSH para unlock remoto em servidores headless:

```bash
sudo apt install dropbear-initramfs
# Adicionar chave pública em /etc/dropbear-initramfs/authorized_keys
sudo update-initramfs -u

# No boot, conectar via SSH e digitar:
cryptroot-unlock
```

### BIOS/UEFI

| Medida | Objetivo |
|--------|----------|
| Senha de administrador na BIOS | Impedir alteração da ordem de boot |
| Secure Boot habilitado | Impedir bootloaders não assinados |
| Boot USB desativado | Evitar ataque via Live Linux |

### Segurança física do hardware

| Prática | Descrição |
|---------|-----------|
| Localização oculta | Forro, armário embutido, nicho com porta — nunca sala/rack visível |
| Fixação física | Parafusado na parede ou prateleira (Kensington Lock se suportado) |
| Sem identificação visual | Sem etiquetas, sem LEDs visíveis |
| Tamper switch (avançado) | Sensor de abertura do case conectado a GPIO; aciona pânico se aberto |

### Backup off-site automatizado

```bash
# rclone sincroniza clipes Frigate a cada 10 min para bucket S3/B2 criptografado
*/10 * * * * rclone copy /media/frigate/clips remote:bucket-seguranca --transfers 4
```

---

## Segmentação de Rede (VLANs)

| VLAN | Rede | Uso | Acesso à Internet |
|------|------|-----|-------------------|
| 1 (Principal) | 192.168.1.0/24 | Dispositivos de usuário | Sim |
| 10 (Gestão) | 192.168.10.0/24 | Servidor HA, Mini PC | Via VPN apenas |
| 20 (IoT) | 192.168.20.0/24 | Sensores, dispositivos smart | **NÃO** |
| 30 (Câmeras) | 192.168.30.0/24 | Câmeras IP PoE | **NÃO** |

**Regras de firewall obrigatórias:**
- VLAN 30 → WAN: `DENY ALL`
- VLAN 20 → WAN: `DENY ALL`
- Acesso remoto: **exclusivamente via VPN** (WireGuard/Tailscale)
- Port forwarding direto: **PROIBIDO**

---

## Checklist de Hardening Preventivo

### Gerenciamento de senhas

- [ ] Mínimo 16 caracteres para serviços críticos (HA, SSH, MQTT)
- [ ] Senha única por serviço (nunca reutilizar)
- [ ] Gerenciador de senhas em uso (Bitwarden, KeePass)
- [ ] **Todas** as credenciais padrão de fábrica alteradas (câmeras, roteador, switch)
- [ ] Credenciais do HA em `secrets.yaml` — nunca hardcoded

### Autenticação de dois fatores (2FA)

- [ ] Home Assistant: TOTP habilitado para todos os usuários
- [ ] VPN WireGuard: chave criptográfica (inerente ao protocolo)
- [ ] SSH: chave pública Ed25519 — login por senha desabilitado

### Acesso SSH

- [ ] `PasswordAuthentication no`
- [ ] `PermitRootLogin no`
- [ ] Porta não padrão (ex.: 2222)
- [ ] Fail2ban configurado (bloqueio após 3 tentativas)
- [ ] Chave Ed25519 ou RSA 4096 bits

### Firewall e rede

- [ ] VLAN 30 (câmeras) sem acesso à internet
- [ ] VLAN 20 (IoT) sem acesso à internet
- [ ] UPnP desabilitado no roteador
- [ ] Port forwarding: nenhum
- [ ] Gerenciamento do roteador apenas pela LAN

### Firmware e atualizações

| Dispositivo | Frequência |
|-------------|------------|
| Home Assistant OS | Mensal |
| Frigate, Zigbee2MQTT | Mensal |
| Firmware de câmeras | Mensal |
| Firmware do roteador | Mensal |
| Coordenador Zigbee | Trimestral |
| BIOS/UEFI do Mini PC | Trimestral |

> CVEs com CVSS ≥ 9.0: aplicar em até **48 horas**.

### Rede Zigbee

- [ ] `permit_join: false` como padrão permanente
- [ ] Pareamento habilitado apenas temporariamente e de forma supervisionada
- [ ] Inventário de endereços IEEE de todos os dispositivos legítimos

### Backup e criptografia

- [ ] Backup automático do HA (diário, retenção 30 dias)
- [ ] Cópia off-site (NAS, nuvem criptografada ou mídia removível)
- [ ] Criptografia AES-256 para backups em nuvem
- [ ] Teste de restauração trimestral
- [ ] Backup da configuração do roteador após cada alteração

### Rotação e retenção de logs

| Log | Retenção |
|-----|----------|
| Home Assistant | 90 dias |
| Frigate | 60 dias |
| Zigbee2MQTT | 30 dias |
| Syslog / auth.log | 90 dias |
| Logs do firewall | 90 dias |
| Eventos de alarme | 1 ano |

---

## Plano de Resposta a Incidentes Cibernéticos

### Framework PICERL

O processo segue o padrão NIST SP 800-61 adaptado para uso residencial.

| Fase | Objetivo |
|------|----------|
| **Preparation** | Implementar hardening, backups, ferramentas de monitoramento |
| **Identification** | Detectar e classificar o incidente |
| **Containment** | Limitar o dano e impedir propagação |
| **Eradication** | Remover completamente a causa |
| **Recovery** | Restaurar operação normal |
| **Lessons Learned** | Documentar e melhorar (prazo: 7 dias após o incidente) |

### Cenários cobertos

| # | Cenário | Severidade |
|---|---------|------------|
| 2.1 | Acesso não autorizado ao Home Assistant | Crítica |
| 2.2 | Câmera IP comprometida (firmware malicioso, botnet Mirai) | Alta |
| 2.3 | Dispositivo Zigbee comprometido na rede mesh | Alta |
| 2.4 | Ransomware no servidor central | Crítica |
| 2.5 | Ataque Man-in-the-Middle (MitM) na rede local | Alta |
| 2.6 | Dispositivo não autorizado na rede (Rogue Device) | Média-Alta |
| 2.7 | DNS Hijacking / Comprometimento do roteador | Crítica |

### Ações imediatas por tipo de incidente

| Tipo | Contenção imediata |
|------|--------------------|
| Acesso não autorizado ao HA | Revogar todos os tokens + forçar logout + desconectar WireGuard |
| Câmera comprometida | Desconectar porta PoE ou desabilitar porta no switch |
| Dispositivo Zigbee suspeito | Desabilitar `permit_join` + desemparelhar o dispositivo |
| Ransomware | **Desconectar da rede imediatamente** — não desligar (preservar evidências) |
| MitM / ARP spoofing | Bloquear MAC do atacante + forçar ARP estático no gateway |
| Rogue device | Desabilitar porta do switch + registrar MAC, IP, horário |
| Roteador comprometido | Desconectar cabo WAN + reset de fábrica se credenciais alteradas |

### Indicadores de comprometimento (IoC) — resumo

| IoC | Onde verificar |
|-----|----------------|
| Logins de IPs desconhecidos | `home-assistant.log` |
| Tráfego de saída da VLAN 30 | Logs do firewall, ntopng |
| Dispositivo Zigbee desconhecido | Dashboard Zigbee2MQTT |
| Arquivos com extensão `*.encrypted` | Sistema de arquivos |
| Alertas de conflito ARP | arpwatch, logs do roteador |
| Novo MAC na rede | arpwatch, scan nmap |
| Servidores DNS alterados no roteador | Interface admin do roteador |

### Ferramentas de monitoramento recomendadas

| Ferramenta | Função | Quando instalar |
|------------|--------|-----------------|
| **arpwatch** | Detecta novos dispositivos e mudanças de MAC/IP | Imediatamente |
| **nmap** (cron semanal) | Inventário de rede e portas abertas | Imediatamente |
| **Suricata / Snort** | IDS/IPS — detecção de assinaturas de ataque | Avançado |
| **ntopng** | Análise de tráfego por VLAN em tempo real | Recomendado |
| **Pi-hole** | DNS local com log de consultas | Recomendado |
| **AIDE / Tripwire** | Verificação de integridade de arquivos | Avançado |

---

## Regras Derivadas de Segurança Cibernética

```
REGRA-CIBER-01: Todo acesso remoto ao Home Assistant e serviços DEVE ser via VPN
(WireGuard ou Tailscale). Port forwarding direto é PROIBIDO.

REGRA-CIBER-02: Câmeras IP (VLAN 30) e dispositivos IoT (VLAN 20) NÃO DEVEM ter
acesso à internet. Qualquer tráfego de saída dessas VLANs gera alerta automático.

REGRA-CIBER-03: Todos os usuários do Home Assistant DEVEM ter 2FA (TOTP) habilitado.
Tokens de longa duração devem ser revisados trimestralmente.

REGRA-CIBER-04: Acesso SSH DEVE ser exclusivamente por chave pública (Ed25519 ou
RSA 4096). Login por senha e root DEVEM estar desabilitados.

REGRA-CIBER-05: Backups DEVEM ser realizados diariamente com cópia off-site.
Restauração DEVE ser testada trimestralmente.

REGRA-CIBER-06: Credenciais padrão de TODOS os dispositivos (câmeras, roteador,
switch) DEVEM ser alteradas antes da entrada em produção. Mínimo 16 caracteres
para serviços críticos.

REGRA-CIBER-07: Atualizações de segurança do HA, Frigate, Zigbee2MQTT e firmware
DEVEM ser aplicadas em até 7 dias. CVEs com CVSS ≥ 9.0: até 48 horas.

REGRA-CIBER-08: Rede Zigbee DEVE manter permit_join desabilitado por padrão.
Pareamento de novos dispositivos deve ser habilitado apenas temporariamente.

REGRA-CIBER-09: arpwatch (ou equivalente) DEVE estar ativo em todas as VLANs.
Novos dispositivos detectados DEVEM gerar alerta imediato.

REGRA-CIBER-10: Todo incidente cibernético DEVE ser documentado no framework
PICERL, incluindo cronologia, ações tomadas e lições aprendidas.
```

---

## Documentos de Referência

| Documento | Conteúdo |
|-----------|----------|
| `docs/THREAT_MODEL.md` | Análise STRIDE completa com status por ameaça |
| `docs/RESPOSTA_INCIDENTES_CIBERNETICOS.md` | Playbooks detalhados para 7 cenários cibernéticos |
| `docs/HARDENING_ANTI_TAMPER.md` | Criptografia de disco, BIOS, proteção física |
| `docs/LEGAL_AND_ETHICS.md` | Regulamentações e aspectos éticos |
| `docs/RESILIENCIA_E_MODOS_DEGRADADOS.md` | Modos degradados e proteção anti-tamper |

## Links da Wiki

- [Resiliência](Resiliencia) — modos degradados, UPS, edge recording, anti-tamper
- [Cenários Residenciais](Cenarios-Residenciais) — defesa física por tipo de habitação
- [Arquitetura](Arquitetura) — visão geral do stack técnico e VLANs
- [Operação e Manutenção](Operacao-e-Manutencao) — rotina operacional e procedimentos
