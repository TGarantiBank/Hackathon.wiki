# 1. Geliştirme Ortamı Hazırlıkları
## SoapUI Nedir?

SoapUI çok yaygın kullanımı olan,  ücretsiz bir fonksiyonel test etme aracıdır. Özellikle API testlerinde kullanılmaktadır. SoapUI SOAP, REST, HTTP, JMS, AMF ve JDBC gibi çok çeşitli platformları desteklemektedir. 
SoapUI kolay kullanımlı grafik arayüzü sayesinde ileri düzey testleri çok hızlı yaratmanızı imkan tanımaktadır.
[http://www.soapui.org/](http://www.soapui.org/) web sitesinden SoapUI hakkında detaylı bilgilere ulaşabilirsiniz.

## SoapUI Uygulamasının Kurulması
Garanti Bankası Web servisleri SOAPUI üzerinde çalışan uygulamalar aracılığı ile simüle edilmektedir. Bu nedenle kod geliştirmeye başlamadan önce SOAPUI'ın bilgisayarınıza kurulumunu gerçekleştirmelisiniz.

Öncelikle [http://www.soapui.org/](http://www.soapui.org/) adresine gidin ve **Downloads** linkine tıklayarak bilgisayarınız ile uyumlu SOAPUI kurulum dosyasını indirin.

![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/soapui-download.PNG)

İndirme tamamlandığında indirilen dosyayı bilgisayarınıza kurun. Kurma işlemi, Windows için indirilen exe dosyasının çalıştırılmasından ibaret olup herhangi bir başka ayar gerekmemektedir. Windows dışındaki diğer işletim sistemleri için kurulum işlemi farklılık gösterebilecektir. Bu konuda işletim sistemi dokümanlarına başvurmanız gerekmektedir.

Kurulum tamamlandıktan sonra SoapUI uygulamasını çalıştırın. Çalıştırma işlemi Windows için SoapUI'ın kurulduğu klasör içerisinde yer alan _bin_ klasörü altındaki _SoapUI.exe_ dosyasının çalıştırılması şeklinde yapılmaktadır.

## Servislerin SoapUI Uygulamasına Import Edilmesi

Garanti Bankası Cep Bank ve Sanal Pos servisleri SoapUI üzerinde ve lokal makinelerinizde çalışan servisler aracılığı ile simüle edilmektedir.  İlgili projeleri çalıştırabilmek için  [GitHub Ana Sayfa](https://github.com/TGarantiBank/Hackhaton)'dan _Download Zip_ düğmesine tıklayalım. 

![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/project-download.PNG)

Projenin tüm alt klasörleri ve dokümanları ile birlikte bir zip dosyası olarak bilgisayarınıza indirildiğini göreceksiniz. Bu zip dosyasını diskinizde uygun bir yere açın.

SoapUI uygulamasını çalıştırın ve _File_ menüsünden _Import Project_ adımını seçin. 

![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/project-import.png)

Dosya seçme penceresi açılacaktır. Bu pencereden daha önce zip olarak indirip uygun bir yere açtığınız proje klasörüne gidin ve _Servisler_ alt klasöründen _garanti-cepbank.xml_ dosyasını seçin ve _Open_ düğmesine basın.

![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/import-services.PNG)

Projenin yukarıdaki gibi açıldığını göreceksiniz. Bu proje Garanti Bankası'nın CepBank için sağladığı servislerin simülasyonunu içermektedir. 

![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/proje_import_sonrasi.PNG)

Yukarıda yaptığınız adımları tekrarlayarak bu defa da _garanti-sanalpos.xml_ projesini açın. Bu proje de Garanti Banka'sının sağladığı Sanal Pos servislerinin simülasyonunu içermektedir.

![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/proje_import_sonrasi.PNG)

## Servislerin Çalıştırılması

Yukarıda SoapUI uygulamasına import ettiğimiz projeleri localhost sunucusu üzerinden çalıştırıyor olacağız. 
Cep Bank servisleri 8888 portundan, sanal pos servisleri ise 9999 portundan hizmet verecektir. 

Servisleri çalıştırabilmek için projenin üzerinde sağ tuşla tıkladığınızda açılan pop-up pencereden _restart_ düğmesine tıklayın. 

![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/start_cep_bank.png)

![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/start_sanalpos.png)

Servislerin 8888 ve 9999 portlarından hizmet vermeye başladığını göreceksiniz:

![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/cepbank-started.PNG)

![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/sanalpos-started.PNG)

## Servislerin Test Edilmesi

Local sunucuda çalıştırdığınız servisleri deneyebilmeniz için SoapUI kullanılabileceği gibi tarayıcılara eklenti olarak yüklenebilen _Rest Client_ uygulamaları da kullanılabilir. _Google Chrome_ üzerine yüklenebilen _Advanced Rest Client_ eklentisi buna bir örnektir.

Servislerin tamamı _HTTP POST_ ile çalışmaktadır. 
Aşağıdaki ekranlarda bir servise _Advanced Rest Client_ eklentisi üzerinden istek gönderilmesini ve gelen cevabı görmektesiniz:

**Request:**
![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/restclient_request_sample.png)

**Response:**
![](https://raw.githubusercontent.com/TGarantiBank/Hackhaton/master/Wiki/Assets/restclient_response_sample.png)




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

**Başarılı işlem cevabı**
```xml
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
```
**Başarısız işlem cevabı**
```xml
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
```
## Taksitli Satış

Normal bir satış işlemine ek olarak, taksit bilgisinin InstallmentCnt alanında gönderilmesi gerekmektedir.  Mesajlaşma yapısı ve cevap mesajları satış işlemi ile aynıdır. 

**İstek mesajı**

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
			<InstallmentCnt>2</InstallmentCnt>
		</Transaction>
	</GVPSRequest>
```

## Ön otorizasyon ve kapama

Ön otorizasyon, kart üzerindeki limite bloke konulup (konulan bloke 10 gün civarında bir süre ile saklanır), bir ön otorizasyon kapama isteği ile bloke konulan limitin  karta borç geçilmesini sağlayan yapıdır.  Mesajlaşma yapısı satış işlemi ile aynıdır. Sales işlem tipi yerine “preauth” işlem tipinin gönderilmesiyle gerçekleştirilir. Ön otorizasyon isteği, ön oto kapaması gelemediği sürece işyeri hesaplarına ve kart dönem içi işlemlerine yansımaz. 

**İstek mesajı**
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
			<Type>preauth</Type>
			<Amount>1100</Amount>
			<CurrencyCode>949</CurrencyCode>
			<MotoInd>N</MotoInd>
		</Transaction>
	</GVPSRequest>
```

Kapama, Ön otorizasyon yapılan bir işlemin kapamasının yapılabilmesi için kullanılan işlem tipidir. 

"postauth" işlem tipi ile gönderimi yapılır. Kapaması yapılacak siparişin, orderID si ve kapama yapılacak tutarın yollanması zorunludur. Ön oto tutarının üstünde veya altında kapama işlemi yapılabilir. Bu durum için işyeri üzerindeki parametrelerin az ya da fazla kapamaya göre ayarlanması gereklidir.
Cevap mesajı satış işlemi ile aynıdır.

```xml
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
```

## İptal
İptal ve iade işlemlerinde provuserID alanında PROVRFN kullanıcısı bulunmalıdır. 
İptal işlemi için işlem tipi “void” olarak gönderilmelidir.  
OrderID alanında iptali yapılacak siparişin numarasının gönderilmesi gerekmektedir. 
OrijinalRetrefnum alanında iptal edilecek işlemin numarası yollanmalıdır.
Cevap mesajı satış işlemi ile aynıdır. 

```xml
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
```
## İade
İptal ve iade işlemlerinde provuserID alanında PROVRFN kullanıcısı bulunmalıdır. 
iadel işlemi için işlem tipi “refund” olarak gönderilmelidir.  
OrderID alanında iadesi yapılacak siparişin numarasının gönderilmesi gerekmektedir. 
Amount alanında yaspılan iade tutarı gönderilir. İade tutarı işlem tutarında yüksek bir tutar olamaz. 

Cevap mesajı satış işlemi ile aynıdır. 

```xml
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
```
## Ödül Sorgu ve Ödül Kullanımı

Satış işlemine ek olarak , ödül kullanımı yapılacak ise, kullanılacak ödül bilgisi rewardlist tagında gönderilir. Bonus kullanım işleminde ödül tipi bilgisi BNS olacaktır. Ödül tutarı , işlem tutarı gibi kuruş ayrımı olmadan gönderilir.  Cevap mesajı satış işlemi ile aynıdır.



```xml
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
```


# 4.Örnek Projeler
## Java Rest Client örneği

[rest-client-sample.rar](https://github.com/TGarantiBank/Hackhaton/blob/master/rest-client-sample.rar)

## JavaScript Rest Client Örneği

[rest-client-web-sample.rar](https://github.com/TGarantiBank/Hackhaton/blob/master/rest-client-web-sample.rar)