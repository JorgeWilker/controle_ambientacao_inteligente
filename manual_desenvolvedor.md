# **Manual do Desenvolvedor/Instalador**

## **Sistema de Controle de Ambientação Inteligente**

**Versão:** 1.0  

**Data:** 13/02/2026  

**Público:** Desenvolvedores, Técnicos e Instaladores

## **Índice**

1\. \[Arquitetura Técnica\]

2\. \[Estrutura do Código\]

3\. \[Instalação e Configuração\]

4\. \[Protocolo de Comunicação\]

5\. \[Hardware\]

6\. \[Extensibilidade\]

7\. \[Debugging\]

8\. \[Contribuindo\]

## **1\. Arquitetura Técnica**

### **1.1 Visão Geral do Sistema**

┌────────────────────────────────────────────────────┐  
│             BLYNK CLOUD (IoT Platform)             │  
└────────────────────┬───────────────────────────────┘  
                     │ HTTPS/WebSockets  
                     ▼  
        ┌────────────────────────────┐  
        │  BLYNK GATEWAY MODULE      │  
        │  \- ESP32 DevKit            │  
        │  \- WiFi STA Mode           │  
        │  \- Blynk Library 1.3.2     │  
        │  \- Virtual Pins Mapping    │  
        └────────────┬───────────────┘  
                     │ UART (TX27/RX26)  
                     │ COBS \+ CRC16  
                     ▼  
        ┌────────────────────────────┐  
        │  MESH GATEWAY MODULE       │  
        │  \- ESP32 DevKit            │  
        │  \- painlessMesh 1.5.7      │  
        │  \- RTC DS1307 (I2C)        │  
        │  \- SD Card Module (SPI)    │  
        └────────────┬───────────────┘  
                     │ WiFi Mesh  
           ┌─────────┼─────────┐  
           ▼         ▼         ▼  
    ┌──────────┐ ┌──────────┐ ┌──────────┐  
    │ EXT-SEN  │ │ INT-SEN  │ │ ACT-00   │  
    │  \-00     │ │  \-00     │ │          │  
    │          │ │          │ │          │  
    │ ESP32    │ │ ESP32    │ │ ESP32    │  
    │ AHT20    │ │ AHT20    │ │ PWM Out  │  
    │ BH1750   │ │ BH1750   │ │ GPIO Out │  
    └──────────┘ │ Soil Cap │ └──────────┘  
                 └──────────┘

### **1.2 Stack Tecnológico**

## **Plataforma de Desenvolvimento**

* **IDE:** Arduino IDE 1.8.x / PlatformIO  
* **Core:** ESP32 Arduino Core 2.x  
* **Linguagem:** C++ (Arduino Framework)  
* **Build System:** Arduino / CMake

## **Bibliotecas Principais**

// Comunicação Mesh  
\#include \<painlessMesh.h\>        // v1.5.7

// IoT Cloud  
\#include \<BlynkSimpleEsp32.h\>    // v1.3.2

// Sensores  
\#include \<Adafruit\_AHTX0.h\>      // v2.0.5 (AHT20)  
\#include \<BH1750.h\>              // v1.3.0 (Luminosidade)

// RTC e SD  
\#include \<RTClib.h\>              // v2.1.4  
\#include \<SD.h\>                  // Built-in  
\#include \<SPI.h\>                 // Built-in

## **Protocolos e Interfaces**

* **Wi-Fi:** IEEE 802.11 b/g/n (2.4 GHz)  
* **Mesh:** painlessMesh (baseia-se em ESP-NOW e WiFi)  
* **UART:** 115200 baud, 8N1 com COBS encoding  
* **I2C:** 100 kHz (sensores e RTC)  
* **SPI:** 4 MHz (SD Card)

### **1.3 Arquitetura de Software**

## 

## 

## **Camada de Abstração de Hardware (HAL)**

┌─────────────────────────────────────┐  
│      Application Layer              │  
│  \- Control Logic                    │  
│  \- User Interface                   │  
│  \- Data Logging                     │  
└──────────────┬──────────────────────┘  
               │  
┌──────────────▼──────────────────────┐  
│      Middleware Layer               │  
│  \- Mesh Protocol (mesh\_proto.h)     │  
│  \- UART IPC (ipc\_uart.h)            │  
│  \- Message Router                   │  
└──────────────┬──────────────────────┘  
               │  
┌──────────────▼──────────────────────┐  
│      HAL Layer                      │  
│  \- Sensor Abstraction               │  
│  \- Actuator Abstraction             │  
│  \- Communication Abstraction        │  
└──────────────┬──────────────────────┘  
               │  
┌──────────────▼──────────────────────┐  
│      Hardware Layer                 │  
│  \- ESP32, Sensors, Actuators        │  
└─────────────────────────────────────┘

## 

## **2\. Estrutura do Código**

### **2.1 Organização do Repositório**

