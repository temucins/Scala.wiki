Welcome to the Scala wiki!

Local PC'de Scala ile çalışmak için öncelikle ihtiyaç duyulan uygulamaların kurulumların yapılması gerekmektedir.

Spark sayfasında ( [Spark Overview](https://spark.apache.org/docs/latest/#:~:text=Spark%20runs%20on%20Java%208,3.6%2B%20and%20R%203.5%2B.))
sayfasından Spark'ın hangi sürümler ile çalıştığını incelemk oldukça önemli

**"Spark runs on Java 8/11, Scala 2.12/2.13, Python 3.6+ and R 3.5+. Python 3.6 support is deprecated as of Spark 3.2.0. Java 8 prior to version 8u201 support is deprecated as of Spark 3.2.0. For the Scala API, Spark 3.2.1 uses Scala 2.12. You will need to use a compatible Scala version (2.12.x)."**

Yukarıdaki uyarıları dikkate alarak kurulumda ben Spark'ın 2.3.1 sürümünü kullandım.

* Spark 2.3.1
* Hadoop 2.7
* Python 3.6.8
* Java SE Development Kit 8u171
* Winutils.exe

Java JDK indirmek için : https://www.oracle.com/tr/java/technologies/javase/javase8-archive-downloads.html
Spark'ın eski sürümlerine ulaşmak için: https://archive.apache.org/dist/spark/
Winutils.exe İndirme Linki: https://github.com/steveloughran/winutils

Spark Kurulumu:

**Adım-1: Spark Dosyalarının Kurulumu için Gerekli Klasörlerin Yaratılması**
Spark kurulumu için C diskinde

C:\spark
C:\winutils ve altında bin alt klasörü oluşturun

**Adım:2 Spark Dosyalarının Kurulumu**
Spark 2.3.1 spark-2.3.1-bin-hadoop2.7.tgz dosyasını açın içinden çıkan spark-2.3.1-bin-hadoop2.7.tar dosyasını da açarak bu klasör altındas yer alan dosyaların hepsini C:\spark klasörüne kopyalayın

**Adım-3 Winutils.exe Kurulumu**
Winutils.exe dosyasını oluşturmuş olduğunuz C:\winutils\bin altına kopyalayın.

**Adım-4 Ortam Değişkenlerin Hazırlanması**

Bilgisayar >> Özellikler >> Gelişmiş Sistem ayarları >> Gelişmiş >> Ortam Değişkenleri altında aşağıdaki değişkenleri tanımlayın.

HADOOP_HOME : C:\winutils
JAVA_HOME : C:\Program Files\Java\jdk1.8.0_171
SPARK_HOME: C:\spark

Daha sonra Path dosyasına gelerek düzenle seçeneğine basıp aşağıdaki linkleri oluşturun

%JAVA_HOME%\bin
%SPARK_HOME%\bin

**Adım-5 Ortam Değişkenlerinin Tanımlanması**
Ortam değişkenlerinin Tanımlanması için Windows'un restart edin

**Adım-6 Spark'ın Çalıştırılması**
Windows çalıştır üzerinden cmd komutu ile "Komut İşlemi" uygulamasını açın
cd c:\spark ile spark klasörüne geçiş yapın, sonrasında ise spark-shell komutu ile spark çalışacaktır.

Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 2.3.1
      /_/

Using Scala version 2.11.8 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_171)
Type in expressions to have them evaluated.
Type :help for more information.

**Adım-6 Spark'ın Test Edilmesi**
a ve b adında iki değişken üretip toplama işlemi ile basit anlamda spark'ın çalışıp çalışmadığını kontrol edebilirsiniz.

`**scala> val a = 5**`
a: Int = 5

`**scala> val b = 10**`
b: Int = 10

`**scala> a+b**`
res0: Int = 15





