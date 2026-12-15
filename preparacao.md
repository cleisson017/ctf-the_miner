## Preparão e triagem dos arquivos: 

O desafio disponibilizou um arquivo compactado contendo **23 capturas de rede**, divididas em 20 arquivos `.pcap`, e 3 arquivo `.cap`.
Para otimizar a análise e evitar a inspeção manual de um arquivo de cada vez, juntei todos de mesmo formato em um só:

1. **Unificação dos arquivos `.pcap` via CLI Linux:
```bash
mergecap -w all_pcaps.pcal *.pcap
```
Resultado: geração de um único arquivo unificando todas as capturas em formato `.pcap` (~37,7 MB).
```
1. Unificação dos arquivos `.cap` via GUI:
Utilizei a função nativa de mesclagem do próprio Wireshark (File > Merge), gerando o arquivo `caps.cap`.