controle\_ambientacao\_inteligente/  
├── README.md  
├── LICENSE  
│  
├── firmware/  
│   ├── blynk\_gateway/  
│   │   ├── blynk\_gateway.ino  
│   │   ├── config.h  
│   │   └── credentials.h.example  
│   │  
│   ├── mesh\_gateway/  
│   │   ├── mesh\_gateway.ino  
│   │   ├── config.h  
│   │   └── sd\_logger.cpp  
│   │  
│   ├── sensor\_module/  
│   │   ├── mesh\_sensor.ino  
│   │   ├── sensors.cpp  
│   │   └── sensors.h  
│   │  
│   ├── actuator\_module/  
│   │   ├── esp32c3\_actuator.ino  
│   │   ├── actuators.cpp  
│   │   └── actuators.h  
│   │  
│   └── libraries/  
│       ├── mesh\_proto/  
│       ├── ipc\_uart/  
│       ├── environment\_controller/  
│       └── sensor\_hal/  
│  
├── hardware/  
│   ├── schematic/  
│   │   └── system\_schematic.pdf  
│   ├── pcb/  
│   │   └── gerber\_files/  
│   └── bom.xlsx  
│  
├── docs/  
│   ├── RELATORIO\_FINAL.md  
│   ├── MANUAL\_USUARIO.md  
│   ├── MANUAL\_DESENVOLVEDOR.md  
│   └── images/  
│  
└── tests/  
    ├── unit\_tests/  
    └── integration\_tests/

### **2.2 Módulos Principais**

## **Blynk Gateway Module**

**Arquivo:** firmware/blynk\_gateway/blynk\_gateway.ino

**Responsabilidades:**

* Conexão com Blynk Cloud  
* Mapeamento de Virtual Pins para datastreams  
* Conversão de comandos Blynk → JSON Mesh  
* Encaminhamento via UART

**Principais Funções:**

void setup() {  
  // Inicialização WiFi e Blynk  
  // Configuração UART  
}

void loop() {  
  Blynk.run();  
  processUartMessages();  
}

// Virtual Pin Handlers  
BLYNK\_WRITE(V1) { /\* Temperatura setpoint \*/ }  
BLYNK\_WRITE(V10) { /\* LED PWM \*/ }  
BLYNK\_WRITE(V11) { /\* Ventilador entrada \*/ }

## **Mesh Gateway Module**

**Arquivo:** firmware/mesh\_gateway/mesh\_gateway.ino

**Responsabilidades:**

* Criação e gerenciamento da rede Mesh  
* Roteamento de mensagens Mesh ↔ UART  
* Registro de logs em SD Card  
* Manutenção de RTC

**Principais Funções:**

void setup() {  
  initMesh();  
  initRTC();  
  initSD();  
  initUART();  
}

void receivedCallback(uint32\_t from, String \&msg) {  
  // Processar mensagem Mesh  
  // Encaminhar para UART se destino \= blynk-gw  
  logToSD(msg);  
}

void sendToMesh(String msg, uint32\_t dest) {  
  mesh.sendSingle(dest, msg);  
}

## **Sensor Module**

**Arquivo:** firmware/sensor\_module/mesh\_sensor.ino

**Responsabilidades:**

* Leitura periódica de sensores  
* Publicação de telemetria via Mesh  
* Envio de heartbeats

**Principais Funções:**

void setup() {  
  initMesh();  
  initSensors(); // AHT20, BH1750, Soil  
}

void loop() {  
  mesh.update();  
    
  if (millis() \- lastTele \> TELE\_INTERVAL) {  
    sendTelemetry();  
  }  
    
  if (millis() \- lastHB \> HB\_INTERVAL) {  
    sendHeartbeat();  
  }  
}

void sendTelemetry() {  
  float temp \= aht.readTemperature();  
  float hum \= aht.readHumidity();  
  uint16\_t lux \= lightMeter.readLightLevel();  
    
  String msg \= createTeleMessage(temp, hum, lux);  
  mesh.sendBroadcast(msg);  
}

## **Actuator Module**

**Arquivo:** firmware/actuator\_module/esp32c3\_actuator.ino

**Responsabilidades:**

* Recepção de comandos de configuração  
* Controle de atuadores (PWM, GPIO)  
* Publicação de estado

**Principais Funções:**

void setup() {  
  initMesh();  
  initActuators();  
}

void receivedCallback(uint32\_t from, String \&msg) {  
  if (msgType \== "cfg") {  
    applyConfiguration(msg);  
    sendState();  
  }  
}

void setLED(uint8\_t brightness) {  
  ledcWrite(LED\_CHANNEL, brightness);  
}

void setFan(uint8\_t channel, uint8\_t speed) {  
  ledcWrite(channel, speed);  
}

### **2.3 Bibliotecas Customizadas**

## **mesh\_proto**

**Localização:** firmware/libraries/mesh\_proto/

**Função:** Protocolo de mensagens Mesh

**Estrutura de Mensagem:**

{  
  "v": 1,  
  "type": "tele|state|cfg|hb|hello|ack|time",  
  "src": "int-sen-00",  
  "dst": "\*|blynk-gw|msh-gw",  
  "ts": 1234567890,  
  "qos": 0|1,  
  "ref": "msg-id",  
  "data": { /\* payload específico \*/ }  
}

