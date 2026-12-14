# RVA - Virtual and Augmented Reality

Unity 6.2 project for Virtual and Augmented Reality Course - MEIC with **Vuforia** framework.

---

## Requirements

- Unity 6.2  
- Git (optional)  
- Internet to download packages

---

## Members

- Guilherme Cruz
- Rodrigo Pinheiro
- Tomás Monteiro

---

## Setup

1. **Install Unity 6.2** via Unity Hub.  
2. **Get the project**  
   - Clone the repository or download the ZIP.  
   - Open Unity Hub → Add project → select project folder. If prompted, select version 6.2 (abbreviated).
   - Run the project. It should appear a warning about Vuforia, click 'Continue'. Then, an error should appear, click 'Ignore'. We will tackle Vuforia abscense in step number 3.
   - Now that the project is open, a warning about deprecated packages should appear. Click 'Dismiss' or 'Dismiss forever'.
3. **Add Vuforia**  
   - Download Vuforia .unitypackage: [link](https://drive.google.com/file/d/1wB97NFgZQPUIoY1IleKmjGoG44A81A0N/view?usp=sharing)
   - In Unity: `Assets → Import Package → Custom Package...` → select the downloaded file and then → click **Import All**.
   - After that, download Vuforia .tgz package [link](https://drive.google.com/file/d/1LtTjOWkaUAiHhP03P2akzZJmfjE6MIIO/view?usp=sharing) and follow the steps: 

     1. Open **Window → Package Management → Package Manager**.  
     2. Click the **“+”** button (top left).  
     3. Select **“Add package from tarball...”**.  
     4. Navigate to your downloaded .tgz file and choose it:
        `com.ptc.vuforia.engine-11.4.4.tgz`.  
     5. Wait for Unity to import the package — it should now appear as **Vuforia Engine 11.4.4** in the Package Manager.
6. **Finally**  
   - You will see a blank scene on your Unity. It's normal. Go to File → Open Scene
   - Navigate to \RVA_08-master\Assets\Scenes\SolarSystem.unity. Choose the file.
5. **Use markers**  
   - Project includes Sun and Earth image markers.  
   - Print markers or use webcam to view AR. 
6. **Play**  
   - Activate webcam.  
   - Press Play in Unity.
   - Display the markers to the camera, et voilà!

---

## Notes

- Vuforia package is **not in GitHub** due to file size.  
- Install manually via Unity as described above.
- Scene file must be manually selected as mentioned above.

---

## Project overview

An interactive **Augmented Reality (AR) Solar System exploration application** built with **Unity** and **Vuforia**. 

Using two physical image targets (representing the **Sun** and a **Planet**), the user can project a 3D Sun casting dynamic light onto the current target planet, alongside a space probe positioned next to the Sun ready for launch. The application guides the user through a sequential planetary exploration mission—starting with **Mercury**, progressing to **Venus**, and continuing through the Solar System.

## AR Image Targets

To run the AR experience, print or display the two Vuforia image markers in front of the camera:
* **Sun Marker (`Sun_Target`):** Renders the 3D Sun (acting as the primary light source) and the space probe.
* **Planet Marker (`Planet_Target`):** Renders the active target planet (only one planet is active in the scene at a time).


| Sun Marker | Planet Marker |
| :---: | :---: |
| <img width="236" height="236" alt="sun" src="https://github.com/user-attachments/assets/f2ca273c-2a34-4050-aac6-e375e92eccdc" /> | <img width="236" height="236" alt="earth" src="https://github.com/user-attachments/assets/fe31f939-39eb-4564-b793-1529b0d07b12" /> |


## How It Works & Controls

1. **Setup:** Point the webcam at both the **Sun** and **Planet** markers so they appear together in the scene.
2. **Switch View (`V`):** Press **`V`** to toggle between the standard AR webcam feed and the **Space Probe first-person camera** (with a deep-space background).
3. **Navigate the Probe:** Fly the probe toward the target planet using the following controls:
   * **`W` / `A` / `S` / `D`** — Move forward, left, backward, and right
   * **`1`** — Ascend (move up)
   * **`2`** — Descend (move down)
4. **Planetary Collision & Info Dashboard:** When the probe collides with the active planet (starting with Mercury), an **educational UI dashboard** pops up displaying scientific facts and curiosities about that planet.
5. **Progress to Next Planet (`X`):** Press **`X`** to close the information dashboard. The current planet is replaced by the next planet in sequence (e.g., Mercury -> Venus), allowing you to continue the mission.

## Screenshots

| AR camera featuring Mercury | Space probe camera before Mercury collision |
| :---: | :---: |
| <img width="1038" height="659" alt="image" src="https://github.com/user-attachments/assets/1b704c99-c7f2-46ce-a01d-f4488a14c3f6" /> | <img width="1038" height="659" alt="image" src="https://github.com/user-attachments/assets/6fb982ea-215a-4d8e-9d82-d8b8bd9c028b" />
 |

| AR camera featuring Jupiter | Space probe camera after Jupiter collision and its dashboard |
| :---: | :---: |
| <img width="576" height="524" alt="image" src="https://github.com/user-attachments/assets/c84071bb-f397-4bc7-aff3-8663a8f87bc6" /> | <img width="576" height="324" alt="image" src="https://github.com/user-attachments/assets/64940bbf-a447-4876-8b6d-b5e245c9007a" />

 |

