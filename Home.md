#include "BluetoothSerial.h"

// Declarar una instancia de BluetoothSerial
BluetoothSerial SerialBT;

// Pines a los que están conectados los relevadores
const int rele1 = 13;
const int rele2 = 14;
const int rele3 = 27;
const int rele4 = 26;

void setup() {
  // Inicializar Bluetooth con el nombre "ESP32_BT_Control"
  SerialBT.begin("ESP32_BT_Control");
  Serial.begin(9600); // También inicializamos el monitor serial para depuración

  // Configurar los pines de los relevadores como salida
  pinMode(rele1, OUTPUT);
  pinMode(rele2, OUTPUT);
  pinMode(rele3, OUTPUT);
  pinMode(rele4, OUTPUT);

  // Inicializar relevadores apagados
  digitalWrite(rele1, LOW);
  digitalWrite(rele2, LOW);
  digitalWrite(rele3, LOW);
  digitalWrite(rele4, LOW);

  Serial.println("ESP32 listo para recibir comandos via Bluetooth");
}

void loop() {
  // Verificar si hay datos disponibles a través de Bluetooth
  if (SerialBT.available()) {
    char Estado = SerialBT.read(); // Leer el comando recibido por Bluetooth

    // Controlar relevadores según el comando recibido
    switch (Estado) {
      case '1':
        digitalWrite(rele1, LOW); // Encender relevador 1
        SerialBT.println("Relevador 1 encendido");
        Serial.println("Relevador 1 encendido");
        break;
      case '2':
        digitalWrite(rele1, HIGH); // Apagar relevador 1
        SerialBT.println("Relevador 1 apagado");
        Serial.println("Relevador 1 apagado");
        break;
      case '3':
        digitalWrite(rele2, LOW); // Encender relevador 2
        SerialBT.println("Relevador 2 encendido");
        Serial.println("Relevador 2 encendido");
        break;
      case '4':
        digitalWrite(rele2, HIGH); // Apagar relevador 2
        SerialBT.println("Relevador 2 apagado");
        Serial.println("Relevador 2 apagado");
        break;
      case '5':
        digitalWrite(rele3, LOW); // Encender relevador 3
        SerialBT.println("Relevador 3 encendido");
        Serial.println("Relevador 3 encendido");
        break;
      case '6':
        digitalWrite(rele3, HIGH); // Apagar relevador 3
        SerialBT.println("Relevador 3 apagado");
        Serial.println("Relevador 3 apagado");
        break;
      case '7':
        digitalWrite(rele4, LOW); // Encender relevador 4
        SerialBT.println("Relevador 4 encendido");
        Serial.println("Relevador 4 encendido");
        break;
      case '8':
        digitalWrite(rele4, HIGH); // Apagar relevador 4
        SerialBT.println("Relevador 4 apagado");
        Serial.println("Relevador 4 apagado");
        break;
      default:
        SerialBT.println("Comando no reconocido");
        Serial.println("Comando no reconocido");
        break;
    }
  }
}
