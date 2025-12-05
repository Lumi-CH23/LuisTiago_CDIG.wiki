Week 5 semana de 24//11 a 28//11
 
Nesta semana foi testado um bloco AGC, ou seja, um bloco que mede a força do sinal recebido com um objetivo de ter um ganho adaptativo, perto do valor alvo. Este valor alvo é possível de ser definido nas configurações do bloco no gnu radio. 
O codigo em python ja esta partilhado no git.

  1.Função do AGC no Sistema de Receção Wi-Fi

O Automatic Gain Control (AGC) é um bloco essencial na receção de sinais Wi-Fi, pois ajusta automaticamente o ganho aplicado ao sinal recebido. O objetivo é manter a potência do sinal dentro de um intervalo ideal para que os blocos seguintes do processamento possam operar corretamente.

No contexto da receção Wi-Fi com SDR, o AGC é importante porque:

A potência do sinal recebido varia com distância, obstáculos e interferências.

O sincronismo (Short e Long Training Symbols) assume amplitudes dentro de valores previsíveis.

A equalização do canal (LMS/LS) depende de amplitudes estáveis.

Sem AGC podem ocorrer erros no decode, falhas no sincronismo e perdas de frames.

O AGC ajusta o ganho com base na diferença entre a amplitude atual do sinal e uma amplitude alvo, estabilizando rapidamente o nível de potência.


  2.Com AGC ativado:

A amplitude estabiliza rapidamente.

O bloco WiFi Sync Short deteta preâmbulos com maior consistência.

A quantidade de frames decodificados aumenta significativamente.

O equalizador LMS apresenta melhor desempenho.

Reduzem-se erros como symbol length inconsistentes ou falhas no decode MAC.

Sem AGC:

O sinal pode saturar ou ficar demasiado fraco.

O sincronismo pode falhar e poucos frames são detetados.

A receção torna-se muito sensível à distância e ao ambiente.

Frames Wi-Fi raramente aparecem no terminal.

  3.Conclusão

A utilização do AGC tornou o sistema mais estável, robusto e capaz de detetar frames Wi-Fi reais de forma consistente. Sem AGC, o desempenho da cadeia Wi-Fi degrada-se significativamente, resultando em perda de pacotes e falhas nos blocos de sincronismo e equalização.

Assim, o AGC é considerado um componente essencial num recetor SDR para sinais 802.11.


Um dos problemas da semana foi não ter um sweep para encontrar a frequência do canal de wifi. 
Aspetos a melhoror no wireshark, para coloca-lo em real-time fazendo com que seja possível ver os ACKs, SSID no instante em que o pluto apanha wifi.