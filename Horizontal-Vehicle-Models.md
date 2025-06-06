# Load transfer in general
Load transfer occurs because the vehicle is accelerated from forces at the tire-road contact patch location, however the center-of-gravity of the vehicle is always some distance above ground level. These tire forces therefore create a moment around the C.G. that must be opposed by reaction forces to keep the vehicle from rotating. When the required reaction forces cannot be generated, the car starts to rotate, either rolling over during cornering, or doing a wheelie when accelerating / braking.

Some very important things to understand about load transfer:
* Spring rates do not affect total load transfer
* Dampers do not affect total load transfer
* ARBs do not affect total load transfer

These dynamic components only affect the rate of change (transient) or distribution of load transfer, not the total amount in steady-state. Things that DO affect total load transfer are:
* The tire forces produced
* C.G height above ground level
* Track width(s)
* Wheel base

_Note: springs, dampers, and ARBs do affect the amount the vehicle rolls and pitches. This can affect C.G. position, or the tire forces produced, indirectly impacting total load transfer._

## Longitudinal load transfer
TODO

## Lateral load transfer
TODO

## Bring it all together
Longitudinal and lateral load transfer are effectively the same thing, with longitudinal load transfer always having an equal distribution because the car is symmetrical left to right. Effectively, what we ultimately care about is the four wheel loads and how they change as the car undergoes accelerations. With a four-wheel drive vehicle, all wheels are assisting in turning, accelerating, and braking, so this four-wheel load transfer viewpoint is arguably more important than looking at one component in isolation.

## Edge cases and additional considerations
1. When the car is on two or three wheels, the load transfer distributions tend to go out the window. In these cases, it is important to remember that the total weight force of the vehicle, and the static weight distributions combined with any load transfer must still be preserved. If we lift a FR wheel off the ground in pure cornering, the RF must hold the front static weight distribution, regardless of your TLLTD setting / bar stiffnesses. Therefore, it is important to ensure that the static weight distribution is close to the desired TLLTD ratio so nothing too weird happens.

2. Weight jacking occurs from caster change by steering the front wheels. In a pure cornering simulation, this must be accounted for if you want to understand accurate yaw moment. It combined with load transfer to get the normal loads on the four tires (which ultimately what we care about).


