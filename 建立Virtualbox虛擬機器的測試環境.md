* For VirtualBox 5.0.22

1. 啟動 (enable) VM 的第一張網卡，於 Advanced 選項中設定 **Cable Connected**，設定網路模式為 **NAT** (可連線Internet)
2. 在 MBP 中，啟動 (enable) VM 的第二張網卡，於 Advanced 選項中設定 **Cable Connected**，設定網路模式為 **Bridged Adapter**

* 如果為 Ethernet cable connected, 則應設定 Name 為 en0:Ethernet
* 如為Wifi, 則應設定 Name 為 en1: Wifi (AirPort) )