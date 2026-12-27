<img src="media/dog-name.svg" width="100%" alt="Sahas Eashan, written letter by letter by a small robot dog trotting across the page">

<p align="center">
  <a href="https://linkedin.com/in/sahas-eashan-55b35b29a"><img src="https://img.shields.io/badge/LinkedIn-121418?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2Y1YTUyNCIgZD0iTTIwLjQ1IDIwLjQ1aC0zLjU2di01LjU3YzAtMS4zMy0uMDItMy4wNC0xLjg1LTMuMDQtMS44NSAwLTIuMTQgMS40NS0yLjE0IDIuOTR2NS42N0g5LjM1VjloMy40MXYxLjU2aC4wNWMuNDgtLjkgMS42NC0xLjg1IDMuMzctMS44NSAzLjYgMCA0LjI3IDIuMzcgNC4yNyA1LjQ2djYuMjh6TTUuMzQgNy40M2EyLjA2IDIuMDYgMCAxIDEgMC00LjEzIDIuMDYgMi4wNiAwIDAgMSAwIDQuMTN6TTcuMTIgMjAuNDVIMy41NlY5aDMuNTZ2MTEuNDV6TTIyLjIyIDBIMS43N0MuNzkgMCAwIC43NyAwIDEuNzN2MjAuNTRDMCAyMy4yMy43OSAyNCAxLjc3IDI0aDIwLjQ1Yy45OCAwIDEuNzgtLjc3IDEuNzgtMS43M1YxLjczQzI0IC43NyAyMy4yIDAgMjIuMjIgMHoiLz48L3N2Zz4%3D" alt="LinkedIn"></a>
  <a href="https://medium.com/@sahaseashangalle"><img src="https://img.shields.io/badge/Medium-121418?style=for-the-badge&logo=medium&logoColor=f5a524" alt="Medium"></a>
  <a href="mailto:sahaseashangalle@gmail.com"><img src="https://img.shields.io/badge/Email-121418?style=for-the-badge&logo=gmail&logoColor=f5a524" alt="Email"></a>
  <a href="https://github.com/Unitree-Go2-Physical-AI-Integration"><img src="https://img.shields.io/badge/Go2_projects-121418?style=for-the-badge&logo=ros&logoColor=f5a524" alt="Go2 projects on GitHub"></a>
</p>

I'm Sahas, a final-year Electronic & Telecommunication Engineering student at the University of Moratuwa. I did a robotics engineering internship at WSO2 (now Choreo Labs), where I worked on navigation and LLM agents for a Unitree Go2. My final-year project is a Go2 with an arm that uses vision and touch to handle fragile objects.

**Looking for robotics software, AI and research engineering roles, anywhere in the world.**


<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/Unitree-Go2-Physical-AI-Integration/go2-voice-nav"><img src="media/voice-nav-full.webp" width="340" alt="The full voice navigation run: the SLAM map on a laptop, then the Unitree Go2 walking across the office to the requested place"></a><br>
      <strong>Voice to Nav2 on a real Go2</strong><br>
      <sub>Ask for a place, the robot walks there. The full run, with the SLAM map it plans on. Sped up.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/sahas-eashan/openvla-oft-case-study"><img src="media/go2-d1.webp" width="340" alt="Unitree Go2 with a D1 arm mounted on its back"></a><br>
      <strong>Go2 + D1 arm</strong><br>
      <sub>Final-year project. Sped up 4×.</sub>
    </td>
  </tr>
</table>

## <img src="media/icons/robot.svg" width="22" height="22" alt=""> Robots

