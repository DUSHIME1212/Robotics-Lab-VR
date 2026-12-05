# ATLAS Robotics and Automation Lab VR

ATLAS is a VR training lab built in Unity 6 (URP) for Meta Quest. It teaches core industrial robotics concepts through six hands-on stations: joint-space motion, inverse kinematics, waypoint programming, gripper manipulation, safety systems, and legged locomotion. The project also runs without a headset through the XR Interaction Simulator.

![XRI simulator in Play mode](Docs/Images/10_xri_simulator_play.png)

## Why this project exists

Robotics concepts are easier to understand when the machine can be moved and tested directly. This project puts the learner inside one facility where they can jog a 6-DOF arm, move an IK target on a redundant 7-DOF arm, record robot waypoints, operate a gripper, trigger a simulated safety stop, and tune a quadruped gait. A holographic assistant named ECHO guides the sequence.

## Training sequence

Chapter 01 uses a Universal Robots UR17g to teach joints, degrees of freedom, and forward kinematics. The learner jogs joints to place the tool in a target sphere.
Chapter 02 uses a Franka FR3 to teach inverse kinematics and redundancy. The learner drags an IK handle into the target.
Chapter 03 uses a FANUC CRX-10iA to teach waypoint programming. The learner records three waypoints, runs the program, and returns the robot home.
Chapter 04 uses a Robotiq 2F-85 to teach end effectors and manipulation. The learner picks a blue part and places it in the target zone.
Chapter 05 uses a Comau N-220 to teach safety cells and light curtains. The learner programs from outside the fence; entering the cell triggers a simulated emergency stop.
Chapter 06 uses a DEEP Robotics Lite3 to teach quadruped gaits. The learner trots, tunes frequency, and commands a sit.

After the six stations, the learner completes a verification console with scenario questions and a reflection prompt, then unlocks the final DEMONSTRATION READY sequence.

![Hub and finale](Docs/Images/04_story_finale_hub.png)

## Technical work

Robot pipeline. The project starts from 30 NVIDIA and vendor SimReady USD robot assets. I wrote Blender Python tools to read UsdPhysics joint data (pivot, axis, limits, parent and child links), generate one bone per physical joint, rigid-bind link meshes, and export Unity-ready FBX files with joint-limit JSON. The main tools are in Tools/Blender: rig_simready.py, verify_rig.py, extract_usd_data.py, inspect_usd.py, and prepare_environment.py.

![Blender rigs posed](Docs/Images/01_blender_rigs_posed.png)
![First Unity stations](Docs/Images/02_first_unity_stations.jpg)

Runtime systems. The C# runtime is split into small components under Assets/Robotics/Code/Runtime. RobotArticulation.cs applies joint limits and state to rigged robots. CCDIKSolver.cs provides CCD inverse kinematics for the 7-DOF lesson. GripperController.cs handles gripper actuation and pick/place interaction. QuadrupedGait.cs controls gait and frequency tuning for the Lite3. SafetyFenceMonitor.cs implements light-curtain and fence safety logic with a simulated emergency stop. VerletCable.cs simulates teach-pendant cables with Verlet integration. LessonStation.cs and TeachPendant.cs handle station controls. LabStoryManager.cs and AssessmentConsole.cs manage progression, verification, and completion.

Robot data. A gallery presents 24 additional robots with manufacturer spec plaques. Specs are stored in Assets/Robotics/Data/robot_specs.json and merged with physical data extracted from USD sources.

![Robot gallery](Docs/Images/05_robot_gallery.png)

Interaction and UI. XR Interaction Toolkit 3.6 handles rays, grabbing, teleport, and simulator input. Meta Interaction SDK UI Set (Quest Dark theme) provides the world-space UI for pendants, boards, ECHO captions, hub UI, assessment, and the trainee clipboard. DOTween drives door motion, completion feedback, and caption pop-in. Animation Rigging drives gallery humanoid head tracking. Timeline drives the final DEMONSTRATION READY hologram sequence.

![Meta UI pendant and clipboard](Docs/Images/06_meta_ui_clipboard_pendant.jpg)

Environment and rendering. Two supplied environment FBX models were cleaned in Blender by fixing missing textures, removing unnecessary meshes, and decimating geometry for Quest. The final facility shell includes the lobby, hall, gallery, lab annex, roof, atrium, and exterior ground. The project uses custom Quest-safe URP shaders (Hologram, EnergyField, PulseGlow), Poly Haven CC0 PBR materials and HDRI, box-projected reflection probes, and baked global illumination with lightmaps, shadowmask, area lights, and light probes.

![Shaders and lighting](Docs/Images/07_shaders_lighting.jpg)
![Baked GI](Docs/Images/08_baked_gi.jpg)

## Running the project

Open the project in Unity 6000.6.3f1.
Press Play from any scene. The menu path Robotics Lab, Play Mode, Always Start In Robotics Lab loads Assets/Robotics/Scenes/RoboticsLab.unity.
For no-headset testing, use XR Interaction Simulator (default). Hold right mouse to look, use WASD to move, left mouse for trigger, and G for grip.
For headset or Meta XR Simulator testing, select Robotics Lab, Play Mode, Headset or Meta XR Simulator (OpenXR).
To rebuild scene content, use Robotics Lab, Build Lab Scene.
To bake lighting, use Robotics Lab, Lighting, Bake (GPU, async).

## Project structure

Assets/Robotics/Art contains models, environment assets, props, materials, shaders, and Poly Haven textures.
Assets/Robotics/Code contains Runtime systems (Robots, Lessons, Story, UI, XR) and Editor tools.
Assets/Robotics/Data contains robot_specs.json and usd_physical_data.json.
Assets/Robotics/Scenes contains the RoboticsLab scene.
Assets/Robotics/Settings and Resources contain project and runtime settings.
Tools/Blender contains USD inspection, rigging, data extraction, and environment cleanup scripts.
SourceAssets contains SimReady USD files and Blender working files.
Docs/Images contains README screenshots.

## Dependencies

XR Interaction Toolkit 3.6 is used for XR interaction, teleport, and simulator input.
Meta XR Interaction SDK 209 (UI Set) is used for world-space UI.
Timeline is used for the finale sequence.
Animation Rigging is used for humanoid head tracking.
DOTween 1.3.045 is used for procedural UI and mechanical feedback.
AI Navigation, Unity Behavior, Yarn Spinner, and Meta XR Audio are installed for future extension.

Obi Rope was evaluated but not used because it is a paid Asset Store dependency without a free package-manager distribution in this setup. VerletCable provides the in-project cable simulation.

## Credits and licenses

Robot assets come from NVIDIA SimReady and vendor datasets on Hugging Face; see each source license.
HDRI and textures come from Poly Haven under CC0.
DOTween is from Demigiant.
Meta Interaction SDK is covered by the Oculus SDK License.
Unity packages are covered by their respective Unity package licenses.
