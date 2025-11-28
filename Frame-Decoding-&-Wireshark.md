week 4 (17 de novembro a 21 de novembro)

File Source -> terceiro recording da pasta.

---Nesta semana conseguimos simular a segunda parte do trabalho, ou seja, a parte do frame decoding, com outros blocos como: WIFI Frame Equalizer, WIFI Decode MAC e WIFI Parse MAC,  que têm mesma função dos blocos do artigo (figura 1), assim obtendo vários resultados, verificando se o equalizer reconstruía os símbolos sem erros, se o decodificador MAC gerava tramas válidas e se os valores obtidos faziam sentido dentro do standard IEEE 802.11.  

--Durante o primeiro teste o terminal apresentou os seguintes valores como:

decode_mac: encoding: 4 – length: 14 – symbols: 2
decode_mac: encoding: 3 – length: 32 – symbols: 4
parse_mac : length: 19
parse_mac : length: 28

-Estes valores correspondem a:

encoding – tipo de modulação/codificação

length – tamanho do payload MAC

symbols – quantidade de símbolos OFDM necessários para transportar a trama

-Valores esperados:

SYMBOLS entre 2 e 8 (frames curtos, ACK, QoS Null, etc.)

LENGTH valores típicos (10–30 bytes para ACKs, 30–200 bytes para Data/Management

-Ocasionalmente surgiam valores como:
decode_mac: encoding: 2 – length: 230 – symbols: 92; Este comportamento não é normal, pois frames Wi-Fi raramente usam 92 símbolos OFDM.

Causa identificada: Isto acontece quando a equalização falha ou quando o SIGNAL field é decodificado incorretamente.

Solução Aplicada: Troca de algoritmo no Frame Equalizer para LMS.

-Ao alterar o equalizador para LMS, o sistema passou a ajustar dinamicamente os coeficientes de equalização a cada símbolo, compensando as variações do canal. Esta adaptação permitiu decodificar corretamente o campo SIGNAL, estabilizar os valores de encoding/length/symbols, e obter tramas MAC válidas.

-Assim, apesar de o LS ser uma abordagem clássica, o LMS revelou-se mais adequado para as condições reais da captura Wi-Fi deste projeto.

---No final da semana, foi colocada o bloco wireshark para servir de validação externa e independente da implementação do GNU RADIO, porém por razões desconhecidas o bloco dava erro no flowchart. Consequentemente, desistimos da ideia de colocar o bloco wireshark e foi resolvida da seguinte maneira: 

--Exportação das Tramas MAC para PCAP 

-Embora o GNU Radio decodifique tramas MAC, não grava automaticamente em formato PCAP.
Para isso foi criado um script externo Python que:

-Recebe PDUs do WiFi Parse MAC através de UDP;
-Escreve cabeçalhos PCAP corretos;
-Guarda as tramas no ficheiro wifi.pcap;

---Resultados da semana:


<img width="625" height="620" alt="image" src="https://github.com/user-attachments/assets/28e26f75-f045-4645-99ee-d5976d057856" />

<img width="1013" height="779" alt="image" src="https://github.com/user-attachments/assets/9eb21727-dc0e-4be7-84f0-953b9bbe61f4" />

