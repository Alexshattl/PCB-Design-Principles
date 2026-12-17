# **PCB Design Principles** 

A Printed Circuit Board (PCB) is a multilayer "sandwich" consisting of conductive copper layers and insulating dielectric materials. **The main difference between these components lies in their function (conducting current vs. providing insulation) and their position in the board's structure.** 

Here is a detailed breakdown of each part: 



<!-- Start of picture text -->
Prepreg<br>Top Layer Core<br>Midlayer 1 → Prepreg<br>Midlayer 2<br>Bottom Layer →<br><!-- End of picture text -->

## **<u>CONDUCTIVE COPPER LAYERS</u>** 

- **Top/Bottom Layers (Outer Layers):** The very top and bottom surfaces of the board. These layers contain the copper pads used for soldering components (SMD and through-hole) and the main signal traces. They are typically covered with a protective solder mask and silkscreen markings. 

- **Midlayer (Internal Signal Layers):** Any conductive copper layer located inside the board between the outer layers. These are primarily used for routing signal traces in complex designs when the top and bottom layers run out of space. 

- **Internal Planes (Continuous Copper Layers):** Solid sheets of copper inside the board rather than individual narrow traces. 

   - **GND (Ground Plane):** A dedicated layer connected to the system ground. It serves as a common return path for current, provides shielding against noise, and significantly reduces electromagnetic interference (EMI). 

   - **3V3 (Power Plane):** A dedicated layer connected to the power supply (in this case, 3.3 Volts). It ensures stable, low-resistance power delivery to components across the entire board. 

## **<u>INSULATING LAYERS (DIELECTRIC MATERIALS)</u>** 

- **Core:** The rigid backbone of the PCB. It is a solid, fully cured sheet of insulating material (usually fiberglass FR-4) that comes factory-laminated with copper foil on one or both sides. It provides the primary mechanical stiffness to the board. 

- **Prepreg (Pre-impregnated):** The "glue" or binding layer. It consists of fiberglass cloth impregnated with an uncured resin. During the manufacturing press cycle under high temperature and pressure, the resin melts, flows, bonds the cores and copper layers together, and then fully cures into a solid insulator. 



