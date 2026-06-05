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