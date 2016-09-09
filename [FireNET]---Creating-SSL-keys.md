* Open cmd.exe and go to `FireNET\3rd\bin\windows\openssl\bin`

![](https://pp.vk.me/c626431/v626431187/2dca8/CszK-kYHJR4.jpg)

* Type `set OPENSSL_CONF=C:\afrostalin\FireNET\FireNET\3rd\bin\windows\openssl\bin\openssl.cfg` (CHANGE PATH)

![](https://pp.vk.me/c626431/v626431187/2dcb0/qn8GaRHxy0U.jpg)

* Type `openssl req -x509 -newkey rsa:1024 -keyout key.key -out key.pem -days 365 -nodes`

![](https://pp.vk.me/c626431/v626431187/2dcb8/YckToRzE51o.jpg)

* Setup you key. **WARNING : SET "Common Name" YOU SERVER IP ADDRESS!!!**

![](https://pp.vk.me/c626431/v626431187/2dcc0/HDCPseBi56s.jpg)

* Copy you keys to FireNET bin folder

![](https://pp.vk.me/c626431/v626431187/2dcc9/bdOv2LX9iP8.jpg)
