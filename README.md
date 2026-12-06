# Physical AI: Practice 2

I trained PandaPickCube with PPO and tested how training length and reward weights affect its behavior.

| Experiment | Successful episodes |
|---|---:|
| Baseline | 10/10 |
| 500 training iterations | 8/10 |
| box_target = 40 | 10/10 |
| robot_target_qpos = 30 | 0/10 |
| box_target = 0 | 0/10 |

Each model was tested over 10 episodes. Changing reward weights affected what the robot learned, and a higher training reward did not always mean better task performance.

The repository includes the training notebook, source code, and results. Each experiment folder in `results/` contains its configuration, metrics, final checkpoint, and video.
