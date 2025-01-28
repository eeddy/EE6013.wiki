Dee gave a presentation on the overview of the system. (Great Job Dee!) [Presentation](https://teams.microsoft.com/l/message/19:c3c5f9b6c5d3431aba83a4ce78c5e205@thread.v2/1738033323972?context=%7B%22contextType%22%3A%22chat%22%7D)

## Discussion with Adam
- Slide 2: We are spoiled at IBME with the clinical people we have. If the goal is truly to develop a product that is accessible to broad range, our clinic isn't necessarily it. The standard is still 0-5V. A big challenge as engineers is developing technologies that are accessible for a broad user-base. Broad survey of clinical people might suggest that some aren't super "tech" savy. How do we make the interface and use of this as fool proof as possible. 
- We should keep in mind what the broader user base is - keep in mind general accessibility without sacrificing performance. 
- Heather: Any of hands in clinic should work for bypass so it should be cross-compatible. 

- Slide 4: All of the components is quite a lot of work. Acquisition hardware alone would be a whole project for one or two people. Or use one of our existing designs. We could use a design for EMG amplfier and use Adams (Canbus based). If we use a version that outputs analog signals its easy enough to integrate with controller. 
- One of the things to think about is power consumption.
- Think about the scalability and breadth of controllers we can run on. 

- Discussion about microcontrollers --> All have quite high power consumption. I don't necessarily think that matters at this point, though. Might want to think about pros and cons. Just for inference we might not need massive amounts of RAM. 
- Evan - STM32 inference is only a couple ms for inference. 
- Adam - Running LDA with 16 MhZ with RAM size that wasn't even 512K ram. No training was done on this, just the weights were downloaded to the machine. 
- To replicate COAPT - we would do training on the device. That presents additional challenges. Probably not necessary for this. Maybe we start there - use something in the middle, reasonably available, like a raspberry pi, readily available, and will give flexibility to train on device if you want to do that and decide to scale one way or another later on. Already 3 weeks into term. This will probably be first iteration of project with many more to come.
- Figure out focus, maybe its just to get something working on embedded system.

- Output devices: Not sure if everything is 0-5V. Is Taska the same as Ottobock hand? If you look at Taska hand, it might not be able to switch hand grasps, long open might switch, depending on thumb, etc. 
- If 0 to 5 v is still the standard you can probably access most devices on market to generate 0-5v open and 0-5v close. If there is a hand that allows digital control is that open source so that you can gain access to know how to do that?

- Output Devices: To also do tablet/computer route, there will have to be a software interface for that. Is that something you want to become part of project? That is significant amount of extra work. Probably use a UART communication channel and have all flexibility. 
- Experience with COAPT might be completely different than their use with this system. 
- Are users are adapting to coapt or to the system?
- The clinic is probably motivated to get people to adopt myoelectric control generally. Give them a system they can go home practice with and maybe they will "buy in" to it. 

- Adam: Has EMG electrode amplifier designs: (1) that puts out analog system, (2) canbus based one, which has steeper learning curve. 
- Evan: If we could make an electrode unit, and rlease that. And make a microcontroller that accepts them on an I2C bus. Two channels on one PCB. 
- Adam: Canbus is the same size as ottobock electrode. Instrumentation amp, microcontroller, and canbus. 
- Controller could have an interface board. A cuff that has stainless steel electrodes with snap leads on the back, snap on to pairs you want, and feed those into electrode channels. Up to 8 electrdoe channels. Hardware could be local to each electrode. Analog one might have been two channels per PCB board. 
- There are downsides to moving instrumentation away from channels 
- I2C doesn't like long distances (inches, maybe feet) which is why they went with CanBus.
- We probably can't release the CanBus design to community.
- Start with analog input and use the analog version of the electrodes we have. You can buy a version off sparkfun, buy off-the-shelf EMG electrode. 

- Relatively steep learning curve interfacing something like Myo (potentially).