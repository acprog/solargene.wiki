# Building a starhip
Add engines and fuel to a space station and you have a starship !


# Space Flight
The flight path consists of the following sections:
1. orientation section (the station is deployed for departure), maneuvering engines are running
2. active area (acceleration, main engines are running), entering the flight orbit
3. flight
4. orientation (the station is deployed for braking, maneuvering engines are running)
5. active area (braking, main engines are running), entering the target orbit

that's right - adding fuel will shorten the travel time.

the operation of maneuvering engines does not affect the gameplay yet, in the future the duration of the orientation sections will depend on them 

of course, when flying, the gravity of the planet from where you start and where you arrive is taken into account (but in the case of the Moon and the Earth, the gain will not be great). to calculate dV, the speeds at the time of departure, the time of arrival, as well as the speeds in the flight orbit (also at the time of departure and arrival) are taken into account. 