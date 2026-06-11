**Pepper-pot emittance scan**

The pepper-pot technique is a widely used method in beam physics to measure the four-dimensional transverse phase-space distribution of charged-particle beams. 
* How it works?
    * The beam intercepts a high-density, robust mask containing a precision, rectangular grid of tiny pinholes. Use heavy materials like tungsten, tantalum, or copper to stop the ions completely outside the holes.  Ensure the mask is thick enough to block your specific ion energy, but thin enough that the holes do not act as long tunnels (which clips the beamlet divergence). Aim for a hole diameter-to-thickness ratio of less than 1:5 to prevent geometric vignetting.
    * The mask blocks the bulk of the beam, but lets small slices—or "beamlets"—pass through each pinhole.
    * These beamlets travel a fixed distance $(L)$ and strike a position-sensitive detector, typically a scintillation screen (like CsI) paired with a CCD camera, or a micro-channel plate (MCP). Position the screen at a distance where the expanding beamlets do not overlap on the screen. Overlapping ruins the data analysis.
    *  The beamlet's position on the mask identifies its spatial coordinate $(x, y)$, while the location and spread of the resulting spot on the scintillator determine its divergence angle $(x', y')$.

* Advantage of pepper-pot technique

    * Captures 4D Phase Space: It simultaneously maps the $(x, y, x', y')$ coordinates, allowing for the observation of complex, coupled beam dynamics and ion-optical aberrations.
    * Robustness: It is excellent for pulsed or high-intensity beams, as long as the mask material (e.g., copper, tungsten, or graphite) can withstand the heat load.

* Caution

Continuous or high-intensity beams can damage the scintillation screen. Solutions include using fast beam shutters.  Misidentifying which hole a beamlet originated from can cause phase-space misinterpretations. This is typically addressed with specialized evaluation software (e.g., QPepperpot) or systems with variable mask-to-screen distances.

* Geometric limits

    * **Divergence resolution**: The divergence resolution is the smallest change in beam angle that your setup can physically measure. It is limited by the size of the pinhole itself. $\Delta x^{\prime }=\frac{d}{L}$. Where:d = Diameter of the pepper-pot mask hole (in mm), L = Distance between the pepper-pot mask and the scintillating screen (in mm). A perfectly parallel beamlet passing through a hole of diameter d will project a spot of diameter d onto the screen. This finite spot size sets the baseline uncertainty. Any beamlet spread smaller than $\frac{d}{L}$ cannot be distinguished from a perfectly parallel beamlet. To improve (lower) your resolution, you must either decrease the hole size (d) or increase the drift distance (L).
    * **The maximum divergence**: It is the largest beamlet angle the system can measure before spots from adjacent holes begin to overlap on the screen. Overlapping creates data ambiguity, making it impossible to map a spot back to its original hole.$x_{\text{max}}^{\prime }=\frac{w-d}{2L}\approx \frac{w}{2L}$ Where:w = Pitch (center-to-center distance) between adjacent holes on the mask (in mm), d = Diameter of the pepper-pot mask hole (in mm), L = Distance between the pepper-pot mask and the scintillating screen (in mm). The maximum radius that a single beamlet spot can expand to on the screen without touching its neighbor is half of the available space between the holes. If a beamlet expands beyond w/2, it will overlap with the beamlet from the neighboring hole. To measure highly divergent beams, you must increase the hole spacing (w) or decrease the drift distance (L).


**Radiobiology beamline**
* Why gold foil? 
Gold foil is used as a scattering foil (or "scatterer") to flatten and make the ion beam uniform. An ion beam naturally emerging from a tandem accelerator has a Gaussian profile—meaning it is extremely intense in the sharp center and drops off rapidly at the edges. For radiobiological or large-area cell irradiation experiments, this non-uniformity is highly problematic because cells in the middle would receive a lethal over-dose while cells on the periphery would be under-dosed. Placing a thin gold foil into a low-energy beamline spreads the beam out evenly through a process called Multiple Coulomb Scattering. 
* Why Gold (Au) is the Ideal Material? 
Gold is chosen over other metals for a low-energy ion beamline due to three major physical advantages:

High Atomic Number $(Z=79)$: Scattering probability increases drastically with a material's atomic number $(Z^{2})$. High-$(Z)$ elements like gold provide massive Coulomb repulsion, scattering the ions at wider angles over a very short distance to rapidly flatten the Gaussian peak into a broad, uniform field.

Extreme Malleability: Gold can be beaten into exceptionally thin, uniform foils (often fractions of a micrometer thick). This thickness must be precisely controlled: it must be thick enough to scatter the ions evenly, but thin enough so it doesn't completely strip the ions of their kinetic energy or stop them entirely.

Chemical Inertness & Thermal Stability: High-vacuum beamlines must remain pristine. Gold will not oxidize, degrade, or outgas when subjected to the intense heat and radiation of a continuous or pulsed ion beam.

The Trade-off: Beam Uniformity vs. Energy Loss 

While a gold foil solves the uniformity problem, it introduces a major technical challenge for your experiment: Energy Degradation and Straggling. As the ions pass through the gold atoms, they lose energy. Furthermore, because scattering is stochastic, the ions do not all lose the exact same amount of energy. This creates energy straggling, meaning your once-monochromatic (single-energy) beam will exit the foil with a broader range of energies.

Alternative Method: Beam Scanning 

Because of the energy loss caused by gold foils, some low-energy tandem laboratories avoid foils entirely. Instead, they use magnetic scanning coils (wobblers) to rapidly sweep the narrow, sharp ion beam left-to-right and up-to-down across the cell culture tray. This creates a highly uniform dose over time without causing the ions to lose any energy before striking the biological target.