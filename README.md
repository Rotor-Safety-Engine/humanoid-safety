# Humanoid Robot Safety

**Humanoid robot safety** systems and best practices for full-body humanoid robots operating in human environments. Covers whole-body collision detection, fall safety, contact force limiting, and VLA safety integration.

## Why Humanoid Safety Is Different

Humanoid robots introduce unique safety challenges compared to industrial manipulators:

- **Full-body contact** — any body part can collide, not just the end-effector
- **Mobility** — the robot can move through space, expanding the hazard zone
- **Fall risk** — a falling humanoid is a significant safety hazard
- **Dynamic motion** — walking, running, reaching — high kinetic energy
- **Human-like form** — people anthropomorphize, leading to unsafe behavior

## Safety Challenges in Humanoid Robots

### Whole-Body Collision Detection
Every link from head to toe can make contact. Traditional wrist-based force/torque sensing is insufficient.

### Fall Safety
- Forward/backward/sideways fall detection
- Fall mitigation strategies (protective reflexes)
- Impact energy management
- Safe shutdown after fall

### Balance and Stability
- Center of mass (CoM) monitoring
- Zero moment point (ZMP) validation
- Push recovery safety margins
- Stair and uneven terrain safety

### Hand and Finger Safety
- Dexterous manipulation force control
- Pinch and shear hazard prevention
- Tactile feedback safety loops

## Humanoid Safety Architecture

### Layer 1: Balance & Posture Safety
- CoM within support polygon
- Joint limits and velocity bounds
- Self-collision prevention

### Layer 2: Whole-Body Collision Safety
- Per-link force/pressure estimation
- Body region impact classification
- Dynamic contact area calculation
- Collision severity grading

### Layer 3: Fall & Recovery Safety
- Fall prediction and detection
- Protective falling strategies
- Safe impact orientation
- Post-fall recovery protocol

### Layer 4: Task-Level Safety
- Human-aware motion planning
- Social distance maintenance
- Intent recognition and response
- VLA model output validation

## VLA Safety for Humanoids

Humanoid robots powered by **VLA models** (Vision-Language-Action) like **Google Gemini Robotics ER 2** need a dedicated physical safety layer:

- VLA models plan at the task level but lack physical certainty
- Real-time safety requires deterministic physics checks
- The safety layer validates every VLA-generated action before execution
- Complementary architecture: VLA = brain, safety engine = reflex arc

## Standards Alignment

- **ISO 10218** — industrial robot safety (baseline)
- **ISO/TS 15066** — collaborative robot PFL and SSM (relevant for upper body)
- **ISO 13482** — personal care robot safety (closest humanoid standard)
- **ISO 26262** — functional safety for automotive (relevant for mobile platforms)

## Implementation

For a humanoid-ready safety engine with whole-body collision detection and force limiting:

→ **[Rotor Safety Engine](https://github.com/Rotor-Safety-Engine/safety-engine)**

- Whole-body per-link safety checking
- Dynamic contact area for realistic pressure estimation
- 7-level risk grading system
- Sub-100μs per check for real-time performance
- Compatible with VLA model safety wrappers

## Related Concepts

- Humanoid robot safety
- Humanoid robotics
- Whole-body collision detection
- Fall detection
- Balance safety
- Cobot safety
- Human-robot collaboration
- VLA safety
- Embodied AI safety
- Google ER 2
- Gemini robotics
- Physics-based safety
- ISO 10218
- ISO/TS 15066

## License

MIT — educational and reference use.
