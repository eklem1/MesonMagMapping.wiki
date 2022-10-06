Fall 2022   
Goal: To compare the current magnetic field near where the MSR will be to the previous mapping, and extend the region mapped.

### 2 regions of mapping:
<u>On the MSR base</u>   
- Two configurations with a plywood sheet bolted to the base as a floor to move the fluxgate stand   

<u>On the top of the stairs leading into the blocks towards the beamline</u>   
- Smaller board was used as a base on top of the stairs

### Main equipment:
* Aluminium profile stands + 3D printed fluxgate holder
* Bartington fluxgate Mag690-FL1000 x 4
* One for measurements, 3 placed around the area for background field stability monitoring
* Plywood sheet + cardboard for reference grid and leveling
* Custom DAQ box, 3 ADCMT 7351E digital multimeters, Bartington Magmeter-2
* Laptop with LabVIEW program (written by Takashi)
* Laser leveler (borrowed from Tony Hessels)
* Two standard levels

### Data taking
For each measurement, two sets of data were collected. 
1) The position dependant fluxgate being moved   
For this the fluxgate signal went through the Bartington Magmeter-2 to power the fluxgate as well as read out all the channels. This then output the signal for each of the three compoents which went through a ADCMT 7351E digital multimeter each and into a laptop to be recorded along with the absolute and offset positions through a LabVIEW program written by Takashi.

2) The three static fluxgates montioring the magnetic field over time, placed at 3 corners of the MSR base.   
These were attached to the custom DAQ box for power and data reading. This box was then connected by USB to the same laptop for saving the data.

### Profiles
We used two aluminum profile 'trees' to set the position and height of the measurements. These were put together with brass and a few 403 stainless-steel nuts, screws and t-slots. The two sizes of trees are:
* One 2 m tall (used on base)
* One 1.2 m tall (used on stairs)

| ![1](https://github.com/eklem1/MesonMagMapping/blob/master/Fall_2022/PhotosSept23/build/PXL_20220922_175857057.jpg)        | ![2](https://github.com/eklem1/MesonMagMapping/blob/master/Fall_2022/PhotosSept23/build/PXL_20220922_175906263.jpg) |
| --------------------------------------- | --------------------------------------- |
| ![3](https://github.com/eklem1/MesonMagMapping/blob/master/Fall_2022/PhotosSept23/build/PXL_20220922_175906263.jpg) |                                 |

PXL_20220923_201650609

Before taking either set of measurements, a line was drawn where the laser leveler light hit the aluminum profile so that we could adjust the height of the stand to match this each time it was moved. The laser leveler was placed on top of the blocks near the staircase to do this.

We also had to measure the offsets of the positioning of the stand to the position of the center of the fluxgate. See the details of this for each set of data in the subfiles.


