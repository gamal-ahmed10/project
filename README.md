
#include <LiquidCrystal.h>

// LCD (RS, E, D4, D5, D6, D7)
LiquidCrystal lcd(7, 8, 9, 10, 11, 12);

// Buzzer
const int buzzerPin = 6;

// 4 LEDs فقط
const int leds[] = {5, 4, 3, 2};
const int numLeds = 4;

// Notes
#define NOTE_C4  262
#define NOTE_D4  294
#define NOTE_E4  330
#define NOTE_F4  349
#define NOTE_G4  392
#define NOTE_A4  440
#define NOTE_AS4 466
#define NOTE_C5  523

// Melody
int melody[] = {
  NOTE_C4, NOTE_C4, NOTE_D4, NOTE_C4, NOTE_F4, NOTE_E4,
  NOTE_C4, NOTE_C4, NOTE_D4, NOTE_C4, NOTE_G4, NOTE_F4,
  NOTE_C4, NOTE_C4, NOTE_C5, NOTE_A4, NOTE_F4, NOTE_E4, NOTE_D4,
  NOTE_AS4, NOTE_AS4, NOTE_A4, NOTE_F4, NOTE_G4, NOTE_F4
};

const int slowTempoBase = 2000;

int noteDurations[] = {
  8, 8, 4, 4, 4, 2,
  8, 8, 4, 4, 4, 2,
  8, 8, 4, 4, 4, 4, 2,
  8, 8, 4, 4, 4, 2
};

void setup() {

  lcd.begin(16, 2);
  pinMode(buzzerPin, OUTPUT);

  for (int i = 0; i < numLeds; i++) {
    pinMode(leds[i], OUTPUT);
  }

  // ===== Countdown =====
  for (int seconds = 55; seconds <= 59; seconds++) {

    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("  TIMER  ");
    lcd.setCursor(0, 1);
    lcd.print("11:59:");
    if (seconds < 10) lcd.print("0");
    lcd.print(seconds);

    digitalWrite(leds[3], HIGH);
    tone(buzzerPin, 1000, 100);

    delay(100);

    digitalWrite(leds[3], LOW);
    delay(900);
  }

  // ===== Midnight =====
  lcd.clear();
  lcd.print("== 12:00 ==");

  for (int i = 0; i < 10; i++) {
    digitalWrite(leds[2], HIGH);
    digitalWrite(leds[3], HIGH);
    tone(buzzerPin, 1500, 50);
    delay(50);
    digitalWrite(leds[2], LOW);
    digitalWrite(leds[3], LOW);
    delay(50);
  }

  // Sweep
  for (int s = 0; s < 3; s++) {

    for (int i = 0; i < numLeds; i++) {
      digitalWrite(leds[i], HIGH);
      delay(40);
      digitalWrite(leds[i], LOW);
    }

    for (int i = numLeds - 2; i > 0; i--) {
      digitalWrite(leds[i], HIGH);
      delay(40);
      digitalWrite(leds[i], LOW);
    }
  }

  // ===== Birthday =====
  lcd.clear();
  lcd.print("It is my Special");
  lcd.setCursor(0, 1);
  lcd.print("  Birthday Today! ");

  int numNotes = sizeof(melody) / sizeof(melody[0]);

  for (int i = 0; i < numNotes; i++) {

    int duration = slowTempoBase / noteDurations[i];

    tone(buzzerPin, melody[i]);

    if (melody[i] == NOTE_C4) digitalWrite(leds[0], HIGH);
    else if (melody[i] == NOTE_D4) digitalWrite(leds[1], HIGH);
    else if (melody[i] == NOTE_E4) digitalWrite(leds[2], HIGH);
    else digitalWrite(leds[3], HIGH);

    if (noteDurations[i] == 2) {
      for (int j = 0; j < numLeds; j++) {
        digitalWrite(leds[j], HIGH);
      }
    }

    delay(duration);

    for (int j = 0; j < numLeds; j++) {
      digitalWrite(leds[j], LOW);
    }

    noTone(buzzerPin);
    delay(duration * 0.4);
  }
}

void loop() {
}
