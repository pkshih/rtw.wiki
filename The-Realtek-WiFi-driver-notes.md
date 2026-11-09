
# rtw89 FAQ

##  1. failed to resume 

might because of d3cold, disable it by
> echo 0 > /sys/bus/pci/devices/<device_address>/d3cold_allowed

If it works, add an entry to d3cold_quirks[] [1].

[1] https://github.com/pkshih/rtw/blob/rtw-next/drivers/net/wireless/realtek/rtw89/pci.c#L4769

