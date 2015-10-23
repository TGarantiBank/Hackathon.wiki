1. Garanti Hackathon Nedir?
===========================

Proje üretmekten zevk alan yazılımcı, tasarımcı ve girişimcilere sınırlı süre
içerisinde fikirlerini ürüne dönüştürme imkanı veren Garanti Bankası’nın
HACKATHON etkinliğidir.

Fikriniz ne olursa olsun, bir köşesinde ödeme sistemleri veya bankacılık
ürünleri varsa bunu kodlayacağınız en doğru, eğlenceli ve bol sürprizli yer bu
Hackathon olacaktır.

Başvuru ve detay bilgi için: <https://hackathon.garanti.com.tr/>

 

2. Geliştirme Ortamı Hazırlıkları
=================================

 

Fikrinizi geliştireceğiniz projede Garanti Bankası servislerini kullanmanız
gerekecektir. Bu amaçla size bankamızın servislerini simüle ettiğimiz bir servis
alt yapısı sağlamaktayız. Kullanım kolaylığı sağlayabilmek için, sistemi kendi
bilgisayarınızdan çalıştırabileceğiniz şekilde ayarladık. SoapUI uygulamasını
kurarak ve aşağıdaki yönergeleri inceleyecek servis alt yapımızı bilgisayarınıza
kurabilirsiniz.

 

SoapUI Nedir?
-------------

SoapUI çok yaygın kullanımı olan, ücretsiz bir fonksiyonel test etme aracıdır.
Özellikle API testlerinde kullanılmaktadır. SoapUI SOAP, REST, HTTP, JMS, AMF ve
JDBC gibi çok çeşitli platformları desteklemektedir. SoapUI kolay kullanımlı
grafik arayüzü sayesinde ileri düzey testleri çok hızlı yaratmanızı imkan
tanımaktadır. <http://www.soapui.org/> web sitesinden SoapUI hakkında detaylı
bilgilere ulaşabilirsiniz.

 

SoapUI Uygulamasının Kurulması
------------------------------

Garanti Bankası Web servisleri SOAPUI üzerinde çalışan uygulamalar aracılığı ile
simüle edilmektedir. Bu nedenle kod geliştirmeye başlamadan önce SOAPUI'ın
bilgisayarınıza kurulumunu gerçekleştirmelisiniz.

