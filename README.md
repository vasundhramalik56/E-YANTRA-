# E-YANTRA-
Task 2B: 
turn(1, 70);
  } else if (left && !straight) {
    t = millis();
    while (millis() - t < 100) {
      readLine();
      if (on(2) || on(3)) { ignoreUntil = millis() + 200; return; }
    }
    drive(-BASE_SPEED, -BASE_SPEED);
    delay(100);
    turn(-1, 70);
  }
  ignoreUntil = millis() + 200;
}

void lineLost() {
  if (abs(lastError) > 500) {
    int dir = lastError > 0 ? 1 : -1;
    if (SMOOTH_BENDS) {
      unsigned long start = millis();
      drive(dir > 0 ? BEND_OUTER : BEND_INNER, dir > 0 ? BEND_INNER : BEND_OUTER);
      while (millis() - start < 500) {
        readLine();
        if (on(2)) { lastError = 0; ignoreUntil = millis() + 100; return; }
      }
    }
    turn(dir, 0);   // normal turn, also the backup
    return;
  }
  unsigned long t = millis();
  drive(BASE_SPEED, BASE_SPEED);
  while (millis() - t < GAP_MS) {
    readLine();
    if (anyOn()) { ignoreUntil = 0; return; }
  }
  drive(-BASE_SPEED, -BASE_SPEED);
  delay(GAP_MS);
  turn(1, 150);
}

void followLine() {
  long sum = 0, weighted = 0;
  for (byte i = 1; i <= 3; i++) {
    sum += cal[i];
    weighted += (long)cal[i] * i * 1000;
  }
  int error = weighted / sum - 2000;
  int correction = Kp * error + Kd * (error - lastError);
  lastError = error;
  drive(BASE_SPEED + correction, BASE_SPEED - correction);
  delay(5);
}

void calibrate() {
  readRaw();
  long sum = 0;
  for (byte i = 0; i < 5; i++) sum += raw[i];
  whiteRef = blackRef = sum / 5;

  unsigned long t = millis(), found = 0;
  drive(130, 130);
  while (!found || millis() - found < 160) {
    readRaw();
    for (byte i = 0; i < 5; i++)
      if (abs(raw[i] - whiteRef) > abs(blackRef - whiteRef)) blackRef = raw[i];
    if (!found && abs(blackRef - whiteRef) > 150) found = millis();
    if (!found && millis() - t > 4000) finish();
  }
  t = millis();
  do { readLine(); } while ((on(0) || on(4)) && millis() - t < 1500);
}

void setup() {
  const byte outputs[] = {PWMA, AIN1, AIN2, PWMB, BIN1, BIN2, CS_PIN, ADDR_PIN, CLK_PIN, TRIG};
  for (byte i = 0; i < sizeof(outputs); i++) pinMode(outputs[i], OUTPUT);
  pinMode(DOUT_PIN, INPUT);
  pinMode(ECHO, INPUT);
  digitalWrite(CS_PIN, HIGH);
  calibrate();
}

void loop() {
  if (obstacle()) { turn(1, 150); return; }

  readLine();
  if ((on(0) || on(4)) && millis() > ignoreUntil) junction();
  else if (!centreOn()) lineLost();
  else followLine();
}
