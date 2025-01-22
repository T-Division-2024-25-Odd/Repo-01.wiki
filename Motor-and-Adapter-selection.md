1. Motor and Adapter selection Motor and Adapter selection

DC MOTOR SELECTION 100RPM DC Motor Angular velocity=(speed/60)2pi =(100/60)2pi =10.47 rad/sec TORQUE=12W/10.47 rad/sec T =1.14 Nm

10RPM DC MOTOR Angular velocity=(speed/60)2pi =(10/60)2pi =1.046 rad/sec TORQUE=12W/1.046 rad/sec T=11.304 Nm
DC MOTOR SELECTION
100RPM DC Motor
Angular velocity=(speed/60)*2*pi
=(100/60)*2*pi
=10.47 rad/sec
TORQUE=12W/10.47 rad/sec
     T =1.14 Nm

10RPM DC MOTOR
Angular velocity=(speed/60)*2*pi
=(10/60)*2*pi
=1.046 rad/sec
TORQUE=12W/1.046 rad/sec
 T=11.304 Nm


![WhatsApp Image 2025-01-22 at 22 17 20_412cfb64](https://github.com/user-attachments/assets/9d211124-5e0a-4e34-bceb-a1080aa43511)


2.EMBODIED ENERGY FOR MOTOR SELECTION -
![WhatsApp Image 2025-01-22 at 22 15 25_ba9f4ba3](https://github.com/user-attachments/assets/75307979-33df-4419-baa8-4ef7646adae8)

3.ARDUINO CODE-

// Motor A (Motor 1) Pins
const int motor1Pin1 = 2;
const int motor1Pin2 = 3;

// Motor B (Motor 2) Pins
const int motor2Pin1 = 4;
const int motor2Pin2 = 5;

// IR Sensor Pin
const int irSensorPin = 8;

bool wireDetected = false;
unsigned long lastMotor2ChangeTime = 0;
unsigned long motor2DelayTime = 15000; // 15 seconds delay

void setup() {
  // Set motor pins as OUTPUT
  pinMode(motor1Pin1, OUTPUT);
  pinMode(motor1Pin2, OUTPUT);
  pinMode(motor2Pin1, OUTPUT);
  pinMode(motor2Pin2, OUTPUT);

  // Set IR sensor pin as INPUT
  pinMode(irSensorPin, INPUT);
}

void loop() {
  // Check if the IR sensor detects the wire
  wireDetected = digitalRead(irSensorPin) == HIGH;

  // If no wire is detected, stop both motors
  if (!wireDetected) {
    stopMotors();
  } else {
    // Motor 1 rotates clockwise continuously
    rotateMotor1Clockwise();
    
    // Motor 2 changes direction every 15 seconds
    unsigned long currentMillis = millis();
    if (currentMillis - lastMotor2ChangeTime >= motor2DelayTime) {
      lastMotor2ChangeTime = currentMillis;
      // Reverse direction of motor 2
      reverseMotor2Direction();
    }
  }
}

// Rotate Motor 1 clockwise continuously
void rotateMotor1Clockwise() {
  digitalWrite(motor1Pin1, HIGH);
  digitalWrite(motor1Pin2, LOW);
}

// Reverse direction of Motor 2 every 15 seconds
void reverseMotor2Direction() {
  static bool motor2Clockwise = true; // Track current direction of motor 2
  
  if (motor2Clockwise) {
    // Rotate Motor 2 clockwise
    digitalWrite(motor2Pin1, HIGH);
    digitalWrite(motor2Pin2, LOW);
  } else {
    // Rotate Motor 2 anticlockwise
    digitalWrite(motor2Pin1, LOW);
    digitalWrite(motor2Pin2, HIGH);
  }
  
  // Toggle direction for next cycle
  motor2Clockwise = !motor2Clockwise;
}

// Stop both motors
void stopMotors() {
  digitalWrite(motor1Pin1, LOW);
  digitalWrite(motor1Pin2, LOW);
  digitalWrite(motor2Pin1, LOW);
  digitalWrite(motor2Pin2, LOW);
}