Öncelikle <http://www.soapui.org/> adresine gidin ve
[Downloads](<http://www.soapui.org/downloads/soapui/open-source.html>) linkine
tıklayarak bilgisayarınız ile uyumlu SOAPUI kurulum dosyasını indirin.

<http://www.soapui.org/downloads/soapui/open-source.html>

İndirme tamamlandığında indirilen dosyayı bilgisayarınıza kurun. Kurma işlemi,
Windows için indirilen exe dosyasının çalıştırılmasından ibaret olup herhangi
bir başka ayar gerekmemektedir. Windows dışındaki diğer işletim sistemleri için
kurulum işlemi farklılık gösterebilecektir. Bu konuda işletim sistemi
dokümanlarına başvurmanız gerekmektedir.

Kurulum tamamlandıktan sonra SoapUI uygulamasını çalıştırın. Çalıştırma işlemi
Windows için SoapUI'ın kurulduğu klasör içerisinde yer alan *bin* klasörü
altındaki *SoapUI.exe* dosyasının çalıştırılması şeklinde yapılmaktadır.

 

Servislerin SoapUI Uygulamasına Import Edilmesi
-----------------------------------------------

Garanti Bankası Cep Bank ve Sanal Pos servisleri SoapUI üzerinde ve lokal
makinelerinizde çalışan servisler aracılığı ile simüle edilmektedir. İlgili
projeleri bilgisayarımıza indirebilmek için [Hackhaton ana
sayfadan](<https://github.com/TGarantiBank/Hackhaton>) **Download Zip**
düğmesine tıklayalım.

<https://github.com/TGarantiBank/Hackhaton/archive/master.zip>

Projenin tüm alt klasörleri ve dokümanları ile birlikte bir zip dosyası olarak
bilgisayarınıza indirildiğini göreceksiniz. Bu zip dosyasını diskinizde uygun
bir yere açın.

SoapUI uygulamasını çalıştırın ve *File* menüsünden *Import Project* adımını
seçin.

![](<https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/project-import.png>)

Dosya seçme penceresi açılacaktır. Bu pencereden daha önce zip olarak indirip
uygun bir yere açtığınız proje klasörüne gidin ve *Servisler* alt klasöründen
*garanti-cepbank.xml* dosyasını seçin ve *Open* düğmesine basın.

![](<https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/import-services.PNG>)

Projenin yukarıdaki gibi açıldığını göreceksiniz. Bu proje Garanti Bankası'nın
CepBank için sağladığı servislerin simülasyonunu içermektedir.

![](<https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/proje_import_sonrasi.PNG>)

Yukarıda yaptığınız adımları tekrarlayarak bu defa da *garanti-sanalpos.xml*
projesini açın. Bu proje de Garanti Banka'sının sağladığı Sanal Pos
servislerinin simülasyonunu içermektedir.

![](<https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/proje_import_sonrasi.PNG>)

 

Servislerin Çalıştırılması
--------------------------

Yukarıda SoapUI uygulamasına import ettiğimiz projeleri localhost sunucusu
üzerinden çalıştırıyor olacağız. Cep Bank servisleri 8888 portundan, sanal pos
servisleri ise 9999 portundan hizmet verecektir.

Servisleri çalıştırabilmek için projenin üzerinde sağ tuşla tıkladığınızda
açılan pop-up pencereden *restart* düğmesine tıklayın.

![](<https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/start_cep_bank.png>)

![](<https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/start_sanalpos.png>)

Servislerin 8888 ve 9999 portlarından hizmet vermeye başladığını göreceksiniz:

![](<https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/cepbank-started.PNG>)

![](<https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/sanalpos-started.PNG>)

 

Servislerin Test Edilmesi
-------------------------

Local sunucuda çalıştırdığınız servisleri deneyebilmeniz için SoapUI
kullanılabileceği gibi tarayıcılara eklenti olarak yüklenebilen *Rest Client*
uygulamaları da kullanılabilir. *Google Chrome* üzerine yüklenebilen *Advanced
Rest Client* eklentisi buna bir örnektir.

Servislerin tamamı *HTTP POST* ile çalışmaktadır. Aşağıdaki ekranlarda bir
servise *Advanced Rest Client* eklentisi üzerinden istek gönderilmesini ve gelen
cevabı görmektesiniz:

**Request:**

![](<https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/restclient_request_sample.png>)

**Response:**

![](<https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/restclient_response_sample.png>)

3.CepBank Servisleri
====================

 

CepBank Nedir?
--------------

CepBank, İnternet Şubesi ve Cep Şubesi’ne giriş yapmadan,  istediğiniz kişinin
cep telefonuna Garanti’de hesabı ya da kartı olmasa bile anında güvenli bir
şekilde para gönderebilmenizi sağlayan Garanti Bankası’nın bir uygulamasıdır.

 

![](<https://github.com/TGarantiBank/Hackathon/blob/master/Wiki/Assets/cepbank.PNG>)

CepBank Mobil Uygulaması App Store, Android Store’ lardan ücretsiz indirilerek
kullanıma başlanabilir.

Cepbank; hiç banka kullanmayan veya az kullananlara yönelik sadece gönderenin
Garantili olmasının yeterli olduğu basit setli uygulamadır. Alıcı kişinin
telefon numarasının bilinmesi yeterlidir.

 

CepBank uygulaması ile iPhone Cep Şubesi, Android Cep Şubesi, SMS ( 3333
),İnternet bankacılığı, ATM kanallarından para gönderimi yapılabilir.

 

Hackathon kapsamında kullanabileceğiniz CepBank kapsamında yer alan servisler
aşağıda verilmiştir:

 

-   Cüzdan uygulamaları için CepBank servisleri

    1.  Para Gönder

    2.  İptal Et

    3.  Hareket Listele

    4.  Para İste

-   QR ile para çekme servisi

-   ATM/Şube arama servisi

-   Piyasa bilgileri/döviz kurları servisi

-   Kredi başvuru servisi

-   Kredi kartı başvuru servisi

-   TL yükleme

-   Kart borcu ödeme

-   Bakiye Sorgulama

 

Servislerin tamamı JSON objeleri ile çalışmaktadır. Bazı servislere input
gönderilmemesi gerekmektedir.

Eğer gönderdiğiniz data bozuksa ya da içerisindeki değerler işlenmek için
yeterli/doğru değilse aşağıdaki JSON datası döndürülecektir.

 

{ "errorID":"2023",

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
"exceptionInfo":"Özür dileriz, işleminizi şu anda gerçekleştiremiyoruz.
Lütfen daha sonra tekrar deneyin.", "deviceId":null
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

}

 

Bu durumda hatanın detayını görmek istiyorsanız SoapUI uygulamasındaki
**errorlog** ve **script log** tablarını incelemeniz gerekmektedir.

 

Aşağıda tüm servislerin açıklamalarını ve örnek request/response objelerini
görebilirsiniz. Geliştirdiğiniz uygulamada verdiğimiz örnek dataları kullanmanız
mümkün. Değerini bildiğiniz alanlar için (örneğin GSM Number, CreditCardNumber,
Amount gibi ) elinizde olan değeri göndermeniz daha doğru olacaktır.  Servisler
gerçek anlamda iş yapmadığı, yapıyormuş gibi davrandığından kartınız ya da gsm
numaranız üzerinde gerçek sistemde bir işlem yapılmayacaktır.

 

Burada kullandığınız API’lerin yapısı Garanti Banka’sının gerçek API’leri ile
aynıdır. Ancak ileride gerçek API’leri kullanmak istediğinizde burada yaptığınız
geliştirme üzerine farklı geliştirmeler de yapmak durumunda kalacaksınız.

 

ATM Şube Arama
--------------

CepBank’ta size en yakın ATM/Şube bilgileri verilir.

<http://www.garanti.com.tr/tr/bireysel/subesiz/cep_bankaciligi/cepbank/islemler/kredi_karti_ile_gsm_tl_yukleme.page?>

![](<https://github.com/TGarantiBank/Hackathon/blob/master/Wiki/Assets/cepbank-atm-sube-arama.PNG>)

 

**URL**

/cepbankMobile/getunitinfo.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "unitType": "C",
    "latitude": 36.599104891017426,
    "longitude": 30.561593821958457,
    "distance": 2
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "unitList": [
        {
            "code": "01317CRS001",
            "name": "KEMER BAĞLI ŞUBE         ",
            "address": "ATATÜRK CADDESİ NO:18/A 07980                     ",
            "city": "ANTALYA",
            "town": "KEMER",
            "model": "NCR BNAY       ",
            "hasEnv": "H",
            "hasCoin": "E",
            "hasCashPayment": "E",
            "hasUsd": "H",
            "hasEur": "H",
            "hasGbp": "H",
            "latitude": "36.599308",
            "longitude": "30.561323",
            "openTime": 0,
            "closeTime": 0,
            "hasUsdCashPayment": "E",
            "unitType": "atm",
            "distance": 0.03
        },
        {
            "code": 1317,
            "name": "KEMER BAĞLI ŞUBE",
            "type": "T",
            "address1": "Atatürk Caddesi No: 18 / A 07980",
            "address2": "",
            "address3": "",
            "zipCode": 7980,
            "areaCode": 242,
            "telephone": "8143398",
            "fax": "8143506",
            "cityCode": "007",
            "townCode": "00014",
            "cityName": "ANTALYA        ",
            "townName": "KEMER",
            "latitude": "36.600335337588",
            "longitude": "30.560574531555",
            "openAfternoon": "H",
            "afternoonHours": "(12:30-13:30)",
            "unitType": "branch",
            "distance": 0.16
        },
        {
            "code": "00904CRS056",
            "name": "KEMER MARİNA             ",
            "address": "KEMER YAT LİMANI LİMAN CADDESİ                    ",
            "city": "ANTALYA",
            "town": "KEMER",
            "model": "NCR BNAY       ",
            "hasEnv": "H",
            "hasCoin": "E",
            "hasCashPayment": "E",
            "hasUsd": "E",
            "hasEur": "E",
            "hasGbp": "H",
            "latitude": "36.599775",
            "longitude": "30.563361",
            "openTime": 0,
            "closeTime": 0,
            "hasUsdCashPayment": "N",
            "unitType": "atm",
            "distance": 0.17
        }
    ],
    "returnMessage": "OK",
    "returnCode": 0
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Bakiye sorgula
--------------

Cepbank’tan Bakiye Sorgulama işlemi yapabilirsiniz.

![](<https://github.com/TGarantiBank/Hackathon/blob/master/Wiki/Assets/cepbank-bakiye-sorgulama.PNG>)

**URL**

/cepbankMobile/inquiryBalance.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "applicationName": "CepBank",
    "timestamp": "2015-08-24-10.25.50.192",
    "crackFlag": "N",
    "msisdnToken": "",
    "operatingSystemType": "IOS",
    "deviceToken": "unique gt token",
    "deviceName": "iPhone5,2",
    "hashKey": "for security",
    "userPhoneNum": "",
    "deviceId": "apple or android device id",
    "pin": "****",
    "operatingSystemName": "iPhone OS 9.0"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "phoneNumber": "5555555555",
    "balance": 6.71,
    "availableBalance": 656.71,
    "deviceId": "apple or android device id",
    "returnMessage": "CepBank hesap ELMA bakiyesi 6,71 TL ,Avans Hesap limiti 650,00 TL ,toplam kullanilabilir bakiyesi 656,71 TL 'dir.",
    "statusCode": 0,
    "channel": null
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Hareket listesi
---------------

CepBank Hareketler adımı ile Gönderilen veya İstenen para bilgileri bu alanda
detaylıca gösterilir.

![](<https://github.com/TGarantiBank/Hackathon/blob/master/Wiki/Assets/cepbank-hareket-listesi.PNG>)

**URL**

/cepbankMobile/getActivities.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "applicationName": "CepBank",
    "timestamp": "2015-08-24-13.31.39.944",
    "crackFlag": "N",
    "msisdnToken": "",
    "operatingSystemType": "IOS",
    "deviceToken": "unique gt token",
    "deviceName": "iPhone5,2",
    "listType": "C",
    "hashKey": "for security",
    "userPhoneNum": "",
    "deviceId": "apple or android device id",
    "pin": "****",
    "operatingSystemName": "iPhone OS 9.0"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "activityList": [
        {
            "accNo": null,
            "cardNo": null,
            "sPhoneNo": "5555555555",
            "refNo": "8848686",
            "date": "24/08/2015 13:30",
            "trnAmnt": 7,
            "trnsType": "S",
            "trnsName": "Para İsteme",
            "status": "I",
            "tst": "2015-08-24-13.30.31.567589",
            "targetNo": "7775555555",
            "cflg": "Y"
        },
        {
            "accNo": null,
            "cardNo": null,
            "sPhoneNo": "5555555555",
            "refNo": "6225612",
            "date": "18/08/2015 14:59",
            "trnAmnt": 2,
            "trnsType": "S",
            "trnsName": "Para İsteme",
            "status": "I",
            "tst": "2015-08-18-14.59.34.221923",
            "targetNo": "444555555",
            "cflg": "Y"
        },                
        {
            "accNo": null,
            "cardNo": null,
            "sPhoneNo": "5555555555",
            "refNo": "0128576",
            "date": "28/07/2015 14:01",
            "trnAmnt": 2,
            "trnsType": "S",
            "trnsName": "Para İsteme",
            "status": "I",
            "tst": "2015-07-28-14.01.23.500704",
            "targetNo": "6665555555",
            "cflg": "Y"
        },
        {
            "accNo": null,
            "cardNo": null,
            "sPhoneNo": "5555555555",
            "refNo": "1067431",
            "date": "28/07/2015 14:00",
            "trnAmnt": 2,
            "trnsType": "S",
            "trnsName": "Para İsteme",
            "status": "I",
            "tst": "2015-07-28-14.00.57.783140",
            "targetNo": "2225555555",
            "cflg": "Y"
        }       
    ],
    "deviceId": "apple or android device id",
    "returnMessage": "",
    "statusCode": 0,
    "channel": null
}  
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Kart borcu Ödeme
----------------

CepBank ile kendinize veya başkasına ait Garanti Bankası Kredi Kartının borcunu
ödeyebilirsiniz

 

![](<https://github.com/TGarantiBank/Hackathon/blob/master/Wiki/Assets/cepbank-kart-borcu-odeme.PNG>)

**URL**

/cepbankMobile/cardPayment.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "applicationName": "CepBank",
    "cardNum": "5555555555555555",
    "timestamp": "2015-08-24-10.30.19.936",
    "crackFlag": "N",
    "msisdnToken": "",
    "tranAmount": 2,
    "operatingSystemType": "IOS",
    "deviceName": "iPhone5,2",
    "deviceToken": "unique gt id",
    "hashKey": "for security",
    "userPhoneNum": "",
    "deviceId": "apple or android id",
    "pin": "****",
    "operatingSystemName": "iPhone OS 9.0"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "phoneNumber": "1115555555",
    "cardNum": "5555555555555555",
    "tranAmount": 2,
    "deviceId": "apple or android id",
    "returnMessage": "",
    "statusCode": 0,
    "channel": null
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Para gönder
-----------

Türkiye’ nin her yerine üst limit 1000 TL olarak para gönderimini yapabilen
uygulamadır. Gönderenin Garanti müşterisi olması gerekirken, alıcının Garanti
müşterisi olmasına gerek yoktur. Para gönderilen kişi mesajla iletilen
bilgilerle ATM’den parayı çekebilir. Gönderilen Para 7 gün içerisinde çekilmezse
göndericinin hesabına iade edilir.

Örnek mesaj:  "Togay Can Garanti CepBank ile size para gonderdi. Istediğiniz bir
Garanti Paramatik ATM'sinden 7 gun icinde kartsiz cekebilirsiniz.Cebe para
gönderme örnek mesaj: 5xx2223344 10 1234"

 

![](<https://github.com/TGarantiBank/Hackathon/blob/master/Wiki/Assets/cepbank-para-gonder.PNG>)

 

**URL**

/cepbankMobile/sendMoneyToPhone.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "applicationName": "CepBank",
    "timestamp": "2015-08-24-14.11.02.333",
    "targetPhoneNum": "4444653926",
    "msisdnToken": "",
    "tranAmount": 6,
    "operatingSystemType": "IOS",
    "deviceName": "iPhone5,2",
    "deviceToken": "unique gt id",
    "crackFlag": "N",
    "hashKey": "for security",
    "userPhoneNum": "",
    "deviceId": "apple or android id",
    "pin": "****",
    "operatingSystemName": "iPhone OS 9.0"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
res:
{
    "phoneNumber": "1115555555",
    "targetPhoneNum": "4445555555",
    "tranAmount": 6,
    "deviceId": "apple or android id",
    "returnMessage": "Sayın müşterimiz, 4445555555 nolu cep telefonuna hesabınızdan 6,00 TL gönderilmiştir. İşlem referansınız:1111111",
    "statusCode": 0,
    "channel": null
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Para gönder iptal
-----------------

**URL**

/cepbankMobile/cancelSentMoney.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "referenceNum": "1111111",
    "applicationName": "CepBank",
    "timestamp": "2015-08-24-14.11.59.009",
    "crackFlag": "N",
    "msisdnToken": "",
    "operatingSystemType": "IOS",
    "deviceToken": "unique gt id",
    "deviceName": "iPhone5,2",
    "hashKey": "for security",
    "userPhoneNum": "",
    "deviceId": "android or apple id",
    "pin": "****",
    "cancelPhoneNum": "5426476212",
    "operatingSystemName": "iPhone OS 9.0"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
res:{
    "cancelPhoneNumber": "1115555555",
    "referenceNum": "1111111",
    "phoneNumber": "1115555555",
    "deviceId": "android or apple id",
    "returnMessage": "CepBank işleminiz iptal edilmiştir. İşlem tutarı ve işlem ücreti CepBank hesabınıza iade edilmiştir.",    
    "statusCode": 0,
    "channel": null
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Para isteme
-----------

 

Garanti Bankasında hesabı olmadan karşıdaki kişinin tanımlı CepBank uygulaması
olması halinde

anında para gönderimi sağlanabilir.

 

![](<https://github.com/TGarantiBank/Hackathon/blob/master/Wiki/Assets/cepbank-para-isteme.PNG>)

**URL**

/cepbankMobile/requestMoney.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "applicationName": "CepBank",
    "timestamp": "2015-08-24-10.27.25.438",
    "crackFlag": "N",
    "msisdnToken": "",
    "operatingSystemType": "IOS",
    "deviceToken": "unique gt id",
    "deviceName": "iPhone5,2",
    "requestInfo": {
        "tarPhone": "8885555555",
        "tranAmnt": 4
    },
    "userPhoneNum": "",
    "deviceId": "apple or android id",
    "hashKey": "for security",
    "requestType": "Para",
    "operatingSystemName": "iPhone OS 9.0"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "requestType": "Para",
    "requestInfo": {
        "tarPhone": "8885555555",
        "refNum": "1111111",
        "tranAmnt": 4,
        "stat": null
    },
    "phoneNumber": "1115555555",
    "deviceId": "apple or android id",
    "returnMessage": "",
    "statusCode": 0,
    "channel": null
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Para isteme onay
----------------

**URL**

/cepbankMobile/confirmRequestedMoney.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "referenceNum": "1111111",
    "applicationName": "CepBank",
    "timestamp": "2015-08-24-14.15.58.419",
    "crackFlag": "N",
    "msisdnToken": "",
    "operatingSystemType": "IOS",
    "deviceToken": "unique gt id",
    "deviceName": "iPhone5,2",
    "hashKey": "for security",
    "userPhoneNum": "",
    "deviceId": "apple of android id",
    "pin": "****",
    "operatingSystemName": "iPhone OS 9.0"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "referenceNum": "1111111",
    "phoneNumber": "1115555555",
    "deviceId": "apple of android id",
    "returnMessage": "<b>(530) 555 5555</b> nolu cep telefonuna hesabınızdan <b>9,00 TL </b> gönderilmiştir. İşlem referansınız <b>1111111</b>.",
    "statusCode": 0,
    "channel": null
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Para isteme iptal
-----------------

**URL**

/cepbankMobile/cancelRequestedMoney.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "referenceNum": "1111111",
    "applicationName": "CepBank",
    "timestamp": "2015-08-24-13.31.39.493",
    "crackFlag": "N",
    "msisdnToken": "",
    "operatingSystemType": "IOS",
    "deviceToken": "unique gt id",
    "deviceName": "iPhone5,2",
    "hashKey": "for security",
    "userPhoneNum": "",
    "deviceId": "apple or android id",
    "pin": "****",
    "cancelPhoneNum": "1115555555",
    "operatingSystemName": "iPhone OS 9.0"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "cancelPhoneNumber": "1115555555",
    "referenceNum": "1111111",
    "phoneNumber": "1115555555",
    "deviceId": "apple or android id",
    "returnMessage": "<b>1115555555</b> telefon numarasından gelen para isteme talebi iptal edilmiştir.",
    "statusCode": 0,
    "channel": null
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

TL yükleme
----------

Cepbank tanımlaması yapılan hesap üzerinden Turkcell, Avea, Vodafone hattınıza
TL yüklemesi yapabilirsiniz.

![](<https://github.com/TGarantiBank/Hackathon/blob/master/Wiki/Assets/cepbank-TL-yukleme.PNG>)

**URL**

/cepbankMobile/gsmTLTopUpFromAccount.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "applicationName": "CepBank",
    "targetOperator": "T",
    "timestamp": "2015-08-24-10.28.01.771",
    "targetPhoneNum": "5353558584",
    "msisdnToken": "",
    "tranAmount": 30,
    "operatingSystemType": "IOS",
    "deviceName": "iPhone5,2",
    "deviceToken": "unique gt id",
    "crackFlag": "N",
    "hashKey": "for security",
    "userPhoneNum": "",
    "deviceId": "apple or android id",
    "pin": "****",
    "operatingSystemName": "iPhone OS 9.0"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "phoneNumber": "1115555555",
    "targetPhoneNum": "2225555555",
    "targetOperator": "T",
    "tranAmount": 30,
    "deviceId": "apple or android id",
    "returnMessage": "2225555555 nolu cep telefonuna 30TL yuklenmistir. Garanti Bankasi",
    "statusCode": 0,
    "channel": null
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Kredi Lead
----------

**URL** /cepbankMobile/creditLead.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "nameText": "Mehmet",
    "surnameText": "Yılmaz",
    "mobilePhoneNum": 6474649,
    "mobilePhoneAreaCode": 536,
    "emailAddressText": "admin@hmail.com.tr",
    "reason": "Evlilik"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "returnCode": "0000",
    "explanationText": "Bilgileriniz Gönderilmiştir."
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Kredi Kart Lead
---------------

**URL**

/cepbankMobile/creditCardLead.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "nameText": "Mehmet",
    "surnameText": "Yılmaz",
    "nationalNum": 11111111111,
    "emailAddressText": "admin@hmail.com.tr",
    "mobilePhoneNum": 1111111,
    "mobilePhoneAreaCode": 533,
    "homePhoneNum": 2221111,
    "homePhoneAreaCode": 212,
    "officePhoneNum": 6665544,
    "officePhoneAreaCode": 212,
    "productNum": 345,
    "sourceCode": "5C060039"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "returnCode": "0000",
    "explanationText": "Başvurunuz alınmıştır."
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Döviz kurları
-------------

**URL**

/cepbankMobile/getcurrency.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
data gönderilmemesi gerekmektedir.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "date": "09092015",
    "time": "0000",
    "operation": "C",
    "dovizKurlariList": [
        {
            "dovizKodu": "USD",
            "dovizAdi": "Amerikan Doları",
            "alisFiyatiS": "0.00000",
            "satisFiyatiS": "0.00000",
            "alisFiyatiM": "3.01450",
            "satisFiyatiM": "3.01990",
            "alisFiyatiA": "2.98000",
            "satisFiyatiA": "3.04000"
        },
        {
            "dovizKodu": "EUR",
            "dovizAdi": "Euro",
            "alisFiyatiS": "0.00000",
            "satisFiyatiS": "0.00000",
            "alisFiyatiM": "3.36820",
            "satisFiyatiM": "3.37430",
            "alisFiyatiA": "3.33240",
            "satisFiyatiA": "3.39950"
        },
        {
            "dovizKodu": "AUD",
            "dovizAdi": "Avustralya Doları",
            "alisFiyatiS": "2.10640",
            "satisFiyatiS": "2.11700",
            "alisFiyatiM": "2.09910",
            "satisFiyatiM": "2.11280",
            "alisFiyatiA": "2.09090",
            "satisFiyatiA": "2.13300"
        },
        {
            "dovizKodu": "CAD",
            "dovizAdi": "Kanada Doları",
            "alisFiyatiS": "2.27250",
            "satisFiyatiS": "2.28390",
            "alisFiyatiM": "2.27070",
            "satisFiyatiM": "2.28090",
            "alisFiyatiA": "2.25830",
            "satisFiyatiA": "2.30370"
        },
        {
            "dovizKodu": "CHF",
            "dovizAdi": "İsviçre Frangı",
            "alisFiyatiS": "3.06570",
            "satisFiyatiS": "3.08110",
            "alisFiyatiM": "3.08000",
            "satisFiyatiM": "3.09980",
            "alisFiyatiA": "3.04580",
            "satisFiyatiA": "3.10710"
        },
        {
            "dovizKodu": "DKK",
            "dovizAdi": "Danimarka Kronu",
            "alisFiyatiS": "0.45070",
            "satisFiyatiS": "0.45300",
            "alisFiyatiM": "0.45073",
            "satisFiyatiM": "0.45294",
            "alisFiyatiA": "0.44661",
            "satisFiyatiA": "0.45560"
        },
        {
            "dovizKodu": "GBP",
            "dovizAdi": "İngiliz Sterlini",
            "alisFiyatiS": "4.62180",
            "satisFiyatiS": "4.64490",
            "alisFiyatiM": "4.62620",
            "satisFiyatiM": "4.65030",
            "alisFiyatiA": "4.58130",
            "satisFiyatiA": "4.67350"
        },
        {
            "dovizKodu": "JPY",
            "dovizAdi": "100 Japon Yeni",
            "alisFiyatiS": "2.50550",
            "satisFiyatiS": "2.51800",
            "alisFiyatiM": "2.50630",
            "satisFiyatiM": "2.52290",
            "alisFiyatiA": "2.48950",
            "satisFiyatiA": "2.53960"
        },
        {
            "dovizKodu": "NOK",
            "dovizAdi": "Norveç Kronu",
            "alisFiyatiS": "0.36450",
            "satisFiyatiS": "0.36630",
            "alisFiyatiM": "0.36313",
            "satisFiyatiM": "0.36557",
            "alisFiyatiA": "0.36178",
            "satisFiyatiA": "0.36906"
        },
        {
            "dovizKodu": "SAR",
            "dovizAdi": "S. Arabistan Riyali",
            "alisFiyatiS": "0.80040",
            "satisFiyatiS": "0.80440",
            "alisFiyatiM": "0.80374",
            "satisFiyatiM": "0.80519",
            "alisFiyatiA": "0.79144",
            "satisFiyatiA": "0.81386"
        },
        {
            "dovizKodu": "SEK",
            "dovizAdi": "İsveç Kronu",
            "alisFiyatiS": "0.35710",
            "satisFiyatiS": "0.35890",
            "alisFiyatiM": "0.35572",
            "satisFiyatiM": "0.35940",
            "alisFiyatiA": "0.35432",
            "satisFiyatiA": "0.36146"
        }
    ]
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Piyasa bilgileri
----------------

**URL**

/cepbankMobile/market.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
data gönderilmemesi gerekmektedir.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "marketList": [
        {
            "symbol": "XU100",
            "desc": "BIST 100",
            "last": "72.536",
            "pernc": "0,67",
            "pernc_number": "0.67",
            "last_mod": "09.09.2015 13:42:30"
        },
        {
            "symbol": "KUSD",
            "desc": "USD",
            "last": "3,0145",
            "pernc": "0,00",
            "pernc_number": "0.00",
            "last_mod": "09.09.2015 13:56:43"
        },
        {
            "symbol": "KEUR",
            "desc": "EURO",
            "last": "3,3605",
            "pernc": "-0,33",
            "pernc_number": "-0.33",
            "last_mod": "09.09.2015 13:56:34"
        },
        {
            "symbol": "KBP",
            "desc": "GBP",
            "last": "4,6318",
            "pernc": "-0,15",
            "pernc_number": "-0.15",
            "last_mod": "09.09.2015 13:56:43"
        },
        {
            "symbol": "KGC",
            "desc": "Altın",
            "last": "108,431",
            "pernc": "-0,06",
            "pernc_number": "-0.06",
            "last_mod": "09.09.2015 13:57:39"
        },
        {
            "symbol": "NASDAQ",
            "desc": "NASDAQ",
            "last": "4.811,93",
            "pernc": "2,73",
            "pernc_number": "2.73",
            "last_mod": "08.09.2015 23:00:01"
        }
    ]
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

QR ile para Çekme
-----------------

En yakın Garanti Paramatik’e giderek, kart kullanmadan sadece "GİRİŞ" tuşuna
basın,

1. Ana menüden "CepBank Para Çekme" adımını seçin,

2. Gönderenin cep telefon numarasını, kendi cep telefon numaranızı, gönderilen
tutarı (gönderenden öğrenebilirsiniz) ve kısa mesajda yer alan şifreyi girerek,
parayı çekebilirsiniz

 

![](<https://github.com/TGarantiBank/Hackathon/blob/master/Wiki/Assets/cepbank-qr-ile-para-cekme.PNG>)

**URL**

/cepbankMobile/qrwithdrawmoney.json

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "applicationName": "CepBank",
    "timestamp": "2015-08-24-10.25.50.192",
    "crackFlag": "N",
    "msisdnToken": "",
    "operatingSystemType": "IOS",
    "deviceToken": "unique gt token",
    "deviceName": "iPhone5,2",
    "hashKey": "for security",
    "userPhoneNum": "",
    "deviceId": "apple or android device id",
    "pin": "****",
    "tranAmount": 50,
    "qrCode" : "qr hash for the operation",
    "operatingSystemName": "iPhone OS 9.0",
    "latitude": 36.599104891017426,
    "longitude": 30.561593821958457
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı İşlem Cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
    "deviceId": "apple or android id",
    "returnMessage": "Sayın müşterimiz, 50 TL'lik başlattığınız para çekme işlemine Paramatik üzerinden devam edebilirsiniz.",
    "statusCode": 0,
    "channel": null
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

4. SanalPos Servisleri
======================

 

SanalPoS işlemlerinde Garanti’nin provizyon adresine hazırlanacak bir XML
datasının paylaşılması beklenmektedir.  Hackathon sırasında Garanti Bankası’nın
gerçek sistemlerine bağlanılmayacak, lokalinizdeki simülasyon sistemine
bağlanılacaktır. Bu sistemin adresi de <http://localhost:9999/VPServlet>
şeklindedir.

 

Aşağıda kullanılan XML yapısı, işlem tiplerine göre hangi alanların doldurulması
gerektiği ve örnek mesaj yapıları paylaşılacaktır.

Daha detay bilgiye ulaşmak isterseniz
<http://www.garantipos.com.tr/mailing/GVP.zip> adresinden sanal pos
dokümanlarına ulaşabilirsiniz.

 

Satış
-----

Satış; işlem tutarının karta peşin veya gönderilen taksit satısına bölünerek
borç geçilmesini sağlayan provizyon işlemidir.

İşlem tipinin "sales" olarak gelmesi gerekmektedir.  
Tutar alanında işlem tutarı kuruş ayracı olmadan gönderilir (örn : 1100
gönderilirse 11.00 TL dir. ). Kur alanında işlem yapılacak kur bilgisinini
gönderilmesi gerekmektedir.  
Kart bilgisi alanında işlem yapılan kart datasının gönderilmesi gerekmektedir.
MotoInd alanında ecommerce işlem ise “N” mail order işlem ise “Y”
gönderilmelidir. (mail order ; kart sahibinin bulunmadığı ortamda kart
bilgilerinin kart sahibi dışında bir kişi tarafından girilerek yapılan işlem
türüdür. )

**İstek Mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
   <GVPSRequest>
        <Mode>TEST</Mode>
        <ChannelCode>S</ChannelCode>
        <Version>v0.1</Version>
        <Terminal>
            <ProvUserID>PROVAUT</ProvUserID>
            <HashData>D39B6417E0387F90F261D93805FA84F6CB3F9B</HashData>
            <UserID>DENE</UserID>
            <ID>111995</ID>
            <MerchantID>600218</MerchantID>
        </Terminal>
        <Customer>
            <IPAddress>10.242.8.201</IPAddress>
            <EmailAddress>default@none.mail</EmailAddress>
        </Customer>
        <Card>
            <Number>467293******8011</Number>
            <ExpireDate>1212</ExpireDate>
            <CVV2></CVV2>
        </Card>
        <Transaction>
            <Type>sales</Type>
            <Amount>1100</Amount>
            <CurrencyCode>949</CurrencyCode>
            <MotoInd>N</MotoInd>
        </Transaction>
    </GVPSRequest>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarılı işlem cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    <GVPSResponse>
        <Mode></Mode>
        <Order>
            <OrderID>SIST2E8748F43EA24754912E365D637B91D8</OrderID>
            <GroupID></GroupID>
        </Order>
        <Transaction>
            <Response>
                <Source>HOST</Source>
                <Code>00</Code>
                <ReasonCode>00</ReasonCode>
                <Message>Approved</Message>
                <ErrorMsg></ErrorMsg>
                <SysErrMsg></SysErrMsg>
            </Response>
            <RetrefNum>105809652539</RetrefNum>
            <AuthCode>914729</AuthCode>
            <BatchNum>000574</BatchNum>
            <SequenceNum>000509</SequenceNum>
            <ProvDate>20110227 09:26:12</ProvDate>
            <CardNumberMasked></CardNumberMasked>
            <CardHolderName>HA*** YIL***</CardHolderName>
            <HashData>6F39EA85C6A5BBA9040F40FA7C8F199C70D734</HashData>
            <HostMsgList>
            </HostMsgList>
            <RewardInqResult>
                <RewardList></RewardList>
                <ChequeList></ChequeList>
            </RewardInqResult>
        </Transaction>
    </GVPSResponse>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Başarısız işlem cevabı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    <GVPSResponse>
        <Mode> </Mode>
        <Order>
            <OrderID>SISTE20C15E38F1446AF92DABFB4059E87F6</OrderID>
            <GroupID> </GroupID>
        </Order>
        <Transaction>
            <Response>
                <Source>HOST</Source>
                <Code>54</Code>
                <ReasonCode>54</ReasonCode>
                <Message>Declined</Message>
                <ErrorMsg>İşleminizi gerçekleştiremiyoruz.Tekrar deneyiniz</ErrorMsg>
                <SysErrMsg>SON KULLANMA TARIHI HATALI</SysErrMsg>
            </Response>
            <RetrefNum>105809652540</RetrefNum>
            <AuthCode> </AuthCode>
            <BatchNum>000574</BatchNum>
            <SequenceNum>000510</SequenceNum>
            <ProvDate>20110227 09:40:48</ProvDate>
            <CardNumberMasked></CardNumberMasked>
            <CardHolderName>HA*** YIL***</CardHolderName> <HashData>8D8E2BE7FC080AD985CA0506C50479035FC2C2</HashData>
            <HostMsgList> </HostMsgList>
            <RewardInqResult>
                <RewardList></RewardList>
                <ChequeList></ChequeList>
            </RewardInqResult>
        </Transaction>
    </GVPSResponse>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Taksitli Satış
--------------

Normal bir satış işlemine ek olarak, taksit bilgisinin InstallmentCnt alanında
gönderilmesi gerekmektedir. Mesajlaşma yapısı ve cevap mesajları satış işlemi
ile aynıdır.

**İstek mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    <GVPSRequest>
        <Mode>TEST</Mode>
        <ChannelCode>S</ChannelCode>
        <Version>v0.1</Version>
        <Terminal>
            <ProvUserID>PROVAUT</ProvUserID>
            <HashData>D39B6417E0387F90F261D93805FA84F6CB3F9B</HashData>
            <UserID>DENE</UserID>
            <ID>111995</ID>
            <MerchantID>600218</MerchantID>
        </Terminal>
        <Customer>
            <IPAddress>10.242.8.201</IPAddress>
            <EmailAddress>default@none.mail</EmailAddress>
        </Customer>
        <Card>
            <Number>467293******8011</Number>
            <ExpireDate>1212</ExpireDate>
            <CVV2></CVV2>
        </Card>
        <Transaction>
            <Type>sales</Type>
            <Amount>1100</Amount>
            <CurrencyCode>949</CurrencyCode>
            <MotoInd>N</MotoInd>
            <InstallmentCnt>2</InstallmentCnt>
        </Transaction>
    </GVPSRequest>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Ön otorizasyon ve kapama
------------------------

Ön otorizasyon, kart üzerindeki limite bloke konulup (konulan bloke 10 gün
civarında bir süre ile saklanır), bir ön otorizasyon kapama isteği ile bloke
konulan limitin karta borç geçilmesini sağlayan yapıdır. Mesajlaşma yapısı satış
işlemi ile aynıdır. Sales işlem tipi yerine “preauth” işlem tipinin
gönderilmesiyle gerçekleştirilir. Ön otorizasyon isteği, ön oto kapaması
gelemediği sürece işyeri hesaplarına ve kart dönem içi işlemlerine yansımaz.

**İstek mesajı**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    <GVPSRequest>
        <Mode>TEST</Mode>
        <ChannelCode>S</ChannelCode>
        <Version>v0.1</Version>
         <Terminal>
        <ProvUserID>PROVAUT</ProvUserID>
        <HashData>D39B6417E0387F90F261D93805FA84F6CB3F9B</HashData>
        <UserID>DENE</UserID>
        <ID>111995</ID>
        <MerchantID>600218</MerchantID>
        </Terminal>
            <Customer>
            <IPAddress>10.242.8.201</IPAddress>
            <EmailAddress>default@none.mail</EmailAddress>
        </Customer>
        <Card>
            <Number>467293******8011</Number>
            <ExpireDate>1212</ExpireDate>
            <CVV2></CVV2>
        </Card>
        <Transaction>
            <Type>preauth</Type>
            <Amount>1100</Amount>
            <CurrencyCode>949</CurrencyCode>
            <MotoInd>N</MotoInd>
        </Transaction>
    </GVPSRequest>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Kapama, Ön otorizasyon yapılan bir işlemin kapamasının yapılabilmesi için
kullanılan işlem tipidir.

"postauth" işlem tipi ile gönderimi yapılır. Kapaması yapılacak siparişin,
orderID si ve kapama yapılacak tutarın yollanması zorunludur. Ön oto tutarının
üstünde veya altında kapama işlemi yapılabilir. Bu durum için işyeri üzerindeki
parametrelerin az ya da fazla kapamaya göre ayarlanması gereklidir. Cevap mesajı
satış işlemi ile aynıdır.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    <GVPSRequest>
        <Mode>TEST</Mode>
        <Version>v0.1</Version>
        <Terminal>
            <ProvUserID>PROVAUT</ProvUserID>
            <HashData>F17A6340B7FDCD1C02789542BDB69EF9381D0</HashData>
            <UserID>DENE</UserID>
            <ID>111995</ID>
            <MerchantID>600218</MerchantID>
        </Terminal>
        <Customer>
            <IPAddress>10.242.8.201</IPAddress>
        </Customer>
        <Order>
            <OrderID>SIST2FE2A2B9F4834E43947704B5E1C806CB</OrderID>
        </Order>
        <Transaction>
            <Type>postauth</Type>
            <Amount>1000</Amount>
            <CurrencyCode>949</CurrencyCode>
            <OriginalRetrefNum>105811652549</OriginalRetrefNum>
        </Transaction>
    </GVPSRequest>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

İptal
-----

İptal ve iade işlemlerinde provuserID alanında PROVRFN kullanıcısı bulunmalıdır.
İptal işlemi için işlem tipi “void” olarak gönderilmelidir.  
OrderID alanında iptali yapılacak siparişin numarasının gönderilmesi
gerekmektedir. OrijinalRetrefnum alanında iptal edilecek işlemin numarası
yollanmalıdır. Cevap mesajı satış işlemi ile aynıdır.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    <GVPSRequest>
        <Mode>TEST</Mode>
        <Version>v0.1</Version>
        <Terminal>
            <ProvUserID>PROVRFN</ProvUserID>
            <HashData>BDD59AA5748B84A2BB4DD15DB679CA84B5825</HashData>
            <UserID>DENE</UserID>
            <ID>111995</ID>
            <MerchantID>600218</MerchantID>
        </Terminal>
        <Customer>
            <IPAddress>10.242.8.201</IPAddress>
        </Customer>
        <Order>
            <OrderID>SIST3EFD6B23364E41B0AE7174EEDAF34D</OrderID>
        </Order>
        <Transaction>
            <Type>void</Type>
            <OriginalRetrefNum>105810652541</OriginalRetrefNum>
        </Transaction>
    </GVPSRequest>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

İade
----

İptal ve iade işlemlerinde provuserID alanında PROVRFN kullanıcısı bulunmalıdır.
iadel işlemi için işlem tipi “refund” olarak gönderilmelidir.  
OrderID alanında iadesi yapılacak siparişin numarasının gönderilmesi
gerekmektedir. Amount alanında yaspılan iade tutarı gönderilir. İade tutarı
işlem tutarında yüksek bir tutar olamaz.

Cevap mesajı satış işlemi ile aynıdır.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    <GVPSRequest>
        <Mode>TEST</Mode>
        <Version>v0.1</Version>
        <Terminal>
            <ProvUserID>PROVRFN</ProvUserID>
            <HashData>DDF0D55F4666E1EF4746E25AABE19F77C3CE4</HashData>
            <UserID>DENE</UserID>
            <ID>111995</ID>
            <MerchantID>600218</MerchantID>
        </Terminal>
        <Customer>
            <IPAddress>10.242.8.201</IPAddress>
        </Customer>
        <Order>
            <OrderID>SIST3EFD6B2D53364E41B0AE7174EEDAF34D</OrderID>
        </Order>
        <Transaction>
            <Type>refund</Type>
            <Amount>1001</Amount>
            <CurrencyCode>949</CurrencyCode>
        </Transaction>
    </GVPSRequest>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Ödül Sorgu ve Ödül Kullanımı
----------------------------

Satış işlemine ek olarak , ödül kullanımı yapılacak ise, kullanılacak ödül
bilgisi rewardlist tagında gönderilir. Bonus kullanım işleminde ödül tipi
bilgisi BNS olacaktır. Ödül tutarı , işlem tutarı gibi kuruş ayrımı olmadan
gönderilir. Cevap mesajı satış işlemi ile aynıdır.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    <GVPSRequest>
        <Mode>TEST</Mode>
        <ChannelCode>S</ChannelCode>
        <Version>v0.1</Version>
        <Terminal>
            <ProvUserID>PROVAUT</ProvUserID>
            <HashData>F673333AE8CEF43430B81015A80C4921614B4427</HashData>
            <UserID>DENE</UserID>
            <ID>111995</ID>
            <MerchantID>600218</MerchantID>
        </Terminal>
        <Order>
            <OrderID></OrderID>
            <GroupID></GroupID>
        </Order>
        <Customer>
            <IPAddress>10.242.8.201</IPAddress>
            <EmailAddress>default@none.mail</EmailAddress>
        </Customer>
        <Card>
            <Number>kart numarası</Number>
            <ExpireDate>1212</ExpireDate>
        </Card>
        <Transaction>
            <Type>sales</Type>
            <Amount>1010</Amount>
            <CurrencyCode>949</CurrencyCode>
            <MotoInd>N</MotoInd>
            <RewardList>
                <Reward>
                    <Type>BNS</Type>
                    <UsedAmount>955</UsedAmount>
                    </Reward>
                </RewardList>
        </Transaction>
    </GVPSRequest>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

5.Örnek Projeler
================

 

Java ile Yazılmış Örnekler
--------------------------

### SanalPos

Bir sanal pos servisinin Java programı ile çağrıldığı örnek projedir. Kodu
deneyebilmek için SoapUI üzerinden Sanal Pos servislerini çalıştırıp proje
içerisindeki \_SanalPosTest\_ sınıfını çalıştırmanız gerekmektedir.

Aşağıdaki linkten projeyi indirebilirsiniz:

 

[Sanalpos-Java-Sample](<https://github.com/TGarantiBank/Hackhaton/tree/master/%C3%96rnek%20Projeler/Java/SanalPos>)

 

### CepBank

Bir CepBank servisinin Java programı ile çağrıldığı örnek projedir. Kodu
deneyebilmek için SoapUI üzerinden CepBank servislerini çalıştırıp proje
içerisindeki \_CepBankTest\_ sınıfını çalıştırmanız gerekmektedir.

Aşağıdaki linkten projeyi indirebilirsiniz:

 

[CepBank-Java-Sample](<https://github.com/TGarantiBank/Hackhaton/tree/master/%C3%96rnek%20Projeler/Java/CepBank>)

 

PHP ile Yazılmış Örnekler
-------------------------

### SanalPos

### CepBank

 

IOS ile yazılmış örnekler
-------------------------

### SanalPos

### CepBank

 

C\# ile Yazılmış Örnekler
-------------------------

### SanalPos

### CepBank

 

JavaScript ile Yazılmış Örnekler
--------------------------------

### SanalPos

Bir sanal pos servisinin jquery ile çağrıldığı örnek projedir. Kodu deneyebilmek
için SoapUI üzerinden Sanal Pos servislerini çalıştırmanız, ardından aşağıdaki
linkten indireceğiniz projeyi bir uygulama sunucusuna deploy edip index.html
dosyasını çalıştırmanız yeterlidir.

 

 

[Sanalpos-jquery-sample](<https://github.com/TGarantiBank/Hackhaton/tree/master/%C3%96rnek%20Projeler/JavaScript/SanalPos>)

 

### CepBank

Bir CepBank servisinin jquery ile çağrıldığı örnek projedir. Kodu deneyebilmek
için SoapUI üzerinden CepBank servislerini çalıştırmanız, ardından aşağıdaki
linkten indireceğiniz projeyi bir uygulama sunucusuna deploy edip index.html
dosyasını çalıştırmanız yeterlidir.

 

[CepBank-jquery-sample](<https://github.com/TGarantiBank/Hackhaton/tree/master/%C3%96rnek%20Projeler/JavaScript/CepBank>)

 

6.Faydalı Araçlar
=================

 

Advanced Rest Client
--------------------

Chrome tarayıcına eklenen bir Rest Client uygulamasıdır. Gireceğiniz bir adrese
HTTP isteklerinin gönderilmesini ve cevabın alınmasını sağlar

 

 

7.Hata Kodları
==============

8.SSS
=====