**API Principal:**

class MeshProto {  
public:  
  String createTele(String src, float t, float rh, uint16\_t lux);  
  String createCfg(String src, String dst, JsonObject cfg);  
  String createState(String src, JsonObject state);  
  String createHB(String src, uint32\_t uptime, int rssi);  
  String createACK(String src, String ref);  
    
  bool parse(String msg, JsonDocument& doc);  
};

## **ipc\_uart**

**Localização:** firmware/libraries/ipc\_uart/

**Função:** Comunicação UART com COBS \+ CRC16

**Features:**

* Framing com COBS (Consistent Overhead Byte Stuffing)  
* Checksum CRC16-CCITT  
* Buffer circular para recepção  
* Error detection

**API:**

class UartIPC {  
public:  
  void begin(uint8\_t rxPin, uint8\_t txPin, uint32\_t baud);  
  void send(String msg);  
  bool available();  
  String read();  
    
private:  
  uint16\_t calculateCRC(uint8\_t\* data, size\_t len);  
  bool verifyCRC(uint8\_t\* frame, size\_t len);  
};

## **3\. Instalação e Configuração**

### **3.1 Ambiente de Desenvolvimento**

## **Requisitos**

* **Arduino IDE** 1.8.19+ ou **PlatformIO** (VS Code Extension)  
* **ESP32 Board Support** 2.0.x  
* **Driver USB-UART:** CP210x ou CH340 (depende do DevKit)

## **Instalação do ESP32 Core (Arduino IDE)**

1\. Abrir Arduino IDE

2\. File → Preferences

3\. Additional Boards Manager URLs:

https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package\_esp32\_index.json

4\. Tools → Board → Boards Manager

5\. Buscar "ESP32" e instalar versão 2.0.x

## **Instalação de Bibliotecas**

Via Library Manager:

painlessMesh (1.5.7)  
Blynk (1.3.2)  
Adafruit AHTX0 (2.0.5)  
BH1750 (1.3.0)  
RTClib (2.1.4)

Via Git (bibliotecas customizadas):

cd \~/Arduino/libraries  
git clone \<url\_do\_repositorio\>  
\# Copiar pastas de libraries/ para \~/Arduino/libraries/

### **3.2 Compilação e Upload**

## **Configuração da Placa**

**Para ESP32 DevKit:**

* Board: "ESP32 Dev Module"  
* Upload Speed: 921600  
* CPU Frequency: 240 MHz  
* Flash Frequency: 80 MHz  
* Flash Size: 4MB (32Mb)  
* Partition Scheme: "Default 4MB with spiffs"

**Para todos os módulos:**

* Board: "ESP32 Dev Module"  
* Upload Speed: 921600  
* CPU Frequency: 240 MHz  
* Flash Frequency: 80 MHz  
* Flash Size: 4MB (32Mb)  
* Partition Scheme: "Default 4MB with spiffs"

## **Credenciais**

Copiar credentials.h.example para credentials.h:

// credentials.h  
\#define WIFI\_SSID "Sua\_Rede\_WiFi"  
\#define WIFI\_PASS "Sua\_Senha\_WiFi"  
\#define BLYNK\_AUTH "Seu\_Token\_Blynk"  
\#define MESH\_PREFIX "ambientacao\_mesh"  
\#define MESH\_PASSWORD "mesh\_senha\_aqui"  
\#define MESH\_PORT 5555

## **Compilar e Fazer Upload**

1\. Conectar ESP32 via USB

2\. Selecionar porta (Tools → Port)

3\. Selecionar sketch (ex: blynk\_gateway.ino)

4\. Sketch → Upload (Ctrl+U)

5\. Aguardar compilação e upload

### **3.3 Configuração de Hardware**

## **Pinout \- Mesh Gateway Module**

// RTC DS1307 (I2C)  
\#define RTC\_SDA 21  
\#define RTC\_SCL 22

// SD Card Module (SPI)  
\#define SD\_SCK  18  
\#define SD\_MISO 19  
\#define SD\_MOSI 23  
\#define SD\_CS   5

// UART para Blynk Gateway  
\#define UART\_TX 27  
\#define UART\_RX 26

## **Pinout \- Sensor Module**

// I2C Sensors  
\#define I2C\_SDA 21  
\#define I2C\_SCL 22

// Sensor de Solo (Analógico)  
\#define SOIL\_PIN 34  // ADC1\_CH6

## **Pinout \- Actuator Module (ESP32 DevKit)**

// PWM Outputs  
\#define LED\_PIN     25  // PWM CH0  
\#define FAN\_IN\_PIN  26  // PWM CH1  
\#define FAN\_OUT\_PIN 27  // PWM CH2

// Digital Outputs  
\#define NEBUL\_PIN   32  // GPIO  
\#define IRRIG\_PIN   33  // GPIO

## **4\. Protocolo de Comunicação**

### **4.1 Tipos de Mensagem**

## **HELLO (QoS=1)**

Enviado por novo nó ao entrar na rede.

