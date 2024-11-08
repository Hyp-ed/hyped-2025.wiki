# Testing CAN

## Required Hardware

- 2x CAN transceiver breakout boards]
- 1x breadboard
- 12x jumper leads or cables
- 2x STM32 boards
- 2x BBB (optional, for debugging)
- 1x micro-USB cable
- 1x USB mini-B cable (optional, for BBB)
- Oscilloscope (with 2x probes)
- Power supply (option, can power everything from one of the boards)

## Setup 

### CAN Transceivers

1. Connect 5V and ground on each transceiver to a power supply or from the 5V pin on one of the STM32 boards or BBBs.
2. Connect CANH to CANH and CANL to CANL across the transceivers

> [!NOTE] Terminating Resistors
> Each end of the CAN bus should have a 120 Ohm resistor bridging CANH and CANL.
> 
> The CAN transceiver breakout boards have a 120 Ohm resistor built-in, so there's nothing that needs to happen here. If you have any non-terminal transceivers, then the onboard resistors will have to be de-soldered.

### STM32F767ZI

You can find the pinout for this board [here](https://os.mbed.com/platforms/ST-Nucleo-F767ZI/). 

1. Connect CTX and CRX on the transceiver to the CAN_RD and CAN_TD pins on the board.
2. In the code, make sure the bitrate is configured the same on all boards (e.g. 500Kb/s).

### BBB (BeagleBone Black)

![image](https://github.com/user-attachments/assets/f47ae621-ff1e-4d7d-98e8-8d406094d9eb)

1. Connect CTX and CRX pins on the transceiver to the DCAN1_RX and DCAN1_TX pins on the BBB.

#### (For BBB only) Configure CAN

The following bash script will enable `can0` and `can1` on the BBB using pins: `p9.19`, `p9.20`, `p9.24`, `p9.26`.

*Make sure that you are setting the same bitrate as is set on the STM32 boards (and the oscilloscope if testing with it).* 

```bash
#!/usr/bin/env bash


if [[ $# != 1 ]]; then
  echo "Provide 1 argument for bitrate"
  exit 1
fi

config-pin p9.19 can
config-pin p9.20 can
config-pin p9.24 can
config-pin p9.26 can
echo "Enabled CAN on pins p9.19, p9.20, p9.24, p9.26"

sudo /sbin/ip link set can0 down
sudo /sbin/ip link set can1 down
sudo /sbin/ip link set can0 up type can bitrate $1
sudo /sbin/ip link set can1 up type can bitrate $1
echo "Started can interfaces can0 and can1 with bitrate $1"
```

If you run `ifconfig` you should see `can1` as one of the results.
## Test the Hardware

Test that the terminating resistors on the CAN bus are correct:
- Remove power from the transceivers
- The resistance between CANH and CANL should be 60 Ohms
	- If it reads higher: one of the terminating resistors is missing.
	- If it reads lower: you might be using more than two transceivers and the non-terminal ones also have terminating resistors built-in.

Test that the transceivers produce the correct voltage with power:
- Power the CAN transceivers (with 5V supply).
- The voltage between CANH and ground, and CANL and ground, should be ~2.5V.

## Test Sending Messages

### STM32F767ZI

**Basic CAN receiving script:**

```rust
#![no_std]
#![no_main]

use defmt::*;
use embassy_executor::Spawner;
use embassy_stm32::bind_interrupts;
use embassy_stm32::can::filter::Mask32;
use embassy_stm32::can::{
    Can, Fifo, Rx0InterruptHandler, Rx1InterruptHandler, SceInterruptHandler, TxInterruptHandler,
};
use embassy_stm32::peripherals::CAN1;
use embassy_time::{Duration, Timer};
use static_cell::StaticCell;
use {defmt_rtt as _, panic_probe as _};

bind_interrupts!(struct Irqs {
    CAN1_RX0 => Rx0InterruptHandler<CAN1>;
    CAN1_RX1 => Rx1InterruptHandler<CAN1>;
    CAN1_SCE => SceInterruptHandler<CAN1>;
    CAN1_TX => TxInterruptHandler<CAN1>;
});

#[embassy_executor::main]
async fn main(_spawner: Spawner) {
    let p = embassy_stm32::init(Default::default());

    static CAN: StaticCell<Can<'static>> = StaticCell::new();
    let can = CAN.init(Can::new(p.CAN1, p.PD0, p.PD1, Irqs));
    can.modify_filters()
        .enable_bank(0, Fifo::Fifo0, Mask32::accept_all());
    can.modify_config().set_bitrate(500_000);
    can.enable().await;
    println!("CAN enabled");

    let (_tx, mut rx) = can.split();

    loop {
        println!("Waiting for message");
        let envelope = rx.read().await.unwrap();
        println!("Received: {:?}", envelope);
        Timer::after(Duration::from_millis(100)).await;
    }
}
```

**Basic CAN sending script:**

```rust
#![no_std]
#![no_main]

use defmt::*;
use embassy_executor::Spawner;
use embassy_stm32::bind_interrupts;
use embassy_stm32::can::filter::Mask32;
use embassy_stm32::can::{
    Can, CanTx, Fifo, Frame, Rx0InterruptHandler, Rx1InterruptHandler, SceInterruptHandler,
    StandardId, TxInterruptHandler,
};
use embassy_stm32::peripherals::CAN1;
use embassy_time::Timer;
use static_cell::StaticCell;
use {defmt_rtt as _, panic_probe as _};

bind_interrupts!(struct Irqs {
    CAN1_RX0 => Rx0InterruptHandler<CAN1>;
    CAN1_RX1 => Rx1InterruptHandler<CAN1>;
    CAN1_SCE => SceInterruptHandler<CAN1>;
    CAN1_TX => TxInterruptHandler<CAN1>;
});

#[embassy_executor::main]
async fn main(_spawner: Spawner) {
    let p = embassy_stm32::init(Default::default());

    static CAN: StaticCell<Can<'static>> = StaticCell::new();
    let can = CAN.init(Can::new(p.CAN1, p.PD0, p.PD1, Irqs));
    can.modify_filters()
        .enable_bank(0, Fifo::Fifo0, Mask32::accept_all());
    can.modify_config().set_bitrate(500_000);
    can.enable().await;
    println!("CAN enabled");

    let (tx, _rx) = can.split();

    static CAN_TX: StaticCell<CanTx<'static>> = StaticCell::new();
    let tx = CAN_TX.init(tx);

    let mut counter = 0;
    loop {
        println!("Counter: {}", counter);
        let frame = Frame::new_data(unwrap!(StandardId::new(0 as _)), &[counter]).unwrap();
        tx.write(&frame).await;
        Timer::after_secs(1).await;
        counter += 1;
    }
}
```
### (For BBB only) Sending CAN Messages on BBB

The BBB has the following commands for CAN:
- `candump`
	- Example command: `candump can1`.
	- This will output all receiver CAN messages to the terminal.
- `cansend`
	- Example command: `cansend can1 5A1#11.2233.44556677.88`. 
	- This will send a can frame over the bus with ID 5A1, and data 1122334455667788.
	- Any data and ID can be chosen, with ID being a 3 digit hex value, and data being up to 8 bytes. Data must be in full bytes, IE an even number of hex digits.
- `cangen`
	- Example command: `cangen can1 -v`
	- This can be used instead of `cansend` and will generate continual random CAN messages.
	- There are lots of options to customise this, run `cangen -h` to see them all.
	- The mailbox will not fill up unless the bus is being filled by other nodes sending, or if there are no other devices on the bus, as it will keep resending the first message until it gets an acknowledgement.
	- If the mailbox is full, run `sudo /sbin/ip link set can1 down` then `sudo /sbin/ip link set can1 up type can bitrate 500000` on the BBB to reset the connection.

### Oscilloscope Debugging

The Keysight oscilloscopes with with the CAN license installed are able to trigger on CAN messages and decode and display their contents, including any errors.

#### Hardware Setup

1. Probes setup:
	1. Plug in the oscilloscope probes to the oscilloscope
	2. Connect the clips on the probes to ground
	3. Attach the tips to jumper wires connected to CANH on one probe, and CANL on the other probe.
2. Set the trigger on the oscilloscope to "CAN" and "Start of Frame (SOF)".
3. Press the "Serial" button > "Signals" > set the bitrate to the bitrate set on the STM32 boards or BBBs.

Now press the "Trigger" button and send a message. It should be captured on the oscilloscope. If it isn't, make sure that there is more than one device on the CAN bus sending and/or receiving CAN messages. Form errors are likely caused by a device sending a CAN message but there is not another device sending the "ACK" at the end of the message (check whichever board should be receiving messages). 