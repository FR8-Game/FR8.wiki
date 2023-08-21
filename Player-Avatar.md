# Input Management

The players input management is very simple, it is a class within the `PlayerAvatar.cs` script. It holds a reference to the `InputActionAsset` (part of Unity’s New Input System), and provides a large amount of Properties that access their associated actions within the asset.

The only complicated action of this class is the calculation of the `lookDelta`, which involves getting the `lookDelta`from the `InputActionAsset`, for additive inputs such as gamepads, and adding the mouse input, which needs to be treated different due to it being non additive.

---

# Movement

The player controller is a Rigidbody character controller. It has several main passes which are executed every physics frame. In order they are:

- Movement is achieved fairly simply through taking the difference between the current and target velocity, the applying that difference as a force with an acceleration scalar. If the player is airborne, the acceleration is scaled down significantly.
- Jumping is performed only when the jump input flag is set, and the player is on the ground. If both of these conditions are met, a force is calculated to cancel out the currently y velocity of the player, and reach a jump height under the lowest player gravity.
- A ground check is performed, which takes a `SphereCast` from the players position downwards, and will pass the test if there is a hit object, if the object is not the or a child of the player, and the `normal` of the `SphereCast` is within a certain `groundSlopeAngle`. If these conditions are not met the `IsOnGround` flag is set to `false`. If they are met the `IsOnGround` flag is set to `true` and a spring force is applied to push the player back up off the ground, this is done simply as a damped spring, with the compression being the distance to the ground.
- Gravity is applied. The gravity force is calculated as the built in `Physics.gravity` variable, multiplied by one of two scalar. The `upGravityScale` scalar is used if the players velocity is currently positive and the spacebar is being held, otherwise the `downGravityScale` is used. It is recommended that `upGravityScale` is a smaller value than `downGravityScale`, as this feels better to the player and allows the jump height to be controlled by holding down the spacebar for longer.
- Then if the player is on the ground, a force is applied to move the player along the ground. This is mostly achieved through the former functions using the players velocity relative to the ground for all their calculations, however this can result in the player lagging behind. This is remedied by calculating the change in linear and angular velocity of the ground over the last frame, then applying that difference as a force onto the player.

---

# Interaction Manager

The interaction manager queries the scene for any interactables, passes the appropriate inputs to them, and stores/manages the object currently held by the player.

Each `FixedUpdate`, the interaction manager does a raycast looking for any interactable objects and stores it in a buffer named `lookingAt`. 

- If the player was dragging an object, it instead uses the dragged object rather than the looked at object.
- If the player is not looking at an object and is holding an object, the held object is used.
- If `lookingAt` is different from the `lookingAt` last frame, the component updates the outlines of both.

`lookingAt` is then passed the appropriate inputs.

---

# Camera

This component drives the scenes `Camera.main` to match the intent of the player. This component each frame translates and rotates the camera to match the players camera reference transform. 

It also

- Updates the field of view using a smoothing value.
- Calculates and applies camera wobble from the player moving.

---