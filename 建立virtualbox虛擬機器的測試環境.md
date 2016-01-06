1. 於VirtualBox的選項(Preferences...)中選擇網路(Network)，於Host-only Networks中新增一個hub(vboxnet0)
2. 啟動(enable)VM的第一張網卡，於Advanced選項中設定Cable Connected，設定網路模式為**NAT** (可連線Internet)
3. 啟動(enable)VM的第二張網卡，於Advanced選項中設定Cable Connected，設定網路模式為**Host-only Adapter** ( Host可連線Guest(Guest為Server) )