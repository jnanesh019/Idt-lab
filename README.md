# void setup() {
  Serial.begin(115200);
  pinMode(2, OUTPUT);
  Serial.println("ESP32 started with EMI-filtered power");
}

void loop() {
  digitalWrite(2, HIGH);
  Serial.println("LED ON - system stable");
  delay(500);

  digitalWrite(2, LOW);
  Serial.println("LED OFF - no reset");
  delay(500);
}

