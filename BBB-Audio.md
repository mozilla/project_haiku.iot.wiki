Record and playback Audio with BBB using [USB Sound adpater](https://www.amazon.com/gp/product/B001MSS6CS/ref=oh_aui_detailpage_o06_s00?ie=UTF8&psc=1)

1. Connect to Wifi via [Wifi adapter](https://www.amazon.com/gp/product/B003MTTJOY) or Ethernet to download below audio software using commands    
sudo apt-get update    
sudo apt-get install alsa-utils    
sudo apt-get install mplayer    

2. With sound card plugged in, aplay -l should show sound cards available with the BBB. You will need a [USB hub](https://www.amazon.com/gp/product/B0123U1418/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1) to have both Wifi and USB Sound adapter plugged into BBB.

3. To configure alsa to use USB sound card as playback by default, create /etc/asound.conf with below values (assuming USB sound card is showing as card 1 in aplay -l)    
pcm.!default {
	type hw
	card 1
}

4. To play mp3 file , use mplayer -ao alsa -volume 4 test-2.mp3

5. To play and set sound card using command line use
mplayer -ao alsa:device=hw=1.0 -af volume=4 test-2.mp3 


Using [I2S DAC + Amp](https://www.adafruit.com/product/3006) as audio out    

1.  By default HDMI port shows up as default audio play back. To enable I2S output , disable HDMI by uncommenting below entry in /boot/unEnv.txt    
dtb=am335x-boneblack-emmc-overlay.dtb

2. On reboot , aplay -l should display no sound card

Useful links:
* https://hifiduino.wordpress.com/2014/03/27/beaglebone-black-navigating-the-audio-maze/

