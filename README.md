# ARDicee iOS App 🎲

**ARDicee** is an augmented reality (AR) dice-rolling app built using **Swift**, **Xcode**, and **ARKit**.This project allows users to place 3D dice on real-world surfaces and roll them with touch gestures or by shaking the device.

---

## Features 

- Place 3D dice on horizontal surfaces detected by ARKit.
- Tap to roll a single dice or roll all dice simultaneously.
- Visual grid overlay on detected planes for better placement feedback.
- Supports multiple dice on the scene with independent rolling.

---

## What I Learned 

While building this project, I gained experience in:

- **ARKit & SceneKit basics**  
  Understanding plane detection, hit-testing, and adding 3D models to AR scenes.

- **Handling 3D models (.dae / .scn)**  
  Importing, positioning, and animating dice models in a SceneKit scene.

- **Gesture recognition & device motion**  
  Detecting taps and device shakes to trigger dice rolls.

- **Material & textures in 3D scenes**  
  Applying grid textures and other materials to SCNPlanes for better AR feedback.

- **Swift programming best practices**  
  Structuring the code with functions (`roll`, `rollAll`), arrays (`diceArray`), and delegates (`ARSCNViewDelegate`).

- **Debugging AR scenes**  
  Using `debugOptions` like `.showFeaturePoints` and `.showWorldOrigin` to visualize AR planes.
<img width="828" height="1792" alt="IMG_3894" src="https://github.com/user-attachments/assets/cda41422-1251-4785-bd2b-92b2222c65c5" />
<img width="828" height="1792" alt="IMG_3892" src="https://github.com/user-attachments/assets/09257e70-943f-424f-9f22-66078c2e0d6a" />

