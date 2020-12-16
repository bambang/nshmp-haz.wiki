# Melakukan Build dan Menjalankan Program

## Overview
* Melakukan Build dan Menjalankan di Komputer Lokal
* Menjalankan dengan Docker

## Melakukan Build dan Menjalankan di Komputer Lokal
* Kebutuhan untuk Build
* Melakukan Building dan menjalankan nshmp-haz memerlukan instalasi Git and Java.
* Silakan simak halaman ini untuk petunjuk konfigurasi sistem 

## Melakukan Build

Arahkan ke lokasi di sistem Anda di mana Anda ingin kode nshmp-haz berada, lakukan kloning repositori, dan kompilasi:

`cd /path/to/project/directory`

`git clone https://github.com/usgs/nshmp-haz.git`

`cd nshmp-haz`

`./gradlew assemble`

Ini membuat satu file, build / libs / nshmp-haz.jar, tanpa ketergantungan untuk digunakan dalam penghitungan bahaya. ./gradlew menjalankan skrip Gradle Wrapper (ada gradlew.bat yang setara untuk pengguna Windows yang menggunakan command prompt asli). Ini menjalankan tugas apa pun (misalnya assemble) setelah mendownload semua dependensi yang diperlukan, termasuk Gradle itu sendiri.

## Menghitung Hazard

Program HazardCalc menghitung kurva bahaya di satu atau lebih lokasi untuk berbagai ukuran intensitas. Menghitung kurva bahaya membutuhkan setidaknya 2, dan paling banyak 3, argumen. Sebagai contoh:

`java -cp nshmp-haz.jar gov.usgs.earthquake.nshmp.HazardCalc situs model [config]` 

Minimal, model sumber dan lokasi untuk melakukan kalkulasi harus ditentukan. Model sumber harus ditentukan sebagai jalur ke direktori atau file zip. Sebuah situs tunggal dapat ditentukan dengan string; beberapa situs harus ditentukan menggunakan file yang dipisahkan koma (CSV) atau GeoJSON. Di bawah skenario 2-argumen, inisialisasi model dan pengaturan konfigurasi perhitungan diambil dari file konfigurasi yang harus berada di root direktori model. Alternatifnya, jalur ke file konfigurasi kustom juga dapat diberikan sebagai argumen ketiga. Ini dapat digunakan untuk mengesampingkan pengaturan penghitungan apa pun, tetapi tidak untuk pengaturan inisialisasi model.

See the examples directory for more details.

Computing Deaggregations
Like HazardCalc, The DeaggCalc program performs deaggregations at one or more sites for a variety of intensity measures, but requires an additional returnPeriod argument, in years. For example:

java -cp nshmp-haz.jar gov.usgs.earthquake.nshmp.DeaggCalc model sites returnPeriod [config]
Deaggregations build on and output HazardCalc results along with other deaggregation specific files. Deaggregations also have some independent configuration options.

Computing Earthquake Rates and Probabilities
TODO

Matlab Access
Another convenient way to use the nshmp-haz library is via Matlab. A sample script contains the necessary instructions.

Run with Docker
Build Requirments
Docker
Getting Latest Docker Image
To ensure you are on the latest nshmp-haz update, pull the image from Docker:

docker pull usgs/nshmp-haz
Docker Memory on Mac
By default, Docker Desktop for Mac is set to use 2 GB runtime memory. To run nshmp-haz, the memory available to Docker must be increased to a minimum of 4 GB.

Running
The nshmp-haz application may be run as a Docker container which mitigates the need to install Git, Java, or other dependencies besides Docker. A public image is available on Docker hub at https://hub.docker.com/r/usgs/nshmp-haz which can be run with:

docker run \
    -e PROGRAM=<deagg | hazard | rate> \
    -e MODEL=<WUS-20[08|14|18] | CEUS-20[08|14|18] | AK-2007> \
    -e RETURN_PERIOD=<RETURN_PERIOD> \
    -v /absolute/path/to/sites/file:/app/sites.<geojson | csv> \
    -v /absolute/path/to/config/file:/app/config.json \
    -v /absolute/path/to/output:/app/output \
    usgs/nshmp-haz

# Example
docker run \
    -e PROGRAM=hazard \
    -e MODEL=WUS-2018 \
    -v $(pwd)/sites.geojson:/app/sites.geojson \
    -v $(pwd)/config.json:/app/config.json \
    -v $(pwd)/hazout:/app/output \
    usgs/nshmp-haz
Where:

PROGRAM is the nshmp-haz program to run:

deagg = DeaggCalc
hazard = HazardCalc
rate = RateCalc
MODEL is the USGS model to run with:

CEUS-2018 or WUS-2018: Conterminous U.S. 2018
CEUS-2014 or WUS-2014: Conterminous U.S. 2014
CEUS-2008 or WUS-2008: Conterminous U.S. 2008
AK-2007: Alaska 2007
RETURN_PERIOD, in years, is only required when running a deaggregation

The site(s) file must be a GeoJSON or CSV file and the absolute path to the site(s) file must be given

CSV example: $(pwd)/my-csv-sites.csv:/app/sites.csv
GeoJSON example: $(pwd)/my-geojson-sites.geojson:/app/sites.geojson
The absolute path to the configuration must be given but is an optional argument

Example: $(pwd)/my-custom-config.json:/app/config.json
To obtain any results from the Docker container the absolute path to an output directory must be given

Example: $(pwd)/my-hazard-output:/app/output
Running Customization
When running nshmp-haz with Docker the initial (Xms) and maximum (Xmx) JVM memory sizes can be set with the environment flag (-e, -env):

docker run \
    -e JAVA_XMS=<JAVA_XMS> \
    -e JAVA_XMX=<JAVA_XMX> \
    ...
    usgs/nshmp-haz
Where:

JAVA_XMS is the intial memory for the JVM

Default: 8g
JAVA_XMX is the maximum memory for the JVM

Default: 8g
Next: Configuration