{  
  "v": 1,  
  "type": "hello",  
  "src": "int-sen-00",  
  "dst": "msh-gw",  
  "ts": 1234567890,  
  "qos": 1,  
  "ref": "hello-001",  
  "data": {  
    "firmware": "mesh\_sensor\_v1.0",  
    "role": "sensor",  
    "sensors": \["aht20", "bh1750", "soil"\]  
  }  
}

**Resposta esperada:** ACK do gateway

## **TELE (QoS=0)**

Telemetria periódica de sensores.

{  
  "v": 1,  
  "type": "tele",  
  "src": "int-sen-00",  
  "dst": "\*",  
  "ts": 1234567890,  
  "qos": 0,  
  "data": {  
    "t\_in": 23.5,  
    "rh\_in": 55.2,  
    "lux\_in": 320,  
    "soil\_moist": 60  
  }  
}

## **CFG (QoS=1)**

Comando de configuração para atuador.

{  
  "v": 1,  
  "type": "cfg",  
  "src": "blynk-gw",  
  "dst": "act-00",  
  "ts": 1234567890,  
  "qos": 1,  
  "ref": "cfg-042",  
  "data": {  
    "mode": "auto",  
    "led\_brig": 80,  
    "intake\_pwm": 50,  
    "exhaust\_pwm": 30,  
    "humidifier": 1  
  }  
}

**Resposta esperada:** ACK \+ STATE

## **STATE (QoS=0)**

Estado atual dos atuadores.

{  
  "v": 1,  
  "type": "state",  
  "src": "act-00",  
  "dst": "\*",  
  "ts": 1234567890,  
  "qos": 0,  
  "data": {  
    "mode": "auto",  
    "led\_brig": 80,  
    "led\_rgb": \[255, 200, 150\],  
    "intake\_pwm": 50,  
    "exhaust\_pwm": 30,  
    "humidifier": 1,  
    "irrigation": 0  
  }  
}

## **HB (Heartbeat, QoS=0)**

Verificação periódica de conexão.

{  
  "v": 1,  
  "type": "hb",  
  "src": "int-sen-00",  
  "dst": "\*",  
  "ts": 1234567890,  
  "qos": 0,  
  "data": {  
    "uptime\_s": 3600,  
    "rssi": \-56,  
    "free\_heap": 245000  
  }  
}

## **ACK (Acknowledgement)**

Confirmação de recebimento (para mensagens QoS=1).

{  
  "v": 1,  
  "type": "ack",  
  "src": "msh-gw",  
  "dst": "int-sen-00",  
  "ref": "hello-001",  
  "data": {}  
}

## **TIME (QoS=0)**

Sincronização de tempo.

{  
  "v": 1,  
  "type": "time",  
  "src": "msh-gw",  
  "dst": "\*",  
  "ts": 1234567890,  
  "data": {  
    "epoch": 1707825600,  
    "tz\_offset": \-180  
  }  
}

### **4.2 Fluxo de Comunicação**

## **Inicialização de Nó**

Novo Nó → Mesh: HELLO (QoS=1)  
           ↓  
     Mesh Gateway: Processa e loga  
           ↓  
     Mesh Gateway → Nó: ACK  
           ↓  
     Mesh Gateway → Todos: TIME  
           ↓  
     Nó: Sincroniza timestamp

## **Telemetria Periódica**

Sensor (a cada 30s):  
  Lê sensores  
  Cria mensagem TELE  
  Broadcast na Mesh  
     ↓  
Mesh Gateway:  
  Recebe TELE  
  Loga em SD  
  Encaminha via UART para Blynk GW  
     ↓  
Blynk Gateway:  
  Parseia JSON  
  Atualiza Virtual Pins  
  Envia para Blynk Cloud

## **Comando de Controle**

Usuário (App Blynk):  
  Ajusta slider LED → V10  
     ↓  
Blynk Cloud → Blynk GW  
     ↓  
Blynk GW:  
  BLYNK\_WRITE(V10) triggered  
  Cria mensagem CFG  
  Envia via UART  
     ↓  
Mesh Gateway:  
  Recebe via UART  
  Parseia JSON  
  Envia para destino (act-00)  
     ↓  
Atuador:  
  Recebe CFG (QoS=1)  
  Aplica configuração  
  Envia ACK  
  Envia STATE atualizado  
     ↓  
(Fluxo reverso até Blynk atualizar interface)

### **4.3 Quality of Service (QoS)**

**QoS \= 0:** Fire and forget (sem confirmação)  

**QoS \= 1:** At least once (requer ACK)

**Implementação de Retry:**

void sendWithQoS(String msg, uint32\_t dest, String ref) {  
  const int MAX\_RETRIES \= 3;  
  const int RETRY\_TIMEOUT \= 2000; // ms  
    
  for (int i \= 0; i \< MAX\_RETRIES; i++) {  
    mesh.sendSingle(dest, msg);  
      
    if (waitForACK(ref, RETRY\_TIMEOUT)) {  
      return; // ACK recebido  
    }  
  }  
    
  Serial.println("Falha após " \+ String(MAX\_RETRIES) \+ " tentativas");  
}

