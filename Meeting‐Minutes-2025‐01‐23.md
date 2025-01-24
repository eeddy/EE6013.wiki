**Narrowing Priorities Based on Stakeholder Meetings**
* Custom Hardware: Not an overwhelming priority.
* Controller Compatibility: Stakeholders don’t care about compatibility with different microcontrollers.
* Output Devices: Four desired outputs:
  * Computer
    * Tablet
    * Hands with coaxial connections
    * Bypasses (transradial and able bodied)

**Minimal Viable Product (MVP)**
  * Hardware:
    * No custom hardware required; make it work with existing systems (e.g., Myo, OyMotion).
    * Both Myo and OyMotion already have C++ libraries, so interfacing with the controller should be straightforward.
  * Software:
    * Develop a lightweight C++ version of LibEMG.
    * Focus on basic features: time-domain processing and simple models (start with LDA).
  * Output:
    * Support two output devices initially:
      * Computer (e.g., start with mouse driver functionality).
      * Physical hand (either a bypass or a prosthetic).

**Meeting Assignments**
* Dee:
  * Prepare a PowerPoint for meeting with Adam (overview, stakeholders, MVP) by next Tuesday.
* Ethan:
  * Draft the overall issue map by next Thursday.
  * Work on the engineering requirements document.
* Amir:
  * Assess viable microcontroller or computer options by next Tuesday.
* Andrew:
  * Follow up with the clinic for clarifications:
    * Confirm what the Coapt device can do (is it just for virtual hand testing and pattern recognition feedback?).
    * Clarify details about the coaxial cable connection.
    * Ask what electrodes they are currently using and whether that would change if patients train at home.

**Looking Ahead**
* Meeting with Adam scheduled for Tuesday (the 28th). Present project progress and informal requirements.
* First development cycle starts next Thursday (the 30th).
