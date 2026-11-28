# The Workshop Air Filter Project (w/ Homeassistant)

![Filter unit hanging from the workshop ceiling, controlled by ESPHome and Home Assistant](docs/cover%20makerworld.png)

Air quality and filtering particles and dust from the air is a topic known to everyone in the crafts.

Since my small hobby workshop does not provide the space necessary for a professional air filtration system, I built my own. It uses Ikea Uppatvind HEPA filters, 120mm PC fans, an ESP32 and Homeassistant.

There are several modules to the whole project:

- A Mainboard using an ESP32 (I used the old 38 pin version)
- A Relay Board
- A Push Button Module
- A Sensor Module
- 1-3 Filter Housings which contain the filter and the fans
- 1-3 Filter cable connection Modules

![Mainboard schematic](docs/mainboard_v5_schematic.png)

![Mainboard PCB 3D view](docs/mainboard_v5.png)

![Mainboard PCB layout](docs/mainboard_v5_pcb_layout.png)

For the Mainboard exists a PCB design done in KiCad. It expects an ESP32 38Pin layout, however you can use any other ESP module that has 3V3 and 5V outlets if you modify the PCB design. The sockets connecting the push buttons and sensors are designed to be connected directly to the respective modules. Refer to the schematic for details. My workshop has these wooden beams built into them, so I used those to mount the sensors and the push buttons.

The push buttons will power on the respective filter units without the need to log into your homeassistant dashboard.

The relay modules have to be powered by 5V to function correctly.

![Relay wiring sketch](docs/relay_wiring_sketch.jpg)

The fan mounting grid supports several different fan sizes. It is possible to mount 2x 120mm fans, 1x 200mm fan, or 4x NAS/server fans (2x 78 mm and 2x [x]fans). All mount using M3 or M4 screws, depending on your fans. Make sure to select a length suitable to your fan depth. Space for M3/M4 nuts is incorporated into the model. For my main filter module, I chose heavy duty server 120mm fans that draw 2 amps each but feature unmatched air pressure. I configured my fans to suck the polluted air from around and push it into the filter. This will trap the dust in between the fans and the filter. When the filter is saturated, remove the filter and remove the dust.

Remaining free space on 120mm setups are covered with the included covers, I glued them in place on the final assembly. The filter itself is held in place using 4 corner brackets. The filter housing model itself has to be cut up on most printers, so I included the setup I used with my Core One as dedicated print profile. Simply glue together both halves using superglue and make sure, all seams are positioned correctly.

The filter modules have hooks designed for hanging them from the ceiling. There is an additional model which I did not use in the final build that is designed to mount the fan cable hub PCB and be weaved onto the filter hanging thread. A basic Fan hub PCB is included in the finished PCBs, two other layouts are included with the unfinished PCBs. I ended up not using PCB designs for everything due to time constraints and KiCad learning curves. At some point I just soldered most circuits using 5x7cm prototyping boards, which is also the layout the cover boxes are modeled for. I included the unfinished PCB designs in this post for other makers to make use of them and improve upon my design.

I added the ESPHome configuration in [esphome/esphome.yaml.txt](esphome/esphome.yaml.txt). It currently does not use the sensor measurements to automatically switch on filter units, but it should be possible. You need to collect some measurements first in order to determine, which thresholds are needed at your place.

BOM:

- Ikea Uppatvind Filter: <https://www.ikea.com/de/de/p/uppatvind-partikelfilter-90551498/>
- ESP32-DevKit 38Pin
- 3x 5V Relay Module: <https://www.amazon.de/AZDelivery-1-Relais-KY-019-High-Level-Trigger-Arduino/dp/B07CNR7K9B>
- MQ-2 Sensor Module: <https://www.amazon.de/dp/B0D3PTRP93>
- BME680 Sensor Module
- 5x7 cm Prototype Boards
- 120mm PC Fans (or 200mm or 78mm or other): <https://www.mindfactory.de/product_info.php/Inter-Tech-DFG12038B12DN-120x120x38mm-5500-U-min-47-18-dB-A--schwarz_1428078.html> (those fans draw 2 amps each! for 3 filter units you will thus need a 12V 12A PSU)
- JST-XH Connectors
- Dupont Connectors
- Cables
- 12V 4A DC Power Supply
- DC Jack
- Solder Wire
- Screws
- Soldering Tools
- Crimping Tools
- Wire Cutters

