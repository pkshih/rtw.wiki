### MAC ID allocation

```
                 vif->mac_id      sta->mac_id   
vif0 (STA mode)        0               0   
vif1 (AP mode)         1               2...   
```

for rtw88 and before.   

[1] https://lore.kernel.org/linux-wireless/d21bc7a0fac8413b9cc443288924ec7b@realtek.com/   

### Security CAM allocation

```
   STA-1 <-> AP-10
   AP-1  <-> STA-20

   CAM  GK   MAC    KEY
    0
    1   1    00:    AP-1 (GTK)  // should be on entry 0~3 depends on key_idx
    2
    3
    4
    5   1    AP-10  AP-10 (GTK)  // can be on any entry after 4
    6

```

for rtw88 and before.   

[1] https://lore.kernel.org/linux-wireless/64617033bcdc445091186070350a0d20@realtek.com/   
