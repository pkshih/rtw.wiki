
# rtw89 FAQ

##  1. failed to resume 

might because of d3cold, disable it by
> echo 0 > /sys/bus/pci/devices/<device_address>/d3cold_allowed

If it works, add an entry to d3cold_quirks[] [1].

[1] https://github.com/pkshih/rtw/blob/rtw-next/drivers/net/wireless/realtek/rtw89/pci.c#L4769

## 2. disconnect from connection 

Might because of power saving

> iw wlan0 power_save off

more option to bisect the causes

> /etc/modprobe.d/rtw89.conf

> options rtw89_pci disable_clkreq=y disable_aspm_l1=y disable_aspm_l1ss=y

> options rtw89_core disable_ps_mode=y



