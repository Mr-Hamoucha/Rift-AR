# Rift-AR
Rift AR - 3D Augmented Reality Shooting Game

[**Download Rift.apk**](https://github.com/Mr-Hamoucha/Rift-AR/releases/latest/download/Rift.apk) · [Release notes](https://github.com/Mr-Hamoucha/Rift-AR/releases)

## First run

1. Install the APK on Android 7 or later and open the indoor 3D mode.
2. Allow camera access. If prompted, install or update Google Play Services for AR.
3. Stand in a clear area and slowly scan the floor. Aim at a robot and hold the fire button.

Ground robots and flying drones share the arena. Tap the zoom control to switch between 1×, 2× and 4×. The outdoor mode uses optional location access to measure distance from the starting point.

### Tracking limits

The 3D modes require an ARCore-compatible phone. Lighting, unscanned areas and device support affect tracking and occlusion. Floor height may be estimated while tracking starts. A 2D camera mode and a camera-free training mode are also available.

## Design notes

The main challenge is deciding where a robot can stand when the floor scan is incomplete. The game checks visible floor positions separately from the path a robot needs to follow. That lets a robot appear before there is a continuous route to the player.

[Report a problem](https://github.com/Mr-Hamoucha/Rift-AR/issues/new) · [More games by Hamza](https://github.com/Mr-Hamoucha/Mr-Hamoucha)
