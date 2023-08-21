# Train Electrics

Train electrics is managed by a `TrainElectricsController` which each `FixedUpdate`:

- Power capacity is calculated from every child with a `IElectricGenerator` interface.
- Power draw is calculated from every child with a `IElectricDevice` interface.
- Power Saturation is calculated, which is the ratio of power draw to power capacity.
    - If Saturation is greater than 1, the main fuse is disabled.
    - If Saturation is less than one, each `IElectricGenerator`’s clock speed is set to the saturation value.

---

# Train Controls

The `Locomotive` Class each frame queries a `DriverNetwork` component for:

- `Throttle`
- `Brake`
- `Gear`

These values are then used to calculate the trains thrust.

Train thrust is simply a forward force applied to the train, this force is scaled down the closer to the max speed the train is. Turning is handled by the corrective forces.

---