* 2026-12-20 [fixed]: 8852b: fw 0.29.29.19 breaks 5 GHz, 0.29.29.18 works   
  The 0.29.29.19 with radio 0x40 isn't compatible with current driver.    

  Either [2-1] or [2-2] can resolve problem. (adopt [2-2])   

  [1] https://lore.kernel.org/linux-wireless/646e44b1181a4733bbeae96281e65e78@realtek.com/T/#m564d76098eec1d89de0100e61ca7be6ff881f4fa   
  [2-1] RFT: https://lore.kernel.org/linux-wireless/20261223020326.20692-1-pkshih@realtek.com/T/#u   
  [2-2] rollback fw: https://lore.kernel.org/linux-wireless/4e19bcbddaf54fb897ea5169780a8a2f@realtek.com/    

* 2026-12-17 [ongoing]: STA + P2P working on the same MAC address  
  Introduce P2P_DEVICE support since 7.2, happening in the window between   
  sta randomize scan and connection  
  1. sta randomize MAC scan via Network manager    
     (actually it doesn't use NL80211_SCAN_FLAG_RANDOM_ADDR, but set MAC address to vif->addr)
  2. P2P device establish   
  3. sta get connected   (use the same MAC address as 2.)

  [1] https://lore.kernel.org/linux-wireless/7fc4ca28d3244d2aa399262565f4b674@realtek.com/T/#m34a490532ce254a7fcc1d4dc9c37f6de02710783   

* 2026-12-18 [ongoing]: mac80211 drops RX frames because of rx_status->freq is   
  center channel instead of primary.   

  * The validation is introduced by [1] (kernel 7.4).   
  * Catalin found RTL8922AE problem [2-1] after firmware LPS.  
    * fixed by [2-2]    
  * Fredrik found RTL8852AE probmem [3-1] with connected scanning.   
    * A draft fix [3-2]. Replaced by patch [3-3]   
  
  [1] https://lore.kernel.org/linux-wireless/20260915151925.de2fc9a47273.Ie12ec077142c6a7fdbb58cdfc5660497cc75150e@changeid/   
  [2-1] https://lore.kernel.org/linux-wireless/20261203-wifi-breakage-7-4-rc1-v1-1-c11ca35ceb89@gmail.com/  
  [2-2] https://lore.kernel.org/linux-wireless/20261207071006.45778-1-pkshih@realtek.com/   
  [3-1] https://lore.kernel.org/linux-wireless/ffebe6f4-e8a2-4e5d-918a-d7e27ccddb68@gmail.com/   
  [3-2] https://lore.kernel.org/linux-wireless/93d611aa170a47039f873152b5833f42@realtek.com/   
  [3-3] https://lore.kernel.org/linux-wireless/20261221070818.21824-1-pkshih@realtek.com/T/#u   


* 2026-12-14 [fixed]: RTL8852CU configure wrong settings because of wrong masks of IO offload [1]   
  The data (value) range of IO offload command is belong to mask (not to whole register)   
   
  [1] https://lore.kernel.org/all/20261212205245.2691988-1-Sviatoslavsvii@gmail.com/   
  [2] https://lore.kernel.org/linux-wireless/20261214012227.41953-1-sviatoslavsvii@gmail.com/   

* 2026-12-11 [fixed]: RTL8852C SER and restart_hw frequently [1]  
  The firmware v0.27.138.1 is cause. Update v0.27.138.3 to fix it.

  [1] https://lore.kernel.org/linux-wireless/aMbkCjwx2a_a2S2WTeeGSBqtBdcoMBQllfpHQHMj8uNfjhmnLdZWoK8cNQqvMtoOLaUmMfpfa7-kRZmlX7-oE1gF93yUNDgs6-QKPE2AVqM=@proton.me/    

* 2026-11-09 [fixed]: RTL8851BE: 5 GHz 80 MHz/HE beacon loss then auth timeout since 7.3 [1]  
  fixed by [2]   
 
  [1] https://lore.kernel.org/all/0A58E3B7800E469B+179421939016.46230.883154851683340495@guwolf.com/   
  [2] https://lore.kernel.org/all/E6568F470624C07E+179429427543.116514.14355630958613033614@guwolf.com/   


