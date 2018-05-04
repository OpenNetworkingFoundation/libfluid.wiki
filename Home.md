Welcome to the libfluid wiki!

**Install the dependencies:** <br>
`$ sudo apt-get install autoconf libtool build-essential pkg-config`<br>
`$ sudo apt-get install libevent-dev libssl-dev`<br>
`$ sudo apt-get install libpcap0.8-dev`

**Clone and install libraries**<br>
`$ cd libfluid`<br>
`$ ./bootstrap.sh`<br>
`$ cd libfluid_base`<br>
`$ ./configure --prefix=/usr`<br>
`$ make`<br>
`$ sudo make install`<br>

**Build and run the sample controller**<br>
`$ cd examples/controller`<br>
`$ make msg_controller`<br>
`$ ./msg_controller l2`<br>


**Build and run the sample switch**<br>
`$ cd examples/switch/client`<br>
`$ make `<br>
`$ ./client`<br>
`$ cd examples/switch'
`$ make
`$ ./switch`