# Quantum Optics Lab

**PSI-Net · Iran University of Science and Technology (IUST)**

I attended a quantum optics workshop at **PSI-Net**, the quantum networks research center at Iran University of Science and Technology. This repository brings together photon counts, simulations, and reading materials from the workshop.

## [Malus’s law and single photons](./مالوس%204%20نانو%20ثانیه.txt)

What changes when we measure light one photon at a time? For linearly polarized light, Malus’s law gives the intensity transmitted through a polarizer at an angle $\theta$ to the initial polarization.

$$
I(\theta) = I_0 \cos^2(\theta)
$$

For a single photon, $\cos^2(\theta)$ gives the probability of transmission. Repeating the measurement many times connects the individual detection events to the familiar intensity curve.

The [4 ns measurements](./مالوس%204%20نانو%20ثانیه.txt) include counts from three detectors, pairwise coincidences, and threefold coincidences. The [companion paper](./بررسی%20تجربی%20قانون%20مالوس%20برای%20منبع%20کلاسیک%20و%20کوانتومی%20%28نسخه%20نهایی%29.pdf) by Farshid Jamshidi, Mohamad Vahedi, and Ameneh Bayat compares classical and quantum sources.

## Photon pairs and coincidence counting

Two detectors can register events close together in time even when the photons come from unrelated events. The following recordings use an **8 ns coincidence window**.

- [Photon-pair measurements](./جفت%20فوتون8%20نانو%20ثانیه%20.txt) — Counts recorded during the photon-pair experiment.
- [Background measurements](./تاریک%20جفت%20فوتون%208%20نانوثانیه.txt) — A reference run for comparing background and signal counts.
- [Blocked-path and single-photon measurements](./آزمایش%20بلاک%20و%20تک%20فوتون-8نانوثانیه.txt) — Detector readings under different optical conditions.

The text files are tab-separated. The 8 ns files repeat the same column heading, so check the detector assignments before comparing individual channels.

## [Quantum eraser](./آزمایش%208.pdf)

I studied how information about a photon’s path affects interference. The key distinction is between the pattern from all detections and the patterns that appear when detections are grouped according to the measurement of the partner photon. The linked slides illustrate the optical setup.

## [Interactive simulations](./Kit-simulation.rar)

The workshop kit contains eight HTML simulations covering Malus’s law, single photons, superposition, entanglement, the quantum eraser, fluorescence, thermal light, and the Hanbury Brown–Twiss experiment with a helium–neon laser.

Extract the archive and open an HTML file in a browser. To start with polarization, open `Malus Law.html`.

## Credits

The workshop materials are from PSI-Net at IUST. The linked paper, *Experimental Investigation of Malus’s Law for Classical and Quantum Sources*, is the work of the authors credited above.
