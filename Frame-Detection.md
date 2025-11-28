Week 3  semana de 9-11 a 15-11

Durante esta semana foi realizada a primeira simulação da parte do frame detection em que se utilizou o bloco QT GUI TIME SINK após o bloco de divisão para observar o tipo de forma de onda que esperamos da métrica do sincronismo do WIFI. A captura de tela com o formato de onda foi colocado no Git, sendo esta, muito semelhante à figura 2 do artigo.

Parâmetros importantes -> delay:16 ; variável window_size = 48 ; trigger mode = auto; trigger level = 0.95 ; Triger Delay a 5 nano ; ficheiro wifi: sample3_20MHz
 
Para fazer o teste foi utilizado o bloco File Source com um ficheiro de gravação de wifi fornecido pelos docentes da cadeira. 
Inicialmente foi realizada a simulação com os mesmos blocos mas com as componentes em default, em que deu a resposta de uma onda muito inconsistente e com muito ruído e além disso, era possível notar o modulo de WIFI em poucos instantes, mas impossível de fazer a captura de ecrã.

Para resolver esse problema, decidiu-se alterar o trigger entre 0 a 1 e o trigger do delay para conseguir manter a forma de onda por mais tempo e  conseguir observá-la.

A estrutura dos blocos é a mesma que a do artigo.

Observações da simulação:

-Eixo X (time) micro-segundos; Eixo Y (Amplitude) Valor da métrica que sai do bloco Divide (correlação normalizada);
-Zona antes dos 5micro é só ruído;
-Subida rápida até perto de 1: indica que há um padrão tipo WIFI, Acho que existe uma subida porque começa a ter a parte repetitiva.
- Depois aparece uma parte quase plano em que essa parte repetitiva está completamente na janela, sendo esta, uma correlação normalizada aproximadamente 1.
- Existe uma queda porque entra outras partes do frame ou ruído.
<img width="642" height="315" alt="image" src="https://github.com/user-attachments/assets/427fb9cc-b81e-4ee6-8816-28d31dcdd477" />



