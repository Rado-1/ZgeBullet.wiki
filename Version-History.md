# Version History {#VersionHistory}

## v2.4 (2016-09-07)

Added:
  * Function zbtRayTestFiltered().

Changed:
  * Built on Bullet3-2.83.7.

## v2.3 (2015-12-05)

Added:
  * Function zbtGetRotationQuat().
  * Function zbtSetRotationDirectionXYZ().
  * Function zbtSetRotationDirection().
  * Function zbtGetCollisionImpulse().

Changed:
  * Function zbtGetOrientation() renamed to zbtGetRotationDirection().
  * Built on Bullet3-2.83.6.

Fixed:
  * Deleting of shapes belonging just to the deleted world in function zbtDestroyWorld().
  * Fixing gimbal lock in all functions setting rotation as Euler angles.

## v2.2 (2015-10-02)

Added:
  * Function zbtSetRollingFriction().
  * Function zbtApplyTorque().
  * Function zbtApplyTorqueLocal().
  * Function zbtApplyTorqueImpulseLocal().
  * Function zbtApplyCentralImpulseLocal().
  * Function zbtGetOrientation().
  * Functions zbtGetModelMatrix() and zbtGetModelMatrixInv().
  * Project for Visual Studio 2015.

Changed:
  * Functions zbtGetAngularVelocity() and zbtEnableSliderAngularMotor()
    do not divide angular velocities by 2*PI.

## v2.1 (2015-06-27)

Added:
  * Support for multiple simultaneous world simulations.
  * Function zbtSetCurrentWorld().
  * Function zbtSetEnabled().
  * Functions zbtSetPosition(), zbtSetRotation(), zbtSetPosRotXYZ(), and
    zbtSetPosRot().
  
Changed:
  * Functions zbtCreateWorld() and zbtDestroyWorld().
  * Fixed rotations.
  * Function zbtSetPosition() renamed to zbtSetPositionXYZ().
  * Function zbtSetRotation() renamed to zbtSetPositionXYZ().
  * Functions for creating and deleting physics-aware objects must run in the
    context of simulation world set by previous calling of zbtSetCurrentWorld()
    function.

## v2.0 (2015-06-08)

Added:
  * Ghost object and collision detection.
  * Kinematic character controller.
  * Fixed constraint.
  * Gear constraint.
  * Spring six degrees-of-freedom constraint.
  * Motor to cone twist.
  * Project for Visual Studio 2013.
  * External ZGE library documentation in Doxygen.

Changed:
  * Built on bullet3-2.83.5.
  * Usage of vectors in API instead of previously used particular vector items.
  * API uses xptr to Bullet objects (collision shapes, collision objects,
    constraints, etc.) instead of previously used integer identifiers.
  * Reworked creation of triangle mesh collision shape - function
    zbtCreateTriangleMeshShape().
  * Reworked collision detection.
  * Changed return type of zbtRayTest().

## v1.3 (2014-06-04)

Added:
  * Extended ZGE API to support vec3 for positions and rotations instead of
    particular X/Y/Z scalars.

## v1.2 (2014-05-29)

Added:
  * Support for raycast vehicle.
  * Added demo #3 for raycast vehicle.

Changed:
  * Updated to Bullet 2.82 (rev.2704)
  * ZGEBullet renamed to ZgeBullet.
  * Removed boolean and trigonometric constants from ZGE external library.
  * Demos updated to the latest changes and ZGE language updates.