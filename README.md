# LOTO

Lockout/tagout practice tools for remote training.

## LOTO Trainer (`index.html`)

A browser simulation of locking out conveyor **CV-101** (a 480 V VFD drive with backup UPS control power, an air-operated diverter, and an incline that can move under gravity). It's scored against the items on TREW's *Lockout Periodic Inspection Audit* (Appendix G).

What you practice:
- Notifying affected employees and doing a normal shutdown
- Isolating with your own red lock and tag on the disconnect, the UPS breaker and the air valve (a tag alone or a borrowed lock costs points)
- Bleeding stored energy: air pressure, the VFD DC bus (wait for it to discharge) and a gravity block
- Doing a try-start, then STOP
- Testing with the meter: check it on a known source, test all 9 points (AC and DC), then check the source again
- Restoring in the right order

**Expert mode** turns off hints and may hand you a bad meter. Checking it on the known source is how you catch that.

Open `index.html` in any browser. It's one file with no build step.

> Practice only. It doesn't replace the annual audit observed by a TREW authorized employee.