**Unitree Go2 stack, built at WSO2 (now Choreo Labs).** Open-source ROS 2 code in [one org](https://github.com/Unitree-Go2-Physical-AI-Integration), with an architecture diagram on the org page.

| Repo | What it does |
| --- | --- |
| [go2-slam-nav2](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-slam-nav2) | SLAM Toolbox, AMCL and Nav2 on the real robot, after swapping the built-in LiDAR for a Hesai XT-16. Mapped a full office floor. Built with Jeewantha Sadaruwan. |
| [go2-voice-nav](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-voice-nav) | Speech to a Nav2 goal. Asks a follow-up when a place is ambiguous, and speaks the result through the robot's speaker. |
| [go2-react-controller](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-react-controller) | Voice-driven ReAct agent with nine tools for motion, posture and camera-based vision, through Unitree SDK2. |
| [go2-visitor-assistant](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-visitor-assistant) | Reception agent: recognises a visitor from one photo, then walks them to their host. |

## <img src="media/icons/policy.svg" width="22" height="22" alt=""> Robot learning

**[Vision-language-action policies](https://github.com/sahas-eashan/openvla-oft-case-study).** My final-year team is building a Go2 + D1 arm that handles fragile and transparent lab objects using vision and touch. I own the simulation, demonstration data and closed-loop evaluation.

In a separate course project I compared fine-tuning methods for the 7B OpenVLA-OFT policy on LIBERO:

| Method | Peak training memory | Successful rollouts |
| --- | ---: | ---: |
| BF16 LoRA | 19.40 GiB | 25/30 |
| 4-bit QLoRA | **12.43 GiB** | **29/30** |

## <img src="media/icons/layers.svg" width="22" height="22" alt=""> Other work

- **[Guest Experience Optimizer](https://github.com/sahas-eashan/guest-experience-optimizer).** 1st place, ICDS 2025 Mini-Hackathon. Predicts a hotel guest's satisfaction risk before arrival and drafts an intervention for staff to review.
- **[MRNet reproduction](https://github.com/sahas-eashan/MRNet_CVPR_2021_rebuild).** Re-implemented a CVPR 2021 multi-rater segmentation paper. Matched or beat the published soft Dice on 4 of 5 QUBIQ tasks.
- **Competitions.** 12 first places in national hackathons and programming contests (2024–26).
  <details>
  <summary>All results</summary>

  - 1st place: GENESIZ '26, KDU
  - 1st place: ProxyMaze '26 (PriceSync, proxy-aware price intelligence)
  - 1st place: DeploySprint 2026
  - 1st place: CryptX Hackathon 2026 (CrisisConnect)
  - 1st place: Beauty of Cloud 2.0, IEEE CS USJ
  - 1st place: ICDS 2025 Mini-Hackathon (guest experience optimizer)
  - 1st place: CodeRally 6.0, Advanced tier, from 250+ teams
  - 1st place: SLIIT CodeFest Algothon 2025
  - 1st place: Enigma 2.0 (inter-university maths)
  - 1st place: GENESIZ '25 (Bioplastic Revolution)
  - 1st place: Xelerate'25 (Bioplastic Revolution)
  - 1st place: Insighture Hackathon 2024
  - 2nd place: SLIIT CodeFest Algothon 2026, MoraXtreme 11.0, Capture the Throne CTF, CodeArena '26, SPARK Challenge 2025/26 (ENTC), Techno Spark at IESL Techno 2025, HaXtreme 4.0, SLIITXTREME 4.0
  - 3rd place: CodeRally 7.0 (Advanced), GenZipher 2025 (plus AI Integration Prize), IESL RoboGames 2024
  - Finalist: PLEASE Hack 2025 (SACEP), top 3 innovations from Sri Lanka (Bioplastic Revolution)
  - Top 25: Neo Ventures'25 innovative ideas (Bioplastic Revolution)

  </details>

<details>
<summary>More projects</summary>

- [RoboGames autonomous robot](https://github.com/sahas-eashan/BB-Alr-8): Kobuki base, Kinect, target tracking with lost-target recovery.
- [Omni-directional robot](https://github.com/sahas-eashan/OmniDirectionalRobot-EN2160): Mecanum drive, custom PCBs, RS485 between controllers.
- [Lake water quality prediction](https://github.com/sahas-eashan/Lake-Water-Quality-Prediction-System): LSTM forecasting, and an XGBoost model compiled to C to run on an ESP32.
- [CrisisConnect](https://github.com/sahas-eashan/Cryptx--Hackathon): 1st place, CryptX Hackathon 2026, and 2nd place, CodeArena '26. Disaster response platform with geofenced alerts and safe-zone routing.
- [Bioplastic Revolution](https://medium.com/@Banuka_Liyanage/plastic-from-seaweed-69f94c5d71a1): team project making biodegradable film from seaweed. 1st place at GENESIZ '25 and Xelerate'25, 2nd place at SPARK Challenge 2025/26 and Techno Spark 2025, PLEASE Hack 2025 finalist.
- [Robotic Design Project](https://github.com/sahas-eashan/Robotic-Design-Project): line navigation and box manipulation.
- [ESP32 Medibox](https://github.com/sahas-eashan/ESP32-Medibox-Project---EN2853): medicine reminders and environment monitoring.

</details>

## <img src="media/icons/pen.svg" width="22" height="22" alt=""> Writing

- [From Simulation to Reality: SLAM-Based Mapping with the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-simulation-to-reality-slam-based-mapping-with-the-unitree-go2-edu-3d77af8b30df)
- [From Mapping to Movement: Nav2 Navigation and AI-Agent Control on the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-mapping-to-movement-nav2-navigation-and-ai-agent-control-on-the-unitree-go2-edu-e37041259d08)

## <img src="media/icons/chip.svg" width="22" height="22" alt=""> Tools

**AI and agents**<br>
<img src="https://img.shields.io/badge/CrewAI-121418?style=for-the-badge&logo=crewai&logoColor=f5a524" alt="CrewAI">
<img src="https://img.shields.io/badge/LangGraph-121418?style=for-the-badge&logo=langgraph&logoColor=f5a524" alt="LangGraph">
<img src="https://img.shields.io/badge/LangChain-121418?style=for-the-badge&logo=langchain&logoColor=f5a524" alt="LangChain">
<img src="https://img.shields.io/badge/Hugging_Face-121418?style=for-the-badge&logo=huggingface&logoColor=f5a524" alt="Hugging Face">
<img src="https://img.shields.io/badge/PyTorch-121418?style=for-the-badge&logo=pytorch&logoColor=f5a524" alt="PyTorch">
<img src="https://img.shields.io/badge/OpenAI_Realtime-121418?style=for-the-badge" alt="OpenAI Realtime">

**Robotics**<br>
<img src="https://img.shields.io/badge/ROS_2-121418?style=for-the-badge&logo=ros&logoColor=f5a524" alt="ROS 2">
<img src="https://img.shields.io/badge/Python-121418?style=for-the-badge&logo=python&logoColor=f5a524" alt="Python">
<img src="https://img.shields.io/badge/C%2B%2B-121418?style=for-the-badge&logo=cplusplus&logoColor=f5a524" alt="C++">
<img src="https://img.shields.io/badge/OpenCV-121418?style=for-the-badge&logo=opencv&logoColor=f5a524" alt="OpenCV">
<img src="https://img.shields.io/badge/Blender-121418?style=for-the-badge&logo=blender&logoColor=f5a524" alt="Blender">
<img src="https://img.shields.io/badge/MuJoCo-121418?style=for-the-badge" alt="MuJoCo">

Also: Nav2, SLAM Toolbox, MoveIt Servo, Gazebo, Unitree SDK2, LoRA and QLoRA fine-tuning, STM32, ESP32.

[LeetCode](https://leetcode.com/u/sahas_eashan/) · [HackerRank](https://www.hackerrank.com/profile/sahas_eashan)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sahas-eashan/sahas-eashan/output/github-snake-dark.svg">
  <img alt="Animated contribution snake" src="https://raw.githubusercontent.com/sahas-eashan/sahas-eashan/output/github-snake.svg">
</picture>
