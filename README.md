# UART-I2C-and-SPI-communication-practical

## Aim 

To demonstrate three common embedded communication buses and 
identify where each is useful in automation and IoT. 

## Learning Objectives 

• Transmit a serial message using UART. 
• Read a shared sensor/display using I2C. 
• Exchange bytes using SPI. 
• Compare wiring, addressing and speed characteristics qualitatively. 

## Required Components / Software 

• Arduino/ESP32 
• I2C LCD or I2C sensor 
• SPI device such as microSD module or SPI display (or two-board SPI 
demo) 
• USB-UART or second board 
• Jumper wires 

## Theory 

UART is a point-to-point asynchronous serial interface with TX/RX. I2C is a 
two-wire addressed bus commonly used for sensors and displays. SPI uses clock 
and separate data/control lines and is often chosen for higher-throughput local 
peripherals. Exact voltage levels and supported pins depend on the selected board. 


## Procedure 

1) Part A UART: open Serial Monitor and send a command.

2) Part B I2C: scan the bus and identify a connected device address. 

3) Part C SPI: use a simple device/library test or two-board loopback where 
supported. 

4) Record the number of wires, addressing method and typical use case.
   
## Program / Logic 

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// LCD address (commonly 0x27 or 0x3F)
LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup()
{
  // UART communication
  Serial.begin(9600);

  Serial.println("UART Communication");
  Serial.println("Arduino Nano is working!");
  Serial.println("Hello from Arduino");

  // I2C communication
  Wire.begin();

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("I2C Communication");

  lcd.setCursor(0, 1);
  lcd.print("Address: 0x27");

  // Scan I2C devices
  Serial.println();
  Serial.println("I2C Device Scanner");
  Serial.println("------------------");

  byte error;
  int address;
  int count = 0;

  for (address = 1; address < 127; address++)
  {
    Wire.beginTransmission(address);
    error = Wire.endTransmission();

  if (error == 0)
  Serial.print("I2C Device Found: 0x");
      if (address < 16)
        Serial.print("0");

  Serial.println(address, HEX);
      count++;
    }
  }

  if (count == 0)
  {
    Serial.println("No I2C devices found");
  }
}

void loop()
{
  // UART continuous message
  Serial.println("UART Data Transmission");

  delay(2000);
}


## Expected Output 

UART -> text appears on terminal. 

I2C -> device address appears, typically as hexadecimal. 

SPI -> transferred byte can be observed with a compatible slave/loopback setup. 

## Output

<img width="1920" height="1080" alt="Screenshot (153)" src="https://github.com/user-attachments/assets/a9b86166-d4cf-4f8b-a4a1-54c3288778df" />

## Result 

The student demonstrates and compares UART, I2C and SPI communication. 

## Viva Questions 

• Why are TX and RX crossed for UART? 
• What is an I2C address? 
• Does SPI use chip-select? 
• Which bus is simplest for a single serial sensor? 
• Why must grounds be referenced appropriately? 

## Troubleshooting 

• No UART data: check baud rate and TX/RX routing. 
• I2C scanner shows nothing: check SDA/SCL and pull-ups. 
• SPI device not responding: check CS and SPI mode. 
## Extension Activity 
Connect a real sensor/display over I2C and stream its values to an MQTT 
node. 
54
