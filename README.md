# Sahas Eashan

Final-year Electronic & Telecommunication Engineering student at the University of Moratuwa (CGPA 3.89/4.00), graduating in 2027.

I build software that connects AI to real robots: SLAM and Nav2 on a Unitree Go2, LLM agents that drive robot behaviour, and vision-language-action policies for manipulation. I did a robotics engineering internship at WSO2 (now Choreo Labs).

**Looking for robotics software, AI and research engineering roles, anywhere in the world.**

[LinkedIn](https://linkedin.com/in/sahas-eashan-55b35b29a) · [Medium](https://medium.com/@sahaseashangalle) · [Email](mailto:sahaseashangalle@gmail.com) · [Go2 projects](https://github.com/Unitree-Go2-Physical-AI-Integration)

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/Unitree-Go2-Physical-AI-Integration/go2-voice-nav"><img src="https://raw.githubusercontent.com/Unitree-Go2-Physical-AI-Integration/go2-voice-nav/master/docs/media/voice_nav_demo.gif" width="300" alt="Unitree Go2 walking to a destination it was asked for by voice"></a><br>
      <strong>Voice to Nav2 on a real Go2</strong><br>
      <sub>Ask for a place, the robot walks there. Walk sped up about 6×.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/sahas-eashan/openvla-oft-case-study"><img src="media/go2-d1-hardware-demo.gif" width="300" alt="Unitree Go2 with a D1 arm mounted on its back"></a><br>
      <strong>Go2 + D1 mobile manipulator</strong><br>
      <sub>Final-year project hardware. Sped up 4×. <a href="media/unitree-go2-d1.jpg">Photo</a></sub>
    </td>
  </tr>
</table>

## Robotics

**Unitree Go2 stack, built at WSO2 (now Choreo Labs).** Four ROS 2 repos in [one org](https://github.com/Unitree-Go2-Physical-AI-Integration), with an architecture diagram on the org page.

| Repo | What it does |
| --- | --- |
| [go2-slam-nav2](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-slam-nav2) | SLAM Toolbox, AMCL and Nav2 on the real robot, after swapping the built-in LiDAR for a Hesai XT-16. Mapped a full office floor. Built with Jeewantha Sadaruwan. |
| [go2-voice-nav](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-voice-nav) | Speech to a Nav2 goal. Asks a follow-up when a place is ambiguous, and speaks the result through the robot's speaker. |
| [go2-react-controller](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-react-controller) | Voice-driven ReAct agent with nine tools for motion, posture and camera-based vision, through Unitree SDK2. |
| [go2-visitor-assistant](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-visitor-assistant) | Reception agent: recognises a visitor from one photo, then walks them to their host. |

**[Vision-language-action policies](https://github.com/sahas-eashan/openvla-oft-case-study).** My final-year team is building a Go2 + D1 arm that handles fragile and transparent lab objects using vision and touch. I own the simulation, demonstration-data and closed-loop evaluation side. In a separate course project I compared fine-tuning methods for the 7B OpenVLA-OFT policy on LIBERO: 4-bit QLoRA cut peak training memory by 36% (19.40 → 12.43 GiB) and completed 29/30 rollouts against 25/30 for BF16 LoRA. With one seed per method, that difference is not significant (p = 0.195), and the repo says so.

## Other work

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

## Writing

- [From Simulation to Reality: SLAM-Based Mapping with the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-simulation-to-reality-slam-based-mapping-with-the-unitree-go2-edu-3d77af8b30df)
- [From Mapping to Movement: Nav2 Navigation and AI-Agent Control on the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-mapping-to-movement-nav2-navigation-and-ai-agent-control-on-the-unitree-go2-edu-e37041259d08)

## Tools

**Robotics:** ROS 2 (Foxy, Humble), Nav2, SLAM Toolbox, MoveIt Servo, Gazebo, MuJoCo, Unitree SDK2<br>
**ML and agents:** PyTorch, LoRA/QLoRA, OpenCV, LangGraph, CrewAI, OpenAI Realtime API<br>
**Languages and systems:** Python, C++, C, Docker, FastAPI, AWS, STM32 and ESP32

[LeetCode](https://leetcode.com/u/sahas_eashan/) · [HackerRank](https://www.hackerrank.com/profile/sahas_eashan)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sahas-eashan/sahas-eashan/output/github-snake-dark.svg">
  <img alt="Animated contribution snake" src="https://raw.githubusercontent.com/sahas-eashan/sahas-eashan/output/github-snake.svg">
</picture>
