Joints link rigidbodies together and restrict their movement relative to each other to specific degrees of freedom and ranges. Additionally, they define spring and damping forces to lead the bodies into resting positions and also forces breaking the joint when limits are exceeded. Joints are extensions of [[Component]], so they are actually attached to nodes that already have a rigidbody attached. 

To connect nodes in the editor using joints, both nodes must belong to the same graph and have a `ComponentRigidbody` attached. The joint is defined by attaching a joint component to the anchor node, and the connection is set via the `connectedNode` property of the joint component. Via scripting, it may be possible to use joints without attaching them to a node.

When setting up a joint via code, the rigidbodies will be connected in their current positions. Make sure that their world matrices have been calculated either by rendering branch or by a call to `Render.prepare(...)`. Joints set up via code do not necessarily need to be attached as components to a specific node, since they actually can exist independently in the physics world (to be verified).

# Types

## Prismatic
The rigidbodies can slide along one axis runnig through the anchor point between them. (c)

## Revolute
The rigidbodies can rotate against each other along one axis runnig through the anchor point between them, hence forming a hinge or simply a wheel spinning on an axle. (a, b)

## Spherical
Also known as ball and socket. The rigidbodies can freely rotate around the anchor point. (e)

## Universal
Like spherical, but the torque transmits between the rigidbodies.(d)

<img src="../blob/main/Documentation/Design/Joints.jpg?raw=1"/>  
<br/>
<sub>Source: https://www.researchgate.net/publication/277332478_State_of_the_Art_in_Prosthetic_Wrists_Commercial_and_Research_Devices.<br/>
Permission granted by Dr. Ad Spiers</sub>


## Welding
The rigidbodies are welded together at the anchor point. No movement between them.

## Cylindrical
Combines prismatic and revolute, picture a cogwheel that can spin and slide on an axle.

## Ragdoll
Like spherical, but more restricted to simulate joints of skeletons.