## **5\. Hardware**

### **5.1 Lista de Materiais (BOM)**

| Item | Qtd | Descrição | Custo Unit. | Total |
| :---- | :---- | :---- | :---- | :---- |
| **ESP32-WROOM-32U** | 4 | Microcontrolador 32-bit | R$ 40,45 | R$ 161,80 |
| **AHT10** | 2 | Sensor Temp/Umid I2C | R$ 14,08 | R$ 28,16 |
| **BH1750** | 2 | Sensor Luz I2C | R$ 18,12 | R$ 36,24 |
| **RTC DS1307** | 1 | Real-Time Clock I2C | R$ 6,44 | R$ 6,44 |
| **Módulo cartão SD** | 1 | Leitor SD SPI | R$ 9,35 | R$ 9,35 |
| **Sensor Umidade Solo** | 1 | Capacitivo analógico | R$ 10,95 | R$ 10,95 |
| **Ventilador 12V** | 4 | 40mm PWM | R$ 16,50 | R$ 66,00 |
| **Nebulizador 5V** | 1 | Ultrassônico 5V | R$ 34,92 | R$ 34,92 |
| **Fita LED 12V** | 1 | RGB ou white PWM | R$ 55,99 | R$ 55,99 |
| **Bomba d'água 12V** | 1 | Kit irrigação | R$ 50,13 | R$ 50,13 |
| **Fonte 5V/2A** | 1 | Alimentação módulos | R$ 19,00 | R$ 19,00 |
| **Fonte 5V/1A** | 2 | Alimentação módulos | R$ 11,70 | R$ 23,40 |
| **MOSFET (módulo)** | 4 | Driver PWM | R$ 15,32 | R$ 61,27 |
| **LM2596** | 1 | Regulador tensão | \- | \- |
| **Placa perfurada** | 3 | Montagem | R$ 14,51 | R$ 43,54 |
| **Caixa IP67** | 4 | Proteção módulos | R$ 13,80 | R$ 55,20 |
| **Jack P4 2,1mm** | 3 | Conectores alimentação | R$ 2,00 | R$ 6,00 |
| **Barra 40 pinos** | 6 | Conectores | R$ 1,80 | R$ 10,80 |
| **Antena Wi-Fi** | 5 | Antena externa | R$ 6,53 | R$ 32,65 |
| **Estufa** | 1 | Mini-estufa (15L) | R$ 29,90 | R$ 29,90 |
| **\*\*TOTAL\*\*** | **\*\*R$ 741,74\*\*** |  |  |  |

\*Nota: custos reais adquiridos conforme comprovantes.\*

### **5.2 Esquemáticos**

## **Gateway Module \- Conexões**

ESP32 (Blynk Gateway)  
├─ TX2 (GPIO27) ──→ RX Mesh GW  
├─ RX2 (GPIO26) ←── TX Mesh GW  
├─ 3.3V → Alimentação  
└─ GND ──→ Ground comum

ESP32 (Mesh Gateway)  
├─ SDA (21) ──→ RTC SDA, Sensores\*  
├─ SCL (22) ──→ RTC SCL, Sensores\*  
├─ MOSI (23) ──→ SD MOSI  
├─ MISO (19) ←── SD MISO  
├─ SCK (18) ──→ SD SCK  
├─ CS (5) ──→ SD CS  
├─ TX2 (27) ──→ RX Blynk GW  
├─ RX2 (26) ←── TX Blynk GW  
└─ 3.3V, GND

RTC DS1307  
├─ VCC ──→ 5V (ou 3.3V com diodo)  
├─ SDA ──→ ESP32 GPIO21  
├─ SCL ──→ ESP32 GPIO22  
├─ BAT ──→ CR2032 (+)  
└─ GND

SD Card Module  
├─ VCC ──→ 5V  
├─ MOSI ──→ ESP32 GPIO23  
├─ MISO ──→ ESP32 GPIO19  
├─ SCK ──→ ESP32 GPIO18  
├─ CS ──→ ESP32 GPIO5  
└─ GND

\*Sensores podem ser conectados via barramento I2C compartilhado

## **Sensor Module \- Conexões**

ESP32 (Sensor)  
├─ SDA (21) ──→ AHT20 SDA, BH1750 SDA  
├─ SCL (22) ──→ AHT20 SCL, BH1750 SCL  
├─ GPIO34 ←── Sensor Solo (Analógico)  
└─ 3.3V, GND

AHT20 (I2C addr: 0x38)  
├─ VCC ──→ 3.3V  
├─ SDA ──→ ESP32 GPIO21  
├─ SCL ──→ ESP32 GPIO22  
└─ GND

BH1750 (I2C addr: 0x23 ou 0x5C)  
├─ VCC ──→ 3.3V  
├─ SDA ──→ ESP32 GPIO21  
├─ SCL ──→ ESP32 GPIO22  
├─ ADDR ──→ GND (addr 0x23) ou VCC (0x5C)  
└─ GND