I got a manufactured version of the mainboard PCB from [Aisler](https://aisler.net/) and I am pretty happy with their work.

This is one of my biggest and longest finished projects at this point. It took a lot of time and resources. A lot of planning and re-planning. So if you like this project, please consider leaving boosts and a coffee tip.

## Gallery

<table>
  <tr>
    <td align="center" width="33%"><a href="docs/MOV_4326-ezgif.com-video-to-gif-converter.gif"><img src="docs/MOV_4326-ezgif.com-video-to-gif-converter.gif" width="260" alt="Animation: filter unit hanging from the ceiling while running"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2025-11-12_12-49-38%20(2).jpg"><img src="docs/photo_2025-11-12_12-49-38%20(2).jpg" width="260" alt="Sensor mount with BME680 and MQ-2 sensor modules"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2025-11-12_12-49-38%20(3).jpg"><img src="docs/photo_2025-11-12_12-49-38%20(3).jpg" width="260" alt="Filter unit with two 120mm fans hanging from the ceiling"></a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="docs/photo_2025-11-12_12-49-38.jpg"><img src="docs/photo_2025-11-12_12-49-38.jpg" width="260" alt="Empty printed sensor mount"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2025-11-12_12-49-41.jpg"><img src="docs/photo_2025-11-12_12-49-41.jpg" width="260" alt="Filter unit hanging above the workshop tool wall"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2025-11-12_12-49-46%20(2).jpg"><img src="docs/photo_2025-11-12_12-49-46%20(2).jpg" width="260" alt="Filter unit seen from the HEPA filter side"></a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="docs/photo_2025-11-12_12-49-46%20(3).jpg"><img src="docs/photo_2025-11-12_12-49-46%20(3).jpg" width="260" alt="Filter housing with two fans and the filter cable connection module"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2025-11-12_12-49-46%20(4).jpg"><img src="docs/photo_2025-11-12_12-49-46%20(4).jpg" width="260" alt="Mainboard case connected to the ESP32 prototype on a breadboard"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2025-11-12_12-49-46.jpg"><img src="docs/photo_2025-11-12_12-49-46.jpg" width="260" alt="Filter unit with four server fans"></a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="docs/photo_2025-11-12_12-49-48.jpg"><img src="docs/photo_2025-11-12_12-49-48.jpg" width="260" alt="Relay housing with three relay modules and prototype board"></a></td>
    <td align="center" width="33%"><a href="docs/relay_wiring_sketch.jpg"><img src="docs/relay_wiring_sketch.jpg" width="260" alt="Relay wiring sketch"></a></td>
    <td align="center" width="33%"><a href="docs/DSC_4313.JPG"><img src="docs/DSC_4313.JPG" width="260" alt="MQ-2 sensor module inside the sensor mount"></a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="docs/DSC_4323.JPG"><img src="docs/DSC_4323.JPG" width="260" alt="Illuminated push buttons on the ceiling beam above a filter unit"></a></td>
    <td align="center" width="33%"><a href="docs/DSC_4327.JPG"><img src="docs/DSC_4327.JPG" width="260" alt="Push button mount with button connection board"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2025-11-26_22-14-29.jpg"><img src="docs/photo_2025-11-26_22-14-29.jpg" width="260" alt="Test setup with relays, prototype boards and fans on the desk"></a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="docs/DSC_4498.JPG"><img src="docs/DSC_4498.JPG" width="260" alt="ESP32 on the mainboard PCB inside the mainboard case"></a></td>
    <td></td>
    <td></td>
  </tr>
</table>
