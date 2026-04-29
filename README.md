# web-gps-tracker-iot

## **Panduan GPS Tracker berbasis Arduino UNO, GPS,** **GSM, ThingSpeak & Web Map**

Oleh : Nur Fajri Halim Tanthowi, Christoforus Kevin Gunawan, Marcellino Standlie, Raden
Arya Bima, Muhammad Alif Ghazy


Proyek ini adalah sistem pelacak kendaraan. Data koordinat (lintang & bujur) dari GPS Neo 6M

dikirim oleh Arduino UNO melalui modem SIM800L ke ThingSpeak. Selanjutnya, sebuah

website HTML dan Leaflet.js mengambil data dari ThingSpeak dan menampilkannya di peta

interaktif.

## **Panduan Set Up GPS Tracker:**


1. Sambungkan kabel USB dengan Power Supply

2. Tunggu indikator lampu network SIM 800L berkedip sekitar 3 detik sekali untuk dapat

terhubung ke internet

3. Tunggu indikator GPS Neo 6M berkedip

4. Jika indikator semua komponen menyala dan ketika lampu indikator network SIM 800L

berkedip dengan sangat cepat maka data koordinat berhasil terkirim ke Thingspeak.

5. Data koordinat langtitude dan longititutude yang terkirim dapat dilihat di link ini :

[https://thingspeak.mathworks.com/channels/3266633](https://thingspeak.mathworks.com/channels/3266633)

6. Jika data tidak masuk ke Thingspeak namun lampu indikator SIM 800L berkedip dengan

cepat maka ada kesalahan pada GPS Neo 6M yang tidak dapat menerima sinyak

koordinat.

7. Jalankan local server untuk menjalankan file HTML gps-tracker.html melihat WEB map

interaktif GPS track.

## **Panduan Set Up Wokwi:**
1. Buka website wokwi https://wokwi.com/projects/456389418936705025
2. Jalankan simulasi wokwi
3. Buka website html gps tracking

## **Komponen :**

  - Arduino UNO (Mikrokontroler Utama)

  - GPS Neo 6M (Modul GPS UART)

  - SIM800L EVB (Modul GSM/GPRS (komunikasi serial))

  - Power supply

  - Kartu SIM


|Rangkaian : Arduino UNO|GPS Neo 6M|SIM800L|
|---|---|---|
|Arduino UNO<br>|GPS Neo 6M<br>|SIM800L<br>|
|5V<br>|VCC<br>|5V (VCC)<br>|
|GND<br>|GND<br>|GND<br>|
|RX (pin 4)<br>|TX<br>|-<br>|
|TX (pin 5)<br>|RX<br>|-<br>|
|RX (pin 3)<br>|-<br>|TX<br>|
|TX (pin 2)|-|RX|

## **Arsitektur Sistem :**

1. GPS Neo-6M membaca data lokasi (latitude & longitude)

2. Arduino UNO memproses data dari GPS

3. SIM800L mengirim data ke ThingSpeak melalui internet

4. ThingSpeak menyimpan data

5. Website HTML mengambil data dari ThingSpeak API

6. Data ditampilkan dalam bentuk peta (Leaflet)

## **Alur Kerja Sistem :**


1. Inisialisasi GPS dan SIM800L

2. Membaca data lokasi dari GPS

3. Parsing data latitude & longitude

4. Menghubungkan SIM800L ke jaringan GPRS

5. Mengirim data ke ThingSpeak menggunakan HTTP GET

6. Loop setiap interval sekitar +20 detik


Note : Jeda program pengiriman (ThingSpeak butuh ~15 detik antar update) karena
keterbatasan Free Plan Cloud