Sensor Solo Capacitivo  
├─ VCC ──→ 3.3V ou 5V  
├─ OUT ──→ ESP32 GPIO34 (ADC1\_CH6)  
└─ GND

## **Actuator Module \- Circuito de Potência**

ESP32 DevKit  
├─ GPIO25 (PWM) ──→ Gate MOSFET (LED)  
├─ GPIO26 (PWM) ──→ Gate MOSFET (Fan In)  
├─ GPIO27 (PWM) ──→ Gate MOSFET (Fan Out)  
├─ GPIO32 ──→ Relé/MOSFET (Nebulizador 5V)  
├─ GPIO33 ──→ Relé/MOSFET (Solenóide 12V)  
└─ GND

MOSFET Driver (repetir 4x)  
┌──────────────┐  
│ ESP32 GPIO ──┼─── 10kΩ R ─── Gate (IRFZ44N)  
│              │  
│ GND ─────────┼─── 100kΩ R ─ Gate (pull-down)  
└──────────────┘

MOSFET (IRFZ44N)  
├─ Drain ──→ Carga (LED, Fan, etc.)  
├─ Source ──→ GND  
└─ Gate ←── Driver

Fita LED 12V  
├─ (+) ──→ 12V  
└─ (-) ──→ Drain MOSFET

Ventilador 12V PWM  
├─ (+) ──→ 12V  
├─ (-) ──→ Drain MOSFET  
└─ PWM ──→ ESP32 (feedback, se disponível)

Nebulizador 5V  
├─ (+) ──→ 5V via Relé  
└─ (-) ──→ GND

Solenóide 12V  
├─ (+) ──→ 12V via Relé  
├─ (-) ──→ GND  
└─ Diodo Flyback (1N4007) em paralelo

### **5.3 Considerações de PCB**

**Layout recomendado:**

* **2 camadas** (suficiente para prototipagem)  
* **Separação de planos:** Digital / Analógico / Potência  
* **Largura de trilhas:**

  \- Sinais: 0.3mm

  \- Alimentação 3.3V: 0.5mm

  \- Alimentação 12V/5A: 1.5mm+

* **Vias:** 0.6mm drill, 1.0mm pad  
* **Clearance mínimo:** 0.3mm

**Componentes críticos:**

* Capacitores de desacoplamento (100nF) próximos aos CIs  
* Capacitores de reserva (100uF-1000uF) nas entradas de alimentação  
* Proteção ESD em pinos expostos  
* Diodos flyback em cargas indutivas

## **6\. Extensibilidade**

### **6.1 Adicionando Novos Sensores**

## **Exemplo: Sensor de CO2 (MH-Z19B)**

**1\. Hardware:**

* Conectar TX/RX do MH-Z19B ao ESP32 (ex: GPIO16/17)  
* Alimentação 5V

**2\. Biblioteca:**

\#include \<MHZ19.h\>

MHZ19 mhz19;  
HardwareSerial co2Serial(2); // Serial2

void setup() {  
  co2Serial.begin(9600, SERIAL\_8N1, 16, 17);  
  mhz19.begin(co2Serial);  
}

int readCO2() {  
  int ppm \= mhz19.getCO2();  
  return ppm;  
}

**3\. Atualizar Protocolo:**

Adicionar campo co2\_ppm nas mensagens TELE:

{  
  "type": "tele",  
  "src": "int-sen-00",  
  "data": {  
    "t\_in": 23.5,  
    "rh\_in": 55.2,  
    "lux\_in": 320,  
    "soil\_moist": 60,  
    "co2\_ppm": 450  
  }  
}

**4\. Atualizar Dashboard Blynk:**

* Adicionar Virtual Pin (ex: V15)  
* Widget: Value Display  
* Label: "CO2 (ppm)"

### **6.2 Adicionando Novos Atuadores**

## **Exemplo: Aquecedor 12V**

**1\. Hardware:**

* MOSFET \+ Driver no ESP32 DevKit (GPIO14)  
* Carga: Resistência de aquecimento 12V

**2\. Código:**

\#define HEATER\_PIN 7

void setup() {  
  pinMode(HEATER\_PIN, OUTPUT);  
  digitalWrite(HEATER\_PIN, LOW);  
}

void setHeater(bool state) {  
  digitalWrite(HEATER\_PIN, state ? HIGH : LOW);  
}

**3\. Protocolo:**

Adicionar campo heater em CFG e STATE:

{  
  "type": "cfg",  
  "dst": "act-00",  
  "data": {  
    ...  
    "heater": 1  
  }  
}

**4\. Lógica de Controle:**

void applyConfig(JsonObject cfg) {  
  if (cfg.containsKey("heater")) {  
    bool state \= cfg\["heater"\];  
    setHeater(state);  
  }  
}

### **6.3 Criando Novos Perfis**

**Arquivo:** environment\_controller.h

struct Profile {  
  String name;  
  float temp\_sp;      // Setpoint temperatura  
  float temp\_hyst;    // Histerese temperatura  
  float rh\_sp;        // Setpoint umidade  
  float rh\_hyst;      // Histerese umidade  
  uint16\_t lux\_sp;    // Setpoint luminosidade  
  uint8\_t soil\_sp;    // Setpoint umidade solo  
};

