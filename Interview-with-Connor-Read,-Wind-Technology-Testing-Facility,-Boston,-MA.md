Summary of a Visit of the [WTTC](https://www.masscec.com/masscec-focus/offshore-wind/wind-technology-testing-center-wttc) and Interviews with Technician, Connor Read:

Interviewed by: Ada Aster, Gabriel Perez, and Elijah Sleasman
Date: 21 February 2025

**Confidentiality**
* Statistics, appearance, design, and any other attributes of wind turbine blades (sent in by clients) are confidential. General details about the test facility and methods are okay to discuss and present. 
Methods

**Testing Methods**
* Generally, operation involves attaching strain gauges and accelerometers to the blade as well as stress and force sensors in the actuators to measure basic parameters during testing that can be passed to software for processing. Frequency analysis, break detection, fatigue analysis, limiters, etc.
  * Some Tests include horizontal, vertical, and biaxial dynamic testing, static deflection testing, and ultimate strength testing. Results are often inspected visually from the outside and inside.
* Number of Sensors
  * around 4 per span (leading edge, trailing edge, spar caps (high pressure, low pressure))
  * May end up as 6 per span if there are 2 webs
  * One directional stress (along fibers, down the blade)
  * Spans every 1-2 meters, up to ~300 strain sensors
  * "Rosettes on the panels"
* Sensor resolution ~1um/m or less
* Ideal precision of strain gauge reading would be about 0.5 microstrain (#)
* Samples are taken as 2/s or 100/s
* Calibration: Get a 0 (just weight of the blade), **and a known load**
* Sensors connect directly to panels via analog connection with 2 "normal wires" 
  * Panel uses "db cable" (like VGA) which connects to central with serial
  * Cable also supplies power
* Blade weight is seen as ~60 tons for blades exceeding 100m. Weight is something to consider, but not to be too worried about (sensors will likely be much lighter than worth consideration).
* During testing, the maximum strain gauge reading observed was about 4500 microstrain for a static test.
* Most tests will have strain gauge readings peak at about 3500 microstrain

**Damage**
* Most damage and failure is seen in the first 1/3 of the blade
* Damage is almost always seen as breakages along the seamlines where the halves and web are bonded, or in ply drop zones. Almost never in webs.
* All equipment attached to the blades must be bonded with adhesive. Any holes or attach points other than adhesive would be a serious blade failure risk.

**Other Comments**
* Technician’s impression is that adding embedded sensors to turbines in the field would be very useful. Most systems are inspected visually by robots, drones, or in person technicians, all of which is expensive. Issues are not often spotted until they are serious (can see cracks in/though paint). Very little data driven reference for conditions.
Off the shelf systems capable of attaching sensors to software are very expensive. Custom PCB for cheaper intermediary processing is desired if such a system is used.

(#) denotes information received at a later date through further communication via email