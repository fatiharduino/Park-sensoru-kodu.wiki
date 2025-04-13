// Pin tanımlamaları
const int trigPin = 12;
const int echoPin = 11;
const int buzzerPin = 8;

void setup() {
  // Pin modlarını ayarla
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzerPin, OUTPUT);
  
  // Seri iletişimi başlat (debug için)
  Serial.begin(9600);
}

void loop() {
  // Mesafe ölçümü yap
  long duration, distance;
  
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2; // cm cinsinden mesafe
  
  Serial.print("Mesafe: ");
  Serial.print(distance);
  Serial.println(" cm");
  
  // Mesafeye göre buzzer kontrolü
  if (distance <= 15) {
    // 15 cm ve altı: sürekli öt
    digitalWrite(buzzerPin, HIGH);
  } 
  else if (distance <= 30) {
    // 30 cm ve altı: 0.5 saniye aralıklarla öt
    digitalWrite(buzzerPin, HIGH);
    delay(500);
    digitalWrite(buzzerPin, LOW);
    delay(500);
  } 
  else if (distance <= 50) {
    // 50 cm ve altı: 1 saniye aralıklarla öt
    digitalWrite(buzzerPin, HIGH);
    delay(1000);
    digitalWrite(buzzerPin, LOW);
    delay(1000);
  } 
  else {
    // 50 cm üstü: buzzer kapalı
    digitalWrite(buzzerPin, LOW);
  }
  
  // Kısa bir bekleme
  delay(100);
}
