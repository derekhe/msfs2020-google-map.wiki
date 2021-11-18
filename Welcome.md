Welcome to MSFS2020 Google Map replacement

Before you use the software, please understand the following. If you don't understand or not accept it, you should not use this mod.

* Hosts changes
This mod will change your hosts file (C:\windows\system32\drivers\etc\hosts) to place these entries inside:

```
127.0.0.1 kh.ssl.ak.tiles.virtualearth.net
127.0.0.1 khstorelive.azureedge.net
```

So that the traffic to these servers will redirect to the mod to give you google map. If you have trouble after exit the mod, please check this file and delete these two lines.

* Man in the middle attack

* Certificate issue
You will see a pop up window saying untrusted SSL warning, that is because to provide fake https needs a certificate. I can't make a real certificate, so had to use a self signed certificate, which means it is untrusted. 

