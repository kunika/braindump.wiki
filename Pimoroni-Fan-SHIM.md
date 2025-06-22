30mm no-solder, controllable CPU fan with RGB LED and tactile switch.

Product information: https://shop.pimoroni.com/products/fan-shim?variant=29210095812691

## Installation

### Assembly

See https://learn.pimoroni.com/article/getting-started-with-fan-shim

### Fan SHIM software

1. Install Python dependencies.

   ```
   sudo apt install git python3-pip
   ```

1. Install Fan SHIM Python library.

   ```
   git clone https://github.com/pimoroni/fanshim-python
   cd fanshim-python
   sudo ./install.sh
   ```

1. Install the automatic script.

   ```
   cd examples
   sudo ./install-service.sh --on-threshold 65 --off-threshold 55 --delay 2
   ```
   This installer will run the automatic script in the background, and it should even start running again if you shutdown and boot up again, or reboot.

   The LED indicates the CPU temperature, with green being cooler and red being hotter. A long press on the button put the fan into manual mode and then a short press will stop or start the fan. Long pressing again will re-enable automatic mode.

## Usage

If you ever need to stop the script running in the background, you can type in the terminal:

```
sudo systemctl stop pimoroni-fanshim.service
```

If you want to change the thresholds, e.g to change the on temperature to 75, the off temperature to 60, and the delay to 5 seconds, then you can type the following in the terminal:

```
sudo systemctl stop pimoroni-fanshim.service
sudo ./install-service.sh --on-threshold 75 --off-threshold 60 --delay 5
```

If you want to permanently disable the background script, you can type in the terminal:

```
sudo systemctl stop pimoroni-fanshim.service
sudo systemctl disable pimoroni-fanshim.service
```

Or to re-enable it:

```
sudo systemctl enable pimoroni-fanshim.service
sudo systemctl start pimoroni-fanshim.service
```

See https://github.com/pimoroni/fanshim-python/tree/master/examples for more examples.
