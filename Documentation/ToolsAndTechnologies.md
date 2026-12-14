# SantaTap – Technical Documentation

## 1. Technical Overview

SantaTap is a macOS-based Christmas animation application developed using Swift.

The project creates an animated Christmas scene featuring Santa Claus, a sleigh, three reindeer, snowfall, and golden magical effects.

The animation is created programmatically using Apple's native macOS frameworks rather than relying on pre-made animation videos.

## 2. System Architecture

The project is organized into different components, where each component performs a specific responsibility.

### Main Components

| Component | Responsibility |
|---|---|
| SantaTapLauncher | Starts the application |
| Show | Controls the complete animation |
| Piece | Base class for animated objects |
| Reindeer | Controls reindeer body and movement |
| Leg | Controls individual leg movement |
| SleighPiece | Controls sleigh movement |
| FlightPath | Calculates Santa's flight route |

## 3. Application Execution Flow

The application follows this execution sequence:

1. The application starts through SantaTapLauncher.
2. The main screen is detected using NSScreen.
3. A transparent, borderless animation window is created.
4. The Show class initializes the animation.
5. Snowfall and golden ripple effects are created.
6. Santa and the reindeer begin flying after a short delay.
7. The Timer continuously updates the positions and movements.
8. The animation stops when its completion conditions are reached.

## 4. Explanation of Important Classes

### 4.1 SantaTapLauncher

This is the application entry point.

Responsibilities:
- Detects the available screen.
- Creates the Show object.
- Starts the animation.
- Terminates the application after completion.

### 4.2 Show Class

This class manages the complete animation.

Responsibilities:
- Creates the animation window.
- Manages snowfall.
- Creates golden ripple effects.
- Starts Santa's flight.
- Updates animated objects.
- Controls the animation lifecycle.

### 4.3 Piece Class

Piece is the base class for animated objects.

It manages:
- Position
- Rotation
- Scale
- Layer placement
- Animation updates

Other animated objects use this base class.

### 4.4 Reindeer Class

This class represents an individual reindeer.

Features:
- Body movement
- Head movement
- Tail movement
- Four animated legs
- Galloping animation
- Red nose for the lead reindeer

Three reindeer are used in the animation.

### 4.5 Leg Class

The Leg class controls the movement of each reindeer's legs.

Each leg contains:
- Hip joint
- Knee joint
- Animated leg position

Three reindeer with four legs each create twelve animated legs.

### 4.6 SleighPiece Class

This class controls Santa's sleigh.

It manages:
- Sleigh image layer
- Position
- Rotation
- Up-and-down movement
- Smooth movement during flight

### 4.7 FlightPath Structure

FlightPath calculates the movement route of Santa's sleigh and reindeer.

It uses:
- Cubic Bézier curves
- Route points
- Distance calculations
- Interpolation
- Direction and angle calculations

This helps create a smooth curved flying path.

## 5. Important Functions

| Function | Purpose |
|---|---|
| drawSleigh() | Draws the sleigh |
| makeSleighImage() | Creates the sleigh image |
| makeFlakeImage() | Generates a snowflake image |
| shapeLine() | Draws lines |
| shapeOval() | Draws oval shapes |
| shapeDot() | Draws circular details |
| ripple() | Creates golden ripple effects |
| makeSnow() | Creates snowfall |
| flySanta() | Creates Santa's flying formation |
| tick() | Updates animation continuously |

## 6. Animation Techniques

### 6.1 Frame Updates

The project uses Timer with an interval of 1/60 second.

This means the animation update function is called approximately 60 times per second.

The tick() function updates the positions, rotations, and movements of animated objects.

### 6.2 Reindeer Galloping

The reindeer legs use sine-based movement to create a repeated galloping effect.

Each leg has a slightly different movement phase to make the running animation look more natural.

### 6.3 Smooth Flight Movement

The FlightPath structure uses cubic Bézier curves to calculate smooth flight positions.

The route also uses distance-based interpolation to maintain consistent movement along the path.

### 6.4 Snowfall Effect

CAEmitterLayer and CAEmitterCell are used to generate snow particles.

The particles have different sizes and speeds to create a natural snowfall effect.

### 6.5 Golden Ripple Effect

CAShapeLayer and Core Animation are used to create expanding golden rings.

CABasicAnimation and CAAnimationGroup control the ripple animation.

## 7. Important Frameworks and APIs

| Framework / API | Usage |
|---|---|
| Swift | Main programming language |
| AppKit | macOS window and application management |
| QuartzCore | Layer-based animation |
| Core Graphics | Drawing and image generation |
| NSWindow | Creates the animation window |
| NSBezierPath | Draws shapes and paths |
| CALayer | Manages visual elements |
| CAEmitterLayer | Creates particle effects |
| CAShapeLayer | Creates animated shapes |
| Timer | Updates animation continuously |

## 8. Animation Timing and Lifecycle

The animation uses different timing stages:

- Initial delay: Santa's flight starts after approximately 3 seconds.
- Snow emission: New snow particles stop being emitted after approximately 20 seconds.
- Cleanup: Snow effects are removed and hidden after approximately 34 seconds.
- Animation updates: Timer runs at an interval of 1/60 second while the animation is active.

The sleigh also has its own exit condition, so the Timer may stop when the sleigh leaves the screen.

## 9. Technical Design Decisions

- Used native macOS frameworks for animation.
- Created visual elements programmatically.
- Used reusable classes to organize animated objects.
- Used a common base class to reduce repeated code.
- Used mathematical functions for smooth movement.
- Used Core Animation for particle and ripple effects.
- Kept animation logic separate from application launching logic.

## 10. Supervisor Presentation Explanation

### Short Technical Presentation

"My project is developed using Swift and native macOS frameworks.

I have divided the animation into reusable components. The Show class manages the overall animation, while Reindeer, Leg, and SleighPiece manage individual animated objects.

For movement, I have used mathematical functions such as sine waves and cubic Bézier curves.

For snowfall, I have used CAEmitterLayer, and for golden ripple effects, I have used CAShapeLayer and Core Animation.

A Timer updates the animation approximately 60 times per second.

The main objective was to create a smooth, interactive-looking Christmas animation using programmatic drawing and native macOS technologies."

## 11. Future Improvements

- Add more realistic character animations.
- Improve reindeer running movements.
- Add more particle effects.
- Add multiple flight paths.
- Improve animation performance.
- Organize reusable animation components into separate source files.
- Add configuration options for animation speed and effects.

## 12. Conclusion

SantaTap demonstrates the use of Swift, object-oriented programming, mathematical animation, Core Graphics, and Core Animation to develop a native macOS Christmas animation.

The project combines reusable code architecture with procedural drawing and animated visual effects.