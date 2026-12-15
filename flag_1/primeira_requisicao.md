## 1ª Requisição: Notificação falsa de Atualização Microsoft 

Cenário: um administrador reportou ter recebido alertas na rede sobre a necessidade urgente de atualizar um
serviço Microsoft para mitigar uma falha de **Buffer Overflow** (com risco de desligamento inesperado,
infecção e execução remota de código). O objetivo era descobrir a URL indicada na mensagem.

Metodologia e descoberta:
1. Triagem inicial e hipóteses descartadas:
   Após uma varredura visual rápida no `all_pcaps.pcap` se mostrar inviável pela quantidade de tráfego, optei
   por iniciar testes com filtros focados em tráfego web (HTTP), partindo da hipótese de que o alerta pudesse ter
   sido enviado pelo navegador:
   * http.request (sem resultados relevantes)
   * http.request contains "Microsoft" (sem resultados)
   * http.host contains "Microsoft" (sem resultados)
   * http contains "Microsoft" (sem resultados)

2. Filtro por payload IP:
   Considerando que o enunciado mencionava explicitamente o termo "Buffer Overflow", alterei a abordagem para buscar
   pela string diretamente na camada de rede utilizando o filtro `ip contains "Buffer"`.

3. Análise do pacote isolado:
   O filtro retornou exatamente 1 pacote (#6136), revelando que não se tratava de tráfego HTTP, mas sim de uma mensagem 
   enviada via Microsoft Messenger Service (protocolo DCE/RPC sobre UDP):
   * Data: 10/06/2005
   * Origem: 61.239.151.129 (Porta UDP 26173)
   * Destino: 80.171.48.1 (Porta UDP 1026)
   * Operação: NetrSendMessage (Tamanho: 843 bytes)

4. Evidência:
   Inspecionando os bytes em formato ACSII do pacote #6136, identifiquei o alerta falso instruindo o usuário a digitar
   no navegador o endereço **WWW.WUPDATE.NET**.

Pesquisa e texto gerado por Inteligência Artificial orientando como fazer a contenção e mitigação deste incidente:
    "**Bloqueio de Serviço Legado:** O Windows Messenger Service (não confundir com o MSN Messenger) permitia que administradores
    enviassem pop-ups via rede local, mas era amplamente abusado na internet para spam e engenharia social (Messenger Spam).
    **A mitigação definitiva consiste em desabilitar o serviço nas estações Windows e bloquear as portas UDP/TCP 135, 137-139 e** 
    **1026 no firewall de borda.**"