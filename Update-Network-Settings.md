## Updating Using the SD Card

If you would like, you can update the network settings (Password and SSID) before using the image. This way you won't have to deal with plugging the PI into a monitor and keyboard.

1. Mount the SD Card.

```bash
mkdir sdcard2
mount /dev/sdx2 sdcard2
```

2. Edit the file `etc/wpa_supplicant/wpa_supplicant-wlan0.conf`. Change the password and SSID to match your networks password and SSID.

```
ctrl_interface=DIR=/run/wpa_supplicant GROUP=root
update_config=1

network={
	ssid="PRETTY_FLY_FOR_A_WIFI_2G"
	psk="yabadabadoo$247"
}
```