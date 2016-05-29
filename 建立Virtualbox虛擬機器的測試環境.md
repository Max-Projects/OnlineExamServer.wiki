1. 於 VirtualBox 的選項 (Preferences...) 中選擇 網路(Network)，於 Host-only Networks 中新增一個 Hub (vboxnet0)
2. 啟動 (enable) VM 的第一張網卡，於 Advanced 選項中設定 **Cable Connected**，設定網路模式為 **NAT** (可連線Internet)
3. 啟動 (enable) VM 的第二張網卡，於 Advanced 選項中設定 **Cable Connected**，設定網路模式為 **Host-only Adapter** ( Host可連線Guest (Guest 為 Server) )
4. 在 MBP 中，啟動 (enable) VM 的第三張網卡，於 Advanced 選項中設定 **Cable Connected**，設定網路模式為 **Bridged Adapter**

* 如果為 Ethernet cable connected, 則應設定 Name 為 en0:Ethernet
* 如為Wifi, 則應設定 Name 為 en1: Wifi (AirPort) )