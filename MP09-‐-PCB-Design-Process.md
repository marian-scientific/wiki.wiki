One needs to install KiCAD. This document was written when using KiCAD 9.0. A useful tool set is provided by Marian Scientific, so it’s prudent to install the Marian Scientific Template for KiCAD. 

To install the template, go to this link: https://github.com/marian-scientific/project_templates

You can click the green “code” icon and download the zip file. Unzip it and put the folder labeled “MARIAN_SCIENTIFIC_PCB_TEMPLATE” into the templates folder.


Navigate to the templates folder with this directory path:
C:\Users\YourUsername\Documents\KiCad\9.0\templates


Place the “MARIAN_SCIENTIFIC_PCB_TEMPLATE” folder into the templates. 


Start up KiCAD. 

Click ‘file’ then select “New Project from Template…”.

The project template selector window should appear, and you should navigate to the “User Templates” and select “MARIAN SCIENTIFIC STANDARD TEMPLATE”. Select OK. 


What should be seen on the Left side are the project files. The Schematic Editor and the PCB Editor should be visible. Select the Schematic Editor and then build your circuit. Make sure to save often because the program can crash. 


This Standard of work is not intended to demonstrate how to construct a circuit. So the Reader is expected to have some experience with that. But here are some tips.

Footprints are what KiCAD uses to envision the electric components and places that on the PCB. The PCB editor will utilize the footprints of the electric components. So selecting the footprints for each electrical component is paramount for the design.

When designing the circuit, one may not pay attention to the importance of the footprint for the devices used in the circuit design. But it is important to mind these things. Devices like Resistors and capacitors, conn_01, screw_terminal s, and diodes may not need to be concerned with the footprints when initially making the circuit. Once the design is finished, the designer needs to select the ‘Assign Footprint” label which is located at the top bar (in the schematic editor).

Once activated, the “Assign Footprints” window appears. There are three major Columns a designer will use to navigate. 

We have the “Footprint Libraries” on the Left side, “Symbol : Footprint Assignments” in the middle (this takes up most of the window), and “Filtered Footprints” on the right side. 

The Footprint Libraries can be thought of as a collection of categories. Each category is proliferated with lots of footprints. You can see the footprints in the right side column. If you select a category, you will see the Filtered Footprints column populated. 

Pay attention to the middle ‘wide’ column. Within this wide column are 4 columns which contain information about all of the components inside the schematic. The leftmost column simply numbers the components. The second column from the left describes the components, it could be a capacitor (C1), a resistor (R1), a diode (D1), a chip (U1), or a connector (J1) among others. The third column from the left yields more detail about the components. It lists the value of the components or other details like a description of the diode or a description of the U1 chip. 

The final column describes which footprint each component will use. It’s prudent to make sure every component has an assigned footprint before the designer proceeds to the PCB editor.

TIPS:

	Capacitor_SMD is a category that contains footprints that describes mounted capacitors to a PCB. When one learns about circuits and circuit design, capacitors and resistors are typically inserted in a solderless breadboard. Such capacitors and resistors are described as THT. This is in contrast to SMD (or SMT). 
	
	SMD means Surface Mounted Device (SMT means Surface Mounted Technology). This means that these capacitors are designed to be placed on a PCB in a compact form. 

	THT means Through Hole Technology. This basically means the typical resistors and capacitors that you have used before on solderless breadboards. 

	There are many SMDs and they all have different measurements or other kinds of characteristics. The designer typically chooses the footprints that are in inventory or are obtainable within the parameters of the project. 

	Typically it’s recommended (at least for now) to choose the Capacitor_SMD:C_1206_3216Metric_Pad1.33x1.80mm_HandSolder footprint. There are retailers that sell capacitors that fit this size. 


	The 1206 size is good because it’s large enough to be hand soldered to the PCB. 

	If one has question on which footprints to use, one should use gemini or other AI software like grok or clyde. This will speed up the search process. 

	One can ask gemini on how to install the Package_DIP category of footprints to be able to use 7400 series chips in one’s designs. 



When all of the components have been assigned a reasonable footprint, press “Apply, Save Schematic & Continue” at the bottom right and then press “OK”.



When all that is done, navigate to the top bar and the right most icon is the ‘Switch to PCB Editor’ icon. Select that.


So if you have installed the Marian Scientific Template, you should see the basic template for your PCB design. What you see before you is the blank board. The red surface on the board acts as the ground copper. Your ground nodes will be connected to this copper. This blank board has 4 holes that serve as mounts for external use, such as 3D printed encasements. 

