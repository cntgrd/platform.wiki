# Core Unit
The core unit is the heart and soul of the Centigrade weather station. It houses a compute unit, and some base sensors in a weather-resistant package that also allows for collecting accurate weather data.

## Compute unit
We will use a Raspberry Pi Zero W as our compute unit. First of all, it is a very cost-effective solution at $10. It also includes onboard Wi-Fi and Bluetooth, meaning that we don't need to purchase additional hardware for network connectivity. It is also a full-fledged Linux box, making it easier to program and debug since it is a more familiar environment for our developers. This also means that we don't need to have a separate micro-controller for firmware upgrades, because our firmware will simply be an executable instead of needing to be flashed. Furthermore, Raspberry Pi has an extensive and active community, making it easy to find existing solutions to improve upon.

There are disadvantages to using a Raspberry Pi, however. Their supply is limited, so setting up a supply chain of weather stations down the line will be challenging. Another disadvantage is that as a Linux computer, it has the overhead of running an operating system instead of just running flashed-on firmware.

## Programming Language
Even though this is a firmware problem, the choice of programming language concerns hardware as well. We'll focus on Python and Swift as our two contenders.

Python is a very simple to use language. It also has extensive support from the Raspberry Pi community, meaning that many libraries exist for interfacing with hardware, and they are easy to use. On the downside, it is an interpreted language, adding overhead and slowing down execution speed.

Swift is a compiled language, which makes for blazing fast code. It is also strongly typed, reducing unexpected behavior and making the codebase easier to understand. Using Swift as a firmware language is also a good option because we are also using it for our backend and frontend, making for a codebase that all our developers can understand and contribute to. The issues with Swift are lack of community support, where the only mainstream library for IO operations is poorly documented and seems to have iffy support for hardware interrupts. Additionally, there is no support for Swift 4, the latest version of the language.

Ultimately, this decision is up to the firmware lead, but it is important to know how the choice of language affects interfacing with the hardware.

# Peripherals
Our weather station needs to support external sensors as well, so that the users can have the feeling of being able to tinker with their setup, have fine-grain control over the data they are gathering, and have control over how much money they are spending on peripherals.

## Simple vs. Smart Sensors
We have 2 options for sensor design: simple and smart. A simple sensor is one that has no microcontroller on it, meaning that the core unit is directly in charge of polling data from it. While this is a faster and simpler option, it also makes for a less modular unit, since each sensor may use different communication protocols and have different APIs. It also makes hot-swapping the sensors more challenging.

A smart sensor will have an onboard microcontroller. This will abstract away polling for data, since we can provide a unified API for polling sensors. It also makes hot-swapping sensors easier. Additionally, this can reduce the number of IO pins needed from the RPi by using a simple network protocol over fewer wires. Plug-and-Play will also be easier because the sensors can announce themselves to the core unit with their funciton.

Ultimately, going with smart sensors seems like the right choice because they reduce the load on the firmware developer and make the IO code simpler.

## Network Protocol
Each smart sensor will be a network device connected to the core unit. They can announce themselves with a simple SYN/ACK sequence followed by their type. (todo: further research into network protocols)

## Sensors
Here is a list of proposed sensors:
- [Thermometer](https://www.sparkfun.com/products/245) (Roughly $4) 
- [Thermometer/Humidity Sensor](https://www.sparkfun.com/products/10167) ($10 but easier and 2-in-1)
- [Thermometer/Humidity Sensor](https://www.digikey.com/product-detail/en/sensirion-ag/SHT30-ARP-B/1649-1010-1-ND/5872291) ($4 but SMD)
- Anemometer
- Pluviometer
- [Barometer](https://www.sparkfun.com/products/9602) (Roughly $5)
- [Air Quality](https://www.mouser.com/ProductDetail/ams/CCS811B-JOPD500/?qs=sGAEpiMZZMtWSrBd5SaE4KIbT1yLGXllmotC4rT5S8UVcq9iKeQ2%2fA%3d%3d) ($10, SMD, >5y life)
- [More air quality](https://www.dfrobot.com/product-1272.html)

The minimum for the core unit should be at least a thermometer and barometer. Since air quality sensors are also solid-state single-chip sensors, it can also be a part of the core. Excluding additional hardware like resistors and capacitors, the total sensor cost for the core unit with these 3 sensors can be as low as $14 if purchasing small amounts of sensors.

Since anemometers and pluviometers aren't solid-state sensors, it is a tossup whether or not to ship them as part of the core unit. From a mechanical standpoint, if the larger components aren't part of the core unit, there needs to be some sort of universal attachment system to make it easy to connect them. If they are part of the core unit, the challenge becomes finding or making low-cost sensors to keep the core unit from being too pricy (and to maintain profit margins).