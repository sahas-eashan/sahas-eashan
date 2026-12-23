<a href="https://github.com/Unitree-Go2-Physical-AI-Integration"><img src="media/banner.svg" width="100%" alt="Sahas Eashan. Final-year EE student at the University of Moratuwa, graduating 2027. I build software that connects AI to real robots: ROS 2, Nav2, SLAM, VLA policies, LLM agents."></a>

<p align="center">
  <a href="https://linkedin.com/in/sahas-eashan-55b35b29a"><img src="https://img.shields.io/badge/LinkedIn-121418?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2Y1YTUyNCIgZD0iTTIwLjQ1IDIwLjQ1aC0zLjU2di01LjU3YzAtMS4zMy0uMDItMy4wNC0xLjg1LTMuMDQtMS44NSAwLTIuMTQgMS40NS0yLjE0IDIuOTR2NS42N0g5LjM1VjloMy40MXYxLjU2aC4wNWMuNDgtLjkgMS42NC0xLjg1IDMuMzctMS44NSAzLjYgMCA0LjI3IDIuMzcgNC4yNyA1LjQ2djYuMjh6TTUuMzQgNy40M2EyLjA2IDIuMDYgMCAxIDEgMC00LjEzIDIuMDYgMi4wNiAwIDAgMSAwIDQuMTN6TTcuMTIgMjAuNDVIMy41NlY5aDMuNTZ2MTEuNDV6TTIyLjIyIDBIMS43N0MuNzkgMCAwIC43NyAwIDEuNzN2MjAuNTRDMCAyMy4yMy43OSAyNCAxLjc3IDI0aDIwLjQ1Yy45OCAwIDEuNzgtLjc3IDEuNzgtMS43M1YxLjczQzI0IC43NyAyMy4yIDAgMjIuMjIgMHoiLz48L3N2Zz4%3D" alt="LinkedIn"></a>
  <a href="https://medium.com/@sahaseashangalle"><img src="https://img.shields.io/badge/Medium-121418?style=for-the-badge&logo=medium&logoColor=f5a524" alt="Medium"></a>
  <a href="mailto:sahaseashangalle@gmail.com"><img src="https://img.shields.io/badge/Email-121418?style=for-the-badge&logo=gmail&logoColor=f5a524" alt="Email"></a>
  <a href="https://github.com/Unitree-Go2-Physical-AI-Integration"><img src="https://img.shields.io/badge/Go2_projects-121418?style=for-the-badge&logo=ros&logoColor=f5a524" alt="Go2 projects on GitHub"></a>
</p>

I'm a final-year Electronic & Telecommunication Engineering student at the University of Moratuwa. I did a robotics engineering internship at WSO2 (now Choreo Labs), where I worked on navigation and LLM agents for a Unitree Go2. My final-year project is a Go2 with an arm that uses vision and touch to handle fragile objects.

**Looking for robotics software, AI and research engineering roles, anywhere in the world.**

<img src="media/highlights.svg" width="100%" alt="6 open-source ROS 2 repos for the Unitree Go2. 36% lower peak training memory with 4-bit QLoRA on a 7B VLA. 9 first places in national hackathons and contests. CGPA 3.89 out of 4.00.">

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/Unitree-Go2-Physical-AI-Integration/go2-voice-nav"><img src="media/voice-nav.webp" width="280" alt="Unitree Go2 walking to a destination it was asked for by voice"></a><br>
      <strong>Voice to Nav2 on a real Go2</strong><br>
      <sub>Ask for a place, the robot walks there. Sped up about 6×.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/sahas-eashan/openvla-oft-case-study"><img src="media/go2-d1.webp" width="210" alt="Unitree Go2 with a D1 arm mounted on its back"></a><br>
      <strong>Go2 + D1 mobile manipulator</strong><br>
      <sub>Final-year project hardware. Sped up 4×. <a href="media/unitree-go2-d1.jpg">Photo</a></sub>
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

With one seed per method, the success difference is not statistically significant (p = 0.195), and the repo says so.

## <img src="media/icons/layers.svg" width="22" height="22" alt=""> Other work

- **[Guest Experience Optimizer](https://github.com/sahas-eashan/guest-experience-optimizer).** Winner, ICDS 2025 Mini-Hackathon. Predicts a hotel guest's satisfaction risk before arrival and drafts an intervention for staff to review.
- **[MRNet reproduction](https://github.com/sahas-eashan/MRNet_CVPR_2021_rebuild).** Re-implemented a CVPR 2021 multi-rater segmentation paper. Matched or beat the published soft Dice on 4 of 5 QUBIQ tasks.
- **Competitions.** Nine first places in national hackathons and programming contests (2024–26), with team TheByteForce. 2nd Runner-Up, IESL RoboGames 2024, university category.

<details>
<summary>More projects</summary>

- [RoboGames autonomous robot](https://github.com/sahas-eashan/BB-Alr-8): Kobuki base, Kinect, target tracking with lost-target recovery.
- [Omni-directional robot](https://github.com/sahas-eashan/OmniDirectionalRobot-EN2160): Mecanum drive, custom PCBs, RS485 between controllers.
- [Lake water quality prediction](https://github.com/sahas-eashan/Lake-Water-Quality-Prediction-System): LSTM forecasting, and an XGBoost model compiled to C to run on an ESP32.
- [CrisisConnect](https://github.com/sahas-eashan/Cryptx--Hackathon): winner, CryptX Hackathon 2026. Disaster response platform with geofenced alerts and safe-zone routing.
- [Robotic Design Project](https://github.com/sahas-eashan/Robotic-Design-Project): line navigation and box manipulation.
- [ESP32 Medibox](https://github.com/sahas-eashan/ESP32-Medibox-Project---EN2853): medicine reminders and environment monitoring.

</details>

## <img src="media/icons/pen.svg" width="22" height="22" alt=""> Writing

- [From Simulation to Reality: SLAM-Based Mapping with the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-simulation-to-reality-slam-based-mapping-with-the-unitree-go2-edu-3d77af8b30df)
- [From Mapping to Movement: Nav2 Navigation and AI-Agent Control on the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-mapping-to-movement-nav2-navigation-and-ai-agent-control-on-the-unitree-go2-edu-e37041259d08)

## <img src="media/icons/chip.svg" width="22" height="22" alt=""> Tools

<img src="https://skillicons.dev/icons?i=ros,py,cpp,c,pytorch,opencv,docker,linux,aws,fastapi,git,blender&theme=dark" alt="ROS, Python, C++, C, PyTorch, OpenCV, Docker, Linux, AWS, FastAPI, Git, Blender">

Also: Nav2, SLAM Toolbox, MoveIt Servo, Gazebo, MuJoCo, Unitree SDK2, LoRA/QLoRA, LangGraph, CrewAI, OpenAI Realtime API, STM32, ESP32.

[LeetCode](https://leetcode.com/u/sahas_eashan/) · [HackerRank](https://www.hackerrank.com/profile/sahas_eashan)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sahas-eashan/sahas-eashan/output/github-snake-dark.svg">
  <img alt="Animated contribution snake" src="https://raw.githubusercontent.com/sahas-eashan/sahas-eashan/output/github-snake.svg">
</picture>
