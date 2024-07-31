Here are the conventions used in the URDF description of the robot model:

## Link and joint names

Links and joints are grouped by "assemblies". We can recognize assemblies in link and joint names:

- A link is named ``<assembly>_<identifier>``, for example ``left_hip_qdd100_stator`` denotes the stator of the qdd100 of the left hip.
- A fixed joint is named ``<child_link>_fix``, for instance the ``left_hip_qdd100_stator_fix`` that attaches the qdd100 stator of the left-hip assembly to the torso.
- A revolute joint is named directly based on its side and role, for example ``left_hip`` or ``right_wheel``.

Note that the moteus convention is that positive angles correspond to clockwise rotations when looking at the rotor / back of the moteus board. This is opposite to the URDF default, so our motor stator-rotor joint axes are aligned with the -z axis of the joint frame. See [moteus direction configuration](https://jpieper.com/2021/04/30/moteus-direction-configuration/) for details.

## Virtual links

* Setting the mass of a virtual link to zero prevents the base link from free-floating in Bullet. Since our description does not account for screws and cables anyway, the additional 1 gram per virtual link should not make a significant difference.
* Virtual links should contain a visual geometry (see [this comment](https://github.com/upkie/upkie_description/pull/19#issuecomment-2259933854)).

## See also

In case of doubt, the informal URDF standard is in the ROS wiki:

- https://wiki.ros.org/urdf/XML/joint
- https://wiki.ros.org/urdf/XML/link