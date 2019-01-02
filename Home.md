Welcome to the thunderboard-btn wiki!

First you will need to find the MAC address of your Thunderboard. Follow these step by step instructions to find your MAC address.

## Finding your MAC address
1. Switch on your Thunderboard
1. From the Linux shell run `sudo hcitool lescan`
1. Look for Thunder React # 


## Running
1. While the Thunderboard is switched on and paired run the script
1. `python example.py`
1. Press SW-0 to connect (pair)
1. 00 should be returned
1. While still connected 
1. Press SW-1 
1. 04 should be returned

## References

https://www.silabs.com/documents/public/user-guides/ug164-thunderboard-react.pdf
