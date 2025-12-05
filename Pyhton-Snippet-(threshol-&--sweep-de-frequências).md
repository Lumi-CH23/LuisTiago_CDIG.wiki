Python Snippet para Sweep Automático de Frequências e Envio de PDUs
1. Objetivo do Snippet em Python

O código em Python integrado no GNU Radio serve para automatizar duas funcionalidades essenciais do projeto:

Realizar um sweep automático de frequências Wi-Fi

O código altera periodicamente a frequência do PlutoSDR, permitindo procurar redes Wi-Fi em vários canais sem intervenção manual.

Enviar as PDUs decodificadas para o Wireshark em tempo real

Sempre que o flowgraph decodifica um frame (via Parse MAC), o snippet envia estes dados através de um socket UDP para que o Wireshark os interprete.

Este módulo Python permite transformar o flowgraph num sistema totalmente “hands-free”, capaz de varrer frequências, detetar pacotes e visualizar imediatamente os resultados no Wireshark.

2. Funcionamento do Sweep Automático

O sweep é realizado num thread independente, garantindo que o processamento do GNU Radio não é interrompido. O comportamento geral é:

Existe uma lista de frequências (por exemplo, canais Wi-Fi 1, 6, 11, 36, 40, etc.).

A cada intervalo (ex.: 1 segundo), o thread altera a frequência LO do PlutoSDR usando:

Após mudar de canal, o sistema começa a captar amostras daquela frequência.

A potência média do sinal é calculada e impressa no terminal, ajudando a identificar atividades Wi-Fi reais.

Este método permite procurar automaticamente qual canal contém tráfego de interesse.

3. Envio de PDUs para o Wireshark

Outra função importante do snippet é receber PDUs do GNU Radio e enviá-las diretamente para o Wireshark usando um socket UDP.

O processo é o seguinte:

O bloco Wireshark Connector envia as PDUs para o embedded Python block.

O snippet recebe cada PDU, converte-a para bytes e envia via UDP:
O Wireshark fica a escutar num porto definido (ex.: 52001).

Assim que chegam os dados, o Wireshark identifica-os como "User Datagram Protocol" e mostra o conteúdo — incluindo MAC header, frame type, length, etc.

Este mecanismo permite observar os pacotes Wi-Fi decodificados em tempo real, o que facilita a validação do sistema.

4. Vantagens e Resultados Obtidos

A utilização deste snippet trouxe vários benefícios observados durante o projeto:

Com o sweep ativo:

O sistema encontra automaticamente canais ativos sem necessidade de alterar a frequência manualmente.

Foi possível identificar canais com maior tráfego (beacons, data frames, ACKs).

A potência média mostrada no terminal serviu como indicador da presença de redes.

Com a integração Wireshark:

Os frames decodificados foram visualizados diretamente no Wireshark.

Tornou-se possível analisar headers MAC, comprimentos, tipos de frame e outras métricas.

Facilitou a depuração e validação da cadeia de receção.

5. Conclusão

A introdução do snippet Python tornou o sistema significativamente mais autónomo e funcional.
O sweep permitiu explorar múltiplos canais Wi-Fi sem intervenção humana, enquanto o envio de PDUs para o Wireshark introduziu monitorização em tempo real — um componente essencial para validar o pipeline do GNU Radio.

Este módulo complementa o recetor Wi-Fi, tornando o projeto mais completo e profissional.