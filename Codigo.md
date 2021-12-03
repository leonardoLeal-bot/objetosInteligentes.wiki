// fotorresistor e sensor de movimento PIR
//
int luminosidade = 0;


void setup()
{
  pinMode(A0, INPUT);
  Serial.begin(9600);
  pinMode(7, INPUT);
  Serial.begin(9600);

  pinMode(11, OUTPUT);
}

void loop()
{
  luminosidade = analogRead(A0);
  bool Pir = digitalRead(7);
  Serial.println(luminosidade);
  Serial.println(Pir);
  if (luminosidade < 500 && Pir == HIGH) {
    digitalWrite(11, HIGH);
  } else {
    digitalWrite(11, LOW);
  }
  delay(10); // Delay a little bit to improve simulation performance
}