Profile profiles\[\] \= {  
  {"Residencial", 22.0, 2.0, 50.0, 10.0, 300, 0},  
  {"Estufa", 25.0, 3.0, 60.0, 5.0, 800, 60},  
  {"Germinação", 28.0, 1.0, 80.0, 5.0, 200, 70},  
  // Adicionar novos perfis aqui  
};

**Salvar perfil customizado em EEPROM/SD:**

void saveProfile(Profile p) {  
  File file \= SD.open("/profiles/custom.json", FILE\_WRITE);  
    
  StaticJsonDocument\<256\> doc;  
  doc\["name"\] \= p.name;  
  doc\["temp\_sp"\] \= p.temp\_sp;  
  // ... outros campos  
    
  serializeJson(doc, file);  
  file.close();  
}

### **6.4 Expandindo a Rede Mesh**

**Adicionando novo nó:**

1\. Programar ESP32 com firmware de sensor ou atuador

2\. Configurar variáveis:

   \`cpp

   \#define NODE\_NAME "ext-sen-01"  // ID único

   \#define MESH\_PREFIX "ambientacao\_mesh"

   \#define MESH\_PASSWORD "mesh\_senha\_aqui"

   \#define MESH\_PORT 5555

   \`

3\. Ligar o módulo \- ele automaticamente se conecta à Mesh

4\. Gateway detecta novo nó (mensagem HELLO)

5\. Nó entra em operação

**Limite prático:** \~10 nós por rede Mesh.

## **7\. Debugging**

### **7.1 Serial Monitor**

**Configuração:**

* Baud rate: 115200  
* Line ending: "Both NL & CR"

**Mensagens de Debug:**

\#define DEBUG\_SERIAL 1

void debugPrint(String msg) {  
  \#ifdef DEBUG\_SERIAL  
    Serial.println("\[" \+ String(millis()) \+ "\] " \+ msg);  
  \#endif  
}

**Output exemplo:**

\[1234\] Initializing Mesh...  
\[2345\] Mesh ready. Node ID: 3456789012  
\[3456\] Sensors initialized  
\[5678\] Sending HELLO to msh-gw  
\[6789\] ACK received for hello-001  
\[8901\] Telemetry sent: T=23.5 RH=55.2

### **7.2 Análise de Logs**

**Localização:** Cartão SD, /logs/YYYYMMDD\_HHMMSS.log

**Formato:**

2026-02-13 10:00:00.123 \[mesh\] RX from 3456789012: {"type":"tele",...}  
2026-02-13 10:00:01.456 \[uart\] TX to blynk-gw: {"type":"tele",...}  
2026-02-13 10:00:02.789 \[mesh\] TX to act-00: {"type":"cfg",...}

**Ferramentas de análise:**

Python script para parsear logs:

import json  
from datetime import datetime

def parse\_log(filename):  
    with open(filename, 'r') as f:  
        for line in f:  
            timestamp, tag, msg \= line.split(' ', 2\)  
              
            if '"type":"tele"' in msg:  
                \# Extrair telemetria  
                data \= json.loads(msg.split(': ', 1)\[1\])  
                print(f"{timestamp}: Temp={data\['data'\]\['t\_in'\]}")

parse\_log('20260213\_100000.log')

### **7.3 Ferramentas de Diagnóstico**

## **mesh\_sniffer Module**

**Função:** Monitorar todo tráfego da rede Mesh

**Uso:**

1\. Programar ESP32 com mesh\_sniffer.ino

2\. Conectar via Serial Monitor

3\. Observar todas as mensagens Mesh decodificadas

**Output:**

\[TELE\] int-sen-00 → \*  
  t\_in: 23.5°C  
  rh\_in: 55.2%  
  lux\_in: 320 lux

\[CFG\] blynk-gw → act-00 (QoS=1, ref=cfg-042)  
  led\_brig: 80  
  intake\_pwm: 50

\[ACK\] act-00 → blynk-gw (ref=cfg-042)

\[STATE\] act-00 → \*  
  led\_brig: 80  
  intake\_pwm: 50

## **Blynk Debug Console**

No app Blynk:

* Menu → Project Settings → Enable Server Logging  
* Ver logs de comunicação Blynk ↔ Hardware

## **WiFi Signal Analyzer**

Usar app móvel (ex: WiFi Analyzer) para:

* Verificar força do sinal (RSSI)  
* Detectar interferências  
* Otimizar posicionamento dos módulos

### **7.4 Problemas Comuns**

## **Mensagens não chegam ao destino**

**Debug:**

1\. Verificar RSSI no heartbeat (deve ser \> \-70 dBm)

2\. Conferir dst no JSON (endereço correto?)

3\. Verificar se nó está na Mesh (mesh\_sniffer)

4\. Checar QoS e ACKs

## **SD card não grava**

**Debug:**

1\. Serial: SD.begin(SD\_CS) retorna true?

2\. Formatar como FAT32

3\. Verificar conexões SPI

4\. Testar com outro cartão

## **Sensores I2C não respondem**

**Debug:**

\#include \<Wire.h\>

void scanI2C() {  
  Wire.begin(21, 22);  
    
  for (byte addr \= 1; addr \< 127; addr++) {  
    Wire.beginTransmission(addr);  
    if (Wire.endTransmission() \== 0\) {  
      Serial.printf("Device found at 0x%02X\\n", addr);  
    }  
  }  
}

Endereços esperados:

* AHT20: 0x38  
* BH1750: 0x23 ou 0x5C  
* DS1307: 0x68

## **8\. Contribuindo**

### **8.1 Padrões de Código**

**Estilo:**

* **Indentação:** 2 espaços (sem tabs)  
* **Naming:**

  \- Variáveis: camelCase

  \- Constantes: UPPER\_CASE

  \- Funções: camelCase()

  \- Classes: PascalCase

**Comentários:**

// Comentários inline devem ser claros e concisos

/\*\*  
 \* Comentários de função devem descrever:  
 \* @param param1 Descrição do parâmetro  
 \* @return Descrição do retorno  
 \*/  
float calculateAverage(float\* values, int count) {  
  // Implementação  
}

### **8.2 Processo de Desenvolvimento**

**Branch Strategy:**

main (produção)  
  ├─ develop (desenvolvimento)  
  │   ├─ feature/nova-funcionalidade  
  │   ├─ bugfix/correcao-sensor  
  │   └─ hotfix/critical-fix

**Workflow:**

1\. Fork do repositório

2\. Criar branch: git checkout \-b feature/minha-feature

3\. Desenvolver e commitar

4\. Push: git push origin feature/minha-feature

5\. Abrir Pull Request para develop

**Commit Messages:**

feat: Adiciona suporte ao sensor MH-Z19B  
fix: Corrige leitura de umidade do solo  
docs: Atualiza manual do desenvolvedor  
test: Adiciona testes para protocolo Mesh

### **8.3 Testes**

## **Unit Tests**

Usar framework **AUnit** (Arduino):

\#include \<AUnit.h\>

test(MeshProto\_CreateTele) {  
  MeshProto proto;  
  String msg \= proto.createTele("test-node", 23.5, 55.0, 320);  
    
  StaticJsonDocument\<512\> doc;  
  deserializeJson(doc, msg);  
    
  assertEqual("tele", doc\["type"\].as\<String\>());  
  assertEqual(23.5, doc\["data"\]\["t\_in"\], 0.1);  
}

## **Integration Tests**

Testar fluxo completo:

1\. Sensor envia TELE

2\. Gateway recebe e loga

3\. Blynk atualiza Virtual Pin

**Mock de hardware** quando necessário.

### **8.4 Documentação**

**Atualizar sempre que:**

* Adicionar nova funcionalidade  
* Alterar protocolo de mensagens  
* Modificar pinout  
* Criar nova biblioteca

**Formato:**

* README.md para visão geral  
* Comentários inline no código  
* Markdown docs/ para detalhes

## **9\. Referências Técnicas**

### **9.1 Datasheets**

* \[ESP32 Technical Reference\](https://www.espressif.com/sites/default/files/documentation/esp32\_technical\_reference\_manual\_en.pdf)  
* \[AHT20 Datasheet\](https://server4.eca.ir/eshop/AHT20/Aosong\_AHT20\_en\_draft\_0c.pdf)  
* \[BH1750 Datasheet\](https://www.mouser.com/datasheet/2/348/bh1750fvi-e-186247.pdf)  
* \[DS1307 Datasheet\](https://datasheets.maximintegrated.com/en/ds/DS1307.pdf)

### **9.2 Bibliotecas**

* \[painlessMesh GitHub\](https://gitlab.com/painlessMesh/painlessMesh)  
* \[Blynk Library\](https://github.com/blynkkk/blynk-library)  
* \[Adafruit AHTX0\](https://github.com/adafruit/Adafruit\_AHTX0)  
* \[BH1750 Library\](https://github.com/claws/BH1750)  
* \[RTClib\](https://github.com/adafruit/RTClib)

### **9.3 Recursos Online**

* **ESP32 Arduino Core Docs:** https://docs.espressif.com/projects/arduino-esp32/  
* **PlatformIO Docs:** https://docs.platformio.org/  
* **Blynk Docs:** https://docs.blynk.io/  
* **Forums:**

  \- ESP32.com

  \- Arduino Forum

  \- Stack Overflow (tag: esp32)

## **10\. Licença e Créditos**

**Licença:** Apache 2.0 (ver arquivo LICENSE no repositório)

**Desenvolvido por:**

* Gabriel Mattano da Silva  
* Jorge Wilker Mamede de Andrade  
* Roger de Lima Araujo de Melo

**Programa:** EmbarcaTech \- 3ª Fase  

**Instituição:** Hardware BR  

**Ano:** 2025-2026

**Versão do Manual:** 1.0  

**Data:** 13/02/2026

\*Para contribuições, abra uma issue ou pull request no GitHub.\*

