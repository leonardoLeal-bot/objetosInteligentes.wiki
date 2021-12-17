# Imagem do Codigo abaixo:

![](https://github.com/leonardoLeal-bot/objetosInteligentes/blob/main/wiki_image/Screenshot_1.png)

## Código por escrito:
// fotorresistor e sensor de movimento PIR
//
int luminosidade = 0;


void setup()
{

   pinMode(A0, INPUT);

   Serial.begin(9600);

   pinMode(7, INPUT);

   Serial.begin(9600);

   pinMode(A5, INPUT);

   Serial.begin(9600);


   pinMode(11, OUTPUT);

}


void loop()

{

   int foto = analogRead(A5);

  luminosidade = analogRead(A0);
 
  bool Pir = digitalRead(7);
 
   Serial.print("Sensor Phototransistor: ");

   Serial.print(foto);

   Serial.print(" Sensor de luminosidade LDR: ");

   Serial.print(luminosidade);


   Serial.print(" Sensor de movimento PIR: ");

   Serial.println(Pir);
 
  
   if (luminosidade < 500 && Pir == HIGH && foto >= 1020) {

     digitalWrite(11, HIGH);

     delay(1600);

   } else {

     digitalWrite(11, LOW);

   }

   delay(10); // Delay a little bit to improve simulation performance

}

# Imagem do TinkerCad Abaixo:
![](https://github.com/leonardoLeal-bot/objetosInteligentes/blob/main/wiki_image/indece.jpg)