# 1. Geliştirme Ortamı Hazırlıkları
## SOAPUI Uygulamasının Kurulması
Garanti Bankası Web servisleri SOAPUI üzerinde çalışan uygulamalar aracılığı ile simüle edilmektedir. Bu nedenle kod geliştirmeye başlamadan önce SOAPUI'ın bilgisayarınıza kurulumunu gerçekleştirmelisiniz.

Bu amaçla [http://www.soapui.org/](http://www.soapui.org/) adresine gidin ve **Downloads** linkine tıklayarak bilgisayarınız ile uyumlu SOAPUI kurulum dosyasını indirin.

İndirme tamamlandığında indirilen dosyayı bilgisayarınıza kurun. Kurma işlemi Windows için indirilen exe dosyasının çalıştırılmasından ibaret olup herhangi bir başka ayar gerekmemektedir. Windows dışındaki diğer işletim sistemleri için kurulum işlemi farklılık gösterebilecektir. Bu konuda işletim sistemi dokümanlarına başvurmanız gerekmektedir.

Kurulum tamamlandıktan sonra SoapUI uygulamasını çalıştırın. Çalıştırma işlemi Windows için SoapUI'ın kurulduğu klasör içerisinde yer alan _bin_ klasörü altındaki _SoapUI.exe_ dosyasının çalıştırılması şeklinde yapılmaktadır.

## Servis Alt Yapısının Hazırlanması

## Servislerin Çalıştırılması
# 2.CepBank Servisleri
## ATM Şube Arama
## Bakiye sorgula
## Hareket listesi
## Kart borcu Ödeme
## Para gönder
## Para gönder iptal
## Para isteme
## Para isteme onay
## Para isteme iptal
## TL yükleme
## Atm Şube arama
## Kredi Lead
## Kredi Kart Lead
## Döviz kurları
## Piyasa bilgileri
## QR ile para Çekme


# 3. SanalPos Servisleri
## Satış
Satış; işlem tutarının karta peşin veya gönderilen taksit satısına bölünerek borç geçilmesini sağlayan provizyon işlemidir. 

İşlem tipinin "sales" olarak gelmesi gerekmektedir.  
Tutar alanında işlem tutarı kuruş ayracı olmadan gönderilir (örn : 1100 gönderilirse 11.00 TL dir. ). 
Kur alanında işlem yapılacak kur bilgisinini gönderilmesi gerekmektedir.  
Kart bilgisi alanında işlem yapılan kart datasının gönderilmesi gerekmektedir. 
MotoInd alanında ecommerce işlem ise “N” mail order  işlem ise “Y” gönderilmelidir. 
(mail order ; kart sahibinin bulunmadığı ortamda kart bilgilerinin kart sahibi dışında bir kişi tarafından girilerek yapılan işlem türüdür. )

**İstek Mesajı**

```xml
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
```
## Taksitli Satış
## Ön otorizasyon ve kapama
## İptal
## İade
## Ödül Sorgu
## Ödül Kullanımı

# 4.Örnek Projeler
## Java Rest Client örneği
## JavaScript Rest Client Örneği