The size of the Board should say 87x50mm which means 87mm by 50mm. The mount size should say 76x39mm. This means that the center of the holes are a distance of 76mm long and 39mm wide. 

There’s an icon at the top that says update from schematic, press that. A window should pop up and tell you if there are any errors or warnings. If there are, you should fix them in the schematic before working on the PCB design. If everything is working, then click ‘Update PCB’. Then click ‘Close’

All of the footprints should be organized neatly and right next to eachother. Place them outside the blank board. 

There’s an art to the organization of the components. And that is left up to the designer. It’s good practice to organize your components so that the size of the board is as small as you can make it. If you are going to hand solder the board you need to make sure that you have enough room to work with. 

If you are going to make the board by hand for rapid prototyping purposes, then you should only use the front copper. 

To move the components:
So there’s a vertical bar towards the right side of the window. At the top is the Select item(s) icon, which should be selected by default. With this selected, you can move the components around the board. Place the components in a strategic location that suits the design. When you have a single component selected, you can press ‘E’ and you will get a window that shows more details about the component. One of those details are the specific location of the component. So you can fine tune the location and it’s recommended that you have increments of 0.5 mm. 

When they are placed, note that the contact nodes have lines that are pointing towards their connections as stated in the schematic. It’s obeying the schematic design. The designer is expected to lay down traces to connect these nodes.

How to select the layers:
at the right, there’s a column of information. On ‘Appearance’, select the Layers tab and make sure the ‘F.Cu’ is selected. This means that you are editing on the front copper side of the PCB. It is in red. The Blue is right below it called ‘B.Cu’. This is the back copper. 

After the components are place and you are satisfied with their locations, then you can start to connect the nodes together. One needs to be strategic when placing the traces. The traces are the ones that connect the nodes. 

There’s a vertical bar on the right side that lies before the ‘Appearance’ column. The fourth icon from the top is the Route Single Track icon. You can select this before laying down the traces or simply press ‘X’. 

On the front copper layer (or the back layer) the designer is not allowed to cross the traces. In a situation where the real estate of the board can’t accommodate more traces on the front copper, then the designer should use the back copper layer. 

Sometimes it’s required to transition from the front copper layer to the rear layer. In such circumstances, you need to connect a front trace and a rear trace with a via. Place your initial trace (front or back), then the sixth icon from the top on the vertical bar should be the via option. Alternatively you can use the short cut: ctrl+shift+X. Place your via, then switch to the other layer and proceed with the connection.


Here Are Commonly Used Footprints for convenience:

Capacitors:
	Capacitor_SMD:C_1206_3216Metric_Pad1.33x1.80mm_HandSolder

	Capacitor_SMD:C_1210_3225Metric_Pad1.33x2.70mm_HandSolder

	Capacitor_THT:C_Disc_D6.0mm_W2.5mm_P5.00mm

	Capacitor_THT:CP_Radial_D13.0mm_P5.00mm

	Capacitor_THT:CP_Radial_D5.0mm_P2.50mm





Resistors:
	Resistor_THT:R_Axial_DINO207_L6.3mm_D2.5mm_P7.62mm_Horizontal

LEDs:
	LED_THT:LED_D5.0mm

	LED_SMD:LED_1206_3216Metric_PAD1.42x1.75mm_HandSolder

Diodes:
	Diode_THT:D_DO-15_P12.70mm_Horizontal

Connectors:
	Connector_PinHeader_2.54mm:PinHeader_1x05_P2.54mm_Vertical

Screw Terminal:
	TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-2-5.08_1x02_P5.08mm_Horizontal

7400 series:
	Package_DIP:CERDIP-14_W7.62mm_SideBrazed_LongPads_Socket (this is for 74LS00)
MAX7219:
	Package_DIP:CERDIP-24_W7.62mm_SideBrazed_LongPads_Socket

Seven Segment Displays: Display_7Segment
	Display_7Segment:7SegmentLED_LTS6760_LTS6780

Power Transistors: (2SD1047)
	Package_TO_SOT_THT:TO-3PB-3_Vertical

Voltage Regulator: (L7805)
	Package_TO_SOT_THT:TO-218-3_Vertical

Barrel Jack:
	Connector_BarrelJack:BarrelJAck_Horizontal

USBC Plug USB2.0: (USB_C_Plug_USB2.0)
	Connector_USB:USB_C_Receptacle_GCT_USB4125-xx-x_6P_TopMnt_Horizontal

CH224K:
	Package_SO:SSOP-10-1EP_3.9x4.9mm_P1mm_EP2.1x3.3mm