<!-- Start of picture text -->
PCB Layer Stackup Total Height (62.853mil)<br>Prepreg (5mil)<br>Top Layer → Core (10mil)<br>(Solder mask MidLayer1 → Prepreg (5.236ml)<br>MidLayer2 → Core (10mil)<br>Copper layer GND (GND) → Prepreg (5mil)<br>MidLayer3→ Core (10mil)<br>Dielectric VCC ([Multiple Nets)) → Prepreg (5mil)<br>MidLayer4<br>Inner Layer Boltom Layer →<br>Bottom Layer<br>6 Layer PCB Stackup<br><!-- End of picture text -->

The power plane in a PCB's inner layer is responsible for delivering a stable voltage to all components. Poor **PCB inner layer power plane design** can lead to voltage drops, noise, and inefficient power distribution. Here are some strategies to optimize power planes: 

## **1. Use Dedicated Power Planes for Different Voltages** 

In designs with multiple voltage levels (e.g., 3.3V and 5V), avoid splitting a single power plane into sections. Instead, dedicate separate inner layers to each voltage. This approach prevents interference between different power domains and ensures cleaner power delivery. 

## **2. Minimize Power Plane Interruptions** 

Cuts or splits in a power plane can disrupt current flow, leading to voltage drops. Keep the plane as continuous as possible. If splits are unavoidable due to design constraints, place decoupling capacitors near the split to maintain voltage stability. A typical decoupling capacitor value for high-frequency noise suppression might be 0.1 μF. 

## **3. Place Power Planes Close to Ground Planes** 

Positioning power and ground planes adjacent to each other creates a natural capacitance between them, which helps filter out high-frequency noise. For instance, in a 4-layer board, placing the ground plane on layer 2 and the power plane on layer 3 minimizes the distance between them, enhancing this effect. 

## **Best Practices for Ground Plane Placement in Inner Layers** 

The ground plane serves as a reference point for signals and a shield against EMI. Proper **ground plane placement inner layer** is essential for maintaining signal integrity and reducing noise. Here are key tips to follow: 

## **1. Dedicate an Entire Layer to Ground** 

In multi-layer PCBs, at least one inner layer should be a solid ground plane without interruptions. This continuous plane provides a low-impedance path for return currents, reducing the risk of ground bounce—a phenomenon where the ground voltage fluctuates due to high-speed switching. 

## **2. Position Ground Planes Near Signal Layers** 

High-speed signal layers should be adjacent to a ground plane to maintain a consistent return path. For example, in a 6-layer stackup, if layers 1 and 6 are signal layers, layers 2 and 5 should ideally be ground planes. This arrangement helps control impedance and reduces crosstalk between traces. 

## **3. Avoid Splitting Ground Planes** 

Splitting a ground plane can create separate ground regions, forcing return currents to take longer paths and increasing noise. If a split is necessary, ensure that return paths are not disrupted by placing vias or stitching capacitors to connect the split regions. 

## **Advanced Techniques for Stackup Optimization in Inner Layers** 

Beyond basic layer arrangement, **stackup optimization inner layer** involves advanced techniques to address specific challenges in high-speed and high-density designs. Let's explore some of these methods. 

## **1. Impedance Control Through Dielectric Thickness** 

The dielectric material between layers affects the impedance of signal traces. For highspeed signals, maintaining a specific impedance (e.g., 50 ohms for single-ended or 100 ohms for differential pairs) is critical. Adjust the thickness of the dielectric between a signal layer and its adjacent ground plane to achieve the desired impedance. For instance, a thinner dielectric (e.g., 5 mils) can lower impedance, while a thicker one (e.g., 10 mils) increases it. 

## **2. Via Design for Inner Layer Connections** 

Vias connect traces between layers, but they can introduce signal reflections if not designed properly. Use microvias or buried vias for inner layer connections to minimize stub effects, especially in high-speed designs. Additionally, place ground vias near signal vias to provide a return path and reduce noise. 

## **3. Thermal Management in Power Planes** 

Power planes can generate heat, especially in high-current applications. To manage this, ensure adequate copper thickness (e.g., 1 oz or 2 oz per square foot) on power planes to handle current without overheating. You can also add thermal vias to dissipate heat to outer layers or heat sinks. 

## **Common Mistakes to Avoid in Inner Layer Stackup Design** 

Even experienced engineers can make mistakes when designing inner layer stackups. Here are some pitfalls to watch out for: 

- **Neglecting Ground Plane Continuity:** Breaks in the ground plane can disrupt return paths, leading to EMI and signal issues. Always prioritize a solid ground plane. 

- **Improper Power Plane Splits:** Splitting power planes without proper decoupling can cause voltage instability. Use capacitors strategically near splits. 

- **Ignoring Layer Symmetry:** An unbalanced stackup can cause warping during manufacturing. Ensure symmetry in layer arrangement and dielectric thickness. 

## **Tools and Resources for Stackup Design** 

Designing an optimized inner layer stackup requires the right tools. Many PCB design software platforms offer stackup editors that allow you to define layer arrangements, materials, and thicknesses. These tools often include impedance calculators to help you achieve the desired values for signal traces. 

Additionally, consult with your PCB manufacturer early in the design process. They can provide guidance on material choices, layer counts, and manufacturing constraints to ensure your stackup is feasible and cost-effective. 

## **<u>WIDTH OF TRACES AND PATHS</u>** 

A trace is not just a wire: it is a strip of copper with resistance, inductance, a current limit and a clearance requirement. Its width is chosen from four independent criteria, and the **most demanding one wins** : 

- **Current capacity:** the copper must not heat up more than an acceptable amount (typically 10–20 °C above ambient). 

- **Voltage drop and losses:** long, thin power traces waste energy and starve the load. 

- **Signal integrity:** fast signals need a controlled impedance, which fixes the width for a given stackup. 

- **Manufacturing and voltage clearance:** the factory has a minimum trace/space, and higher voltages need more spacing. 

## **1. Width for Current Capacity (IPC-2221)** 

The standard IPC-2221 formula relates current to cross-section: I = k · ΔT^0.44 · A^0.725, where I is the current in amps, ΔT is the allowed temperature rise in °C, A is the crosssection in mil² (width × copper thickness) and k = 0.048 for outer layers or 0.024 for inner layers. Inner layers need roughly 2.5 to 3 times more width because the heat cannot escape into the air. Copper thickness is expressed in ounces per square foot: 1 oz ≈ 35 µm, 2 oz ≈ 70 µm. 

Minimum trace width in mm for a 10 °C temperature rise: 

|**Current**|**Outer layer, 1 oz**|**Outer layer, 2 oz**|**Inner layer, 1 oz**|
|---|---|---|---|
|0.5 A|0.12 mm|0.06 mm|0.30 mm|
|1 A|0.30 mm|0.15 mm|0.78 mm|
|2 A|0.78 mm|0.39 mm|2.0 mm|
|3 A|1.4 mm|0.68 mm|3.6 mm|
|5 A|2.8 mm|1.4 mm|7.2 mm|
|10 A|7.2 mm|3.6 mm|18.7 mm|
|15 A|12.6 mm|6.3 mm|32.7 mm|



Practical advice: IPC-2221 is conservative, and the newer IPC-2152 gives more realistic results because it accounts for nearby planes and board thickness. Always add a safety margin of at least 30–50 %, design for the worst-case ambient temperature, and remember that a trace is only as strong as its narrowest point (a neck between two pads, a via, a pour constriction). 

## **2. Width for Voltage Drop** 

One square of 1 oz copper has a resistance of about 0.5 mΩ, regardless of its size. So R ≈ 0.5 mΩ × (length ÷ width). Example: a 100 mm long, 1 mm wide trace is 100 squares, giving 50 mΩ; at 3 A that is a 150 mV drop and 0.45 W of heat. On a 3.3 V rail that is already 4.5 %, 

so such a trace should be wider, shorter or on 2 oz copper. Copper resistance also rises by about 0.4 % per °C. 

## **3. Typical Widths in Practice** 

|**Net type**|**Typical width**|**Comment**|
|---|---|---|
|Digital signals (GPIO, SPI,<br>I²C, UART)|0.15–0.25 mm (6–10 mil)|Use the fab’s comfortable minimum, not the<br>absolute minimum, to improve yield.|
|Analog / sensor signals|0.2–0.3 mm|Wider helps, but keep the node short and away<br>from noise.|
|Low-power rails (up to 500<br>mA)|0.3–0.5 mm|Prefer a plane or pour whenever possible.|
|Medium-power rails (0.5–3<br>A)|0.5–2 mm|Check against the table above and the voltage<br>drop.|
|High current (above 3 A)|Polygon pour or 2 mm<br>and wider|Use 2 oz copper or more, and parallel layers if<br>needed.|
|Controlled impedance (50<br>Ω)|Calculated from the<br>stackup|For example ~0.3–0.4 mm over a 0.2 mm<br>dielectric on FR-4. Use the stackup calculator.|
|Differential pairs (USB 90 Ω,<br>Ethernet 100 Ω)|Calculated, plus a fixed<br>gap|Keep width and gap constant along the whole<br>pair.|



## **4. Rules for Routing Paths** 

- **Avoid 90° corners.** Use 45° bends or smooth arcs. They are better for manufacturing, for current crowding and for high-speed signals. 

- **Change width gradually.** Where a wide trace enters a small pad, taper it, and keep the narrow section as short as possible. 

- **Treat vias as part of the path.** A standard 0.3 mm via carries roughly 1 A. For more current use several vias in parallel, as many as the trace needs, never a single one. 

- **Keep high-speed signals on one layer** over a continuous reference plane. When a layer change is unavoidable, add a ground via right next to the signal via. 

- **Use the 3W rule.** Space parallel signal traces at least 3 times the trace width (centre to centre) to reduce crosstalk. Give clocks and other fast edges even more space. 

- **Route power first,** then sensitive signals, then the rest. Power paths are short and wide by nature, so they should not be squeezed into leftover space. 

## **5. Clearance Between Conductors** 

Spacing grows with voltage. Approximate IPC-2221 values for uncoated outer layers at sea level: 

|**Voltage between conductors**|**Minimum clearance**|
|---|---|
|Up to 30 V|0.1 mm (use 0.15–0.2 mm for margin)|
|31–150 V|0.6 mm|
|151–300 V|1.25 mm|
|301–500 V|2.5 mm|



Mains-powered designs fall under safety standards (such as IEC 62368-1 and IEC 60664-1) that define creepage and clearance by insulation class and pollution degree, usually several millimetres. Always check the applicable standard rather than relying on this table. 

## **<u>COMPONENT PLACEMENT</u>** 

Placement decides about 80 % of the success of a PCB: good routing cannot rescue a bad placement. Follow this order: 

- **1.** Fix connectors, mounting holes, switches, LEDs and anything that touches the enclosure. 

- **2.** Place the main ICs (microcontroller, power stages, transceivers) so that the most connected ones are close together. 

- **3.** Place the supporting parts that must be next to each IC: decoupling capacitors, crystal, feedback dividers, series resistors. 

- **4.** Place the remaining passives, grouped by function, and use short, direct signal flow (input → processing → output). 

General rules: separate the power, analog, digital and RF areas of the board; keep noisy parts (switching converters, motor drivers, relays) away from sensitive ones (ADC inputs, sensors, crystals, antennas); put parts on one side where possible to simplify assembly; keep the component courtyards clear and leave room for rework and probing; align parts in the same orientation to ease soldering and inspection; and keep heat-generating parts spread out. 



<!-- Start of picture text -->
ANTENNAKEEP-OUT<br>ANALOG / SENSORS<br>no copper,traces or parts<br>(quiet zone)<br>RF module<br>ADC sens ref MCU AREA<br>far from switch nodes<br>COMMS PORTS<br>MCU<br>xtal (at the board edge)<br>PHY/XCVR<br>KEEP APART<br>decoupling + crystal touch the MCU<br>protect, filter, then IC<br>POWER ENTRY POWER CONVERTER<br>(noisy zone) PHY/XCVR CAN<br>bulk<br>IC<br>DC fuse TVS cap<br>PHY/XCVR<br>485<br>compact, tight loop<br>protect first, then bulk C<br>Power flows left to right (orange); signals flow to the ports (blue). Noisy parts sit far from quiet ones.<br><!-- End of picture text -->

**_Figure 1._** _Board-level placement zones: keep power, analog, MCU, RF and communication areas apart, and keep noisy parts far from quiet ones._ 

## **1. Microcontrollers** 

- **Position:** near the centre of its functional area and close to the connectors or peripherals it talks to the most, but away from the board edge and from any switching converter, coil or relay. 

- **Decoupling:** one 100 nF ceramic capacitor on every VDD pin, as close as possible (ideally under 3 mm). Place the capacitor between the pin and the via, so the current really flows through the capacitor pads. Add a 4.7–10 µF bulk capacitor per supply rail close to the MCU. 

- **Analog supply (VDDA / VREF):** filter it with a ferrite bead or small resistor plus 1 µF and 100 nF, and keep ADC inputs away from clocks, PWM and fast digital lines. 

- **Crystal and oscillator:** place the crystal within about 5–10 mm of the MCU oscillator pins, with the shortest and most symmetrical traces possible. Put the two load capacitors right next to the crystal, tied to ground with a short path. Keep other signals out from underneath and around it, and give it a clean ground area on the layer below. 

- **Reset and boot pins:** keep the reset trace short, with its capacitor and pull-up near the pin; do not run it next to noisy lines. 

- **Ground:** keep a solid, unbroken ground plane under the MCU. If it has an exposed thermal pad, connect it to the plane with several vias. 

- **Programming and debug:** put the SWD/JTAG header (or a Tag-Connect footprint) on an accessible edge, with test points for key signals. 

- **Wireless modules:** keep the antenna at the board edge with a keep-out area (no copper, traces or components on any layer) as the manufacturer specifies. 



<!-- Start of picture text -->
GOOD BAD<br>100 nF on every VDD pin, right at the pin decoupling cap far from the pin<br>(the cap sits between the pin and the via) (long loop = high inductance)<br>3V3 GND<br>crystal far away,<br>3V3 long traces<br>XTAL GND<br>MCU MCU<br>XTAL<br>crystal < 10 mm<br>load caps beside it<br>solid GND below, GND slot<br>no other signals SPI clock runs<br>under the crystal<br>short traces, solid GND plane slotted GND plane under the MCU<br>unbroken under the MCU return current has to detour<br><!-- End of picture text -->

**_Figure 2._** _Microcontroller placement: decoupling capacitors and crystal right at the pins (left) compared with the common mistakes (right)._ 

## **2. Capacitors** 

- **Decoupling and bypass:** use a mix of values (for example 100 nF plus 1–10 µF). The smallest value and smallest package go closest to the pin because they have the lowest inductance. Keep traces from pin to capacitor to ground via short and wide, and avoid long stubs. 

- **Bulk capacitors:** place them where power enters the board and near high-current loads (motors, power stages, regulators). 

- **Switching-regulator capacitors:** the input capacitor must sit directly across the VIN and GND pins of the regulator, closer than any other part. The output capacitors follow right after the inductor. 

- **Ceramic capacitors lose capacity under DC bias.** An X5R/X7R rated at 10 V may keep only 30–50 % of its value at 5 V. Choose a voltage rating of at least twice the working voltage, and check the real value in the datasheet curve. 

- **Electrolytic capacitors:** respect polarity and mark it clearly on the silkscreen. Keep them away from heat sources, since their life halves for every 10 °C increase. 

- **Crystal load capacitors:** place them symmetrically next to the crystal as described above. 

- **Safety capacitors (X/Y):** these belong at the mains entry and need the clearances from the safety standard. 

## **3. Resistors** 

- **Pull-up / pull-down resistors:** place them close to the pin they bias. For I²C, a single pair of pull-ups is enough, placed at any convenient point on the bus. 

- **Series termination or damping resistors (22–100 Ω):** place them right at the driver output (within about 10 mm) so they damp reflections along the trace. 

- **Feedback dividers of regulators:** put them very close to the FB pin and keep the feedback node short, away from the inductor and the switch node, because it is a high-impedance, noise-sensitive point. 

- **Current-sense (shunt) resistors:** use a Kelvin (4-wire) connection: two separate thin sense traces taken from the inner edges of the resistor pads, routed as a tight pair to the amplifier, while the power current flows through the wide copper. Never take the sense lines from the main power trace. 

- **Gate resistors:** place them next to the gate of the MOSFET or IGBT. 

- **ADC input filters:** put the RC filter directly at the ADC pin. 

- **Power resistors:** give them copper area for heat dissipation, keep them clear of neighbours and heat-sensitive parts, and derate them (use at no more than 50–60 % of rated power). 

- **Precision resistors:** keep them away from heat sources and use the same orientation for matched pairs. 



<!-- Start of picture text -->
GOOD: Kelvin sense BAD: sense off the power path<br>load current (wide copper) load current (wide copper)<br>wide copper pad SHUNT wide copper pad wide copper pad SHUNT wide copper pad<br>thin sense pair, taken right at the sense taken far from the shunt<br>tight, side by side resistor terminals<br>adds copper and<br>pad voltage drop<br>AMP AMP<br>big loop picks up noise<br><!-- End of picture text -->

**_Figure 3._** _Current-sense shunt: take the sense pair as a Kelvin connection at the resistor terminals (left), not from the power copper (right)._ 

## **4. Coils, Inductors and Ferrite Beads** 

- **Power inductors (buck/boost):** place them immediately next to the switch-node (SW) pin of the regulator. The SW copper must be as short and small as possible, since it carries large voltage swings and radiates noise, but wide enough for the current. 

- **Keep the “hot loop” tiny.** In a buck converter this is input capacitor → high-side switch → low-side switch/diode → back to the input capacitor. Fast current changes 

in a large loop produce voltage spikes and EMI, so place these parts tightly together and close the loop on the same layer, with an unbroken ground plane just below. 

 **Keep sensitive circuits away:** crystals, analog inputs, sensors (especially magnetometers and Hall sensors) and antennas must stay away from inductors. Route no signal traces under or next to an unshielded inductor; prefer shielded inductors in compact designs. 

- **Neighbouring inductors:** orient them at 90° to each other, or space them apart, to reduce magnetic coupling. 

- **Relay and motor coils:** place the flyback diode right at the coil terminals and keep the coil’s switching current away from signal traces. 

- **Common-mode chokes:** place them in series with the differential pair, close to the connector, before the rest of the circuit. 

- **Ferrite beads:** use them to isolate a quiet supply (such as VDDA) from a noisy one. Choose the current rating with margin, because the impedance falls as DC current increases. Place the bead and its capacitor together. 



<!-- Start of picture text -->
keep as small as possible<br>HOT LOOP<br>SW node: short, compact<br>VIN<br>VOUT<br>VIN SW to load<br>BUCK IC<br>no sensitive signals<br>GND GNDFB under or near L<br>GND<br>sense VOUT at Cout<br>FB divider close to the FB pin, R1<br>away from L and the SW node<br>(high-impedance, noise-sensitive)<br>R2<br>Layer 2: unbroken GND plane directly under everything shown<br><!-- End of picture text -->

**_Figure 4._** _Buck converter placement: tiny input-capacitor hot loop, compact switch node, inductor kept clear of sensitive signals, and the feedback divider near the FB pin._ 

## **5. Communication Ports and Connectors** 

General rule: place the connector at the board edge, then add **protection first** (ESD diode or TVS, right next to the connector), then **filtering** (resistors, ferrite bead, common-mode choke), and only then the IC. This way the energy of an electrostatic discharge never travels across the board. 

|**Port**|**Placement and routing**|
|---|---|
|USB|TVS diode next to the connector. 22–33 Ω series resistors if the chip requires them.<br>D+/D− as a 90 Ω differential pair, equal length, over solid ground, with no stubs and<br>minimal vias. Connect the shield to chassis ground (or to ground through a 1 MΩ<br>resistor in parallel with 4.7 nF).|



|**Port**|**Placement and routing**|
|---|---|
|UART / RS-232|Keep traces short. For RS-232 place the level-shifter transceiver close to the<br>connector, with TVS protection, and keep the logic side short.|
|RS-485|Transceiver near the connector; 120 Ω termination only at the two physical ends of<br>the bus; add bias resistors and TVS diodes; route A/B as a tightly coupled pair.|
|CAN|Transceiver near the connector, 120 Ω termination (or split termination with two 60 Ω<br>and a capacitor), common-mode choke and TVS. Route CANH/CANL as a pair.|
|SPI|Keep the bus short and route the clock away from other lines. Add a 22–47 Ω series<br>resistor at the clock source if edges ring. Route chip-select lines separately.|
|I²C|Short bus, pull-ups sized to the bus capacitance (about 4.7 kΩ at 100 kHz, 2.2 kΩ at<br>400 kHz). Keep SDA and SCL together and away from switching nodes. For long runs<br>or many devices, use a bus buffer.|
|Ethernet|Magnetics next to the RJ45, PHY next to the magnetics. Keep the area under the<br>magnetics free of copper (isolation gap) on all layers. 100 Ω differential pairs, equal<br>length, with chassis ground separated from digital ground.|
|SWD / JTAG|Header on an accessible edge. Short traces, with a series resistor (about 33 Ω) near<br>the MCU for the clock line if it is long.|
|RF / antenna|50 Ω controlled-impedance trace, as short as possible, with a pi matching network<br>next to the antenna and a ground-via fence along the trace. Keep the antenna area<br>clear of copper.|





<!-- Start of picture text -->
BOARD EDGE<br>PROTECT first FILTER then the IC<br>2<br>ground vias along the pair<br>USB TVS 22–33 Ω MCU / PHY I<br>conn. I choke TRANSCEIVER<br>D+ / D- routed together, equal length, over solid GND<br>GND / chassis<br>ESD energy goes straight to ground at the connector,<br>it never travels across the board<br>Shield → chassis GND via 1 MΩ I 4.7 nF · keep TVS within a few mm of the connector pins<br><!-- End of picture text -->

**_Figure 5._** _Port protection order: connector, then TVS diode, then filter, then the IC, with differential pairs_ 

_routed together over solid ground._ 

Also remember to label the connectors (pin 1, signal names, polarity) on the silkscreen, and use polarized connectors to prevent wrong insertion. 

## **<u>GOOD TECHNIQUES FOR HIGH-POWER DESIGNS</u>** 

A design is “high power” in practice when it carries more than about 3 A, works above about 48 V, or dissipates more than a few watts. In this range the main problems change: heat, voltage drop, current crowding, fast switching loops, and safety distances become more important than signal routing. 

## **1. Use Thick Copper and Wide Paths** 

- Choose **2 oz or 3 oz copper** (or more) for the outer layers, and for inner layers carrying current. Remember the trade-off: heavier copper needs larger minimum trace/space and costs more, so check the fabricator’s capabilities. 

- Use **polygon pours** instead of narrow traces. Keep pours wide and short, with the minimum possible number of narrow necks. 

- **Put the same net on several layers** and join the layers with many vias to share the current and reduce resistance. 

- For very high currents consider **busbars** , copper inlays, or wire/terminal connections instead of relying only on the PCB copper. 

## **2. Vias Under Current** 

- Use **via arrays** with many vias in parallel (more than you think you need), and larger drills (0.4–0.6 mm), as each via carries only about 1–2 A. 

- Place vias spread out across the width of the track, not in a single line that makes a slot in the copper. 

- For high-power pads, **connect directly** to the pour or use wide thermal-relief spokes: standard thin spokes limit the current and add heat. Use thermal reliefs only where hand soldering is needed. 

## **3. Keep the High-Frequency Switching Loops Small** 

- Place the **input capacitor, power switches and diode/synchronous switch** as one compact block. Loop inductance multiplies the current change speed (V = L · di/dt) and creates spikes that can destroy transistors. 

- Put an **unbroken ground plane directly under** the power loop (layer 2). The return current flows right below the forward current and the loop area becomes very small. 

- Place a **gate driver** next to the transistors and route the gate and its return as a short, tight pair, with a separate Kelvin connection to the source if the package offers it. 

- Add **snubbers or RC damping** across the switch node when needed, placed close to the switch. Keep the switch-node copper area as small as the current allows. 

- Use symmetrical layouts for parallel transistors so they share current and switch together. 

## **4. Grounding Strategy** 

- Separate **power ground (PGND)** from **signal/analog ground (AGND)** and join them at a single point, usually at the ground pin of the converter or at the input capacitor. This prevents the large, noisy currents from lifting the reference of sensitive circuits. 

- Do not cut the ground plane under fast signals. Keep return paths short and continuous. 

- Take current-sense and feedback lines as **Kelvin connections** directly at the resistor or load, not from the heavy current path. 

## **5. Thermal Management** 

- **Copper is a heatsink.** Provide generous copper area around power components such as regulators, MOSFETs and diodes, on both sides of the board, linked with thermal vias. 

- Under exposed pads place an **array of thermal vias** (about 0.3 mm drill at 1.0–1.2 mm pitch). Request filled or tented vias, or place them next to the pad, to prevent solder wicking away from the joint during reflow. 

- **Spread heat sources apart** instead of grouping them, and place them in the airflow path. Keep heat-sensitive parts such as electrolytic capacitors, crystals, precision references and temperature sensors away from them. 

- Use **external heatsinks, thermal pads or metal-core (aluminium) PCBs** for very high dissipation. Design the mounting holes and keep-outs for the heatsink from the start. 

- Design for a temperature rise of 10–20 °C on the copper, keep the board well below the laminate’s glass-transition temperature (Tg, typically 130–170 °C), and derate components at high ambient temperature. 



<!-- Start of picture text -->
TOP VIEW SIDE VIEW<br>heat generated<br>large copper pour spreads the heat<br>POWER PACKAGE power component<br>top copper<br>FR-4<br>GND plane<br>K<br>exposed pad<br>thermal-via array under the pad<br>0.3 mm drill, ~1.0–1.2 mm pitch heatsink / airflow / bottom copper<br>(filled or tented to stop solder wicking) vias carry heat to the other layers,<br>where copper and air remove it<br><!-- End of picture text -->

**_Figure 6._** _Thermal vias under an exposed pad, with a large copper pour, carry heat from the component to the other layers and the heatsink._ 

## **6. High Voltage and Safety** 

- Respect the **clearance and creepage** distances for the working voltage (see the clearance table above and the applicable safety standard). 

- Increase creepage across the board with **milled slots** between high-voltage and low-voltage areas, and consider conformal coating. 

- Keep the **isolation barrier** clear: no copper, traces or components crossing it, other than the isolating device. 

- Mark the high-voltage areas with silkscreen warnings and keep test points safely accessible. 

## **7. Protection and Power Entry** 

- At the power input, place in order: connector, **fuse** , **TVS diode** , reverse-polarity protection (a P-channel MOSFET has a much lower loss than a diode), inrush limiter, and bulk capacitance. 

- Choose connectors, terminals and wires rated well above the current (derate by 20– 30 %), and use through-hole or press-fit terminals with generous pads for heavy currents. 

- Add an **input filter** (LC or common-mode choke) and keep the noisy converter away from the connectors to meet EMI limits. 

- **Follow the layout recommendation** in the power IC datasheet and reference design: it is usually tested and already optimised for loop area, thermal behaviour and EMI. 

## **High-Power Layout Checklist** 

||**Check**|
|---|---|
|☐|Trace widths calculated for current and temperature rise, with 30–50 % margin.|
|☐|Voltage drop on every power path is acceptable.|
|☐|No narrow necks in pours, between pads, or at vias.|
|☐|Via arrays used on every high-current layer change.|
|☐|Switching loop (input capacitor, switches, inductor) is small, with a solid ground plane below.|
|☐|PGND and AGND joined at a single point; Kelvin sensing used.|
|☐|Thermal vias under exposed pads and enough copper area for heat spreading.|
|☐|Heat-sensitive parts kept away from heat sources.|
|☐|Clearance and creepage meet the voltage and safety standard.|
|☐|Fuse, TVS, reverse-polarity and inrush protection at the power input.|
|☐|Connectors and wires rated for the current with margin.|
|☐|Datasheet layout recommendations followed.|



## **<u>PCB DESIGN PROCESS AND LAYOUT BEST PRACTICES</u>** 

The previous sections explain what a good board looks like. This section explains the order of work and the habits that keep a layout clean from the schematic to the final checks. 

## **1. Prepare the Schematic First** 

- Make the schematic correct, neat and well documented: signals flow from inputs on the left to outputs on the right, each circuit area is grouped, and electrically important parts are highlighted. 

- Arrange the symbols in the same relative layout the final components will have, and draw each bypass capacitor next to the part it serves. 

- Add notes for anything the layout must respect, for example “this pin needs a thermal relief to power ground”, special spacing, or critical components. 

- Mark **high-speed nets, impedance-controlled nets, high-current nets and their voltages** directly on the schematic (see the high-speed section). The PCB designer uses these marks to choose the placement and routing strategy. 

- Validate the bill of materials (BOM) before layout, and ask a second knowledgeable person to review the design. 

Remember that PCB software shows the board looking from the top down through all layers as if they were transparent, so text on the bottom layers is read as a mirror image. 

## **2. The 10 Basic Steps of a Layout** 

- **1.** Set the snap grid, visible grid and default track and pad sizes. 

- **2.** Place the components onto the board based on circuit closeness (use the rats nest, see below). 

- **3.** Divide and place the components into functional circuit groups where possible. 

- **4.** Load all the circuit connections into the net file. 

- **5.** Identify critical tracks such as power and route them first. 

- **6.** Place and route each circuit group separately, then arrange the groups on the board. 

- **7.** Route the remaining signal and power connections between the groups. 

- **8.** Clean up the design. 

- **9.** Run the Design Rule Check (DRC). 

- **10.** Add the specifications: build notes, fabrication notes, date and revision number. 

Practical advice: bring all components onto the screen before placing them, so you can judge whether they fit the required board size and shape. If all positions are fixed first and routing comes later, you can run out of room and move parts many times; if parts are spread too far apart, the board becomes large and full of long tracks and vias. When the board contains identical circuit groups, finish one and copy it. Do not align parts only to 

make the board look tidy: place them so that routing is shortest and most efficient. Symmetry is not an electrical requirement. 

Isolate electrically sensitive circuits into their own groups. Do not mix digital and analog circuits, or high-frequency and high-current circuits with low-frequency and low-current sensitive ones, and keep their grounds separate. 

## **3. Routing Habits** 

- **Keep nets short.** Longer tracks add resistance, capacitance and inductance. Use 45° corners (enable the 45° option in the software) and never use an angle greater than 90°, because the acute corner traps etching fluid. Use rounded corners only for RF, length-equalised or high-voltage nets. 

- **End every trace in the centre of the pad** (enable snap-to-centre). A trace that only touches the pad edge may not be recognised as connected by the net list. Prefer one continuous trace to several segments tacked end to end, which makes later editing (moving a component) harder. 

- **Use the widest trace and spacing possible.** Most manufacturers build 5/5 mil (trace/space) at standard price, so anything 5/5 or larger normally costs no extra; 3/3 mil is often possible without extra cost but check with the fabricator. Finer geometry lowers production yield and raises cost, and the lower limit depends on the “trace/space” capability of the manufacturer. 

- **Neck down only where needed.** Narrowing a trace between two pads and widening it again (“necking”) allows a wide low-impedance track to pass through a tight spot, but never go below the manufacturer’s limit. 

- **Route critical power and ground first,** make the power tracks as wide as possible, and run power and ground tracks close to each other, not in opposite directions around the board. This lowers the inductance of the power system and makes bypassing effective. 

- **Remove dead copper.** During clean-up delete unconnected copper fills, because they only add capacitance and inductance and create opportunities for shorts. 

- **Use a rats nest** (straight lines pad to pad generated from the net list). It lets you see which parts connect to each other without going back to the schematic, and the lines follow each component as you move it. The lines disappear as you route. 

- **Auto-routers and auto-placement** are tools for experts, not for beginners: in unskilled hands they produce a mess. They work well for non-critical low-frequency nets (LED displays, switches, relays), for one repeatable area, or for a single hard connection. Use auto-placement only to spread the components initially. 

## **4. Trace Width: Additional Rules for Current** 

- When running power traces, add **a 2× margin for over-currents** if space is available (this is stronger than the 30–50 % minimum given earlier). 

- A temperature rise of **20 °C is a safe upper limit** for a trace; 10 °C above ambient is very conservative. Copper is commonly ½ oz or 1 oz, and heavy copper up to about 6 oz exists for high-current, high-reliability boards. 

- The temperature along a trace is not uniform: it peaks in the centre of a long trace because the pads dissipate more heat than the trace between them. 

- Units: 1 mil = 0.001 inch = 25.4 µm, and 1 oz copper ≈ 1.39 mil ≈ 35 µm. Always state on the fabrication drawing whether dimensions are metric or imperial. 

## **5. Pads, Holes and Via Pads** 

|**Item**|**Recommendation**|
|---|---|
|Leaded component pads|Round pads, about 70 mil (1.8 mm) diameter for a 35 mil (0.9 mm)<br>hole is common.|
|DIP / IC pads|Oval pads, commonly 60 mil high by 90–100 mil wide. Pin 1 is square<br>with the same dimensions as the others, as a marker.|
|SMD pads|Mostly rectangular. Some SO packages use oval pads with pin 1<br>rectangular. Use the footprints from the library or datasheet.|
|Hole size for through-hole parts|Add 4–5 mil per side to the lead size for proper solder flow, and<br>double-check every hole so that parts actually fit.|
|Via pad size|Typically about 12 mil larger than the finished hole. A pad that is too<br>small lets the hole break out of the pad, and most fabricators reject<br>the job.|
|Hole sizes on the board|Minimise the number of different hole sizes (some manufacturers<br>charge extra above a certain number).|
|Mounting holes|Keep them clear of components and tracks with a keep-out area,<br>leave room for washers and screws, and provide enough holes for<br>heavy components.|
|Teardrops|Smooth the track-to-pad junction, but the guide reports that studies<br>show no gain in robustness or reliability, so they are not necessary.|



## **6. Copper Pours (Polygon Fill)** 

- Place polygon fills **after** all tracks and pads are in place. Solid fills are preferred over hatched (crisscross) fills. 

- High-reliability boards avoid polygon fill because it leaves a small gap between every neighbouring trace and ground. This increases the risk of **conductive anodic filament (CAF)** growth, a dendrite short between conductors. Solder mask does not stop CAF; conformal coating slows it down. 

## **7. Clearances: Environment Matters More Than Voltage** 

- The guide notes that, below about 350 V, a self-initiated arc is almost impossible (Paschen’s law). Spacing tables are therefore really based on **dirt, moisture, corrosion and static discharge** , not on voltage alone. Moisture and dust cause “tracking” (a carbon pre-short), so give as much spacing as possible. 

- Inner-layer clearances depend on voltage, CAF growth and carbon tracking; external surfaces depend more on moisture, corrosion and dust. Altitude matters little: the arc-over voltage changes only a few percent at 3,000 m and about 20 % at 30,000 m. 

A correctly applied **conformal coating** improves the effect of the environment and is common on military boards. 

- For 120 V / 240 V AC mains, follow the legal and UL requirements. As a rule of thumb allow an absolute minimum of **315 mil (8 mm)** between mains tracks, and separate them from signal tracks with a large space or a **routed slot** to stop surface arcing and tracking. 

## **8. Layer Count and Layer Use** 

- **Single-sided boards** cost least. Features can be added with jumpers (bent wire, pre-bent automatic-insertion wire, or silver tracks printed over a dielectric). With SMT parts a double-sided board can be cheaper overall. 

- **Double-sided boards:** route mostly in one direction on one side and at 90° on the other, so a via lets you turn across the board. Component placement and a low via count are critical. Involve the assembler early when parts go on both sides. 

- **Multilayer boards** usually have 4, 6 or 8 layers (up to 32 for very specialised designs). An odd layer count rarely saves money because it costs about the same as the next even number. Typically one layer is a power plane, one is a ground plane and two or more are routing layers at 90° to each other. 

- If power and ground planes are needed because of high frequency, **go from 4 to 6 layers** : six or more layers give three to four routing layers and two to three plane layers. 

- Power layers sit in the middle of the board with ground layers closer to the outside. On a 4-layer board with complex power needs, one layer is ground and the other carries the various power tracks. Ground is the signal return and is more important than a power plane. 

- Plane layers are usually drawn as **negative layers** : the layer starts as solid copper and the tracks you draw remove copper. A plane has clearance holes where through vias pass. 

- Keep planes about **20–40 mil short of the board edge** so a bare FR-4 border remains for final routing. When splitting a plane (for example analog and digital ground), take care not to create a ground loop by accidentally connecting the two halves on the other side of the board. 

## **9. Grounding** 

- Use as much copper as possible for grounds: the more copper in the ground path, the lower the impedance. Always dedicate one of the planes closest to the top layers to ground. 

- **Central (star) grounding:** run separate ground paths for critical parts of the circuit back to the main filter capacitors, so the current and noise of one component do not affect another. 

## **10. Bypass Capacitor Values** 

Every active part that draws significant switching current needs a nearby bypass capacitor, ideally one capacitor per noisy supply pin. Typical values by frequency range: 

|**Value**|**Use**|
|---|---|
|1 µF – 10 µF|Low frequencies.|
|100 nF|General purpose, mid frequencies.|
|1 nF – 10 nF|Higher frequencies.|



Two or three different values in parallel suppress different frequencies of the power line. Use low-ESR capacitors on critical designs such as switch-mode supplies. Large designs can have hundreds of bypass capacitors. When there is no room next to a dense BGA, mount the capacitors on the **back side of the board directly under the device power pins** . 

## **11. Silkscreen, Solder Mask, Mechanical and Keep-Out Layers** 

|**Layer**|**Recommendations**|
|---|---|
|Silkscreen|Draw a component outline at its true size on a separate layer so you can see<br>how close parts can be. Mark polarity and pin 1. The silkscreen is the least<br>accurately aligned layer, so never rely on it for position. Keep it off bare pads.<br>Minimum text line width is typically 10 mil. Print only designators (C1, R1),<br>not values.|
|Solder mask|A thin epoxy coating that covers tracks and surrounds pads to prevent solder<br>bridging, essential for fine-pitch SMD. Mask openings are usually 2–4 mil<br>larger than the pad; too large and mask slivers between pads expose the<br>traces. Photo-imageable (LPI) mask has better resolution than silkscreened<br>mask, and ink-jet application is becoming common. Standard colour is<br>semi-gloss green. Small vias can be covered (“tented”) or filled with mask.|
|Mechanical layer|Board outline and manufacturing notes, tolerances and dimensions for the<br>fabricator.|
|Keep-out layer|Areas where tracks or components are not allowed, for example around<br>mounting holes or high-voltage parts.|
|Layer alignment|Every layer (track, plane, silkscreen, mask, drill) has an alignment tolerance.<br>Do not design with tolerances finer than the manufacturer can achieve, and<br>ask what tolerance you are paying for.|



## **12. Checks Before Release** 

- **Design Rule Check (DRC):** essential for professional work. It checks that every trace matches the schematic net list, copper clearances, minimum and maximum hole sizes, track and via widths, thermal relief sizes and shorts. Run a full DRC at the end, and use “as you work” checking if the software has it. Many fabricators publish their design rules online. 

- **Forward and back annotation:** schematic changes must be forward-annotated into the PCB through the net list; changes to designators or pin numbers on the PCB are back-annotated into the schematic. 

- **Manual net check:** without DRC or a reviewer, print the schematic and highlight each net as you verify it on the board; at the end no connection should remain unhighlighted. 

- Check physical distances between components, and watch for exposed metal that could touch another part or an exposed track through bending or thermal growth. 

- Add the build notes, fabrication notes, date and revision number, and a readable date code, UL marking and part number on an outer copper layer (give instructions if you do not want the manufacturer’s logo or test stamp). 

## **<u>DESIGN FOR MANUFACTURING AND ASSEMBLY</u>** 

A board that works on the screen must also be easy to fabricate and assemble. Review the design for manufacturability (DFM) and assembly (DFA) before committing to production, and talk to the fabricator and the assembler during layout. 

## **1. Standards** 

- **IPC-2221:** generic standard on printed board design (source of the trace-width and clearance tables). 

- **IPC-6011 / IPC-6012:** generic and rigid-board performance and qualification specifications. **IPC-A-600H:** acceptability of printed circuit boards. 

- IPC performance classes: **Class 1** general electronics, **Class 2** dedicated-service electronics, **Class 3** high-reliability electronics. State the class in the fabrication notes. 

## **2. Base Material (FR-4)** 

Standard boards are woven epoxy glass (FR-4), commonly 0.059–0.062 in (about 1.6 mm) thick; other common thicknesses are 31, 40 and 93 mil. Glass has a dielectric constant of about 6 and resin about 3, so FR-4 ranges from under 4 to almost 5 depending on the glass/resin ratio. Typical properties (they vary by manufacturer, so ask for exact figures): 

|**Property**|**Typical value**|
|---|---|
|Dielectric constant (Dk)|3.9 to 4.8|
|Dielectric breakdown|39 kV/mm|
|Water absorption|< 1.3 %|
|Dissipation factor (Df)|0.022|
|Thermal expansion|16–19 ppm/°C|



Other materials (polyimide, flex, Teflon/PTFE, Rogers) are used for special requirements. Cheaper materials such as phenolic and CEM-1 are hobby or low-cost consumer grades and are **not suitable for plated through holes** . 

## **3. Surface Finishes** 

|**Finish**|**Notes**|
|---|---|
|Tin-lead (basic)|Very low-cost boards without solder mask. Beware of shorts between<br>tracks.|
|SMOBC + HAL|Solder mask over bare copper with a hot-air-levelled lead or lead-free<br>solder finish on pads and vias. Standard professional finish; helps most<br>SMD parts sit flat.|
|ENIG|Electroless nickel immersion gold: extremely flat, used for large or critical<br>SMD parts and dense fine-pitch devices.|
|Immersion tin and others|Also available; choose according to the assembly process.|
|Peelable mask|Temporary masking of areas during assembly or conformal coating.|



## **4. Soldering and Assembly Considerations** 

- **Hand soldering:** prototypes and small runs. Leave access for the iron tip and use thermal relief on pads. 

- **Wave soldering:** the board passes over a molten solder bath, so a tough solder mask is essential. Keep small parts out of the **wave shadow** of larger parts, because the board moves in one direction and solder is lacking behind tall components. SMD parts are glued to the board before the wave. 

- **IR / reflow soldering:** the newest and best method for SMD. Solder paste is stencilled on the pads, parts are placed by pick-and-place, and the whole board passes through an oven. 

- **Thermal relief:** a pad solidly connected to a large copper area loses heat into it while soldering, which encourages dry joints. Connect it with several (usually 4) narrow spokes. (For high-current pads the high-power section explains when to connect directly instead.) 

- Place all SMD parts on the same side where possible, and through-hole parts on the top, to reduce assembly steps. Orient similar components in the same direction. 

## **5. Panelization, Fiducials and Tooling** 

|**Item**|**Recommendation**|
|---|---|
|Panel (array)|Small boards for pick-and-place are made as many copies on one panel,<br>joined by breakaway tabs (about 75 mil long, with drilled holes) or by V-<br>groove scoring. Ask the assembler for the best panel size.|
|Global fiducials|At least 3 per panel (for example bottom-left, bottom-right and top-left), at<br>least 5 mm from the board edge. Circular copper pad, 1.5 mm diameter, no<br>solder mask (mask pulled back at least 3 mm), bare surface finish. Never<br>use silkscreen as a fiducial.|
|Local fiducials|Two in opposite corners next to each large fine-pitch part such as a BGA.|
|Tooling strips and holes|Blank strips around the panel with tooling holes (standard 2.4 mm and 3.2<br>mm) and fiducials. Four holes per panel, one per corner, with one offset so<br>the board cannot be loaded the wrong way. Strips are removed after<br>assembly.|





<!-- Start of picture text -->
O PRODUCTION PANEL (ARRAY)<br>+ +<br>BGA<br>+<br>global fiducials: at least 3, ∅ 1.5 mm, mask pulled back ≥ 3 mm, ≥ 5 mm from the edge<br>two local fiducials in opposite corners next to each large fine-pitch part (BGA)<br>tooling holes (2.4 or 3.2 mm), one in each corner, one offset so the panel cannot be loaded backwards<br>breakaway tab (~75 mil) - - - V-groove scoring<br><!-- End of picture text -->

**_Figure 7._** _Production panel: global and local fiducials, tooling holes, breakaway tabs and V-groove lines._ 

## **6. Electrical Test and Submitting the Design** 

- Boards are tested for continuity and shorts against the design data with a **flyingprobe tester** (or a bed-of-nails for large orders). Electrical test is required for multilayer boards, because errors on inner layers are very hard to fix. 

- Send the design in a standard format such as **Gerber X2** (or extended Gerber), which all major fabricators accept. Also give the manufacturer the information needed for a quote: 

   - A board number with revision, the quantity and the required turn-around (24 hours costs many times more than 2 weeks). 

   - Board thickness (0.031, 0.040, 0.062 or 0.093 in; 0.062 is standard), material (FR-4 is standard), number of layers and final copper weight (1 oz is standard). 

   - Surface finish, solder-mask colour and type, and silkscreen colour (white is standard). 

   - Trace/space of the board, board dimensions, electrical test, and whether boards are supplied panelized or individually routed. 

- Prototype services put as many copies as fit on a standard panel for a fixed price. A one-off tooling charge (photo masks and machine set-up) is usually waived on repeat orders. 

## **7. Via Tolerances and Fabrication Data** 

- Typical tolerances quoted for vias: drill diameter ±3 mil, drill location and registration 1 mil, drill-to-plane clearance 8 mil, solder-mask clearance of the via pad 2.5 mil larger than the pad, anti-pad 16 mil larger than the hole (plane relief 8 mil preferred). Annular rings follow the IPC standard for the class. 

- Provide a **drill file** (tool codes and X-Y coordinates) and a **drill chart** on the fabrication drawing with a separate symbol per hole size and the finished hole sizes with tolerance (typically ±3 mil for plated holes and ±2 mil for non-plated holes). 

- Include via plugging or filling instructions in the Gerber data if required, controlled depth for blind and buried vias, and a note for filled via-in-pad under BGAs. 

## **Fabrication and Documentation Checklist** 

||**Check**|
|---|---|
|☐|Board dimensions marked; hole-to-hole and mounting-hole dimensions measured from the board<br>edge.|
|☐|Test points labelled and connector pins named wherever possible.|
|☐|Legend text aligned in one or two directions only; polarity marked on polarized parts; pin 1 marked on<br>every IC.|
|☐|Every SMD part has solder mask and solder paste defined; through-hole parts have mask openings.|
|☐|Exposed centre pad of QFN ICs has paste in small patches (or a windowpane stencil), plus vias in the<br>pad.|
|☐|Fab notes list IPC class, impedance traces per layer, mask colour and minimum annular ring and drill<br>size.|
|☐|Stack-up drawing shows board thickness, copper weight per layer, insulation material and thickness,<br>and notes for blind/buried vias.|
|☐|Minimum of 3 fiducials; cutouts marked on the outline and fab layers.|
|☐|Drill chart updated; all valid DRC errors cleared; routing is 100 % complete.|
|☐|Gerbers generated and inspected in a viewer (no slivers or hanging nets; mask and paste layers<br>match; spacing between different copper pours is correct).|
|☐|BOM verified with correct part numbers; assembly drawings (top and bottom), fab drawing, drill<br>drawing and schematic PDF created.|
|☐|Final delivery files: Gerbers (copper, mask, paste, silk, assembly), NC drill, pick-and-place, IPC-356<br>netlist, ODB++ if requested.|



## **<u>HIGH-SPEED PCB DESIGN</u>** 

Above a certain speed a trace stops behaving like a simple wire and starts behaving like a transmission line. Reflections, crosstalk, ringing, ground bounce and radiation then decide whether the board works. These problems are decided in the design phase: once the board is built there is little left to improve. High-speed design covers six topics: signal integrity, stackup, EMI, power integrity, special routing and manufacturability. 

## **1. Is It a High-Speed Design?** 

Decide with a two-step process. First find the highest frequency content Fm of the fastest signal. You need only one of these three values, because they are related: **Fm ≈ 0.5 / Tr ≈ 2.5 × DTR** , where Tr is the fastest rise or fall time and DTR is the data rate. Examples: Tr = 100 ps gives Fm = 5 GHz; DTR = 5 Gbps gives Fm = 12.5 GHz. As a rule of thumb, **Fm above 50 MHz means treat the design as high-speed.** 

For a more certain answer, compare the length of each interconnection with the wavelength on the board: λm = v / Fm, where v is the signal speed (about 11.8 in/ns divided by √Ereff; for FR-4 370HR it is about 6.9 in/ns on outer layers (microstrip) and 5.9 in/ns on inner layers (stripline)). **If the length l ≥ λm / 12, treat the interconnection as high-speed.** If the connection leaves the board through a connector and cable, count the whole length. 

|**Fm**|**Minimum λm / 12 (FR-4)**|**Consequence**|
|---|---|---|
|50 MHz|≈ 9.8 in (250 mm)|Low speed if shorter than this (boards smaller<br>than about 8 × 8 in); high-speed for longer nets.|
|100 MHz|≈ 4.9 in (125 mm)|Nets longer than this (boards of about 4 × 5 in or<br>larger) are high-speed.|
|1 GHz or more|≈ 0.5 in (12 mm) or less|Practically every net on any board is high-speed.|



**Design complexity** also demands extra care. Warning signs include: fine-pitch BGAs (0.5 mm or 0.4 mm, more than 250 pins, which need blind and buried vias to fan out); interfaces such as HDMI, DDR3 or Gigabit Ethernet; 100 Ω differential or 50 Ω single-ended impedance control; more than 500 components; component density above about 110 pins or 10 parts per square inch (17 pins or 1.55 parts per cm²); mixed digital, RF and analog circuits; mixed materials; 8 to 12 layers or more; or a layout that takes more than two weeks. 

## **2. Signal Integrity Problems and Their Remedies** 

Signal integrity (SI) is the ability of a signal to travel without distortion. A board with SI problems may work on the bench and fail in volume production, or work in the lab and fail in the field. Faster rise times make every problem worse. 

|**Problem**|**Cause**|**Main remedies**|
|---|---|---|
|Impedance<br>discontinuity and<br>reflection|Vias, branches, stubs, splits in the<br>return plane, source and receiver<br>ends, connector pins. Part of the<br>signal returns to the transmitter.|Keep impedance constant; use series<br>termination near the source; use microvias or<br>HDI; shorten stubs; daisy-chain instead of<br>multi-drop branches; use tightly coupled<br>differential pairs.|
|Ringing, overshoot,<br>undershoot|Reflections when the driver is<br>farther than about a quarter<br>wavelength from the receiver.|Same as above; increases EMI and current<br>flow and lowers performance, so terminate<br>and keep nets short.|
|Crosstalk|Mutual capacitance (electric field)<br>and mutual inductance (magnetic<br>field) between parallel traces; grows<br>with faster edges and with<br>discontinuities.|Increase spacing (coupled energy falls roughly<br>with the square of distance); keep traces<br>close to the ground plane; route on different<br>layers orthogonally; shorten parallel runs; use<br>differential signaling; use a lower-Dk material.|
|Via stub|The unused part of a through via<br>acts as a resonant circuit and<br>strongly attenuates signals near its<br>resonant frequency.|Back-drill, use blind or buried vias or<br>microvias, and route on layers that avoid long<br>stubs.|
|Skew and jitter|Unequal delays between data and<br>clock, or between the two traces of<br>a pair.|Length matching (see below); keep a group of<br>signals on the same layer.|
|Attenuation|Skin-effect resistance and dielectric<br>loss (Df) both rise with frequency,<br>slowing the edges.|Low-loss material, controlled trace geometry,<br>short traces.|
|Ground bounce|Switching currents lift the die<br>ground relative to the PCB ground.|Decoupling to local ground, capacitors close<br>to the pins, series current-limiting resistors,<br>solid ground.|
|Power distribution<br>noise|Finite impedance of power and<br>ground rails and planes.|Power and ground planes close together, low-<br>inductance decoupling at each pin, short-lead<br>packages (see power integrity below).|
|EMI|Radiation grows with frequency<br>(linearly for single-ended and with<br>the square for differential currents)<br>and with faster rise times.|Small current loops, solid reference planes,<br>filtering and shielding (see EMC below).|



## **3. Transmission Lines and Controlled Impedance** 

A PCB transmission line has two conductors: the signal trace and its return path (usually a ground plane), separated by the dielectric. If the geometry and materials are uniform, its characteristic impedance Z0 is the same at every point, and a line terminated with Z0 behaves like an endless line with no reflections. A connection must be treated as a transmission line when the signal travel time is not negligible compared with a quarter of the shortest wavelength (or the rise time). Below roughly 50 MHz (20 Mbps) the travel time is under about 10 % and ordinary circuit analysis is enough. 

|**Structure**|**Description**|
|---|---|
|Microstrip|A trace on an outer layer over one reference plane. Keep it close to the plane<br>and to the top layer to limit vias.|
|Stripline|A trace on an inner layer between two reference planes (for example trace on<br>layer 2, planes on layers 1 and 3). Most radiation stays inside the planes, so it<br>is quieter than microstrip.|
|Coplanar waveguide|Signal and return conductors on the same layer (ground on both sides of the<br>trace), with or without a plane below. Less common.|
|Differential pair|Two coupled traces with a fixed gap, as microstrip or stripline. Needs width W,<br>spacing S, dielectric height H, copper thickness T and Dk.|





<!-- Start of picture text -->
Microstrip Stripline<br>plane 1<br>W<br>W H1<br>T<br>dielectric (εr) H dielectric H2<br>reference plane plane 2<br>trace on an outer layer, one return plane trace between two return planes<br>Coplanar waveguide Differential pair (microstrip)<br>gap W<br>ground ground 十 H<br>signal<br>optional plane below<br>signal with ground on both sides (same layer) two coupled traces, fixed spacing S<br><!-- End of picture text -->

**_Figure 8._** _Cross sections of the common controlled-impedance structures: microstrip, stripline, coplanar_ 

_waveguide and differential pair._ 

The impedance depends on trace width, copper thickness, height above the reference plane and the dielectric constant. Typical targets are **50 Ω single-ended** (also 40, 55, 60 or 75 Ω) and **100, 90 or 85 Ω differential** . A coaxial cable is not a PCB transmission line. 

## **How to Specify and Control Impedance** 

- Read the datasheets of the ICs: they state which signals need controlled impedance, the impedance, spacing rules and the layers to use. Typical interfaces include USB, Ethernet, HDMI, DDR memory, PCIe, LVDS and RF. 

- **Annotate the schematic:** classify nets as differential pairs (100, 90 or 85 Ω) or single-ended nets, name pair nets with a _P and _N suffix, and write any special layout rules in the schematic or in a “read me” file. 

- Two ways to specify control: **controlled dielectric thickness** (the fabricator holds ±10 % on layer thickness; you supply the stackup) or **controlled impedance** (the fabricator adjusts width and space and checks with **TDR test coupons** ). The usual impedance tolerance is ±10 %; some fabricators reach ±5 %. 

- **Make impedance traces recognisable.** Give them a width different from other traces, for example 5.1 mil or 4.9 mil if the 50 Ω trace needs 5 mil, otherwise the fabricator cannot tell which traces to adjust. Mention the impedance traces in the fabrication notes. 

- Keep the trace width not greater than **twice the dielectric thickness** to the nearest reference layer, and the spacing of a differential pair not more than **twice the trace width** (a 4 mil pair should not have more than 8 mil spacing). 

- Provide a complete reference plane: outer-layer impedance traces need a solid plane on the adjacent layer, and inner-layer traces need ground (or unbroken power) above and below. Without an adjacent plane the impedance becomes very high. 

- Use an impedance calculator (field-solver) from your CAD tool or the fabricator, and check the final numbers against the stackup in the fabrication drawing. 

## **4. Differential Pairs and Length Matching** 

- Route the two traces **parallel, symmetrical and with constant spacing,** on the **same layer** , with the same number of vias. Minimise areas where the spacing opens up at pads. 

- **Never place components or vias between the traces of a pair,** even if the routing is symmetrical: they create an impedance discontinuity and EMC problems. 

- Keep the distance between one pair and the next at least **5 times the trace width,** and keep other signals out by at least **30 mil (50 mil for clocks and periodic signals).** 

- Series coupling capacitors must be placed **symmetrically** ; use 0402 (0603 acceptable) and avoid 0805 or larger. 

- Use as few vias as possible; where a pair changes layers, place the vias symmetrically and add **ground transition vias** (preferably between the signal vias) so the return current can change reference plane. 

- Do not route high-speed signals at the edge of a plane or the edge of the board. 



<!-- Start of picture text -->
GOOD BAD<br>caps placed symmetrically<br>via between<br>O<br>80<br>symmetric vias with a ground<br>transition via between them part in the gap<br>constant spacing, parallel, same layer spacing changes, lengths differ<br>nothing between the traces vias and parts break the coupling<br>≥ 5 × W to the next pair neighbours only a few mil away<br>≥ 30 mil to other signals (50 mil for clocks)<br>other signal, kept clear crosstalk: signals run side by side<br><!-- End of picture text -->

**_Figure 9._** _Differential pair routing: keep spacing constant, symmetric, on one layer and clear of other signals._ 

## **Length Matching** 

- Delay is proportional to length when the width, thickness and height are constant. Parallel buses must arrive within the receiver’s setup and hold limits, and the two traces of a pair need a very tight skew. The guide suggests matching a pair to within about 20 % of the signal rise/fall time. 

- Compensate with **serpentines** on the shorter trace, placed **at the source of the mismatch** (at the pads or close to a bend, within about 15 mm). Two bends closer than 15 mm cancel each other and need no compensation. 

- Serpentine geometry: spacing between parallel segments at least **4 × trace width** and each segment about **1.5 × trace width** or longer. Most DRC does not check this because both segments are the same net. 

- When a pair changes layers and has bends, **match each segment individually.** The DRC will not catch this because the total length is equal. Because signal speed differs between layers, keep pairs that need matching on the same layer. 

- A symmetrical break-out of the pair avoids serpentines. Where there is room between pads, a small loop on the shorter trace is preferred over a serpentine. 

- Watch for CAD length-calculation issues: some tools count the track inside a pad, others ignore via length. Make the pad entry equal for both signals. 



<!-- Start of picture text -->
≤ 15 mm<br>segment ≥ 1.5 × W<br>U<br>spacing ≥ 4 × W<br>serpentine on the shorter trace, at a bend the inner trace is shorter<br>right where the mismatch starts<br>Two bends closer than 15 mm cancel each other.<br>When a pair changes layers, match every segment separately: the DRC only checks the total length.<br>Kket   ds es sr   o sed  drs.<br><!-- End of picture text -->

**_Figure 10._** _Length matching: add the serpentine on the shorter trace at the point of mismatch; bends make the inner trace shorter._ 

## **5. Return Paths, Split Planes and Analog / Digital Grounds** 

The return current of a high-speed signal follows the signal path as closely as it can (in the nearest reference plane), whereas power rails and low-speed signals take the shortest path. An incorrect return path is one of the most common causes of noise coupling and EMI, because the area between the forward and return paths behaves like a loop antenna. 

- **Do not route high-speed signals over a split or slot** in the reference plane; route around it, and keep ground at least 3× the trace width on each side of the trace (3W rule). 

- If a signal must cross two reference planes, add a **stitching capacitor (10 nF – 100 nF)** between them, close to the signal path. If both references are ground, a **trace bridge** under the signal is better than a capacitor. If a plane slot is unavoidable, add stitching vias. 

- Avoid power planes as references. If you must, stitching capacitors at the source and the sink let the return current move between ground and power. If source and sink use the same power rail, their bypass capacitors can act as stitching capacitors if they sit close to the signal entry and exit. 

- **Ground vias at both ends:** the return path must be present at the source and the sink. A single ground via on one side forces the return current onto a surface ground trace, to which the calculated impedance does not refer. 

- **Via voids:** vias placed close together cut holes in reference planes and leave hot spots with high current density. Stagger the vias and leave enough copper between them (the guide suggests about 15 mil as a rule of thumb) so the plane can feed through. 



<!-- Start of picture text -->
BAD: crosses a split GOOD: stitching capacitor<br>GND A GND A<br>10-100 nF<br>GND B GND B<br>return current detours around the slot: a short return path next to the trace<br>large loop = antenna, noise, EMI (or route the signal around the split)<br>Layer change: add a ground (stitching) via next to the signal via<br>signal via ground via<br>top: signal layer 1<br>GND plane (L2)<br>GND plane (L5)<br>bottom: signal layer 6<br>return current changes plane here<br><!-- End of picture text -->

**_Figure 11._** _Return paths: do not cross a split; add a stitching capacitor or a ground via at layer changes, and keep analog and digital returns apart._ 

## **Analog and Digital Ground** 

- A single solid ground is usually more reliable than split grounds, provided the placement keeps analog and digital return currents apart. Split grounds are used only in specific cases (for example strong ESD risk). Where they exist, join them at **one point** close to the IC with a ferrite bead or a 0 Ω resistor, route every signal between the two regions **only over that connection point,** and never route a digital signal over the analog ground or the reverse. 

- **Virtual split:** keep one physical ground but divide the board in your mind into an analog side and a digital side. Place components on the right side and never let analog or digital traces cross the imaginary line. 

- Isolate the board ground from the chassis ground at external connectors (USB, RJ45) where needed to prevent noise from the chassis. 

- Use separate analog and digital supplies, even if only a small ferrite bead separates them. Decouple the supply of successive high-frequency amplifier stages, or an oscillation can appear somewhere in the chain. 



<!-- Start of picture text -->
BAD: shared return area GOOD: virtual split<br>DIGITAL IC DIGITAL IC ADC<br>digital return current<br>runs under the ADC<br>digital return analog return<br>stays on its side stays on its side<br>ADC single join point: 0 Ω or ferrite bead<br>analog reference close to the ADC<br>one solid ground plane;<br>the two return currents overlap and<br>no trace cro�ses the line<br>disturb the analog reference<br>digital side analog side<br><!-- End of picture text -->

**_Figure 12._** _Analog and digital grounds: one solid plane with a virtual split and a single join point close to the converter._ 

## **6. Stackup and Materials for High Speed** 

## **Stackup rules** 

- For high-speed boards a **multilayer board with buried power and ground planes is mandatory.** Solid planes keep device ground and power connections short and give low-inductance returns. 

- Almost all stackups are **symmetrical.** Put a signal layer **always right next to a plane,** and keep signal layers **tightly coupled (< 10 mil)** to their adjacent plane. Ideally separate signal layers with ground or continuous power planes. Planes should be continuous over the whole board. 

- Use the planes for three jobs: control crosstalk, provide stable reference voltages, and distribute power. High-frequency signals take the path of least inductance, so decide the return path of every signal. 

- Plan the number of layers from the BGA fan-out: for BGAs of **0.5 mm pitch or finer use at least 10 layers** with buried vias and via-in-pad; 0.5 mm can sometimes be fanned out with through vias if it is not densely populated, but 0.4 mm needs blind and buried vias, which adds layers. 

- Manufacturability limits: through-hole aspect ratio **1:10** , microvia aspect ratio about **1:0.75** ; no more than **3 sequential lamination cycles** (5–6 can cause problems); consider back-drilling when many blind connections exist; with 3 mil lines start from 9 µm copper. 

- **Prepregs:** use no more than three different types in one stackup, keep each prepreg layer under 10 mil to limit thickness variation, and avoid very low-resin, high-glass types such as 7628 and 2116 (risk of resin starvation). 

- For differential pairs in stripline use ground or unbroken power above, below and at the sides of the pair. 

## **Materials** 

|**Category**|**Example**|**Comment**|
|---|---|---|
|Normal speed and loss<br>(FR-4 family)|Isola 370HR|Dk varies with frequency, higher loss. Suitable<br>up to about 2.5–3 GHz digital/analog. Above 5<br>GHz the Dk of FR-4 (about 4.7) falls toward 4.|
|Medium speed, medium<br>loss|Nelco N7000-2 HT|Flatter Dk versus frequency, dielectric loss<br>about half of normal. Up to about 10 GHz.|
|High speed, low loss|Isola I-Speed|Flat Dk and low loss; generates less unwanted<br>noise.|
|Very high speed, very low<br>loss (RF / microwave)|Isola Tachyon 100G,<br>Rogers RO4350, Taconic<br>RF-35|Flattest Dk and lowest loss, up to about 20 GHz.<br>Rogers keeps Dk about 3.5 from 0 to 15 GHz.<br>Less lossy materials cost more.|



- If Dk changes with frequency, different frequency components travel at different speeds and digital edges distort. Signal speed is **v = c / √Er** . 

- Key laminate parameters: Dk, Df, coefficient of thermal expansion (CTE), thermal coefficient of Dk (TCDk) and thermal conductivity. PTFE offers excellent dielectric properties at microwave frequencies. 

- **Glass weave effect:** in a loosely woven glass the Dk differs depending on whether a trace lies over glass or over resin, so the two traces of a pair can see different Dk and the differential impedance and timing change. Tighter weaves (denser glass cloth) give a more even Dk and are also easier to drill. E-glass is the common type (Dk about 6.5 and Df 0.006 at 5 GHz); Si-glass is purer (Dk 4.5, Df 0.004) at about 15 % higher laminate cost. 

- **Hybrid stackups** (for example Rogers with FR-4) save cost: use the highperformance material as the core, laminate with FR-4 prepreg, balance the FR-4 portion, and never combine a high-Tg dielectric or bonding film with a lower-Tg material. Pure Rogers 3000 builds need special fusion bonding. 

## **7. Power Integrity and Decoupling Design** 

The power distribution network (PDN) is everything between the voltage regulator and the IC pins: bulk and ceramic capacitors, power and ground planes, vias, traces, and the package. Its job is to keep the rail within about ±2 % to ±5 % of the nominal voltage at all frequencies. Constant current causes only an **IR drop** , but ICs draw rapidly changing current, so what matters is the **AC impedance** of the PDN (the “IZ” drop). 

When n outputs switch at once, the noise voltage is **Vnoise = L × n × ΔI / tr** , where L is the loop inductance of the power path. The only term the PCB designer controls is **L** , so every layout rule here aims at reducing loop inductance. 

## **Target impedance** 

**ZT = (Vcc × allowed ripple %) / (0.5 × Imax)** , and the PDN impedance must stay below ZT from DC up to the highest frequency of interest (fm = 0.5 / tr). Examples: a 3.3 V rail, 3 % ripple, 3 A and tr = 1 ns gives ZT = 0.066 Ω up to 500 MHz; a 1.2 V rail, 2 %, 1 A and tr = 0.5 ns gives ZT = 0.048 Ω up to 1 GHz. For most medium to complex boards ZT is between 0.04 Ω and 0.1 Ω over DC to 1 GHz. 

## **Which capacitor works where** 

- **Regulator (VRM):** low impedance from DC to a few kHz. 

- **Bulk capacitors** (electrolytic, tantalum or polymer): control the range from about 1 kHz to 100 kHz or a few MHz. Their ESL is 10–20 nH. Choose C so that its impedance at 1 kHz is below ZT: **C ≥ 159 / √(ZT² − ESR²)** in µF. Do not pick a tantalum with a very low ESR (peaks appear when paralleled with other capacitors); an ESR of about 0.5 × ZT is a good target. Use several in parallel to get the required value and ESR. 

- **Ceramic (MLCC) capacitors:** very low ESR (a few mΩ to tens of mΩ) and control about 100 kHz to 100 MHz. The ESL of the chip, plus its vias and traces, decides how many you need: nine 100 nF in parallel give about 0.11 nH of ESL. 

- Above a few hundred MHz the IC package and die dominate, and the plane capacitance and low-inductance planes take over. 

Approximate self-resonant frequency of ceramic capacitors (it depends on package size): 

|**Value**|**Small package**|**0805 package**|
|---|---|---|
|1 nF|≈ 300 MHz (0201)|≈ 200 MHz|
|10 nF|≈ 90 MHz (0201)|≈ 70 MHz|
|100 nF|≈ 30 MHz (0201)|≈ 20 MHz|
|1 µF|≈ 10 MHz (0201)|≈ 6 MHz|
|10 µF|≈ 3 MHz (0402)|≈ 2 MHz|



- Below its resonant frequency a capacitor is capacitive; above it, it is inductive and its impedance rises. When two different capacitors are paralleled, **an antiresonance peak** appears between their resonant frequencies, and the lower the ESR the higher the peak. **Use three different values rather than two,** so the peaks stay below ZT. Several equal capacitors in parallel divide ESL and ESR by n. 

- The most common ceramic value is 100 nF; add 10 nF and 1 nF to extend the lowimpedance range beyond 100 MHz. 



<!-- Start of picture text -->
VRM bulk capacitors ceramic MLCC (3+ values) planes<br>1Ω<br>100 mΩ target impedance ZT<br>impedance<br>10 mΩ<br>1 mΩ<br>1 kHz 10 kHz 100 kHz 1 MHz 10 MHz 100 MHz<br>frequency<br>Thin grey lines: single capacitor groups. Blue: the whole PDN.<br>The goal is blue below red at every frequency.<br><!-- End of picture text -->

**_Figure 13._** _Power distribution network impedance: capacitor groups each cover a frequency band so that the_ 

_sum stays below the target impedance._ 

## **Reducing loop inductance in the layout** 

- **Traces:** short, wide and as close as possible to the planes. Place the ceramic capacitors as close to the IC as possible. 

- **Vias:** a via pair has about L ≈ 0.4 × h × [ln(2D/d) + 1/4] nH (h in mm, D centre-tocentre distance, d diameter). Use larger-diameter vias, keep the two vias of a capacitor close together, and keep the vias and the plane spacing short. The via and trace loops often add a few nH, much more than the 1 nH inside the capacitor. 

- **Planes:** the capacitance between power and ground planes is C(pF) ≈ 225 × εr × A / h, with A in square inches and h in mils. Example: a 4 × 6 in pair with 4 mil spacing and εr = 3.8 gives about 5 nF with very low inductance, useful around 100–200 MHz. Keep the power and ground planes close (a thin dielectric) and place the highestcurrent power planes close to the device layer. 

- Use the upper layers for high-priority supplies, so the high transient currents travel through fewer vias. 

- Good power integrity also improves signal integrity and EMI, because less PDN noise couples onto signals and radiates. 

## **8. EMI and EMC** 

The goal is two-sided: the product must not generate more interference than the standard allows, and it must keep working when exposed to the specified level of external interference. In the US the FCC separates Class A (business use) from the stricter Class B (residential use). Fixing EMC after production with extra suppression parts is difficult and expensive, so design for it from the start. 

- **Sources:** radio-frequency signals and harmonics, fast transitions and highfrequency clocks, and transients from lightning, power circuits, motors, breakers and other switching devices. 

- **Paths:** conduction through power input lines and cables is the main path below about 30 MHz; radiation from transmission lines, switching devices, arcing and electrostatic discharge dominates above 30 MHz. 

- Most EMI problems come from **poor grounding.** Keep current loops minimal, especially for high-frequency signals, by giving them solid ground references. 

- Do not use a logic family faster than needed, and prefer families with higher noise margin. Impedance matching reduces ringing, and therefore EMI. 

- Use **filtering:** a ferrite bead in series with input power rails (high impedance at high frequency, almost none at low), a parallel capacitor, mains and I/O filters, feedthrough and three-terminal capacitors, and proper cable-shield terminations. Shield very high-frequency sections with metal enclosures. 

## **9. High-Speed Placement and Routing Rules** 

## **Footprints and pads** 

- For ordinary boards the pad is about 30 % larger than the pin (to prevent tombstoning and ease rework). For high speed, the extra metal adds parasitic capacitance and length, so reduce the oversize to about **5 %** (check the fabricator’s capability, since smaller pads can raise cost). Rounded pad corners let you route closer to the pad. Contact area, and therefore mechanical strength, stay the same. 

## **Placement** 

- Start with a **floorplan:** a sketch that allocates areas for power conditioning, RF, digital, analog, high-speed and high-current blocks. It places bypass capacitors and termination resistors early instead of squeezing them in at the end, and it keeps signals from crossing sensitive areas. Group circuits with similar VCC and ground together. 

- Place the main chips (processor, Ethernet, memory) with the shortest, smoothest, as unidirectional as possible signal flow. Then place their crystals, decoupling capacitors and termination resistors. Do not put a part of one circuit in the middle of another, because it disturbs the return path. 

- Avoid placing sensitive high-speed devices **near the board edge** (different impedance and more EMI); the centre is better. Connectors radiate EMI too. 

- Hot parts need free airflow: do not put large parts such as connectors in the airflow to a hot BGA. 

- Select packages with short leads, avoid sockets (they add inductance), and prefer SMD parts. A useful criterion: a component whose body width is close to the calculated 50 Ω track width gives fewer impedance mismatches at the pad. Plan test points in the schematic phase. 

- Put the **surge suppressors** (TVS diodes, inductors) next to the incoming connector, and avoid vias between the connector and the suppressor, because vias add inductance. 

## **Termination resistors** 

- **Series termination:** a resistor in line right after the driver pin. It has no stub to worry about, and it is the usual choice for point-to-point nets. 

- **Parallel termination:** a resistor at the receiver end tied to a power or ground plane. Place it as close as possible to the receiver pin, because the longer the trace to the resistor, the more reflection. 

- Rule of thumb from the intro guide: a net whose length in inches is equal to or greater than the signal rise/fall time in nanoseconds needs a series resistor of 33– 100 Ω, and such nets should be simulated. 

## **Routing order and geometry** 

- Plan the stackup first, then set the DRC classes (width, spacing and via size for single-ended and differential nets). Route in stages: crystals first with the shortest routes, then decoupling capacitors with their ground vias, then controlledimpedance traces, then the rest. 

- Use **135° bends** instead of 90° and keep bends to a minimum. 

- Increase spacing between traces wherever the routing allows, even beyond the minimum, and increase it just outside any bottleneck. 

- Avoid **stubs** : long stubs act as antennas and cause reflections. Pull-up or pull-down resistors on high-speed nets are a common source of stubs: route the net as a **daisy chain** through them. 

- Keep high-speed clocks short with a small loop, away from the I/O area, and list the harmonics of each clock. Clocks can be placed between power and ground planes (stripline) to reduce radiation. Avoid changing layers on impedance-controlled nets unless needed. 

- Above about 25 MHz, boards should have multiple ground planes. Keep signal layers within about 10 mil of an adjacent ground plane. The power plane should be recessed about 150 mil from the edge of the adjacent ground plane to minimise noise leakage. 

- Connect logic ground to the chassis with a very low impedance connection in the I/O area, and add an extra ground-to-chassis connection near clock or oscillator chips. Ground daughter boards properly to the motherboard or chassis (not through connector ground pins). Plastic enclosures need an additional grounded metal plane for shielding, and heat sinks need a good ground. 

- **Double-sided boards** at high speed need large ground fills on both sides joined by many stitching vias, with at least one full ground plane under the most critical section; route most signals on the top side. 

## **10. Vias and Microvias** 

In a high-speed circuit every piece of metal is part of the circuit: via length, diameter and depth enter the calculation. Smaller vias have lower capacitance, while short, larger vias have lower inductance. Place vias close to their pads (partly or entirely inside the pad in dense designs, which needs DRC adjustments). 

|**Via type**|**Description**|
|---|---|
|Through-hole|Goes from top to bottom (plated PTH or non-plated). Cheapest, but leaves<br>stubs and uses space on all layers.|
|Blind|From an outer layer to an inner layer; the other end is hidden after lamination.<br>Needs sequential lamination or laser/controlled-depth drilling, so costs more.|
|Buried|Between inner layers only; no hole is visible outside. Can require sequential<br>lamination if it starts or stops on an odd layer. Per IPC, blind and buried vias<br>must be 6 mil (150 µm) or less in diameter.|
|Microvia|Laser-drilled, normally 2–4 mil diameter and typically one layer deep (not<br>more than two layers, because plating is difficult). Used in HDI boards to cut<br>layer count and ease BGA break-out.|
|Stacked vs staggered<br>microvias|Stacked vias are piled on top of each other and must be filled and planarised<br>(slow and expensive). Staggered vias are offset, and the guide advises<br>choosing staggered over stacked. Skip vias bypass one layer without<br>contacting it.|
|Back-drilled|A normal via drilled out from one side to remove the unused stub and its<br>reflections.|
|Via-in-pad (VIPPO)|The via sits inside an SMD pad; it is filled with epoxy, capped and plated flat.<br>Shortens the signal path, allows fine pitch and suits BGAs. In a normal “dog-<br>bone” design the trace goes from the pad to a nearby via to keep solder out of<br>the hole.|





<!-- Start of picture text -->
BGA ball<br>Via types (side view of an 8-layer board)<br>L1<br>2<br>9543<br>L7<br>L8<br>Through Blind Buried Microvia Back-drilled Via-in-pad<br>full depth; outer to inner inner layers laser drilled, stub drilled filled, capped,<br>leaves a stub layer only 1 layer out plated flat<br>Via-in-pad must be filled (unless in a thermal pad); stagger microvias rather than stacking them.<br><!-- End of picture text -->

**_Figure 14._** _Via types in an 8-layer board: through, blind, buried, microvia, back-drilled and via-in-pad._ 

## **Via design tips** 

- Use as many microvias as practical, keep the aspect ratio low (better electrical performance, less noise, crosstalk and EMI), and use smaller vias to reduce stray capacitance and inductance. 

- **Via-in-pad must be filled** unless it is in a thermal pad. Through and blind vias in the BGA pad matrix must be filled and planarised, or solder joints suffer. Do not give vias under BGA any mask clearance. 

- Put vias in the thermal pad under QFN packages so solder flows through to the planes and the package does not float during assembly. Without vias the assembler can use a windowpane-shaped stencil opening, which is less effective. 

- Check the clearance of traces and vias from routed or scored edges, and the position of vias under BGAs. 

Recommended drill and pad sizes depend on the IPC class and board thickness. For a 62 mil board: 

|**IPC class**|**Drill**|**Pad**|
|---|---|---|
|Class 2|8 mil|18 mil|
|Class 3|8 mil|23 mil|



- **Current capacity of a via:** the plated barrel behaves like a trace of length equal to the board thickness and width π × drill diameter, with a plating thickness of about 0.8 mil. For an 8 mil drill (a 25 mil wide equivalent trace) the capacity for a 5 °C 

temperature rise is about **0.8 A.** For a power board the drill size is chosen from the current per via (this refines the “about 1 A per 0.3 mm via” figure given earlier). 

## **High-Speed Layout Checklist** 

||**Check**|
|---|---|
|☐|High-speed traces run over solid planes and do not cross splits, slots or voids.|
|☐|Controlled-impedance traces have a ground reference above and below (outer layers) or on both<br>sides (inner layers).|
|☐|Impedance traces have a distinct width and are listed in the fabrication notes; the stackup matches<br>the impedance values.|
|☐|Differential pairs are symmetrical, parallel, on one layer, with equal vias, and nothing between the<br>traces.|
|☐|Length matching done per segment, with serpentines close to the mismatch.|
|☐|Ground and power vias sit next to the capacitor and IC pads with very short traces; ground transition<br>vias at every layer change.|
|☐|Ceramic decoupling uses at least three different values; bulk capacitors chosen from the target<br>impedance.|
|☐|Termination resistors placed (series at the driver, parallel at the receiver); stubs avoided or daisy-<br>chained.|
|☐|Analog and digital grounds joined at a single point and no signal crosses the other domain.|
|☐|Surge suppressors next to the connectors, without vias in between.|
|☐|Ground current loops minimised; board and chassis ground handled at the I/O connectors.|



## **Sources** 

Bay Area Circuits, “Introduction to Printed Circuit Board Design”, version 1.1 (2016). Sierra Circuits (Proto Express), “High-Speed PCB Design Guide” (2020). The values and rules above are the guides’ rules of thumb; always confirm them against your fabricator’s capabilities, your IC datasheets and the applicable standards. 

## **Conclusion: Building Better PCBs with Optimized Inner Layers** 

Mastering **PCB inner layer power plane design** , **ground plane placement inner layer** , and **stackup optimization inner layer** is a game-changer for creating high-performance printed circuit boards. By carefully arranging power and ground planes, maintaining signal integrity, and using advanced techniques like impedance control and via design, you can significantly improve your PCB's reliability and efficiency. 

Start by planning your stackup based on the specific needs of your project, whether it's a simple 4-layer board or a complex 10-layer design. Pay attention to the placement of power and ground planes, avoid common mistakes, and leverage design tools to refine your approach. With these strategies, you'll be well on your way to designing PCBs that meet the highest standards of performance. 

