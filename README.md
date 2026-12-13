<img src="https://raw.githubusercontent.com/kimseoungyun/kimseoungyun/main/assets/manipulation.svg" width="100%" alt="Sungyun Kim · Robotics and Machine Learning">

I build software for robots that pick up objects and hand them to people. My favorite debugging question is **what should the robot remember when a motion is interrupted?**

**Student Researcher** · Robot Vision Lab, Korea Institute of Science and Technology  
**Undergraduate** · AI Software & Business Administration, Soongsil University

### Selected work

| Project | What I worked on |
| :--- | :--- |
| **[MacGyvBot](https://github.com/MacGyvBot/macgyvbot)** <br> ROS 2 · RGB-D | Selected [grasp points](https://github.com/MacGyvBot/macgyvbot/pull/200), estimated [wrist orientation](https://github.com/MacGyvBot/macgyvbot/pull/146) and implemented [recovery after a drop](https://github.com/MacGyvBot/macgyvbot/pull/222). |
| **[119](https://github.com/kimseoungyun/119)** <br> Multimodal learning | Built the speech and text baseline. Emotion weighted F1 was **0.4468** for the baseline and **0.5902** for a longer-trained model with concatenation and new prediction heads. |
| **[Surfy](https://github.com/gdsc-ssu/surfy)** <br> Browser agents | Implemented the [browser adapter](https://github.com/gdsc-ssu/surfy/pull/23), defined [task success criteria](https://github.com/gdsc-ssu/surfy/pull/25) and fixed a [Windows encoding bug](https://github.com/gdsc-ssu/surfy/pull/64). |
| **[SSD300](https://github.com/kimseoungyun/CV_ObjectDetection)** <br> Computer vision | Trained a VGG16-based object detector on PASCAL VOC 2012 and compared training configurations. |

### MacGyvBot in action

[**Watch the project overview**](https://www.youtube.com/watch?v=WUHt9IWR7y8) · The operator interface and robot arm side by side.  
[**Watch the classroom demonstration**](https://www.youtube.com/watch?v=I71bG4NdnH0) · A wider view of the workbench and the handover.

### Engineering notes

**[How a robot wrist can turn twice after one command](https://github.com/kimseoungyun/kimseoungyun/blob/main/notes/pause-resume.md)**  
A pause during rotation exposed a bug in how we computed the next target. Here is the fix, with a worked example.

[More writing in Korean ↗](https://velog.io/@jack_7711/posts)

