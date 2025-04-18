This wiki is about all things related to openpi setup in out lab.

# Setup guidelines
We have created a fork of openpi in our account. Clone this fork of openpi (ricebci/openpi) instead of the original so that we can manage the changes we make to openpi. Any projects using openpi should be kept separate from openpi with openpi being used as a library.

# Openpi code-base structure
This is the current understanding of openpi codebase.

## Policy and Action
Openpi creates "policies" which takes as input image and prompt and outputs "actions". The kind of action depends on the robot being used. The image comes from either a camera or a simulator, and the action is sent to a robot or a simulator. Policies are trained using the inputs either with simulator or real images. Trained policies are saved as "checkpoints" on servers which can be downloaded. Using these saved policy checkpoints, robots can be run locally with less hardware (also called inference). Training the policies is done usually on the server which needs more hardware resources. Policies are handles with `*Policy` classes. Actions are usually just a list of joint positions.

## Simulator
Policies interact with a simulator via "environment". The environment interacts with the simulator and also provides functionality of managing "tasks" (what the robot should do, the goal and whether it is a success), "episodes" (trials for the tasks) and the rewards for each episode (which usually includes success and failure). The environment is handled by `*Environment` classes.
