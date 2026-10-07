## 1. Ligar o sensor ultrassônico (HC-SR04)

* O pino VCC do sensor vai no 5V do Arduino.
* O pino GND do sensor vai no GND do Arduino.
* O pino TRIG do sensor vai no pino 9 do Arduino.
* O pino ECHO do sensor vai no pino 8 do Arduino.

## 2. Ligar os motores no chip L293D

* Cada motor tem 2 fiozinhos:
* Motor da esquerda → vai nos pinos OUT1 e OUT2 do L293D.
* Motor da direita → vai nos pinos OUT3 e OUT4 do L293D.
 
## 3. Ligar o L293D no Arduino

* Pino 1 (EN1) → pino 6 do Arduino.
* Pino 2 (IN1) → pino 2 do Arduino.
* Pino 7 (IN2) → pino 3 do Arduino.
* Pino 10 (IN3) → pino 4 do Arduino.
* Pino 15 (IN4) → pino 5 do Arduino.
* Pino 9 (EN2) → pino 11 do Arduino.

## 4. Alimentação (energia)

* Pino 16 do L293D (VCC1) → no 5V do Arduino (para o chip funcionar).
* Pino 8 do L293D (VCC2) → no positivo da bateria 9V (para os motores).
* Pinos 4, 5, 12 e 13 do L293D → no GND (terra).
* O GND da bateria também precisa ir no mesmo GND do Arduino e do L293D.

<img width="700" height="500" alt="Vista-Esquemática" src="https://github.com/user-attachments/assets/21261906-90fc-4677-b5c7-5e72a94ce9c7" />
<img width="700" height="700" alt="Vista-Esquemática" src="https://github.com/user-attachments/assets/e499e246-4d18-41ba-a271-1a2a4e098b8f" />


