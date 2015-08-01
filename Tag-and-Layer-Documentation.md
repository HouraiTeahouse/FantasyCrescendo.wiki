In Fantasy Crescendo, there are several tags used for various purposes. Here is a list of what they do:

###General Tags

|Tag|Purpose|
|:--|:--|
|Spawn|Denotes a spawn point on each stage. The number of objects in the scene tagged with this determines how many players each stage can support. These objects are only used in the initial spawning during a match. For respawn positions, use the *Respawn* tag.|
|Respawn|Denotes where players can respawn after being killed. If there is more than one in a stage, a random one is chosen every time players repsawn.|
|Player|Denotes a player object. This should be set on every the root object of every controllable player.|

###Stage Elements

|Tag|Purpose|
|:--|:--|
|Wall|Denotes a stage wall. <ul><li>Players cannot pass through these.</li><li>Players should be able to wall jump off of these.</li><li>Players should rebound when colliding with these at high velocities.</li><li>Players should be able to tech off of these.</li></ul>|
|Floor|Denotes a stage floor. <ul><li>Players cannot pass through these.</li><li>Colliding with these objects should reset the jumps on Players.</li><li>Players should rebound when colliding with these at high velocities.</li><li>Players should be able to tech off of these.</li></ul>|
|Ceiling|Denotes a stage's ceiling. <ul><li>Players cannot pass through these.</li><li>Players should rebound when colliding with these at high velocities.</li><li>Players should be able to tech off of these.</li></ul>|
|Platform|Denotes a stage platform. <ul><li>Players should only pass through these when jumping up from the underside, or by "down-jumping" while on top of one.</li><li>Colliding with these objects should reset the jumps on Players.</li><li>Players should rebound when colliding with these at high velocities.</li><li>Players should be able to tech off of these.</li></ul>|