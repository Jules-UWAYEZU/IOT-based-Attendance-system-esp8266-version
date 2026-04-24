# IOT-based-Attendance-system-esp8266-version
A smart, WiFi-based student attendance system built using ESP8266 and RFID technology. The system is designed for school environments to automate attendance tracking in a simple, reliable, and low-cost way.
#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>
#include <SPI.h>
#include <MFRC522.h>
#include <time.h>

// ---------------- WIFI AP ----------------
const char* ssid = "PARADOX_ATTENDANCE";
const char* password = "12345678";

// ---------------- RFID (GPIO NUMBERS ONLY) ----------------
// D2 = GPIO4, D1 = GPIO5
#define SS_PIN  4   // GPIO4 (D2)
#define RST_PIN 5   // GPIO5 (D1)

MFRC522 rfid(SS_PIN, RST_PIN);

// ---------------- WEB SERVER ----------------
ESP8266WebServer server(80);

// ---------------- STUDENT DATABASE ----------------
struct Student {
  String uid;
  String name;
};

Student students[] = {
  {"433e0397", "Jules UWAYEZU"},
  {"a1b2c3d4", "Alice"},
  {"11223344", "Bob"}
};

int studentCount = sizeof(students) / sizeof(students[0]);

// ---------------- ATTENDANCE ----------------
struct Attendance {
  String uid;
  String name;
  String time;
};

#define MAX_LOGS 100
Attendance logs[MAX_LOGS];
int logIndex = 0;

// ---------------- ANTI DUPLICATE ----------------
String lastUID = "";
unsigned long lastScanTime = 0;

// ---------------- TIME ----------------
String getTime() {
  time_t now;
  time(&now);
  return String(ctime(&now));
}

// ---------------- READ UID ----------------
String readUID() {
  String uid = "";

  for (byte i = 0; i < rfid.uid.size; i++) {
    if (rfid.uid.uidByte[i] < 0x10) uid += "0";
    uid += String(rfid.uid.uidByte[i], HEX);
  }

  uid.toLowerCase();
  return uid;
}

// ---------------- GET STUDENT NAME ----------------
String getStudentName(String uid) {
  for (int i = 0; i < studentCount; i++) {
    if (students[i].uid == uid) {
      return students[i].name;
    }
  }
  return "Unknown Student";
}

// ---------------- HTML DASHBOARD ----------------
String getHTML() {
  String html = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
<title>PARADOX Attendance</title>
<meta name="viewport" content="width=device-width, initial-scale=1">

<style>
body { font-family: Arial; background:#f4fff4; text-align:center; }
h1 { color:#0a7d2c; }

table {
  width:95%;
  margin:auto;
  border-collapse:collapse;
}

th, td {
  border:1px solid #ccc;
  padding:10px;
}

th {
  background:#0a7d2c;
  color:white;
}

tr:nth-child(even) {
  background:#eaffea;
}

button {
  padding:10px 15px;
  background:#0a7d2c;
  color:white;
  border:none;
  border-radius:5px;
}
</style>

<script>
setTimeout(()=>{ location.reload(); }, 5000);
</script>

</head>
<body>

<h1>PARADOX Attendance System</h1>

<a href="/download"><button>Download CSV</button></a>

<br><br>

<table>
<tr>
<th>#</th>
<th>Name</th>
<th>UID</th>
<th>Time</th>
</tr>
)rawliteral";

  for (int i = 0; i < logIndex; i++) {
    html += "<tr><td>" + String(i+1) + "</td><td>" +
            logs[i].name + "</td><td>" +
            logs[i].uid + "</td><td>" +
            logs[i].time + "</td></tr>";
  }

  html += "</table></body></html>";
  return html;
}

// ---------------- ROUTES ----------------
void handleRoot() {
  server.send(200, "text/html", getHTML());
}

void handleDownload() {
  String csv = "No,Name,UID,Time\n";

  for (int i = 0; i < logIndex; i++) {
    csv += String(i+1) + "," +
           logs[i].name + "," +
           logs[i].uid + "," +
           logs[i].time + "\n";
  }

  server.send(200, "text/csv", csv);
}

// ---------------- SETUP ----------------
void setup() {
  Serial.begin(115200);

  SPI.begin();
  rfid.PCD_Init();

  WiFi.softAP(ssid, password);

  Serial.println("AP Started");
  Serial.println(WiFi.softAPIP());

  configTime(0, 0, "pool.ntp.org");

  server.on("/", handleRoot);
  server.on("/download", handleDownload);
  server.begin();

  Serial.println("System Ready");
}

// ---------------- LOOP ----------------
void loop() {
  server.handleClient();

  if (!rfid.PICC_IsNewCardPresent()) return;
  if (!rfid.PICC_ReadCardSerial()) return;

  String uid = readUID();
  String name = getStudentName(uid);

  // anti duplicate scan
  if (uid == lastUID && millis() - lastScanTime < 5000) return;

  lastUID = uid;
  lastScanTime = millis();

  if (logIndex < MAX_LOGS) {
    logs[logIndex].uid = uid;
    logs[logIndex].name = name;
    logs[logIndex].time = getTime();
    logIndex++;
  }

  Serial.println(name + " -> " + uid);

  rfid.PICC_HaltA();
}
