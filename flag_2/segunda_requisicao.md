## 2ª Requisição: Descoberta de credencial em protocolo inseguro

Cenário: Identificar a senha utilizada pelo usuário "anonymous" em um serviço de transferência de arquivos sem criptografia
presente nas capturas.

Metodologia e descoberta:
1. Mudança de escopo: 
   Como as buscas no arquivo `all_pcaps.pcap` não retornaram tráfego condizente com essa requisição, parti para a análise para o arquivo `caps.cap`.

2. Filtro por protocolo inseguro:
   Sabendo que o protocolo FTP (File Transfer Protocol) trafega dados e credenciais em texto claro por padrão - e depois de ler um artigo no site Medium que trazia uma situação muito semelhante -, apliquei o filtro específico para comandos de senha:
   ```wireshark
   ftp.request.command == "PASS"

3. Análise do pacote isolado:
   * Data/Hora: 16/07/2005 às 10:29:43
   * Origem (IPv6): 2002:5183:4383::5183:4383 (Porta 1026)
   * Destino (IPv6): 2001:638:902:1:201:2ff:fee2:7596 (Porta 21 [padrão FTP])
   * Protocolo: FTP (108 bytes)

4. Evidência:
  Como o filtro retornou um único pacote isolado, este me revelou a credencial utilizada em texto claro no seu conteúdo. Credencial capturada: IE*** (parcialmente omitida por segurança).

Pesquisa e texto gerado por Inteligência Artificial orientando como fazer a contenção e mitigação deste incidente:
Substituição de Protocolos Legados: O uso de FTP expõe credenciais e dados a ataques de sniffing (como ocorreu nesta captura). Em ambientes corporativos, o FTP deve ser substituído por SFTP (SSH File Transfer Protocol) ou FTPS, que garantem criptografia em trânsito.