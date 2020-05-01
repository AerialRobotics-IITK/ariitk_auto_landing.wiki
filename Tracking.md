We have used [mpc_controller](https://github.com/ethz-asl/mav_control_rw) for giving setpoints to the firely.

To get the next position of [husky](https://github.com/husky/husky), we have used some newton's equations and as mpc controller helps us to reach only to given setpoint without any time limit but as we do need to reach there in a fixed amount to time , so we need to apply a linear approximation for the setpoint based on distance b/w husky and firefly.

![](https://drive.google.com/file/d/1NShXrSUSxg-yqb_3W4WBpeIhK_I50gUZ/view?usp=sharing)

