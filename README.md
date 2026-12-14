# Análise Forense de Tráfego de Rede - CTF 7h3_M1n3r

Write-up da investigação de capturas de pacotes de rede (pcap/cap) realizado durante a Fase 3 da pós-graduação **Cybersecurity - Blue Team Ops (FIAP)**

Visão geral do incidente:
A investigação teve como objetivo analisar 23 arquivos de captura de pacotes de rede para responder a duas questões do CTF:
1. Identificar a URL maliciosa distribuída via notificação falsa de atualização de um serviço Microsoft (engenharia social/spam via rede);
2. Encontrar uma credencial trafegada por um protocolo inseguro de transferência de arquivos.

**Ferramentas utilizadas:** Wireshark, `mergecap` (Linux).

