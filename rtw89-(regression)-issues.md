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


