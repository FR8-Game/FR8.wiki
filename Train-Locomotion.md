# Train Locomotion

# Corrective Forces

Corrective forces are calculated and applied to the train each `FixedUpdate` call, which move the train onto the track on every axis, except along the tangent of the track. This is done through a damped spring, taking in a `spring`, `damper`, and `torqueConstant`.

The force is calculated as `Force = spring * positionDifference - d * velocity`, `Torque = (spring * rotationalDifference - d * angularVelocity) * torqueConstant`

The difference in rotation of the track and train is calculated by `rotationalDifference = trackRotation * Quaternion.Inverse(trainRotation)`, this is then converted to a vector, with the direction and magnitude representing an angle axis pair.

---

# Spline Interaction

When the train is calculating corrective forces, it queries the spline its on (which is stored as a parameter exposed in engine) for the t value closest to the train. This t value is then fed back into the spline to find the closest position, and the tangent of that position. The position on the spline is not stored between frames, it is recalculated each frame. Meaning that the train can have it reference spline changed and it will continue to function. Although if the splines are not close to each other, the train will perform a large jump to the other track. This fact is utilized with track junctions.

---

# Junctions

Each track segment has a optional parameter for a connection to another spline at each end, this connection consists of a reference to the next spline, the index of the knot to connect to, and the direction of the connection.

Junctions also contains a state as to whether it is engaged.

Junctions have two ways of operating, either explicitly or implicitly.

- An Implicit jump is when the train reaches the end of a child track and the only possible way for it to move on is to transition onto the connecting track, in that case the spline reference in the train is swapped for the connecting track.
- An Explicit jump is when the train reaches a fork on a track, in which case if the junction is enabled it will jump tracks, if not the train will continue along its current spline.

The `TrackJunction.cs` script only acts as a physical mediator for the state of a track connection, it does not facilitate the jumping of the train.

A train is determined to have passed a junction based on its t value along the spline on the current frame, and on the last frame. The difference is found between these and the t value of the connections knot in the spline, then the signs are compared. This basically tells us if the train has passed over the knot this frame, and the direction it has passed.

---