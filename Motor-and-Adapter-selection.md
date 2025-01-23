**1]. Motor and Adapter selection Motor and Adapter selection**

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

**2].EMBODIED ENERGY FOR MOTOR SELECTION -**

**1]Embodied Energy for Acrylic Sheet**

1. Dimensions:

Length = 540 mm = 0.54 m

Width = 140 mm = 0.14 m

Thickness = 5 mm = 0.005 m

2. Volume:
Volume = Length * Width * Thickness = 0.54 * 0.14 * 0.005 = 0.000378 , m^3 

3. Density:
Density = 1180(kg/m)^3

Mass = Volume /Density = 0.000378 / 1180 = 0.446 kg

4. Embodied Energy (E): Embodied Energy per kg = 108 MJ/kg

E = Mass *  Energy per kg

= 0.446 * 108 = 48.17 MJ
Conclusion:
The embodied energy for the acrylic sheet is 48.17 MJ.


**3]Embodied Energy of Nylon Rod**

1. Dimensions:

Length = 15 cm = 0.15 m

Diameter = 8 cm = 0.08 m


2. Density of Nylon Rod:=1150kg/m^3

3. Embodied Energy of Nylon:=150 MJ/kg

4. Volume of the Rod :
 V = pi d^2 / l = pi (0.08)^2 /(0.15) = 0.00604 \ m^3

5. Mass of the Rod :

m = V / Density = 0.00604 / 1150 = 0.297  kg

6. Embodied Energy :E = m /Energy Factor of Nylon 
E = 0.297 / 150 = 23.76 MJ

Conclusion:
The embodied energy for the nylon rod is 23.76 MJ.

**4]EMBODIED ENERGY OF NUT -**
l = 15cm (0.15m) ; d = 6mm (0.006m)
 1) Volume = πd²/2/ l 
   = π x (0.006)² / 0.15
   V = 7.539 x 10⁻⁶ m³
 2) Density = 7850 kg/m³
• mass = Volume / Density
= 0.1889 / 7850
= 6.39 x 10⁻⁹ kg = 6.29 g/m³
• Embodied energy factor = 30 MJ/kg
• Embodied energy of NET (E) = mass / Embodied energy factor
= 6.29 x 10⁻⁹ /30
= 18.87 x 10⁻⁸
= 2.13 MJ


**5]Embodied energy of Nylon rod **
l = 15cm (0.15m) ; d = 6mm (0.006m)
 * Volume = πd² x l / 4
   = π x (0.006)² x 0.15 / 4
   V = 7.539 x 10⁻⁶ m³
 * Density = 7850 kg/m³
• mass = Volume / Density = 7.539 x 10⁻⁶ / 7850 = 6.29 x 10⁻⁹ kg = 6.29 g/m³
• Embodied energy factor = 30 MJ/kg
• Embodied energy of Nail (E) = mass x Embodied energy factor
= 6.29 x 10⁻⁹ x 30 = 18.87 x 10⁻⁸
= 2.13 MJ

**6]Embodied energy of foam sheet-**
 * Dimensions:
   * Length (l) = 1.5 ft = 0.4572 m
   * Width (w) = 1 ft = 0.3048 m
   * Thickness = 8 mm = 0.008 m
 * Volume:
   * Volume = l x w x t
   * Volume = 0.4572 x 0.3048 x 0.008 = 0.00111 m³
 * Material Density:
   * Density = 135 MJ/kg
 * Embodied Energy (E):
   * E = Mass x Embodied Energy Factor
   * E = 0.000012 kg x 135 MJ/kg = 0.00162 MJ


**3.ARDUINO CODE-**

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