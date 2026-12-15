<img src="https://raw.githubusercontent.com/kimseoungyun/kimseoungyun/main/assets/manipulation.svg" width="100%" alt="Sungyun Kim · Robotics and Machine Learning">

I work on robot perception and recovery during object handovers. One question guides my work: **what should a robot remember when a motion is interrupted?**

**Student Researcher** · Robot Vision Lab, Korea Institute of Science and Technology  
**Undergraduate** · AI Software & Business Administration, Soongsil University

### Selected work

| Project | What I worked on |
| :--- | :--- |
| **[MacGyvBot](https://github.com/MacGyvBot/macgyvbot)** <br> ROS 2 · RGB-D | Selected [grasp points](https://github.com/MacGyvBot/macgyvbot/pull/200), estimated [wrist orientation](https://github.com/MacGyvBot/macgyvbot/pull/146) and implemented [recovery after a drop](https://github.com/MacGyvBot/macgyvbot/pull/222). |
| **[119](https://github.com/kimseoungyun/119)** <br> Multimodal learning | Built a speech and text baseline for emotion and urgency prediction. Added [incident-level splits and missing-input tests](https://github.com/kimseoungyun/119/blob/master/EXPERIMENTS.md) to make fusion comparisons reproducible. |
| **[Surfy](https://github.com/gdsc-ssu/surfy)** <br> Browser agents | Implemented the [browser adapter](https://github.com/gdsc-ssu/surfy/pull/23), defined [task success criteria](https://github.com/gdsc-ssu/surfy/pull/25) and fixed a [Windows encoding bug](https://github.com/gdsc-ssu/surfy/pull/64). |
| **[SSD300](https://github.com/kimseoungyun/CV_ObjectDetection)** <br> Computer vision | Measured how changing one anchor affects small-object coverage on **5,823 VOC images**. Traced a [CPU/NPU discrepancy](https://github.com/kimseoungyun/kimseoungyun/blob/main/notes/ssd-parity.md) to pooling and normalization. |
| **[Building segmentation](https://github.com/kimseoungyun/DACON_CV_Segmentation)** <br> Satellite imagery | Compared resizing with overlapping tiles and added per-image checks for mask differences between CPU and NPU inference. |
| **[StepByStep](https://github.com/kimseoungyun/StepByStep)** <br> Pose tracking | Built a browser workflow for reviewing gait events, rejecting unreliable frames and comparing event timestamps with [manual labels](https://github.com/kimseoungyun/StepByStep/blob/main/docs/events.md). |

### MacGyvBot in action

[**Watch the project overview**](https://www.youtube.com/watch?v=WUHt9IWR7y8) · The operator interface and robot arm side by side.  
[**Watch the classroom demonstration**](https://www.youtube.com/watch?v=I71bG4NdnH0) · A wider view of the workbench and the handover.

### Engineering notes

**[How a robot wrist can turn twice after one command](https://github.com/kimseoungyun/kimseoungyun/blob/main/notes/pause-resume.md)**  
A pause during rotation exposed a bug in how we computed the next target. Here is the fix, with a worked example.

[More writing in Korean ↗](https://velog.io/@jack_7711/posts)

