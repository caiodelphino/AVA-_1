1.	INTRODUÇÃO

A Internet das Coisas (IoT) permite que dispositivos físicos realizem medições, processem informações e se comuniquem por meio de redes. Nesta prática, foi desenvolvido, em ambiente de simulação, um sistema de monitoramento de temperatura utilizando um ESP32, um sensor DHT22, conexão Wi-Fi e a plataforma ThingSpeak. O objetivo é realizar a leitura da temperatura pelo sensor, processar o valor no microcontrolador e, posteriormente, disponibilizá-lo em uma plataforma de monitoramento.


2.	METODOLOGIA

O objetivo geral da prática é desenvolver um sistema embarcado capaz de realizar a leitura de temperatura e transmitir os dados por uma conexão Wi-Fi para a plataforma ThingSpeak.
Como objetivos específicos, buscou-se: montar o circuito no ambiente Wokwi, conectar o sensor DHT22 ao ESP32, configurar o ambiente de desenvolvimento, realizar a leitura da temperatura, estabelecer a conexão do ESP32 com uma rede Wi-Fi simulada, criar um canal no ThingSpeak com um campo destinado à temperatura e preparar o sistema para o envio periódico dos dados.


3.	MATERIAIS E FERRAMENTAS

•	ESP32, utilizado como microcontrolador do sistema;
•	Sensor de temperatura e umidade DHT22;
•	Ambiente de simulação Wokwi;
•	Biblioteca DHT Sensor Library;
•	Biblioteca WiFi do ESP32;
•	Plataforma ThingSpeak.

Os principais dispositivos utilizados na prática foram o ESP32 e o sensor DHT22. O ESP32 foi utilizado como microcontrolador responsável por receber e processar os dados do sensor, além de estabelecer a conexão Wi-Fi para comunicação com a plataforma ThingSpeak. O DHT22 foi utilizado para realizar a medição da temperatura, enviando os dados ao ESP32 por meio de um pino digital.
 
O projeto foi desenvolvido e testado no ambiente de simulação Wokwi, enquanto o ThingSpeak foi utilizado para o recebimento e monitoramento dos dados de temperatura.
