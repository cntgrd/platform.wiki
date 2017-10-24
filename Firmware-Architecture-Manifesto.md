# Outline
# Architecture
 1. How the firmware intends to connect to the internet(http://blog.lxx1.com/2525)
 2. Communicate with the back end(https://openweathermap.org/api). We are going to use both weather information from national weather service and our weather station.

 3. Relay data to the mobile app
# Programming Language / Framework / Libraries
 1. Swift
 2. TBD(https://developer.apple.com/library/content/documentation/MacOSX/Conceptual/BPFrameworks/Frameworks.html)
 3. SwiftyGPIO(https://github.com/uraimo/SwiftyGPIO)
# Handling the asynchronous environment of the hardware
 (https://www.twilio.com/blog/2017/03/promises-in-swift-writing-cleaner-asynchronous-code-using-promisekit.html)
# A battle plan for making the code platform-independent to allow for testing on Travis(https://travis-ci.org/), on x86 platforms, and on ARM platforms(Dependency Injection & Protocol)



