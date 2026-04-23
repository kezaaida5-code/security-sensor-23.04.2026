// SMART NOVA SECURITY SYSTEM (Arduino UNO)

// Pins (match your wiring)
const int DOOR_BUTTON = 7;
const int RESET_BUTTON = 8;
const int RED_LED = 2;
const int GREEN_LED = 3;
const int BUZZER = 6;
const int LDR_PIN = A0;

bool alarmActive = false;

// For detecting button press properly
bool lastDoorState = HIGH;
bool lastResetState = HIGH;

void setup() {
  pinMode(DOOR_BUTTON, INPUT_PULLUP);   // IMPORTANT
  pinMode(RESET_BUTTON, INPUT_PULLUP);  // IMPORTANT
  pinMode(RED_LED, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(BUZZER, OUTPUT);

  Serial.begin(9600);
  Serial.println("MONITORING ACTIVE");

  digitalWrite(GREEN_LED, HIGH);
}# security-sensor-23.04.2026
